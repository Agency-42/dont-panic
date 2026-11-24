# CreateContainerConfigError: the pod is missing a piece of its own config

**Don't Panic.** `CreateContainerConfigError` means the image is pulled, the pod
is on a node, and the kubelet is ready to go. It just can't build the
container's configuration, almost always because something the pod spec points
at doesn't exist (yet). The event message names the missing piece.

## What you see

```text
NAME                      READY   STATUS                       RESTARTS   AGE
my-app-6c8d5f7b9-k4mzt    0/1     CreateContainerConfigError   0          3m
```

```text
Events:
  Type     Reason   Age                From     Message
  ----     ------   ----               ----     -------
  Normal   Pulled   10s (x12 over 3m)  kubelet  Container image "registry.example.com/my-app:1.4.2" already present on machine
  Warning  Failed   10s (x12 over 3m)  kubelet  Error: secret "db-creds" not found
```

`RESTARTS` stays at `0` and there are no logs, because the container was never
created. The kubelet keeps retrying, so the `(xN over ...)` counter climbs.

The usual messages:

| Message | What it means |
|---|---|
| `Error: configmap "app-config" not found` | An `env` / `envFrom` reference points at a ConfigMap that isn't in the pod's namespace. |
| `Error: secret "db-creds" not found` | Same thing, for a Secret. |
| `Error: couldn't find key DB_PASSWORD in Secret my-app/db-creds` | The object exists, but the key doesn't. Typos and case (`db_password` vs `DB_PASSWORD`) live here. |
| `Error: container has runAsNonRoot and image will run as root` | `securityContext.runAsNonRoot: true`, but the image runs as UID 0 and nothing sets `runAsUser`. |
| `Error: container has runAsNonRoot and image has non-numeric user (app), cannot verify user is non-root` | The image's `USER` is a name, not a number, so the kubelet can't prove it isn't root. |

Two look-alikes that are **not** this entry:

- Status `ContainerCreating` with `FailedMount` events such as
  `MountVolume.SetUp failed for volume "config" : configmap "app-config" not found`.
  Same root cause, but the ConfigMap or Secret is mounted as a **volume**, not
  used as env. The checks below still apply; look for the volume name.
- `CreateContainerError` or `RunContainerError` (no "Config"). Those come from
  the container runtime, for example a name conflict or an entrypoint that
  doesn't exist in the image. Read the message, it's a different problem.

## What's going on

Before the runtime creates a container, the kubelet resolves everything the
spec refers to: environment variables from ConfigMaps and Secrets, and the
security context checks. If a required reference can't be resolved, it stops
there and tries again later.

The most common ways to get there:

- **Ordering.** The Deployment was applied before its ConfigMap or Secret. With
  GitOps, Helm hooks or several pipelines this is easy to do by accident.
- **External secrets not synced yet.** External Secrets Operator, Sealed Secrets,
  Vault Agent or a CSI driver is supposed to create the Secret, and it hasn't,
  often because of permissions on the secret backend.
- **Wrong namespace.** ConfigMaps and Secrets are namespaced. A Secret in
  `default` doesn't help a pod in `my-app`.
- **Renamed object or key.** Someone renamed `app-config` to `my-app-config`,
  or a Kustomize `configMapGenerator` added a hash suffix and a hand-written
  reference didn't follow.
- **Image runs as root.** A policy (Pod Security `restricted`, Kyverno, a chart
  default) sets `runAsNonRoot: true` on an image built with no `USER` or with
  a named user.

## Confirm it

Replace `my-app` / `<pod>` with your namespace and pod.

```bash
# 1. The exact message
kubectl -n my-app describe pod <pod> | sed -n '/Events:/,$p'

# 2. What the pod refers to
kubectl -n my-app get pod <pod> -o yaml | grep -n -B2 -A4 -E 'configMapKeyRef|secretKeyRef|configMapRef|secretRef|configMap:|secret:'

# 3. Does the object exist in this namespace, and which keys does it have?
kubectl -n my-app get configmap,secret
kubectl -n my-app get configmap app-config -o jsonpath='{.data}{"\n"}'
kubectl -n my-app get secret db-creds -o go-template='{{range $k, $v := .data}}{{$k}}{{"\n"}}{{end}}'

# 4. If an operator should create the Secret: what does it say?
kubectl -n my-app get externalsecret          # External Secrets Operator
kubectl -n my-app describe externalsecret <name> | sed -n '/Status:/,$p'
kubectl -n my-app get sealedsecret            # Sealed Secrets

# 5. runAsNonRoot errors: what does the pod ask for, and what user does the image use?
kubectl -n my-app get pod <pod> -o jsonpath='{.spec.securityContext}{"\n"}{range .spec.containers[*]}{.name}{"  "}{.securityContext}{"\n"}{end}'
# then, wherever you have the image:
docker image inspect registry.example.com/my-app:1.4.2 --format '{{.Config.User}}'   # empty = root
```

The secret listing prints key **names** only, never values. Keep it that way in
tickets and chat.

## Fix

- **Missing object:** create it, in the pod's namespace, with the expected keys.
  You don't need to delete the pod. The kubelet retries and the container starts
  once the reference resolves.
- **Missing key:** fix the key in the object or the `key:` in the pod spec,
  whichever is wrong. Then roll the Deployment so the next change is in Git, not
  just in the cluster.
- **Operator-managed Secret:** fix the cause the `ExternalSecret` /
  `SealedSecret` status reports (store auth, path, key name, a SealedSecret
  sealed for another namespace or cluster). Creating the Secret by hand only
  hides the problem until the next sync.
- **Genuinely optional config:** mark the reference `optional: true`
  (`configMapKeyRef`, `secretKeyRef`, `envFrom` and volume sources all
  support it). Only do this when the app really has a sane default.
- **runAsNonRoot:** set a numeric `USER` in the Dockerfile (`USER 10001`), or
  set `runAsUser` to a non-zero UID in the pod's securityContext. Don't
  remove `runAsNonRoot` to make the error go away.

> **OpenShift:** the default `restricted-v2` SCC assigns a random non-root UID
> from the namespace's range, so the runAsNonRoot errors are rare there. If you
> see them, check whether the pod runs under a custom SCC that doesn't set a
> UID. The missing ConfigMap/Secret cases work exactly the same.
>
> **RKE2 / Rancher:** nothing special. The usual suspect is a Fleet or Helm
> bundle that ships the Deployment and its Secret in different bundles.

## Prevent

- Ship config and workload together, in the same chart or Kustomize base, and
  order it when you can't: Argo CD sync waves, Flux `dependsOn`, or
  pre-install hooks for Secrets the chart owns.
- Let Kustomize generate the ConfigMap (`configMapGenerator`) so references are
  rewritten for you, including the hash suffix, and each change rolls the pods.
- Build images with a numeric non-root `USER` from day one.
- Alert on pods stuck in `CreateContainerConfigError` for more than a few
  minutes. It never fixes itself unless something creates the missing piece.

## Related

- [The towel](../towel.md): "Pod won't start / keeps restarting"
- [imagepullbackoff](imagepullbackoff.md): the step before this one.
- [crashloopbackoff](crashloopbackoff.md): the container got created and then died.
- [openshift-unable-to-validate-against-any-scc](openshift-unable-to-validate-against-any-scc.md): the pod wasn't even admitted.
- Agency 42 · [Kubernetes](https://agency42.se/kubernetes) · [OpenShift](https://agency42.se/openshift) · [DevSecOps](https://agency42.se/devops-secops) · [agency42.se](https://agency42.se)
