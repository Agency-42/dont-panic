# ImagePullBackOff: the image never arrives

**Don't Panic.** `ImagePullBackOff` means your container never even got started.
The node tried to download the image, failed, and is now waiting longer between
attempts. Your code is innocent (for now). The problem is the name, the
registry, the credentials or the network between the node and the registry.

> Longer walkthrough (planned): https://agency42.se/en/dont-panic/imagepullbackoff

## What you see

```text
NAME                      READY   STATUS             RESTARTS   AGE
my-app-6f7b9c8d4-q8zvn    0/1     ImagePullBackOff   0          4m

Warning  Failed   kubelet  Failed to pull image "registry.example.com/team/my-app:1.4.2": ...
Warning  Failed   kubelet  Error: ErrImagePull
Normal   BackOff  kubelet  Back-off pulling image "registry.example.com/team/my-app:1.4.2"
Warning  Failed   kubelet  Error: ImagePullBackOff
```

The status alternates between `ErrImagePull` (an attempt just failed) and
`ImagePullBackOff` (waiting before the next try). The restart count stays at `0`,
because nothing ever ran. A close cousin is `InvalidImageName`: the image
reference itself can't be parsed, so the kubelet doesn't even try.

## What's going on

The kubelet asks the container runtime (containerd or CRI-O) to pull the image.
When the pull fails, it retries with a growing delay, capped at five minutes. The
useful information is in the `Failed to pull image` event: the runtime passes the
registry's error message through almost verbatim. Match it against this table:

| Message in the event (wording varies by runtime) | Likely cause |
|---|---|
| `not found`, `manifest unknown` | Typo in the image name or tag, or the tag was never pushed (or was deleted) |
| `pull access denied`, `repository does not exist or may require authorization`, `401 Unauthorized` | Private registry and no valid credentials: missing or wrong `imagePullSecrets` |
| `403 Forbidden` | Credentials work but lack permission for that repository |
| `toomanyrequests` | Registry rate limit, classically anonymous pulls from Docker Hub |
| `no match for platform in manifest` | Image built for another CPU architecture (arm64 image on amd64 nodes, or the reverse) |
| `no such host`, `i/o timeout`, `connection refused` | The node can't resolve or reach the registry: DNS, firewall, proxy, air gap |
| `x509: certificate signed by unknown authority` | Private registry with an internal CA the node doesn't trust |

Not the same thing, so not this entry: `CrashLoopBackOff` (the image pulled fine
and the process keeps exiting, see [crashloopbackoff](crashloopbackoff.md)) and
`CreateContainerConfigError` (a referenced ConfigMap or Secret is missing).

## Confirm it

Replace `my-app` / `<pod>` with your namespace and pod.

```bash
# 1. The exact error. This one line usually tells you which row of the table you're in.
kubectl -n my-app describe pod <pod>      # read the Events at the bottom
kubectl -n my-app get events --field-selector involvedObject.name=<pod> --sort-by=.lastTimestamp

# 2. Which image is it really trying to pull? (copy it, don't retype it)
kubectl -n my-app get pod <pod> -o jsonpath='{range .spec.containers[*]}{.name}{"  "}{.image}{"\n"}{end}'
kubectl -n my-app get pod <pod> -o jsonpath='{range .spec.initContainers[*]}{.name}{"  "}{.image}{"\n"}{end}'

# 3. Which pull secrets does the pod have? (from the pod spec or its ServiceAccount)
kubectl -n my-app get pod <pod> -o jsonpath='{.spec.serviceAccountName}{"  "}{.spec.imagePullSecrets}{"\n"}'
kubectl -n my-app get serviceaccount default -o jsonpath='{.imagePullSecrets}{"\n"}'

# 4. Is that secret in THIS namespace, of the right type, for the right registry?
kubectl -n my-app get secret regcred -o jsonpath='{.type}{"\n"}'     # expect kubernetes.io/dockerconfigjson
kubectl -n my-app get secret regcred -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d | jq '.auths | keys'
```

The registry host in the secret has to match the host in the image reference.
`registry.example.com` and `registry.example.com:5000` are different hosts to
the runtime.

Does the image exist, and for which architectures? Check from your laptop or a
build box with [skopeo](https://github.com/containers/skopeo) (or `crane`, or
`docker manifest inspect`):

```bash
skopeo inspect docker://registry.example.com/team/my-app:1.4.2 | jq '.Digest, .Architecture'
skopeo inspect --raw docker://registry.example.com/team/my-app:1.4.2 | jq '.manifests[]?.platform'
kubectl get nodes -L kubernetes.io/arch
```

Network or certificate trouble? Test from the node itself, because the node pulls
images, not the pod:

```bash
kubectl debug node/<node-name> -it --image=busybox:1.36 -- sh
# inside the debug pod (node filesystem is mounted at /host):
nslookup registry.example.com
chroot /host crictl pull registry.example.com/team/my-app:1.4.2   # if crictl is on the node
```

## Fix

- **Typo or missing tag:** fix the image reference in the Deployment (or the
  Helm values / Kustomize image override that renders it), or push the tag.
  Then roll out again.
- **Missing credentials:** create a pull secret in the workload's namespace and
  reference it, either in the pod spec or once on the ServiceAccount:

  ```bash
  kubectl -n my-app create secret docker-registry regcred \
    --docker-server=registry.example.com \
    --docker-username=<robot-account> \
    --docker-password='<token>'

  kubectl -n my-app patch serviceaccount default \
    -p '{"imagePullSecrets":[{"name":"regcred"}]}'

  kubectl -n my-app rollout restart deploy/my-app   # existing pods don't pick it up
  ```

  Use a read-only robot account or token, not a person's password.
- **Expired credentials:** short-lived registry tokens expire (an Amazon ECR
  token lasts 12 hours, for example). Refresh them automatically, or use the
  cloud's kubelet credential provider / node identity instead of a static secret.
- **Rate limited:** authenticate to Docker Hub, or better, mirror the images
  you depend on into your own registry or a pull-through cache.
- **Wrong architecture:** build and push a multi-arch image
  (`docker buildx build --platform linux/amd64,linux/arm64 ...`), or schedule
  the workload only on matching nodes with a `nodeSelector` on
  `kubernetes.io/arch`.
- **Node can't reach the registry:** fix DNS, firewall rules or the proxy
  settings for the container runtime on the nodes. The pod's network settings
  and NetworkPolicies don't apply here, because the pull happens on the node.
- **Unknown CA:** add the registry's CA to the nodes' trust store (or the
  runtime's per-registry certificate config) rather than switching off TLS
  verification.

## Prevent

- Pin images by tag **and** digest (`my-app:1.4.2@sha256:...`) so what you
  tested is what gets pulled. Avoid `:latest`, which also defaults
  `imagePullPolicy` to `Always`.
- Run a registry mirror or pull-through cache for public images. It saves you
  from rate limits and from someone else's outage.
- Put pull secrets on the ServiceAccount as part of your namespace baseline, so
  every new workload gets them.
- Restrict allowed registries with an admission policy (Kyverno, Gatekeeper or
  OpenShift's image config), so typos and random public images fail at deploy
  time instead of at 03:00.
- Alert on it with kube-state-metrics:
  `kube_pod_container_status_waiting_reason{reason=~"ErrImagePull|ImagePullBackOff"} == 1`.

## Notes for OpenShift / RKE2

**OpenShift 4.x:** the cluster-wide pull secret lives in `openshift-config`
(`secret/pull-secret`) and covers Red Hat registries. Changing it is rolled out to
the nodes by the Machine Config Operator, so check `oc get mcp` afterwards. For
your own private registry, a per-project secret is usually simpler:

```bash
oc -n my-app create secret docker-registry regcred \
  --docker-server=registry.example.com --docker-username=<robot> --docker-password='<token>'
oc -n my-app secrets link default regcred --for=pull
```

Pulling from the internal registry across projects needs the
`system:image-puller` role in the source project:

```bash
oc policy add-role-to-user system:image-puller \
  system:serviceaccount:my-app:default -n <source-project>
```

In disconnected clusters, check the mirror configuration
(`oc get imagedigestmirrorset,imagetagmirrorset`, or `imagecontentsourcepolicy`
on older releases) and that the mirror actually contains the image.

**RKE2:** registry mirrors, credentials and custom CAs for the nodes go in
`/etc/rancher/rke2/registries.yaml`, followed by a restart of `rke2-server` or
`rke2-agent` on each node. Test a pull directly on the node:

```bash
export CRI_CONFIG_FILE=/var/lib/rancher/rke2/agent/etc/crictl.yaml
/var/lib/rancher/rke2/bin/crictl pull registry.example.com/team/my-app:1.4.2
sudo journalctl -u rke2-agent -n 100 --no-pager | grep -i pull   # rke2-server on servers
```

Air-gapped RKE2 nodes load image tarballs from
`/var/lib/rancher/rke2/agent/images/` at startup, so a missing image there shows
up as `ImagePullBackOff` too.

## Related

- [The towel](../towel.md): "Pod won't start / keeps restarting"
- [crashloopbackoff](crashloopbackoff.md): the image pulled, but the process keeps exiting
- [x509-certificate-has-expired](x509-certificate-has-expired.md): certificate errors in general
- [kubernetes-best-practices](https://github.com/Agency-42/kubernetes-best-practices): namespace baseline and image defaults
- Agency 42 · [Kubernetes](https://agency42.se/kubernetes) · [Rancher / RKE2](https://agency42.se/rancher) · [DevSecOps](https://agency42.se/devops-secops) · [agency42.se](https://agency42.se)
