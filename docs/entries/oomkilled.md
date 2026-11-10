# OOMKilled: the container ate all its memory

**Don't Panic.** `OOMKilled` means the Linux kernel stopped your container
because it went over its memory limit. Kubernetes didn't make that decision;
the kernel did, and the kubelet just reports it. Usually either the limit is too
low for real traffic or the app keeps growing. Sometimes the runtime inside the
container doesn't know the limit exists at all.

> Longer walkthrough (planned): https://agency42.se/en/dont-panic/oomkilled

## What you see

```text
NAME                      READY   STATUS      RESTARTS      AGE
my-app-6f7b9c8d4-q8zvn    0/1     OOMKilled   3 (12s ago)   9m
```

```text
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
```

The status may flip between `OOMKilled`, `Running` and `CrashLoopBackOff` as the
container restarts. Exit code `137` is 128 + 9: the process got `SIGKILL`, with
no chance to log anything or shut down cleanly. That's why the app logs often end
mid-sentence.

A different but related case: the whole pod shows `Evicted` with
`The node was low on resource: memory`. Then the **node** ran short and the
kubelet removed pods to protect itself. The container didn't hit its own limit.
Both cases are covered below.

## What's going on

Each container's memory limit becomes a cgroup limit on the node. When the
processes in the container try to use more than that, the kernel's OOM killer
picks a process and kills it. On cgroup v2 nodes with Kubernetes 1.28 or newer,
the kubelet asks the kernel to kill the whole container as a group, so a worker
process that blows up takes its parent with it.

What counts towards the limit is more than your heap:

| What grows | Typical sign |
|---|---|
| A real leak | Memory climbs steadily over hours or days, then a kill. Repeat. |
| Normal peak load | Kills cluster around traffic peaks, batch jobs or big requests |
| The runtime doesn't see the limit | JVM, Node.js or another runtime sizes its heap from the node's memory, not the container's |
| `emptyDir` with `medium: Memory` (tmpfs) | Files written there count as container memory |
| Many processes or threads | Worker pools, forks or sidecars all share the same limit if they're in one container |
| Page cache under pressure | Heavy file I/O raises the working set, which the kubelet watches for eviction |

Node-level eviction is a different mechanism. When available memory on the node
falls below the eviction threshold (by default `memory.available<100Mi`), the
kubelet evicts pods, starting with those using the most memory above their
**requests**. `BestEffort` pods (no requests or limits) go first, `Burstable`
next, `Guaranteed` (requests equal limits) last. If the node runs out before the
kubelet can react, the kernel's system-wide OOM killer steps in, and that can hit
any process on the node.

Not the same thing, so not this entry: a container that exits with code `1` or
a probe failure (see [crashloopbackoff](crashloopbackoff.md)), and `Pending` pods
that never get a node because their memory **requests** don't fit anywhere
(see [pending-failedscheduling](pending-failedscheduling.md)).

## Confirm it

Replace `my-app` / `<pod>` / `<container>` with your namespace, pod and container.

```bash
# 1. Was it really OOMKilled, and which container?
kubectl -n my-app get pod <pod> -o jsonpath='{range .status.containerStatuses[*]}{.name}{"  "}{.lastState.terminated.reason}{"  "}{.lastState.terminated.exitCode}{"  "}{.restartCount}{"\n"}{end}'

# 2. What are the requests and limits?
kubectl -n my-app get pod <pod> -o jsonpath='{range .spec.containers[*]}{.name}{"  "}{.resources}{"\n"}{end}'
kubectl -n my-app get pod <pod> -o jsonpath='{.status.qosClass}{"\n"}'

# 3. Did a LimitRange give it a default limit nobody chose?
kubectl -n my-app get limitrange -o yaml

# 4. How much is it using right now (needs metrics-server)?
kubectl -n my-app top pod <pod> --containers

# 5. The last words before the kill, if any
kubectl -n my-app logs <pod> -c <container> --previous | tail -50
```

Evicted instead? Look at the node:

```bash
kubectl -n my-app get pods --field-selector=status.phase=Failed     # Evicted pods linger as Failed
kubectl describe node <node-name> | grep -A8 -E 'Conditions|Allocated resources'
kubectl get events -A --field-selector reason=Evicted --sort-by=.lastTimestamp
```

The kernel log on the node names the victim and the cgroup:

```bash
kubectl debug node/<node-name> -it --image=busybox:1.36 -- sh
# inside the debug pod (node filesystem is mounted at /host):
chroot /host journalctl -k --since "1 hour ago" | grep -i -E 'oom|killed process'
# delete the debug pod when you're done
```

With Prometheus, these show the pattern over time:
`container_memory_working_set_bytes{namespace="my-app", container!=""}` compared
with `kube_pod_container_resource_limits{resource="memory"}`, and
`increase(container_oom_events_total[1h])` (from cAdvisor, if your setup exposes it).

## Fix

- **Limit too low for real load:** set the limit from measured peak usage plus
  headroom (start around 20–30 %), not from a guess. For memory, setting
  `requests` equal to `limits` is the safe default: the scheduler then reserves
  what the container can really use.

  ```yaml
  resources:
    requests:
      memory: 768Mi
    limits:
      memory: 768Mi
  ```

- **The runtime ignores the limit:** tell it how much it may use.
  - JVM (11+): `-XX:MaxRAMPercentage=75` instead of a fixed `-Xmx` copied from a VM.
  - Node.js: `--max-old-space-size=<MiB>`, roughly 75 % of the limit.
  - Go (1.19+): set `GOMEMLIMIT` a bit below the limit so the GC works harder before the kernel steps in.
  - Python and others: cap worker counts (Gunicorn `--workers`, Celery concurrency) to fit the limit.
- **A leak:** raising the limit only buys time. Take a heap dump or profile
  before the kill (JVM `-XX:+HeapDumpOnOutOfMemoryError` to a volume, Go `pprof`,
  Node.js `--heapsnapshot-near-heap-limit`), then fix the code.
- **tmpfs `emptyDir`:** set `sizeLimit` on the volume and count it in the
  container's memory limit, or switch to disk-backed `emptyDir`.
- **Node pressure and evictions:** give workloads real memory requests so the
  scheduler stops overpacking nodes, reserve memory for the system and kubelet
  (`--system-reserved`, `--kube-reserved`), and add nodes or move heavy pods if
  the node is simply full.

After changing resources, roll out and watch:

```bash
kubectl -n my-app rollout restart deploy/my-app
kubectl -n my-app get pods -w
```

## Prevent

- Require memory requests and limits on every workload with a namespace
  `LimitRange` and an admission policy (Kyverno, Gatekeeper or OpenShift's
  defaults), so nothing runs as `BestEffort` by accident.
- Run the Vertical Pod Autoscaler in recommendation mode (`updateMode: "Off"`)
  to get suggested requests from real usage, and review them like any other change.
- Load test with production-like data and watch the working set, not just the heap.
- Alert before the kill, for example when the working set stays above 90 % of
  the limit, and after it with kube-state-metrics:
  `increase(kube_pod_container_status_restarts_total[15m]) > 0 and on(namespace, pod, container) kube_pod_container_status_last_terminated_reason{reason="OOMKilled"} == 1`.
- Keep one main process per container, so sidecars and workers don't fight over
  the same limit.

## Notes for OpenShift / RKE2

**OpenShift 4.x:** the commands work with `oc`. Project templates often add a
`LimitRange` with default limits, so check `oc get limitrange -n my-app` before
assuming someone chose that number. Node kernel logs:

```bash
oc debug node/<node-name> -- chroot /host journalctl -k --since "1 hour ago" | grep -i oom
oc adm top pods -n my-app --containers
```

System and kubelet reservations are set through a `KubeletConfig` (or
`autoSizingReserved: true`) per MachineConfigPool. Changes roll out node by node
via the Machine Config Operator, so check `oc get mcp` afterwards.

**RKE2:** kubelet reservations and eviction thresholds go in
`/etc/rancher/rke2/config.yaml`, followed by a restart of `rke2-server` or
`rke2-agent` on each node:

```yaml
kubelet-arg:
  - "system-reserved=memory=1Gi"
  - "kube-reserved=memory=1Gi"
  - "eviction-hard=memory.available<500Mi"
```

Pick values that fit your node size. On the node, `journalctl -k | grep -i oom`
shows kernel kills and `journalctl -u rke2-agent` (or `rke2-server`) shows
kubelet evictions.

## Related

- [The towel](../towel.md): "Pod won't start / keeps restarting"
- [crashloopbackoff](crashloopbackoff.md): exit codes, probes and other reasons for restarts
- [kubernetes-best-practices](https://github.com/Agency-42/kubernetes-best-practices): namespace baseline with ResourceQuota and LimitRange
- Agency 42 · [Kubernetes](https://agency42.se/kubernetes) · [Rancher / RKE2](https://agency42.se/rancher) · [DevSecOps](https://agency42.se/devops-secops) · [agency42.se](https://agency42.se)
