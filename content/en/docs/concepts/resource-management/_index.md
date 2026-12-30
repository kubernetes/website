---
title: Resource Management
content_type: concept
weight: 97
description: >
  How Kubernetes represents, requests, allocates, and constrains the resources
  that workloads consume, and how requests, limits, and observed usage drive
  scheduling, enforcement, eviction, and autoscaling.
no_list: true
---

<!-- overview -->

Kubernetes combines three values to decide where a
{{< glossary_tooltip text="Pod" term_id="pod" >}} runs, how much it may consume,
and what happens when a node runs short: what the Pod _requests_, what it is
_limited_ to, and what it actually _uses_. This page explains which component
acts on which value, and links to the page that covers each mechanism.

<!-- body -->


## The Kubernetes resource model

A resource is anything a Pod can ask for and a node can run out of.
Kubernetes tracks three kinds:

* **Node allocatable resources**: `cpu`, `memory`, `hugepages-<size>` and
  `ephemeral-storage`. The `kubelet` reports _allocatable_, which is node
  capacity minus `kubeReserved`, `systemReserved` and the hard eviction
  thresholds. The scheduler treats allocatable as the amount Pods may request.
  See [Reserve Compute Resources for System Daemons](/docs/tasks/administer-cluster/reserve-compute-resources/).
* **Extended resources**: whole-number resources advertised for a node.
  They cannot be overcommitted. See the
  [extended resources](/docs/concepts/configuration/manage-resources-containers/#extended-resources)
  section of Resource Management for Pods and Containers.
* **Devices**: hardware such as accelerators, published by drivers in
  ResourceSlices and claimed through ResourceClaims. See
  [Dynamic Resource Allocation](/docs/concepts/resource-management/dynamic-resource-allocation/).

{{< feature-state feature_gate_name="DRANodeAllocatableResources" >}}

Devices managed by DRA can also consume node allocatable resources such as
`cpu` and `memory`. When that accounting is enabled, the scheduler combines
those DRA allocations with the Pod's own requests. See
[Node allocatable resources](/docs/concepts/resource-management/dynamic-resource-allocation/how-dra-works/#node-allocatable-resources)
in How DRA Works.

A container declares a _request_ and a _limit_ for each resource. A Pod can
also declare both for the whole Pod in `spec.resources`, for `cpu`, `memory`
and `hugepages-<size>`. Kubernetes reduces these to one _effective_ Pod
request and limit. The scheduler, ResourceQuota and the Pod-level cgroup all
use that value. See
[Effective Pod requests and limits](/docs/concepts/resource-management/effective-pod-requests-limits/).


## Three signals

* **Requests** decide placement and reservation. ResourceQuota, the scheduler
  and the cgroup setup in the `kubelet` read them. The HorizontalPodAutoscaler uses
  them as the base for utilization.
* **Limits** decide enforcement. The `kubelet` passes them to the container
  runtime and the kernel enforces them: CPU is throttled, and a container over
  its memory limit is OOM-killed.
* **Observed usage** decides eviction and autoscaling. The `kubelet` compares
  usage with requests when a node is under pressure, and autoscalers act on
  usage metrics.

{{< mermaid >}}
flowchart LR
  req([Requests]) --> place[Placement and reservation]
  lim([Limits]) --> enforce[Enforcement]
  use([Observed usage]) --> react[Eviction and autoscaling]
{{< /mermaid >}}

Figure 1. Which signal each resource mechanism reads.


## The life of a resource request

1. **Admission (API server).** LimitRange applies default requests and limits,
   then checks minimum, maximum and ratio. ResourceQuota rejects the Pod if
   the namespace total would go over quota. Quota is independent of cluster
   capacity. See [Limit Ranges](/docs/concepts/policy/limit-range/) and
   [Resource Quotas](/docs/concepts/policy/resource-quotas/).
1. **Scheduling (kube-scheduler).** The scheduler picks a node whose
   allocatable resources can hold the Pod's effective request on top of what
   is already requested there, and allocates devices for any ResourceClaims.
   It does not look at current usage. If no node fits, it can preempt
   lower-priority Pods. See
   [Resource Management for Pods and Containers](/docs/concepts/configuration/manage-resources-containers/)
   and [Pod Priority and Preemption](/docs/concepts/scheduling-eviction/pod-priority-preemption/).
1. **Node setup (`kubelet`).** The `kubelet` creates the Pod and container
   cgroups from the effective request and limit. The Pod's QoS class, fixed
   at creation, feeds into the OOM score and into eligibility for exclusive
   CPUs. See
   [Pod Quality of Service Classes](/docs/concepts/workloads/pods/pod-qos/)
   and [Resource managers](/docs/concepts/resource-management/resource-managers/).
1. **Runtime enforcement (kernel).** A container that reaches its CPU limit
   is throttled. The CPU request typically sets a weighting, so a container
   with a larger request receives more CPU time when CPUs are contended. A
   container that goes over its memory limit is OOM-killed and restarted
   according to the Pod's `restartPolicy`.
1. **Node pressure (`kubelet`, then kernel).** When a signal such as
   `memory.available` crosses an eviction threshold, the `kubelet` evicts
   Pods. It ranks them by whether usage exceeds requests, then by Pod
   priority, then by how far usage exceeds requests. If memory runs out
   before the `kubelet` reacts, the kernel OOM killer chooses a container
   using the `oom_score_adj` the `kubelet` set. See
   [Node-pressure Eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/).
1. **Change over time.** A running Pod's `cpu` and `memory` can change
   through the `resize` subresource. The HorizontalPodAutoscaler changes the
   replica count. The VerticalPodAutoscaler, an add-on, changes requests from
   observed usage. Node autoscaling changes the number of nodes. See
   [Resize CPU and Memory Resources assigned to Containers](/docs/tasks/configure-pod-container/resize-container-resources/),
   [Autoscaling Workloads](/docs/concepts/workloads/autoscaling/) and
   [Node Autoscaling](/docs/concepts/cluster-administration/node-autoscaling/).


## How these mechanisms interact

Each item is one place where two mechanisms meet.

### Pod-level resources

| Where they meet | Behavior |
| --- | --- |
| Pod-level and container resources | For `cpu`, `memory` and `hugepages-<size>`, `spec.resources` replaces the container sum as the effective request and limit. Pod overhead is still added. See [Effective Pod requests and limits](/docs/concepts/resource-management/effective-pod-requests-limits/). |
| Pod-level resources and QoS class | When `spec.resources` sets CPU or memory, the QoS class comes from the Pod-level values. Otherwise it comes from the containers. See [Pod Quality of Service Classes](/docs/concepts/workloads/pods/pod-qos/). |
| Pod-level resources and resource managers | With `PodLevelResourceManagers`, the topology, CPU and memory managers allocate from the Pod-level budget. Static policies only, Linux only. See [Pod-level resource managers](/docs/concepts/resource-management/pod-level-resource-managers/). |

{{< feature-state feature_gate_name="PodLevelResourceManagers" >}}

### In-place resize

| Where they meet | Behavior |
| --- | --- |
| Resize and QoS class | The QoS class is fixed at creation. A resize that would change it is rejected at admission. See [Pod Quality of Service Classes](/docs/concepts/workloads/pods/pod-qos/). |
| Resize and the scheduler | For a Pod with a pending or in-progress resize, the scheduler counts the largest of the desired, allocated and actual requests. A request above node allocatable is rejected by the API server. One that fits allocatable but not free capacity is marked `Deferred`. See [Resize CPU and Memory Resources assigned to Containers](/docs/tasks/configure-pod-container/resize-container-resources/). |
| Resize and preemption | The scheduler can preempt lower-priority Pods on the node to make room for a `Deferred` resize. See [Resize CPU and Memory Resources assigned to Containers](/docs/tasks/configure-pod-container/resize-container-resources/). |
| Resize and resource managers | Under the static CPU manager policy, CPU resize is `Infeasible` unless `InPlacePodVerticalScalingExclusiveCPUs` is enabled. Under the static memory manager policy, memory cannot be resized. See [Resize CPU and Memory Resources assigned to Containers](/docs/tasks/configure-pod-container/resize-container-resources/). |
| Resize and LimitRange | For a resize, the LimitRange check is skipped for each resource whose request and limit are both unchanged. See [Limit Ranges](/docs/concepts/policy/limit-range/). |

{{< feature-state feature_gate_name="InPlacePodVerticalScalingSchedulerPreemption" >}}

{{< feature-state feature_gate_name="InPlacePodVerticalScalingExclusiveCPUs" >}}

### Eviction and preemption

| Where they meet | Behavior |
| --- | --- |
| Node-pressure eviction and PodDisruptionBudgets | The `kubelet` does not honor PodDisruptionBudgets or `terminationGracePeriodSeconds`. Hard thresholds use a zero grace period. Soft thresholds honor `evictionMaxPodGracePeriod`. See [Node-pressure Eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/). |
| Node-pressure eviction, QoS class and priority | Ranking is by whether usage exceeds requests, then priority, then how far usage exceeds requests. The QoS class is not an input. Pods that stay within their requests are evicted last. See [Node-pressure Eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/). |
| Kernel OOM killer and QoS class | The `kubelet` sets `oom_score_adj` to -997 for Guaranteed, 1000 for BestEffort, and a value based on the memory request for Burstable. An OOM-killed container can restart in place. An evicted Pod cannot. See [Node-pressure Eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/). |
| Scheduler preemption, PodDisruptionBudgets and QoS class | Preemption picks victims by priority and ignores QoS class. It honors PodDisruptionBudgets on a best-effort basis and violates them if no other victims exist. See [Pod Priority and Preemption](/docs/concepts/scheduling-eviction/pod-priority-preemption/). |
| API-initiated eviction and PodDisruptionBudgets | The Eviction API honors PodDisruptionBudgets and `terminationGracePeriodSeconds`, unlike node-pressure eviction and preemption. See [API-initiated Eviction](/docs/concepts/scheduling-eviction/api-eviction/). |
| Node allocatable and eviction | With the default `enforceNodeAllocatable: [pods]`, the `kubelet` evicts Pods when their total memory or ephemeral-storage usage exceeds allocatable. See [Reserve Compute Resources for System Daemons](/docs/tasks/administer-cluster/reserve-compute-resources/). |

### Autoscaling

| Where they meet | Behavior |
| --- | --- |
| HPA and requests | Utilization is usage divided by the request. The HPA uses the Pod-level request if set, otherwise the sum of container requests. If a request is missing, it takes no action on that metric. See [Horizontal Pod Autoscaling](/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/). |
| VPA, in-place resize and eviction | `InPlaceOrRecreate` resizes in place and falls back to eviction. The updater honors PodDisruptionBudgets and fits recommendations to LimitRanges. See [Vertical Pod Autoscaling](/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/). |

### Memory and swap

| Where they meet | Behavior |
| --- | --- |
| Memory QoS and QoS class | `memoryThrottlingFactor` sets `memory.high` for Burstable and BestEffort. `memoryReservationPolicy: TieredReservation` protects Guaranteed with `memory.min` and Burstable with `memory.low`. The default `kubelet` configuration does not enable either behavior until you set those fields. See [Pod Quality of Service Classes](/docs/concepts/workloads/pods/pod-qos/). |
| Swap and QoS class | Under `LimitedSwap`, only Burstable Pods get swap automatically, in proportion to their memory request. Guaranteed, BestEffort and high-priority Pods get none. See [Swap memory management](/docs/concepts/cluster-administration/swap-memory-management/). |
| Swap and resize | On a node with swap, a memory request can be resized only when the memory `resizePolicy` is `RestartContainer`. With `WorkloadControlledSwap`, most of these resizes are allowed. See [Resize CPU and Memory Resources assigned to Containers](/docs/tasks/configure-pod-container/resize-container-resources/). |

{{< feature-state feature_gate_name="MemoryQoS" >}}

{{< feature-state feature_gate_name="WorkloadControlledSwap" >}}

### Devices and quota

| Where they meet | Behavior |
| --- | --- |
| DRA and extended resources | A container can request a DRA device by extended resource name when a DeviceClass sets `extendedResourceName`. On one node, a given name comes from a device plugin or from DRA, not both. See [DRA API](/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/). |
| DRA and ResourceQuota | Devices count against the per-DeviceClass quota and the extended-resource quota, whichever way they were requested. See [Resource Quotas](/docs/concepts/policy/resource-quotas/). |
| ResourceQuota and requests | In a namespace with CPU or memory quota, every new Pod must set a request or limit for that resource. A LimitRange can supply defaults. Quota does not track cluster capacity. See [Resource Quotas](/docs/concepts/policy/resource-quotas/). |

By default the scheduler does not preempt to free DRA devices.

### Alpha: DRA preemption

{{< feature-state feature_gate_name="DRAPreemption" >}}

`DRAPreemption` lets the scheduler preempt to free node-local DRA devices
held through Pod-owned claims. See
[DRA features](/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/).


## Who decides what

Placement, enforcement and eviction are made by different components from
different inputs.

| Decision | Made by | Based on |
| --- | --- | --- |
| May this Pod exist in the namespace? | API server admission (LimitRange, ResourceQuota) | Requests and limits in the Pod spec, against namespace policy. Not cluster capacity. See [Resource Quotas](/docs/concepts/policy/resource-quotas/) and [Limit Ranges](/docs/concepts/policy/limit-range/). |
| Which node runs the Pod? | kube-scheduler | Effective requests against node allocatable, device availability for ResourceClaims, and priority. Not current usage. See [Resource Management for Pods and Containers](/docs/concepts/configuration/manage-resources-containers/) and [Dynamic Resource Allocation](/docs/concepts/resource-management/dynamic-resource-allocation/). |
| Which Pods make way for a higher-priority Pod? | kube-scheduler (preemption) | Priority. PodDisruptionBudgets on a best-effort basis. Not QoS class. See [Pod Priority and Preemption](/docs/concepts/scheduling-eviction/pod-priority-preemption/). |
| Which containers get exclusive CPUs? | `kubelet` resource managers | Guaranteed QoS class and an integer CPU request, under the static policy. See [Resource managers](/docs/concepts/resource-management/resource-managers/). |
| When is a container throttled or killed for its own use? | Kernel, through cgroups the `kubelet` sets | The container's limits. CPU is throttled. Memory over the limit is OOM-killed. See [Resource Management for Pods and Containers](/docs/concepts/configuration/manage-resources-containers/). |
| Which Pods leave a node under pressure? | `kubelet` | Node signals such as `memory.available`, then per-Pod usage against requests, and priority. Not PodDisruptionBudgets. See [Node-pressure Eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/). |
| Which container dies when the node runs out of memory? | Kernel OOM killer | `oom_score_adj`, which the `kubelet` sets from QoS class and memory request, plus memory use. See [Node-pressure Eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/). |
| May a running Pod grow? | API server, `kubelet`, and kube-scheduler for deferred resizes | Node allocatable and free capacity on the Pod's node, and priority when preemption is needed. The QoS class must not change. See [Resize CPU and Memory Resources assigned to Containers](/docs/tasks/configure-pod-container/resize-container-resources/). |
| How many replicas? | HorizontalPodAutoscaler controller | Usage relative to requests, or custom and external metrics. See [Horizontal Pod Autoscaling](/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/). |
| What should the requests be? | VerticalPodAutoscaler (add-on) | Observed usage, within LimitRange constraints. See [Vertical Pod Autoscaling](/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/). |
| May a Pod be evicted voluntarily? | API server (Eviction API) | PodDisruptionBudgets. See [API-initiated Eviction](/docs/concepts/scheduling-eviction/api-eviction/). |


## {{% heading "whatsnext" %}}

This section also covers:

* [Effective Pod requests and limits](/docs/concepts/resource-management/effective-pod-requests-limits/)
* [Resource managers](/docs/concepts/resource-management/resource-managers/)
* [Pod-level resource managers](/docs/concepts/resource-management/pod-level-resource-managers/)
* [Dynamic Resource Allocation](/docs/concepts/resource-management/dynamic-resource-allocation/)

* **Application developers**:
  [Resource Management for Pods and Containers](/docs/concepts/configuration/manage-resources-containers/),
  [Pod Quality of Service Classes](/docs/concepts/workloads/pods/pod-qos/),
  [Autoscaling Workloads](/docs/concepts/workloads/autoscaling/).
* **Cluster administrators**:
  [Reserve Compute Resources for System Daemons](/docs/tasks/administer-cluster/reserve-compute-resources/),
  [Node-pressure Eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/),
  [Resource Quotas](/docs/concepts/policy/resource-quotas/),
  [Limit Ranges](/docs/concepts/policy/limit-range/),
  [Resource managers](/docs/concepts/resource-management/resource-managers/).
* **Device and driver authors**:
  [Dynamic Resource Allocation](/docs/concepts/resource-management/dynamic-resource-allocation/).
