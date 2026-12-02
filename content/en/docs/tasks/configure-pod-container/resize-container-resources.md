---
title: Resize CPU and Memory Resources assigned to Containers
content_type: task
weight: 30
min-kubernetes-server-version: 1.33
---


<!-- overview -->

This page explains how to change the CPU and memory resource requests and limits
assigned to a container *without recreating the Pod*.

Traditionally, changing a Pod's resource requirements necessitated deleting the existing Pod
and creating a replacement, often managed by a [workload controller](/docs/concepts/workloads/controllers/).
In-place Pod Resize allows changing the CPU/memory allocation of container(s) within a running Pod
while potentially avoiding application disruption. The process for resizing Pod resources is covered in [Resize CPU and Memory Resources assigned to Pods](/docs/tasks/configure-pod-container/resize-pod-resources).

**Key Concepts:**

* **Desired Resources:** A container's `spec.containers[*].resources` represent
  the *desired* resources for the container, and are mutable for CPU and memory.
* **Actual Resources:** The `status.containerStatuses[*].resources` field
  reflects the resources *currently configured* for a running container.
  For containers that haven't started or were restarted,
  it reflects the resources allocated upon their next start.
* **Triggering a Resize:** You can request a resize by updating the desired `requests`
  and `limits` in the Pod's specification.
  This is typically done using `kubectl patch`, `kubectl apply`, or `kubectl edit`
  targeting the Pod's `resize` subresource.
  When the desired resources don't match the allocated resources,
  the Kubelet will attempt to resize the container.
* **Allocated Resources (Advanced):**
  The `status.containerStatuses[*].allocatedResources` field tracks resource values
  confirmed by the Kubelet, primarily used for internal scheduling logic.
  For most monitoring and validation purposes, focus on `status.containerStatuses[*].resources`.

If a node has pods with a pending or incomplete resize (see [Pod Resize Status](#pod-resize-status) below),
the {{< glossary_tooltip text="scheduler" term_id="kube-scheduler" >}} uses
the *maximum* of a container's desired requests, allocated requests,
and actual requests from the status when making scheduling decisions.

## {{% heading "prerequisites" %}}


{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

In-place pod resize is generally available and enabled by default; it requires no additional configuration.

To enable automatic scheduler preemption for deferred resize requests, the
`InPlacePodVerticalScalingSchedulerPreemption`
[feature gate](/docs/reference/command-line-tools-reference/feature-gates/)
must also be enabled for your control plane and nodes.

To dynamically resize memory-backed (`medium: Memory`) `emptyDir` volumes, the `InPlacePodVerticalScalingMemoryBackedVolumes` [feature gate](/docs/reference/command-line-tools-reference/feature-gates/) must also be enabled for your control plane and nodes, and the underlying nodes must be running cgroup v2.

The `kubectl` client version must be at least v1.32 to use the `--subresource=resize` flag.

## Pod resize status

The kubelet and `kube-scheduler` update the Pod's status conditions to indicate the state of a resize request:

* `type: PodResizePending`: The Kubelet cannot immediately grant the request.
  The `message` field provides an explanation of why.
    * `reason: Infeasible`: The requested resize is impossible on the current node
      (for example, in-place resizing CPU or memory alongside another feature such as Swap or the static CPU manager policy that does not support resizing).
    * `reason: Deferred`: The requested resize is currently not possible,
      but might become feasible later (for example if another pod is removed).
      The Kubelet will retry the resize.
* `type: PodResizeInProgress`: The Kubelet has accepted the resize and allocated resources,
  but the changes are still being applied.
  This is usually brief but might take longer depending on the resource type and runtime behavior.
  Any errors during actuation are reported in the `message` field (along with `reason: Error`).
* `type: SchedulerEvaluationCompleted` (`reason: DeferredPodResize`): When the
  `InPlacePodVerticalScalingSchedulerPreemption` feature gate is enabled,
  `kube-scheduler` sets this condition to `True` once it has completed feasibility
  evaluation (and any required preemption) for a `Deferred` resize. Rather than
  transitioning to `False`, this condition is removed by the kubelet once it
  accepts the resize (setting `PodResizeInProgress`), the resize is reverted, or
  the kubelet re-evaluates the resize and finds that node resources are still
  insufficient.

If a Pod's total CPU or memory requests exceed the node's allocatable resources,
or if the node is not running Linux, the API server rejects the resize request during
admission (see [PodResizeValidator](/docs/reference/access-authn-authz/admission-controllers/#podresizevalidator)).
In this case, the failure is not reported through the Pod's status conditions.

On Linux nodes, a resize request that fits within the node's allocatable resources
but exceeds the node's currently free resources is accepted. The kubelet then adds
a `PodResizePending` condition with `reason: Deferred`, as described above,
and periodically retries the resize.

### How deferred resizes are retried and preempted

If the requested resize is _Deferred_, the kubelet will periodically re-attempt the resize,
for example when another pod is removed or scaled down.

{{< note >}}
{{< feature-state feature_gate_name="InPlacePodVerticalScalingSchedulerPreemption" >}}

When the `InPlacePodVerticalScalingSchedulerPreemption` feature gate is enabled,
`kube-scheduler` watches for pods with `Deferred` resize status (that do not yet
have `SchedulerEvaluationCompleted` set).
If a node lacks sufficient capacity to fulfill a higher-priority Pod's resize
request, the scheduler can preempt (evict) lower-priority pods on that node
to free up the required CPU or memory capacity, emitting `FailedScheduling`
warning events while preemption is in progress or if preemption is disabled on
the node or cannot free sufficient resources. Once preempted victims finish
terminating and the resize fits, `kube-scheduler` sets
`SchedulerEvaluationCompleted` (`reason: DeferredPodResize`); the kubelet can
accept the resize as soon as node capacity is available without waiting for this
condition, and if another workload consumes the freed space before acceptance,
the kubelet clears `SchedulerEvaluationCompleted` so `kube-scheduler` re-evaluates
the Pod.
For more details, see
[Preemption for in-place Pod resize](/docs/concepts/scheduling-eviction/pod-priority-preemption/#preemption-for-in-place-pod-resize).
{{< /note >}}

If there are multiple deferred
resizes, they are retried according to the following priority:

* Pods with a higher Priority (based on PriorityClass) will have their resize request retried first.
* When the `InPlacePodVerticalScalingSchedulerPreemption` feature gate is enabled, if two pods have the same Priority, pods with `preemptionPolicy: PreemptLowerPriority` (the default) will be retried before pods with `preemptionPolicy: PreemptNever`.
* If two pods have the same Priority (and preemption policy, when applicable), resize of guaranteed pods will be retried before the resize of burstable pods.
* If all else is the same, pods that have been in the Deferred state longer will be prioritized.

A higher priority resize being marked as pending will not block the remaining pending resizes from being attempted;
all remaining pending resizes will still be retried even if a higher-priority resize gets deferred again. 


### Leveraging `observedGeneration` Fields

{{< feature-state feature_gate_name="PodObservedGenerationTracking" >}}

* The top-level `status.observedGeneration` field shows the `metadata.generation` corresponding to the latest pod specification that the kubelet has acknowledged. You can use this to determine the most recent resize request the kubelet has processed.
* In the `PodResizeInProgress` condition, the `conditions[].observedGeneration` field indicates the `metadata.generation` of the podSpec when the current in-progress resize was initiated.
* In the `PodResizePending` condition, the `conditions[].observedGeneration` field indicates the `metadata.generation` of the podSpec when the pending resize's allocation was last attempted.

## Container resize policies

You can control whether a container should be restarted when resizing
by setting `resizePolicy` in the container specification.
This allows fine-grained control based on resource type (CPU or memory).

```yaml
    resizePolicy:
    - resourceName: cpu
      restartPolicy: NotRequired
    - resourceName: memory
      restartPolicy: RestartContainer
```

* `NotRequired`: (Default) Apply the resource change to the running container without restarting it.
* `RestartContainer`: Restart the container to apply the new resource values.
  This is often necessary for memory changes because many applications
  and runtimes cannot adjust their memory allocation dynamically.

If `resizePolicy[*].restartPolicy` is not specified for a resource, it defaults to `NotRequired`.

{{< note >}}
If a Pod's overall `restartPolicy` is `Never`, then any container `resizePolicy` must be `NotRequired` for all resources.
You cannot configure a resize policy that would require a restart in such Pods.
{{< /note >}}

**Example Scenario:**

Consider a container configured with `restartPolicy: NotRequired` for CPU and `restartPolicy: RestartContainer` for memory.
* If only CPU resources are changed, the container is resized in-place.
* If only memory resources are changed, the container is restarted.
* If *both* CPU and memory resources are changed simultaneously, the container is restarted (due to the memory policy).

## Resizing memory-backed emptyDir volumes {#resizing-memory-backed-emptydir-volumes}

{{< feature-state feature_gate_name="InPlacePodVerticalScalingMemoryBackedVolumes" >}}

When the `InPlacePodVerticalScalingMemoryBackedVolumes` feature gate is enabled, the Pod `/resize` subresource supports dynamically adding, modifying, or removing the `sizeLimit` of existing memory-backed (`medium: Memory`) `emptyDir` volumes on running Pods without restarting containers or recreating the Pod. Container `resizePolicy` settings do not apply to volume resizes; updating `sizeLimit` alone never restarts containers.

To set or update the `sizeLimit` of a memory-backed `emptyDir` volume, patch `spec.volumes[].emptyDir.sizeLimit` targeting the Pod's `resize` subresource:

```shell
kubectl patch pod <pod-name> --subresource resize --patch \
  '{"spec":{"volumes":[{"name":"cache-volume", "emptyDir":{"sizeLimit":"200Mi"}}]}}'
```

To remove an existing `sizeLimit` so the volume capacity falls back to the Pod's memory limit (or node allocatable memory if Pod limits are unset), set `sizeLimit` to `null`:

```shell
kubectl patch pod <pod-name> --subresource resize --patch \
  '{"spec":{"volumes":[{"name":"cache-volume", "emptyDir":{"sizeLimit":null}}]}}'
```

Key behaviors when resizing memory-backed `emptyDir` volumes:

* **Effective capacity:** A memory-backed `emptyDir` volume is capped at the smallest of its `sizeLimit` (if set), the Pod's memory limit (if set), and the node's allocatable memory. If `sizeLimit` is unset or larger than the Pod's memory limit, the volume capacity adjusts automatically when you resize container or Pod memory limits. See [Considerations for memory backed `emptyDir` volumes](/docs/concepts/configuration/manage-resources-containers/#memory-backed-emptydir) for memory accounting details.
* **Decreasing `sizeLimit`:** If you decrease `sizeLimit` below the amount of data currently stored in the volume, the existing mount and files remain intact without restarting containers. The kubelet keeps the resize in progress with `reason: Error` on the `PodResizeInProgress` condition, emits a `ResizeError` event, and continues to retry until volume usage drops below the requested limit or you specify a new `sizeLimit`.

You can monitor resize progress using the Pod's `PodResizePending` and `PodResizeInProgress` conditions and Pod events, and verify the active volume capacity inside a running container (for example, `kubectl exec <pod-name> -- df -h /cache`).

## Limitations

For Kubernetes {{< skew currentVersion >}}, resizing pod resources in-place has the following limitations:

* **Resource Types:** Only CPU and memory resources can be resized.
  If the `WorkloadControlledSwap` feature gate is enabled, you can also resize
  [swap limits](/docs/concepts/cluster-administration/swap-memory-management/#resize-swap-limits).
* **Memory Decrease:** If the memory resize restart policy is `NotRequired` (or unspecified), the kubelet will make a
best-effort attempt to prevent oom-kills when decreasing memory limits, but doesn't provide any guarantees. 
Before decreasing container memory limits, if memory usage exceeds the requested limit, the resize will be skipped
and the status will remain in an "In Progress" state. This is considered best-effort because it is still subject
to a race condition where memory usage may spike right after the check is performed. 
* **QoS Class:** The Pod's original [Quality of Service (QoS) class](/docs/concepts/workloads/pods/pod-qos/)
  (Guaranteed, Burstable, or BestEffort) is determined at creation and **cannot** be changed by a resize.
  The resized resource values must still adhere to the rules of the original QoS class:
    * *Guaranteed*: Requests must continue to equal limits for both CPU and memory after resizing.
    * *Burstable*: Requests and limits cannot become equal for *both* CPU and memory simultaneously
      (as this would change it to Guaranteed).
    * *BestEffort*: Resource requirements (`requests` or `limits`) cannot be added
      (as this would change it to Burstable or Guaranteed).
* **Container Types:** {{< glossary_tooltip text="Ephemeral containers" term_id="ephemeral-container" >}} cannot be resized.
  [Sidecar containers](/docs/concepts/workloads/pods/sidecar-containers/) can be resized.
  Non-restartable {{< glossary_tooltip text="init containers" term_id="init-container" >}} can be resized
  while they are running; their `resizePolicy` cannot be set to `RestartContainer`.
* **Resource Removal:** Resource requests and limits cannot be entirely removed once set;
  they can only be changed to different values.
* **Operating System:** Windows pods do not support in-place resize.
* **Static CPU manager policy:** By default, pods managed by the
  [static CPU manager policy](/docs/tasks/administer-cluster/cpu-management-policies/)
  cannot resize CPU in-place. When the `InPlacePodVerticalScalingExclusiveCPUs`
  [feature gate](/docs/reference/command-line-tools-reference/feature-gates/) is enabled,
  the kubelet can in-place resize the exclusive CPUs of Guaranteed pods. For details, see
  [Resize CPU Resources of Pods with Exclusive CPUs](/docs/tasks/configure-pod-container/resize-exclusive-cpus/).
* **Static memory manager policy:** Pods managed by the
  [static memory manager policy](/docs/tasks/administer-cluster/memory-manager/)
  cannot resize memory in-place.
* **Swap:** Pods utilizing [swap memory](/docs/concepts/cluster-administration/swap-memory-management/) cannot resize memory requests
  unless the `resizePolicy` for memory is `RestartContainer`.
  If the `WorkloadControlledSwap` feature gate is enabled, most of these resizes are allowed; see
  [resize swap limits in place](/docs/concepts/cluster-administration/swap-memory-management/#resize-swap-limits).
* **Memory-Backed Volume Resizing:** Resizing memory-backed (`medium: Memory`) `emptyDir` volumes in-place requires nodes running cgroup v2; on cgroup v1 nodes, volume resize requests are rejected with `PodResizePending` (`reason: Infeasible`). Only the `sizeLimit` of existing `medium: Memory` `emptyDir` volumes can be added, modified, or removed via `/resize`; adding, removing, renaming, or reordering volume entries in `spec.volumes`, resizing static Pods, and resizing disk-backed `emptyDir` or persistent volumes via `/resize` are not supported.

These restrictions might be relaxed in future Kubernetes versions.

## Create a namespace

Create a namespace so that the resources you create in this exercise are isolated from the rest of your cluster.

```shell
kubectl create namespace qos-example
```

## Example 1: Resizing CPU without restart

First, create a Pod designed for in-place CPU resize and restart-required memory resize.

{{% code_sample file="pods/resource/pod-resize.yaml" %}}

Create the pod:

```shell
kubectl create -f pod-resize.yaml -n qos-example
```

This pod starts in the Guaranteed QoS class. Verify its initial state:

```shell
# Wait a moment for the pod to be running
kubectl get pod resize-demo --output=yaml -n qos-example
```

Observe the `spec.containers[0].resources` and `status.containerStatuses[0].resources`.
They should match the manifest (700m CPU, 200Mi memory). Note the `status.containerStatuses[0].restartCount` (should be 0).

Now, increase the CPU request and limit to `800m`. You use `kubectl patch` with the `--subresource resize` command line argument.

```shell
kubectl patch pod resize-demo -n qos-example --subresource resize --patch \
  '{"spec":{"containers":[{"name":"pause", "resources":{"requests":{"cpu":"800m"}, "limits":{"cpu":"800m"}}}]}}'

# Alternative methods:
# kubectl -n qos-example edit pod resize-demo --subresource resize
# kubectl -n qos-example apply -f <updated-manifest> --subresource resize --server-side
```

{{< note >}}
The `--subresource resize` command line argument requires `kubectl` client version v1.32.0 or later.
Older versions will report an `invalid subresource` error.
{{< /note >}}

Check the pod status again after patching:

```shell
kubectl get pod resize-demo --output=yaml --namespace=qos-example
```

You should see:
* `spec.containers[0].resources` now shows `cpu: 800m`.
* `status.containerStatuses[0].resources` also shows `cpu: 800m`, indicating the resize was successful on the node.
* `status.containerStatuses[0].restartCount` remains `0`, because the CPU `resizePolicy` was `NotRequired`.

## Example 2: Resizing memory with restart

Now, resize the memory for the *same* pod by increasing it to `300Mi`.
Since the memory `resizePolicy` is `RestartContainer`, the container is expected to restart.

```shell
kubectl patch pod resize-demo -n qos-example --subresource resize --patch \
  '{"spec":{"containers":[{"name":"pause", "resources":{"requests":{"memory":"300Mi"}, "limits":{"memory":"300Mi"}}}]}}'
```

Check the pod status shortly after patching:

```shell
kubectl get pod resize-demo --output=yaml --namespace=qos-example
```

You should now observe:
* `spec.containers[0].resources` shows `memory: 300Mi`.
* `status.containerStatuses[0].resources` also shows `memory: 300Mi`.
* `status.containerStatuses[0].restartCount` has increased to `1` (or more, if restarts happened previously),
  indicating the container was restarted to apply the memory change.

## Troubleshooting: Resize request rejected by the API server

Next, try requesting an unreasonable amount of CPU, such as 1000 full cores (written as `"1000"` instead of `"1000m"` for millicores), which likely exceeds the node's allocatable resources.

```shell
# Attempt to patch with an excessively large CPU request
kubectl patch pod resize-demo -n qos-example --subresource resize --patch \
  '{"spec":{"containers":[{"name":"pause", "resources":{"requests":{"cpu":"1000"}, "limits":{"cpu":"1000"}}}]}}'
```

If the request exceeds the node's allocatable resources, you should see output similar to:

```shell
Error from server (Forbidden): pods "resize-demo" is forbidden: node didn't have enough allocatable resources: cpu, requested: 1000000, allocatable: 20000
```

The API server rejected the resize request.
The Pod spec is not changed, and no `PodResizePending` condition is added.

## Troubleshooting: Pending resize request

Then, request an amount of CPU that fits within the node's allocatable CPU,
but would make the node's total CPU requests exceed it.

Check the node's allocatable CPU and current CPU requests:

```shell
kubectl describe node
```

You should see output similar to:

```shell
Allocatable:
  cpu:                20
...
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests    Limits
  --------           --------    ------
  cpu                1900m (9%)  800m (4%)
```

The exact values depend on your node's capacity and the Pods running on it.

In this example, the other Pods request `1100m` CPU (`1900m` total minus `800m`
for `resize-demo`). Request `19800m` CPU, which would increase the total CPU
requests to `20900m`, exceeding the node's allocatable CPU.

```shell
kubectl patch pod resize-demo -n qos-example --subresource resize --patch \
  '{"spec":{"containers":[{"name":"pause", "resources":{"requests":{"cpu":"19800m"}, "limits":{"cpu":"19800m"}}}]}}'
```

Check the Pod status shortly after patching:

```shell
kubectl get pod resize-demo --output=yaml --namespace=qos-example
```

You'll see changes indicating that the resize is pending:

* The `spec.containers[0].resources` field reflects the *desired* state (`cpu: 19800m`).
* A condition with `type: PodResizePending` and `reason: Deferred` was added to the Pod.
* The condition's `message` will explain why (`Node didn't have enough resource: cpu, requested: 19800, used: 1100, capacity: 20000`).
* Crucially, `status.containerStatuses[0].resources` still shows the previous values (`cpu: 800m`, `memory: 300Mi`), because the deferred resize has not been applied by the Kubelet.
* The `status.containerStatuses[0].restartCount` will not have changed due to this pending attempt.

The API server accepts the request, but the Kubelet defers the resize.

The Kubelet periodically retries the resize and applies it when sufficient CPU
becomes available. Alternatively, you can patch the Pod again with feasible
resource values.

## Clean up

Delete your namespace. This deletes all the Pods that you created for this task:

```shell
kubectl delete namespace qos-example
```

## {{% heading "whatsnext" %}}


### For application developers

* [Assign Memory Resources to Containers and Pods](/docs/tasks/configure-pod-container/assign-memory-resource/)

* [Assign CPU Resources to Containers and Pods](/docs/tasks/configure-pod-container/assign-cpu-resource/)

* [Assign Pod-level CPU and memory resources](/docs/tasks/configure-pod-container/assign-pod-level-resources/)

### For cluster administrators

* [Resize CPU Resources of Pods with Exclusive CPUs](/docs/tasks/configure-pod-container/resize-exclusive-cpus/)
* [Configure Default Memory Requests and Limits for a Namespace](/docs/tasks/administer-cluster/manage-resources/memory-default-namespace/)

* [Configure Default CPU Requests and Limits for a Namespace](/docs/tasks/administer-cluster/manage-resources/cpu-default-namespace/)

* [Configure Minimum and Maximum Memory Constraints for a Namespace](/docs/tasks/administer-cluster/manage-resources/memory-constraint-namespace/)

* [Configure Minimum and Maximum CPU Constraints for a Namespace](/docs/tasks/administer-cluster/manage-resources/cpu-constraint-namespace/)

* [Configure Memory and CPU Quotas for a Namespace](/docs/tasks/administer-cluster/manage-resources/quota-memory-cpu-namespace/)
