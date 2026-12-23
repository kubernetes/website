---
title: 关闭并重启集群
content_type: task
weight: 55
---
<!--
title: Shutting Down and Restarting Clusters
content_type: task
weight: 55
-->

<!-- overview -->

<!--
This page outlines the steps required to safely shut down and restart Kubernetes clusters.

As cluster administrators, you may need to suspend your running cluster and restart it at a later time. There are different reasons why you may need to perform this shutdown, such as cluster maintenance or saving on operation/resource costs.
-->
本页概述安全关闭并重启 Kubernetes 集群所需的步骤。

作为集群管理员，你可能需要暂停正在运行的集群，并在稍后重新启动集群。
需要执行这种关闭的原因各不相同，例如集群维护，或节省运维/资源成本。

<!-- body -->

## {{% heading "prerequisites" %}}

<!--
- You must have an existing cluster. This page is about shutting down and restarting clusters. You must also have access to the cluster as a user with the cluster admin role.
- This procedure does not apply to environments using a node autoscaler.
- In this procedure, you will shut down the nodes in order to shut down the cluster. Some server management systems are configured to delete servers (VMs) that no longer respond to liveness checks. In such cases, the VMs may be deleted automatically, so you should not perform this procedure.
-->
- 你必须有一个集群。本页介绍的是关闭并重启集群。
  此外，你还必须能够以具有集群管理员角色的用户身份访问该集群。
- 本流程不适用于使用节点自动扩缩器的环境。
- 执行本流程时，你将通过关闭节点来关闭集群。有些服务器管理系统被配置为删除不再响应存活检查的服务器（VM）。
  在这种情况下，VM 可能被自动删除，因此你不应执行本流程。

<!--
### (Optional) Check for certificate expiration {#check-certificate-expiration}

If you are shutting the cluster down for an extended period, identify the date on which certificates will expire.
-->
### （可选）检查证书是否过期 {#check-certificate-expiration}

如果你要长时间关闭集群，请查明证书的到期日期。

```bash
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -enddate
```

<!--
Example output:
-->
输出示例：

```bash
notAfter=Mar  3 09:18:19 2026 GMT
```

<!--
To ensure that the cluster can restart gracefully after this shut down, plan to restart it on or before the specified date.
Note that various certificates may have different expiration dates.
-->
为确保集群在此次关闭后能够体面重启，请计划在该日期当天或之前重启集群。
请注意，不同证书的到期日期可能各不相同。

<!--
## (Optional) Backup an etcd cluster

If your Kubernetes cluster uses etcd as its backing store, make sure to create an [etcd backup](/docs/tasks/administer-cluster/configure-upgrade-etcd/#backing-up-an-etcd-cluster). This backup may be useful in restoring the cluster if restarting the cluster does not work.
-->
## （可选）备份 etcd 集群 {#optional-backup-an-etcd-cluster}

如果你的 Kubernetes 集群使用 etcd 作为后端存储，请务必创建一份
[etcd 备份](/zh-cn/docs/tasks/administer-cluster/configure-upgrade-etcd/#backing-up-an-etcd-cluster)。
如果重启集群失败，这份备份可用于恢复集群。

{{< note >}}
<!--
- This procedure terminates workloads normally to prevent data corruption, but if necessary, back up the workloads. Check the backup method for each workload.
- Cluster shutdown will be executed by the cluster administrator, but workload backups may needed be executed by the people responsible for each individual workload.
  As a cluster administrator, you should establish management processes for cluster shutdown, such as notifying users in advance.
-->
- 本流程会正常终止工作负载，以防止数据损坏；但如有必要，请备份工作负载。请查阅各个工作负载的备份方法。
- 集群关闭由集群管理员执行，但工作负载的备份可能需要由各个工作负载的负责人执行。
  作为集群管理员，你应建立集群关闭的管理流程，例如提前通知用户。
{{< /note >}}

<!--
## Shut down the nodes in your cluster {#node-shutdown}

You can shut down your cluster in a graceful manner by gracefully shutting down its nodes. This will typically allow you to gracefully restart the cluster for later use. While [node shutdown](/docs/concepts/cluster-administration/node-shutdown/#graceful-node-shutdown) allows you to safely evict the pods of the node to another available node, cluster shutdowns do not need evicted pods to be rescheduled anywhere else until the cluster is restarted. Thus, this procedure suppresses any pod rescheduling from the nodes being shutdown until cluster restart. The procedure involves first shutting down the worker nodes, and then shutting down the control plane.
-->
## 关闭你集群中的节点 {#node-shutdown}

你可以通过体面关闭集群的节点，来体面地关闭整个集群。这通常可以让你在日后需要时体面地重启集群。
虽然[节点关闭](/zh-cn/docs/concepts/cluster-administration/node-shutdown/#graceful-node-shutdown)
允许你将节点上的 Pod 安全地驱逐到另一个可用节点，但在关闭集群时，
被驱逐的 Pod 在集群重启之前并不需要被重新调度到其他地方。
因此，在集群重启之前，本流程会阻止被关闭节点上的任何 Pod 重新调度。
具体做法是先关闭工作节点，再关闭控制平面。

<!--
### Mark worker nodes unschedulable

Make all nodes in the cluster unschedulable using `kubectl cordon`
-->
### 将工作节点标记为不可调度 {#mark-worker-nodes-unschedulable}

使用 `kubectl cordon` 将集群中的所有节点标记为不可调度。

```bash
kubectl cordon --selector='!node-role.kubernetes.io/control-plane'
kubectl cordon --selector='node-role.kubernetes.io/control-plane'
```

<!--
### Terminating pods in the nodes

Evict all the pods using `kubectl drain`

While `kubectl drain` should basically be enough due to it capable of internally making the specified nodes unschedulable before pod eviction, larger clusters may need to make sure all nodes are properly cordoned first before draining. You can check the nodes' schedulability using `kubectl get nodes`.
First, drain the worker nodes, then drain the control plane nodes.
-->
### 终止节点上的 Pod {#terminating-pods-in-the-nodes}

使用 `kubectl drain` 驱逐所有 Pod。

`kubectl drain` 基本上就够了，因为它在驱逐 Pod 之前会先在内部将指定的节点标记为不可调度；
但对于较大的集群，可能需要在腾空之前先确认所有节点都已正确标记为不可调度。
你可以使用 `kubectl get nodes` 检查节点的可调度性。
请先腾空工作节点，再腾空控制平面节点。

```bash
kubectl drain --ignore-daemonsets --selector='!node-role.kubernetes.io/control-plane'
kubectl drain --ignore-daemonsets --selector='node-role.kubernetes.io/control-plane'
```

<!--
### Shutting down nodes in the cluster

Shut down all of the nodes in the cluster. You can do this in ways that best fit your cluster; such as through your cloud provider's web console, or a script, or playbook.
-->
### 关闭集群中的节点 {#shutting-down-nodes-in-the-cluster}

关闭集群中的所有节点。你可以采用最适合自己集群的方式来执行，
例如通过云服务供应商的 Web 控制台、脚本或 playbook。

<!--
Example:

Run the following command on all nodes.
-->
示例：

在所有节点上运行以下命令。

<!--
```bash
# Run this on each node (not on your own PC)
systemctl poweroff
```
-->
```bash
# 在每个节点上运行（不要在你自己的 PC 上运行）
systemctl poweroff
```

<!--
### Shutting down cluster dependencies

After all nodes have successfully shut down, shut down any other cluster dependencies that are no longer needed, such as external storages. Consult your vendor's documentation to see if some resources are okay to shut down, suspend, or delete.
-->
### 关闭集群的依赖项 {#shutting-down-cluster-dependencies}

所有节点成功关闭后，关闭其他不再需要的集群依赖项，例如外部存储。
请查阅供应商的文档，确认哪些资源可以关闭、暂停或删除。

<!--
## Restart the cluster

This section describes the process you need to restart the cluster after being gracefully shutdown.
-->
## 重启集群 {#restart-the-cluster}

本节介绍集群被体面关闭之后重启集群所需的步骤。

<!--
If the cluster fails to recover, restore the cluster to its previous state using the [etcd backup](/docs/tasks/administer-cluster/configure-upgrade-etcd/#restoring-an-etcd-cluster).
-->
如果集群无法恢复，使用
[etcd 备份](/zh-cn/docs/tasks/administer-cluster/configure-upgrade-etcd/#restoring-an-etcd-cluster)将集群恢复到之前的状态。

<!--
### Powering on cluster dependencies

Power on any cluster dependencies you need for your cluster, such as external storages.
-->
### 启动集群的依赖项 {#powering-on-cluster-dependencies}

启动集群所需的各项依赖项，例如外部存储。

<!--
### Powering on cluster machines

First, start the machines for all control plane nodes in the cluster. Use the method best-fit for your cluster to turn on the machines, like using the cloud provider's web console.
Allow a few minutes for the cluster's control plane nodes to become `Ready`. Control plane components (kube-apiserver, etcd) may take longer. Verify that all nodes are `Ready`.
-->
### 为集群机器开机 {#powering-on-cluster-machines}

首先，启动集群中所有控制平面节点的机器。使用最适合你的集群的方式来开启这些机器，例如使用云服务供应商的 Web 控制台。
等待几分钟，让集群的控制平面节点变为 `Ready`。控制平面组件（kube-apiserver、etcd）可能需要更长时间。
请确认所有节点均为 `Ready`。

<!--
Next, start the machines for all worker nodes in the cluster and verify that they are in the "Ready" state.
-->
接下来，启动集群中所有工作节点的机器，并确认它们处于 “Ready” 状态。

```bash
kubectl get nodes --selector='node-role.kubernetes.io/control-plane'
kubectl get nodes --selector='!node-role.kubernetes.io/control-plane'
```

<!--
### Making control plane nodes schedulable

Once the control plane nodes are `Ready`, mark all control plane nodes in the cluster schedulable using `kubectl uncordon`
-->
### 将控制平面节点标记为可调度 {#making-control-plane-nodes-schedulable}

一旦控制平面节点变为 `Ready`，使用 `kubectl uncordon` 将集群中所有控制平面节点标记为可调度。

```bash
kubectl uncordon --selector='node-role.kubernetes.io/control-plane'
```

<!--
### Making worker nodes schedulable

Once the worker nodes are `Ready`, mark all worker nodes in the cluster schedulable using `kubectl uncordon`
-->
### 将工作节点标记为可调度 {#making-worker-nodes-schedulable}

一旦工作节点变为 `Ready`，使用 `kubectl uncordon` 将集群中所有工作节点标记为可调度。

```bash
kubectl uncordon --selector='!node-role.kubernetes.io/control-plane'
```

<!--
Wait until all pods are back in operation. Verify that the pods are `Running`
-->
等待所有 Pod 恢复运行。确认这些 Pod 处于 `Running` 状态。

```bash
kubectl get pods --all-namespaces
```

<!--
This is the simplest verification method.
In a real production situation, additional procedures and verifications may be required depending on your system environment.
-->
这是最简单的验证方法。在实际生产环境中，可能需要根据你的系统环境执行额外的操作和验证。

<!--
### Caveats

Pre-shutdown pod scheduling might not be preserved after restart. Making the nodes schedulable again happens sequentially. Kube-scheduler will only schedule the pods to `Ready` and `Schedulable` nodes polled at an instance. In case there are many nodes that need to be made schedulable again, the pod scheduling might end up imbalanced in favor of the first nodes that become schedulable at that instance.
-->
### 注意事项 {#caveats}

关闭之前 Pod 的调度结果在重启后可能无法保留。重新将节点标记为可调度的操作是依次进行的。
kube-scheduler 只会将 Pod 调度到某一时刻轮询到的、处于 `Ready` 且可调度（`Schedulable`）状态的节点。
如果需要重新标记为可调度的节点很多，Pod 的调度最终可能会不均衡，偏向于在该时刻最先变为可调度的那些节点。
