---
layout: blog
title: "Kubernetes v1.38：心之莲"
draft: false
date: 2026-12-16
slug: kubernetes-v1-38-release
author: >
  [Kubernetes v1.38 发布团队](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/release-team.md)
translator: >
  [Michael Yao](https://github.com/windsonsea) (DaoCloud)
release_announcement:
  minor_version: "1.38"
  themes:
    - "心之莲"
---
<!--
layout: blog
title: "Kubernetes v1.38: The Lotus of the Heart"
draft: false
date: 2026-12-16
evergreen: true
slug: kubernetes-v1-38-release
author: >
  [Kubernetes v1.38 Release Team](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/release-team.md)
release_announcement:
  minor_version: "1.38"
  themes:
    - "The Lotus of the Heart"
-->

<!--
**Editors:** Aaron Braundmeier, Arsh Sharma, Kirti Goyal, Omar Nasser, Sayan Chowdhury, Urvashi
Choubey
-->
**编辑**：Aaron Braundmeier、Arsh Sharma、Kirti Goyal、Omar Nasser、Sayan Chowdhury、Urvashi Choubey

<!--
Similar to previous releases, the release of [Kubernetes v1.38](/releases/1.38/) introduces new
Stable, Beta, and Alpha features. The consistent delivery of high-quality releases underscores the
strength of our development cycle and the vibrant support from our community.
-->
与之前的版本类似，[Kubernetes v1.38](/zh-cn/releases/1.38/) 的发布引入了新的稳定（GA）、Beta 和 Alpha 特性。
持续交付高质量的版本，彰显了我们开发周期的韧性与社区蓬勃的支持。

<!--
This release consists of 69 enhancements. Of those enhancements, 12 have graduated to Stable, 28
have graduated to Beta, and 29 are entering Alpha.
-->
此版本包含 69 项增强特性。其中，12 项已进阶至稳定阶段，28 项已进阶至 Beta 阶段，29 项进入 Alpha 阶段。

<!--
## Release theme and logo
-->
## 发布主题与徽标 {#release-theme-and-logo}

{{< figure src="k8s-v1.38.svg" alt="Kubernetes v1.38 心之莲徽标" class="release-logo" >}}

<!--
2026 dawned under the clear spring skies of ハル (Haru) (v1.36) and wound its way up the Himalayan trails of Garhwal (v1.37). Now, as the year comes to a close, we come down from the peaks to still water, where the Hridaya Kamalam, the Lotus of the Heart, blooms.
-->
2026 年在 ハル（Haru）（v1.36）清朗的春日晴空下启幕，随后沿 Garhwal（v1.37）的喜马拉雅山径一路攀升。
如今，一年将尽，我们从峰顶下山，来到一片静水旁，Hridaya Kamalam，也就是“心之莲”，正在那里绽放。

<!--
Inspired by the South Indian tradition of [Kolam](https://en.wikipedia.org/wiki/Kolam)<sup>1</sup>, the geometric art drawn at the doorsteps of homes, the Lotus of the Heart reimagines the Kubernetes logo we all know and love. The Hridaya Kamalam kolam is drawn in a single unbroken line that loops around every dot and closes back where it began, much like our community, which carries each release straight into the next without ever breaking the streak.
-->
受南印度 [Kolam](https://en.wikipedia.org/wiki/Kolam) 传统<sup>1</sup>的启发——那是一种绘在千家万户门前的几何艺术——
“心之莲”重新诠释了我们熟悉且喜爱的 Kubernetes 徽标。
Hridaya Kamalam 这种 kolam 以一条不断开的线绘成，绕过每一个点，最终回到起点并闭合，
恰如我们的社区：把每一个版本稳稳地交到下一个版本手中，从未断线。

<!--
Kubernetes v1.38 also arrives on the first day of Margazhi (மார்கழி), the winter month of the Tamil calendar<sup>2</sup>. For the next thirty days, people across South India will wake before dawn to draw their biggest, most elaborate kolams of the year, with each house greeting the sunrise with a pattern at its door. We think that's a fitting season for a release to bloom.
-->
Kubernetes v1.38 也恰逢泰米尔历冬季月份 Margazhi（மார்கழி）的第一天<sup>2</sup>。
在接下来的三十天里，南印度各地的人们会在黎明前起身，绘制一年中最大、最精美的 kolam；
家家户户都以门前的图案迎接日出。
我们想，这正是适合一个新版本绽放的时节。

<!--
Kubernetes v1.38 is our Margazhi kolam. One unbroken line drawn by thousands of hands that keep the community going. Thank you to everyone who helped draw it!
-->
Kubernetes v1.38 就是我们的 Margazhi kolam。
一条永不断开的线，由成千上万双手共同绘就，延续着这个社区的生命力。
感谢每一位参与绘制的人！

<!--
<sub>1. Kolam (கோலம்) in Tamil is also called Kolam (കോലം) in Malayalam, Muggu (ముగ్గు) in Telugu, and Rangoli (ರಂಗೋಲಿ) in Kannada.</sub>\
<sub>2. Also called Dhanu (ധനു) in Malayalam, Dhanurmasam (ధనుర్మాసం) in Telugu, and Dhanurmasa (ಧನುರ್ಮಾಸ) in Kannada.</sub>
-->
<sub>1. Kolam（கோலம்，泰米尔语）在马拉雅拉姆语中称为 Kolam（കോലം），在泰卢固语中称为 Muggu（ముగ్గు），在卡纳达语中称为 Rangoli（ರಂಗೋಲಿ）。</sub>\
<sub>2. 在马拉雅拉姆语中称为 Dhanu（ധനു），在泰卢固语中称为 Dhanurmasam（ധనుర్మాసం），在卡纳达语中称为 Dhanurmasa（ಧನುರ್ಮಾಸ）。</sub>

<!--
## Spotlight on key updates

Kubernetes v1.38 is packed with new features and improvements. Here are a few select updates the
[Release Team](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/release-team.md)
would like to highlight!
-->
## 重点更新速览 {#spotlight-on-key-updates}

Kubernetes v1.38 包含大量新特性和改进。
以下是[发布团队](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/release-team.md)想要重点介绍的几项更新！

<!--
### Stable: Pod-level resources and in-place Pod-level resize

Instead of specifying resource requests and limits for every container in a Pod, you can now define
a shared budget for CPU, memory and hugepages using `spec.resources`. Containers within the Pod can
even share these resources. If the resource requirements of your workload change you can also adjust
the Pod's CPU and memory requests and limits without recreating it.
-->
### 稳定（GA）：Pod 级别资源与就地调整 {#stable-pod-level-resources-and-in-place-pod-level-resize}

现在，你无需再为 Pod 中的每个容器分别指定资源请求和限制，而是可以用 `spec.resources`
为 CPU、内存和巨页定义一个共享的预算。Pod 内的容器甚至可以共享这些资源。
如果你的工作负载的资源需求发生变化，你还可以在不重建 Pod 的情况下调整该 Pod 的 CPU 和内存请求与限制。

<!--
Both Pod-level resources and in-place Pod-level resize graduate to Stable in Kubernetes v1.38 and
are enabled by default on Linux nodes. If your nodes use `LimitedSwap`, make sure to read about the
[change in swap behavior](#pod-level-resources-swap) before upgrading.
-->
Pod 级别资源和就地调整这两项特性在 Kubernetes v1.38 中进阶至稳定阶段，并在 Linux 节点上默认启用。
如果你的节点使用 `LimitedSwap`，升级前请务必阅读[交换行为的变化](#pod-level-resources-swap)。

<!--
This work was done as part of [KEP #2837](https://www.kubernetes.dev/resources/keps/2837/) and
[KEP #5419](https://www.kubernetes.dev/resources/keps/5419/), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).
-->
此项工作是 [KEP #2837](https://www.kubernetes.dev/resources/keps/2837/) 和
[KEP #5419](https://www.kubernetes.dev/resources/keps/5419/) 的一部分，由
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) 牵头完成。

<!--
### Stable: DRA partitionable devices

A lot of the times a workload needs a GPU but it doesn't really need the entire GPU. With support
for partitionable devices in Dynamic Resource Allocation (DRA), device drivers can advertise
different ways of partitioning a physical device. Workloads can request a whole device or a smaller
partition and the scheduler ensures that conflicting partitions are not allocated at the same time.
-->
### 稳定（GA）：DRA 可分区设备 {#stable-dra-partitionable-devices}

很多时候，工作负载需要一块 GPU，但并不真的需要整块 GPU。借助动态资源分配（DRA）对可分区设备的支持，
设备驱动可以公布对同一物理设备进行划分的不同方式。工作负载既可以请求整块设备，也可以请求更小的分区，
调度器会确保相互冲突的分区不会同时被分配。

<!--
This feature graduates to Stable in Kubernetes v1.38, and the `DRAPartitionableDevices` feature gate
is now locked on.

This work was done as part of [KEP #4815](https://www.kubernetes.dev/resources/keps/4815/), led by
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/).
-->
此特性在 Kubernetes v1.38 中进阶至稳定阶段，`DRAPartitionableDevices` 特性门控现已锁定为启用状态。

此项工作是 [KEP #4815](https://www.kubernetes.dev/resources/keps/4815/) 的一部分，由
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/)
牵头完成。

<!--
### Stable: WebSocket streaming in kubectl

Commands like `kubectl exec`, `attach`, `cp` and `port-forward` stream data between the client and a
Pod. Kubernetes has been moving these connections from SPDY to WebSockets to improve compatibility
with modern proxies and load balancers.
-->
### 稳定（GA）：kubectl 中的 WebSocket 流式传输 {#stable-websocket-streaming-in-kubectl}

`kubectl exec`、`attach`、`cp` 和 `port-forward` 等命令在客户端与 Pod 之间流式传输数据。
为了提高与现代代理和负载均衡器的兼容性，Kubernetes 一直在将这些连接从 SPDY 迁移到 WebSocket。

<!--
`kubectl` has preferred WebSockets over SPDY by default for `exec`, `attach` and `cp` since v1.30,
and for `port-forward` since v1.31. With the feature graduating to Stable in v1.38, the
corresponding API server and kubelet feature gates can no longer be disabled.

This work was done as part of [KEP #4006](https://www.kubernetes.dev/resources/keps/4006/), led by
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/).
-->
`kubectl` 自 v1.30 起对 `exec`、`attach` 和 `cp`、自 v1.31 起对 `port-forward` 默认优先使用 WebSocket 而非 SPDY。
随着该特性在 v1.38 中进阶至稳定阶段，相应的 API 服务器和 kubelet 特性门控已无法再被禁用。

此项工作是 [KEP #4006](https://www.kubernetes.dev/resources/keps/4006/) 的一部分，由
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/)
牵头完成。

<!--
### Beta: Workload-aware scheduling

Scheduling Pods independently isn't always sufficient for distributed workloads such as machine
learning training jobs. This is because a workload might need a minimum number of Pods to be
scheduled together or it might need those Pods to run within the same network topology domain to
reduce communication latency.
-->
### Beta：工作负载感知调度 {#beta-workload-aware-scheduling}

对于机器学习训练任务等分布式工作负载来说，独立地调度 Pod 并不总是足够。
这是因为工作负载可能需要最少数量的 Pod 一起被调度，
或者需要这些 Pod 运行在相同的网络拓扑域内以降低通信延迟。

<!--
Workload-aware scheduling (WAS) lets Kubernetes take these requirements into account when making
scheduling and preemption decisions.
-->
工作负载感知调度（WAS）让 Kubernetes 在做出调度和抢占决策时考虑这些需求。

<!--
Gang scheduling and workload-aware preemption graduated to Beta in v1.37. This release builds on
that work by graduating topology-aware scheduling, the CompositePodGroup API, reusable scheduling
APIs for workload controllers, and Job integration to Beta. You can now express scheduling
requirements for a Job directly through its `spec.scheduling` field.

Workload-aware scheduling remains opt-in in v1.38.
-->
Gang 调度和工作负载感知抢占已在 v1.37 中进阶至 Beta。此版本在此基础上更进一步，
将拓扑感知调度、CompositePodGroup API、可供工作负载控制器重用的调度 API 以及 Job 集成进阶至 Beta。
现在，你可以直接通过 Job 的 `spec.scheduling` 字段来表达其调度需求。

工作负载感知调度在 v1.38 中仍需要选择启用。

<!--
This work was done as part of several KEPs, including
[KEP #4671](https://www.kubernetes.dev/resources/keps/4671/),
[KEP #5710](https://www.kubernetes.dev/resources/keps/5710/),
[KEP #5732](https://www.kubernetes.dev/resources/keps/5732/),
[KEP #6012](https://www.kubernetes.dev/resources/keps/6012/),
[KEP #6089](https://www.kubernetes.dev/resources/keps/6089/) and
[KEP #5547](https://www.kubernetes.dev/resources/keps/5547/), led by
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/) and
[SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/).
-->
此项工作是多个 KEP 的一部分，包括
[KEP #4671](https://www.kubernetes.dev/resources/keps/4671/)、
[KEP #5710](https://www.kubernetes.dev/resources/keps/5710/)、
[KEP #5732](https://www.kubernetes.dev/resources/keps/5732/)、
[KEP #6012](https://www.kubernetes.dev/resources/keps/6012/)、
[KEP #6089](https://www.kubernetes.dev/resources/keps/6089/) 和
[KEP #5547](https://www.kubernetes.dev/resources/keps/5547/)，由
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/) 和
[SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/) 牵头完成。

<!--
### Alpha: Dynamic Pods

Once a Pod is created most of its spec can't change. This can be limiting for workloads such as AI
agents that frequently need to start new containers for short-lived tasks. Rather than creating and
initializing a new Pod for every task, these workloads could benefit from reusing an existing Pod.

Kubernetes v1.38 introduces two Alpha features that make this possible through the new
`pods/dynamic` subresource.
-->
### Alpha：动态 Pod {#alpha-dynamic-pods}

Pod 一旦创建，其 spec 的大部分内容便无法更改。
对于需要频繁为短生命周期任务启动新容器的 AI 智能体等工作负载来说，这可能是一种限制。
与其为每个任务都创建并初始化一个新 Pod，这些工作负载更愿意复用已有的 Pod。

Kubernetes v1.38 引入了两项 Alpha 特性，通过新的 `pods/dynamic` 子资源让这成为可能。

<!--
In clusters with the `DynamicContainers` feature gate enabled, Kubernetes allows you to add and
remove regular containers in eligible running Linux Pods. The `DynamicNodeLocalEphemeralVolumes`
feature gate extends this functionality to node-local ephemeral volumes such as `emptyDir`,
`configMap` and `secret`.
-->
在启用了 `DynamicContainers` 特性门控的集群中，Kubernetes 允许你在符合条件的运行中 Linux Pod 里添加和移除普通容器。
`DynamicNodeLocalEphemeralVolumes` 特性门控将这一功能扩展到节点本地临时卷，
例如 `emptyDir`、`configMap` 和 `secret`。

<!--
This work was done as part of [KEP #5972](https://www.kubernetes.dev/resources/keps/5972/) and
[KEP #6395](https://www.kubernetes.dev/resources/keps/6395/), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) and
[SIG Storage](https://www.kubernetes.dev/community/community-groups/sigs/storage/).
-->
此项工作是 [KEP #5972](https://www.kubernetes.dev/resources/keps/5972/) 和
[KEP #6395](https://www.kubernetes.dev/resources/keps/6395/) 的一部分，由
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) 和
[SIG Storage](https://www.kubernetes.dev/community/community-groups/sigs/storage/) 牵头完成。

<!--
## Features graduating to Stable

Here are some of the enhancements that graduated to Stable (also known as _General Availability_).
This release includes a total of _12 enhancements_ promoted to Stable. For a full list, see the
[Graduations to Stable](#graduations-to-stable).
-->
## 进阶至稳定阶段的特性 {#features-graduating-to-stable}

以下是部分进阶至稳定阶段（也称为正式发布，GA）的增强特性。
此版本共有**12 项增强特性**进阶至稳定阶段。
完整列表参阅[进阶至稳定阶段](#graduations-to-stable)。

<!--
### Streaming list for informers

Listing a large collection has long been a good way to push kube-apiserver into using a lot of
memory. In big clusters, a handful of **list** requests is enough to cause trouble. With this
feature, informers no longer page through the data from etcd. They open a **watch** that is
fulfilled from the API server's watch cache and receive the existing objects as a stream. The stream
ends with a bookmark event, which tells the informer it is in sync.
-->
### 针对 informer 的流式列表 {#streaming-list-for-informers}

列举大型集合长期以来都是让 kube-apiserver 占用大量内存的好办法。
在大规模集群中，少数几个 **list** 请求就足以造成麻烦。有了此特性，informer 不再对来自 etcd 的数据分页读取，
而是打开一个由 API 服务器的监视缓存（watch cache）满足的 **watch**，以流的方式接收已有对象。
流的结尾是一个 bookmark 事件，它告诉 informer 自己已同步完成。

<!--
Introduced as Alpha in v1.27 and Beta in v1.32, it graduates to Stable in v1.38. The `WatchList` and
`WatchListClient` feature gates are now locked on. In a 5000-node scale test with compression
enabled, the P99 latency of the streamed pod list dropped from 60 seconds (the highest value the
histogram can record) to about 30 seconds.
-->
该特性在 v1.27 作为 Alpha 引入，v1.32 进入 Beta，现于 v1.38 进阶至稳定阶段。
`WatchList` 和 `WatchListClient` 特性门控现已锁定为启用状态。
在一次启用压缩的 5000 节点规模测试中，以流式传输的 Pod 列表 P99 延迟从 60 秒（直方图能记录的最大值）降至约 30 秒。

<!--
This work was done as part of [KEP #3157](https://www.kubernetes.dev/resources/keps/3157/) led by
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/).
-->
此项工作是 [KEP #3157](https://www.kubernetes.dev/resources/keps/3157/) 的一部分，由
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/) 牵头完成。

<!--
### Transition from SPDY to WebSockets

`kubectl exec`, `attach`, `cp` and `port-forward` need a connection that streams data in both
directions, and for years that has meant SPDY/3.1. SPDY has been deprecated since 2015, and many
proxies and load balancers don't support it. These commands now try a WebSocket connection first and
fall back to SPDY when the server can't handle it. The API server translates or tunnels the stream,
using the new `v5.channel.k8s.io` and `v2.portforward.k8s.io` subprotocols.
-->
### 从 SPDY 过渡到 WebSocket {#transition-from-spdy-to-websockets}

`kubectl exec`、`attach`、`cp` 和 `port-forward` 需要一条能够双向流式传输数据的连接，
多年来这意味着使用 SPDY/3.1。SPDY 自 2015 年起已被弃用，许多代理和负载均衡器也不支持它。
这些命令现在会先尝试 WebSocket 连接，在服务器无法处理时再回退到 SPDY。
API 服务器会转换或隧道传输该流，使用新的 `v5.channel.k8s.io` 和 `v2.portforward.k8s.io` 子协议。

<!--
Introduced as Alpha in v1.29, with remote command streaming reaching Beta in v1.30 and port-forward
in v1.31, the feature graduates to Stable in v1.38. The API server and kubelet feature gates are
locked on, and the two `kubectl` environment variables that let users opt out of WebSockets are
removed.
-->
该特性在 v1.29 作为 Alpha 引入，远程命令流式传输在 v1.30、port-forward 在 v1.31 进入 Beta，
现于 v1.38 进阶至稳定阶段。API 服务器和 kubelet 的特性门控已锁定为启用状态，
两个允许用户退出 WebSocket 的 `kubectl` 环境变量已被移除。

<!--
This work was done as part of [KEP #4006](https://www.kubernetes.dev/resources/keps/4006/) led by
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/).
-->
此项工作是 [KEP #4006](https://www.kubernetes.dev/resources/keps/4006/) 的一部分，由
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/) 牵头完成。

<!--
### kuberc is now Stable

Your kubeconfig holds cluster addresses and credentials, which is not the best place for personal
habits. The optional `kuberc` file keeps user preferences separate. It lets you define your own
command aliases and default flag values. Flags typed on the command line still take precedence over
the defaults. It also lets you set a policy for which credential plugins kubectl may run, including
an allowlist. The `kubectl kuberc` command can view and edit the file.
-->
### kuberc 现已稳定 {#kuberc-is-now-stable}

你的 kubeconfig 保存着集群地址和凭证，这并不是存放个人偏好的最佳位置。
可选的 `kuberc` 文件将用户偏好单独存放。你可以用它定义自己的命令别名和默认参数值；
在命令行上输入的参数仍然优先于这些默认值。它还可以让你设置 kubectl 可以运行哪些凭证插件的策略，
包括允许列表。`kubectl kuberc` 命令可以查看和编辑该文件。

<!--
Introduced as Alpha in v1.33 and Beta in v1.34, kuberc graduates to Stable in v1.38. Stable kuberc
files use the `kubectl.config.k8s.io/v1` API version. kubectl still reads files that use `v1alpha1`
or `v1beta1`, but those versions are deprecated.
-->
kuberc 在 v1.33 作为 Alpha 引入，v1.34 进入 Beta，现于 v1.38 进阶至稳定阶段。
稳定版的 kuberc 文件使用 `kubectl.config.k8s.io/v1` API 版本。
kubectl 仍会读取使用 `v1alpha1` 或 `v1beta1` 的文件，但这两个版本已被弃用。

<!--
This work was done as part of [KEP #3104](https://www.kubernetes.dev/resources/keps/3104/) led by
[SIG CLI](https://www.kubernetes.dev/community/community-groups/sigs/cli/).
-->
此项工作是 [KEP #3104](https://www.kubernetes.dev/resources/keps/3104/) 的一部分，由
[SIG CLI](https://www.kubernetes.dev/community/community-groups/sigs/cli/) 牵头完成。

<!--
### Pod-level resources and in-place resize

Pod-level resources and in-place resizing of those values, covered in the
[spotlight](#stable-pod-level-resources-and-in-place-pod-level-resize) above, both graduate to
Stable in v1.38. Pod-level resources was introduced as Alpha in v1.32 and reached Beta in v1.34, and
in-place resize was introduced as Alpha in v1.35 and reached Beta in v1.36. Resizing needs a
container runtime that implements `UpdatePodSandboxResources`, which containerd and CRI-O do.
-->
### Pod 级别资源与就地调整 {#pod-level-resources-and-in-place-resize}

Pod 级别资源以及对这些值的就地调整（已在上文的[重点更新](#stable-pod-level-resources-and-in-place-pod-level-resize)中介绍）
都在 v1.38 中进阶至稳定阶段。Pod 级别资源在 v1.32 作为 Alpha 引入，v1.34 进入 Beta；
就地调整在 v1.35 作为 Alpha 引入，v1.36 进入 Beta。
就地调整需要实现了 `UpdatePodSandboxResources` 的容器运行时，containerd 和 CRI-O 均已支持。

<!--
This work was done as part of [KEP #2837](https://www.kubernetes.dev/resources/keps/2837/) and
[KEP #5419](https://www.kubernetes.dev/resources/keps/5419/) led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).
-->
此项工作是 [KEP #2837](https://www.kubernetes.dev/resources/keps/2837/) 和
[KEP #5419](https://www.kubernetes.dev/resources/keps/5419/) 的一部分，由
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) 牵头完成。

<!--
### DRA features graduating to Stable

#### DRA: partitionable devices

_Partitionable devices_, covered in the [spotlight](#stable-dra-partitionable-devices) above, lets a
DRA driver advertise a device together with its possible partitions, even when those partitions
overlap, and the scheduler makes sure it never hands out two that conflict. The KEP's two main use
cases are creating NVIDIA MIG partitions on demand and scheduling multi-host TPUs.

Introduced as Alpha in v1.33 and Beta in v1.36, it graduates to Stable in v1.38.
-->
### 进阶至稳定阶段的 DRA 特性 {#dra-features-graduating-to-stable}

#### DRA：可分区设备 {#dra-partitionable-devices}

**可分区设备**（已在上文的[重点更新](#stable-dra-partitionable-devices)中介绍）让 DRA 驱动
在公布某个设备的同时公布其可能的分区，即使这些分区彼此重叠，调度器也会确保从不发放两个相互冲突的分区。
该 KEP 的两个主要用例是按需创建 NVIDIA MIG 分区以及对多主机 TPU 进行调度。

该特性在 v1.33 作为 Alpha 引入，v1.36 进入 Beta，现于 v1.38 进阶至稳定阶段。

<!--
This work was done as part of [KEP #4815](https://www.kubernetes.dev/resources/keps/4815/) led by
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/).
-->
此项工作是 [KEP #4815](https://www.kubernetes.dev/resources/keps/4815/) 的一部分，由
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/) 牵头完成。

<!--
#### DRA: consumable capacity

_Consumable capacity_ lets independent ResourceClaims, even from unrelated Pods or different
namespaces, each take a share of the same device. Before, sharing meant several Pods referencing one
claim that already held the allocation. A claim now states how much capacity it needs. The scheduler
keeps the total across claims within what the device offers and applies any `requestPolicy` the
driver defines, such as a minimum amount per claim. A distinct attribute constraint stops a single
claim from getting the same shareable device twice when that isn't wanted.
-->
#### DRA：可消耗容量 {#dra-consumable-capacity}

**可消耗容量**让相互独立的 ResourceClaim（即使来自不相关的 Pod 或不同的命名空间）
各自占用同一设备的一部分容量。此前，共享意味着多个 Pod 引用同一个已经持有分配结果的申领。
现在，申领会说明自己需要多少容量。调度器确保各申领的总量不超过设备所能提供的容量，
并应用驱动定义的任何 `requestPolicy`，例如每个申领的最小容量。
属性值互异约束可以在不希望重复分配时阻止单个申领两次获得同一个可共享设备。

<!--
Introduced as Alpha in v1.34 and Beta in v1.36, it graduates to Stable in v1.38.

This work was done as part of [KEP #5075](https://www.kubernetes.dev/resources/keps/5075/) led by
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/).
-->
该特性在 v1.34 作为 Alpha 引入，v1.36 进入 Beta，现于 v1.38 进阶至稳定阶段。

此项工作是 [KEP #5075](https://www.kubernetes.dev/resources/keps/5075/) 的一部分，由
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/) 牵头完成。

<!--
#### DRA: device binding conditions

_Device binding conditions_ lets the scheduler hold off binding a Pod until an external
infrastructure resource reports that it is ready. This helps with devices that need time to prepare,
such as fabric-attached GPUs or FPGAs that must be reprogrammed. Devices declare `BindingConditions`
and `BindingFailureConditions`, and the scheduler checks them in the PreBind phase. If preparation
fails, the allocation can be cleared and the Pod scheduled again.
-->
#### DRA：设备绑定条件 {#dra-device-binding-conditions}

**设备绑定条件**让调度器暂缓绑定 Pod，直到某个外部基础设施资源报告已就绪。
这对于需要时间准备的设备很有帮助，例如 fabric 挂接的 GPU 或必须重新编程的 FPGA。
设备声明 `BindingConditions` 和 `BindingFailureConditions`，调度器在 PreBind 阶段检查这些条件。
如果准备工作失败，可以清除该分配并重新调度该 Pod。

<!--
Introduced as Alpha in v1.34 and Beta in v1.36, it graduates to Stable in v1.38.

This work was done as part of [KEP #5007](https://www.kubernetes.dev/resources/keps/5007/) led by
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/).
-->
该特性在 v1.34 作为 Alpha 引入，v1.36 进入 Beta，现于 v1.38 进阶至稳定阶段。

此项工作是 [KEP #5007](https://www.kubernetes.dev/resources/keps/5007/) 的一部分，由
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/) 牵头完成。

<!--
## Features graduating to Beta

### Support for TLS credentials in gRPC probes

The gRPC health probe in Kubernetes supported sending health probes to gRPC in plaintext. When users
wanted to use TLS, they needed workarounds. This feature introduces the support for TLS connection
mode to the gRPC probe to use TLS without certificate verification. You can configure this behavior
by setting `mode: TLS` in your probe's `grpc` configuration alongside `port` and `service`.
-->
## 进阶至 Beta 阶段的特性 {#features-graduating-to-beta}

### gRPC 探针支持 TLS 凭证 {#support-for-tls-credentials-in-grpc-probes}

Kubernetes 中的 gRPC 健康探针此前只能以明文方式向 gRPC 服务发送健康探针。
当用户想使用 TLS 时，需要借助各种变通办法。此特性为 gRPC 探针引入了对 TLS 连接模式的支持，
以便在不验证证书的情况下使用 TLS。你可以在探针的 `grpc` 配置中与 `port` 和 `service` 一起设置
`mode: TLS` 来配置这一行为。

<!--
In v1.38, this feature graduates from Alpha to Beta.

This work was done as part of [KEP #4939](https://www.kubernetes.dev/resources/keps/4939/), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).
-->
在 v1.38 中，此特性从 Alpha 进阶至 Beta。

此项工作是 [KEP #4939](https://www.kubernetes.dev/resources/keps/4939/) 的一部分，由
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) 牵头完成。

<!--
### CRI `List` streaming

CRI's List* RPCs return results in a single response. On nodes running a very large pool of
containers and pods, responses can exceed the gRPC message limit. This feature adds new streaming
RPCs (such as StreamContainers and StreamPodSandboxes) that stream results one item at a time to
avoid hitting the gRPC message size limits while maintaining backward compatibility.
-->
### CRI `List` 流式传输 {#cri-list-streaming}

CRI 的 `List*` RPC 在单个响应中返回结果。在运行着大量容器和 Pod 的节点上，响应可能超出 gRPC 消息大小限制。
此特性新增了流式 RPC（例如 `StreamContainers` 和 `StreamPodSandboxes`），逐一返回每个结果项，
从而避免触及 gRPC 消息大小限制，同时保持向后兼容。

<!--
In v1.38, this feature graduates from Alpha to Beta.

This work was done as part of [KEP #5825](https://www.kubernetes.dev/resources/keps/5825/), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).
-->
在 v1.38 中，此特性从 Alpha 进阶至 Beta。

此项工作是 [KEP #5825](https://www.kubernetes.dev/resources/keps/5825/) 的一部分，由
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) 牵头完成。

<!--
### Container Stop Signals

Before this feature, you could only define STOPSIGNAL in container image files, which your container
runtime uses to stop your container. This comes with a limitation for pre-built images where you
can't define or introduce a change to it. This feature adds support for setting a custom stop signal
for containers in the Pod specification.
-->
### 容器停止信号 {#container-stop-signals}

在此特性之前，你只能在容器镜像文件中定义 STOPSIGNAL，容器运行时用它来停止容器。
对于预构建的镜像来说，这带来了一项限制：你无法为其定义或引入变更。
此特性增加了在 Pod 规约中为容器设置自定义停止信号的支持。

<!--
In v1.38, this feature graduates from Alpha to Beta.

This work was done as part of [KEP #4960](https://www.kubernetes.dev/resources/keps/4960/), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).
-->
在 v1.38 中，此特性从 Alpha 进阶至 Beta。

此项工作是 [KEP #4960](https://www.kubernetes.dev/resources/keps/4960/) 的一部分，由
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) 牵头完成。

<!--
### Windows CPU and memory affinity

Kubernetes v1.38 brings CPU, Memory and Topology Manager support for Windows nodes to Beta. This
allows Windows workloads to make use of CPU and memory affinity, particularly when multiple
workloads are sharing a node.
-->
### Windows CPU 与内存亲和性 {#windows-cpu-and-memory-affinity}

Kubernetes v1.38 将面向 Windows 节点的 CPU、内存和拓扑管理器支持带入 Beta。
这使 Windows 工作负载能够利用 CPU 和内存亲和性，在多个工作负载共享同一节点时尤其有用。

<!--
With this enhancement, kubelet can assign CPU affinity to Windows containers and use it to influence
memory locality. The Topology Manager coordinates these allocations based on node’s hardware
topology. Memory locality is best effort, since Windows does not guarantee NUMA-local memory
allocation.
-->
借助此增强，kubelet 可以为 Windows 容器分配 CPU 亲和性，并利用它影响内存局部性。
拓扑管理器根据节点的硬件拓扑协调这些分配。
内存局部性属于尽力而为，因为 Windows 并不保证分配 NUMA 本地内存。

<!--
The `WindowsCPUAndMemoryAffinity` feature gate is enabled by default in v1.38. CPU and memory
affinity are applied only when administrators configure the corresponding manager policies.
-->
`WindowsCPUAndMemoryAffinity` 特性门控在 v1.38 中默认启用。
只有当管理员配置了相应的管理器策略时，才会应用 CPU 和内存亲和性。

<!--
This work was done as part of [KEP #4885](https://www.kubernetes.dev/resources/keps/4885/), led by
[SIG Windows](https://www.kubernetes.dev/community/community-groups/sigs/windows/).
-->
此项工作是 [KEP #4885](https://www.kubernetes.dev/resources/keps/4885/) 的一部分，由
[SIG Windows](https://www.kubernetes.dev/community/community-groups/sigs/windows/) 牵头完成。

<!--
### API server write throughput improvements

Kubernetes v1.38 includes newly Beta changes to improve API server write throughput, with the
`ConsistentGetFromCache` feature gate enabled by default.
-->
### API 服务器写入吞吐量改进 {#api-server-write-throughput-improvements}

Kubernetes v1.38 包含若干新进阶至 Beta 的变更，用于改善 API 服务器的写入吞吐量，
其中 `ConsistentGetFromCache` 特性门控默认启用。

<!--
The enhancement reduces memory allocations in kube-apiserver when handling write requests.
Consistent **get** requests and retries after transaction conflicts can be served from the watch
cache instead of fetching objects directly from etcd. This means kube-apiserver can reuse objects
that are already decoded in memory, instead of fetching and decoding them again.
-->
此增强减少了 kube-apiserver 处理写请求时的内存分配。
一致的 **get** 请求以及事务冲突后的重试，可以从监视缓存（watch cache）得到满足，
而不必直接从 etcd 获取对象。这意味着 kube-apiserver 可以复用已在内存中解码的对象，
而无需再次获取和解码它们。

<!--
These changes help reduce the work kube-apiserver and etcd need to do when handling write traffic,
especially during traffic spikes or disruptions.

This work was done as part of [KEP #6404](https://www.kubernetes.dev/resources/keps/6404/), led by
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/).
-->
这些变化有助于减少 kube-apiserver 和 etcd 处理写入流量时所需做的工作，
在流量高峰或中断期间尤其明显。

此项工作是 [KEP #6404](https://www.kubernetes.dev/resources/keps/6404/) 的一部分，由
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/) 牵头完成。

<!--
## New features in Alpha

### Per-container ulimits configuration

Ulimits are inherited from the container runtime, which in turn inherits them from the host
operating system or systemd configuration, so users cannot configure them for individual containers.
-->
## Alpha 阶段的新特性 {#new-features-in-alpha}

### 按容器配置 ulimits {#per-container-ulimits-configuration}

ulimits 继承自容器运行时，而容器运行时又继承自主机操作系统或 systemd 配置，因此用户无法为单个容器配置它们。

<!--
Workloads with specific resource requirements often need finer control. For instance,
high-concurrency servers may require higher limits for open files or processes than the runtime
defaults. Without native support, users rely on workarounds that lack portability, security, and
scalability in multi-tenant clusters.
-->
有特定资源需求的工作负载往往需要更精细的控制。例如，
高并发服务器可能需要比运行时默认值更高的打开文件数或进程数限制。
在没有原生支持的情况下，用户只能依赖各种变通办法，
而这些办法在多租户集群中缺乏可移植性、安全性和可扩展性。

<!--
Kubernetes v1.38 adds a `ulimits` field to the Container SecurityContext, letting users set POSIX
resource limits (rlimits) such as `nofile` (open files), `nproc` (process count), and `memlock` per
container.
-->
Kubernetes v1.38 为容器 SecurityContext 新增了 `ulimits` 字段，
让用户能够按容器设置 POSIX 资源限制（rlimit），如 `nofile`（打开文件数）、`nproc`（进程数）和 `memlock`。

<!--
This work was done as part of [KEP #5758](https://www.kubernetes.dev/resources/keps/5758/) led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).
-->
此项工作是 [KEP #5758](https://www.kubernetes.dev/resources/keps/5758/) 的一部分，由
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) 牵头完成。

<!--
### API server authentication to admission webhooks

By default, kube-apiserver does not authenticate itself to admission webhooks, so any entity with
service network access can send requests to a webhook endpoint and impersonate kube-apiserver.
[CVE-2025-1974](https://nvd.nist.gov/vuln/detail/cve-2025-1974) in the ingress-nginx admission
controller demonstrated real-world consequences of this class of vulnerability. Existing options
such as client certificates or bearer tokens require manual credential management and an API server
restart to change.
-->
### API 服务器向准入 Webhook 进行身份认证 {#api-server-authentication-to-admission-webhooks}

默认情况下，kube-apiserver 不会向准入 Webhook 认证自己，因此任何拥有服务网络访问权限的实体
都可以向 Webhook 端点发送请求并冒充 kube-apiserver。ingress-nginx 准入控制器中的
[CVE-2025-1974](https://nvd.nist.gov/vuln/detail/cve-2025-1974) 展示了此类漏洞在现实中的后果。
诸如客户端证书或持有者令牌等现有选项需要手动管理凭证，并且更改时需要重启 API 服务器。

<!--
Kubernetes v1.38 lets kube-apiserver and aggregated API servers authenticate themselves to admission
webhooks, without requiring manual credential configuration. They present a short-lived service
account token bound to the webhook configuration, which webhooks can verify using a new token
verification library for client-go and controller-runtime. Existing kubeconfig-based webhook
authentication setups continue to work without modification.
-->
Kubernetes v1.38 让 kube-apiserver 和聚合 API 服务器能够向准入 Webhook 认证自己，无需手动配置凭证。
它们会出示一个绑定到该 Webhook 配置的短期服务账号令牌，
Webhook 可以使用面向 client-go 和 controller-runtime 的新令牌验证库来验证它。
现有的基于 kubeconfig 的 Webhook 认证配置继续可用，无需修改。

<!--
This work was done as part of [KEP #6060](https://www.kubernetes.dev/resources/keps/6060/) led by
[SIG Auth](https://www.kubernetes.dev/community/community-groups/sigs/auth/).
-->
此项工作是 [KEP #6060](https://www.kubernetes.dev/resources/keps/6060/) 的一部分，由
[SIG Auth](https://www.kubernetes.dev/community/community-groups/sigs/auth/) 牵头完成。

<!--
### Workload-aware scheduling for Deployments

Long-running inference services, such as multi-GPU model servers and disaggregated prefill/decode
pipelines, commonly run as Deployments and require all replicas to be placed atomically to avoid
wasting accelerator capacity on partially placed groups. Previously, the only native path to
gang-schedule a Deployment was to manually create a PodGroup and inject its name into the Pod
template. This approach is fragile: a Pod created before its referenced PodGroup exists hangs
silently in `Pending` with no event or error.
-->
### Deployment 的工作负载感知调度 {#workload-aware-scheduling-for-deployments}

长期运行的推理服务，例如多 GPU 模型服务器以及预填充/解码分离的流水线，通常以 Deployment 形式运行，
并要求所有副本原子性地放置，以避免在只放置了一部分的分组上浪费加速器容量。
此前，对 Deployment 进行 Gang 调度的唯一原生路径是手动创建一个 PodGroup，
并把它的名字注入 Pod 模板。这种做法很脆弱：
如果 Pod 在其引用的 PodGroup 存在之前就被创建，它会静默地停留在 `Pending` 状态，既无事件也无错误。

<!--
Kubernetes v1.38 integrates _workload-aware scheduling_ into Deployments through a user-facing
`spec.scheduling` field (gated behind `WorkloadWithDeployment`, which requires `GenericWorkload`),
allowing users to express scheduling intent such as gang scheduling, topology placement, disruption
handling, and DRA resource claims. The Deployment and ReplicaSet controllers now manage Workload and
PodGroup lifecycles automatically. In this alpha release, gang scheduling requires the `Recreate`
strategy (`RollingUpdate` with gang scheduling is rejected at admission).
-->
Kubernetes v1.38 通过面向用户的 `spec.scheduling` 字段，将**工作负载感知调度**集成到 Deployment 中
（该字段由 `WorkloadWithDeployment` 门控，后者需要 `GenericWorkload`），
允许用户表达 Gang 调度、拓扑放置、干扰处理和 DRA 资源申领等调度意图。
Deployment 和 ReplicaSet 控制器现在会自动管理 Workload 和 PodGroup 的生命周期。
在此 Alpha 版本中，Gang 调度要求使用 `Recreate` 策略
（与 Gang 调度配合使用的 `RollingUpdate` 会在准入阶段被拒绝）。

<!--
This work was done as part of [KEP #6276](https://www.kubernetes.dev/resources/keps/6276/), led by
[SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/).
-->
此项工作是 [KEP #6276](https://www.kubernetes.dev/resources/keps/6276/) 的一部分，由
[SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/) 牵头完成。

<!--
### Named rules for Job pod failure policies

Higher-level APIs such as [JobSet](https://jobset.sigs.k8s.io/) use Jobs as building blocks and need
to distinguish different types of Job failures. Before this change, different pod failure policy
rules targeting different failure modes all used the same generic `PodFailurePolicy` condition
reason, so users could not identify which rule caused a Job failure.
-->
### Job Pod 失效策略的具名规则 {#named-rules-for-job-pod-failure-policies}

[JobSet](https://jobset.sigs.k8s.io/) 等更高层的 API 以 Job 作为构建块，因此需要区分不同类型的 Job 失效。
在此变更之前，针对不同失效模式的不同 Pod 失效策略规则都使用同一个通用的 `PodFailurePolicy` 状况原因，
因此用户无法判断是哪条规则导致了 Job 失效。

<!--
Kubernetes v1.38 adds an optional `name` field to `PodFailurePolicyRule` in the Job API. When a rule
with `action: FailJob` matches a failed Pod, the Job controller includes the rule name in the Job
failure condition message. The `PodFailurePolicy` condition reason and the existing matching and
action semantics are preserved.

This work was done as part of [KEP #4443](https://www.kubernetes.dev/resources/keps/4443/) led by
[SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/).
-->
Kubernetes v1.38 为 Job API 中的 `PodFailurePolicyRule` 新增了可选的 `name` 字段。
当一条 `action: FailJob` 的规则匹配到失效的 Pod 时，Job 控制器会在 Job 失效状况的消息中包含该规则的名字。
`PodFailurePolicy` 状况原因以及现有的匹配与动作语义保持不变。

此项工作是 [KEP #4443](https://www.kubernetes.dev/resources/keps/4443/) 的一部分，由
[SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/) 牵头完成。

### EvictionRequest API

<!--
Evicting a Pod isn't always as simple as terminating it. Applications may be in the middle of
important work, such as data migration or cleanup, and tools like kubectl drain rely on
API-initiated eviction, which is application-agnostic.
-->
驱逐一个 Pod 并不总是像终止它那么简单。应用可能正在进行重要的工作，例如数据迁移或清理，
而 `kubectl drain` 这类工具依赖由 API 发起的驱逐，这种方式并不感知应用的状态。

<!--
Kubernetes v1.38 introduces new declarative APIs called EvictionRequest and Eviction behind the
`EvictionRequestAPI` feature gate, whose purpose is to coordinate the eviction of a Pod from a node.
They create a contract between the eviction requester, the Pod, and the responder.

Pods carry a new `.spec.evictionResponders` field, which allows multiple actors to take an action
before the Pod is terminated, such as migrating data or waiting for important computations to
complete. The responder with the highest priority is executed first.
-->
Kubernetes v1.38 引入了名为 EvictionRequest 和 Eviction 的新声明式 API，
位于 `EvictionRequestAPI` 特性门控之后，其目的是协调从节点上驱逐 Pod 的过程。
它们在驱逐请求方、Pod 和响应方之间建立了一种约定。

Pod 新增了 `.spec.evictionResponders` 字段，允许在 Pod 被终止之前由多个参与者执行动作，
例如迁移数据或等待重要计算完成。优先级最高的响应方会最先执行。

<!--
If there is no responder, or responders stop making progress, the eviction falls back to the
existing API-initiated eviction, taking PodDisruptionBudgets into consideration.

This work was done as part of [KEP #4563](https://www.kubernetes.dev/resources/keps/4563/) led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/).
-->
如果没有响应方，或者响应方停止推进，驱逐会回退到现有的由 API 发起的驱逐机制，
同时考虑 PodDisruptionBudget。

此项工作是 [KEP #4563](https://www.kubernetes.dev/resources/keps/4563/) 的一部分，由
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) 牵头完成。

<!--
## Other notable changes

### Stable: IP/CIDR validation improvements

Kubernetes has accepted any string that Go's `net.ParseIP` and `net.ParseCIDR` would parse,
including some that different parsers read differently. Go versions before 1.17 read
`012.000.001.002` as `12.0.1.2`, while libc-based code reads it as octal `10.0.1.2`. That gap is
behind [CVE-2021-29923](https://nvd.nist.gov/vuln/detail/cve-2021-29923). Stricter validation now
rejects IPv4 addresses with leading zeros, IPv4-mapped IPv6 addresses such as `::ffff:1.2.3.4`, and
ambiguous CIDRs such as `192.12.2.8/24` where a network address is expected.
-->
## 其他值得关注的变更 {#other-notable-changes}

### 稳定（GA）：IP/CIDR 验证改进 {#stable-ip-cidr-validation-improvements}

Kubernetes 一向接受 Go 的 `net.ParseIP` 和 `net.ParseCIDR` 能解析的任何字符串，
其中一些值在不同解析器下有不同的读法。1.17 之前的 Go 版本把 `012.000.001.002` 读作 `12.0.1.2`，
而基于 libc 的代码把它读作八进制的 `10.0.1.2`。这一差异正是
[CVE-2021-29923](https://nvd.nist.gov/vuln/detail/cve-2021-29923) 的根源。
更严格的验证现在会拒绝带前导零的 IPv4 地址、IPv4 映射的 IPv6 地址（如 `::ffff:1.2.3.4`），
以及在期望网络地址的位置出现的有歧义 CIDR（如 `192.12.2.8/24`）。

<!--
Introduced as Alpha in v1.33 and Beta in v1.36, it graduates to Stable in v1.38. The
`StrictIPCIDRValidation` feature gate has been on by default since Beta, and the API server has
warned about such values for several releases.
-->
该特性在 v1.33 作为 Alpha 引入，v1.36 进入 Beta，现于 v1.38 进阶至稳定阶段。
`StrictIPCIDRValidation` 特性门控自 Beta 起就已默认启用，API 服务器也已针对这类值发出警告有数个版本了。

<!--
Since this can reject values that used to be accepted, check before upgrading:
- Look for API server warnings saying a value "will be considered invalid in a future Kubernetes
  release".
- Search manifests, Helm charts and automation for leading-zero or `::ffff:` addresses, for example
  in `dnsConfig.nameservers`, `hostAliases`, `loadBalancerSourceRanges` and `clusterIPs`.
- Check templates that recreate Pods, such as DaemonSets, and third-party controllers that write
  IPs. A Pod whose template holds an invalid value can't be recreated.
-->
由于它可能拒绝过去会被接受的值，请在升级前检查：

- 查找 API 服务器发出的警告，其中提示某个值
  “will be considered invalid in a future Kubernetes release”。
- 在清单、Helm chart 和自动化脚本中搜索带前导零或 `::ffff:` 的地址，例如
  `dnsConfig.nameservers`、`hostAliases`、`loadBalancerSourceRanges` 和 `clusterIPs`。
- 检查用于重建 Pod 的模板（例如 DaemonSet）以及写入 IP 的第三方控制器。
  模板中包含无效值的 Pod 将无法被重建。

<!--
Existing objects keep working. Invalid values already stored can stay as long as an update doesn't
touch them, but new or changed values must be valid. Endpoints and EndpointSlices are stricter:
invalid addresses stay only if the whole `subsets` or `endpoints` list is unchanged. To fix a value,
write it in canonical form, such as `5.6.7.8` instead of `05.06.07.08`.
-->
现有对象继续可用。已存储的无效值只要之后的更新不触及它们就可以保留，但新增或修改的值必须有效。
Endpoints 和 EndpointSlice 更为严格：只有当整个 `subsets` 或 `endpoints` 列表都未变化时，无效地址才能保留。
修复某个值时，请写成规范形式，例如用 `5.6.7.8` 而不是 `05.06.07.08`。

<!--
This work was done as part of [KEP #4858](https://www.kubernetes.dev/resources/keps/4858/) led by
[SIG Network](https://www.kubernetes.dev/community/community-groups/sigs/network/).
-->
此项工作是 [KEP #4858](https://www.kubernetes.dev/resources/keps/4858/) 的一部分，由
[SIG Network](https://www.kubernetes.dev/community/community-groups/sigs/network/) 牵头完成。

<!--
### Beta: HTTP/2 cleartext (h2c) container probes

Kubernetes v1.38 graduates support for HTTP/2 cleartext (h2c) in container probes to Beta. This is
useful for applications that use HTTP/2 without TLS inside the cluster, such as gRPC-based services.
-->
### Beta：HTTP/2 明文（h2c）容器探针 {#beta-http-2-cleartext-h2c-container-probes}

Kubernetes v1.38 将容器探针中对 HTTP/2 明文（h2c）的支持进阶至 Beta。
这对于在集群内使用不带 TLS 的 HTTP/2 的应用很有用，例如基于 gRPC 的服务。

<!--
Before this feature, kubelet’s HTTP probes could only use HTTP/1.1 for cleartext requests. This
meant that applications had to run a separate HTTP/1.1 port for probes or use a TCP probe, which
only checks if the port is open.

With this enhancement, users can set `protocol: HTTP2` in their existing `httpGet` probe
configuration. The kubelet can then perform the probe over h2c, without requiring a separate port or
changes to how the application serves traffic.
-->
在此特性之前，kubelet 的 HTTP 探针只能以 HTTP/1.1 发送明文请求。
这意味着应用必须为探针额外运行一个 HTTP/1.1 端口，或者使用只检查端口是否打开的 TCP 探针。

借助此增强，用户可以在现有的 `httpGet` 探针配置中设置 `protocol: HTTP2`。
随后 kubelet 就能通过 h2c 执行探针，无需单独的端口，也无需改变应用提供流量的方式。

<!--
This work was done as part of [KEP #5999](https://www.kubernetes.dev/resources/keps/5999/), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) and
[SIG Network](https://www.kubernetes.dev/community/community-groups/sigs/network/).
-->
此项工作是 [KEP #5999](https://www.kubernetes.dev/resources/keps/5999/) 的一部分，由
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) 和
[SIG Network](https://www.kubernetes.dev/community/community-groups/sigs/network/) 牵头完成。

<!--
### Beta: Workload-aware preemption now uses the `GenericWorkload` feature gate

With _workload-aware preemption_, Kubernetes can preempt a whole PodGroup together instead of
treating each Pod individually. This is useful for workloads like AI training jobs, where Pods need
to run together. With Pod-based preemption, preempting a single Pod could leave the rest of the
workload running without making any progress.
-->
### Beta：工作负载感知抢占现在使用 `GenericWorkload` 特性门控 {#beta-workload-aware-preemption-now-uses-the-genericworkload-feature-gate}

借助**工作负载感知抢占**，Kubernetes 可以整体抢占一个 PodGroup，而不是逐个处理每个 Pod。
这对于 AI 训练任务等工作负载很有用，其中 Pod 需要一起运行。
采用基于 Pod 的抢占时，抢占单个 Pod 可能让工作负载的其余部分继续运行却无法取得任何进展。

<!--
Workload-aware preemption lets users set the priority of a PodGroup and define how it can be
disrupted. Then the scheduler can make room for higher-priority workloads while avoiding unnecessary
disruptions.
-->
工作负载感知抢占让用户可以设置 PodGroup 的优先级，并定义它如何被干扰。
这样调度器就能够为更高优先级的工作负载腾出空间，同时避免不必要的干扰。

<!--
In v1.38 the `PodGroupPreemptionPolicy` feature gate is merged into `GenericWorkload`, so both
capabilities are now managed under the same feature gate.

This work was done as part of [KEP #5710](https://www.kubernetes.dev/resources/keps/5710/), led by
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/).
-->
在 v1.38 中，`PodGroupPreemptionPolicy` 特性门控已并入 `GenericWorkload`，
因此这两项能力现在由同一个特性门控管理。

此项工作是 [KEP #5710](https://www.kubernetes.dev/resources/keps/5710/) 的一部分，由
[SIG Scheduling](https://www.kubernetes.dev/community/community-groups/sigs/scheduling/) 牵头完成。

<!--
### Alpha: Leader election recovery for controller managers

Kubernetes controller managers use Lease-based leader election to provide mutual exclusion. When
Lease renewal fails for longer than the configured `RenewDeadline`, the controller manager exits. As
a consequence, temporary kube-apiserver or etcd unavailability amplifies into larger interruptions,
forcing every controller to rebuild its caches and restart its reconciliation.
-->
### Alpha：控制器管理器的领导者选举恢复 {#alpha-leader-election-recovery-for-controller-managers}

Kubernetes 控制器管理器使用基于 Lease 的领导者选举来提供互斥。
当 Lease 续约失败的时长超过配置的 `RenewDeadline` 时，控制器管理器会退出。
其后果是，kube-apiserver 或 etcd 的临时不可用会被放大成更大范围的中断，
迫使每个控制器重建缓存并重启其调谐。

<!--
Kubernetes v1.38 introduces an opt-in recovery mode, behind the `LeaderElectionRecovery` feature
gate, built around a write gate that is only open when the controller manager is the leader. The
write gate is a transport wrapper that the controller manager applies to the clients its controllers
use. While the gate is closed, only safe HTTP methods (GET, HEAD, OPTIONS, TRACE) pass, every other
request is rejected, and any in-flight write requests are cancelled. Losing the lease no longer
forces the process to exit. Instead, the election loop keeps running with the same identity, and if
a later renewal succeeds, the controller manager reopens the gate. The controllers never stopped, so
reconciliation simply resumes with the existing caches.
-->
Kubernetes v1.38 引入了一种选择启用的恢复模式，位于 `LeaderElectionRecovery` 特性门控之后，
其核心是一个只有在控制器管理器是领导者时才打开的写入门控（write gate）。写入门控是一个传输层包装器，
控制器管理器会将其应用到旗下控制器所使用的客户端上。当门控关闭时，
只有安全的 HTTP 方法（GET、HEAD、OPTIONS、TRACE）可以通过，其余请求一律被拒绝，
正在进行的写请求会被取消。失去租约不再导致进程退出。
选举循环会以同一身份继续运行；如果之后的续约成功，控制器管理器会重新打开门控。
控制器从未停止，因此调谐可以直接在既有缓存的基础上继续。

<!--
This work was done as part of [KEP #6361](https://www.kubernetes.dev/resources/keps/6361/) led by
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/).
-->
此项工作是 [KEP #6361](https://www.kubernetes.dev/resources/keps/6361/) 的一部分，由
[SIG API Machinery](https://www.kubernetes.dev/community/community-groups/sigs/api-machinery/) 牵头完成。

<!--
### Choose the key algorithm for kubelet certificates

The kubelet configuration file has two new fields, `clientCertificateKeyAlgorithm` and
`serverCertificateKeyAlgorithm`, that set the key algorithm for the kubelet's client and serving
certificates. You can choose ECDSA P-256 or P-384, RSA, or the post-quantum ML-DSA algorithms. The
default stays ECDSA P-256. The fields only take effect when `rotateCertificates` and
`serverTLSBootstrap` are enabled, respectively.
-->
### 为 kubelet 证书选择密钥算法 {#choose-the-key-algorithm-for-kubelet-certificates}

kubelet 配置文件新增了两个字段：`clientCertificateKeyAlgorithm` 和 `serverCertificateKeyAlgorithm`，
用于设置 kubelet 的客户端证书和服务证书的密钥算法。
你可以选择 ECDSA P-256 或 P-384、RSA，或后量子的 ML-DSA 算法。默认仍然是 ECDSA P-256。
这两个字段分别只有在启用 `rotateCertificates` 和 `serverTLSBootstrap` 时才生效。

<!--
A [December 2026 NSA advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
lists elliptic curves other than P-384 and P-521 among the cryptography to replace, so consider
setting both fields to `ECDSA-P384`. ML-DSA needs the API server's `CertificateSigningRequestMLDSA`
feature gate, which is on by default in v1.38, as well as TLS 1.3 and clients that support it.
Before you switch, check that any external signer, CSR approver, or proxy in front of the API server
accepts the new key type.
-->
[2026 年 12 月的 NSA 公告](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)将
P-384 和 P-521 之外的椭圆曲线列入需要替换的密码学算法，因此不妨把这两个字段都设为 `ECDSA-P384`。
ML-DSA 需要 API 服务器的 `CertificateSigningRequestMLDSA` 特性门控（在 v1.38 中默认启用），
还需要 TLS 1.3 以及支持它的客户端。切换之前，
请检查 API 服务器前置的任何外部签名者、CSR 审批者或代理是否接受新的密钥类型。

<!--
This work was done as part of
[kubernetes/kubernetes#142046](https://github.com/kubernetes/kubernetes/pull/142046), led by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) and
[SIG Auth](https://www.kubernetes.dev/community/community-groups/sigs/auth/).
-->
此项工作是
[kubernetes/kubernetes#142046](https://github.com/kubernetes/kubernetes/pull/142046) 的一部分，由
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/) 和
[SIG Auth](https://www.kubernetes.dev/community/community-groups/sigs/auth/) 牵头完成。

<!--
## Graduations, deprecations, and removals in v1.38

### Graduations to Stable

This lists all the features that graduated to Stable (also known as general availability). For a
full list of updates including new features and graduations from Alpha to Beta, see the
[release notes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md).
-->
## v1.38 中的进阶、弃用和移除 {#graduations-deprecations-and-removals-in-v1-38}

### 进阶至稳定阶段 {#graduations-to-stable}

以下列出了所有进阶至稳定阶段（也称为正式发布）的特性。
有关包括新特性和从 Alpha 进阶至 Beta 在内的更新完整列表，
参阅[发布说明](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md)。

<!--
This release includes a total of 12 enhancements promoted to Stable:
-->
此版本共有 12 项增强特性进阶至稳定阶段：

<!--
- [Allow informers for getting a stream of data instead of chunking](https://www.kubernetes.dev/resources/keps/3157/)
- [Introduce kuberc](https://www.kubernetes.dev/resources/keps/3104/)
- [In-Place Pod-Level Resources Resize](https://www.kubernetes.dev/resources/keps/5419/)
- [IP/CIDR Validation Improvements](https://www.kubernetes.dev/resources/keps/4858/)
- [Explicitly Indicating Future Conformance Tests](https://www.kubernetes.dev/resources/keps/5922/)
- [Migrate kubernetes-mixin from kubernetes-monitoring to kubernetes-sigs organization](https://www.kubernetes.dev/resources/keps/5905/)
- [DRA Consumable Capacity](https://www.kubernetes.dev/resources/keps/5075/)
- [Pod Level Resource Specifications](https://www.kubernetes.dev/resources/keps/2837/)
- [Transition from SPDY to WebSockets](https://www.kubernetes.dev/resources/keps/4006/)
- [DRA Device Binding Conditions](https://www.kubernetes.dev/resources/keps/5007/)
- [Publishing ktesting](https://www.kubernetes.dev/resources/keps/6356/)
- [DRA Partitionable Devices](https://www.kubernetes.dev/resources/keps/4815/)
-->
- [允许 informer 获取数据流而不是分块读取](https://www.kubernetes.dev/resources/keps/3157/)
- [引入 kuberc](https://www.kubernetes.dev/resources/keps/3104/)
- [就地调整 Pod 级别资源](https://www.kubernetes.dev/resources/keps/5419/)
- [IP/CIDR 验证改进](https://www.kubernetes.dev/resources/keps/4858/)
- [显式标识未来的一致性测试](https://www.kubernetes.dev/resources/keps/5922/)
- [将 kubernetes-mixin 从 kubernetes-monitoring 组织迁移到 kubernetes-sigs 组织](https://www.kubernetes.dev/resources/keps/5905/)
- [DRA 可消耗容量](https://www.kubernetes.dev/resources/keps/5075/)
- [Pod 级别资源规约](https://www.kubernetes.dev/resources/keps/2837/)
- [从 SPDY 过渡到 WebSocket](https://www.kubernetes.dev/resources/keps/4006/)
- [DRA 设备绑定条件](https://www.kubernetes.dev/resources/keps/5007/)
- [发布 ktesting](https://www.kubernetes.dev/resources/keps/6356/)
- [DRA 可分区设备](https://www.kubernetes.dev/resources/keps/4815/)

<!--
## Deprecations, removals and community updates

As Kubernetes develops and matures, features may be deprecated, removed, or replaced with better
ones for the project's overall health.

See the Kubernetes [deprecation and removal policy](/docs/reference/using-api/deprecation-policy/)
for more details on this process.
-->
## 弃用、移除和社区动态 {#deprecations-removals-and-community-updates}

随着 Kubernetes 不断发展和成熟，为了项目的整体健康，某些特性可能会被弃用、移除或由更好的特性替代。

有关此过程的更多详细信息，参阅 Kubernetes
[弃用和移除政策](/zh-cn/docs/reference/using-api/deprecation-policy/)。

<!--
Many of these deprecations and removals were announced in the
[Kubernetes v1.38 Sneak Peek](/blog/2026/11/23/kubernetes-v1-38-sneak-peek/) blog post.
-->
其中许多弃用和移除已在
[Kubernetes v1.38 抢先看](/zh-cn/blog/2026/11/23/kubernetes-v1-38-sneak-peek/)博客文章中公布。

<!--
### `kubectl`: WebSocket opt-out environment variables removed

`kubectl` has used WebSockets instead of SPDY by default for `exec`, `attach` and `cp` since v1.30,
and for `port-forward` since v1.31. If you needed to, you could switch that off with the
`KUBECTL_REMOTE_COMMAND_WEBSOCKETS` and `KUBECTL_PORT_FORWARD_WEBSOCKETS` environment variables. Now
that the move to WebSockets is Stable in v1.38, both variables are gone. `kubectl` always tries
WebSockets first and only falls back to SPDY when it has to.
-->
### `kubectl`：WebSocket 退出环境变量被移除 {#kubectl-websocket-opt-out-environment-variables-removed}

`kubectl` 自 v1.30 起对 `exec`、`attach` 和 `cp`、自 v1.31 起对 `port-forward`
默认使用 WebSocket 而非 SPDY。如果你有需要，此前可以用 `KUBECTL_REMOTE_COMMAND_WEBSOCKETS`
和 `KUBECTL_PORT_FORWARD_WEBSOCKETS` 环境变量把它关掉。
既然向 WebSocket 的迁移在 v1.38 中已稳定，这两个变量也就不复存在。
`kubectl` 总是先尝试 WebSocket，只在不得不回退时使用 SPDY。

<!--
If your scripts or CI pipelines still set either variable, you can safely delete them. They don't do
anything anymore.

To learn more, refer to [KEP #4006](https://www.kubernetes.dev/resources/keps/4006/).
-->
如果你的脚本或 CI 流水线仍在设置其中任一变量，可以直接删掉。它们已经不再起任何作用。

要了解更多，参阅 [KEP #4006](https://www.kubernetes.dev/resources/keps/4006/)。

<!--
### `kubectl`: `name` removed from kuberc credential plugin allowlist entries

`kuberc` is Stable in v1.38, and it comes with a new `kubectl.config.k8s.io/v1` API. In that API, a
credential plugin allowlist entry only takes `command`. The old `name` alias (deprecated since
v1.36) didn't make the cut. If any of your allowlist entries still use `name`, switch them to
`command`.
-->
### `kubectl`：kuberc 凭证插件允许列表条目中移除 `name` 字段 {#kubectl-name-removed-from-kuberc-credential-plugin-allowlist-entries}

`kuberc` 在 v1.38 中已稳定，并带来了新的 `kubectl.config.k8s.io/v1` API。
在该 API 中，凭证插件允许列表条目只接受 `command`。旧的 `name` 别名（自 v1.36 起弃用）未被保留。
如果你的允许列表条目中仍在使用 `name`，请改为 `command`。

<!--
To learn more, read [kubectl user preferences (kuberc)](/docs/reference/kubectl/kuberc/) or refer to
[KEP #3104](https://www.kubernetes.dev/resources/keps/3104/).
-->
要了解更多，请阅读 [kubectl 用户偏好设置（kuberc）](/zh-cn/docs/reference/kubectl/kuberc/)，或参阅
[KEP #3104](https://www.kubernetes.dev/resources/keps/3104/)。

<!--
### `kubectl` stops using the `/openapi/v2` schema

`kubectl` no longer downloads the deprecated `/openapi/v2` document. `kubectl apply`, `create`,
`replace` and `diff` use `/openapi/v3` and server-side validation instead, and `kubectl explain` no
longer falls back to v2 when v3 isn't available. The `kubectl explain --output=plaintext-openapiv2`
option is now deprecated and will be removed in a future release, so if you use it, now is a good
time to switch to the default output.
-->
### `kubectl` 不再使用 `/openapi/v2` 模式 {#kubectl-stops-using-the-openapi-v2-schema}

`kubectl` 不再下载已弃用的 `/openapi/v2` 文档。`kubectl apply`、`create`、
`replace` 和 `diff` 改用 `/openapi/v3` 以及服务端验证，`kubectl explain` 在 v3 不可用时
也不再回退到 v2。`kubectl explain --output=plaintext-openapiv2` 选项现已弃用，
并将在未来的版本中移除；如果你在使用它，现在是切换到默认输出的好时机。

<!--
See [kubernetes/kubernetes#143396](https://github.com/kubernetes/kubernetes/pull/143396) and
[kubernetes/kubernetes#143328](https://github.com/kubernetes/kubernetes/pull/143328) for details.
-->
详情参阅 [kubernetes/kubernetes#143396](https://github.com/kubernetes/kubernetes/pull/143396) 和
[kubernetes/kubernetes#143328](https://github.com/kubernetes/kubernetes/pull/143328)。

<!--
### Removal of the `metrics.k8s.io/v1alpha1` and `apidiscovery.k8s.io/v2beta1` APIs

Two old API versions are gone in v1.38. The `metrics.k8s.io/v1alpha1` API was deprecated and unused,
so it's been removed. If anything still calls it, move it to `metrics.k8s.io/v1`, which went Stable
in v1.37. The `apidiscovery.k8s.io/v2beta1` aggregated discovery types (and the
`AggregatedDiscoveryRemoveBetaType` feature gate) have also been removed. Clients should use
`apidiscovery.k8s.io/v2`.
-->
### 移除 `metrics.k8s.io/v1alpha1` 和 `apidiscovery.k8s.io/v2beta1` API {#removal-of-the-metrics-k8s-io-v1alpha1-and-apidiscovery-k8s-io-v2beta1-apis}

v1.38 移除了两个旧的 API 版本。`metrics.k8s.io/v1alpha1` API 已被弃用且无人使用，因此被移除。
如果仍有调用方，请迁移到 `metrics.k8s.io/v1`，后者在 v1.37 中已进阶至稳定阶段。
`apidiscovery.k8s.io/v2beta1` 聚合发现类型（以及 `AggregatedDiscoveryRemoveBetaType` 特性门控）
也已被移除。客户端应使用 `apidiscovery.k8s.io/v2`。

<!--
See [kubernetes/kubernetes#140862](https://github.com/kubernetes/kubernetes/pull/140862) and
[kubernetes/kubernetes#141208](https://github.com/kubernetes/kubernetes/pull/141208) for details.
-->
详情参阅 [kubernetes/kubernetes#140862](https://github.com/kubernetes/kubernetes/pull/140862) 和
[kubernetes/kubernetes#141208](https://github.com/kubernetes/kubernetes/pull/141208)。

<!--
### Pod-level resources: swap behavior changes on `LimitedSwap` nodes {#pod-level-resources-swap}

This one is easy to miss. On Linux nodes running cgroup v2 with `swapBehavior: LimitedSwap`, the
kubelet now works out swap limits for Pods that use pod-level resources from the Pod's pod-level
memory settings. In practice, that means a Pod whose pod-level memory request equals its memory
limit gets no swap at all, for the Pod or any of its containers, even if a container sets a memory
request lower than its limit. If you have workloads that rely on swap, check them before you
upgrade.
-->
### Pod 级别资源：`LimitedSwap` 节点上的交换行为发生变化 {#pod-level-resources-swap}

这一条很容易被忽略。在运行 cgroup v2 且 `swapBehavior: LimitedSwap` 的 Linux 节点上，
kubelet 现在会根据 Pod 的 Pod 级别内存设置，为使用 Pod 级别资源的 Pod 计算交换内存限制。
实际上，这意味着 Pod 级别内存请求等于其内存限制的 Pod 完全得不到交换内存，
无论对该 Pod 还是对其中的任何容器都是如此，即使某个容器把内存请求设置得低于其限制。
如果你有依赖交换内存的工作负载，请在升级前检查它们。

<!--
To learn more, refer to [KEP #2837](https://www.kubernetes.dev/resources/keps/2837/).
-->
要了解更多，参阅 [KEP #2837](https://www.kubernetes.dev/resources/keps/2837/)。

<!--
### Feature gates removed for long-stable features

A batch of feature gates for features that have been Stable and locked on for several releases were
removed in v1.38, including `DynamicResourceAllocation`, `NodeSwap`,
`SeparateTaintEvictionController`, `PodSchedulingReadiness`, `MatchLabelKeysInPodAffinity`,
`RelaxedEnvironmentVariableValidation`, `CustomResourceFieldSelectors`, `CRDValidationRatcheting`,
`ExecProbeTimeout`, `SystemdWatchdog`, `KubeletTracing` and `SupplementalGroupsPolicy`. The features
themselves aren't going anywhere. Only the switches are gone. If you still set any of these in
`--feature-gates` or a component config file, take them out before you upgrade. The full list is in
the
[release notes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md).
-->
### 移除长期稳定特性的特性门控 {#feature-gates-removed-for-long-stable-features}

一批已稳定并锁定启用若干版本的特性的特性门控在 v1.38 中被移除，包括 `DynamicResourceAllocation`、`NodeSwap`、
`SeparateTaintEvictionController`、`PodSchedulingReadiness`、`MatchLabelKeysInPodAffinity`、
`RelaxedEnvironmentVariableValidation`、`CustomResourceFieldSelectors`、`CRDValidationRatcheting`、
`ExecProbeTimeout`、`SystemdWatchdog`、`KubeletTracing` 和 `SupplementalGroupsPolicy`。
这些特性本身不会被移除，只是开关不在了。如果你仍在 `--feature-gates` 或组件配置文件中设置了其中任意一项，
请在升级前去掉。完整列表见[发布说明](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md)。

<!--
### Release notes
Check out the full details of the Kubernetes v1.38 release in our
[release notes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md).
-->
### 发布说明 {#release-notes}

在我们的[发布说明](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md)中查看
Kubernetes v1.38 版本的完整细节。

<!--
### Availability

Kubernetes v1.38 is available for download on
[GitHub](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0) or on the
[Kubernetes download page](/releases/download/).
-->
### 获取 Kubernetes v1.38 {#availability}

Kubernetes v1.38 可在
[GitHub](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0) 或
[Kubernetes 下载页面](/zh-cn/releases/download/)下载。

<!--
To get started with Kubernetes, check out these [interactive tutorials](/docs/tutorials/) or run
local Kubernetes clusters using [minikube](https://minikube.sigs.k8s.io/).
-->
要开始使用 Kubernetes，请查阅[这些交互式教程](/zh-cn/docs/tutorials/)，
或者使用 [minikube](https://minikube.sigs.k8s.io/) 运行本地 Kubernetes 集群。

<!--
You can also easily install v1.38 using [kubeadm](/docs/setup/independent/create-cluster-kubeadm/).
-->
你还可以使用 [kubeadm](/zh-cn/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
轻松安装 v1.38。

<!--
### Release team

Kubernetes is only possible with the support, commitment, and hard work of its community. Each
release team is made up of dedicated community volunteers who work together to build the many pieces
that make up the Kubernetes releases you rely on.

This requires the specialized skills of people from all corners of our community, from the code
itself to its documentation and project management.
-->
### 发布团队 {#release-team}

没有社区的支持、投入和辛勤工作，就不可能有 Kubernetes。
每个发布团队都由尽心尽力的社区志愿者组成，
他们协同构建你所依赖的 Kubernetes 版本中的众多组成部分。

从代码本身到文档和项目管理，这项工作需要社区各个角落贡献者的专业技能。

<!--
We would like to thank the entire
[release team](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/release-team.md)
for the hours spent hard at work to deliver the Kubernetes v1.38 release to our community.

The Release Team's membership ranges from first-time shadows to returning team leads with experience
forged over several release cycles.
-->
我们要感谢整个[发布团队](https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/release-team.md)，
感谢大家投入大量时间和辛勤工作，将 Kubernetes v1.38 版本交付给社区。

发布团队成员既有首次担任影子角色的新人，
也有在多个发布周期中积累了丰富经验、再次回归的团队负责人。

<!--
A very special thanks goes out to our release lead,
[Sreeram Venkitesh](https://github.com/sreeram-venkitesh), for supporting us through a successful
release cycle, advocating for us, making sure that we could all contribute in the best way possible,
and challenging us to improve the release process.
-->
我们要特别感谢发布负责人
[Sreeram Venkitesh](https://github.com/sreeram-venkitesh)，感谢他支持我们顺利完成整个发布周期，
为我们发声，确保每个人都能以最佳方式作出贡献，并推动我们持续改进发布流程。

<!--
### Project velocity

The CNCF K8s
[DevStats](https://k8s.devstats.cncf.io/d/11/companies-contributing-in-repository-groups?orgId=1&var-period=m&var-repogroup_name=All)
project aggregates a number of interesting data points related to the velocity of Kubernetes and
various sub-projects.
-->
### 项目活跃度 {#project-velocity}

CNCF K8s
[DevStats](https://k8s.devstats.cncf.io/d/11/companies-contributing-in-repository-groups?orgId=1&var-period=m&var-repogroup_name=All)
项目汇总了与 Kubernetes 及各子项目发展速度有关的许多有趣数据统计。

<!--
This includes everything from individual contributions to the number of companies that are
contributing and is an illustration of the depth and breadth of effort that goes into evolving this
ecosystem.

In the v1.38 release cycle, which ran for 15 weeks from August 31st, 2026, to December 16th, 2026,
contributions to Kubernetes reached a maximum of 328 different companies and 2762 individuals.
-->
这些数据涵盖从个人贡献到参与贡献的公司数量等各个方面，
体现了推动该生态演进所投入努力的深度与广度。

v1.38 发布周期从 2026 年 8 月 31 日到 2026 年 12 月 16 日，共计 15 周；
在此期间，为 Kubernetes 作出贡献的公司和个人数量峰值分别为 328 家和 2762 名。

<!--
Source for this data:

- [Companies contributing to Kubernetes](https://k8s.devstats.cncf.io/d/11/companies-contributing-in-repository-groups?orgId=1&from=1788114600000&to=1797359400000&var-period=m&var-repogroup_name=Kubernetes&var-repo_name=kubernetes%2Fkubernetes)
- [Overall ecosystem contributions](https://k8s.devstats.cncf.io/d/11/companies-contributing-in-repository-groups?orgId=1&from=1788114600000&to=1797359400000&var-period=m&var-repogroup_name=All&var-repo_name=kubernetes%2Fkubernetes)
-->
数据来源：

- [为 Kubernetes 作出贡献的公司](https://k8s.devstats.cncf.io/d/11/companies-contributing-in-repository-groups?orgId=1&from=1788114600000&to=1797359400000&var-period=m&var-repogroup_name=Kubernetes&var-repo_name=kubernetes%2Fkubernetes)
- [整个生态系统的贡献](https://k8s.devstats.cncf.io/d/11/companies-contributing-in-repository-groups?orgId=1&from=1788114600000&to=1797359400000&var-period=m&var-repogroup_name=All&var-repo_name=kubernetes%2Fkubernetes)

<!--
By contribution we mean when someone makes a commit, code review, comment, creates an issue or PR,
reviews a PR (including blogs and documentation), or comments on issues and PRs.

If you are interested in contributing, see our
[getting started](https://www.kubernetes.dev/docs/guide/#getting-started) page.
-->
这里所说的贡献包括提交 Commit、进行代码评审、发表评论、创建 Issue 或 PR、
评审 PR（包括博客和文档），以及在 Issue 和 PR 上发表评论。

如果你有兴趣参与贡献，请查看我们的[入门](https://www.kubernetes.dev/docs/guide/#getting-started)页面。

<!--
### Event updates

Explore the upcoming KubeCons worldwide:
-->
### 活动动态 {#event-updates}

了解即将在世界各地举办的 KubeCon：

<!--
- [KubeCon + CloudNativeCon Europe](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/):
  March 15–18, 2027, in Barcelona, Spain
- [KubeCon + CloudNativeCon China](https://www.lfopensource.cn/open-nexus-china/): May 12–13, 2027,
  in Shanghai, China
- [KubeCon + CloudNativeCon Japan](https://events.linuxfoundation.org/kubecon-cloudnativecon-japan/):
  August 25–26, 2027, in Yokohama, Japan
- [KubeCon + CloudNativeCon India](https://events.linuxfoundation.org/kubecon-cloudnativecon-india/):
  September 9–10, 2027, in Bengaluru, India
- [KubeCon + CloudNativeCon North America](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/):
  November 8–11, 2027, in New Orleans, United States
-->
- [KubeCon + CloudNativeCon 欧洲站](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/)：
  2027 年 3 月 15 日至 18 日，西班牙巴塞罗那
- [KubeCon + CloudNativeCon 中国站](https://www.lfopensource.cn/open-nexus-china/)：
  2027 年 5 月 12 日至 13 日，中国上海
- [KubeCon + CloudNativeCon 日本站](https://events.linuxfoundation.org/kubecon-cloudnativecon-japan/)：
  2027 年 8 月 25 日至 26 日，日本横滨
- [KubeCon + CloudNativeCon 印度站](https://events.linuxfoundation.org/kubecon-cloudnativecon-india/)：
  2027 年 9 月 9 日至 10 日，印度班加罗尔
- [KubeCon + CloudNativeCon 北美站](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/)：
  2027 年 11 月 8 日至 11 日，美国新奥尔良

<!--
Explore the upcoming Kubernetes Community Days (KCDs) taking place in the first half of 2027:

#### January 2027

- [KCD Panama](https://community2.cncf.io/events/details/cncf-kcd-panama-presents-kcd-panama/):
  January 22, 2027, in Panama City, Panama
-->
了解 2027 年上半年举办的 Kubernetes Community Days（KCD）：

#### 2027 年 1 月 {#january-2027}

- [KCD 巴拿马站](https://community2.cncf.io/events/details/cncf-kcd-panama-presents-kcd-panama/)：
  2027 年 1 月 22 日，巴拿马巴拿马城

<!--
#### February 2027

- [KCD Florida – Miami](https://community2.cncf.io/events/details/cncf-kcd-florida-presents-kcd-florida-2026-miami/):
  February 19, 2027, in Miami, United States
-->
#### 2027 年 2 月 {#february-2027}

- [KCD 佛罗里达 – 迈阿密站](https://community2.cncf.io/events/details/cncf-kcd-florida-presents-kcd-florida-2026-miami/)：
  2027 年 2 月 19 日，美国迈阿密

<!--
#### March 2027

- [KCD Beijing](https://ocgroups.dev/cncf/group/kcd-beijing/event/emqx6ph): March 20, 2027, in
  Beijing, China
- [KCD Bangkok](https://sessionize.com/kcd-bangkok-2027/): March 25, 2027, in Bangkok, Thailand
-->
#### 2027 年 3 月 {#march-2027}

- [KCD 北京站](https://ocgroups.dev/cncf/group/kcd-beijing/event/emqx6ph)：2027 年 3 月 20 日，
  中国北京
- [KCD 曼谷站](https://sessionize.com/kcd-bangkok-2027/)：2027 年 3 月 25 日，泰国曼谷

<!--
#### April 2027

- [KCD Washington DC](https://community2.cncf.io/events/details/cncf-kcd-washington-dc-presents-kcd-washington-dc-1/):
  April 13, 2027, in Washington, DC, United States
- [KCD Cairo](https://kcdcairo.com): April 16, 2027, in Cairo, Egypt
-->
#### 2027 年 4 月 {#april-2027}

- [KCD 华盛顿特区站](https://community2.cncf.io/events/details/cncf-kcd-washington-dc-presents-kcd-washington-dc-1/)：
  2027 年 4 月 13 日，美国华盛顿特区
- [KCD 开罗站](https://kcdcairo.com)：2027 年 4 月 16 日，埃及开罗

<!--
You can find the latest event details at the [CNCF Events Page](https://www.cncf.io/events/).
-->
你可以在 [CNCF 活动页面](https://www.cncf.io/events/)找到最新的活动详情。

<!--
### Upcoming release webinar

Join members of the Kubernetes v1.38 Release Team on Wednesday, January 13th, 2027 at [TIME TBD]
(UTC) to learn about the release highlights of this release. For more information and registration,
visit the event page on the CNCF Online Programs site [LINK TBD].
-->
### 即将举办的版本发布网络研讨会 {#upcoming-release-webinar}

欢迎于 2027 年 1 月 13 日星期三 [TIME TBD]（UTC）参加 Kubernetes v1.38 发布团队主持的活动，
了解此版本的亮点。有关更多信息和报名方式，请访问 CNCF 在线项目网站上的活动页面 [LINK TBD]。

<!--
## Get involved

The simplest way to get involved with Kubernetes is by joining one of the many
[Special Interest Groups](https://kubernetes.dev/community/community-groups/sigs/) (SIGs) that align
with your interests.
-->
## 参与进来 {#get-involved}

参与 Kubernetes 最简单的方式，是加入与你兴趣相符的众多
[特别兴趣小组](https://kubernetes.dev/community/community-groups/sigs/)（SIG）之一。

<!--
If you don't know where to start, join our monthly
[New Contributor Orientations](https://www.kubernetes.dev/docs/orientation/) where we teach the
community how the project is structured, and we'll guide you on how to make your first contribution
to the project.
-->
如果你不知道从何开始，请参加我们每月举办的
[新贡献者入门活动](https://www.kubernetes.dev/docs/orientation/)；
我们会向社区介绍项目的组织结构，并指导你完成对项目的首次贡献。

<!--
- Read more on how to become a [Kubernetes Contributor](https://www.kubernetes.dev/docs/guide/)
- Read more about what’s happening with Kubernetes on our [blog](https://kubernetes.io/blog/)
- Join us on [Slack](https://slack.k8s.io/)
- Follow us on [X](https://x.com/kubernetesio)
- Follow us on [LinkedIn](https://www.linkedin.com/company/kubernetes/)
- Follow us on [Bluesky](https://bsky.app/profile/kubernetes.io) for the latest updates
- Join the community discussion on [Discuss](https://discuss.kubernetes.io/)
- Post questions (or answer questions) on
  [Stack Overflow](https://stackoverflow.com/questions/tagged/kubernetes)
- Share your [Kubernetes End User Story](https://www.cncf.io/case-studies/)
- Learn more about the
  [Kubernetes Release Team](https://github.com/kubernetes/sig-release/tree/master/release-team)
-->
- 进一步了解如何成为 [Kubernetes 贡献者](https://www.kubernetes.dev/docs/guide/)
- 在我们的[博客](https://kubernetes.io/blog/)中进一步了解 Kubernetes 动态
- 在 [Slack](https://slack.k8s.io/) 上加入我们
- 在 [X](https://x.com/kubernetesio) 上关注我们
- 在 [LinkedIn](https://www.linkedin.com/company/kubernetes/) 上关注我们
- 在 [Bluesky](https://bsky.app/profile/kubernetes.io) 上关注我们，获取最新动态
- 在 [Discuss](https://discuss.kubernetes.io/) 上参与社区讨论
- 在 [Stack Overflow](https://stackoverflow.com/questions/tagged/kubernetes) 上提问（或回答问题）
- 分享你的 [Kubernetes 最终用户案例](https://www.cncf.io/case-studies/)
- 进一步了解 [Kubernetes 发布团队](https://github.com/kubernetes/sig-release/tree/master/release-team)
