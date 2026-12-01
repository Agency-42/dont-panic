# Namespace stuck in Terminating: something inside won't let go

**Don't Panic.** A namespace that sits in `Terminating` for minutes, hours or
weeks is not broken Kubernetes. The namespace controller is politely waiting for
something it was promised. Your job is to find out *what*, not to rip out the
namespace's finalizer on the first try.

## What you see

```text
$ kubectl get ns
NAME          STATUS        AGE
my-app        Terminating   3d
```

`kubectl delete ns my-app` hangs, or returns and nothing changes. Re-running it
doesn't help. Recreating a namespace with the same name fails with
`object is being deleted: namespace "my-app" already exists`.

## What's going on

Deleting a namespace sets `deletionTimestamp` and hands it to the namespace
controller. The controller then has to:

1. **Discover every namespaced API** in the cluster, including aggregated APIs
   and CRDs, so it knows what to delete.
2. **Delete every object** in the namespace, and wait for each one's own
   finalizers to be removed.
3. **Remove the `kubernetes` finalizer** from `spec.finalizers`, after which the
   namespace is gone.

It gets stuck at one of these steps, and the namespace's own status tells you
which one. The usual culprits:

- **An unavailable aggregated API.** An `APIService` such as
  `v1beta1.metrics.k8s.io` points at a service that's down or deleted (a
  metrics-server, a custom metrics adapter, a removed operator). Discovery
  fails, and the controller refuses to finish because it can't prove the
  namespace is empty.
- **Finalizers with nobody left to handle them.** A custom resource carries a
  finalizer, but the operator that should remove it was uninstalled first, or
  lives in the namespace being deleted. Classic order of operations problem.
- **Objects that wait on the outside world.** A PVC protected by
  `kubernetes.io/pvc-protection` while a pod still uses it, or a
  `Service` of type `LoadBalancer` whose cloud controller can't delete the
  load balancer.

## Confirm it

```bash
# 1. The namespace's own diagnosis. Read the conditions, they're specific.
kubectl get ns my-app -o jsonpath='{range .status.conditions[*]}{.type}{": "}{.message}{"\n"}{end}'
```

| Condition | Meaning | Go to |
|---|---|---|
| `NamespaceDeletionDiscoveryFailure` | Some API group couldn't be discovered. | Step 2 |
| `NamespaceContentRemaining` | Objects are still there. | Step 3 |
| `NamespaceFinalizersRemaining` | Objects are there and their finalizers aren't being removed. | Step 3, then 4 |
| `NamespaceDeletionContentFailure` | Deleting some objects returned an error (often a webhook). | Read the message |

```bash
# 2. Any APIService that isn't Available?
kubectl get apiservices | grep -v True

# 3. What's actually left in the namespace (every namespaced type, not just "all")
kubectl api-resources --verbs=list --namespaced -o name \
  | xargs -n1 kubectl get -n my-app --show-kind --ignore-not-found -o name

# 4. Which finalizers are holding those objects?
kubectl get <kind>/<name> -n my-app -o jsonpath='{.metadata.finalizers}{"\n"}'

# 5. Is the controller that owns that finalizer still running?
kubectl get pods -A | grep -i <operator-name>
```

`kubectl get all` lies by omission here: it skips custom resources, which are
exactly what usually blocks deletion.

## Fix

Work from the least destructive option to the most destructive one.

- **Broken APIService:** bring its backend back (redeploy metrics-server, fix
  the adapter), or, if the thing it points at has really been removed, delete
  the orphaned APIService:
  `kubectl delete apiservice v1beta1.custom.metrics.k8s.io`. The namespace
  usually finishes on its own within a minute.
- **Operator removed too early:** reinstall the operator (or just its
  controller), let it process its finalizers, then uninstall it again, in the
  right order this time. This is the clean fix, because the finalizer exists so
  the operator can clean up something outside the cluster.
- **Finalizer you have verified is safe to drop:** remove it from that one
  object.

  ```bash
  kubectl patch <kind>/<name> -n my-app --type=merge -p '{"metadata":{"finalizers":null}}'
  ```

  Know what you're skipping: a cloud load balancer, a DNS record, a backup, a
  volume or a bucket may be left behind and keep costing money. Clean that up
  by hand.
- **Last resort: force-finalize the namespace itself.**

  ```bash
  kubectl get ns my-app -o json \
    | jq '.spec.finalizers = []' \
    | kubectl replace --raw "/api/v1/namespaces/my-app/finalize" -f -
  ```

  This removes the namespace object but **not** what was in it. The leftover
  objects stay in etcd and reappear if anyone recreates a namespace with the
  same name. Use it only after steps 2–4, and write down what you left behind.

> **OpenShift:** `oc delete project` goes through the same machinery. Check
> `oc get apiservices` and `oc get clusteroperators` first: a degraded
> operator or an unavailable OpenShift API can block every project deletion in
> the cluster, not just yours. For OLM-installed operators, delete their custom
> resources before you remove the Subscription and CSV.
>
> **RKE2 / Rancher:** if the cluster was imported into Rancher and later
> removed, leftover `controller.cattle.io/...` finalizers on namespaces and
> other objects are a common cause. Remove them only once you're sure the
> Rancher agent is really gone and won't come back to manage the cluster.

## Prevent

- **Uninstall in reverse order:** custom resources first, then the operator,
  then its CRDs. Argo CD and Flux can handle this with sync waves or
  `dependsOn`; for Helm, make it a step in the runbook.
- **Don't run an operator in the namespace it manages resources in**, if you
  ever expect to delete that namespace in one go.
- **Monitor APIServices.** An unavailable `APIService` breaks namespace
  deletion and the garbage collector cluster-wide. Alert on
  `kubectl get apiservices` showing `False`, or the matching
  `aggregator_unavailable_apiservice` metric.
- **Alert on namespaces in `Terminating` for more than 15 minutes.** Nobody
  notices until a pipeline tries to recreate the namespace.

## Related

- [The towel](../towel.md): "Namespace stuck in Terminating"
- [pending-failedscheduling](pending-failedscheduling.md): PVCs that won't bind, the other end of the volume story.
- [openshift-unable-to-validate-against-any-scc](openshift-unable-to-validate-against-any-scc.md): when admission, not deletion, is the problem.
- Agency 42 · [Kubernetes](https://agency42.se/kubernetes) · [OpenShift](https://agency42.se/openshift) · [DevSecOps](https://agency42.se/devops-secops) · [agency42.se](https://agency42.se)
