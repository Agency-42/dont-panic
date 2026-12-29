# HPA not scaling: the autoscaler is waiting for an answer that never comes

**Don't Panic.** A HorizontalPodAutoscaler that won't move is usually doing
exactly what you told it to, or it can't see the numbers it needs. Mostly
Harmless. The answer is almost always in `kubectl describe hpa`, so read that
before you delete anything.

## What you see

```text
$ kubectl -n my-app get hpa
NAME   REFERENCE          TARGETS             MINPODS   MAXPODS   REPLICAS   AGE
web    Deployment/web     <unknown>/70%       2         10        2          12m
```

You may also see `<unknown>/<unknown>` in the TARGETS column. The events say:

```text
Warning  FailedGetResourceMetric  failed to get cpu utilization: unable to get metrics for resource cpu: no metrics returned from resource metrics API
```

Or the metrics look perfectly fine, but the replica count sits still while
traffic climbs (or never comes back down after it drops). Or
`kubectl top pods` answers `error: Metrics API not available`.

## What's going on

Every 15 seconds by default (`--horizontal-pod-autoscaler-sync-period`), the
HPA controller in kube-controller-manager calculates:

```text
desiredReplicas = ceil(currentReplicas * currentMetricValue / desiredMetricValue)
```

It gets those metrics from aggregated APIs: `metrics.k8s.io` for CPU and
memory, `custom.metrics.k8s.io` for Pods and Object metrics, and
`external.metrics.k8s.io` for External metrics. The usual reasons it doesn't
scale:

- **No metrics provider.** Upstream Kubernetes doesn't include metrics-server.
  Without it, or with it broken, `v1beta1.metrics.k8s.io` is missing or
  unavailable. It can also be running and still return nothing, for example
  when it can't reach the kubelets (port 10250) or doesn't trust their
  certificates.
- **Missing resource requests.** A `Utilization` target is usage divided by
  **requests**, not limits. If a container has no request for that resource,
  the HPA can't calculate utilization (`missing request for cpu`). Every
  regular container, sidecars included, needs one, unless the pod sets
  pod-level resources.
- **New pods are still starting.** Give a rollout a short while to report its
  first metrics. If new pods never become ready, fix them first.
- **You hit the limits.** The HPA never goes below `minReplicas` or above
  `maxReplicas`. The `ScalingLimited` condition then reports
  `TooFewReplicas` or `TooManyReplicas`.
- **It's closer than you think, or waiting on purpose.** Within the default
  10 % tolerance the HPA does nothing. The default scale-down
  `stabilizationWindowSeconds` is 300 seconds (scale-up: 0). In
  `spec.behavior`, `policies` limit the speed, and `selectPolicy: Disabled`
  turns off scaling in that direction entirely.
- **Custom or external metrics aren't exposed.** Prometheus having a metric
  doesn't make it available to the HPA. Prometheus Adapter only publishes
  metrics that match its `rules`. KEDA serves trigger metrics through
  `external.metrics.k8s.io`, and its CPU and memory triggers still need the
  resource metrics API. A wrong metric name, selector or trigger credential
  leaves the HPA without data, and a paused `ScaledObject` stops scaling.
- **Something else is fighting over the replicas.** Another HPA on the same
  workload, or a GitOps tool or manifest that keeps reapplying `spec.replicas`.

With several metrics, the HPA picks the *largest* replica recommendation. If
one metric is missing, it errs on the side of caution and usually won't scale
down.

## Confirm it

Replace `my-app` and `web` with your namespace and HPA / Deployment name.

```bash
# 1. What the HPA sees and why it did (or didn't) act
kubectl -n my-app get hpa
kubectl -n my-app describe hpa web
kubectl -n my-app get hpa web -o jsonpath='{range .status.conditions[*]}{.type}{"="}{.status}{"  "}{.reason}{": "}{.message}{"\n"}{end}'

# 2. Bounds, behavior and current replicas of the target
kubectl -n my-app get hpa web -o yaml | sed -n '/^spec:/,/^status:/p'
kubectl -n my-app get deployment web
kubectl -n my-app get pods -l app=web -o wide    # use your own selector

# 3. What each container uses, and what it requests
kubectl -n my-app top pods -l app=web --containers
kubectl -n my-app get deployment web -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{"  requests="}{.resources.requests}{"\n"}{end}'

# 4. The resource metrics API and the service behind it
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl describe apiservice v1beta1.metrics.k8s.io
kubectl get --raw /apis/metrics.k8s.io/v1beta1/namespaces/my-app/pods

# 5. metrics-server itself (upstream install on vanilla Kubernetes)
kubectl -n kube-system get pods -l k8s-app=metrics-server -o wide   # upstream release manifest
kubectl -n kube-system logs deploy/metrics-server --tail=50
```

`NotFound` for the APIService means no metrics provider is registered.
`Available=False` means one is registered but broken; the message usually
names the cause (no endpoints, timeout, certificate).

For custom metrics and KEDA:

```bash
kubectl get apiservices | grep -E 'metrics\.k8s\.io'
kubectl get --raw /apis/custom.metrics.k8s.io/v1beta1
kubectl get --raw /apis/external.metrics.k8s.io/v1beta1

# Prometheus Adapter (name and namespace depend on your install)
kubectl -n kube-system logs deploy/prometheus-adapter --tail=50

# KEDA (only if installed)
kubectl -n my-app get scaledobjects
kubectl -n my-app describe scaledobject <scaledobject>
kubectl -n keda logs deploy/keda-operator-metrics-apiserver --tail=50
```

The metric name in the HPA must appear in the discovery list for that API.
Also compare `spec.scaleTargetRef` with the actual workload: a Deployment, a
StatefulSet and a name with a typo are three different things to the universe.

## Fix

- **metrics-server missing:** on vanilla Kubernetes, install it from the
  [metrics-server releases](https://github.com/kubernetes-sigs/metrics-server#installation).
  On OpenShift and RKE2, use the built-in component instead (see below).

  ```bash
  kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
  ```

- **metrics-server broken:** fix its pod first (see
  [crashloopbackoff](crashloopbackoff.md),
  [imagepullbackoff](imagepullbackoff.md)). For `x509` errors, fix the
  certificate or the APIService `caBundle` (see
  [x509-certificate-has-expired](x509-certificate-has-expired.md)) rather than
  permanently disabling TLS verification with `--kubelet-insecure-tls`. For
  timeouts, allow traffic to the kubelet port and to the metrics-server pods.
- **Missing requests:** set requests from measured usage. If you need an
  immediate change, patch the Deployment, but make the same change in your
  source manifest afterwards. This triggers a rollout.

  ```bash
  kubectl -n my-app set resources deployment/web -c app --requests=cpu=200m,memory=256Mi
  ```

  Alternatively, use `target.type: AverageValue` with `averageValue`, which
  compares raw usage and doesn't need a request. Setting sensible requests is
  still the better habit. Native sidecars live under
  `spec.template.spec.initContainers`, so check those too.
- **At the maximum or minimum:** raise `maxReplicas` if the cluster can take
  the load, or adjust `minReplicas`. Here's a complete example:

  ```yaml
  apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    name: web
    namespace: my-app
  spec:
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: web
    minReplicas: 2
    maxReplicas: 10
    metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    behavior:
      scaleUp:
        stabilizationWindowSeconds: 0
        selectPolicy: Max
        policies:
        - type: Pods
          value: 4
          periodSeconds: 60
      scaleDown:
        stabilizationWindowSeconds: 300
        selectPolicy: Max
        policies:
        - type: Percent
          value: 50
          periodSeconds: 60
  ```

  Apply it with `kubectl apply -f hpa.yaml`. The scale-up policy above allows
  at most 4 new pods every 60 seconds.

- **Stuck on behavior:** shorten an excessive `stabilizationWindowSeconds`,
  raise overly strict `policies`, or re-enable a direction disabled with
  `selectPolicy: Disabled`. Check that the target is realistic too: if users
  are waiting on requests while CPU barely moves, CPU is the wrong metric and
  a custom metric fits better.
- **Prometheus Adapter:** add or correct the adapter rule, check that
  Prometheus itself returns the series, and check the adapter logs for query
  and permission errors. Match the HPA's metric `type` to where the metric is
  published (`Pods`, `Object` or `External`).
- **KEDA:** read the `ScaledObject` conditions and fix the failing trigger
  or its `TriggerAuthentication`. To pause scaling, KEDA uses the
  `autoscaling.keda.sh/paused: "true"` or
  `autoscaling.keda.sh/paused-replicas` annotation; remove any pause you no
  longer need. Change scaling settings on the `ScaledObject`, not on the HPA
  that KEDA created from it.
- **Competing scalers:** leave one HPA per workload. With Argo CD or another
  GitOps tool, omit `spec.replicas` from the Deployment or tell the tool to
  ignore differences in that field.
- **HPA scaled, but the pods aren't running:** the HPA did its job. If new pods
  are `Pending`, see [pending-failedscheduling](pending-failedscheduling.md).
  If no pods exist, check `kubectl -n my-app describe rs` for quota or
  admission errors (see [admission-webhook-timeout](admission-webhook-timeout.md)).

> **OpenShift:** resource metrics come from the built-in monitoring stack in
> `openshift-monitoring`, managed by the Cluster Monitoring Operator. Since
> OpenShift 4.16 that stack runs its own metrics-server; earlier versions used
> Prometheus Adapter. Don't install a second one. Check
> `oc get clusteroperator monitoring`,
> `oc get apiservice v1beta1.metrics.k8s.io -o jsonpath='{.spec.service}{"\n"}'`
> and `oc -n openshift-monitoring get pods`, and read usage with
> `oc adm top pods -n my-app --containers` or `oc adm top nodes`. The
> APIService names the namespace and service to investigate. For custom
> metrics, see whether the Custom Metrics Autoscaler Operator (KEDA) is in use.
>
> **RKE2:** metrics-server ships as the `rke2-metrics-server` chart in
> `kube-system`. Check `kubectl -n kube-system get helmcharts,deployments | grep metrics-server`
> and `kubectl -n kube-system logs deploy/rke2-metrics-server --tail=50`.
> If it's missing, look for `disable:` entries with `rke2-metrics-server` in
> `/etc/rancher/rke2/config.yaml` or a `.skip` file in
> `/var/lib/rancher/rke2/server/manifests/`. Customize it with a
> `HelmChartConfig` named `rke2-metrics-server`, because RKE2 owns the
> packaged manifest.

## Prevent

- Set CPU and memory requests on every container, including sidecars, and
  enforce defaults with a `LimitRange` per namespace.
- Load-test new HPAs, both up and down, and write down how long each should
  take. Five minutes of scale-down delay is the default, not a bug.
- Alert on `kube_horizontalpodautoscaler_status_current_replicas` reaching
  `kube_horizontalpodautoscaler_spec_max_replicas` (kube-state-metrics), and
  on the HPA `ScalingActive` condition being false.
- Monitor the availability of the metrics `APIService`s and the certificates
  they depend on.
- Keep autoscaling configuration in one place, and let only the autoscaler own
  the replica count.

## Related

- [The towel](../towel.md): "HPA not scaling"
- [pending-failedscheduling](pending-failedscheduling.md): when new replicas have nowhere to go
- [oomkilled](oomkilled.md): sizing memory requests and limits from real usage
- [namespace-stuck-terminating](namespace-stuck-terminating.md): when a broken metrics APIService blocks namespace deletion
- [Kubernetes docs: Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- Agency 42 · [Kubernetes](https://agency42.se/kubernetes) · [OpenShift](https://agency42.se/openshift) · [Rancher](https://agency42.se/rancher) · [agency42.se](https://agency42.se)
