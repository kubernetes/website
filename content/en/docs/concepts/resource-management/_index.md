---
title: Resource Management
content_type: concept
weight: 97
description: >
  How Kubernetes represents, requests, allocates, and constrains the resources
  that workloads consume.
---

<!-- overview -->

This page gives an overview of how Kubernetes manages the resources that Pods consume.
It describes which components use resource requests, resource limits and measured
resource usage, and it links to the pages that cover each feature.

In general, Kubernetes uses requests for scheduling and quota, enforces limits on the node,
and uses measured usage for eviction and autoscaling.

<!-- body -->

## Kinds of resources

Kubernetes manages three kinds of resources:

* Node allocatable resources, such as `cpu`, `memory`, `hugepages-<size>` and
  `ephemeral-storage`. The amount available to Pods is the node's capacity minus the
  [resources reserved for system daemons](/docs/tasks/administer-cluster/reserve-compute-resources/).
* Extended resources, which are whole-number resources advertised for a node.
  Extended resources cannot be overcommitted.
* Devices, such as accelerators, that Pods claim through
  [Dynamic Resource Allocation](/docs/concepts/resource-management/dynamic-resource-allocation/).

You can specify requests and limits for each container, or for the Pod as a whole.
Kubernetes derives an
[effective Pod request and limit](/docs/concepts/resource-management/effective-pod-requests-limits/)
from these values. The scheduler, ResourceQuota and the Pod-level cgroup use the
effective values.

## How requests and limits are used

1. When a Pod is created, the [LimitRange](/docs/concepts/policy/limit-range/) admission
   controller applies default requests and limits and enforces minimum and maximum values.
   The [ResourceQuota](/docs/concepts/policy/resource-quotas/) admission controller rejects
   the Pod if it would exceed the namespace's quota.
1. The kube-scheduler selects a node whose allocatable resources can accommodate the
   effective Pod request, and allocates devices for any ResourceClaims.
   The scheduler considers requests, not current usage. If no node has enough room,
   the scheduler can [preempt](/docs/concepts/scheduling-eviction/pod-priority-preemption/#preemption)
   Pods that have a lower priority.
1. The kubelet configures cgroups for the Pod and its containers from the effective
   request and limit. The Pod's [QoS class](/docs/concepts/workloads/pods/pod-qos/) is set
   when the Pod is created. It affects the Pod's OOM score and whether its containers can have
   [exclusive CPUs](/docs/concepts/resource-management/resource-managers/).
1. While the Pod runs, the Linux kernel throttles a container that reaches its CPU limit
   and terminates a container that exceeds its memory limit.
1. If the node runs low on a resource, the kubelet
   [evicts Pods](/docs/concepts/scheduling-eviction/node-pressure-eviction/).
   It first selects Pods whose usage exceeds their requests, and then considers Pod priority.
   If the node runs out of memory before the kubelet can react, the kernel OOM killer
   terminates a container.
1. After a Pod starts, you can change its CPU and memory with an
   [in-place resize](/docs/tasks/configure-pod-container/resize-container-resources/).
   [Autoscalers](/docs/concepts/workloads/autoscaling/) can change the number of replicas,
   the Pod's requests, or the number of nodes.

## Interactions between features

This table covers stable features only.

| Features | Behavior | Page |
| --- | --- | --- |
| Pod-level and container-level resources | When `spec.resources` sets `cpu`, `memory` or `hugepages-<size>`, the Pod-level value is the effective request or limit, in place of the sum over containers. | [Effective requests](/docs/concepts/resource-management/effective-pod-requests-limits/#pod-level-resources) |
| Pod-level resources and QoS class | When `spec.resources` sets CPU or memory, Kubernetes derives the QoS class from the Pod-level values. | [Pod QoS](/docs/concepts/workloads/pods/pod-qos/) |
| In-place resize and QoS class | A Pod's QoS class cannot change. The API server rejects a resize that would change it. | [Pod QoS](/docs/concepts/workloads/pods/pod-qos/#class-independent-behavior) |
| In-place resize and scheduling | While a resize is pending or in progress, the scheduler uses the largest of the desired, allocated and actual requests. If the node has too little free capacity, the resize is marked `Deferred`. | [Resize](/docs/tasks/configure-pod-container/resize-container-resources/) |
| PodDisruptionBudgets and eviction | API-initiated eviction respects PodDisruptionBudgets. Scheduler preemption respects them on a best-effort basis. Node-pressure eviction does not respect them. | [API-initiated eviction](/docs/concepts/scheduling-eviction/api-eviction/), [preemption](/docs/concepts/scheduling-eviction/pod-priority-preemption/#poddisruptionbudget-is-supported-but-not-guaranteed), [node-pressure eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/) |
| Node-pressure eviction, QoS class and priority | The kubelet first evicts Pods whose usage exceeds their requests, and then considers Pod priority. It does not use the QoS class to rank Pods. | [Node-pressure eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/#pod-selection-for-kubelet-eviction) |
| Out-of-memory kills and QoS class | The kubelet sets `oom_score_adj` to -997 for Guaranteed Pods and 1000 for BestEffort Pods. For Burstable Pods the value depends on the memory request. | [Node-pressure eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/#node-out-of-memory-behavior) |
| HorizontalPodAutoscaler and requests | The HorizontalPodAutoscaler calculates utilization as usage divided by the request, and uses the Pod-level request if one is set. Otherwise, if a container has no request, it does not act on that metric. | [HPA](/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#how-does-a-horizontalpodautoscaler-work) |
| HorizontalPodAutoscaler and VerticalPodAutoscaler | The VerticalPodAutoscaler project recommends against using both on the same CPU or memory metric. | [VPA known limitations](https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/docs/known-limitations.md) |
| DRA and extended resources | If a DeviceClass sets `extendedResourceName`, a container can request a DRA device by that extended resource name. | [DRA API](/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#extended-resource) |

## Components and their inputs

| Component | Action | Input |
| --- | --- | --- |
| API server (LimitRange and ResourceQuota admission) | Admits or rejects the Pod | Requests and limits in the Pod spec, checked against namespace policy |
| kube-scheduler | Selects a node | Effective Pod requests, node allocatable resources and available devices. Current usage is not considered. |
| kube-scheduler | Preempts Pods | Pod priority |
| kubelet | Evicts Pods under node pressure | Pod usage relative to requests, then Pod priority |
| kubelet, with kube-scheduler for deferred resizes | Accepts or defers an in-place resize | Free capacity on the node |
| Linux kernel | Throttles CPU and terminates a container that exceeds its memory limit | Container limits |
| Linux kernel OOM killer | Terminates a container when the node is out of memory | `oom_score_adj` and memory usage |
| HorizontalPodAutoscaler | Sets the number of replicas | Usage as a percentage of requests, or custom and external metrics |
| VerticalPodAutoscaler (add-on) | Sets requests | Observed usage |
