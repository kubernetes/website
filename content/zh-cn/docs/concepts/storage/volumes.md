---
title: 卷
api_metadata:
- apiVersion: ""
  kind: "Volume"
content_type: concept
weight: 10
---
<!--
reviewers:
- jsafrane
- saad-ali
- thockin
- msau42
title: Volumes
api_metadata:
- apiVersion: ""
  kind: "Volume"
content_type: concept
weight: 10
-->

<!-- overview -->

<!--
Kubernetes {{< glossary_tooltip text="volumes" term_id="volume">}} provide a way for containers in a {{< glossary_tooltip text="Pod" term_id="pod" >}}
to access and share data via the filesystem. There are different kinds of volume that you can use for different purposes,
such as:
-->
Kubernetes {{< glossary_tooltip text="卷" term_id="volume" >}}为 {{< glossary_tooltip text="Pod" term_id="pod" >}}
中的容器提供了一种通过文件系统访问和共享数据的方式。存在不同类别的卷，你可以将其用于各种用途，例如：

<!--
- populating a configuration file based on a {{< glossary_tooltip text="ConfigMap" term_id="configmap" >}}
  or a {{< glossary_tooltip text="Secret" term_id="secret" >}}
- providing some temporary scratch space for a Pod
- sharing a filesystem between two different containers in the same Pod
- sharing a filesystem between two different Pods (even if those Pods run on different nodes)
- durably storing data so that it stays available even if the Pod restarts or is replaced
-->
- 基于 {{< glossary_tooltip text="ConfigMap" term_id="configmap" >}} 或
  {{< glossary_tooltip text="Secret" term_id="secret" >}} 填充配置文件
- 为 Pod 提供一些临时的涂销空间
- 在同一个 Pod 中的两个不同容器之间共享文件系统
- 在两个不同的 Pod 之间共享文件系统（即使这些 Pod 运行在不同的节点上）
- 持久化存储数据，这样即使 Pod 重启或被替换，存储的数据仍然可用
<!--
- passing configuration information to an app running in a container, based on details of the Pod
  the container is in
  (for example: telling a {{< glossary_tooltip text="sidecar container" term_id="sidecar-container" >}}
  what namespace the Pod is running in)
- providing read-only access to data in a different container image
-->
- 基于容器所在 Pod 的详细信息，将配置信息传递给运行在容器中的应用
  （例如告诉{{< glossary_tooltip text="边车容器" term_id="sidecar-container" >}}：Pod 运行在哪个命名空间）
- 以只读权限访问另一个容器镜像中的数据

<!--
Data sharing can be between different local processes within a container, or between different containers,
or between Pods.
-->
数据共享可以发生在容器内不同本地进程之间，或在不同容器之间，或在多个 Pod 之间。

<!--
## Why volumes are important

- **Data persistence:** On-disk files in a {{< glossary_tooltip text="container" term_id="container">}} are ephemeral, which presents some problems for
  non-trivial applications when running in containers. One problem occurs when
  a container crashes or is stopped, the container state is not saved, so all of the
  files that were created or modified during the lifetime of the container are lost.
  After a crash, kubelet restarts the container with a clean state.
-->
## 为什么卷很重要   {#why-volumes-are-important}

- **数据持久性：** {{< glossary_tooltip text="容器" term_id="container" >}}中的文件在磁盘上是临时存放的，这给在容器中运行较重要的应用带来一些问题。
  当容器崩溃或被停止时，容器的状态不会被保存，因此在容器生命期内创建或修改的所有文件都将丢失。
  在崩溃之后，kubelet 会以干净的状态重启容器。

<!--
- **Shared storage:** Another problem occurs when multiple containers are running in a `Pod` and
  need to share files. It can be challenging to set up
  and access a shared filesystem across all of the containers.

The Kubernetes {{< glossary_tooltip text="volume" term_id="volume" >}} abstraction
can help you to solve both of these problems.
-->
- **共享存储：** 当多个容器在一个 Pod 中运行并需要共享文件时，会出现另一个问题。
  那就是在所有容器之间设置和访问共享文件系统可能会很有难度。

Kubernetes {{< glossary_tooltip text="卷（Volume）" term_id="volume" >}}
这一抽象概念能够解决这两个问题。

<!--
Before you learn about {{< glossary_tooltip text="volumes" term_id="volume" >}}, {{< glossary_tooltip text="PersistentVolumes" term_id="persistent-volume" >}}, and {{< glossary_tooltip text="PersistentVolumeClaim" term_id="persistent-volume-claim" >}}, you should read up
about {{< glossary_tooltip term_id="Pod" text="Pods" >}} and make sure that you understand how
Kubernetes uses Pods to run containers.
-->
在你学习{{< glossary_tooltip text="卷" term_id="volume" >}}、{{< glossary_tooltip text="持久卷（PersistentVolume）" term_id="persistent-volume" >}}和{{< glossary_tooltip text="持久卷申领（PersistentVolumeClaim）" term_id="persistent-volume-claim" >}}之前，
你应该先了解 {{< glossary_tooltip term_id="Pod" text="Pod" >}}，
确保你理解 Kubernetes 如何使用 Pod 来运行容器。

<!-- body -->

<!--
## How volumes work
-->
## 卷是如何工作的   {#how-volumes-work}

<!--
Kubernetes supports many types of volumes. A {{< glossary_tooltip term_id="pod" text="Pod" >}}
can use any number of volume types simultaneously.
[Ephemeral volume](/docs/concepts/storage/ephemeral-volumes/) types have a lifetime linked to a specific Pod,
but [persistent volumes](/docs/concepts/storage/persistent-volumes/) exist beyond
the lifetime of any individual pod. When a Pod ceases to exist, Kubernetes destroys ephemeral volumes;
however, Kubernetes does not destroy persistent volumes.
For any kind of volume in a given Pod, data is preserved across container restarts.
-->
Kubernetes 支持很多类型的卷。
{{< glossary_tooltip term_id="pod" text="Pod" >}} 可以同时使用任意数目的卷类型。
[临时卷](/zh-cn/docs/concepts/storage/ephemeral-volumes/)类型将生命期关联到特定的 Pod，
但[持久卷](/zh-cn/docs/concepts/storage/persistent-volumes/)可以比任意独立 Pod 的生命期长。
当 Pod 不再存在时，Kubernetes 也会销毁临时卷；不过 Kubernetes 不会销毁持久卷。
对于给定 Pod 中任何类型的卷，在容器重启期间数据都不会丢失。

<!--
At its core, a volume is a directory, possibly with some data in it, which
is accessible to the containers in a pod. How that directory comes to be, the
medium that backs it, and the contents of it are determined by the particular
volume type used.
-->
卷的核心是一个目录，其中可能存有数据，Pod 中的容器可以访问该目录中的数据。
所采用的特定的卷类型将决定该目录如何形成的、使用何种介质保存数据以及目录中存放的内容。

<!--
To use a volume, specify the volumes to provide for the Pod in `.spec.volumes`
and declare where to mount those volumes into containers in `.spec.containers[*].volumeMounts`.
-->
使用卷时, 在 `.spec.volumes` 字段中设置为 Pod 提供的卷，并在
`.spec.containers[*].volumeMounts` 字段中声明卷在容器中的挂载位置。

{{< note >}}
{{< feature-state feature_gate_name="DynamicNodeLocalEphemeralVolumes" >}}

<!--
When the `DynamicNodeLocalEphemeralVolumes` feature gate is enabled, you can dynamically add and remove node-local ephemeral volumes (`emptyDir`, `configMap`, `secret`, `projected`, and `image`) on a running Pod via the Pod `/dynamic` subresource without recreating the Pod. For details, see [Dynamically Add and Remove Ephemeral Volumes](/docs/tasks/configure-pod-container/configure-dynamic-volumes/).
-->
启用 `DynamicNodeLocalEphemeralVolumes` 特性门控后，你可以通过 Pod 的 `/dynamic` 子资源，
在不重建 Pod 的情况下，动态地为运行中的 Pod 添加和移除节点本地临时卷
（`emptyDir`、`configMap`、`secret`、`projected` 和 `image`）。
详情请参阅[动态添加和移除临时卷](/docs/tasks/configure-pod-container/configure-dynamic-volumes/)。
{{< /note >}}

<!--
When a Pod is launched, a process in the container sees a filesystem view composed from the initial contents of
the {{< glossary_tooltip text="container image" term_id="image" >}}, plus volumes
(if defined) mounted inside the container.
The process sees a root filesystem that initially matches the contents of the container image.
Any writes to within that filesystem hierarchy, if allowed, affect what that process views
when it performs a subsequent filesystem access.
Volumes are mounted at [specified paths](#using-subpath) within the container filesystem.
For each container defined within a Pod, you must independently specify where
to mount each volume that the container uses.
-->
当 Pod 被启动时，容器中的进程看到的文件系统视图是由它们的{{< glossary_tooltip text="容器镜像" term_id="image" >}}
的初始内容以及挂载在容器中的卷（如果定义了的话）所组成的。
其中根文件系统同容器镜像的内容相吻合。
任何在该文件系统下的写入操作，如果被允许的话，都会影响接下来容器中进程访问文件系统时所看到的内容。
卷被挂载在镜像中的[指定路径](#using-subpath)下。
Pod 配置中的每个容器必须独立指定各个卷的挂载位置。

<!--
Volumes cannot mount within other volumes (but see [Using subPath](#using-subpath)
for a related mechanism). Also, a volume cannot contain a hard link to anything in
a different volume.
-->
卷不能挂载到其他卷之上（不过存在一种[使用 subPath](#using-subpath) 的相关机制），
也不能与其他卷有硬链接。

<!--
## Types of volumes {#volume-types}

<a id="types-of-volumes"></a>

Kubernetes supports the following types of
{{< glossary_tooltip text="volumes" term_id="volume" >}}.

<a id="gcepersistentdisk"></a>
<a id="gitrepo"></a>
<a id="portworxvolume"></a>
<a id="portworx-csi-migration"></a>
<a id="awselasticblockstore"></a>
<a id="azuredisk"></a>
<a id="azurefile"></a>
<a id="cephfs"></a>
<a id="cinder"></a>
<a id="glusterfs"></a>
<a id="rbd"></a>
<a id="storageos"></a>
<a id="vspherevolume"></a>
<a id="vsphere-csi-migration"></a>
<a id="flocker"></a>
<a id="quobyte"></a>
<a id="scaleio"></a>
See [Volume Types](/docs/reference/storage/volume-types/) for details of every
volume type, including deprecated and removed types.
-->
## 卷类型  {#volume-types}

<a id="types-of-volumes"></a>

Kubernetes 支持下列类型的{{< glossary_tooltip text="卷" term_id="volume" >}}。

<a id="gcepersistentdisk"></a>
<a id="gitrepo"></a>
<a id="portworxvolume"></a>
<a id="portworx-csi-migration"></a>
<a id="awselasticblockstore"></a>
<a id="azuredisk"></a>
<a id="azurefile"></a>
<a id="cephfs"></a>
<a id="cinder"></a>
<a id="glusterfs"></a>
<a id="rbd"></a>
<a id="storageos"></a>
<a id="vspherevolume"></a>
<a id="vsphere-csi-migration"></a>
<a id="flocker"></a>
<a id="quobyte"></a>
<a id="scaleio"></a>
有关每种卷类型的详细信息（包括已弃用和已移除的类型），请参阅[卷类型](/zh-cn/docs/reference/storage/volume-types/)。

<!--
### Volumes that share the Pod's lifecycle {#pod-lifetime-volume-types}

Kubernetes creates these volumes when the Pod starts on a node,
then deletes them when the Pod is removed.

You can only use them in a Pod.

* <a id="configmap"></a>[`configMap`](/docs/reference/storage/volume-types/#configmap): mounts the
  data from a {{< glossary_tooltip text="ConfigMap" term_id="configmap" >}} in a
  read-only directory.
* <a id="downwardapi"></a>[`downwardAPI`](/docs/reference/storage/volume-types/#downwardapi): exposes
  information about the Pod, such as its
  {{< glossary_tooltip text="labels" term_id="label" >}}, through the
  {{< glossary_tooltip text="downward API" term_id="downward-api" >}}, in a
  read-only directory.
* <a id="emptydir"></a>
  <a id="emptydir-configuration-example"></a>
  <a id="emptydir-memory-configuration-example"></a>
  <a id="emptydir-permissions-configuration-example"></a>
  [`emptyDir`](/docs/reference/storage/volume-types/#emptydir): empty scratch
  space that is initialized when the Pod is assigned to a
  {{< glossary_tooltip text="node" term_id="node" >}}, and is deleted when the
  Pod is removed from that node.
* <a id="image"></a>
  <a id="image-volume-pod-status"></a>
  [`image`](/docs/reference/storage/volume-types/#image): the files from a
  {{< glossary_tooltip text="container image" term_id="image" >}} or artifact,
  mounted read-only.
* <a id="projected"></a>[`projected`](/docs/reference/storage/volume-types/#projected): combines
  several sources, such as a {{< glossary_tooltip text="Secret" term_id="secret">}} and a {{< glossary_tooltip text="ConfigMap" term_id="configmap">}}, into one directory.
* <a id="secret"></a>[`secret`](/docs/reference/storage/volume-types/#secret): mounts the data from
  a {{< glossary_tooltip text="Secret" term_id="secret" >}} in a read-only
  directory.
-->
### 与 Pod 生命期相同的卷  {#pod-lifetime-volume-types}

Kubernetes 在 Pod 于节点上启动时创建这些卷，并在 Pod 被移除时删除它们。

你只能在 Pod 中使用这些卷。

* <a id="configmap"></a>[`configMap`](/zh-cn/docs/reference/storage/volume-types/#configmap)：将
  {{< glossary_tooltip text="ConfigMap" term_id="configmap" >}} 中的数据挂载到只读目录中。
* <a id="downwardapi"></a>[`downwardAPI`](/zh-cn/docs/reference/storage/volume-types/#downwardapi)：通过
  {{< glossary_tooltip text="向下 API" term_id="downward-api" >}}，在只读目录中暴露 Pod 的信息，
  例如其{{< glossary_tooltip text="标签" term_id="label" >}}。
* <a id="emptydir"></a>
  <a id="emptydir-configuration-example"></a>
  <a id="emptydir-memory-configuration-example"></a>
  <a id="emptydir-permissions-configuration-example"></a>
  [`emptyDir`](/zh-cn/docs/reference/storage/volume-types/#emptydir)：空的涂销空间，
  在 Pod 被分配到{{< glossary_tooltip text="节点" term_id="node" >}}时初始化，
  并在 Pod 从该节点移除时删除。
* <a id="image"></a>
  <a id="image-volume-pod-status"></a>
  [`image`](/zh-cn/docs/reference/storage/volume-types/#image)：
  {{< glossary_tooltip text="容器镜像" term_id="image" >}}或工件中的文件，以只读方式挂载。
* <a id="projected"></a>[`projected`](/zh-cn/docs/reference/storage/volume-types/#projected)：将多个来源
  （例如 {{< glossary_tooltip text="Secret" term_id="secret">}} 和
  {{< glossary_tooltip text="ConfigMap" term_id="configmap">}}）组合到同一个目录中。
* <a id="secret"></a>[`secret`](/zh-cn/docs/reference/storage/volume-types/#secret)：将
  {{< glossary_tooltip text="Secret" term_id="secret" >}} 中的数据挂载到只读目录中。

<!--
### Volumes that reference storage by location {#location-volume-types}

These volumes connect to storage that exists outside the Pod.
Their data persist after the Pod is removed.

You can use `hostPath`, `nfs`, `iscsi`, and `fc` in a Pod or in a {{< glossary_tooltip text="PersistentVolume" term_id="persistent-volume" >}}.

* <a id="fc"></a>[`fc`](/docs/reference/storage/volume-types/#fc): a Fibre Channel
  block storage volume.
* <a id="hostpath"></a>
  <a id="hostpath-volume-types"></a>
  <a id="hostpath-configuration-example"></a>
  <a id="hostpath-fileorcreate-example"></a>
  [`hostPath`](/docs/reference/storage/volume-types/#hostpath): a file or
  directory from the node's filesystem.
* <a id="iscsi"></a>[`iscsi`](/docs/reference/storage/volume-types/#iscsi): an iSCSI
  volume.
* <a id="local"></a>[`local`](/docs/reference/storage/volume-types/#local): a disk, partition or
  directory on the node's filesystem.
* <a id="nfs"></a>[`nfs`](/docs/reference/storage/volume-types/#nfs): an NFS share.

{{< note >}}
You can only use `local` in a PersistentVolume.
{{< /note >}}
-->
### 按位置引用存储的卷  {#location-volume-types}

这些卷连接 Pod 之外已存在的存储。Pod 被移除后，其数据仍然保留。

你可以在 Pod 或{{< glossary_tooltip text="持久卷" term_id="persistent-volume" >}}中使用
`hostPath`、`nfs`、`iscsi` 和 `fc`。

* <a id="fc"></a>[`fc`](/zh-cn/docs/reference/storage/volume-types/#fc)：光纤通道块存储卷。
* <a id="hostpath"></a>
  <a id="hostpath-volume-types"></a>
  <a id="hostpath-configuration-example"></a>
  <a id="hostpath-fileorcreate-example"></a>
  [`hostPath`](/zh-cn/docs/reference/storage/volume-types/#hostpath)：节点文件系统中的文件或目录。
* <a id="iscsi"></a>[`iscsi`](/zh-cn/docs/reference/storage/volume-types/#iscsi)：iSCSI 卷。
* <a id="local"></a>[`local`](/zh-cn/docs/reference/storage/volume-types/#local)：节点文件系统中的磁盘、分区或目录。
* <a id="nfs"></a>[`nfs`](/zh-cn/docs/reference/storage/volume-types/#nfs)：NFS 共享。

{{< note >}}
你只能在持久卷中使用 `local`。
{{< /note >}}

<!--
### Volumes that use a PersistentVolumeClaim {#persistentvolumeclaim-volume-types}

These volumes request storage from a {{< glossary_tooltip text="PersistentVolumeClaim" term_id="persistent-volume-claim">}}.

You can only use these types in a Pod.

* <a id="persistentvolumeclaim"></a>[`persistentVolumeClaim`](/docs/reference/storage/volume-types/#persistentvolumeclaim):
  durable storage that you request through a {{< glossary_tooltip
  text="PersistentVolumeClaim" term_id="persistent-volume-claim" >}}.
* [`ephemeral`](/docs/reference/storage/volume-types/#ephemeral):
  a {{< glossary_tooltip
  text="PersistentVolumeClaim" term_id="persistent-volume-claim" >}} that Kubernetes creates and deletes with the Pod.

The PersistentVolumeClaim binds to a {{< glossary_tooltip text="PersistentVolume" term_id="persistent-volume">}}, which provides the underlying storage. A PersistentVolume can use these non-legacy types.

`csi` is the recommended type. It supports provisioning, snapshots, and cloning.

* [`csi`](#csi): storage from an external driver.
* [`fc`](/docs/reference/storage/volume-types/#fc): Fibre Channel block storage.
* [`hostPath`](/docs/reference/storage/volume-types/#hostpath): path local to node. Use `local` instead.
* [`iscsi`](/docs/reference/storage/volume-types/#iscsi): iSCSI (SCSI over IP) storage.
* [`local`](/docs/reference/storage/volume-types/#local): device mounted locally to node.
* [`nfs`](/docs/reference/storage/volume-types/#nfs): NFS share.
-->
### 使用持久卷申领的卷  {#persistentvolumeclaim-volume-types}

这些卷通过{{< glossary_tooltip text="持久卷申领" term_id="persistent-volume-claim">}}请求存储。

你只能在 Pod 中使用这些类型。

* <a id="persistentvolumeclaim"></a>[`persistentVolumeClaim`](/zh-cn/docs/reference/storage/volume-types/#persistentvolumeclaim)：
  通过{{< glossary_tooltip text="持久卷申领" term_id="persistent-volume-claim" >}}请求的持久存储。
* [`ephemeral`](/zh-cn/docs/reference/storage/volume-types/#ephemeral)：
  Kubernetes 随 Pod 一同创建和删除的{{< glossary_tooltip text="持久卷申领" term_id="persistent-volume-claim" >}}。

持久卷申领绑定到提供底层存储的{{< glossary_tooltip text="持久卷" term_id="persistent-volume">}}。
持久卷可以使用下列非传统类型。

推荐使用 `csi` 类型，它支持供应、快照和克隆。

* [`csi`](#csi)：来自外部驱动的存储。
* [`fc`](/zh-cn/docs/reference/storage/volume-types/#fc)：光纤通道块存储。
* [`hostPath`](/zh-cn/docs/reference/storage/volume-types/#hostpath)：节点本地路径。建议改用 `local`。
* [`iscsi`](/zh-cn/docs/reference/storage/volume-types/#iscsi)：iSCSI（基于 IP 的 SCSI）存储。
* [`local`](/zh-cn/docs/reference/storage/volume-types/#local)：本地挂载到节点的设备。
* [`nfs`](/zh-cn/docs/reference/storage/volume-types/#nfs)：NFS 共享。

<!--
### Volumes from out-of-tree plugins {#out-of-tree-volume-types}

These types use out-of-tree
{{< glossary_tooltip text="volume plugins" term_id="volume-plugin" >}}.
These are plugins developed by storage vendors outside of the
Kubernetes code base.

You can use these types in a Pod or in a PersistentVolume.

For details, see [Out-of-tree volume plugins](#out-of-tree-volume-plugins).

* [`csi`](#csi): a driver that implements the
  {{< glossary_tooltip text="Container Storage Interface" term_id="csi" >}}
  (CSI).
* [`flexVolume`](#flexvolume) (deprecated): an older, exec-based plugin
  interface.

{{< note >}}
In a Pod, `csi` only works for drivers that support ephemeral volumes.
{{< /note >}}
-->
### 来自树外插件的卷  {#out-of-tree-volume-types}

这些类型使用树外{{< glossary_tooltip text="卷插件" term_id="volume-plugin" >}}，
即存储厂商在 Kubernetes 代码库之外开发的插件。

你可以在 Pod 或持久卷中使用这些类型。

详情请参阅[树外卷插件](#out-of-tree-volume-plugins)。

* [`csi`](#csi)：实现{{< glossary_tooltip text="容器存储接口" term_id="csi" >}}（CSI）的驱动。
* [`flexVolume`](#flexvolume)（已弃用）：较旧的、基于 exec 的插件接口。

{{< note >}}
在 Pod 中，`csi` 仅适用于支持临时卷的驱动。
{{< /note >}}

<!--
## Using subPath {#using-subpath}

Sometimes, it is useful to share one volume for multiple uses in a single Pod.
The `volumeMounts[*].subPath` property specifies a sub-path inside the referenced volume
instead of its root.
-->
## 使用 subPath  {#using-subpath}

有时，在单个 Pod 中共享卷以供多方使用是很有用的。
`volumeMounts[*].subPath` 属性可用于指定所引用的卷内的子路径，而不是其根路径。

<!--
The following example shows how to configure a Pod with a LAMP stack (Linux, Apache, MySQL, PHP)
using a single, shared volume. This sample `subPath` configuration is not recommended
for production use.

The PHP application's code and assets map to the volume's `html` folder and
the MySQL database is stored in the volume's `mysql` folder. For example:
-->
下面例子展示了如何配置某包含 LAMP 堆栈（Linux、Apache、MySQL、PHP）的 Pod 使用同一共享卷。
此示例中的 `subPath` 配置不建议在生产环境中使用。
PHP 应用的代码和相关数据映射到卷的 `html` 文件夹，MySQL 数据库存储在卷的 `mysql` 文件夹中：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-lamp-site
spec:
    containers:
    - name: mysql
      image: mysql
      env:
      - name: MYSQL_ROOT_PASSWORD
        value: "rootpasswd"
      volumeMounts:
      - mountPath: /var/lib/mysql
        name: site-data
        subPath: mysql
    - name: php
      image: php:7.0-apache
      volumeMounts:
      - mountPath: /var/www/html
        name: site-data
        subPath: html
    volumes:
    - name: site-data
      persistentVolumeClaim:
        claimName: my-lamp-site-data
```

<!--
### Using subPath with expanded environment variables {#using-subpath-expanded-environment}
-->
### 使用带有扩展环境变量的 subPath  {#using-subpath-expanded-environment}

{{< feature-state for_k8s_version="v1.17" state="stable" >}}

<!--
Use the `subPathExpr` field to construct `subPath` directory names from
downward API environment variables.
The `subPath` and `subPathExpr` properties are mutually exclusive.
-->
使用 `subPathExpr` 字段可以基于 downward API 环境变量来构造 `subPath` 目录名。
`subPath` 和 `subPathExpr` 属性是互斥的。

<!--
In this example, a `Pod` uses `subPathExpr` to create a directory `pod1` within
the `hostPath` volume `/var/log/pods`.
The `hostPath` volume takes the `Pod` name from the `downwardAPI`.
The host directory `/var/log/pods/pod1` is mounted at `/logs` in the container.
-->
在这个示例中，`Pod` 使用 `subPathExpr` 来 `hostPath` 卷 `/var/log/pods` 中创建目录 `pod1`。
`hostPath` 卷采用来自 `downwardAPI` 的 Pod 名称生成目录名。
宿主机目录 `/var/log/pods/pod1` 被挂载到容器的 `/logs` 中。

<!--
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod1
spec:
  containers:
  - name: container1
    env:
    - name: POD_NAME
      valueFrom:
        fieldRef:
          apiVersion: v1
          fieldPath: metadata.name
    image: busybox:1.28
    command: [ "sh", "-c", "while [ true ]; do echo 'Hello'; sleep 10; done | tee -a /logs/hello.txt" ]
    volumeMounts:
    - name: workdir1
      mountPath: /logs
      # The variable expansion uses round brackets (not curly brackets).
      subPathExpr: $(POD_NAME)
  restartPolicy: Never
  volumes:
  - name: workdir1
    hostPath:
      path: /var/log/pods
```
-->
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod1
spec:
  containers:
  - name: container1
    env:
    - name: POD_NAME
      valueFrom:
        fieldRef:
          apiVersion: v1
          fieldPath: metadata.name
    image: busybox:1.28
    command: [ "sh", "-c", "while [ true ]; do echo 'Hello'; sleep 10; done | tee -a /logs/hello.txt" ]
    volumeMounts:
    - name: workdir1
      mountPath: /logs
      # 包裹变量名的是小括号，而不是大括号
      subPathExpr: $(POD_NAME)
  restartPolicy: Never
  volumes:
  - name: workdir1
    hostPath:
      path: /var/log/pods
```

<!--
## Resources

The storage medium (such as Disk or SSD) of an `emptyDir` volume is determined by the
medium of the filesystem holding the kubelet root dir (typically
`/var/lib/kubelet`). There is no limit on how much space an `emptyDir` or
`hostPath` volume can consume, and no isolation between containers or
Pods.
-->
## 资源   {#resources}

`emptyDir` 卷的存储介质（例如磁盘、SSD 等）是由保存 kubelet
数据的根目录（通常是 `/var/lib/kubelet`）的文件系统的介质确定。
Kubernetes 对 `emptyDir` 卷或者 `hostPath` 卷可以消耗的空间没有限制，容器之间或
Pod 之间也没有隔离。

<!--
To learn about requesting space using a resource specification, see
[how to manage resources](/docs/concepts/configuration/manage-resources-containers/).
-->
要了解如何使用资源规约来请求空间，
可参考[如何管理资源](/zh-cn/docs/concepts/configuration/manage-resources-containers/)。

<!--
## Out-of-tree volume plugins

The out-of-tree volume plugins include
{{< glossary_tooltip text="Container Storage Interface" term_id="csi" >}} (CSI), and also
FlexVolume (which is deprecated). These plugins enable storage vendors to create custom storage plugins
without adding their plugin source code to the Kubernetes repository.
-->
## 树外（Out-of-Tree）卷插件    {#out-of-tree-volume-plugins}

Out-of-Tree 卷插件包括{{< glossary_tooltip text="容器存储接口（CSI）" term_id="csi" >}}和
FlexVolume（已弃用）。它们使存储供应商能够创建自定义存储插件，而无需将插件源码添加到
Kubernetes 代码仓库。

<!--
Previously, all volume plugins were "in-tree". The "in-tree" plugins were built, linked, compiled,
and shipped with the core Kubernetes binaries. This meant that adding a new storage system to
Kubernetes (a volume plugin) required checking code into the core Kubernetes code repository.
-->
以前，所有卷插件（如上面列出的卷类型）都是“树内（In-Tree）”的。
“树内”插件是与 Kubernetes 的核心组件一同构建、链接、编译和交付的。
这意味着向 Kubernetes 添加新的存储系统（卷插件）需要将代码合并到 Kubernetes 核心代码库中。

<!--
Both CSI and FlexVolume allow volume plugins to be developed independently of
the Kubernetes code base, and deployed (installed) on Kubernetes clusters as
extensions.

For storage vendors looking to create an out-of-tree volume plugin, please refer
to the [volume plugin FAQ](https://github.com/kubernetes/community/blob/main/sig-storage/volume-plugin-faq.md).
-->
CSI 和 FlexVolume 都允许独立于 Kubernetes 代码库开发卷插件，并作为扩展部署（安装）在
Kubernetes 集群上。

对于希望创建树外（Out-Of-Tree）卷插件的存储供应商，
请参考[卷插件常见问题](https://github.com/kubernetes/community/blob/main/sig-storage/volume-plugin-faq.md)。

### CSI

<!--
[Container Storage Interface](https://github.com/container-storage-interface/spec/blob/master/spec.md)
(CSI) defines a standard interface for container orchestration systems (like
Kubernetes) to expose arbitrary storage systems to their container workloads.
-->
[容器存储接口](https://github.com/container-storage-interface/spec/blob/master/spec.md)（CSI）
为容器编排系统（如 Kubernetes）定义标准接口，以将任意存储系统暴露给它们的容器工作负载。

<!--
Please read the [CSI design proposal](https://git.k8s.io/design-proposals-archive/storage/container-storage-interface.md)
for more information.
-->
更多详情请阅读
[CSI 设计方案](https://git.k8s.io/design-proposals-archive/storage/container-storage-interface.md)。

{{< note >}}
<!--
Support for CSI spec versions 0.2 and 0.3 is deprecated in Kubernetes
v1.13 and will be removed in a future release.
-->
Kubernetes v1.13 废弃了对 CSI 规范版本 0.2 和 0.3 的支持，并将在以后的版本中删除。
{{< /note >}}

{{< note >}}
<!--
CSI drivers may not be compatible across all Kubernetes releases.
Please check the specific CSI driver's documentation for supported
deployment steps for each Kubernetes release and a compatibility matrix.
-->
CSI 驱动可能并非兼容所有的 Kubernetes 版本。
请查看特定 CSI 驱动的文档，以了解各个 Kubernetes 版本所支持的部署步骤以及兼容性列表。
{{< /note >}}

<!--
Once a CSI-compatible volume driver is deployed on a Kubernetes cluster, users
may use the `csi` volume type to attach or mount the volumes exposed by the
CSI driver.

A `csi` volume can be used in a Pod in three different ways:
-->
一旦在 Kubernetes 集群上部署了 CSI 兼容卷驱动程序，用户就可以使用
`csi` 卷类型来挂接、挂载 CSI 驱动所提供的卷。
  
`csi` 卷可以在 Pod 中以三种方式使用：

<!--
* through a reference to a [PersistentVolumeClaim](/docs/reference/storage/volume-types/#persistentvolumeclaim)
* with a [generic ephemeral volume](/docs/concepts/storage/ephemeral-volumes/#generic-ephemeral-volumes)
* with a [CSI ephemeral volume](/docs/concepts/storage/ephemeral-volumes/#csi-ephemeral-volumes)
  if the driver supports that
-->
* 通过 [PersistentVolumeClaim](/zh-cn/docs/reference/storage/volume-types/#persistentvolumeclaim) 对象引用
* 使用[一般性的临时卷](/zh-cn/docs/concepts/storage/ephemeral-volumes/#generic-ephemeral-volumes)
* 使用 [CSI 临时卷](/zh-cn/docs/concepts/storage/ephemeral-volumes/#csi-ephemeral-volumes)，
  前提是驱动支持这种用法

<!--
The following fields are available to storage administrators to configure a CSI
persistent volume:
-->
存储管理员可以使用以下字段来配置 CSI 持久卷：

<!--
* `driver`: A string value that specifies the name of the volume driver to use.
  This value must correspond to the value returned in the `GetPluginInfoResponse`
  by the CSI driver as defined in the
  [CSI spec](https://github.com/container-storage-interface/spec/blob/master/spec.md#getplugininfo).
  It is used by Kubernetes to identify which CSI driver to call out to, and by
  CSI driver components to identify which PV objects belong to the CSI driver.
-->
* `driver`：指定要使用的卷驱动名称的字符串值。
  这个值必须与 CSI 驱动程序在 `GetPluginInfoResponse` 中返回的值相对应；该接口定义在
  [CSI 规范](https://github.com/container-storage-interface/spec/blob/master/spec.md#getplugininfo)中。
  Kubernetes 使用所给的值来标识要调用的 CSI 驱动程序；CSI
  驱动程序也使用该值来辨识哪些 PV 对象属于该 CSI 驱动程序。

<!--
* `volumeHandle`: A string value that uniquely identifies the volume. This value
  must correspond to the value returned in the `volume.id` field of the
  `CreateVolumeResponse` by the CSI driver as defined in the
  [CSI spec](https://github.com/container-storage-interface/spec/blob/master/spec.md#createvolume).
  The value is passed as `volume_id` in all calls to the CSI volume driver when
  referencing the volume.
-->
* `volumeHandle`：唯一标识卷的字符串值。
  该值必须与 CSI 驱动在 `CreateVolumeResponse` 的 `volume_id` 字段中返回的值相对应；接口定义在
  [CSI 规范](https://github.com/container-storage-interface/spec/blob/master/spec.md#createvolume)中。
  在所有对 CSI 卷驱动程序的调用中，引用该 CSI 卷时都使用此值作为 `volume_id` 参数。

<!--
* `readOnly`: An optional boolean value indicating whether the volume is to be
  "ControllerPublished" (attached) as read-only. Default is false. This value is passed
  to the CSI driver via the `readonly` field in the `ControllerPublishVolumeRequest`.
-->
* `readOnly`：一个可选的布尔值，指示通过 `ControllerPublished`
  关联该卷时是否设置该卷为只读。默认值是 `false`。
  该值通过 `ControllerPublishVolumeRequest` 中的 `readonly` 字段传递给 CSI 驱动。

<!--
* `fsType`: If the PV's `VolumeMode` is `Filesystem`, then this field may be used
  to specify the filesystem that should be used to mount the volume. If the
  volume has not been formatted and formatting is supported, this value will be
  used to format the volume.
  This value is passed to the CSI driver via the `VolumeCapability` field of
  `ControllerPublishVolumeRequest`, `NodeStageVolumeRequest`, and
  `NodePublishVolumeRequest`.
-->
* `fsType`：如果 PV 的 `VolumeMode` 为 `Filesystem`，那么此字段指定挂载卷时应该使用的文件系统。
  如果卷尚未格式化，并且支持格式化，此值将用于格式化卷。
  此值可以通过 `ControllerPublishVolumeRequest`、`NodeStageVolumeRequest` 和
  `NodePublishVolumeRequest` 的 `VolumeCapability` 字段传递给 CSI 驱动。

<!--
* `volumeAttributes`: A map of string to string that specifies static properties
  of a volume. This map must correspond to the map returned in the
  `volume.attributes` field of the `CreateVolumeResponse` by the CSI driver as
  defined in the [CSI spec](https://github.com/container-storage-interface/spec/blob/master/spec.md#createvolume).
  The map is passed to the CSI driver via the `volume_context` field in the
  `ControllerPublishVolumeRequest`, `NodeStageVolumeRequest`, and
  `NodePublishVolumeRequest`.
-->
* `volumeAttributes`：一个字符串到字符串的映射表，用来设置卷的静态属性。
  该映射必须与 CSI 驱动程序返回的 `CreateVolumeResponse` 中的 `volume.attributes`
  字段的映射相对应；
  [CSI 规范](https://github.com/container-storage-interface/spec/blob/master/spec.md#createvolume)中有相应的定义。
  该映射通过 `ControllerPublishVolumeRequest`、`NodeStageVolumeRequest` 和
  `NodePublishVolumeRequest` 中的 `volume_context` 字段传递给 CSI 驱动。

<!--
* `controllerPublishSecretRef`: A reference to the secret object containing
  sensitive information to pass to the CSI driver to complete the CSI
  `ControllerPublishVolume` and `ControllerUnpublishVolume` calls. This field is
  optional, and may be empty if no secret is required. If the Secret
  contains more than one secret, all secrets are passed.
-->
* `controllerPublishSecretRef`：对包含敏感信息的 Secret 对象的引用；
  该敏感信息会被传递给 CSI 驱动来完成 CSI `ControllerPublishVolume` 和
  `ControllerUnpublishVolume` 调用。
  此字段是可选的；在不需要 Secret 时可以是空的。
  如果 Secret 包含多个 Secret 条目，则所有的 Secret 条目都会被传递。

<!--
* `nodeExpandSecretRef`: A reference to the secret containing sensitive
  information to pass to the CSI driver to complete the CSI
  `NodeExpandVolume` call. This field is optional and may be empty if no
  secret is required. If the object contains more than one secret, all
  secrets are passed. When you have configured secret data for node-initiated
  volume expansion, the kubelet passes that data via the `NodeExpandVolume()`
  call to the CSI driver. All supported versions of Kubernetes offer the
  `nodeExpandSecretRef` field, and have it available by default. Kubernetes releases
  prior to v1.25 did not include this support.
* Enable the [feature gate](/docs/reference/command-line-tools-reference/feature-gates-removed/)
  named `CSINodeExpandSecret` for each kube-apiserver and for the kubelet on every
  node. Since Kubernetes version 1.27, this feature has been enabled by default
  and no explicit enablement of the feature gate is required.
  You must also be using a CSI driver that supports or requires secret data during
  node-initiated storage resize operations.
-->
* `nodeExpandSecretRef`：对包含敏感信息的 Secret 对象的引用，
  该信息会传递给 CSI 驱动以完成 CSI `NodeExpandVolume` 调用。
  此字段是可选的，如果不需要 Secret，则可能是空的。
  如果 Secret 包含多个 Secret 条目，则传递所有 Secret 条目。
  当你为节点初始化的卷扩展配置 Secret 数据时，kubelet 会通过 `NodeExpandVolume()`
  调用将该数据传递给 CSI 驱动。所有受支持的 Kubernetes 版本都提供 `nodeExpandSecretRef` 字段，
  并且默认可用。Kubernetes v1.25 之前的版本不包括此支持。

  为每个 kube-apiserver 和每个节点上的 kubelet 启用名为 `CSINodeExpandSecret`
  的[特性门控](/zh-cn/docs/reference/command-line-tools-reference/feature-gates-removed/)。
  自 Kubernetes 1.27 版本起，此特性已默认启用，无需显式启用特性门控。
  在节点初始化的存储大小调整操作期间，你还必须使用支持或需要 Secret 数据的 CSI 驱动。

<!--
* `nodePublishSecretRef`: A reference to the secret object containing
  sensitive information to pass to the CSI driver to complete the CSI
  `NodePublishVolume` call. This field is optional and may be empty if no
  secret is required. If the secret object contains more than one secret, all
  secrets are passed.
-->
* `nodePublishSecretRef`：对包含敏感信息的 Secret 对象的引用。
  该信息传递给 CSI 驱动来完成 CSI `NodePublishVolume` 调用。
  此字段是可选的，如果不需要 Secret，则可能是空的。
  如果 Secret 对象包含多个 Secret 条目，则传递所有 Secret 条目。

<!--
* `nodeStageSecretRef`: A reference to the secret object containing
  sensitive information to pass to the CSI driver to complete the CSI
  `NodeStageVolume` call. This field is optional and may be empty if no secret
  is required. If the Secret contains more than one secret, all secrets
  are passed.
-->
* `nodeStageSecretRef`：对包含敏感信息的 Secret 对象的引用，
  该信息会传递给 CSI 驱动以完成 CSI `NodeStageVolume` 调用。
  此字段是可选的，如果不需要 Secret，则可能是空的。
  如果 Secret 包含多个 Secret 条目，则传递所有 Secret 条目。

<!--
#### CSI raw block volume support
-->
#### CSI 原始块卷支持    {#csi-raw-block-volume-support}

{{< feature-state for_k8s_version="v1.18" state="stable" >}}

<!--
Vendors with external CSI drivers can implement raw block volume support
in Kubernetes workloads.
-->
具有外部 CSI 驱动程序的供应商能够在 Kubernetes 工作负载中实现原始块卷支持。

<!--
You can set up your
[PersistentVolume/PersistentVolumeClaim with raw block volume support](/docs/concepts/storage/persistent-volumes/#raw-block-volume-support)
as usual, without any CSI-specific changes.
-->
你可以和以前一样，
安装自己的[带有原始块卷支持的 PV/PVC](/zh-cn/docs/concepts/storage/persistent-volumes/#raw-block-volume-support)，
采用 CSI 对此过程没有影响。

<!--
#### CSI ephemeral volumes
-->
#### CSI 临时卷   {#csi-ephemeral-volumes}

{{< feature-state for_k8s_version="v1.25" state="stable" >}}

<!--
You can directly configure CSI volumes within the Pod
specification. Volumes specified in this way are ephemeral and do not
persist across Pod restarts. See
[Ephemeral Volumes](/docs/concepts/storage/ephemeral-volumes/#csi-ephemeral-volumes)
for more information.
-->
你可以直接在 Pod 规约中配置 CSI 卷。采用这种方式配置的卷都是临时卷，
无法在 Pod 重新启动后继续存在。
进一步的信息可参阅[临时卷](/zh-cn/docs/concepts/storage/ephemeral-volumes/#csi-ephemeral-volumes)。

<!--
For more information on how to develop a CSI driver, refer to the
[kubernetes-csi documentation](https://kubernetes-csi.github.io/docs/)
-->
有关如何开发 CSI 驱动的更多信息，请参考 [kubernetes-csi 文档](https://kubernetes-csi.github.io/docs/)。

<!--
#### Windows CSI proxy
-->
#### Windows CSI 代理  {#windows-csi-proxy}

{{< feature-state for_k8s_version="v1.22" state="stable" >}}

<!--
CSI node plugins need to perform various privileged
operations like scanning of disk devices and mounting of file systems. These operations
differ for each host operating system. For Linux worker nodes, containerized CSI node
plugins are typically deployed as privileged containers. For Windows worker nodes,
privileged operations for containerized CSI node plugins are supported using
[csi-proxy](https://github.com/kubernetes-csi/csi-proxy), a community-managed,
stand-alone binary that needs to be pre-installed on each Windows node.

For more details, refer to the deployment guide of the CSI plugin you wish to deploy.
-->
CSI 节点插件需要执行多种特权操作，例如扫描磁盘设备和挂载文件系统等。
这些操作在每个宿主机操作系统上都是不同的。对于 Linux 工作节点而言，容器化的 CSI
节点插件通常部署为特权容器。对于 Windows 工作节点而言，容器化 CSI
节点插件的特权操作是通过 [csi-proxy](https://github.com/kubernetes-csi/csi-proxy)
来支持的。csi-proxy 是一个由社区管理的、独立的可执行二进制文件，
需要被预安装到每个 Windows 节点上。

要了解更多的细节，可以参考你要部署的 CSI 插件的部署指南。

<!--
#### Migrating to CSI drivers from in-tree plugins
-->
#### 从树内插件迁移到 CSI 驱动程序  {#migrating-to-csi-drivers-from-in-tree-plugins}

{{< feature-state for_k8s_version="v1.25" state="stable" >}}

<!--
The `CSIMigration` feature directs operations against existing in-tree
plugins to corresponding CSI plugins (which are expected to be installed and configured).
As a result, operators do not have to make any
configuration changes to existing Storage Classes, PersistentVolumes, or PersistentVolumeClaims
(referring to in-tree plugins) when transitioning to a CSI driver that supersedes an in-tree plugin.
-->
`CSIMigration` 特性针对现有树内插件的操作会被定向到相应的 CSI 插件（应已安装和配置）。
因此，操作员在过渡到取代树内插件的 CSI 驱动时，无需对现有存储类、PV 或 PVC（指树内插件）进行任何配置更改。

{{< note >}}
<!--
Existing PVs created by a in-tree volume plugin can still be used in the future without any configuration
changes, even after the migration to CSI is completed for that volume type, and even after you upgrade to a
version of Kubernetes that doesn't have compiled-in support for that kind of storage.

As part of that migration, you - or another cluster administrator - **must** have installed and configured
the appropriate CSI driver for that storage. The core of Kubernetes does not install that software for you.
-->
即使你针对这种卷完成了 CSI 迁移且你升级到不再内置对这种存储类别的支持的 Kubernetes 版本，
现有的由树内卷插件所创建的 PV 在未来无需进行任何配置更改就可以使用，

作为迁移的一部分，你或其他集群管理员**必须**安装和配置适用于该存储的 CSI 驱动。
Kubernetes 不会为你安装该软件。

---

<!--
After that migration, you can also define new PVCs and PVs that refer to the legacy, built-in
storage integrations.
Provided you have the appropriate CSI driver installed and configured, the PV creation continues
to work, even for brand-new volumes. The actual storage management now happens through
the CSI driver.
-->
在完成迁移之后，你也可以定义新的 PVC 和 PV，引用原来的、内置的集成存储。
只要你安装并配置了适当的 CSI 驱动，即使是全新的卷，PV 的创建仍然可以继续工作。
实际的存储管理现在通过 CSI 驱动来进行。
{{< /note >}}

<!--
The operations and features that are supported include:
provisioning/delete, attach/detach, mount/unmount, and resizing of volumes.
-->
所支持的操作和特性包括：配备（Provisioning）/删除、挂接（Attach）/解挂（Detach）、
挂载（Mount）/卸载（Unmount）和调整卷大小。

<!--
In-tree plugins that support `CSIMigration` and have a corresponding CSI driver implemented
are listed in [Removed volume types](/docs/reference/storage/volume-types/#removed-volume-types).
-->
[已移除的卷类型](/zh-cn/docs/reference/storage/volume-types/#removed-volume-types)中列出了支持 `CSIMigration` 并已实现相应 CSI
驱动程序的树内插件。

<!--
### flexVolume (deprecated)   {#flexvolume}
-->
### flexVolume（已弃用）   {#flexvolume}

{{< feature-state for_k8s_version="v1.23" state="deprecated" >}}

<!--
FlexVolume is an out-of-tree plugin interface that uses an exec-based model to interface
with storage drivers. The FlexVolume driver binaries must be installed in a pre-defined
volume plugin path on each node, and in some cases, the control plane nodes as well.

Pods interact with FlexVolume drivers through the `flexVolume` in-tree volume plugin.
-->
FlexVolume 是一个使用基于 exec 的模型来与驱动程序对接的树外插件接口。
用户必须在每个节点上的预定义卷插件路径中安装 FlexVolume
驱动程序可执行文件，在某些情况下，控制平面节点中也要安装。

Pod 通过 `flexvolume` 树内插件与 FlexVolume 驱动程序交互。

<!--
The following FlexVolume [plugins](https://github.com/Microsoft/K8s-Storage-Plugins/tree/master/flexvolume/windows),
deployed as PowerShell scripts on the host, support Windows nodes:
-->
下面的 FlexVolume
[插件](https://github.com/Microsoft/K8s-Storage-Plugins/tree/master/flexvolume/windows)以
PowerShell 脚本的形式部署在宿主机系统上，支持 Windows 节点：

* [SMB](https://github.com/microsoft/K8s-Storage-Plugins/tree/master/flexvolume/windows/plugins/microsoft.com~smb.cmd)
* [iSCSI](https://github.com/microsoft/K8s-Storage-Plugins/tree/master/flexvolume/windows/plugins/microsoft.com~iscsi.cmd)

{{< note >}}
<!--
FlexVolume is deprecated. Using an out-of-tree CSI driver is the recommended way to integrate external storage with Kubernetes.

Maintainers of the FlexVolume driver should implement a CSI Driver and help to migrate users of FlexVolume drivers to CSI.
Users of FlexVolume should move their workloads to use the equivalent CSI Driver.
-->
FlexVolume 已被弃用。推荐使用树外 CSI 驱动来将外部存储整合进 Kubernetes。

FlexVolume 驱动的维护者应开发一个 CSI 驱动并帮助用户从 FlexVolume 驱动迁移到 CSI。
FlexVolume 用户应迁移工作负载以使用对等的 CSI 驱动。
{{< /note >}}

<!--
## Mount propagation
-->
## 挂载卷的传播   {#mount-propagation}

{{< caution >}}
<!--
Mount propagation is a low-level feature that does not work consistently on all
volume types. The Kubernetes project recommends only using mount propagation with `hostPath`
or memory-backed `emptyDir` volumes. See
[Kubernetes issue #95049](https://github.com/kubernetes/kubernetes/issues/95049)
for more context.
-->
挂载卷的传播是一项底层功能，不能在所有类型的卷中以一致的方式工作。
建议只在 `hostPath` 或基于内存的 `emptyDir` 卷中使用。
详情请参考[讨论](https://github.com/kubernetes/kubernetes/issues/95049)。
{{< /caution >}}

<!--
Mount propagation allows for sharing volumes mounted by a container to
other containers in the same Pod, or even to other pods on the same node.

Mount propagation of a volume is controlled by the `mountPropagation` field
in `containers[*].volumeMounts`. Its values are:
-->
挂载卷的传播能力允许将容器安装的卷共享到同一 Pod 中的其他容器，甚至共享到同一节点上的其他 Pod。

卷的挂载传播特性由 `containers[*].volumeMounts` 中的 `mountPropagation` 字段控制，
它的值包括：

<!--
* `None` - This volume mount will not receive any subsequent mounts
  that are mounted to this volume or any of its subdirectories by the host.
  In a similar fashion, no mounts created by the container will be visible on
  the host. This is the default mode.

  This mode is equal to `rprivate` mount propagation as described in
  [`mount(8)`](https://man7.org/linux/man-pages/man8/mount.8.html)

  However, the CRI runtime may choose `rslave` mount propagation (i.e.,
  `HostToContainer`) when `rprivate` propagation is not applicable.
  cri-dockerd (Docker) is known to choose `rslave` mount propagation when the
  mount source contains the Docker daemon's root directory (`/var/lib/docker`).
-->
* `None` - 此卷挂载将不会感知到主机后续在此卷或其任何子目录上执行的挂载变化。
  类似的，容器所创建的卷挂载在主机上是不可见的。这是默认模式。

  该模式等同于 [`mount(8)`](https://man7.org/linux/man-pages/man8/mount.8.html) 中描述的
  `rprivate` 挂载传播选项。

  然而，当 `rprivate` 传播选项不适用时，CRI 运行时可以转为选择 `rslave` 挂载传播选项
  （即 `HostToContainer`）。当挂载源包含 Docker 守护进程的根目录（`/var/lib/docker`）时，
  cri-dockerd（Docker）已知可以选择 `rslave` 挂载传播选项。

<!--
* `HostToContainer` - This volume mount will receive all subsequent mounts
  that are mounted to this volume or any of its subdirectories.

  In other words, if the host mounts anything inside the volume mount, the
  container will see it mounted there.

  Similarly, if any Pod with `Bidirectional` mount propagation to the same
  volume mounts anything there, the container with `HostToContainer` mount
  propagation will see it.

  This mode is equal to `rslave` mount propagation as described in the
  [`mount(8)`](https://man7.org/linux/man-pages/man8/mount.8.html)
-->
* `HostToContainer` - 此卷挂载将会感知到主机后续针对此卷或其任何子目录的挂载操作。

  换句话说，如果主机在此挂载卷中挂载任何内容，容器将能看到它被挂载在那里。

  类似的，配置了 `Bidirectional` 挂载传播选项的 Pod 如果在同一卷上挂载了内容，挂载传播设置为
  `HostToContainer` 的容器都将能看到这一变化。

  该模式等同于 [`mount(8)`](https://man7.org/linux/man-pages/man8/mount.8.html)
  中描述的 `rslave` 挂载传播选项。

<!--
* `Bidirectional` - This volume mount behaves the same as the `HostToContainer` mount.
  In addition, all volume mounts created by the container will be propagated
  back to the host and to all containers of all Pods that use the same volume.

  A typical use case for this mode is a Pod with a FlexVolume or CSI driver, or
  a Pod that needs to mount something on the host using a `hostPath` volume.

  This mode is equal to `rshared` mount propagation as described in the
  [`mount(8)`](https://man7.org/linux/man-pages/man8/mount.8.html)
-->
* `Bidirectional` - 这种卷挂载和 `HostToContainer` 挂载表现相同。
  另外，容器创建的卷挂载将被传播回至主机和使用同一卷的所有 Pod 的所有容器。

  该模式的典型用例是带有 FlexVolume 或 CSI 驱动的 Pod，或者需要通过
  `hostPath` 卷在主机上挂载某些东西的 Pod。

  该模式等同于 [`mount(8)`](https://man7.org/linux/man-pages/man8/mount.8.html) 中描述的
  `rshared` 挂载传播选项。

  {{< warning >}}
  <!--
  `Bidirectional` mount propagation can be dangerous. It can damage
  the host operating system and therefore, it is allowed only in privileged
  containers. Familiarity with Linux kernel behavior is strongly recommended.
  In addition, any volume mounts created by containers in Pods must be destroyed
  (unmounted) by the containers on termination.
  -->
  
  `Bidirectional` 形式的挂载传播可能比较危险。
  它可以破坏主机操作系统，因此它只被允许在特权容器中使用。
  强烈建议你熟悉 Linux 内核行为。
  此外，由 Pod 中的容器创建的任何卷挂载必须在终止时由容器销毁（卸载）。
  {{< /warning >}}

<!--
## Read-only mounts

A mount can be made read-only by setting the `.spec.containers[*].volumeMounts[*].readOnly`
field to `true`.
This does not make the volume itself read-only, but that specific container will
not be able to write to it.
Other containers in the Pod may mount the same volume as read-write.
-->
## 只读挂载   {#read-only-mounts}

通过将 `.spec.containers[*].volumeMounts[*].readOnly` 字段设置为 `true` 可以使挂载只读。
这不会使卷本身只读，但该容器将无法写入此卷。
Pod 中的其他容器可以以读写方式挂载同一个卷。

<!--
On Linux, read-only mounts are not recursively read-only by default.
For example, consider a Pod that mounts the hosts `/mnt` as a `hostPath` volume. If
there is another filesystem mounted read-write on `/mnt/<SUBMOUNT>` (such as tmpfs,
NFS, or USB storage), the volume mounted into the container(s) will also have a writeable
`/mnt/<SUBMOUNT>`, even if the mount itself was specified as read-only.
-->
在 Linux 上，只读挂载默认不会以递归方式只读。
假如有一个 Pod 将主机的 `/mnt` 挂载为 `hostPath` 卷。
如果在 `/mnt/<SUBMOUNT>` 上有另一个以读写方式挂载的文件系统（如 tmpfs、NFS 或 USB 存储），
即使挂载本身被指定为只读，挂载到容器中的卷 `/mnt/<SUBMOUNT>` 也是可写的。

<!--
### Recursive read-only mounts
-->
### 递归只读挂载    {#recursive-read-only-mounts}

{{< feature-state feature_gate_name="RecursiveReadOnlyMounts" >}}

<!--
Recursive read-only mounts can be enabled by setting the
`RecursiveReadOnlyMounts` [feature gate](/docs/reference/command-line-tools-reference/feature-gates/)
for kubelet and kube-apiserver, and setting the `.spec.containers[*].volumeMounts[*].recursiveReadOnly`
field for a Pod.
-->
通过为 kubelet 和 kube-apiserver 设置 `RecursiveReadOnlyMounts`
[特性门控](/zh-cn/docs/reference/command-line-tools-reference/feature-gates/)，
并为 Pod 设置 `.spec.containers[*].volumeMounts[*].recursiveReadOnly` 字段，
递归只读挂载可以被启用。

<!--
The allowed values are:

* `Disabled` (default): no effect.
-->
允许的值为：

* `Disabled`（默认）：无效果。

<!--
* `Enabled`: makes the mount recursively read-only.
  Needs all the following requirements to be satisfied:

  * `readOnly` is set to `true`
  * `mountPropagation` is unset, or set to `None`
  * The host is running with Linux kernel v5.12 or later
  * The [CRI-level](/docs/concepts/architecture/cri) container runtime supports recursive read-only mounts
  * The OCI-level container runtime supports recursive read-only mounts.
    
  It will fail if any of these is not true.
-->
* `Enabled`：使挂载递归只读。需要满足以下所有要求：

  * `readOnly` 设置为 `true`
  * `mountPropagation` 不设置，或设置为 `None`
  * 主机运行 Linux 内核 v5.12 或更高版本
  * [CRI 级别](/zh-cn/docs/concepts/architecture/cri)的容器运行时支持递归只读挂载
  * OCI 级别的容器运行时支持递归只读挂载

  如果其中任何一个不满足，递归只读挂载将会失败。

<!--
* `IfPossible`: attempts to apply `Enabled`, and falls back to `Disabled`
  if the feature is not supported by the kernel or the runtime class.

Example:
-->
* `IfPossible`：尝试应用 `Enabled`，如果内核或运行时类不支持该特性，则回退为 `Disabled`。

示例：

{{% code_sample file="storage/rro.yaml" %}}

<!--
When this property is recognized by kubelet and kube-apiserver,
the `.status.containerStatuses[*].volumeMounts[*].recursiveReadOnly` field is set to either
`Enabled` or `Disabled`.
-->
当此属性被 kubelet 和 kube-apiserver 识别到时，
`.status.containerStatuses[*].volumeMounts[*].recursiveReadOnly` 字段将被设置为
`Enabled` 或 `Disabled`。

<!--
## File owner

### User ownership (UID)
-->
## 文件属主

### 属主（UID）

{{< feature-state feature_gate_name="AtomicWriteVolumeUserFields" >}}

<!--
For `configMap`, `secret`, `downwardAPI` and `projected` volumes, file user ownership (UID) can be configured
using the `defaultUser` and `user` fields.

When `defaultUser` is specified at the volume level, it sets the owner UID for all its data files at creation time.
At the item level, the `user` field controls owner UID of an individual file and takes precedence over `defaultUser`.

Example:
-->
对于 `configMap`、`secret`、`downwardAPI` 和 `projected` 卷，
可以使用 `defaultUser` 和 `user` 字段配置文件属主（UID）。

在卷级别指定 `defaultUser` 时，会在创建时设置该卷所有数据文件的属主 UID。
在项级别，`user` 字段控制单个文件的属主 UID，且优先于 `defaultUser`。

示例：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-user-fields-example
spec:
  containers:
  - name: test
    image: busybox:1.28
    command: ['sh', '-c', 'echo "The app is running!" && tail -f /dev/null']
    volumeMounts:
    - name: volA
      mountPath: /mnt/volA
    - name: volB
      mountPath: /mnt/volB
    - name: volC
      mountPath: /mnt/volC
  volumes:
  - name: volA
    configMap:
      defaultUser: 1000
      name: cm1
      items:
      - key: foo # Owner=defaultUser
        path: foo
      - key: bar # Owner=user
        path: bar
        user: 1001
  - name: volB
    secret: # Owner=defaultUser
      defaultUser: 1000
      secretName: secret1
  - name: volC
    projected:
      sources:
      - secret:
          name: secret2
          items:
          - key: moo # Owner=root
            path: moo
          - key: baa # Owner=user
            path: baa
            user: 1000
```

<!--
### Group ownership (GID)

Volume file group ownership (GID) is controlled by the pod's `spec.securityContext.fsGroup`.

For detailed configuration steps, refer to
[Configure a Security Context for a Pod or Container](/docs/tasks/configure-pod-container/security-context/).
-->
### 属组（GID）

卷文件的属组（GID）由 Pod 的 `spec.securityContext.fsGroup` 控制。

有关详细配置步骤，请参阅[为 Pod 或容器配置安全上下文](/zh-cn/docs/tasks/configure-pod-container/security-context/)。

<!--
#### Implementations {#implementations-rro}
-->
#### 实现   {#implementations-rro}

{{% thirdparty-content %}}

<!--
The following container runtimes are known to support recursive read-only mounts.

CRI-level:

- [containerd](https://containerd.io/), since v2.0
- [CRI-O](https://cri-o.io/), since v1.30

OCI-level:

- [runc](https://runc.io/), since v1.1
- [crun](https://github.com/containers/crun), since v1.8.6
-->
以下容器运行时已知支持递归只读挂载。

CRI 级别：

- [containerd](https://containerd.io/)，自 v2.0 起
- [CRI-O](https://cri-o.io/)，自 v1.30 起

OCI 级别：

- [runc](https://runc.io/)，自 v1.1 起
- [crun](https://github.com/containers/crun)，自 v1.8.6 起

<!--
## Bind mount options
-->
## 绑定挂载选项

{{< feature-state feature_gate_name="VolumeBindMountOptions" >}}

<!--
The `.spec.containers[*].volumeMounts[*].bindMountOptions` field lets you apply security-related
Linux bind mount flags to any volume mount. The allowed values are:

* `noexec` - prevents execution of binaries on the mounted volume
* `nodev` - ignores device special files on the mounted volume
* `nosuid` - ignores set-user-identifier or set-group-identifier bits on the mounted volume

These options apply per container, so different containers in the same Pod can mount
the same volume with different bind mount options. The field is not supported with
[image volumes](/docs/reference/storage/volume-types/#image).
-->
`.spec.containers[*].volumeMounts[*].bindMountOptions` 字段用于将安全相关的
Linux bind 挂载标志应用于任何卷挂载。允许的值为：

* `noexec` - 禁止在已挂载卷上执行二进制文件
* `nodev` - 忽略已挂载卷上的设备特殊文件
* `nosuid` - 忽略已挂载卷上的 set-user-identifier（SUID）和 set-group-identifier（SGID）位

这些选项按容器分别生效，因此同一 Pod 中的不同容器可以以不同的 bind 挂载选项挂载同一卷。该字段不支持用于[镜像卷](/zh-cn/docs/reference/storage/volume-types/#image)。

{{< note >}}
<!--
The container runtime (such as containerd or CRI-O) must support the `mount_options`
field in the CRI `Mount` message. If the runtime does not advertise support, the kubelet
rejects Pods that use `bindMountOptions`. This field has no effect on Windows nodes.
-->
容器运行时（如 containerd 或 CRI-O）必须支持 CRI `Mount` 消息中的 `mount_options` 字段。
如果运行时未声明支持此字段，kubelet 会拒绝使用 `bindMountOptions` 的 Pod。该字段在 Windows 节点上无效。
{{< /note >}}

## {{% heading "whatsnext" %}}

<!--
Follow an example of [deploying WordPress and MySQL with Persistent Volumes](/docs/tutorials/stateful-application/mysql-wordpress-persistent-volume/).
-->
参考[使用持久卷部署 WordPress 和 MySQL](/zh-cn/docs/tutorials/stateful-application/mysql-wordpress-persistent-volume/)
示例。
