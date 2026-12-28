---
layout: blog
title: "Kubernetes v1.38：原地调整 Pod 资源的调度器抢占进阶至 Beta"
slug: kubernetes-v1-38-scheduler-preemption-for-in-place-pod-resize-beta
draft: true
author: "Natasha Sarkar (Google)"
translator: >
  [Paco Xu](https://github.com/pacoxu) (DaoCloud)
---
<!--
layout: blog
title: "Kubernetes v1.38: Scheduler Preemption for In-Place Pod Resize Graduates to Beta"
slug: kubernetes-v1-38-scheduler-preemption-for-in-place-pod-resize-beta
draft: true
author: "Natasha Sarkar (Google)"
-->

<!--
With Kubernetes v1.38, *scheduler preemption for in-place Pod resize* ([KEP-5836](https://www.kubernetes.dev/resources/keps/5836/)) has graduated to **Beta** and is now **enabled by default**.
-->
随着 Kubernetes v1.38 的发布，**原地调整 Pod 资源的调度器抢占**
（[KEP-5836](https://www.kubernetes.dev/resources/keps/5836/)）已进阶至 **Beta**，
并且现在**默认启用**。

<!--
First introduced as an Alpha feature in the [Kubernetes v1.37 release](/blog/2026/09/10/kubernetes-v1-37-scheduler-preemption-for-in-place-pod-resize-alpha/), scheduler preemption for in-place Pod resize closes an operational gap left after core [In-Place Pod Resize](/blog/2025/12/19/kubernetes-v1-35-in-place-pod-resize-ga/) graduated to Stable in v1.35. Previously, when a running Pod requested a CPU or memory scale-up that exceeded the remaining allocatable headroom on its node, the kubelet had to mark the Pod with the `PodResizePending` condition (`reason: Deferred`) and wait indefinitely for capacity to free up naturally.
-->
原地调整 Pod 资源的调度器抢占最早在
[Kubernetes v1.37 版本](/blog/2026/09/10/kubernetes-v1-37-scheduler-preemption-for-in-place-pod-resize-alpha/)中作为 Alpha 特性引入，
填补了核心[原地调整 Pod 资源](/blog/2025/12/19/kubernetes-v1-35-in-place-pod-resize-ga/)特性在 v1.35
进阶至稳定阶段后遗留的运维缺口。
此前，当运行中的 Pod 请求纵向扩容 CPU 或内存，且请求量超过其所在节点剩余的可分配余量时，
kubelet 只能为该 Pod 设置 `PodResizePending` 状况（`reason: Deferred`），
并无限期等待容量自然释放。

<!--
With this feature `kube-scheduler` watches for running Pods whose resize requests are `Deferred` and actively preempts lower-priority Pods on the same node to clear the needed capacity.
-->
启用此特性后，`kube-scheduler` 会监视资源调整请求处于 `Deferred` 状态的运行中 Pod，
并主动抢占同一节点上优先级较低的 Pod，以腾出所需容量。

<!--
This post explains why scheduler preemption for in-place resize matters for production clusters, how to try it hands-on with our new tutorial, what changed between Alpha and Beta, the new observability tools available to cluster operators, and what being enabled by default means for upgrades.
-->
本文将说明原地调整的调度器抢占为何对生产集群很重要、
如何通过新教程动手试用、Alpha 到 Beta 之间有哪些变化、
集群运维人员可用的新可观测性工具，以及默认启用对升级意味着什么。

<!--
## Why this matters
-->
## 为什么这很重要 {#why-this-matters}

<!--
In production clusters, operators constantly balance high resource utilization against the reliability of latency-sensitive and stateful workloads. Scheduler preemption for in-place Pod resize improves that trade-off in several practical ways:
-->
在生产集群中，运维人员需要持续在高资源利用率与延迟敏感型、有状态工作负载的可靠性之间取得平衡。
原地调整 Pod 资源的调度器抢占从以下几个实际方面改善了这一权衡：

<!--
* **Confident cluster bin-packing without idle buffers**: A common cost-optimization strategy is to fill unused node headroom with lower-priority workloads such as batch jobs, offline data processing, or best-effort tasks. Without resize preemption, those lower-priority Pods could consume the remaining space on a node and trap a critical service's scale-up request in the `Deferred` state during a traffic surge or memory spike—forcing operators to either leave expensive buffer capacity idle on every node or risk starving critical applications. With resize preemption, you can bin-pack unused space with lower-priority workloads while maintaining confidence that higher-priority Pods can still scale up when needed.
-->
* **无需闲置缓冲即可放心地进行集群装箱**：一种常见的成本优化策略，
  是用优先级较低的工作负载（例如批处理作业、离线数据处理或尽力而为任务）填满节点上未使用的余量。
  如果没有资源调整抢占，这些低优先级 Pod 可能占满节点剩余空间，
  并在流量激增或内存尖峰期间把关键服务的纵向扩容请求困在 `Deferred` 状态 ——
  迫使运维人员要么在每个节点上闲置昂贵的缓冲容量，要么冒着让关键应用得不到资源的风险。
  有了资源调整抢占，你可以用低优先级工作负载填满未使用的空间，
  同时确信更高优先级的 Pod 在需要时仍然可以纵向扩容。

<!--
* **Non-disruptive Vertical Pod Autoscaler (VPA) scale-ups**: When controllers such as the [Vertical Pod Autoscaler](/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/) adjust container resources in place on a heavily utilized node, hitting a `Deferred` resize could only be resolved by evicting and rescheduling the *scaling-up* Pod itself (or waiting for a cluster autoscaler to spin up a larger node and recreate it)—defeating the zero-restart benefit of in-place vertical scaling. With scheduler preemption for in-place resize, Kubernetes instead preempts lower-priority Pods on the node, allowing the higher-priority workload to absorb its new resources in place without restarting.
-->
* **垂直 Pod 自动扩缩器（Vertical Pod Autoscaler，VPA）的无干扰纵向扩容**：
  当[垂直 Pod 自动扩缩器](/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/)等控制器在高利用率节点上原地调整容器资源时，
  一旦资源调整进入 `Deferred` 状态，此前只能通过驱逐并重新调度**正在纵向扩容的** Pod 本身来解决
  （或等待集群自动扩缩器拉起更大的节点并重建该 Pod）——
  这会抵消原地垂直扩缩的零重启优势。
  有了原地调整的调度器抢占，Kubernetes 改为抢占该节点上优先级较低的 Pod，
  让更高优先级的工作负载无需重启即可原地获得新资源。

<!--
* **Automated, policy-aware capacity reclamation**: Instead of operators manually evicting lower-priority Pods to unblock a stuck resize, `kube-scheduler` reclaims capacity automatically using the same priority and disruption controls clusters already rely on—honoring `PriorityClass` weights, `preemptionPolicy`, `PodDisruptionBudget`s, and graceful termination periods.
-->
* **自动化且感知策略的容量回收**：运维人员不必再手动驱逐低优先级 Pod 来解除资源调整请求的阻塞，
  `kube-scheduler` 会使用集群已经依赖的同一套优先级和干扰控制机制自动回收容量 ——
  遵循 `PriorityClass` 权重、`preemptionPolicy`、`PodDisruptionBudget` 以及体面终止期限。

<!--
## Try it out in Kubernetes v1.38
-->
## 在 Kubernetes v1.38 中试用 {#try-it-out-in-kubernetes-v1-38}

<!--
Because `InPlacePodVerticalScalingSchedulerPreemption` is enabled by default in Kubernetes v1.38, you no longer need custom feature-gate flags to test resize preemption locally. Follow the [Scheduler Preemption for In-Place Pod Resize](/docs/tutorials/cluster-management/scheduler-preemption-in-place-pod-resize/) tutorial for a complete hands-on walkthrough where you will:
-->
由于 `InPlacePodVerticalScalingSchedulerPreemption` 在 Kubernetes v1.38 中默认启用，
你不再需要自定义的特性门控参数，就能在本地测试资源调整抢占。
请按照[原地调整 Pod 资源的调度器抢占](/docs/tutorials/cluster-management/scheduler-preemption-in-place-pod-resize/)教程完成一次完整的动手演练，
在演练中你将：

<!--
* Spin up a single-node Kubernetes v1.38 [`kind`](https://kind.sigs.k8s.io/) cluster (or use any v1.38+ cluster) and deploy high- and low-priority Pods that fill almost all allocatable CPU.
* Temporarily opt the node out via `spec.podPreemptionPolicy.disableResizePreemption` and request an in-place CPU scale-up on the high-priority Pod to observe `ResizeDeferred` and the Beta `FailedScheduling` warning event.
* Remove the node-level override and watch `kube-scheduler` preempt the low-priority Pod so the kubelet actuates the CPU increase in place with zero container restarts.
-->
* 启动一个单节点 Kubernetes v1.38 [`kind`](https://kind.sigs.k8s.io/) 集群
  （或使用任意 v1.38+ 集群），并部署几乎占满全部可分配 CPU 的高优先级和低优先级 Pod。
* 通过 `spec.podPreemptionPolicy.disableResizePreemption` 临时让该节点退出资源调整抢占，
  并对高优先级 Pod 请求原地纵向扩容 CPU，以观察 `ResizeDeferred`
  以及 Beta 阶段的 `FailedScheduling` 警告事件。
* 移除节点级覆写，观察 `kube-scheduler` 抢占低优先级 Pod，
  从而让 kubelet 在容器零重启的情况下原地完成 CPU 扩容。

<!--
## What changed from Alpha to Beta
-->
## 从 Alpha 到 Beta 的变化 {#what-changed-from-alpha-to-beta}

<!--
Graduating scheduler preemption for in-place Pod resize to Beta involved hardening the coordination loop between `kube-scheduler` and `kubelet`, tightening preemption accuracy under contention, adding framework extensibility, and introducing production-ready observability.
-->
将原地调整 Pod 资源的调度器抢占进阶至 Beta，
涉及加固 `kube-scheduler` 与 `kubelet` 之间的协调回路、
提高资源争用情况下的抢占准确性、增加框架可扩展性，以及引入生产就绪的可观测性。
