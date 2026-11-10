# Pending / FailedScheduling: the pod has nowhere to go

**Don't Panic.** A pod stuck in `Pending` with a `FailedScheduling` event hasn't
crashed. It hasn't even started. The scheduler looked at every node, found none
that fits, and wrote down exactly why. Your job is to read that sentence slowly.

## What you see

```text
NAME                      READY   STATUS    RESTARTS   AGE
my-app-7d9f8b6c5-x2lkp    0/1     Pending   0          14m
```

```text
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  2m    default-scheduler  0/4 nodes are available: 1 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: }, 3 Insufficient memory. preemption: 0/4 nodes are available: 1 Preemption is not helpful for scheduling, 3 No preemption victims found for incoming pod.
```

`RESTARTS` stays at `0` and there are no logs, because no container exists yet.
The message is a tally: every node is counted once, under the first reason it
was rejected for. Add the numbers up and they match the node count.

Two look-alikes that are **not** this entry:

- `Pending` with a node already assigned (`kubectl get pod -o wide` shows a
  `NODE`) and status `ContainerCreating` or `ImagePullBackOff`. Scheduling
  worked; the problem is on the node. See [imagepullbackoff](imagepullbackoff.md)
  or check volume mount and CNI events.
- No pod at all, just a Deployment with `0/3` ready. Then the ReplicaSet couldn't
  create pods (quota, admission, SCC). Look at `kubectl describe rs`, and on
  OpenShift see [openshift-unable-to-validate-against-any-scc](openshift-unable-to-validate-against-any-scc.md).

## What's going on

The scheduler filters nodes, then scores the ones that are left. If the filter
leaves zero nodes, the pod waits and the scheduler retries when something in the
cluster changes. The usual reasons, as they appear in the message:

| Message fragment | What it means |
|---|---|
| `Insufficient cpu` / `Insufficient memory` | The pod's **requests** don't fit in what's left of any node's allocatable. Actual usage doesn't matter; requests do. |
| `had untolerated taint {...}` | The node is tainted (control plane, GPU, dedicated pool, `NoSchedule` after a problem) and the pod has no matching toleration. |
| `didn't match Pod's node affinity/selector` | `nodeSelector` or `nodeAffinity` asks for a label no (free) node has. Typos in labels live here. |
| `didn't match pod affinity rules` / `didn't match pod anti-affinity rules` | Required (anti-)affinity can't be satisfied, often "one replica per node" with more replicas than nodes. |
| `didn't match pod topology spread constraints` | `whenUnsatisfiable: DoNotSchedule` with too few zones or nodes for the skew you asked for. |
| `pod has unbound immediate PersistentVolumeClaims` | The PVC is `Pending` itself: no StorageClass, no default StorageClass, or the provisioner failed. |
| `had volume node affinity conflict` | The PV lives in one zone (or on one node, for local volumes) and the pod can't go there. |
| `Too many pods` | The node hit its `maxPods` limit (110 by default), even though CPU and memory look free. |
| `node(s) were unschedulable` | The node is cordoned (`SchedulingDisabled`), e.g. left over from a drain. |
| `didn't have free ports for the requested pod ports` | `hostPort` is already taken on that node. |

Special cases:

- **No `FailedScheduling` event at all.** Check `spec.schedulerName`. If it
  names a scheduler that isn't running, nobody is looking at the pod. If the
  default scheduler is down, every new pod in the cluster waits.
- **Status `SchedulingGated`.** The pod has `spec.schedulingGates` and the
  scheduler ignores it on purpose until a controller removes the gate.
- **Cluster Autoscaler or Karpenter is installed** and the pod still waits: look
  for `NotTriggerScaleUp` events. The new node would also fail the same filter
  (wrong instance size, missing label or taint in the node group, zone of the PV).

## Confirm it

Replace `my-app` / `<pod>` with your namespace and pod.

```bash
# 1. The scheduler's own explanation
kubectl -n my-app describe pod <pod> | sed -n '/Events:/,$p'
kubectl -n my-app get events --field-selector involvedObject.name=<pod>,reason=FailedScheduling

# 2. What the pod asks for: requests, selectors, tolerations, affinity, spread, scheduler
kubectl -n my-app get pod <pod> -o jsonpath='{range .spec.containers[*]}{.name}{"  "}{.resources.requests}{"\n"}{end}'
kubectl -n my-app get pod <pod> -o yaml | grep -n -A12 -E 'nodeSelector|affinity|tolerations|topologySpreadConstraints|schedulerName|schedulingGates'

# 3. What the nodes offer: taints, labels, cordons, room left
kubectl get nodes                      # SchedulingDisabled = cordoned
kubectl get nodes -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints[*].key,EFFECT:.spec.taints[*].effect'
kubectl get nodes --show-labels
kubectl describe nodes | grep -A8 'Allocated resources'

# 4. Storage: is the PVC bound?
kubectl -n my-app get pvc
kubectl -n my-app describe pvc <pvc-name> | sed -n '/Events:/,$p'
kubectl get storageclass

# 5. Pod count per node (for "Too many pods")
kubectl get pods -A --field-selector=status.phase=Running -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort | uniq -c
kubectl get node <node> -o jsonpath='{.status.allocatable.pods}{"\n"}'
```

`Allocated resources` shows requests as a percentage of allocatable. A node at
40 % CPU usage can still be at 98 % of requested CPU, and then it's full as far
as the scheduler is concerned.

## Fix

Match the fix to the reason in the message, not to the first idea:

- **Insufficient cpu/memory:** lower the requests to what the app really needs
  (measure first, see [oomkilled](oomkilled.md) for memory), free up capacity by
  right-sizing other workloads, or add nodes. A single request bigger than any
  node's allocatable will never fit, no matter how many nodes you add.
- **Untolerated taint:** decide whether the pod *should* run there. If yes, add a
  matching toleration. If the taint is a leftover (`node.kubernetes.io/unreachable`
  on a node that recovered, a manual taint), remove it:

  ```bash
  kubectl taint nodes <node> <key>[:<effect>]-
  ```

- **Selector / affinity:** fix the label or the selector so they match. Prefer
  `preferredDuringSchedulingIgnoredDuringExecution` over `required...` unless the
  constraint is real (licence, hardware, data locality).
- **Anti-affinity or topology spread:** have at least as many nodes or zones as
  the rule needs, or relax it (`whenUnsatisfiable: ScheduleAnyway`, preferred
  anti-affinity).
- **Unbound PVC:** set a default StorageClass or name one in the PVC, then check
  the CSI provisioner's logs. Use `volumeBindingMode: WaitForFirstConsumer` for
  zonal storage so the volume is created where the pod lands.
- **Cordoned node:** if the maintenance is done, `kubectl uncordon <node>`.
- **Too many pods:** add nodes, or raise `maxPods` only if your CNI's IP
  allocation per node supports it.

Then watch it get placed:

```bash
kubectl -n my-app get pods -o wide -w
```

## Prevent

- Set requests from measured usage and review them regularly (VPA in
  recommendation mode helps). Inflated requests are the most common cause of
  "the cluster is full" while the nodes sit idle.
- Keep some headroom: an autoscaler with node groups that match your taints,
  labels and zones, or a low-priority placeholder deployment that gets preempted
  when real work arrives.
- Use `PriorityClass` for workloads that must win when capacity is tight.
- Alert on pods that stay `Pending` (kube-state-metrics):
  `sum by (namespace) (kube_pod_status_phase{phase="Pending"}) > 0` for 10–15 minutes.
- After every drain, check `kubectl get nodes` for `SchedulingDisabled`.

## Notes for OpenShift / RKE2

**OpenShift 4.x:** the commands work with `oc`. Projects can have a default node
selector (`openshift.io/node-selector` annotation on the namespace, or the
cluster-wide default in `schedulers.config.openshift.io/cluster`). It's merged
with the pod's selector, so a pod can ask for nothing and still be restricted:

```bash
oc get namespace my-app -o jsonpath='{.metadata.annotations.openshift\.io/node-selector}{"\n"}'
oc get scheduler cluster -o jsonpath='{.spec.defaultNodeSelector}{"\n"}'
oc get machinesets -n openshift-machine-api   # scale a MachineSet to add workers
```

Infra and storage nodes (`node-role.kubernetes.io/infra`, ODF) are usually
tainted, so ordinary workloads won't land there by design.

**RKE2:** server nodes are not tainted by default. If you added
`node-taint: ["CriticalAddonsOnly=true:NoExecute"]` in
`/etc/rancher/rke2/config.yaml`, only pods with that toleration run on servers,
so small clusters can suddenly run out of room for workloads. RKE2 doesn't
create a StorageClass for you, so until you install a CSI driver or the
local-path provisioner, every PVC stays `Pending`.

## Related

- [The towel](../towel.md): "Pod stuck in Pending"
- [oomkilled](oomkilled.md): sizing memory requests and limits from real usage
- [imagepullbackoff](imagepullbackoff.md): when the pod got a node but the image won't pull
- [kubernetes-best-practices](https://github.com/Agency-42/kubernetes-best-practices): namespace baseline with ResourceQuota and LimitRange
- Agency 42 · [Kubernetes](https://agency42.se/kubernetes) · [Rancher / RKE2](https://agency42.se/rancher) · [DevSecOps](https://agency42.se/devops-secops) · [agency42.se](https://agency42.se)
