---
title: 为 Pod 分配 PID 限制
content_type: task
weight: 90
min-kubernetes-server-version: "1.38"
---

<!--
title: Assign a PID Limit to a Pod
content_type: task
weight: 90
min-kubernetes-server-version: "1.38"
-->

<!-- overview -->

{{< feature-state feature_gate_name="PerPodPIDLimit" >}}

<!--
This page shows how to set a process ID (PID) limit for a
{{< glossary_tooltip text="Pod" term_id="pod" >}}. A per-pod PID limit caps the
number of processes that all containers in the Pod can create together. This
protects the node from fork bombs and runaway processes in a single Pod.
-->
本页介绍如何为
{{< glossary_tooltip text="Pod" term_id="pod" >}}
设置进程 ID（Process ID，PID）限制。
Pod 级别的 PID 限制会为 Pod 内所有容器总共可创建的进程数设定上限，
这可以保护节点，避免单个 Pod 内的派生炸弹（Fork Bomb）和失控进程造成破坏。

## {{% heading "prerequisites" %}}

{{< include "task-tutorial-prereqs.md" >}}

{{< version-check >}}

<!--
The `PerPodPIDLimit`
[feature gate](/docs/reference/command-line-tools-reference/feature-gates/)
must be enabled on the API server and on the kubelet.

Nodes must use [cgroup v2](/docs/concepts/architecture/cgroups/). The kubelet
rejects Pods that set a PID limit on nodes that use cgroup v1.

If the feature gate is enabled on only some nodes, for example during a rolling
upgrade, the scheduler places Pods that set a PID limit only on nodes with the
feature gate enabled. This uses
[Node Declared Features](/docs/concepts/scheduling-eviction/node-declared-features/),
which is enabled by default. The scheduler does not check the cgroup version.
-->
必须在 API 服务器和 kubelet 上启用 `PerPodPIDLimit`
[特性门控](/zh-cn/docs/reference/command-line-tools-reference/feature-gates/)。

节点必须使用
[cgroup v2](/zh-cn/docs/concepts/architecture/cgroups/)。
在使用 cgroup v1 的节点上，kubelet 会拒绝设置了 PID 限制的 Pod。

如果只有部分节点启用了此特性门控（例如在滚动升级期间），
调度器只会将设置了 PID 限制的 Pod 调度到已启用此特性门控的节点上。
这一调度行为依赖于默认启用的
[节点声明式特性](/zh-cn/docs/concepts/scheduling-eviction/node-declared-features/)。
调度器不会检查 cgroup 版本。

{{< caution >}}
<!--
If the kubelet runs with `cgroupsPerQOS: false`, it does not create Pod-level
cgroups and the PID limit is not enforced, even though the Pod is admitted and
runs.
-->
如果 kubelet 以 `cgroupsPerQOS: false` 配置运行，就不会创建 Pod 级别的 cgroup，
此时即使 Pod 已通过准入并正常运行，PID 限制也不会生效。
{{< /caution >}}

{{< note >}}
<!--
When the node has a positive `podPidsLimit`, the effective limit is
`min(node podPidsLimit, pod pids limit)`. If the node's `podPidsLimit` is lower
than the limit you set for the Pod, the node's limit applies. If the node's
`podPidsLimit` is `-1` (no node limit), the Pod's limit is applied directly.
-->
当节点的 `podPidsLimit` 为正值时，实际生效的限制为
`min(node podPidsLimit, pod pids limit)`。
如果节点的 `podPidsLimit` 低于你为 Pod 设置的限制，则以节点的限制为准。
如果节点的 `podPidsLimit` 为 `-1`（无节点限制），则直接采用 Pod 的限制。
{{< /note >}}

<!-- steps -->

<!--
## Set a PID limit for a Pod

To set a PID limit for a Pod, include `pids` under the Pod-level
`spec.resources.limits` field. You cannot set `pids` in a container's
`resources`, and you cannot set `requests.pids`.

Here is a manifest for a Pod with a PID limit of 1024:
-->
## 为 Pod 设置 PID 限制   {#set-a-pid-limit-for-a-pod}

要为 Pod 设置 PID 限制，请在 Pod 级别的 `spec.resources.limits` 字段下添加 `pids`。
不能在容器的 `resources` 中设置 `pids`，也不能设置 `requests.pids`。

以下是 PID 限制为 1024 的 Pod 清单：

{{% code_sample file="pods/resource/pod-level-pid-limit.yaml" %}}

<!--
Create the Pod:

```shell
kubectl apply -f https://k8s.io/examples/pods/resource/pod-level-pid-limit.yaml
```

Verify that the Pod is running:

```shell
kubectl get pod pid-limit-demo
```

View the Pod's specification:

```shell
kubectl get pod pid-limit-demo --output=yaml
```
-->
创建 Pod：

```shell
kubectl apply -f https://k8s.io/examples/pods/resource/pod-level-pid-limit.yaml
```

确认 Pod 正在运行：

```shell
kubectl get pod pid-limit-demo
```

查看 Pod 的规约：

```shell
kubectl get pod pid-limit-demo --output=yaml
```

<!--
The output shows the PID limit:
-->
输出中包含以下 PID 限制：

```yaml
spec:
  containers:
  - name: demo-container
    # ...
  resources:
    limits:
      pids: "1024"
```

<!--
## Verify the PID limit is enforced

The kubelet sets the limit in the `pids.max` file of the Pod's cgroup.

Get the Pod's UID and the node it runs on:
-->
## 验证 PID 限制已生效   {#verify-the-pid-limit-is-enforced}

kubelet 会将此限制写入 Pod 的 cgroup 中的 `pids.max` 文件。

获取 Pod 的唯一标识符（Unique Identifier，UID）及其所在节点：

```shell
kubectl get pod pid-limit-demo -o jsonpath='{.metadata.uid}{"\n"}{.spec.nodeName}{"\n"}'
```

<!--
Then, on that node, read `pids.max` from the Pod's cgroup. The cgroup name
contains the Pod's UID. With the `systemd` cgroup driver, the dashes in the UID
are replaced with underscores. The following command finds the cgroup for
either cgroup driver:

```shell
# Replace <pod-uid> with the UID from the previous command
POD_UID=<pod-uid>
find /sys/fs/cgroup -type d \( -name "*pod${POD_UID}*" -o -name "*pod${POD_UID//-/_}*" \) \
  -exec cat {}/pids.max \; -quit
```

The output shows the effective limit:

```
1024
```
-->
然后在该节点上读取 Pod 的 cgroup 中的 `pids.max` 文件。
cgroup 名称包含 Pod 的 UID。
使用 `systemd` cgroup 驱动时，UID 中的连字符会被替换为下划线。
以下命令可用于在两种 cgroup 驱动中查找对应的 cgroup：

```shell
# 将 <pod-uid> 替换为上一条命令获取的 UID
POD_UID=<pod-uid>
find /sys/fs/cgroup -type d \( -name "*pod${POD_UID}*" -o -name "*pod${POD_UID//-/_}*" \) \
  -exec cat {}/pids.max \; -quit
```

输出显示实际生效的限制：

```
1024
```

{{< note >}}
<!--
The PID limit is set on the Pod-level cgroup, not on each container's cgroup.
The path depends on the Pod's QoS class and the kubelet's cgroup driver. For
example, for a `BestEffort` Pod:

- with the `systemd` cgroup driver (dashes in the UID replaced with underscores):
  `/sys/fs/cgroup/kubepods.slice/kubepods-besteffort.slice/kubepods-besteffort-pod<pod-uid>.slice/pids.max`
- with the `cgroupfs` cgroup driver:
  `/sys/fs/cgroup/kubepods/besteffort/pod<pod-uid>/pids.max`
-->
PID 限制设置在 Pod 级别的 cgroup 上，而不是每个容器的 cgroup 上。
具体路径取决于 Pod 的服务质量（Quality of Service，QoS）类和 kubelet 的 cgroup 驱动。
例如，对于 `BestEffort` Pod：

- 使用 `systemd` cgroup 驱动时（UID 中的连字符替换为下划线）：
  `/sys/fs/cgroup/kubepods.slice/kubepods-besteffort.slice/kubepods-besteffort-pod<pod-uid>.slice/pids.max`
- 使用 `cgroupfs` cgroup 驱动时：
  `/sys/fs/cgroup/kubepods/besteffort/pod<pod-uid>/pids.max`
{{< /note >}}

<!--
## Check whether the limit was capped

If the Pod's limit is higher than the node's `podPidsLimit`, the kubelet applies
the node's limit and emits a `PIDLimitCapped` warning event. To check for it:

```shell
kubectl get events --field-selector involvedObject.name=pid-limit-demo,reason=PIDLimitCapped
```

If the limit was capped, the event message shows both values, for example:

```
Requested PID limit 8192 exceeds node podPidsLimit; capped to 4096
```
-->
## 检查限制是否被封顶   {#check-whether-the-limit-was-capped}

如果 Pod 的限制高于节点的 `podPidsLimit`，kubelet 会采用节点的限制，
并发出 `PIDLimitCapped` 警告事件。用下面的命令可以查看：

```shell
kubectl get events --field-selector involvedObject.name=pid-limit-demo,reason=PIDLimitCapped
```

如果限制被封顶，事件消息会同时显示这两个值，例如：

```
Requested PID limit 8192 exceeds node podPidsLimit; capped to 4096
```

<!--
## Clean up

Delete the Pod:
-->
## 清理   {#clean-up}

删除 Pod：

```shell
kubectl delete pod pid-limit-demo
```

## {{% heading "whatsnext" %}}

<!--
### For app developers

* Learn about [Pod-level resources](/docs/concepts/configuration/manage-resources-containers/#pod-level-resource-specification).
* Read about [PID limiting](/docs/concepts/policy/pid-limiting/) for background information.
-->
### 应用开发者参考   {#for-app-developers}

* 了解 [Pod 级别资源](/zh-cn/docs/concepts/configuration/manage-resources-containers/#pod-level-resource-specification)。
* 阅读 [PID 限制](/zh-cn/docs/concepts/policy/pid-limiting/) 以了解背景信息。

<!--
### For cluster administrators

* Configure [Pod PID limits](/docs/concepts/policy/pid-limiting/#pod-pid-limits)
  on nodes using the kubelet's `--pod-max-pids` flag or the `podPidsLimit`
  configuration field.
* Set up [PID based eviction](/docs/concepts/policy/pid-limiting/#pid-based-eviction)
  to terminate Pods that consume too many PIDs.
-->
### 集群管理员参考   {#for-cluster-administrators}

* 使用 kubelet 的 `--pod-max-pids` 参数或 `podPidsLimit` 配置字段，在节点上配置
  [Pod 级别 PID 限制](/zh-cn/docs/concepts/policy/pid-limiting/#pod-pid-limits)。
* 设置[基于 PID 的驱逐](/zh-cn/docs/concepts/policy/pid-limiting/#pid-based-eviction)，
  以终止消耗过多 PID 的 Pod。
