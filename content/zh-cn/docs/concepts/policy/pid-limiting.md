---
title: 进程 ID 约束与预留
content_type: concept
weight: 40
---

<!--
reviewers:
- derekwaynecarr
title: Process ID Limits And Reservations
content_type: concept
weight: 40
-->

<!-- overview -->

{{< feature-state for_k8s_version="v1.20" state="stable" >}}

<!--
Kubernetes allow you to limit the number of process IDs (PIDs) that a
{{< glossary_tooltip term_id="Pod" text="Pod" >}} can use.
You can also reserve a number of allocatable PIDs for each {{< glossary_tooltip term_id="node" text="node" >}}
for use by the operating system and daemons (rather than by Pods).
-->
Kubernetes 允许你限制一个 {{< glossary_tooltip term_id="Pod" text="Pod" >}}
中可以使用的进程 ID（PID）数目。
你也可以为每个{{< glossary_tooltip term_id="node" text="节点" >}}预留一定数量的可分配的 PID，
供操作系统和守护进程（而非 Pod）使用。

<!-- body -->

<!--
Process IDs (PIDs) are a fundamental resource on nodes. It is trivial to hit the
task limit without hitting any other resource limits, which can then cause
instability to a host machine.
-->
进程 ID（PID）是节点上的一种基础资源。很容易就会在尚未超出其它资源约束的时候就已经触及任务个数上限，
进而导致宿主机器不稳定。

<!--
Cluster administrators require mechanisms to ensure that Pods running in the
cluster cannot induce PID exhaustion that prevents host daemons (such as the
{{< glossary_tooltip text="kubelet" term_id="kubelet" >}} or
{{< glossary_tooltip text="kube-proxy" term_id="kube-proxy" >}},
and potentially also the container runtime) from running.
In addition, it is important to ensure that PIDs are limited among Pods in order
to ensure they have limited impact on other workloads on the same node.
-->
集群管理员需要一定的机制来确保集群中运行的 Pod 不会导致 PID 资源枯竭，
甚而造成宿主机上的守护进程（例如
{{< glossary_tooltip text="kubelet" term_id="kubelet" >}} 或者
{{< glossary_tooltip text="kube-proxy" term_id="kube-proxy" >}}
乃至包括容器运行时本身）无法正常运行。
此外，确保 Pod 中 PID 的个数受限对于保证其不会影响到同一节点上其它负载也很重要。

{{< note >}}
<!--
On certain Linux installations, the operating system sets the PIDs limit to a low default,
such as `32768`. Consider raising the value of `/proc/sys/kernel/pid_max`.
-->
在某些 Linux 安装环境中，操作系统会将 PID 约束设置为一个较低的默认值，例如
`32768`。这时可以考虑提升 `/proc/sys/kernel/pid_max` 的设置值。
{{< /note >}}

<!--
You can configure a kubelet to limit the number of PIDs a given Pod can consume.
For example, if your node's host OS is set to use a maximum of `262144` PIDs and
expect to host less than `250` Pods, one can give each Pod a budget of `1000`
PIDs to prevent using up that node's overall number of available PIDs. If the
admin wants to overcommit PIDs similar to CPU or memory, they may do so as well
with some additional risks. Either way, a single Pod will not be able to bring
the whole machine down. This kind of resource limiting helps to prevent simple
fork bombs from affecting operation of an entire cluster.
-->
你可以配置 kubelet 限制给定 Pod 能够使用的 PID 个数。
例如，如果你的节点上的宿主操作系统被设置为最多可使用 `262144` 个 PID，
同时预期节点上会运行的 Pod 个数不会超过 `250`，那么你可以为每个 Pod 设置 `1000` 个 PID
的预算，避免耗尽该节点上可用 PID 的总量。
如果管理员系统像 CPU 或内存那样允许对 PID 进行过量分配（Overcommit），他们也可以这样做，
只是会有一些额外的风险。不管怎样，任何一个 Pod 都不可以将整个机器的运行状态破坏。
这类资源限制有助于避免简单的派生炸弹（Fork Bomb）影响到整个集群的运行。

<!--
Per-Pod PID limiting allows administrators to protect one Pod from another, but
does not ensure that all Pods scheduled onto that host are unable to impact the node overall.
Per-Pod limiting also does not protect the node agents themselves from PID exhaustion.

You can also reserve an amount of PIDs for node overhead, separate from the
allocation to Pods. This is similar to how you can reserve CPU, memory, or other
resources for use by the operating system and other facilities outside of Pods
and their containers.
-->
在 Pod 级别设置 PID 限制使得管理员能够保护 Pod 之间不会互相伤害，
不过无法确保所有调度到该宿主机器上的所有 Pod 都不会影响到节点整体。
Pod 级别的限制也无法保护节点代理任务自身不会受到 PID 耗尽的影响。

你也可以预留一定量的 PID，作为节点的额外开销，与分配给 Pod 的 PID 集合独立。
这有点类似于在给操作系统和其它设施预留 CPU、内存或其它资源时所做的操作，
这些任务都在 Pod 及其所包含的容器之外运行。

<!--
PID limiting is an important sibling to [compute
resource](/docs/concepts/configuration/manage-resources-containers/) requests
and limits. You can limit PIDs at the node level (via kubelet configuration) or,
with the `PerPodPIDLimit` feature gate enabled on cgroup v2 nodes, at the
individual Pod level using `spec.resources.limits.pids`.
-->
PID 限制是与[计算资源](/zh-cn/docs/concepts/configuration/manage-resources-containers/)
请求和限制相辅相成的一种机制。
你可以在节点级别（通过 kubelet 配置）限制 PID 数量；在启用了 `PerPodPIDLimit`
特性门控的 cgroup v2 节点上，还可以在单个 Pod 级别通过
`spec.resources.limits.pids` 进行限制。

{{< caution >}}
<!--
This means that the limit that applies to a Pod may be different depending on
where the Pod is scheduled. To make things simple, it's easiest if all Nodes use
the same PID resource limits and reservations.
-->
这意味着，施加在 Pod 之上的限制值可能因为 Pod 运行所在的节点不同而有差别。
为了简化系统，最简单的方法是为所有节点设置相同的 PID 资源限制和预留值。
{{< /caution >}}

<!--
## Node PID limits

Kubernetes allows you to reserve a number of process IDs for the system use. To
configure the reservation, use the parameter `pid=<number>` in the
`--system-reserved` and `--kube-reserved` command line options to the kubelet.
The value you specified declares that the specified number of process IDs will
be reserved for the system as a whole and for Kubernetes system daemons
respectively.
-->
## 节点级别 PID 限制   {#node-pid-limits}

Kubernetes 允许你为系统预留一定量的进程 ID。为了配置预留数量，你可以使用
kubelet 的 `--system-reserved` 和 `--kube-reserved` 命令行选项中的参数
`pid=<number>`。你所设置的参数值分别用来声明为整个系统和 Kubernetes
系统守护进程所保留的进程 ID 数目。

<!--
## Pod PID limits

Kubernetes allows you to limit the number of processes running in a Pod.
You set this limit at the node level, and each Node can have a different PID limit.
To configure the limit, you can specify the command line parameter `--pod-max-pids`
to the kubelet, or set `PodPidsLimit` in the kubelet
[configuration file](/docs/tasks/administer-cluster/kubelet-config-file/).
-->
## Pod 级别 PID 限制   {#pod-pid-limits}

Kubernetes 允许你限制 Pod 中运行的进程个数。你可以在节点层面设置此限制，且每个节点都可以有不同的
PID 限制。每个节点都可以有不同的 PID 限制设置。
要设置限制值，你可以设置 kubelet 的命令行参数 `--pod-max-pids`，或者在 kubelet
的[配置文件](/zh-cn/docs/tasks/administer-cluster/kubelet-config-file/)中设置
`PodPidsLimit`。

<!--
## Per-pod PID limits
-->
## 每个 Pod 的 PID 限制

{{< feature-state feature_gate_name="PerPodPIDLimit" >}}

<!--
In addition to the node-level limit set by the kubelet, you can set a PID limit
for an individual Pod using `spec.resources.limits.pids`. All containers in the
Pod share this limit, which the kubelet applies to the Pod's cgroup.
-->
除 kubelet 设置的节点级限制之外，你还可以使用 `spec.resources.limits.pids`
为单个 Pod 设置 PID 限制。Pod 中的所有容器共享这一限制，kubelet 会将其应用到该 Pod 的 cgroup 上。

{{< note >}}
<!--
Per-pod PID limits require the `PerPodPIDLimit`
[feature gate](/docs/reference/command-line-tools-reference/feature-gates/)
to be enabled on the API server and on the kubelet, and the node must use
[cgroup v2](/docs/concepts/architecture/cgroups/).
-->
按 Pod 设置的 PID 限制要求在 API 服务器和 kubelet 上启用 `PerPodPIDLimit`
[特性门控](/zh-cn/docs/reference/command-line-tools-reference/feature-gates/)，
并且节点必须使用 [cgroup v2](/zh-cn/docs/concepts/architecture/cgroups/)。
{{< /note >}}

<!--
When the node has a positive `podPidsLimit`, the kubelet enforces the lower of
the two limits:
-->
当节点设置了正值的 `podPidsLimit` 时，kubelet 会执行这两个限制值中较小的那一个：

```
min(node podPidsLimit, pod pids limit)
```

<!--
A Pod can only restrict its PID limit further. It cannot exceed the node's
`podPidsLimit`. If the Pod's limit is higher than the node's `podPidsLimit`, the
kubelet applies the node's limit and emits a `PIDLimitCapped` warning event on
the Pod, for example:
-->
Pod 只能进一步收紧其 PID 限制，不能超过节点的 `podPidsLimit`。
如果 Pod 的限制高于节点的 `podPidsLimit`，kubelet 会采用节点的限制，
并在该 Pod 上发出 `PIDLimitCapped` 警告事件，例如：

```
Requested PID limit 8192 exceeds node podPidsLimit; capped to 4096
```

<!--
If the node's `podPidsLimit` is `-1` (no node limit), the Pod's limit is
applied directly without capping.

If a Pod does not set `limits.pids`, the node's `podPidsLimit` applies
(or no limit if `podPidsLimit` is `-1`).
-->
如果节点的 `podPidsLimit` 为 `-1`（表示无节点级限制），则直接应用 Pod 的限制，不进行封顶。

如果 Pod 未设置 `limits.pids`，则适用节点的 `podPidsLimit`（若 `podPidsLimit`
为 `-1`，则无限制）。

<!--
### Constraints

- `pids` can only be set at the Pod level, under `spec.resources.limits`.
  You cannot set it in a container's `resources`, and you cannot set `requests.pids`.
- The value must be an integer from 128 to 16384.
- `pids` does not affect the Pod's QoS class or resource quota, and the
  scheduler does not count it as a resource request.
- You cannot change `pids` with in-place Pod resize.
- `pids` is not supported in [LimitRange](/docs/concepts/policy/limit-range/).
- The kubelet rejects a Pod that sets `limits.pids` if the node does not use
  cgroup v2, if the `PerPodPIDLimit` feature gate is disabled on that node, or
  if the node runs Windows.
- The scheduler does not place a Pod that sets `limits.pids` on a node where
  the `PerPodPIDLimit` feature gate is disabled. This uses
  [Node Declared Features](/docs/concepts/scheduling-eviction/node-declared-features/),
  which is enabled by default. The scheduler does not check the node's cgroup
  version, so a Pod can still be scheduled to a cgroup v1 node with the feature
  gate enabled, where the kubelet rejects it.
- If the kubelet runs with `cgroupsPerQOS: false`, it does not create Pod-level
  cgroups, so the per-pod PID limit is not enforced. The Pod is still admitted
  and runs without the limit.
-->
### 约束

- `pids` 只能在 Pod 级别设置，位于 `spec.resources.limits` 之下。
  你不能将其设置在容器的 `resources` 中，也不能设置 `requests.pids`。
- 取值必须为 128 到 16384 之间的整数。
- `pids` 不影响 Pod 的 QoS 类别或资源配额，调度器也不会将其计为资源请求。
- 你不能通过 Pod 就地扩容来更改 `pids`。
- [LimitRange](/zh-cn/docs/concepts/policy/limit-range/) 不支持 `pids`。
- 如果节点未使用 cgroup v2、该节点上未启用 `PerPodPIDLimit` 特性门控，
  或该节点运行 Windows，kubelet 会拒绝设置了 `limits.pids` 的 Pod。
- 调度器不会将设置了 `limits.pids` 的 Pod 放置到未启用 `PerPodPIDLimit`
  特性门控的节点上。这依赖[节点声明特性](/zh-cn/docs/concepts/scheduling-eviction/node-declared-features/)机制，
  该机制默认启用。调度器不会检查节点的 cgroup 版本，因此即使启用了特性门控，
  Pod 仍可能被调度到 cgroup v1 节点上，而该节点上的 kubelet 会拒绝它。
- 如果 kubelet 以 `cgroupsPerQOS: false` 运行，它不会创建 Pod 级别的 cgroup，
  因此按 Pod 设置的 PID 限制不会被强制执行。该 Pod 仍会被准入并运行，只是没有该限制。

<!--
See [Assign a PID limit to a Pod](/docs/tasks/configure-pod-container/assign-pod-pid-limit/)
for step-by-step instructions.
-->
有关分步操作说明，请参阅[为 Pod 分配 PID 限制](/zh-cn/docs/tasks/configure-pod-container/assign-pod-pid-limit/)。

<!--
## PID based eviction

You can configure kubelet to start terminating a Pod when it is misbehaving and consuming abnormal amount of resources.
This feature is called eviction. You can
[Configure Out of Resource Handling](/docs/concepts/scheduling-eviction/node-pressure-eviction/)
for various eviction signals.
Use `pid.available` eviction signal to configure the threshold for number of PIDs used by Pod.
You can set soft and hard eviction policies.
However, even with the hard eviction policy, if the number of PIDs growing very fast,
node can still get into unstable state by hitting the node PIDs limit.
Eviction signal value is calculated periodically and does NOT enforce the limit.
-->
## 基于 PID 的驱逐    {#pid-based-eviction}

你可以配置 kubelet 使之在 Pod 行为不正常或者消耗不正常数量资源的时候将其终止。这一特性称作驱逐。
你可以针对不同的驱逐信号[配置资源不足的处理](/zh-cn/docs/concepts/scheduling-eviction/node-pressure-eviction/)。
使用 `pid.available` 驱逐信号来配置 Pod 使用的 PID 个数的阈值。
你可以设置硬性的和软性的驱逐策略。不过，即使使用硬性的驱逐策略，
如果 PID 个数增长过快，节点仍然可能因为触及节点 PID 限制而进入一种不稳定状态。
驱逐信号的取值是周期性计算的，而不是一直能够强制实施约束。

<!--
PID limiting - per Pod and per Node sets the hard limit.
Once the limit is hit, workload will start experiencing failures when trying to get a new PID.
It may or may not lead to rescheduling of a Pod,
depending on how workload reacts on these failures and how liveness and readiness
probes are configured for the Pod. However, if limits were set correctly,
you can guarantee that other Pods workload and system processes will not run out of PIDs
when one Pod is misbehaving.
-->
Pod 级别和节点级别的 PID 限制会设置硬性限制。
一旦触及限制值，工作负载会在尝试获得新的 PID 时开始遇到问题。
这可能会也可能不会导致 Pod 被重新调度，取决于工作负载如何应对这类失败以及
Pod 的存活性和就绪态探测是如何配置的。
可是，如果限制值被正确设置，你可以确保其它 Pod 负载和系统进程不会因为某个
Pod 行为不正常而没有 PID 可用。

## {{% heading "whatsnext" %}}

<!--
- Refer to the [PID Limiting enhancement document](https://github.com/kubernetes/enhancements/blob/097b4d8276bc9564e56adf72505d43ce9bc5e9e8/keps/sig-node/20190129-pid-limiting.md) for more information.
- For historical context, read
  [Process ID Limiting for Stability Improvements in Kubernetes 1.14](/blog/2019/04/15/process-id-limiting-for-stability-improvements-in-kubernetes-1.14/).
- Read [Managing Resources for Containers](/docs/concepts/configuration/manage-resources-containers/).
- Learn how to [Configure Out of Resource Handling](/docs/concepts/scheduling-eviction/node-pressure-eviction/).
-->
- 参阅 [PID 约束改进文档](https://github.com/kubernetes/enhancements/blob/097b4d8276bc9564e56adf72505d43ce9bc5e9e8/keps/sig-node/20190129-pid-limiting.md)
  以了解更多信息。
- 关于历史背景，请阅读
  [Kubernetes 1.14 中限制进程 ID 以提升稳定性](/blog/2019/04/15/process-id-limiting-for-stability-improvements-in-kubernetes-1.14/)
  的博文。
- 请阅读[为容器管理资源](/zh-cn/docs/concepts/configuration/manage-resources-containers/)。
- 学习如何[配置资源不足情况的处理](/zh-cn/docs/concepts/scheduling-eviction/node-pressure-eviction/)。

