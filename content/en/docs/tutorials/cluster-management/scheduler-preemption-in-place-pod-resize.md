---
title: Scheduler Preemption for In-Place Pod Resize
content_type: tutorial
weight: 50
min-kubernetes-server-version: v1.38
---

<!-- overview -->

{{< feature-state feature_gate_name="InPlacePodVerticalScalingSchedulerPreemption" >}}

This tutorial demonstrates how `kube-scheduler` preempts lower-priority Pods on
a node to free capacity for a higher-priority Pod whose in-place resize request
is `Deferred`. You also test opting a node out of resize-triggered preemption
using `spec.podPreemptionPolicy.disableResizePreemption` and inspect the
resulting `FailedScheduling` warning events.

<!-- lessoncontent -->

## {{% heading "objectives" %}}

- Create a local Kubernetes cluster running v1.38 or later where scheduler
  preemption for in-place Pod resize is enabled by default.
- Deploy high- and low-priority Pods that leave limited allocatable CPU
  headroom on the node.
- Disable resize preemption on the node and observe `ResizeDeferred` and
  `FailedScheduling` warning events when requesting an in-place CPU scale-up.
- Re-enable resize preemption on the node and verify that `kube-scheduler`
  preempts the lower-priority Pod while Kubelet actuates the resize in place
  with zero container restarts.

## {{% heading "prerequisites" %}}

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

- Both the control plane (`kube-apiserver`, `kube-scheduler`) and worker node
  Kubelets must run Kubernetes **v1.38** or later, where the
  `InPlacePodVerticalScalingSchedulerPreemption` feature gate is enabled by
  default.
- To follow the local single-node setup below, install
  [`kind`](https://kind.sigs.k8s.io/). (You can also run the manifests on any
  single-node v1.38+ cluster by adjusting the node name and CPU requests.)

## 1. Create a local cluster

Create a single-node [`kind`](https://kind.sigs.k8s.io/) cluster using a
Kubernetes v1.38 node image:

```shell
kind create cluster --image kindest/node:v1.38.0
```

{{< note >}}
Make sure the node image corresponds to Kubernetes **v1.38** or later (such as
`kindest/node:v1.38.0`), which runs both the control plane and Kubelet at v1.38
where `InPlacePodVerticalScalingSchedulerPreemption` is enabled by default. (If
you are using another cluster setup, both the control plane and worker nodes
should be on v1.38 or later.)
{{< /note >}}

Verify the node's allocatable CPU:

```shell
kubectl get nodes -o custom-columns=NAME:.metadata.name,ALLOCATABLE_CPU:.status.allocatable.cpu
```

In an 8-core local environment, the output looks like:

```shell
NAME                 ALLOCATABLE_CPU
kind-control-plane   8
```

On a `kind` node, `kube-system` Pods already request roughly `1` CPU (`950m`).
Setting the two demo Pods to `7` of `8` allocatable CPUs leaves about `1` CPU of
raw node capacity, which is just enough headroom after system Pods to schedule
both Pods while deferring a `+2` CPU resize. If your local machine exposes a
different number of CPU cores, adjust the CPU requests in the manifest below so
the two demo Pods leave roughly `1` CPU of raw allocatable capacity.

## 2. Deploy PriorityClasses and workloads

Save the following manifest as `preemption-demo.yaml`. It creates
`high-priority` and `low-priority` PriorityClasses and deploys two Pods
requesting `7` of `8` allocatable CPUs (leaving roughly `1` CPU of raw node
capacity for `kube-system` Pods, with no room for a `+2` CPU resize):

```yaml
# preemption-demo.yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
description: "High priority workload"
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: low-priority
value: 1000
globalDefault: false
description: "Low priority workload"
---
apiVersion: v1
kind: Pod
metadata:
  name: low-priority-pod
spec:
  priorityClassName: low-priority
  containers:
  - name: worker
    image: nginx
    resources:
      requests:
        cpu: "3"
        memory: "500Mi"
      limits:
        cpu: "3"
        memory: "500Mi"
---
apiVersion: v1
kind: Pod
metadata:
  name: high-priority-pod
spec:
  priorityClassName: high-priority
  containers:
  - name: app
    image: nginx
    resources:
      requests:
        cpu: "4"
        memory: "1Gi"
      limits:
        cpu: "4"
        memory: "1Gi"
```

Apply the manifest and wait until both Pods are `Running`:

```shell
kubectl apply -f preemption-demo.yaml
kubectl get pods
```

Output:

```shell
NAME                READY   STATUS    RESTARTS   AGE
high-priority-pod   1/1     Running   0          10s
low-priority-pod    1/1     Running   0          10s
```

## 3. Test node-level policy and `FailedScheduling` warning events

Before allowing preemption, temporarily disable resize preemption on the node
to observe the `FailedScheduling` warning event:

```shell
kubectl patch node kind-control-plane --patch \
  '{"spec":{"podPreemptionPolicy":{"disableResizePreemption":["demo-override"]}}}'
```

Now request an in-place CPU scale-up on `high-priority-pod` from `4` to `6` CPU
(+2 CPU delta, exceeding the remaining allocatable CPU headroom):

```shell
kubectl patch pod high-priority-pod --subresource resize --patch \
  '{"spec":{"containers":[{"name":"app","resources":{"requests":{"cpu":"6"},"limits":{"cpu":"6"}}}]}}'
```

Inspect the events on `high-priority-pod`:

```shell
kubectl get events --field-selector involvedObject.name=high-priority-pod
```

You will see `ResizeDeferred` from the Kubelet followed by a `FailedScheduling`
warning event from `kube-scheduler` scoped strictly to the assigned node, while
`low-priority-pod` remains untouched and `high-priority-pod` stays
`PodScheduled=True`:

```shell
LAST SEEN   TYPE      REASON             OBJECT                  MESSAGE
5s          Warning   ResizeDeferred     pod/high-priority-pod   Pod resize OutOfcpu: ...
4s          Warning   FailedScheduling   pod/high-priority-pod   0/1 nodes are available: 1 node had resize preemption disabled. preemption: 0/1 nodes are available: 1 Preemption is not helpful for pod resize.
```

## 4. Re-enable resize preemption and observe automatic actuation

Remove the node-level override so `kube-scheduler` automatically re-evaluates
the queued deferred resize:

```shell
kubectl patch node kind-control-plane --type=merge --patch \
  '{"spec":{"podPreemptionPolicy":null}}'
```

Inspect the events on `low-priority-pod` to confirm preemption:

```shell
kubectl get events --field-selector involvedObject.name=low-priority-pod
```

Output:

```shell
LAST SEEN   TYPE     REASON      OBJECT                 MESSAGE
4s          Normal   Preempted   pod/low-priority-pod   Preempted by pod <high-priority-pod-uid> on node kind-control-plane
4s          Normal   Killing     pod/low-priority-pod   Stopping container worker
```

Once `low-priority-pod` terminates and frees capacity, the Kubelet accepts the
resize (setting `PodResizeInProgress` and clearing `PodResizePending`, along
with `SchedulerEvaluationCompleted` if set by `kube-scheduler`) and actuates
the change. Verify the resize events and the newly allocated CPU on
`high-priority-pod`:

```shell
kubectl get events --field-selector involvedObject.name=high-priority-pod
```

Output (initial scheduling and earlier events omitted for brevity):

```shell
LAST SEEN   TYPE      REASON             OBJECT                  MESSAGE
25s         Warning   ResizeDeferred     pod/high-priority-pod   Pod resize OutOfcpu: ...
4s          Warning   FailedScheduling   pod/high-priority-pod   0/1 nodes are available: ... preempting 1 victims
3s          Normal    ResizeStarted      pod/high-priority-pod   Pod resize started: ...
3s          Normal    ResizeCompleted    pod/high-priority-pod   Pod resize completed: ...
```

Confirm the updated CPU allocation without any container restarts:

```shell
kubectl get pod high-priority-pod -o jsonpath='{.status.containerStatuses[0].allocatedResources.cpu}{"\n"}'
```

Output:

```shell
6
```

## {{% heading "cleanup" %}}

Remove the remaining demo Pod and PriorityClasses (using `--ignore-not-found`
because `low-priority-pod` was already preempted in Step 4):

```shell
kubectl delete -f preemption-demo.yaml --ignore-not-found
```

If you created a temporary `kind` cluster for this tutorial, delete it as well:

```shell
kind delete cluster
```

## {{% heading "whatsnext" %}}

- Read the [Preemption for in-place Pod resize](/docs/concepts/scheduling-eviction/pod-priority-preemption/#preemption-for-in-place-pod-resize) documentation.
- Review [Resize CPU and Memory Resources assigned to Containers](/docs/tasks/configure-pod-container/resize-container-resources/) and [Pod resize conditions](/docs/concepts/workloads/pods/pod-condition/#pod-resize-conditions).
- Learn about the [scheduling framework](/docs/concepts/scheduling-eviction/scheduling-framework/).
