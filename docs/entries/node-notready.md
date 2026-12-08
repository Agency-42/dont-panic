# Node NotReady: the kubelet stopped checking in

**Don't Panic.** `NotReady` doesn't mean the machine is dead. It means the
control plane has stopped getting good news from the node's kubelet. Sometimes
the node is fine and the network between them isn't. Find out which before you
reboot anything.

## What you see

```text
$ kubectl get nodes
NAME       STATUS     ROLES    AGE   VERSION
worker-2   NotReady   <none>   41d   v1.30.4
```

About five minutes later the pods on that node go to `Terminating` or
`Unknown` and get recreated elsewhere (if there's room, see
[pending-failedscheduling](pending-failedscheduling.md)). StatefulSet pods often
*don't* move, and sit there waiting.

## What's going on

Every kubelet renews a `Lease` in `kube-node-lease` and reports node
conditions. The node lifecycle controller watches both:

- **No heartbeat** within the grace period (`--node-monitor-grace-period`,
  about 40–50 seconds depending on version): `Ready` becomes `Unknown` with
  *"Kubelet stopped posting node status"*. The kubelet is down, can't reach the
  API server, or the machine is gone.
- **Heartbeat, but the kubelet itself reports `Ready=False`**, with a reason
  in the message: the container runtime is down, *"PLEG is not healthy"*
  (runtime too slow or hung), or *"network plugin is not ready: cni config
  uninitialized"* (the CNI pods on that node aren't running).

The node then gets the `node.kubernetes.io/not-ready` or `unreachable` taint.
Pods tolerate it for 300 seconds by default, then get evicted. That's the
five-minute delay.

The usual culprits:

- **The kubelet or container runtime has crashed or won't start** (bad config
  after a change, an upgrade gone wrong, `containerd` / CRI-O hung).
- **The node ran out of something.** A full disk under `/var/lib/kubelet` or
  `/var/lib/containerd`, memory so tight that the kernel OOM killer hit the
  kubelet, or no PIDs left.
- **The CNI pod on that node is broken** (Calico, Cilium, Canal, OVN-Kubernetes).
- **Network or certificates between node and API server:** a firewall change,
  a load balancer in front of the API, an expired kubelet client cert, or a
  clock that drifted (see [x509-certificate-has-expired](x509-certificate-has-expired.md)).

## Confirm it

```bash
# 1. The node's own story: Conditions and the most recent events
kubectl describe node worker-2 | sed -n '/Conditions:/,/Addresses:/p'
kubectl get events -A --field-selector involvedObject.name=worker-2 --sort-by=.lastTimestamp | tail

# 2. When did it last check in?
kubectl get lease worker-2 -n kube-node-lease -o jsonpath='{.spec.renewTime}{"\n"}'

# 3. Is the CNI pod on that node healthy?
kubectl get pods -A -o wide --field-selector spec.nodeName=worker-2 | grep -Ei 'calico|cilium|canal|flannel|ovn'
```

If you can reach the node (SSH or console):

```bash
sudo systemctl status kubelet containerd        # or crio
sudo journalctl -u kubelet -n 100 --no-pager
sudo crictl ps | head                           # does the runtime answer at all?
df -h /var/lib/kubelet /var/lib/containerd; df -i /var
free -m; dmesg -T | grep -i -E 'oom|killed process' | tail
ls /etc/cni/net.d/                              # empty = CNI never configured
curl -sk https://<api-server>:6443/healthz; echo  # can the node reach the API?
sudo openssl x509 -noout -enddate -in /var/lib/kubelet/pki/kubelet-client-current.pem
```

`Unknown` plus a node that answers SSH fine points to the kubelet or the path
to the API. `False` with a message tells you exactly where to look.

## Fix

- **Take it out of rotation first** if it's flapping:
  `kubectl cordon worker-2`. That stops new pods, and you can work in peace.
- **Kubelet or runtime down:** read the journal *before* restarting, then fix
  the cause and run `sudo systemctl restart containerd kubelet`. A config typo
  will just crash it again.
- **Disk full:** prune unused images (`sudo crictl rmi --prune`), clear old
  logs, find what filled the disk (usually logs or an `emptyDir`) and set
  limits on it.
- **CNI:** check the logs of the CNI pod on that node and delete it so the
  DaemonSet recreates it. If `/etc/cni/net.d` is empty, the CNI never got
  installed on that node.
- **Expired kubelet cert:** check for pending CSRs (`kubectl get csr`), verify
  that they really come from your node, and approve them with
  `kubectl certificate approve <csr>`.
- **The node is truly gone:** StatefulSet pods and their volumes stay tied to
  it until Kubernetes knows it's safe. Delete the Node object
  (`kubectl delete node worker-2`), or, if it might come back, add the
  out-of-service taint once you're sure it's powered off:
  `kubectl taint node worker-2 node.kubernetes.io/out-of-service=nodeshutdown:NoExecute`.
  Doing that while the node is still running can mount the same volume twice.

> **OpenShift:** read the logs without SSH with
> `oc adm node-logs worker-2 -u kubelet` (and `-u crio`). `oc debug node/worker-2`
> works only if the node can still start pods. After a cluster has been shut
> down for a while, nodes often come back `NotReady` because of pending CSRs:
> `oc get csr`, then `oc adm certificate approve` after you have checked them.
> A `MachineHealthCheck` can replace failed workers automatically on IPI
> clusters.
>
> **RKE2:** the kubelet runs under `rke2-agent` (or `rke2-server`), so start
> with `journalctl -u rke2-agent`. Kubelet logs are in
> `/var/lib/rancher/rke2/agent/logs/kubelet.log`, and `crictl` needs
> `CRI_CONFIG_FILE=/var/lib/rancher/rke2/agent/etc/crictl.yaml` and the binaries
> in `/var/lib/rancher/rke2/bin`.

## Prevent

- **Reserve resources for the system:** set `kubeReserved`, `systemReserved`
  and eviction thresholds so workloads can't squeeze out the kubelet and runtime.
- **Set limits on logs and images:** container log rotation, image garbage
  collection thresholds, and a separate partition for `/var/lib/containerd`
  when you can.
- **Alert before users notice:** on `kube_node_status_condition{condition="Ready",status="true"} == 0`
  for 5 minutes, and on disk/memory/PID pressure conditions.
- **Make losing a node boring:** at least three nodes per pool, topology
  spread and PodDisruptionBudgets, and automatic replacement (Cluster API,
  MachineHealthCheck, or your cloud's node auto-repair).
- **Keep kubelet certificate rotation on**, and have an approver for server
  CSRs where your distribution needs one.

## Related

- [The towel](../towel.md): "Node NotReady"
- [oomkilled](oomkilled.md): when memory pressure hits the pods before it hits the node.
- [pending-failedscheduling](pending-failedscheduling.md): where evicted pods end up when there's no room.
- Agency 42 · [Kubernetes](https://agency42.se/kubernetes) · [OpenShift](https://agency42.se/openshift) · [Rancher](https://agency42.se/rancher) · [agency42.se](https://agency42.se)
