# Admission webhook timeouts: the API server is waiting for someone who isn't picking up

**Don't Panic.** Your manifest is probably fine. Something that *intercepts*
every create or update (Kyverno, Gatekeeper, cert-manager, Istio, an ingress
controller) isn't answering, and the API server is polite enough to wait.

## What you see

```text
$ kubectl apply -f deploy.yaml
Error from server (InternalError): error when creating "deploy.yaml": Internal error
occurred: failed calling webhook "validate.nginx.ingress.kubernetes.io": failed to call
webhook: Post "https://ingress-nginx-controller-admission.ingress-nginx.svc:443/networking/v1/ingresses?timeout=10s":
context deadline exceeded
```

Variants: `no endpoints available for service`, `connection refused`,
`x509: certificate signed by unknown authority`, or *everything* in a namespace
failing to apply, including things that have nothing to do with the webhook.

## What's going on

Validating and mutating webhooks are HTTPS calls from the **API server** to a
Service in the cluster. With `failurePolicy: Fail` (the default for many
installs), no answer means the request is rejected. The usual culprits:

- **The webhook pod is down or has no ready endpoints** (crashed, evicted, or
  not yet scheduled). Classic during node trouble or cluster start-up: the
  webhook needs the API server, and the API server needs the webhook.
- **The network path is blocked.** On managed clusters the control plane is
  outside your nodes, so a firewall or security group must allow it to reach
  the webhook port (often 8443/9443, not 443). A default-deny NetworkPolicy can
  also block it.
- **Certificate trouble:** the webhook's serving cert expired or was rotated
  and the `caBundle` in the configuration is stale (see
  [x509-certificate-has-expired](x509-certificate-has-expired.md)).
- **Too broad a scope:** a webhook matching `*/*` including its own namespace
  can deadlock itself. Every pod it needs to start has to be admitted by it.

## Confirm it

```bash
# 1. Which webhooks exist, and what happens if they fail?
kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations
kubectl get validatingwebhookconfiguration <name> \
  -o jsonpath='{range .webhooks[*]}{.name}{"  policy="}{.failurePolicy}{"  timeout="}{.timeoutSeconds}{"  svc="}{.clientConfig.service.namespace}/{.clientConfig.service.name}{"\n"}{end}'

# 2. Does the backing Service have endpoints, and are the pods healthy?
kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=<svc>
kubectl get pods -n <ns> -o wide

# 3. Can anything inside the cluster reach it? (404/405 is fine; timeout is not)
kubectl run curl --rm -it --image=curlimages/curl --restart=Never -- \
  curl -vk --max-time 5 https://<svc>.<ns>.svc:<port>/
```

The error message names the webhook and the URL. Start there, and check the
webhook pod's logs for TLS handshake errors.

## Fix

- **Pod down:** fix the pod first (see [crashloopbackoff](crashloopbackoff.md),
  [pending-failedscheduling](pending-failedscheduling.md)). The webhook comes
  back by itself once there are endpoints.
- **Network:** allow the API server to reach the webhook port. On GKE/EKS/AKS
  that means a firewall rule for the control plane range. For NetworkPolicies,
  allow ingress to the webhook pods.
- **Stale certificate:** let the owner re-issue it (cert-manager `cainjector`,
  or restart the controller) and confirm that `caBundle` is populated.
- **Deadlocked and nothing can start:** as a *last resort*, and only once you
  know what the webhook protects, temporarily switch its policy so you can get
  the cluster moving, then put it back:
  `kubectl patch validatingwebhookconfiguration <name> --type=json -p='[{"op":"replace","path":"/webhooks/0/failurePolicy","value":"Ignore"}]'`
  Deleting the configuration also works, but then it's your job to restore it,
  and you've dropped the policy while it was gone. Write down what you changed.

> **OpenShift:** many webhooks belong to operators (`oc get csv -A`). Don't
> delete the operator's configuration. Fix the operator, or its pods in
> `openshift-*` namespaces. A `ValidatingAdmissionPolicy` needs no webhook at all.
>
> **RKE2:** the API server runs as a static pod, so look at
> `/var/lib/rancher/rke2/agent/logs/kubelet.log` and
> `crictl logs` for the `kube-apiserver` container if the error mentions the
> webhook but the pod looks fine.

## Prevent

- **Run webhooks highly available:** at least two replicas, a
  PodDisruptionBudget, topology spread, and a sensible `timeoutSeconds` (the
  default is 10, so a short value fails faster and kinder).
- **Scope them tightly:** `namespaceSelector` / `objectSelector` and
  `matchPolicy`, and exclude `kube-system` and the webhook's own namespace.
- **Choose `failurePolicy` deliberately:** `Fail` for security policy that
  must hold, `Ignore` for convenience checks. Where you can, prefer built-in
  `ValidatingAdmissionPolicy` (CEL), which has no network hop.
- **Alert on it:** `apiserver_admission_webhook_rejection_count` and
  `apiserver_admission_webhook_request_total` with errors, and on webhook
  certificate expiry.

## Related

- [The towel](../towel.md): "Admission webhook timeouts"
- [networkpolicy-blocks-dns](networkpolicy-blocks-dns.md): another default-deny surprise.
- [x509-certificate-has-expired](x509-certificate-has-expired.md): when the webhook's cert is the problem.
- Agency 42 · [Kubernetes](https://agency42.se/kubernetes) · [OpenShift](https://agency42.se/openshift) · [Rancher](https://agency42.se/rancher) · [agency42.se](https://agency42.se)
