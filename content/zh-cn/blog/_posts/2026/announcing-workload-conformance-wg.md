---
layout: blog
title: "宣布成立工作负载一致性工作组"
date: 2026-10-27T04:30:00+00:00
slug: announcing-workload-conformance-wg
canonicalUrl: https://www.kubernetes.dev/blog/2026/10/27/announcing-workload-conformance-wg/
author: >
  [Nabarun Pal](https://github.com/palnabarun) (Broadcom) 代表工作负载一致性工作组
translator: >
  [Xin Li](https://github.com/my-git9) (DaoCloud)
---
<!--
layout: blog
title: "Announcing the Workload Conformance Working Group"
date: 2026-10-27T04:30:00+00:00
slug: announcing-workload-conformance-wg
canonicalUrl: https://www.kubernetes.dev/blog/2026/10/27/announcing-workload-conformance-wg/
author: >
  [Nabarun Pal](https://github.com/palnabarun) (Broadcom) on behalf of WG Workload Conformance
-->

<!--
We are excited to announce that the Kubernetes community now has a [Workload Conformance Working Group](https://www.kubernetes.dev/community/community-groups/wg/workload-conformance/).
The working group is writing a shared standard for how [workloads](/docs/concepts/workloads/) behave at runtime on Kubernetes.
To get it right, we need input from the people who build those workloads and from the people who run the clusters they're deployed on.
-->
我们很高兴地宣布，Kubernetes
社区现已成立[工作负载一致性工作组](https://www.kubernetes.dev/community/community-groups/wg/workload-conformance/)
（Workload Conformance Working Group）。
该工作组正在编写一项共享标准，用于规范[工作负载](/zh-cn/docs/concepts/workloads/)在 Kubernetes 上的运行时行为。
要把这项工作做好，我们需要听取构建这些工作负载的人员，以及运行其部署所在集群的人员的意见。

<!--
## Why workloads need a shared standard

[Certified Kubernetes](https://www.cncf.io/training/certification/software-conformance/) tests the cluster, and [Kubernetes AI Conformance](https://github.com/cncf/k8s-ai-conformance) tests whether a cluster can run AI and ML workloads.
Nothing comparable exists for the workloads themselves, so cluster operators still check each application by hand before routine maintenance or a Kubernetes upgrade.
-->
## 为什么工作负载需要共享标准 {#why-workloads-need-a-shared-standard}

[Kubernetes 认证（Certified Kubernetes）](https://www.cncf.io/training/certification/software-conformance/)用于测试集群，
[Kubernetes AI 一致性（Kubernetes AI Conformance）](https://github.com/cncf/k8s-ai-conformance)用于测试集群能否运行
AI 和机器学习（ML）工作负载。但针对工作负载本身，尚无类似的测试机制，
因此集群运维人员在例行维护或 Kubernetes 升级之前，仍需手动检查每个应用。

<!--
The problems they find are familiar. A routine [node drain](/docs/tasks/administer-cluster/safely-drain-node/) is often how you discover that an application can't tolerate disruption.
An upgrade can break an application that still depends on a [removed API version](/docs/reference/using-api/deprecation-guide/).
Others show up in day-to-day operation: workloads that ask for privileges they don't need, or reserve resources they never use.
-->
他们发现的问题并不陌生。你往往是在例行的[节点腾空](/zh-cn/docs/tasks/administer-cluster/safely-drain-node/)过程中，
才发现应用无法容忍干扰。
升级可能导致仍依赖[已移除的 API 版本](/zh-cn/docs/reference/using-api/deprecation-guide/)的应用出现故障。
还有一些问题会在日常运维中显现：工作负载请求不需要的权限，或者预留从未使用的资源。

<!--
Kubernetes already documents much of this, including [security](/docs/concepts/security/) and [handling disruptions](/docs/concepts/workloads/pods/disruptions/).
Even so, every cluster operator ends up repeating the same assessment, and application maintainers get the same questions from each environment they support.
A common specification with repeatable tests would give both groups the same baseline to start from.
-->
Kubernetes 已经在文档中介绍了许多相关内容，
包括[安全](/zh-cn/docs/concepts/security/)和[处理干扰](/zh-cn/docs/concepts/workloads/pods/disruptions/)。
即便如此，每位集群运维人员最终都要重复相同的评估，
而应用维护者也会在其支持的每个环境中遇到同样的问题。
一项带有可重复测试的通用规范，可以为双方提供共同的基准。

<!--
## What the working group will deliver

The [charter](https://github.com/kubernetes/community/blob/main/wg-workload-conformance/charter.md) sets out three deliverables:

- A specification of workload behavior for each Kubernetes minor version.
- A method for testing each requirement against a running workload.
- Upstream conformance tooling that implements those tests.
-->
## 工作组将交付的成果 {#what-the-working-group-will-deliver}

[章程](https://github.com/kubernetes/community/blob/main/wg-workload-conformance/charter.md)列出了三项交付成果：

- 针对每个 Kubernetes 次版本的工作负载行为规范。
- 针对运行中的工作负载测试每项要求的方法。
- 实现这些测试的上游一致性工具。

<!--
The first step is deciding which workloads and behaviors the specification covers.
The scope includes security, resilience during disruptions, resource use, networking, storage, API usage, and observability, but the group hasn't yet agreed on specific requirements or on how to test them.
However, one rule is already set: every requirement needs an objective test that a test binary can run, so nothing subjective goes into the specification.
-->
第一步是确定规范涵盖哪些工作负载和行为。
范围包括安全、受干扰时的韧性、资源使用、网络、存储、API 使用和可观测性，
但工作组尚未就具体要求或测试方式达成一致。
不过，有一条规则已经确定：每项要求都必须配套一项客观测试，并且该测试可由测试二进制文件运行，
因此规范不会包含任何主观内容。

<!--
The specification covers how a workload runs, and importantly not what it does. Consequently, application logic is out of scope of workload conformance.
The binary won't retest anything [Certified Kubernetes](https://www.cncf.io/training/certification/software-conformance/) already covers, and it won't require a particular workload packaging format, or vendor tool like policy engine, security scanner, etc.
-->
规范涵盖工作负载的运行方式，更重要的是，它不涵盖工作负载的具体功能。
因此，应用逻辑不属于工作负载一致性的范围。该二进制文件不会重新测试
[Kubernetes 认证](https://www.cncf.io/training/certification/software-conformance/)已涵盖的任何内容，
也不会要求采用特定的工作负载打包格式，或策略引擎、安全扫描器之类的厂商工具。

<!--
## How the work is organized
-->
## 工作如何组织 {#how-the-work-is-organized}

<!--
Two Special Interest Groups (SIGs) are sponsors for the working group.
- [SIG Architecture](https://www.kubernetes.dev/community/community-groups/sigs/architecture/) will own the specification and tooling through a subproject, which will be created once the first artifacts are proposed by the Working Group.
- [SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/) will bring the application perspective.
-->
有两个特别兴趣小组（Special Interest Group，SIG）赞助该工作组。

- [SIG Architecture](https://www.kubernetes.dev/community/community-groups/sigs/architecture/)
  将通过一个子项目负责规范和工具；该子项目将在工作组提出首批成果后创建。
- [SIG Apps](https://www.kubernetes.dev/community/community-groups/sigs/apps/) 将带来应用视角。

<!--
Whenever a requirement touches another Kubernetes SIG's area, such as node behavior or networking, the working group will initiate conversations with those SIGs as well.
-->
每当某项要求涉及另一个 Kubernetes SIG 的领域（例如节点行为或网络）时，
工作组也会与这些 SIG 展开讨论。

<!--
The working group is a forum where SIGs can get involved and shape the direction of Workload Conformance while the specification is being written.
We're aiming for a stable first specification and working tests within two to three Kubernetes release cycles.
-->
工作组是一个论坛，各 SIG 可以在规范编写期间参与其中，并影响工作负载一致性的发展方向。
我们的目标是在两到三个 Kubernetes 发布周期内，交付第一版稳定规范和可实际运行的测试。

<!--
## Get involved

The specification will and needs to be built from real examples, so we want to hear your experiences.
If you run clusters, tell us how you assess workloads today and what broke during your last upgrade or maintenance window.
If you maintain an application, tell us what it needs from the cluster and where the existing guidance left you guessing.
-->
## 参与贡献 {#get-involved}

规范将基于真实示例构建，也必须如此，因此我们希望听取你的经验。
如果你运行集群，请告诉我们你目前如何评估工作负载，以及在上次升级或维护窗口期间出现了哪些故障。
如果你维护应用，请告诉我们应用需要集群提供什么，以及现有指南中有哪些地方仍不够明确。

<!--
- Beyond examples, the work needs reviewers for proposed requirements and contributors to write the tests and tooling.
- When early versions of the tests are ready, we also want early testers to run the binary against your own workloads and tell us where the results differ between runs or environments.
- If a requirement touches your SIG's area, help us check its scope and the test behind it.
- And because the subproject will outlive the working group, we're also looking for people who want to maintain it for the long term.
-->
- 除了提供示例，这项工作还需要评审人员审查拟议的要求，也需要贡献者编写测试和工具。
- 测试的早期版本就绪后，我们还希望有早期测试者在你自己的工作负载上运行该二进制文件，
  并告诉我们多次运行之间或不同环境之间的结果有何差异。
- 如果某项要求涉及你所在 SIG 的领域，请帮助我们检查其范围及对应的测试。
- 由于子项目的存续时间将超过工作组，我们也在寻找愿意长期维护它的人。

<!--
You can find us in [`#wg-workload-conformance`](https://kubernetes.slack.com/messages/wg-workload-conformance) on Kubernetes Slack (visit [slack.k8s.io](https://slack.k8s.io/) for an invitation) and on the [mailing list](https://groups.google.com/a/kubernetes.io/g/wg-workload-conformance).
The working group meets every other Wednesday at 15:00 UTC.
The Zoom link and the agenda are in the [meeting notes](https://docs.google.com/document/d/16GPnmukPqbTkauWb3CtXzA3aEDUXoVKY34gA41YQmPk/edit).
If you want to raise a topic, add it to the agenda.
Joining the mailing list usually adds the meeting invite to your calendar.
-->
你可以在 Kubernetes Slack 的
[`#wg-workload-conformance`](https://kubernetes.slack.com/messages/wg-workload-conformance)
频道（访问 [slack.k8s.io](https://slack.k8s.io/) 获取邀请）
和[邮件列表](https://groups.google.com/a/kubernetes.io/g/wg-workload-conformance)中找到我们。
工作组每隔一周于星期三 15:00（UTC）开会。
Zoom 链接和议程见[会议记录](https://docs.google.com/document/d/16GPnmukPqbTkauWb3CtXzA3aEDUXoVKY34gA41YQmPk/edit)。
如果你想提出议题，请将其添加到议程中。
加入邮件列表后，会议邀请通常会自动添加到你的日历中。

<!--
Thanks to everyone who reviewed and supported the [working group proposal](https://github.com/kubernetes/community/pull/9139).
-->
感谢所有评审并支持[工作组提案](https://github.com/kubernetes/community/pull/9139)的人。
