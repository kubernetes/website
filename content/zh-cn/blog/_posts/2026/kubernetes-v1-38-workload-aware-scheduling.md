---
layout: blog
title: "Kubernetes v1.38：工作负载感知调度核心现已进阶到 Beta"
date: 2026-12-17T10:30:00-08:00
slug: kubernetes-v1-38-workload-aware-scheduling
author: >
  Antoni Zawodny (Google),
  Dominik Marciński (Google),
  Heba Elayoty (Microsoft),
  Maciej Wyrzuc (Google),
  Matt Matejczyk (Google)
translator: >
  [Paco Xu](https://github.com/pacoxu) (DaoCloud)
---
<!--
layout: blog
title: "Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta"
date: 2026-12-17T10:30:00-08:00
slug: kubernetes-v1-38-workload-aware-scheduling
author: >
  Antoni Zawodny (Google),
  Dominik Marciński (Google),
  Heba Elayoty (Microsoft),
  Maciej Wyrzuc (Google),
  Matt Matejczyk (Google)
-->

<!--
AI/ML training, batch processing and other distributed workloads need the scheduler
to treat a group of Pods as one unit:
place all of it or none of it, keep it close together on the network,
and preempt it as a whole rather than Pod by Pod.
Since Kubernetes v1.35, the Workload-Aware Scheduling (WAS) effort has been building
these capabilities into `kube-scheduler`, one release at a time.
-->
AI/ML 训练、批处理以及其他分布式工作负载需要调度器将一组 Pod 视为一个整体：
要么全部放置，要么一个都不放置；让这些 Pod 在网络上彼此靠近；
并以整体而非逐个 Pod 的方式对其执行抢占。
自 Kubernetes v1.35 起，工作负载感知调度（Workload-Aware Scheduling，WAS）
相关工作一直在逐个版本地将这些能力构建到 `kube-scheduler` 中。

<!--
In Kubernetes v1.38, topology-aware scheduling and the CompositePodGroup API graduate to Beta.
They join gang scheduling and workload-aware preemption, which got there in v1.37,
so for the first time the entire WAS core is in Beta.
Workload controllers get a common language for these features, too:
the building blocks they embed in their own APIs graduate alongside the core,
so gang scheduling or a topology constraint looks the same on a Job, a Deployment,
or any other workload whose controller adopts them.
The Job integration built on them is Beta, and the Deployment integration debuts in Alpha.
-->
在 Kubernetes v1.38 中，拓扑感知调度和 CompositePodGroup API 进阶到 Beta。
编组调度和工作负载感知抢占已在 v1.37 中进阶到 Beta，
因此整个 WAS 核心首次全部处于 Beta 阶段。
工作负载控制器也获得了描述这些特性的通用语言：
控制器嵌入到自身 API 中的构建块与核心特性一同进阶，
因此无论是在 Job、Deployment 上，还是在任何采用这些构建块的控制器所管理的其他工作负载上，
编组调度或拓扑约束的写法都完全相同。
基于这些构建块的 Job 集成处于 Beta 阶段，而 Deployment 集成首次以 Alpha 形式亮相。

<!--
This release is less about new concepts and more about making the existing ones dependable.
`kube-apiserver` and `kube-scheduler` now enforce the same consistency rules at every level of a workload,
scheduling failures are reported on the objects you would check first,
preemption prefers cheaper victims,
and topology-aware scheduling stays fast in large clusters because it no longer evaluates every possible placement.
-->
此版本的重点不在于引入新概念，而在于让现有概念变得可靠。
`kube-apiserver` 和 `kube-scheduler` 现在会在工作负载的每个层级上执行相同的一致性规则；
调度失败会报告在你最先会检查的对象上；
抢占会优先选择代价更低的被抢占者；
拓扑感知调度不再评估每一个可能的放置方案，因而在大规模集群中依然能够保持高效。

<!--
## Workload-aware scheduling in v1.38 at a glance {#was-core}
-->
## v1.38 工作负载感知调度概览 {#was-core}

<!--
| Area | KEP | Stage in v1.38 | Feature gate | Change since v1.37 |
| --- | --- | --- | --- | --- |
| [Gang scheduling, Workload and PodGroup APIs](#gang-scheduling) | [KEP-4671](https://www.kubernetes.dev/resources/keps/4671/) | Beta | `GenericWorkload` | Stays in Beta |
| [Workload-aware preemption](#workload-aware-preemption) | [KEP-5710](https://www.kubernetes.dev/resources/keps/5710/) | Beta | `GenericWorkload` | Stays in Beta; the PodGroup `preemptionPolicy` field joins the Beta |
| [Topology-aware scheduling](#topology-aware-scheduling) | [KEP-5732](https://www.kubernetes.dev/resources/keps/5732/) | Beta | `TopologyAwareWorkloadScheduling` | Graduates from Alpha |
| [CompositePodGroup API](#compositepodgroup-api) | [KEP-6012](https://www.kubernetes.dev/resources/keps/6012/) | Beta | `CompositePodGroup` | Graduates from Alpha; now served in `v1beta1` |
| [Controller integration APIs](#controller-integration-apis) | [KEP-6089](https://www.kubernetes.dev/resources/keps/6089/) | Beta | None of its own | Graduates from Alpha; building blocks move to `scheduling.k8s.io/v1` |
| [Job controller integration](#job-integration) | [KEP-5547](https://www.kubernetes.dev/resources/keps/5547/) | Beta | `WorkloadWithJob` | Graduates from Alpha |
| [Deployment controller integration](#deployment-integration) | [KEP-6276](https://www.kubernetes.dev/resources/keps/6276/) | Alpha | `WorkloadWithDeployment` | New in v1.38 |
-->
| 领域 | KEP | v1.38 阶段 | 特性门控 | 自 v1.37 以来的变化 |
| --- | --- | --- | --- | --- |
| [编组调度、Workload 和 PodGroup API](#gang-scheduling) | [KEP-4671](https://www.kubernetes.dev/resources/keps/4671/) | Beta | `GenericWorkload` | 保持 Beta |
| [工作负载感知抢占](#workload-aware-preemption) | [KEP-5710](https://www.kubernetes.dev/resources/keps/5710/) | Beta | `GenericWorkload` | 保持 Beta；PodGroup 的 `preemptionPolicy` 字段也进入 Beta |
| [拓扑感知调度](#topology-aware-scheduling) | [KEP-5732](https://www.kubernetes.dev/resources/keps/5732/) | Beta | `TopologyAwareWorkloadScheduling` | 从 Alpha 进阶 |
| [CompositePodGroup API](#compositepodgroup-api) | [KEP-6012](https://www.kubernetes.dev/resources/keps/6012/) | Beta | `CompositePodGroup` | 从 Alpha 进阶；现以 `v1beta1` 版本提供 |
| [控制器集成 API](#controller-integration-apis) | [KEP-6089](https://www.kubernetes.dev/resources/keps/6089/) | Beta | 无独立的特性门控 | 从 Alpha 进阶；构建块移至 `scheduling.k8s.io/v1` |
| [Job 控制器集成](#job-integration) | [KEP-5547](https://www.kubernetes.dev/resources/keps/5547/) | Beta | `WorkloadWithJob` | 从 Alpha 进阶 |
| [Deployment 控制器集成](#deployment-integration) | [KEP-6276](https://www.kubernetes.dev/resources/keps/6276/) | Alpha | `WorkloadWithDeployment` | v1.38 新增 |

<!--
All of these feature gates are disabled by default, and so is the `scheduling.k8s.io/v1beta1` API group;
[Getting started](#getting-started) lists what to enable.
-->
上述特性门控默认均处于禁用状态，`scheduling.k8s.io/v1beta1` API 组也是如此；
[快速开始](#getting-started)一节列出了需要启用的内容。

<!--
The plan for this release originally included graduating the Workload and PodGroup APIs,
gang scheduling and workload-aware preemption to General Availability (GA).
With work on preemption still in progress, they stay in Beta for one more release,
and GA is now targeted for v1.39.
-->
此版本最初的计划还包括将 Workload 和 PodGroup API、编组调度以及工作负载感知抢占进阶到正式可用（GA）。
由于抢占相关工作仍在进行中，它们将在 Beta 阶段再停留一个版本，
GA 目标现调整为 v1.39。

<!--
If you tried any of these features in v1.37, each area section below ends with
the behavior changes to check before you upgrade.
-->
如果你在 v1.37 中试用过这些特性，请留意下文每个领域小节的末尾，
那里列出了升级前需要检查的行为变更。

<!--
## Gang scheduling and the Workload and PodGroup APIs {#gang-scheduling}
-->
## 编组调度以及 Workload 和 PodGroup API {#gang-scheduling}

<!--
The Workload and PodGroup APIs, together with gang scheduling, remain in Beta in v1.38.
Most of the work in this release went into the extension point that gang scheduling is built on,
and into making it obvious why a group is not being scheduled.
-->
Workload 和 PodGroup API 以及编组调度在 v1.38 中仍处于 Beta 阶段。
此版本的大部分工作集中在编组调度所依赖的扩展点上，
以及让用户能够一目了然地知道某个组为何没有被调度。

<!--
### `PlacementFeasible` is now a configurable extension point
-->
### `PlacementFeasible` 现在是可配置的扩展点 {#placementfeasible-is-now-a-configurable-extension-point}

<!--
During a [PodGroup scheduling cycle](/docs/concepts/scheduling-eviction/podgroup-scheduling/),
`kube-scheduler` evaluates the Pods of a PodGroup one by one against a single snapshot of the cluster.
After each Pod, `PlacementFeasible` plugins check whether the PodGroup meets its requirements,
or can still meet them, so the scheduler can give up early when it can't.
The `GangScheduling` plugin uses this to enforce `minCount`.
For a CompositePodGroup, the same check runs after each of its child groups is evaluated,
which is how `GangScheduling` enforces `minGroupCount`.
-->
在 [PodGroup 调度周期](/zh-cn/docs/concepts/scheduling-eviction/podgroup-scheduling/)中，
`kube-scheduler` 会基于同一个集群快照，逐个评估 PodGroup 中的 Pod。
每评估完一个 Pod，`PlacementFeasible` 插件都会检查该 PodGroup 是否满足其要求，
或者是否仍有可能满足这些要求，从而使调度器在无法满足时能够尽早放弃。
`GangScheduling` 插件借助这一机制来强制执行 `minCount`。
对于 CompositePodGroup，每评估完它的一个子组，都会运行相同的检查，
`GangScheduling` 正是通过这种方式来强制执行 `minGroupCount`。

<!--
Starting with v1.38, you can configure `placementFeasible` in
[`KubeSchedulerConfiguration`](/docs/reference/scheduling/config/#extension-points)
like any other extension point, so out-of-tree plugins can add their own feasibility rules for PodGroups.
Because it now covers what gang scheduling previously used `Permit` for,
the `GangScheduling` plugin no longer implements `Permit`;
it works only through `PreEnqueue` and `PlacementFeasible`.
-->
从 v1.38 开始，你可以像配置其他扩展点一样，在
[`KubeSchedulerConfiguration`](/zh-cn/docs/reference/scheduling/config/#extension-points)
中配置 `placementFeasible`，从而让树外插件为 PodGroup 添加自己的可行性规则。
由于该扩展点现在已涵盖编组调度以前借助 `Permit` 实现的功能，
`GangScheduling` 插件不再实现 `Permit`，
而是仅通过 `PreEnqueue` 和 `PlacementFeasible` 工作。

<!--
### Clearer reasons when a group cannot be scheduled
-->
### 组无法调度时给出更清晰的原因 {#clearer-reasons-when-a-group-cannot-be-scheduled}

<!--
When a PodGroup fails as a whole, its Pods no longer repeat the group's failure details.
Their `PodScheduled` condition just points at the group
(`parent pod group "training-workers" is unschedulable`),
and the details are reported once, in the `PodGroupInitiallyScheduled` condition of the PodGroup.
For a gang that can't reach its `minCount`, that condition now says how close the gang got:
how many Pods were scheduled, how many were found unschedulable, and how many weren't evaluated yet.
-->
当 PodGroup 作为一个整体调度失败时，其中的 Pod 不再重复该组的失败详情。
这些 Pod 的 `PodScheduled` 状况只会指向所属的组
（`parent pod group "training-workers" is unschedulable`），
详细信息只会在 PodGroup 的 `PodGroupInitiallyScheduled` 状况中报告一次。
对于无法达到 `minCount` 的编组，该状况现在会说明距离目标还差多少：
已调度了多少个 Pod、有多少个 Pod 被判定为不可调度，以及还有多少个 Pod 尚未被评估。

<!--
A new `PodGroupError` reason separates configuration problems from capacity problems.
If the Pods of a group don't all use the same `schedulerName`,
or don't match the group's `priority` or `preemptionPolicy`,
the scheduler reports `PodGroupError` on the PodGroup instead of trying to schedule it.
-->
新的 `PodGroupError` 原因用于将配置问题与容量问题区分开来。
如果某个组中的 Pod 没有全部使用相同的 `schedulerName`，
或者与该组的 `priority` 或 `preemptionPolicy` 不一致，
调度器会在 PodGroup 上报告 `PodGroupError`，而不会尝试调度它。

<!--
### A note for controller authors
-->
### 给控制器作者的提示 {#a-note-for-controller-authors}

<!--
`kube-scheduler` identifies a PodGroup by its namespace and name.
If a controller replaces a PodGroup with a new one that has the same name but a different scheduling policy,
Pods can be placed according to the wrong policy.
Use a new name for every runtime PodGroup instance, for example by deriving it from the UID of the owning object.
-->
`kube-scheduler` 通过名字空间和名称来识别 PodGroup。
如果控制器用一个同名但调度策略不同的新 PodGroup 替换了原有的 PodGroup，
Pod 可能会按照错误的策略被放置。
请为每个运行时 PodGroup 实例使用新的名称，例如根据其所属对象的 UID 来派生名称。

<!--
### Metrics {#gang-scheduling-metrics}
-->
### 指标 {#gang-scheduling-metrics}

<!--
The PodGroup scheduling and queue metrics now distinguish between PodGroups and CompositePodGroups:

* `scheduler_podgroup_schedule_attempts_total`, `scheduler_podgroup_scheduling_attempt_duration_seconds`
  and `scheduler_podgroup_scheduling_algorithm_duration_seconds` have a new `entity` label
  (`podgroup` or `compositepodgroup`).
  `scheduler_podgroup_scheduling_algorithm_duration_seconds` also gains a `profile` label.
* The `type` label of `scheduler_queued_entities` and `scheduler_queue_incoming_entities_total`
  is renamed to `entity` (`pod`, `podgroup` or `compositepodgroup`).
-->
PodGroup 调度指标和队列指标现在会区分 PodGroup 和 CompositePodGroup：

* `scheduler_podgroup_schedule_attempts_total`、`scheduler_podgroup_scheduling_attempt_duration_seconds`
  和 `scheduler_podgroup_scheduling_algorithm_duration_seconds` 新增了 `entity` 标签
  （取值为 `podgroup` 或 `compositepodgroup`）。
  `scheduler_podgroup_scheduling_algorithm_duration_seconds` 还新增了 `profile` 标签。
* `scheduler_queued_entities` 和 `scheduler_queue_incoming_entities_total` 的 `type` 标签
  被重命名为 `entity`（取值为 `pod`、`podgroup` 或 `compositepodgroup`）。

<!--
**Other improvements:**

* Once `PodGroupInitiallyScheduled` is `True`, it stays `True`:
  a race that could flip it back to `False` is fixed.
* Optimizations of the scheduling queue for PodGroups that are still waiting for their Pods to be created.
* If a PodGroup is deleted and recreated under the same name while the scheduler's watch is interrupted,
  the scheduler now treats it as a new object instead of an update of the old one.
-->
**其他改进：**

* `PodGroupInitiallyScheduled` 一旦变为 `True`，就会一直保持为 `True`：
  修复了一个可能使其翻转回 `False` 的竞争条件。
* 针对仍在等待其 Pod 被创建的 PodGroup，优化了调度队列。
* 如果在调度器的 watch 中断期间，某个 PodGroup 被删除并以相同名称重新创建，
  调度器现在会将其视为新对象，而不是旧对象的一次更新。

<!--
**Upgrading from v1.37:**

* If a custom `KubeSchedulerConfiguration` lists `GangScheduling` under `plugins.permit.enabled`,
  remove that entry before upgrading; otherwise `kube-scheduler` fails to start.
* Update dashboards and alerts that filter `scheduler_queued_entities` or
  `scheduler_queue_incoming_entities_total` by the `type` label; the label is now called `entity`.
-->
**从 v1.37 升级：**

* 如果自定义的 `KubeSchedulerConfiguration` 在 `plugins.permit.enabled` 下列出了 `GangScheduling`，
  请在升级前删除该条目；否则 `kube-scheduler` 将无法启动。
* 如果仪表板和告警按 `type` 标签过滤 `scheduler_queued_entities` 或
  `scheduler_queue_incoming_entities_total`，请对其进行更新；该标签现已更名为 `entity`。

<!--
## Workload-aware preemption {#workload-aware-preemption}
-->
## 工作负载感知抢占 {#workload-aware-preemption}

<!--
Workload-aware preemption lets `kube-scheduler` evict lower-priority Pods and groups
across many nodes at once to make room for a whole PodGroup,
while honoring the `disruptionMode` of the groups it preempts.
It remains in Beta in v1.38 as part of the `GenericWorkload` feature gate,
and it got considerably better at choosing what to preempt.
-->
工作负载感知抢占使 `kube-scheduler` 能够一次性跨多个节点驱逐优先级较低的 Pod 和组，
为整个 PodGroup 腾出空间，同时遵循被抢占组的 `disruptionMode`。
在 v1.38 中，它作为 `GenericWorkload` 特性门控的一部分仍处于 Beta 阶段，
并且在选择抢占对象方面有了显著改进。

<!--
### Victim-aware node ranking
-->
### 感知被抢占者的节点排名 {#victim-aware-node-ranking}

<!--
To find room for a preemptor PodGroup, the scheduler simulates removing all potential victims,
runs the PodGroup scheduling algorithm once, and then reprieves as many victims as it can.
Until now, all nodes looked equally empty during that simulated pass,
so the Pods of the preemptor could scatter across nodes with expensive victims
even when free nodes, or nodes already being cleared for the same group, were available.
-->
为了给抢占者 PodGroup 找到空间，调度器会模拟移除所有潜在的被抢占者，
运行一次 PodGroup 调度算法，然后尽可能多地豁免被抢占者。
在这之前，在这一模拟过程中所有节点看起来都同样空闲，
因此即使存在空闲节点或已经在为同一组腾空的节点，
抢占者的 Pod 也可能分散到存在高代价被抢占者的节点上。

<!--
In v1.38, the `DefaultPreemption` plugin ranks candidate nodes by preemption cost during that pass,
before filtering and scoring is performed for each Pod of the group.
When a Pod of the group is tentatively placed on a node, all potential victims on that node become *condemned*.
This simplification keeps ranking fast, but a condemned victim can still be reprieved at the end.
The ranking works as follows:
-->
在 v1.38 中，`DefaultPreemption` 插件会在这一模拟过程中，
在为组内每个 Pod 执行过滤和打分之前，按抢占代价对候选节点进行排名。
当组内某个 Pod 被暂定放置到某个节点上时，该节点上所有潜在的被抢占者都会成为待驱逐（*condemned*）对象。
这种简化可以保持排名的高效，但待驱逐的被抢占者最终仍可能被豁免。
排名规则如下：

<!--
1. Nodes that need no additional evictions rank best.
   These are nodes without potential victims, and nodes whose victims were already condemned
   by earlier Pods of the same group (for example, the remaining nodes of a multi-node victim group
   with the `all` disruption mode).
2. Other nodes are ordered by preemption cost: fewer PodDisruptionBudget violations first,
   lower-priority victims first, then fewer of them at each priority level,
   and finally less important victim types (individual Pods before PodGroups with mode `all`,
   PodGroups before CompositePodGroups, smaller groups before larger ones).
3. Score plugins only break ties between feasible nodes within the best available rank.
4. Ranks are recomputed for each Pod of the group,
   so later Pods take into account the victims condemned by earlier ones.
-->
1. 无需额外驱逐的节点排名最高。
   这类节点包括没有潜在被抢占者的节点，以及其上的被抢占者已被同组中先前的 Pod 判定为待驱逐的节点
   （例如，干扰模式为 `all` 的跨多节点被抢占组所在的其余节点）。
2. 其他节点按抢占代价排序：违反 PodDisruptionBudget 次数较少的优先，
   被抢占者优先级较低的优先，然后是每个优先级上被抢占者数量较少的优先，
   最后是被抢占者类型重要性较低的优先（单个 Pod 先于模式为 `all` 的 PodGroup，
   PodGroup 先于 CompositePodGroup，较小的组先于较大的组）。
3. 打分插件仅用于在最佳可用排名内的可行节点之间打破平局。
4. 组内每个 Pod 都会重新计算排名，
   因此后面的 Pod 会考虑之前的 Pod 已判定为待驱逐的被抢占者。

<!--
As a result, the scheduler packs the preemptor onto free nodes and already-disrupted victim groups first,
minimizing unnecessary evictions across the rest of the cluster.
To track condemned victims, `DefaultPreemption` now also implements the `Reserve` extension point,
which is enabled by default when the `GenericWorkload` feature gate is enabled.
-->
因此，调度器会优先将抢占者紧凑地放置到空闲节点和已受干扰的被抢占组上，
从而尽量减少集群其余部分中不必要的驱逐。
为了跟踪待驱逐的被抢占者，`DefaultPreemption` 现在还实现了 `Reserve` 扩展点，
在启用 `GenericWorkload` 特性门控时，该扩展点默认处于启用状态。

<!--
### Group-level preemption policy joins the Beta
-->
### 组级抢占策略进入 Beta {#group-level-preemption-policy-joins-the-beta}

<!--
In v1.37, PodGroups, CompositePodGroups and Workload templates gained a `preemptionPolicy` field,
gated by the separate Alpha `PodGroupPreemptionPolicy` feature gate.
In v1.38 that feature gate is removed, and the field is part of the Beta API,
gated by `GenericWorkload` (and by `CompositePodGroup` for CompositePodGroups).
-->
在 v1.37 中，PodGroup、CompositePodGroup 和 Workload 模板新增了 `preemptionPolicy` 字段，
该字段受单独的 Alpha 特性门控 `PodGroupPreemptionPolicy` 控制。
在 v1.38 中，该特性门控已被移除，该字段成为 Beta API 的一部分，
受 `GenericWorkload` 控制（对于 CompositePodGroup，还受 `CompositePodGroup` 控制）。

<!--
The field works like `preemptionPolicy` on Pods: when a PodGroup or
CompositePodGroup is created and the field is omitted,
the priority admission controller fills it in from the group's PriorityClass
or from the global default class.
It is authoritative for the whole group.
A PodGroup with `preemptionPolicy: Never` never triggers workload-aware preemption,
and every Pod in the group must use the same policy as the group:
-->
该字段的作用与 Pod 上的 `preemptionPolicy` 类似：在创建 PodGroup 或
CompositePodGroup 时，如果省略了该字段，
优先级准入控制器会根据该组的 PriorityClass 或全局默认 PriorityClass 来填充该字段。
整个组以该字段为准。
设置了 `preemptionPolicy: Never` 的 PodGroup 永远不会触发工作负载感知抢占，
并且组内每个 Pod 都必须使用与该组相同的策略：

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority-nonpreempting
value: 1000000
preemptionPolicy: Never
---
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  name: analytics-workers
spec:
  priorityClassName: high-priority-nonpreempting
  # preemptionPolicy: Never 会从 PriorityClass 中填充。
  schedulingPolicy:
    gang:
      minCount: 8
```

<!--
Two consistency rules come with it:

* `kube-apiserver` rejects newly created Workloads whose templates don't all share
  the same `preemptionPolicy`, as it already did for `priorityClassName` and `priority`.
* `kube-scheduler` doesn't schedule a PodGroup whose Pods don't match its `preemptionPolicy`,
  and reports the mismatch with the `PodGroupError` reason.
-->
随之而来的是两条一致性规则：

* 如果新创建的 Workload 中各模板的 `preemptionPolicy` 不完全相同，`kube-apiserver` 会拒绝该 Workload，
  这与其已有的对 `priorityClassName` 和 `priority` 的处理方式相同。
* 如果 PodGroup 中的 Pod 与该组的 `preemptionPolicy` 不一致，`kube-scheduler` 不会调度该 PodGroup，
  并以 `PodGroupError` 原因报告这一不一致。

<!--
PodGroups created in v1.37 without `preemptionPolicy` keep working:
for them, the scheduler falls back to the previous behavior,
which requires all Pods in the group to share the same `preemptionPolicy` and uses it for the group.
-->
在 v1.37 中创建且未设置 `preemptionPolicy` 的 PodGroup 仍可继续工作：
对于这类 PodGroup，调度器会回退到以前的行为，
即要求组内所有 Pod 使用相同的 `preemptionPolicy`，并将其用作该组的策略。

<!--
### Metrics
-->
### 指标 {#metrics}

<!--
Workload-aware preemption metrics now tell PodGroup and CompositePodGroup
preemptors apart, and report what kind of victims were evicted:

* `scheduler_workload_preemption_attempts_total` and `scheduler_workload_preemption_victims`
  have a new `preemptor` label (`podgroup` or `compositepodgroup`).
* `scheduler_preemption_evaluation_duration_seconds` now reports CompositePodGroup preemptors
  as `compositepodgroup`.
* `scheduler_preemption_workload_disruptions` has a new `victim` label. A disruption is either
  a whole group evicted with the `all` disruption mode (`victim` is `podgroup` or
  `compositepodgroup`, the type of its topmost `all` group), or a single Pod evicted on
  its own (`victim="pod"`).
* `scheduler_framework_extension_point_duration_seconds` reports the time spent ranking
  nodes during preemption under `extension_point="RankNodes"`.
-->
工作负载感知抢占指标现在可以区分 PodGroup 抢占者和 CompositePodGroup 抢占者，
并报告被驱逐的被抢占者的类型：

* `scheduler_workload_preemption_attempts_total` 和 `scheduler_workload_preemption_victims`
  新增了 `preemptor` 标签（取值为 `podgroup` 或 `compositepodgroup`）。
* `scheduler_preemption_evaluation_duration_seconds` 现在会将 CompositePodGroup 抢占者
  报告为 `compositepodgroup`。
* `scheduler_preemption_workload_disruptions` 新增了 `victim` 标签。一次干扰要么是
  以 `all` 干扰模式驱逐的整个组（`victim` 为 `podgroup` 或 `compositepodgroup`，
  即其最顶层 `all` 组的类型），要么是被单独驱逐的单个 Pod（`victim="pod"`）。
* `scheduler_framework_extension_point_duration_seconds` 会在 `extension_point="RankNodes"`
  下报告抢占期间对节点进行排名所花费的时间。

<!--
**Other improvements:**

* The `all` disruption mode now requires the `gang` scheduling policy:
  `kube-apiserver` rejects new PodGroups, CompositePodGroups and Workload templates
  that combine `all` with the `basic` policy. Existing objects can still be updated.
* A Pod of a group with the `single` disruption mode is evicted on its own,
  so when choosing victims, the scheduler now ranks it like a standalone Pod of the same priority.
  Previously, such Pods were needlessly treated as more important than standalone Pods of the same priority,
  which were therefore evicted first.
* Fixed nomination handling for PodGroups: stale `nominatedNodeName` values of failed or
  unplaced PodGroup Pods are cleared, and so are the nominations of lower-priority
  Pods on the nodes nominated for a preempting PodGroup.
* At startup, `kube-scheduler` logs an error for every enabled `PostFilter` plugin
  that is not also enabled at `PodGroupPostFilter`, because such plugins never run for Pods of a PodGroup.
-->
**其他改进：**

* `all` 干扰模式现在要求使用 `gang` 调度策略：
  `kube-apiserver` 会拒绝将 `all` 与 `basic` 策略组合使用的新 PodGroup、CompositePodGroup 和 Workload 模板。
  现有对象仍然可以更新。
* 干扰模式为 `single` 的组中的 Pod 会被单独驱逐，
  因此在选择被抢占者时，调度器现在会将其视为相同优先级的独立 Pod 进行排名。
  以前，这类 Pod 被不必要地视为比相同优先级的独立 Pod 更重要，
  导致这些独立 Pod 会被优先驱逐。
* 修复了 PodGroup 的提名处理：会清除调度失败或未被放置的 PodGroup Pod 上过时的 `nominatedNodeName` 值，
  也会清除为执行抢占的 PodGroup 所提名的节点上低优先级 Pod 的提名。
* 启动时，对于每个已启用但未同时在 `PodGroupPostFilter` 处启用的 `PostFilter` 插件，
  `kube-scheduler` 都会记录一条错误日志，因为这类插件永远不会为 PodGroup 中的 Pod 运行。

<!--
**Upgrading from v1.37:**

* Remove `PodGroupPreemptionPolicy` from the `--feature-gates` flags;
  Kubernetes components refuse to start when they are given an unrecognized feature gate.
* New Workloads must use the same `preemptionPolicy` in all templates;
  a mix of set and unset values is rejected as well.
* New PodGroups, CompositePodGroups and Workload templates can no longer combine
  the `all` disruption mode with the `basic` scheduling policy.
* If a custom `KubeSchedulerConfiguration` disables `DefaultPreemption` at the `Reserve` extension point,
  workload-aware preemption falls back to unranked node selection.
* Adapt dashboards to reflect changes in workload-aware preemption metrics.
-->
**从 v1.37 升级：**

* 从 `--feature-gates` 参数中移除 `PodGroupPreemptionPolicy`；
  当 Kubernetes 组件收到无法识别的特性门控时，会拒绝启动。
* 新的 Workload 必须在所有模板中使用相同的 `preemptionPolicy`；
  已设置与未设置的值混用也会被拒绝。
* 新的 PodGroup、CompositePodGroup 和 Workload 模板不能再将
  `all` 干扰模式与 `basic` 调度策略组合使用。
* 如果自定义的 `KubeSchedulerConfiguration` 在 `Reserve` 扩展点处禁用了 `DefaultPreemption`，
  工作负载感知抢占会回退为不排名的节点选择方式。
* 调整仪表板，以反映工作负载感知抢占指标的变化。

<!--
## Topology-aware scheduling {#topology-aware-scheduling}
-->
## 拓扑感知调度 {#topology-aware-scheduling}

<!--
Topology-aware scheduling (TAS) keeps the Pods of a group within a single topology domain,
such as a rack or a zone, which matters for distributed training
and other workloads that are sensitive to network latency between their Pods.
You request it with a topology constraint on a PodGroup, or on its template in a Workload:
-->
拓扑感知调度（TAS）会将一个组中的 Pod 保持在单个拓扑域（例如一个机架或一个可用区）内，
这对于分布式训练以及其他对 Pod 之间网络延迟敏感的工作负载非常重要。
你可以通过在 PodGroup 上（或在 Workload 中该 PodGroup 的模板上）设置拓扑约束来请求这一能力：

```yaml
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  name: training-workers
spec:
  schedulingPolicy:
    gang:
      minCount: 8
  schedulingConstraints:
    topology:
    - key: topology.example.com/rack
```

<!--
For such a group, `kube-scheduler` generates candidate placements, one for each value of the rack label,
checks whether the group fits into each of them, and picks the best feasible one.
In v1.38, TAS graduates to Beta, behind the `TopologyAwareWorkloadScheduling` feature gate.
The Beta focuses on predictable performance in large clusters
and on working well with the rest of the WAS core.
-->
对于这样的组，`kube-scheduler` 会为机架标签的每个取值各生成一个候选放置方案，
检查该组能否放入其中的每一个方案，并从中选出最佳的可行方案。
在 v1.38 中，TAS 进阶到 Beta，受 `TopologyAwareWorkloadScheduling` 特性门控控制。
此次 Beta 的重点是在大规模集群中提供可预测的性能，
以及与 WAS 核心的其余部分良好协同。

<!--
### Bounded placement evaluation
-->
### 有界的放置方案评估 {#bounded-placement-evaluation}

<!--
Checking a placement means simulating the whole group on that placement's nodes,
so in large clusters with fine-grained topology keys, checking every candidate placement gets expensive.
Similar to how `percentageOfNodesToScore` limits node scoring for individual Pods,
the new `percentageOfPlacementsToScore` setting limits how many feasible placements the scheduler looks for
before it stops searching and scores the ones it found.
For example, if 500 placements are generated and the value is 30,
the scheduler stops after finding 150 feasible placements.
You can set it globally or per scheduling profile:
-->
检查一个放置方案意味着要在该方案的节点上模拟整个组，
因此在拓扑键粒度较细的大规模集群中，检查每一个候选放置方案的代价会很高。
与 `percentageOfNodesToScore` 限制单个 Pod 的节点打分类似，
新的 `percentageOfPlacementsToScore` 设置用于限制调度器在停止搜索、
并对已找到的放置方案进行打分之前，最多寻找多少个可行的放置方案。
例如，如果生成了 500 个放置方案，且该值为 30，
调度器会在找到 150 个可行的放置方案后停止搜索。
你可以全局设置该值，也可以按调度配置文件（Profile）分别设置：

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
percentageOfPlacementsToScore: 30
profiles:
- schedulerName: default-scheduler
```

<!--
When the setting is unset or `0`, the scheduler adapts the percentage to the size of the problem.
It decreases linearly from 100% when the generated placements contain few nodes in total,
to 10% when they contain 5,000 nodes, and keeps decreasing beyond that, down to a minimum of 5%.
The scheduler always tries to find at least one feasible placement.
-->
当该设置未设置或为 `0` 时，调度器会根据问题规模自适应地调整该百分比。
当生成的放置方案总共包含的节点很少时，该百分比为 100%，
随后线性下降，在包含 5,000 个节点时降至 10%，超过这一规模后继续下降，最低为 5%。
调度器始终会尝试至少找到一个可行的放置方案。

<!--
### Preemption and nominated nodes
-->
### 抢占与提名节点 {#preemption-and-nominated-nodes}

<!--
TAS works together with workload-aware preemption:
if no topology domain has enough free capacity,
the scheduler can preempt lower-priority workloads to make room for the group within a single domain.
After a preemption, the Pods of the group are nominated to the nodes being freed up.
Placement selection now respects these nominations and evaluates the placement
that contains the nominated nodes first,
so the group doesn't end up in a different domain than the one where victims were just evicted.
This also applies within CompositePodGroup hierarchies.
-->
TAS 与工作负载感知抢占协同工作：
如果没有任何拓扑域具有足够的空闲容量，
调度器可以抢占优先级较低的工作负载，从而在单个拓扑域内为该组腾出空间。
抢占发生后，该组的 Pod 会被提名到正在被腾空的节点上。
放置方案的选择现在会遵循这些提名，并优先评估包含被提名节点的放置方案，
从而避免该组最终落到与刚刚驱逐了被抢占者的拓扑域不同的另一个域中。
这一点同样适用于 CompositePodGroup 层次结构。

<!--
### Composable placement generation
-->
### 可组合的放置方案生成 {#composable-placement-generation}

<!--
You can now configure more than one `PlacementGenerate` plugin.
The scheduler runs them independently and intersects their results,
so you can combine topology-based placements with placements produced by another plugin,
for example an out-of-tree one.
-->
你现在可以配置多个 `PlacementGenerate` 插件。
调度器会独立运行这些插件，并对它们的结果取交集，
因此你可以将基于拓扑的放置方案与另一个插件（例如树外插件）生成的放置方案组合使用。

<!--
**Other improvements:**

* Nodes whose topology label value is an empty string are no longer treated as a topology domain.
* Placement metrics (`scheduler_generated_placements_total`, `scheduler_placement_evaluations_total`
  and `scheduler_placement_evaluation_duration_seconds`) now distinguish PodGroups from CompositePodGroups.
* As in v1.37, each group can specify a single topology constraint.
-->
**其他改进：**

* 拓扑标签值为空字符串的节点不再被视为一个拓扑域。
* 放置方案相关指标（`scheduler_generated_placements_total`、`scheduler_placement_evaluations_total`
  和 `scheduler_placement_evaluation_duration_seconds`）现在会区分 PodGroup 和 CompositePodGroup。
* 与 v1.37 一样，每个组只能指定一个拓扑约束。

<!--
**Upgrading from v1.37:**

* With `TopologyAwareWorkloadScheduling` enabled, the scheduler now evaluates an adaptive subset
  of placements by default. To keep evaluating all placements as in v1.37,
  set `percentageOfPlacementsToScore: 100`.
-->
**从 v1.37 升级：**

* 启用 `TopologyAwareWorkloadScheduling` 后，调度器现在默认只评估自适应选取的部分放置方案。
  如果希望像 v1.37 中那样继续评估所有放置方案，
  请设置 `percentageOfPlacementsToScore: 100`。

## CompositePodGroup API {#compositepodgroup-api}

<!--
The CompositePodGroup API, introduced in v1.37, lets you express multi-level scheduling requirements
by organizing a workload in a tree-shaped hierarchy consisting of CompositePodGroups (which group
other groups) and PodGroups (which group Pods). `kube-scheduler` treats such a tree as a single
scheduling unit and attempts to satisfy the scheduling requirements specified at every level.
-->
CompositePodGroup API 在 v1.37 中引入，它允许你将工作负载组织为一个树状层次结构，
从而表达多级调度要求。这个层次结构由 CompositePodGroup（用于对其他组进行分组）
和 PodGroup（用于对 Pod 进行分组）组成。`kube-scheduler` 会将这样的树视为单个调度单元，
并尝试满足每个层级上所指定的调度要求。

<!--
In v1.38, the CompositePodGroup API graduates to Beta and is now served in `scheduling.k8s.io/v1beta1`
behind the `CompositePodGroup` feature gate. The Beta brings improvements in elasticity, performance,
observability and validation mechanisms of the feature.
-->
在 v1.38 中，CompositePodGroup API 进阶到 Beta，现在以 `scheduling.k8s.io/v1beta1` 版本提供，
受 `CompositePodGroup` 特性门控控制。此次 Beta 在该特性的弹性、性能、
可观测性和校验机制方面都带来了改进。

<!--
### Status at every level of the hierarchy
-->
### 层次结构中每个层级的状态 {#status-at-every-level-of-the-hierarchy}

<!--
In v1.38, `kube-scheduler` populates `status.conditions` on every CompositePodGroup in a hierarchy.
After each scheduling attempt, the scheduler sets the `CompositePodGroupInitiallyScheduled` condition
with an appropriate reason, indicating if the group has been initially scheduled. Once set to `True`,
the condition does not revert to `False` if Pods or child groups are later evicted or fail in
subsequent scheduling cycles.
-->
在 v1.38 中，`kube-scheduler` 会为层次结构中的每个 CompositePodGroup 填充 `status.conditions`。
每次调度尝试之后，调度器都会设置 `CompositePodGroupInitiallyScheduled` 状况并附上相应的原因，
以表明该组是否已完成初始调度。该状况一旦被设置为 `True`，
即使之后 Pod 或子组被驱逐，或在后续调度周期中失败，也不会恢复为 `False`。

<!--
Scheduling failures are also propagated down the group tree. When an ancestor CompositePodGroup
cannot be scheduled, descendant groups that fit on their own (or were skipped, once the ancestor's
policy could no longer be satisfied) cannot be bound either. The scheduler marks those descendant
groups `Unschedulable` with a message naming the failed ancestor.
-->
调度失败也会沿着组树向下传播。当某个祖先 CompositePodGroup 无法被调度时，
那些自身能够放得下的后代组（或在祖先的策略已无法满足后被跳过的后代组）也同样无法被绑定。
调度器会将这些后代组标记为 `Unschedulable`，并在消息中指明调度失败的祖先。

<!--
### Elastic hierarchies with a mutable `minGroupCount`
-->
### 通过可变的 `minGroupCount` 实现弹性层次结构 {#elastic-hierarchies-with-a-mutable-mingroupcount}

<!--
`minGroupCount` field in the `gang` scheduling policy of CompositePodGroup and
CompositePodGroupTemplate is now mutable, matching the mutability of `minCount` in the PodGroup API.
A workload controller can now lower its value to fit a smaller portion of a multi-level workload or
raise it as the workload grows.
-->
CompositePodGroup 和 CompositePodGroupTemplate 的 `gang` 调度策略中的 `minGroupCount` 字段现在是可变的，
这与 PodGroup API 中 `minCount` 的可变性保持一致。
工作负载控制器现在可以调低该值，以放置多级工作负载中较小的一部分，
也可以随着工作负载的增长而调高该值。

<!--
Changes apply to future scheduling cycles and don't affect Pods that are already scheduled. When
`minGroupCount` is decreased, the scheduler re-queues the pending hierarchy for another scheduling
attempt.
-->
这些变更仅适用于未来的调度周期，不会影响已经被调度的 Pod。
当 `minGroupCount` 被调低时，调度器会将处于等待状态的层次结构重新入队，以进行另一次调度尝试。

<!--
### Stricter validation and deletion protection
-->
### 更严格的校验和删除保护 {#stricter-validation-and-deletion-protection}

<!--
* `kube-apiserver` rejects Workloads whose templates break the parent-child rules: child templates
  of a `CompositePodGroupTemplate` with the `gang` policy must use the `gang` policy too, and child
  templates of a template with the `all` disruption mode must use the `all` mode as well.
* `kube-scheduler` extends the runtime hierarchy validation: all groups must refer to the same
  Workload, all Pods must share the same `schedulerName`, all groups and Pods must share the same
  `priority` and `preemptionPolicy`. Policies and disruption modes must satisfy the same parent-child
  constraints as templates in the Workload API. Violations are reported in the group statuses with
  the `CompositePodGroupError` and `PodGroupError` reasons.
* The maximum depth of a hierarchy increases from 4 to 5 levels, allowing up to 4 levels of
  CompositePodGroups above the leaf PodGroups.
* The `scheduling.k8s.io/compositepodgroup-protection` finalizer, added automatically at admission
  and removed by `kube-controller-manager`, prevents a CompositePodGroup from being deleted while
  child groups still refer to it, so hierarchies are always cleaned up bottom-up.
-->
* `kube-apiserver` 会拒绝其模板违反父子规则的 Workload：
  使用 `gang` 策略的 `CompositePodGroupTemplate` 的子模板也必须使用 `gang` 策略，
  干扰模式为 `all` 的模板的子模板也必须使用 `all` 模式。
* `kube-scheduler` 扩展了运行时层次结构校验：所有组必须引用同一个 Workload，
  所有 Pod 必须使用相同的 `schedulerName`，所有组和 Pod 必须使用相同的
  `priority` 和 `preemptionPolicy`。策略和干扰模式必须满足与 Workload API 中模板相同的父子约束。
  违规情况会以 `CompositePodGroupError` 和 `PodGroupError` 原因报告在组的状态中。
* 层次结构的最大深度从 4 层增加到 5 层，允许在叶子 PodGroup 之上最多有 4 层 CompositePodGroup。
* `scheduling.k8s.io/compositepodgroup-protection` 终结器（Finalizer）会在准入时被自动添加，
  并由 `kube-controller-manager` 移除。当仍有子组引用某个 CompositePodGroup 时，
  该终结器会阻止删除这个 CompositePodGroup，从而确保层次结构始终自下而上地被清理。

<!--
### Designing hierarchies that schedule well
-->
### 设计易于调度的层次结构 {#designing-hierarchies-that-schedule-well}

<!--
Finding a valid placement for a multi-level workload is an NP-hard problem, so `kube-scheduler`
evaluates sibling groups greedily, in a single pass without backtracking. When sibling groups with
different resource or scheduling requirements compete for the same nodes, the order of evaluation
can determine whether a placement is found - for example, a more flexible group placed first can
consume the capacity needed by a sibling with stricter requirements.
-->
为多级工作负载找到有效的放置方案是一个 NP 困难问题，因此 `kube-scheduler`
会以贪心方式、在不回溯的单次遍历中评估兄弟组。当具有不同资源需求或调度要求的兄弟组争夺相同的节点时，
评估顺序可能决定能否找到放置方案。例如，先被放置的、更灵活的组可能会占用要求更严格的兄弟组所需的容量。

<!--
The documentation now includes
[workload design recommendations](/docs/concepts/scheduling-eviction/podgroup-scheduling/#workload-design-recommendations)
to improve the chances of successfully placing a workload in a resource-constrained cluster.
-->
文档中现在提供了[工作负载设计建议](/zh-cn/docs/concepts/scheduling-eviction/podgroup-scheduling/#workload-design-recommendations)，
以提高在资源受限的集群中成功放置工作负载的几率。

<!--
**Upgrading from v1.37:**

* Switch CompositePodGroup manifests and clients from `scheduling.k8s.io/v1alpha3`
  to `scheduling.k8s.io/v1beta1`. Once migrated, you no longer need to enable the
  `scheduling.k8s.io/v1alpha3` API version.
* Existing hierarchies that violate the runtime validation rules above are no longer scheduled;
  `kube-scheduler` reports the `CompositePodGroupError` reason on affected CompositePodGroups
  and `PodGroupError` on leaf PodGroups.
-->
**从 v1.37 升级：**

* 将 CompositePodGroup 清单和客户端从 `scheduling.k8s.io/v1alpha3`
  切换到 `scheduling.k8s.io/v1beta1`。迁移完成后，你就不再需要启用
  `scheduling.k8s.io/v1alpha3` API 版本。
* 违反上述运行时校验规则的现有层次结构将不再被调度；
  `kube-scheduler` 会在受影响的 CompositePodGroup 上报告 `CompositePodGroupError` 原因，
  并在叶子 PodGroup 上报告 `PodGroupError` 原因。

<!--
## Controller integration APIs {#controller-integration-apis}
-->
## 控制器集成 API {#controller-integration-apis}

<!--
Most users do not create Workload and PodGroup objects by hand.
They expect workload controllers, such as Job, JobSet, or a training operator, to create those objects for them.
Kubernetes v1.37 introduced the controller integration APIs.
These APIs give controller authors two tools:

* Reusable API building blocks for the scheduling policy, scheduling constraints, disruption mode, and shared ResourceClaims.
  A controller embeds these structs in its own API so that users configure workload-aware scheduling the same way across controllers.
* The `workloadbuilder` Go library.
  This library validates the scheduling configuration and compiles it into Workload, PodGroup, and CompositePodGroup objects.
-->
大多数用户并不会手动创建 Workload 和 PodGroup 对象。
他们希望由工作负载控制器（例如 Job、JobSet 或某个训练 Operator）来为其创建这些对象。
Kubernetes v1.37 引入了控制器集成 API。
这些 API 为控制器作者提供了两种工具：

* 可复用的 API 构建块，涵盖调度策略、调度约束、干扰模式以及共享的 ResourceClaim。
  控制器将这些结构体嵌入到自身的 API 中，使用户能够在不同控制器之间以相同的方式配置工作负载感知调度。
* `workloadbuilder` Go 库。
  该库会校验调度配置，并将其编译为 Workload、PodGroup 和 CompositePodGroup 对象。

<!--
In v1.38, the controller integration APIs graduate to Beta.
For example, this Job uses the building blocks in its `spec.scheduling` field:
-->
在 v1.38 中，控制器集成 API 进阶到 Beta。
例如，下面这个 Job 在其 `spec.scheduling` 字段中使用了这些构建块：

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: training
spec:
  parallelism: 8
  completions: 8
  scheduling:
    schedulingPolicy:
      gang:
        minCount: 8
    schedulingConstraints:
      topology:
      - key: topology.example.com/rack
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: worker
        image: registry.example/training:latest
```

<!--
The Job controller compiles `spec.scheduling` into a Workload and a PodGroup, and `kube-scheduler` places all 8 Pods in a single rack, or none of them.
-->
Job 控制器会将 `spec.scheduling` 编译为一个 Workload 和一个 PodGroup，
`kube-scheduler` 会将全部 8 个 Pod 放置在同一个机架中，或者一个都不放置。

<!--
### Building blocks move to `scheduling.k8s.io/v1`
-->
### 构建块移至 `scheduling.k8s.io/v1` {#building-blocks-move-to-schedulingk8siov1}

<!--
Controllers embed the building blocks directly into stable `v1` APIs, such as `spec.scheduling` on a `batch/v1` Job or an `apps/v1` Deployment.
Moving embedded types through a temporary `v1beta1` package breaks client code, so the building blocks move directly into `k8s.io/api/scheduling/v1`.
This example shows how the Job API composes them:
-->
控制器会将构建块直接嵌入到稳定的 `v1` API 中，例如 `batch/v1` Job 或 `apps/v1` Deployment 上的 `spec.scheduling`。
让被嵌入的类型经由一个临时的 `v1beta1` 包过渡会破坏客户端代码，
因此这些构建块直接移至 `k8s.io/api/scheduling/v1`。
下面的示例展示了 Job API 如何组合使用这些构建块：

```go
import schedulingv1 "k8s.io/api/scheduling/v1"

// JobSchedulingConfiguration 是 Job 的 spec.scheduling 字段的类型。
type JobSchedulingConfiguration struct {
    SchedulingPolicy      *schedulingv1.WorkloadPodGroupSchedulingPolicy
    SchedulingConstraints *schedulingv1.WorkloadPodGroupSchedulingConstraints
    DisruptionMode        *schedulingv1.WorkloadPodGroupDisruptionMode
    ResourceClaims        []schedulingv1.WorkloadPodGroupResourceClaim
}
```

<!--
The types in `k8s.io/api/scheduling/v1alpha3` remain as Go type aliases of the `v1` types.
Existing controllers continue to compile while their maintainers update imports.
The leaf (`WorkloadPodGroupSchedulingConstraints`) and composite (`WorkloadCompositePodGroupSchedulingConstraints`) constraint blocks now share a single `WorkloadTopologyConstraint` type.
`CompositePodGroup` does not support ResourceClaims yet, so there is no composite ResourceClaims building block.
The building blocks are not standalone API resources and have no feature gate of their own.
Users interact with them only through the controllers that embed them.
-->
`k8s.io/api/scheduling/v1alpha3` 中的类型会作为 `v1` 类型的 Go 类型别名保留下来。
在维护者更新导入路径期间，现有控制器仍可继续编译。
叶子约束构建块（`WorkloadPodGroupSchedulingConstraints`）和组合约束构建块
（`WorkloadCompositePodGroupSchedulingConstraints`）现在共享同一个 `WorkloadTopologyConstraint` 类型。
`CompositePodGroup` 目前尚不支持 ResourceClaim，因此不存在组合层级的 ResourceClaim 构建块。
这些构建块并不是独立的 API 资源，也没有自己的特性门控。
用户只能通过嵌入了这些构建块的控制器来与之交互。

<!--
### A stricter, more helpful `workloadbuilder`
-->
### 更严格、更好用的 `workloadbuilder` {#a-stricter-more-helpful-workloadbuilder}

<!--
In v1.38, the `workloadbuilder` library adds several improvements:

* It compiles `Workload`, `PodGroup`, and `CompositePodGroup` objects to `scheduling.k8s.io/v1beta1`.
* It validates the same hierarchy rules that `kube-apiserver` enforces for `Workload` objects.
  These rules cover depth and size limits, `gang` children under `gang` parents, `all` children under `all` parents, and one `priorityClassName` across the tree.
  Validation errors point to the API field paths of the controller so that the controller can reject invalid input early.
* It supports update-time validation through `ValidationInput.OldRoot`.
  Controllers pass the old configuration there so that declarative validation checks immutability, while each controller decides which fields to freeze.
* It copies `preemptionPolicy` from each template to the `PodGroup` and `CompositePodGroup` objects that the template produces.
* It provides `GenerateWorkloadName` and `GeneratePodGroupName`.
  These helpers derive deterministic names from the UID of the owner.
  As a result, a recreated owner does not collide with leftover objects, and sibling owners get separate PodGroups.
-->
在 v1.38 中，`workloadbuilder` 库带来了以下几项改进：

* 它会将 `Workload`、`PodGroup` 和 `CompositePodGroup` 对象编译为 `scheduling.k8s.io/v1beta1` 版本。
* 它会校验与 `kube-apiserver` 对 `Workload` 对象所执行的相同的层次结构规则。
  这些规则涵盖深度和规模限制、`gang` 父组之下的子组须为 `gang`、`all` 父组之下的子组须为 `all`，
  以及整棵树使用同一个 `priorityClassName`。
  校验错误会指向控制器自身 API 中的字段路径，以便控制器能够尽早拒绝无效输入。
* 它通过 `ValidationInput.OldRoot` 支持更新时校验。
  控制器将旧配置传入该字段，使声明式校验能够检查不可变性，而具体冻结哪些字段则由各控制器自行决定。
* 它会将每个模板中的 `preemptionPolicy` 复制到由该模板生成的 `PodGroup` 和 `CompositePodGroup` 对象上。
* 它提供了 `GenerateWorkloadName` 和 `GeneratePodGroupName`。
  这些辅助函数会根据属主的 UID 派生出确定性的名称。
  因此，重新创建的属主不会与遗留对象发生冲突，而兄弟属主也会获得各自独立的 PodGroup。

<!--
When the scheduling inputs do not change on an update, skip `Validate`.
This ratcheting validation pattern makes sure that stricter checks in future releases never break already-persisted objects.
-->
如果更新时调度输入没有发生变化，请跳过 `Validate`。
这种棘轮式（ratcheting）校验模式可以确保未来版本中更严格的检查永远不会破坏已经持久化的对象。

<!--
When a feature gate is disabled, `kube-apiserver` silently drops the compiled fields that depend on that gate.
If `TopologyAwareWorkloadScheduling` is off, `kube-apiserver` drops `schedulingConstraints` without an error.
Therefore, a successful create call does not guarantee that `kube-apiserver` stored every field.
-->
当某个特性门控被禁用时，`kube-apiserver` 会静默丢弃编译结果中依赖该特性门控的字段。
如果 `TopologyAwareWorkloadScheduling` 处于关闭状态，`kube-apiserver` 会丢弃 `schedulingConstraints` 且不报错。
因此，创建调用成功并不能保证 `kube-apiserver` 存储了每一个字段。

<!--
### Delegating group creation across controllers
-->
### 跨控制器委托组的创建 {#delegating-group-creation-across-controllers}

<!--
Some controllers create intermediate objects that lower-level controllers turn into Pods.
For example, a Kubeflow TrainJob creates a JobSet, and that JobSet creates Jobs.
The TrainJob controller can compile the Workload for the full training run.
However, it cannot create a PodGroup for each Job because it does not create those Jobs.
-->
某些控制器会创建中间对象，再由更底层的控制器将这些中间对象转换为 Pod。
例如，Kubeflow TrainJob 会创建一个 JobSet，而该 JobSet 又会创建若干 Job。
TrainJob 控制器可以为整个训练任务编译出 Workload，
但由于这些 Job 并不是由它创建的，它无法为每个 Job 创建 PodGroup。

<!--
In these chains, the parent controller passes scheduling metadata down through well-known annotations on the child object:

* `scheduling.k8s.io/workload-name` (new in v1.38) names the `Workload` that holds the template, so a controller at any depth can fetch it directly.
* `scheduling.k8s.io/group-template-name` names the `PodGroupTemplate` or `CompositePodGroupTemplate` to build groups from.
* `scheduling.k8s.io/parent-compositepodgroup` names the parent `CompositePodGroup` that the new groups attach to.
-->
在这类控制器链中，父控制器通过子对象上的公认注解向下传递调度元数据：

* `scheduling.k8s.io/workload-name`（v1.38 新增）指定包含该模板的 `Workload` 的名称，
  使得任意层级的控制器都可以直接获取它。
* `scheduling.k8s.io/group-template-name` 指定用于构建组的 `PodGroupTemplate` 或 `CompositePodGroupTemplate` 的名称。
* `scheduling.k8s.io/parent-compositepodgroup` 指定新建的组所挂靠的父 `CompositePodGroup` 的名称。

<!--
The parent controller must set `scheduling.k8s.io/workload-name` and `scheduling.k8s.io/group-template-name` together as non-empty, immutable values without inline `spec.scheduling`.
The lower-level controller reads these annotations, fetches the `Workload`, and passes it to `NewBuilderFromExistingWorkload`.
It then calls `NewPodGroup` or `NewCompositePodGroup` to create the runtime groups without recompiling the `Workload`.
The built-in Job, Deployment, and ReplicaSet controllers honor the Workload and template annotations, and the Job controller also honors the parent annotation.
-->
父控制器必须同时设置 `scheduling.k8s.io/workload-name` 和 `scheduling.k8s.io/group-template-name`，
二者的值都必须非空且不可变，并且不能同时内联设置 `spec.scheduling`。
底层控制器读取这些注解，获取对应的 `Workload`，并将其传递给 `NewBuilderFromExistingWorkload`。
随后，它会调用 `NewPodGroup` 或 `NewCompositePodGroup` 来创建运行时组，而无需重新编译 `Workload`。
内置的 Job、Deployment 和 ReplicaSet 控制器都会遵循 Workload 注解和模板注解，
Job 控制器还会遵循父组注解。

<!--
### Job integration graduates to Beta {#job-integration}
-->
### Job 集成进阶到 Beta {#job-integration}

<!--
Built on these building blocks and `workloadbuilder`, the
[Job controller integration](/docs/concepts/workloads/controllers/job/#integrate-with-workload-apis)
graduates to Beta in v1.38 behind the `WorkloadWithJob` feature gate.
Key behavior updates since v1.37 include:

* Owned Jobs (such as Jobs created by a CronJob) that omit `spec.scheduling` no longer get `basic` Workload and PodGroup objects.
  A Job that sets `spec.scheduling` always gets a Workload and a PodGroup.
  A Job that omits it gets the `basic` defaults only if it has no controller owner.
* When you suspend a Job, the controller deletes its owned `PodGroup` and keeps the `Workload`.
  When the Job resumes, the controller creates a new `PodGroup` from that `Workload`.
* If referenced scheduling objects are missing or invalid, the controller sets a new `SchedulingBlocked` condition and pauses Pod creation instead of failing the Job.
* The Job controller honors all three delegation annotations (`workload-name`, `group-template-name`, and `parent-compositepodgroup`), so higher-level controllers can delegate `PodGroup` creation to it.
-->
基于这些构建块和 `workloadbuilder`，
[Job 控制器集成](/zh-cn/docs/concepts/workloads/controllers/job/#integrate-with-workload-apis)在 v1.38 中进阶到 Beta，
受 `WorkloadWithJob` 特性门控控制。
自 v1.37 以来的主要行为变更包括：

* 未设置 `spec.scheduling` 的有属主的 Job（例如由 CronJob 创建的 Job）不再获得 `basic` 类型的 Workload 和 PodGroup 对象。
  设置了 `spec.scheduling` 的 Job 总会获得一个 Workload 和一个 PodGroup。
  未设置该字段的 Job 只有在没有控制器属主时，才会获得 `basic` 默认配置。
* 当你挂起一个 Job 时，控制器会删除其所拥有的 `PodGroup`，但保留 `Workload`。
  当该 Job 恢复时，控制器会根据该 `Workload` 创建一个新的 `PodGroup`。
* 如果所引用的调度对象缺失或无效，控制器会设置新的 `SchedulingBlocked` 状况并暂停创建 Pod，
  而不会将该 Job 判定为失败。
* Job 控制器会遵循全部三个委托注解（`workload-name`、`group-template-name` 和 `parent-compositepodgroup`），
  因此更高层级的控制器可以将 `PodGroup` 的创建委托给它。

<!--
### Deployment integration arrives in Alpha {#deployment-integration}
-->
### Deployment 集成以 Alpha 形式推出 {#deployment-integration}

<!--
In v1.38, the
[Deployment and ReplicaSet controllers](/docs/concepts/workloads/controllers/deployment/#automatic-podgroup-management)
add an Alpha integration behind the `WorkloadWithDeployment` feature gate.
A Deployment can declare `spec.scheduling` with the same building blocks as a Job.
The Deployment controller compiles `spec.scheduling` into one `Workload` and passes the delegation annotations to each ReplicaSet.
The ReplicaSet controller then creates one `PodGroup` per active ReplicaSet before it creates Pods.
Gang scheduling on a Deployment requires the `Recreate` strategy.
When a Deployment omits `spec.scheduling`, the controllers create no `Workload` or `PodGroup` objects.
-->
在 v1.38 中，[Deployment 和 ReplicaSet 控制器](/zh-cn/docs/concepts/workloads/controllers/deployment/#automatic-podgroup-management)新增了一项 Alpha 集成，
受 `WorkloadWithDeployment` 特性门控控制。
Deployment 可以使用与 Job 相同的构建块来声明 `spec.scheduling`。
Deployment 控制器会将 `spec.scheduling` 编译为一个 `Workload`，并将委托注解传递给每个 ReplicaSet。
随后，ReplicaSet 控制器会在创建 Pod 之前，为每个活跃的 ReplicaSet 创建一个 `PodGroup`。
在 Deployment 上使用编组调度需要采用 `Recreate` 策略。
当 Deployment 未设置 `spec.scheduling` 时，这些控制器不会创建任何 `Workload` 或 `PodGroup` 对象。

<!--
### Ecosystem adoption
-->
### 生态系统采用情况 {#ecosystem-adoption}

<!--
Several out-of-tree workload controllers already use the building blocks and `workloadbuilder`:

* [JobSet](https://github.com/kubernetes-sigs/jobset),
  [LeaderWorkerSet](https://github.com/kubernetes-sigs/lws), and
  [Kubeflow Trainer](https://github.com/kubeflow/trainer) merged initial `workloadbuilder`-based integrations.
* The [Spark Operator](https://github.com/kubeflow/spark-operator) has design and implementation work in progress.
-->
一些树外工作负载控制器已经开始使用这些构建块和 `workloadbuilder`：

* [JobSet](https://github.com/kubernetes-sigs/jobset)、
  [LeaderWorkerSet](https://github.com/kubernetes-sigs/lws) 和
  [Kubeflow Trainer](https://github.com/kubeflow/trainer) 已合入基于 `workloadbuilder` 的初步集成。
* [Spark Operator](https://github.com/kubeflow/spark-operator) 的设计和实现工作正在进行中。

<!--
**Upgrading from v1.37:**

* Controller authors: import the building blocks from `k8s.io/api/scheduling/v1`.
  The `v1alpha3` aliases keep existing code working, and new code must use `v1`.
* Controller authors: the topology field of the building blocks (`WorkloadPodGroupSchedulingConstraints`/`WorkloadCompositePodGroupSchedulingConstraints`)
  now takes `WorkloadTopologyConstraint`. Code that fills it with `v1alpha3.TopologyConstraint`
  no longer compiles. The `PodGroup` and `CompositePodGroup` APIs themselves still use `TopologyConstraint`.
* Controller authors: update callers of `BuildWorkload`, `NewPodGroup`, and `NewCompositePodGroup` to expect `scheduling.k8s.io/v1beta1` objects.
* Controller authors: if the scheduling inputs do not change on an update, skip `Validate`.
  If they change, pass `ValidationInput.OldRoot` so that declarative validation checks immutability.
  Also expect `Validate` to reject invalid trees, such as `basic` children under a `gang` parent or mixed `priorityClassName` values.
* Controller authors: review `AllowedPolicies` and `AllowedDisruptionModes`.
  An empty allow-list now rejects everything, including implicit `basic` and `single` defaults.
* `WorkloadWithJob` users: owned Jobs (for example, CronJob children) without `spec.scheduling` no longer get `Workload` or `PodGroup` objects.
  When you suspend a Job, the controller now deletes its `PodGroup` until resume.
-->
**从 v1.37 升级：**

* 控制器作者：从 `k8s.io/api/scheduling/v1` 导入构建块。
  `v1alpha3` 别名可以使现有代码继续工作，但新代码必须使用 `v1`。
* 控制器作者：构建块中的拓扑字段（`WorkloadPodGroupSchedulingConstraints`/`WorkloadCompositePodGroupSchedulingConstraints`）
  现在接受 `WorkloadTopologyConstraint` 类型。使用 `v1alpha3.TopologyConstraint` 为其赋值的代码将无法再通过编译。
  `PodGroup` 和 `CompositePodGroup` API 本身仍然使用 `TopologyConstraint`。
* 控制器作者：更新 `BuildWorkload`、`NewPodGroup` 和 `NewCompositePodGroup` 的调用方，
  使其预期得到 `scheduling.k8s.io/v1beta1` 版本的对象。
* 控制器作者：如果更新时调度输入没有发生变化，请跳过 `Validate`。
  如果调度输入发生了变化，请传入 `ValidationInput.OldRoot`，以便声明式校验检查不可变性。
  此外，还要注意，`Validate` 现在会拒绝无效的树，例如 `gang` 父组下存在 `basic` 子组，或者混用了不同的 `priorityClassName` 值。
* 控制器作者：检查 `AllowedPolicies` 和 `AllowedDisruptionModes`。
  空的允许列表现在会拒绝所有值，包括隐式的 `basic` 和 `single` 默认值。
* `WorkloadWithJob` 用户：未设置 `spec.scheduling` 的从属 Job（例如 CronJob 创建的子 Job）
  不再获得 `Workload` 或 `PodGroup` 对象。
  当你挂起一个 Job 时，控制器现在会删除其 `PodGroup`，直到该 Job 恢复为止。

<!--
## What's next? {#whats-next}
-->
## 后续计划 {#whats-next}

<!--
With the entire core in Beta, the focus of the
[Workload-Aware Scheduling Working Group](https://www.kubernetes.dev/community/community-groups/wg/workload-aware-scheduling/)
shifts to maturity and adoption:

* **GA for the foundation:** the Workload and PodGroup APIs, gang scheduling, workload-aware preemption
  and the controller integration APIs are targeted to graduate to GA in v1.39,
  with topology-aware scheduling and the CompositePodGroup API following as they mature.
* **Ecosystem integration:** helping controllers such as
  [JobSet](https://github.com/kubernetes-sigs/jobset) and
  [LeaderWorkerSet](https://github.com/kubernetes-sigs/lws) complete their integrations
  based on the controller integration APIs, and aligning queueing systems such as
  [Kueue](https://kueue.sigs.k8s.io/) with workload-aware scheduling,
  so that none of them has to implement gang scheduling and topology-aware placement on its own.
* **Your feedback:** Beta is the best time to tell us what doesn't work for your workloads,
  while the APIs can still change.
-->
随着整个核心都进入 Beta 阶段，
[工作负载感知调度工作组](https://www.kubernetes.dev/community/community-groups/wg/workload-aware-scheduling/)的工作重点将转向成熟度和推广采用：

* **基础能力 GA**：Workload 和 PodGroup API、编组调度、工作负载感知抢占以及控制器集成 API
  的目标是在 v1.39 中进阶到 GA，拓扑感知调度和 CompositePodGroup API 将在成熟后跟进。
* **生态系统集成**：帮助 [JobSet](https://github.com/kubernetes-sigs/jobset) 和
  [LeaderWorkerSet](https://github.com/kubernetes-sigs/lws) 等控制器完成基于控制器集成 API 的集成，
  并使 [Kueue](https://kueue.sigs.k8s.io/) 等排队系统与工作负载感知调度保持一致，
  从而使它们都无需自行实现编组调度和拓扑感知放置。
* **你的反馈**：在 API 仍可调整的 Beta 阶段，正是告诉我们哪些地方不适用于你的工作负载的最佳时机。

<!--
The priority and order of this work are subject to change.
-->
上述工作的优先级和顺序可能会发生变化。

<!--
## Getting started {#getting-started}
-->
## 快速开始 {#getting-started}

<!--
The scheduling features in this article are disabled by default.
To try them out in a test cluster:
-->
本文介绍的调度特性默认均处于禁用状态。
要在测试集群中试用这些特性：

<!--
1. Enable the `scheduling.k8s.io/v1beta1`
   {{< glossary_tooltip text="API group" term_id="api-group" >}} on `kube-apiserver`
   with `--runtime-config=scheduling.k8s.io/v1beta1=true`.
2. Enable the feature gates for the features you want to use:
   * [`GenericWorkload`](/docs/reference/command-line-tools-reference/feature-gates/#GenericWorkload)
     on `kube-apiserver`, `kube-controller-manager` and `kube-scheduler`
     enables the Workload and PodGroup APIs, gang scheduling and workload-aware preemption.
   * [`TopologyAwareWorkloadScheduling`](/docs/reference/command-line-tools-reference/feature-gates/#TopologyAwareWorkloadScheduling)
     on `kube-apiserver` and `kube-scheduler` enables topology-aware scheduling.
     It requires `GenericWorkload`.
   * [`CompositePodGroup`](/docs/reference/command-line-tools-reference/feature-gates/#CompositePodGroup)
     on `kube-apiserver`, `kube-controller-manager` and `kube-scheduler` enables the CompositePodGroup API.
     It requires both `GenericWorkload` and `TopologyAwareWorkloadScheduling`
     on every component where you enable it.
   * [`WorkloadWithJob`](/docs/reference/command-line-tools-reference/feature-gates/#WorkloadWithJob)
     on `kube-apiserver` and `kube-controller-manager` lets Jobs request these features
     through `spec.scheduling`. It requires `GenericWorkload`.
   * [`WorkloadWithDeployment`](/docs/reference/command-line-tools-reference/feature-gates/#WorkloadWithDeployment) (Alpha)
     on `kube-apiserver` and `kube-controller-manager` lets Deployments request these features
     through `spec.scheduling`. It requires `GenericWorkload`.
-->
1. 在 `kube-apiserver` 上通过 `--runtime-config=scheduling.k8s.io/v1beta1=true`
   启用 `scheduling.k8s.io/v1beta1` {{< glossary_tooltip text="API 组" term_id="api-group" >}}。
2. 为你想使用的特性启用相应的特性门控：
   * 在 `kube-apiserver`、`kube-controller-manager` 和 `kube-scheduler` 上启用
     [`GenericWorkload`](/zh-cn/docs/reference/command-line-tools-reference/feature-gates/#GenericWorkload)，
     以启用 Workload 和 PodGroup API、编组调度以及工作负载感知抢占。
   * 在 `kube-apiserver` 和 `kube-scheduler` 上启用
     [`TopologyAwareWorkloadScheduling`](/zh-cn/docs/reference/command-line-tools-reference/feature-gates/#TopologyAwareWorkloadScheduling)，
     以启用拓扑感知调度。该特性门控依赖于 `GenericWorkload`。
   * 在 `kube-apiserver`、`kube-controller-manager` 和 `kube-scheduler` 上启用
     [`CompositePodGroup`](/zh-cn/docs/reference/command-line-tools-reference/feature-gates/#CompositePodGroup)，
     以启用 CompositePodGroup API。在启用该特性门控的每个组件上，
     都必须同时启用 `GenericWorkload` 和 `TopologyAwareWorkloadScheduling`。
   * 在 `kube-apiserver` 和 `kube-controller-manager` 上启用
     [`WorkloadWithJob`](/zh-cn/docs/reference/command-line-tools-reference/feature-gates/#WorkloadWithJob)，
     使 Job 能够通过 `spec.scheduling` 请求使用这些特性。该特性门控依赖于 `GenericWorkload`。
   * 在 `kube-apiserver` 和 `kube-controller-manager` 上启用
     [`WorkloadWithDeployment`](/zh-cn/docs/reference/command-line-tools-reference/feature-gates/#WorkloadWithDeployment)（Alpha），
     使 Deployment 能够通过 `spec.scheduling` 请求使用这些特性。该特性门控依赖于 `GenericWorkload`。

<!--
For example, to enable all of them:
-->
例如，要启用上述全部特性：

```shell
# kube-apiserver
--runtime-config=scheduling.k8s.io/v1beta1=true
--feature-gates=GenericWorkload=true,TopologyAwareWorkloadScheduling=true,CompositePodGroup=true,WorkloadWithJob=true,WorkloadWithDeployment=true

# kube-controller-manager
--feature-gates=GenericWorkload=true,TopologyAwareWorkloadScheduling=true,CompositePodGroup=true,WorkloadWithJob=true,WorkloadWithDeployment=true

# kube-scheduler
--feature-gates=GenericWorkload=true,TopologyAwareWorkloadScheduling=true,CompositePodGroup=true
```

<!--
If you maintain a workload controller, the building blocks are in the `k8s.io/api/scheduling/v1` package,
and the `workloadbuilder` library, together with usage examples, is in
[`k8s.io/component-helpers`](https://github.com/kubernetes/component-helpers/tree/master/scheduling/schedulingv1/workloadbuilder).
Neither needs a feature gate of its own, but the objects that the library compiles
are only served when the API group and feature gates above are enabled.
-->
如果你维护着某个工作负载控制器，构建块位于 `k8s.io/api/scheduling/v1` 包中，
`workloadbuilder` 库及其使用示例位于
[`k8s.io/component-helpers`](https://github.com/kubernetes/component-helpers/tree/master/scheduling/schedulingv1/workloadbuilder) 中。
二者都不需要单独的特性门控，但只有在启用了上述 API 组和特性门控后，
API 服务器才会提供该库所生成的这些对象。

<!--
We encourage you to try out workload-aware scheduling in your test clusters
and share your experiences to help shape the future of Kubernetes scheduling.
You can send your feedback by:

* Reaching out via [Slack (#wg-workload-aware-scheduling)](https://kubernetes.slack.com/archives/C0AHLJ0EAEL).
* Joining the [WG Workload-Aware Scheduling](https://www.kubernetes.dev/community/community-groups/wg/workload-aware-scheduling/)
  or [SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/#meetings) meetings.
* Filing a new [issue](https://github.com/kubernetes/kubernetes/issues) in the Kubernetes repository.
-->
我们鼓励你在测试集群中试用工作负载感知调度，并分享你的使用经验，帮助塑造 Kubernetes 调度的未来。
你可以通过以下方式提交反馈：

* 通过 [Slack（#wg-workload-aware-scheduling）](https://kubernetes.slack.com/archives/C0AHLJ0EAEL)联系我们。
* 参加 [WG Workload-Aware Scheduling](https://www.kubernetes.dev/community/community-groups/wg/workload-aware-scheduling/)
  或 [SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/#meetings) 的会议。
* 在 Kubernetes 仓库中提交新的 [Issue](https://github.com/kubernetes/kubernetes/issues)。

<!--
## Learn more {#learn-more}
-->
## 进一步了解 {#learn-more}

<!--
To learn how to use these features, read the documentation:

* [Workload API](/docs/concepts/workloads/workload-api/),
  [PodGroup API](/docs/concepts/workloads/podgroup-api/) and
  [CompositePodGroup API](/docs/concepts/workloads/compositepodgroup-api/)
* [PodGroup scheduling](/docs/concepts/scheduling-eviction/podgroup-scheduling/) and
  [gang scheduling](/docs/concepts/scheduling-eviction/gang-scheduling/)
* [Workload-aware preemption](/docs/concepts/scheduling-eviction/workload-aware-preemption/)
* [Topology-aware workload scheduling](/docs/concepts/workloads/workload-api/topology-aware-scheduling/)
* [Scheduling building block APIs and the `workloadbuilder` library](/docs/concepts/workloads/workload-api/workloadbuilder/)
* [Job integration with Workload APIs](/docs/concepts/workloads/controllers/job/#integrate-with-workload-apis)
* [Deployment automatic PodGroup management](/docs/concepts/workloads/controllers/deployment/#automatic-podgroup-management)
-->
要了解如何使用这些特性，请阅读以下文档：

* [Workload API](/zh-cn/docs/concepts/workloads/workload-api/)、
  [PodGroup API](/zh-cn/docs/concepts/workloads/podgroup-api/) 和
  [CompositePodGroup API](/zh-cn/docs/concepts/workloads/compositepodgroup-api/)
* [PodGroup 调度](/zh-cn/docs/concepts/scheduling-eviction/podgroup-scheduling/)和
  [编组调度](/zh-cn/docs/concepts/scheduling-eviction/gang-scheduling/)
* [工作负载感知抢占](/zh-cn/docs/concepts/scheduling-eviction/workload-aware-preemption/)
* [拓扑感知工作负载调度](/zh-cn/docs/concepts/workloads/workload-api/topology-aware-scheduling/)
* [调度构建块 API 和 `workloadbuilder` 库](/zh-cn/docs/concepts/workloads/workload-api/workloadbuilder/)
* [Job 与 Workload API 的集成](/zh-cn/docs/concepts/workloads/controllers/job/#integrate-with-workload-apis)
* [Deployment 的 PodGroup 自动管理](/zh-cn/docs/concepts/workloads/controllers/deployment/#automatic-podgroup-management)

<!--
To dive deeper into the architecture and design of these features, read the KEPs:
-->
要深入了解这些特性的架构和设计，请阅读以下 KEP：

* [KEP-4671: Gang Scheduling Support in Kubernetes](https://www.kubernetes.dev/resources/keps/4671/)
* [KEP-5710: Workload-aware preemption](https://www.kubernetes.dev/resources/keps/5710/)
* [KEP-5732: Topology-aware workload scheduling](https://www.kubernetes.dev/resources/keps/5732/)
* [KEP-6012: CompositePodGroup API](https://www.kubernetes.dev/resources/keps/6012/)
* [KEP-6089: WAS: Controller Integration APIs](https://www.kubernetes.dev/resources/keps/6089/)
* [KEP-5547: WAS: Integrate Workload APIs with Job controller](https://www.kubernetes.dev/resources/keps/5547/)
* [KEP-6276: WAS: Integrate Workload APIs with Deployment controller](https://www.kubernetes.dev/resources/keps/6276/)
