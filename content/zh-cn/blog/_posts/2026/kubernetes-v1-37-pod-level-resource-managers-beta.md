---
layout: blog
title: "Kubernetes v1.37：Pod 级资源管理器进阶至 Beta"
date: 2026-09-15T10:30:00-08:00
slug: kubernetes-v1-37-pod-level-resource-managers-beta
author: Kevin Torres Martinez (Google)
translator: >
  [Jin Li](https://github.com/qlijin) (UOS)
---

<!--
layout: blog
title: "Kubernetes v1.37: Pod-Level Resource Managers graduated to Beta"
date: 2026-09-15T10:30:00-08:00
slug: kubernetes-v1-37-pod-level-resource-managers-beta
author: Kevin Torres Martinez (Google)
-->

<!--
With the release of Kubernetes v1.37, the **Pod-Level Resource Managers**
feature has graduated to **Beta** status (disabled by default)!

First introduced as an Alpha feature in
[Kubernetes v1.36](/blog/2026/05/01/kubernetes-v1-36-feature-pod-level-resource-managers-alpha/),
this enhancement builds on
[Pod-Level Resources](/blog/2025/09/22/kubernetes-v1-34-pod-level-resources/) by
equipping Kubelet's Topology Manager, CPU Manager, and Memory Manager to use
Pod-level resource declarations (`.spec.resources`) directly when making
hardware placement decisions.
-->
随着 Kubernetes v1.37 的发布，**Pod 级资源管理器**（Pod-Level Resource Managers）
特性已进阶至 **Beta** 阶段（默认禁用）！

这项增强最初作为 Alpha 特性在
[Kubernetes v1.36](/zh-cn/blog/2026/05/01/kubernetes-v1-36-feature-pod-level-resource-managers-alpha/)
中引入，并在
[Pod 级资源（Pod-Level Resources）](/zh-cn/blog/2025/09/22/kubernetes-v1-34-pod-level-resources/)
的基础上构建。
它让 `kubelet` 的拓扑管理器（Topology Manager）、
CPU 管理器（CPU Manager）和内存管理器（Memory Manager）
在作出硬件放置决策时，可以直接使用 Pod 级资源声明（`.spec.resources`）。

<!--
## Bringing pod-level resources to node managers

Before this feature, obtaining exclusive NUMA-aligned CPU cores or memory for
latency-critical applications forced cluster operators into an all-or-nothing
choice: assign integer resource requests to *every* container in the Pod, or
forfeit exclusive NUMA alignment entirely. For modern workloads running
lightweight sidecars (such as logging agents or telemetry exporters), allocating
dedicated physical cores to auxiliary containers was wasteful.

Pod-Level Resource Managers solves this challenge by enabling hybrid allocation
models. The Kubelet can reserve exclusive NUMA-aligned resources for primary
application containers while placing non-Guaranteed sidecars into a pod-isolated
shared pool. This ensures primary workloads get unthrottled, NUMA-local
performance while sidecars benefit from running in a pod-isolated shared pool,
enjoying local NUMA alignment and protection from external node interference
without consuming dedicated physical cores.
-->
## 为节点资源管理器引入 Pod 级资源 {#bringing-pod-level-resources-to-node-managers}

此特性推出前，延迟敏感型应用要获得独占且经过非统一内存访问（Non-Uniform Memory Access，NUMA）
对齐的 CPU 核心或内存，集群运维人员只能做出“全有或全无”的选择：
为 Pod 中的**每个**容器设置整数资源请求，否则就完全放弃独占的 NUMA 对齐。
对于运行轻量级边车（例如日志代理或遥测导出器）的现代工作负载，
为辅助容器分配专用物理核心会造成浪费。

Pod 级资源管理器通过支持混合分配模型解决了这一难题。
`kubelet` 可以为主要应用容器预留独占的 NUMA 对齐资源，
同时将非 Guaranteed 的边车放入 Pod 隔离的共享池。
这样，主要工作负载可获得不受节流的 NUMA 本地性能表现，
边车则能在 Pod 隔离的共享池中运行，既能获得本地 NUMA 对齐，
又能免受节点上的外部干扰，而且无需占用专用物理核心。

<!--
## What's new in Beta

Graduating to Beta brings key operational and API enhancements:

*   **Graduation to Beta:** Controlled by the `PodLevelResourceManagers` feature
    gate, available to opt in (disabled by default) in Kubernetes v1.37.
*   **PodResources API Reporting:** The `v1` PodResources gRPC service
    (`PodResourcesLister`) introduces top-level `cpu_ids` and `memory` fields on
    `PodResources` responses. Monitoring tools and device plugins can query
    pod-level exclusive assignments directly without double-counting container
    allocations.
-->
## Beta 阶段的新变化 {#whats-new-in-beta}

进阶至 Beta 带来了关键的运维和 API 增强：

* **进阶至 Beta：** 此特性由 `PodLevelResourceManagers` 特性门控控制，
  在 Kubernetes v1.37 中可选择启用（默认禁用）。
* **PodResources API 报告：** `v1` PodResources gRPC 服务（`PodResourcesLister`）
  在 `PodResources` 响应中引入了顶层 `cpu_ids` 和 `memory` 字段。
  监控工具和设备插件可以直接查询 Pod 级独占分配，避免重复计算容器级分配。

<!--
## Getting started and providing feedback

For a deep dive into the technical details and configuration of this feature,
check out the official documentation:

*   [Pod-level resource managers](/docs/concepts/resource-management/pod-level-resource-managers/)
*   [Pod-level resource managers reference](/docs/reference/node/pod-level-resource-managers/)
-->
## 开始使用并提供反馈 {#getting-started-and-providing-feedback}

若要深入了解此特性的技术细节和配置，请查阅官方文档：

* [Pod 级资源管理器](/zh-cn/docs/concepts/resource-management/pod-level-resource-managers/)
* [Pod 级资源管理器参考](/zh-cn/docs/reference/node/pod-level-resource-managers/)

<!--
To follow a step-by-step tutorial on configuring and deploying workloads:

*   [Use pod-level resources with Kubelet resource managers](/docs/tutorials/cluster-management/use-pod-level-resource-managers/)
-->
若要按照分步教程配置和部署工作负载，请参阅：

* [使用 Pod 级资源与 `kubelet` 资源管理器](/zh-cn/docs/tutorials/cluster-management/use-pod-level-resource-managers/)

<!--
To learn more about how to assign resources to pods:

*   [Assign Pod-level CPU and memory resources](/docs/tasks/configure-pod-container/assign-pod-level-resources/)
-->
若要进一步了解如何为 Pod 分配资源，请参阅：

* [分配 Pod 级 CPU 和内存资源](/zh-cn/docs/tasks/configure-pod-container/assign-pod-level-resources/)

<!--
As this feature moves through Beta toward GA, your feedback is invaluable.
Please report any issues or share your experiences via the standard Kubernetes
communication channels:

*   Slack: [#sig-node](https://kubernetes.slack.com/messages/sig-node)
*   [Mailing list](https://groups.google.com/forum/#!forum/kubernetes-sig-node)
*   [Open Community Issues/PRs](https://github.com/kubernetes/community/labels/sig%2Fnode)
-->
随着此特性从 Beta 阶段迈向正式发布（General Availability，GA），你的反馈至关重要。
欢迎通过 Kubernetes 的标准沟通渠道报告问题或分享使用经验：

* Slack：[#sig-node](https://kubernetes.slack.com/messages/sig-node)
* [邮件列表](https://groups.google.com/forum/#!forum/kubernetes-sig-node)
* [开放的社区 Issue/PR](https://github.com/kubernetes/community/labels/sig%2Fnode)
