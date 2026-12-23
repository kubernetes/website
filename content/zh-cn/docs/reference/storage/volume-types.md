---
title: 卷类型
content_type: reference
weight: 10
---
<!--
title: Volume Types
content_type: reference
weight: 10
-->

<!-- overview -->

<!--
This page lists details for every in-tree
{{< glossary_tooltip text="volume" term_id="volume" >}} type, including those
that have been deprecated and removed.
-->
本页列出了所有树内 {{< glossary_tooltip text="卷" term_id="volume" >}} 类型的详细信息，
包括已被弃用和已被移除的类型。

<!--
For {{< glossary_tooltip text="CSI" term_id="csi" >}} and
{{< glossary_tooltip text="FlexVolume" term_id="flexvolume" >}}, see
[Out-of-tree volume
plugins](/docs/concepts/storage/volumes/#out-of-tree-volume-plugins).
-->
关于 {{< glossary_tooltip text="CSI" term_id="csi" >}} 和
{{< glossary_tooltip text="FlexVolume" term_id="flexvolume" >}}，
参阅[树外卷插件](/zh-cn/docs/concepts/storage/volumes/#out-of-tree-volume-plugins)。

<!--
For more on volumes, see [Volumes](/docs/concepts/storage/volumes/).
-->
关于卷的更多信息，参阅[卷](/zh-cn/docs/concepts/storage/volumes/)。

<!-- body -->

## configMap

<!--
A [ConfigMap](/docs/tasks/configure-pod-container/configure-pod-configmap/)
provides a way to inject configuration data into Pods.
The data stored in a ConfigMap can be referenced in a volume of type
`configMap` and then consumed by containerized applications running in a Pod.
-->
[ConfigMap](/zh-cn/docs/tasks/configure-pod-container/configure-pod-configmap/)
卷提供了向 Pod 注入配置数据的方法。
ConfigMap 对象中存储的数据可以被 `configMap` 类型的卷引用，
然后被 Pod 中运行的容器化应用使用。

<!--
When referencing a ConfigMap, you provide the name of the ConfigMap in the
volume. You can customize the path to use for a specific
entry in the ConfigMap. The following configuration shows how to mount
the `log-config` ConfigMap onto a Pod called `configmap-pod`:
-->
引用 ConfigMap 时，你需要在卷中提供 ConfigMap 的名称。
你可以为 ConfigMap 中的特定条目自定义要使用的路径。
下面的配置显示了如何将名为 `log-config` 的 ConfigMap 挂载到名为 `configmap-pod` 的 Pod 上：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-pod
spec:
  containers:
    - name: test
      image: busybox:1.28
      command: ['sh', '-c', 'echo "The app is running!" && tail -f /dev/null']
      volumeMounts:
        - name: config-vol
          mountPath: /etc/config
  volumes:
    - name: config-vol
      configMap:
        name: log-config
        items:
          - key: log_level
            path: log_level.conf
```

<!--
The `log-config` ConfigMap is mounted as a volume, and all contents stored in
its `log_level` entry are mounted into the Pod at path `/etc/config/log_level.conf`.
Note that this path is derived from the volume's `mountPath` and the `path`
keyed with `log_level`.
-->
`log-config` ConfigMap 以卷的形式挂载，并且存储在 `log_level`
条目中的所有内容都被挂载到 Pod 的 `/etc/config/log_level.conf` 路径下。
请注意，这个路径来源于卷的 `mountPath` 和 `log_level` 键对应的 `path`。

{{< note >}}

<!--
* You must [create a ConfigMap](/docs/tasks/configure-pod-container/configure-pod-configmap/#create-a-configmap)
  before you can use it.

* A ConfigMap is always mounted as `readOnly`.

* A container using a ConfigMap as a [`subPath`](/docs/concepts/storage/volumes/#using-subpath) volume mount will not
  receive updates when the ConfigMap changes.

* Text data is exposed as files using the UTF-8 character encoding.
  For other character encodings, use `binaryData`.
-->
* 你必须先[创建 ConfigMap](/zh-cn/docs/tasks/configure-pod-container/configure-pod-configmap/#create-a-configmap)，
  才能使用它。

* ConfigMap 总是以 `readOnly` 的模式挂载。

* 某容器以 [`subPath`](/zh-cn/docs/concepts/storage/volumes/#using-subpath) 卷挂载方式使用 ConfigMap 时，
  若 ConfigMap 发生变化，此容器将无法接收更新。

* 文本数据挂载成文件时采用 UTF-8 字符编码。如果使用其他字符编码形式，可使用
  `binaryData` 字段。

{{< /note >}}

## downwardAPI {#downwardapi}

<!--
A `downwardAPI` volume makes {{< glossary_tooltip term_id="downward-api" text="downward API" >}}
data available to applications. For more details, see
[Downward API](/docs/concepts/workloads/pods/downward-api/).
-->
`downwardAPI` 卷用于为应用提供 {{< glossary_tooltip term_id="downward-api" text="downward API" >}} 数据。
更多详情参阅 [Downward API](/zh-cn/docs/concepts/workloads/pods/downward-api/)。

{{< note >}}
<!--
A container using the downward API as a [`subPath`](/docs/concepts/storage/volumes/#using-subpath) volume mount does not
receive updates when field values change.
-->
容器以 [`subPath`](/zh-cn/docs/concepts/storage/volumes/#using-subpath)
卷挂载方式使用 downward API 时，在字段值更改时将无法接收到它的更新。
{{< /note >}}

## emptyDir {#emptydir}

<!--
For a Pod that defines an `emptyDir` volume, the volume is created when the Pod is assigned to a node.
As the name says, the `emptyDir` volume is initially empty. All containers in the Pod can read and write the same
files in the `emptyDir` volume, though that volume can be mounted at the same
or different paths in each container. When a Pod is removed from a node for
any reason, the data in the `emptyDir` is deleted permanently.
-->
对于定义了 `emptyDir` 卷的 Pod，在 Pod 被指派到某节点时此卷会被创建。
就像其名称所表示的那样，`emptyDir` 卷最初是空的。尽管 Pod 中的容器挂载 `emptyDir`
卷的路径可能相同也可能不同，但这些容器都可以读写 `emptyDir` 卷中相同的文件。
当 Pod 因为某些原因被从节点上删除时，`emptyDir` 卷中的数据也会被永久删除。

{{< note >}}
<!--
A container crashing does *not* remove a Pod from a node. The data in an `emptyDir` volume
is safe across container crashes.
-->
容器崩溃并**不**会导致 Pod 被从节点上移除，因此容器崩溃期间 `emptyDir` 卷中的数据是安全的。
{{< /note >}}

<!--
Some uses for an `emptyDir` are:

* scratch space, such as for a disk-based merge sort
* checkpointing a long computation for recovery from crashes
* holding files that a content-manager container fetches while a webserver
  container serves the data
-->
`emptyDir` 的一些用途：

* 暂存空间，例如用于基于磁盘的归并排序。
* 为耗时较长的计算任务提供检查点，以便任务能从崩溃前状态恢复执行。
* 在 Web 服务器容器提供数据时，保存内容管理器容器获取的文件。

<!--
The `emptyDir.medium` field controls where `emptyDir` volumes are stored. By
default `emptyDir` volumes are stored on whatever medium that backs the node
such as disk, SSD, or network storage, depending on your environment. If you set
the `emptyDir.medium` field to `"Memory"`, Kubernetes mounts a tmpfs (RAM-backed
filesystem) for you instead. While tmpfs is very fast, be aware that, unlike
disks, files you write count against the memory limit of the container that wrote them.
-->
`emptyDir.medium` 字段用来控制 `emptyDir` 卷的存储位置。
默认情况下，`emptyDir` 卷存储在该节点所使用的介质上；
此处的介质可以是磁盘、SSD 或网络存储，这取决于你的环境。
你可以将 `emptyDir.medium` 字段设置为 `"Memory"`，
以告诉 Kubernetes 为你挂载 tmpfs（基于 RAM 的文件系统）。
虽然 tmpfs 速度非常快，但要注意：与磁盘不同，
你写入的文件会计入写入这些文件的容器的内存限制。

<!--
A size limit can be specified for the default medium, which limits the capacity
of the `emptyDir` volume. The storage is allocated from
[node ephemeral storage](/docs/concepts/storage/ephemeral-storage/#setting-requests-and-limits-for-local-ephemeral-storage).
If that is filled up from another source (for example, log files or image overlays),
the `emptyDir` may run out of capacity before this limit.
If no size is specified, memory-backed volumes are sized to node allocatable memory.
-->
你可以通过为默认介质指定大小限制，来限制 `emptyDir` 卷的存储容量。
此存储是从[节点临时存储](/zh-cn/docs/concepts/storage/ephemeral-storage/#requests-limits)中分配的。
如果来自其他来源（如日志文件或镜像分层数据）的数据占满了存储，
`emptyDir` 可能会在达到此限制之前发生存储容量不足的问题。
如果未指定大小，基于内存的卷的大小将设置为节点可分配内存的大小。

{{< caution >}}
<!--
Please check [here](/docs/concepts/configuration/manage-resources-containers/#memory-backed-emptydir)
for points to note in terms of resource management when using memory-backed `emptyDir`.
-->
使用基于内存的 `emptyDir` 卷时，
请查阅[此处](/zh-cn/docs/concepts/configuration/manage-resources-containers/#memory-backed-emptydir)，
了解有关资源管理方面的注意事项。
{{< /caution >}}

{{< feature-state feature_gate_name="EmptyDirVolumeMode" >}}

<!--
The `emptyDir.mode` field lets you set Unix permission bits on the emptyDir directory,
specifying a value between `0000` and `01777` (octal). This follows the same pattern as the
`defaultMode` field on Secret and ConfigMap volumes. If `mode` is not specified, the
directory is created with the default `0777` permissions.
-->
`emptyDir.mode` 字段用于设置 emptyDir 目录的 Unix 权限位，
取值范围为 `0000` 到 `01777`（八进制）。
这与 Secret 和 ConfigMap 卷上 `defaultMode` 字段的用法一致。
如果未指定 `mode`，则目录将以默认的 `0777` 权限创建。

<!--
Setting a custom mode is useful when you want to restrict access to owner and group only
(for example, `0750`), or set the sticky bit on a shared directory so that only file owners
can delete their own files (for example, `01777`).
-->
设置自定义模式适用于以下场景：仅允许属主和属组访问（例如 `0750`），
或者在共享目录上设置粘滞位，使得只有文件属主才能删除自己的文件（例如 `01777`）。

{{< note >}}
<!--
If `fsGroup` is set in the Pod's security context, the group permissions applied by
`fsGroup` override the `mode` specified here. The `mode` field has no effect on Windows.
-->
如果在 Pod 的安全上下文中设置了 `fsGroup`，则 `fsGroup` 所应用的组权限会覆盖此处指定的 `mode`。
`mode` 字段在 Windows 上无效。
{{< /note >}}

<!--
### emptyDir configuration example
-->
### emptyDir 配置示例   {#emptydir-configuration-example}

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pd
spec:
  containers:
  - image: registry.k8s.io/test-webserver
    name: test-container
    volumeMounts:
    - mountPath: /cache
      name: cache-volume
  volumes:
  - name: cache-volume
    emptyDir:
      sizeLimit: 500Mi
```

<!--
### emptyDir memory configuration example
-->
### emptyDir 内存配置示例   {#emptydir-memory-configuration-example}

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pd
spec:
  containers:
  - image: registry.k8s.io/test-webserver
    name: test-container
    volumeMounts:
    - mountPath: /cache
      name: cache-volume
  volumes:
  - name: cache-volume
    emptyDir:
      sizeLimit: 500Mi
      medium: Memory
```

<!--
### emptyDir and in-place Pod resizing
-->
### emptyDir 与就地调整 Pod 大小   {#emptydir-and-in-place-pod-resizing}

{{< feature-state feature_gate_name="InPlacePodVerticalScalingMemoryBackedVolumes" >}}

<!--
When the `InPlacePodVerticalScalingMemoryBackedVolumes` feature gate is enabled, you can dynamically adjust the `sizeLimit` of memory-backed (`medium: Memory`) `emptyDir` volumes, without restarting the Pod or its containers.
-->
启用 `InPlacePodVerticalScalingMemoryBackedVolumes` 特性门控后，
你可以动态调整基于内存的（`medium: Memory`）`emptyDir` 卷的 `sizeLimit`，
而无需重启 Pod 或其容器。

<!--
For more details, see [Resize CPU and Memory Resources assigned to Containers](/docs/tasks/configure-pod-container/resize-container-resources/#resizing-memory-backed-emptydir-volumes).
-->
更多详情参阅[调整分配给容器的 CPU 和内存资源](/zh-cn/docs/tasks/configure-pod-container/resize-container-resources/)。

<!--
### emptyDir permissions configuration example
-->
### emptyDir 权限配置示例   {#emptydir-permissions-configuration-example}

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pd
spec:
  containers:
  - image: registry.k8s.io/test-webserver
    name: test-container
    volumeMounts:
    - mountPath: /cache
      name: cache-volume
  volumes:
  - name: cache-volume
    emptyDir:
      mode: 01777
```

## ephemeral {#ephemeral}

<!--
An `ephemeral` volume is a temporary volume that Kubernetes creates and
deletes with the lifecycle of the pod.
For more details, see
[generic ephemeral volumes](/docs/concepts/storage/ephemeral-volumes/#generic-ephemeral-volumes).
-->
`ephemeral` 卷是一种临时卷，Kubernetes 会随 Pod 的生命周期创建和删除这类卷。
更多详情参阅[通用临时卷](/zh-cn/docs/concepts/storage/ephemeral-volumes/#generic-ephemeral-volumes)。

<!--
## fc (fibre channel) {#fc}
-->
## fc（光纤通道）   {#fc}

<!--
An `fc` volume type allows an existing fibre channel block storage volume
to be mounted in a Pod. You can specify single or multiple target world wide names (WWNs)
using the parameter `targetWWNs` in your Volume configuration. If multiple WWNs are specified,
targetWWNs expect that those WWNs are from multi-path connections.
-->
`fc` 卷类型允许将现有的光纤通道块存储卷挂载到 Pod 中。
可以使用卷配置中的参数 `targetWWNs` 来指定单个或多个目标 WWN（World Wide Names）。
如果指定了多个 WWN，targetWWNs 期望这些 WWN 来自多路径连接。

{{< note >}}
<!--
You must configure FC SAN Zoning to allocate and mask those LUNs (volumes) to the target WWNs
beforehand so that Kubernetes hosts can access them.
-->
你必须配置 FC SAN Zoning，以便预先向目标 WWN 分配和屏蔽这些 LUN（卷），
这样 Kubernetes 主机才可以访问它们。
{{< /note >}}

<!--
## gitRepo (disabled) {#gitrepo}
-->
## gitRepo（已禁用）   {#gitrepo}

{{< warning >}}

<!--
Kubernetes {{< skew latestVersion >}} does *not* include the `gitRepo` volume
driver. The last version that provided a way to use this driver was Kubernetes
v1.35, and it has been deprecated since the [v1.11](/releases/1.11) minor
release.
-->
Kubernetes {{< skew latestVersion >}} **不**包含 `gitRepo` 卷驱动。
提供使用此驱动方法的最后一个版本是 Kubernetes v1.35，
并且自从 [v1.11](/zh-cn/releases/1.11) 小版本发布以来，它已被弃用。

<!--
To provision a Pod that has a Git repository mounted, you can mount an
[`emptyDir`](#emptydir) volume into an [init container](/docs/concepts/workloads/pods/init-containers/)
that clones the repo using Git, then mount the [EmptyDir](#emptydir) into the Pod's container.
-->
如果需要制备已挂载 Git 仓库的 Pod，你可以将 [`emptyDir`](#emptydir) 卷挂载到
[Init 容器](/zh-cn/docs/concepts/workloads/pods/init-containers/)中，
使用 Git 命令完成仓库的克隆操作，然后将 [emptyDir](#emptydir) 卷挂载到 Pod 的容器中。

---

<!--
You can restrict the use of `gitRepo` volumes in your cluster using
[policies](/docs/concepts/policy/), such as
[ValidatingAdmissionPolicy](/docs/reference/access-authn-authz/validating-admission-policy/).
You can use the following Common Expression Language (CEL) expression as
part of a policy to reject use of `gitRepo` volumes:
-->
你可以使用 [ValidatingAdmissionPolicy](/zh-cn/docs/reference/access-authn-authz/validating-admission-policy/)
这类[策略](/zh-cn/docs/concepts/policy/)来限制在你的集群中使用 `gitRepo` 卷。
你可以使用以下通用表达语言（CEL）表达式作为策略的一部分，以拒绝使用 `gitRepo` 卷：

```cel
!has(object.spec.volumes) || !object.spec.volumes.exists(v, has(v.gitRepo))
```

{{< /warning >}}

## hostPath {#hostpath}

<!--
A `hostPath` volume mounts a file or directory from the host node's filesystem
into your Pod. This is not something that most Pods will need, but it offers a
powerful escape hatch for some applications.
-->
`hostPath` 卷能将主机节点文件系统上的文件或目录挂载到你的 Pod 中。
虽然这不是大多数 Pod 需要的，但是它为一些应用提供了强大的逃生舱。

{{< warning >}}
<!--
Using the `hostPath` volume type presents many security risks.
If you can avoid using a `hostPath` volume, you should. For example,
define a [`local` PersistentVolume](#local), and use that instead.
-->
使用 `hostPath` 类型的卷存在许多安全风险。如果可以，你应该尽量避免使用 `hostPath` 卷。
例如，你可以改为定义并使用一个 [`local` 持久卷](#local)。

<!--
If you are restricting access to specific directories on the node using
admission-time validation, that restriction is only effective when you
additionally require that any mounts of that `hostPath` volume are
**read only**. If you allow a read-write mount of any host path by an
untrusted Pod, the containers in that Pod may be able to subvert the
read-write host mount.
-->
如果你通过准入时的验证来限制对节点上特定目录的访问，这种限制只有在你额外要求所有
`hostPath` 卷的挂载都是**只读**的情况下才有效。
如果你允许不受信任的 Pod 以读写方式挂载任意主机路径，
则该 Pod 中的容器可能会破坏可读写主机挂载卷的安全性。

---

<!--
Take care when using `hostPath` volumes, whether these are mounted as read-only
or as read-write, because:
-->
无论 `hostPath` 卷是以只读还是读写方式挂载，使用时都需要小心，这是因为：

<!--
* Access to the host filesystem can expose privileged system credentials (such as for the kubelet) or privileged APIs
  (such as the container runtime socket) that can be used for container escape or to attack other
  parts of the cluster.
* Pods with identical configuration (such as created from a PodTemplate) may
  behave differently on different nodes due to different files on the nodes.
* `hostPath` volume usage is not treated as ephemeral storage usage.
  You need to monitor the disk usage by yourself because excessive `hostPath` disk
  usage will lead to disk pressure on the node.
-->
* 访问主机文件系统可能会暴露特权系统凭证（例如 kubelet 的凭证）或特权 API（例如容器运行时套接字），
  这些可以被用于容器逃逸或攻击集群的其他部分。
* 具有相同配置的 Pod（例如基于 PodTemplate 创建的 Pod）可能会由于节点上的文件不同而在不同节点上表现出不同的行为。
* `hostPath` 卷的用量不会被视为临时存储用量。
  你需要自己监控磁盘使用情况，因为过多的 `hostPath` 磁盘使用量会导致节点上的磁盘压力。

{{< /warning >}}

<!--
Some uses for a `hostPath` are:

* running a container that needs access to node-level system components
  (such as a container that transfers system logs to a central location,
  accessing those logs using a read-only mount of `/var/log`)
* making a configuration file stored on the host system available read-only
  to a {{< glossary_tooltip text="static Pod" term_id="static-pod" >}};
  unlike normal Pods, static Pods cannot access ConfigMaps
-->
`hostPath` 的一些用法有：

* 运行一个需要访问节点级系统组件的容器
  （例如一个将系统日志传输到集中位置的容器，使用只读挂载 `/var/log` 来访问这些日志）
* 让存储在主机系统上的配置文件可以被{{< glossary_tooltip text="静态 Pod" term_id="static-pod" >}}
  以只读方式访问；与普通 Pod 不同，静态 Pod 无法访问 ConfigMap。

<!--
### `hostPath` volume types

In addition to the required `path` property, you can optionally specify a
`type` for a `hostPath` volume.

The available values for `type` are:
-->
### `hostPath` 卷类型   {#hostpath-volume-types}

除了必需的 `path` 属性外，你还可以选择为 `hostPath` 卷指定 `type`。

`type` 的可用值有：

<!-- empty string represented using U+200C ZERO WIDTH NON-JOINER -->

<!--
| Value | Behavior |
|:------|:---------|
| `‌""` | Empty string (default) is for backward compatibility, which means that no checks will be performed before mounting the `hostPath` volume. |
| `DirectoryOrCreate` | If nothing exists at the given path, an empty directory will be created there as needed with permission set to 0755, having the same group and ownership with Kubelet. |
| `Directory` | A directory must exist at the given path. |
| `FileOrCreate` | If nothing exists at the given path, an empty file will be created there as needed with permission set to 0644, having the same group and ownership with Kubelet. |
| `File` | A file must exist at the given path. |
| `Socket` | A UNIX socket must exist at the given path. |
| `CharDevice` | _(Linux nodes only)_ A character device must exist at the given path. |
| `BlockDevice` | _(Linux nodes only)_ A block device must exist at the given path. |
-->
| 取值  | 行为     |
|:------|:---------|
| `‌""` | 空字符串（默认）用于向后兼容，这意味着在挂载 `hostPath` 卷之前不会执行任何检查。 |
| `DirectoryOrCreate` | 如果在给定路径上什么都不存在，那么将根据需要创建空目录，权限设置为 0755，具有与 kubelet 相同的组和属主信息。 |
| `Directory` | 在给定路径上必须存在的目录。 |
| `FileOrCreate` | 如果在给定路径上什么都不存在，那么将在那里根据需要创建空文件，权限设置为 0644，具有与 kubelet 相同的组和所有权。 |
| `File` | 在给定路径上必须存在的文件。 |
| `Socket` | 在给定路径上必须存在的 UNIX 套接字。 |
| `CharDevice` | **（仅 Linux 节点）** 在给定路径上必须存在的字符设备。 |
| `BlockDevice` | **（仅 Linux 节点）** 在给定路径上必须存在的块设备。 |

{{< caution >}}
<!--
The `FileOrCreate` mode does **not** create the parent directory of the file. If the parent directory
of the mounted file does not exist, the Pod fails to start. To ensure that this mode works,
you can try to mount directories and files separately, as shown in the
[`FileOrCreate` example](#hostpath-fileorcreate-example) for `hostPath`.
-->
`FileOrCreate` 模式**不会**创建文件的父目录。如果挂载文件的父目录不存在，Pod 将启动失败。
为了确保这种模式正常工作，你可以尝试分别挂载目录和文件，
如 `hostPath` 的 [`FileOrCreate` 示例](#hostpath-fileorcreate-example)所示。
{{< /caution >}}

<!--
Some files or directories created on the underlying hosts might only be
accessible by root. You then either need to run your process as root in a
[privileged container](/docs/tasks/configure-pod-container/security-context/)
or modify the file permissions on the host to read from or write to a `hostPath` volume.
-->
下层主机上创建的某些文件或目录只能由 root 用户访问。
此时，你需要在[特权容器](/zh-cn/docs/tasks/configure-pod-container/security-context/)中以
root 身份运行进程，或者修改主机上的文件权限，以便能够从 `hostPath`
卷读取数据（或将数据写入到 `hostPath` 卷）。

<!--
### hostPath configuration example
-->
### hostPath 配置示例   {#hostpath-configuration-example}

{{< tabs name="hostpath_examples" >}}

<!--
Linux node
---
# This manifest mounts /data/foo on the host as /foo inside the
# single container that runs within the hostpath-example-linux Pod.
#
# The mount into the container is read-only.
apiVersion: v1
kind: Pod
metadata:
  name: hostpath-example-linux
spec:
  os: { name: linux }
  nodeSelector:
    kubernetes.io/os: linux
  containers:
  - name: example-container
    image: registry.k8s.io/test-webserver
    volumeMounts:
    - mountPath: /foo
      name: example-volume
      readOnly: true
  volumes:
  - name: example-volume
    # mount /data/foo, but only if that directory already exists
    hostPath:
      path: /data/foo # directory location on host
      type: Directory # this field is optional
-->

{{< tab name="Linux 节点" codelang="yaml" >}}
---
# 此清单将主机上的 "/data/foo" 目录挂载为 hostpath-example-linux Pod 中运行的单个容器内的 "/foo" 目录
#
# 容器中的挂载是只读的
apiVersion: v1
kind: Pod
metadata:
  name: hostpath-example-linux
spec:
  os: { name: linux }
  nodeSelector:
    kubernetes.io/os: linux
  containers:
  - name: example-container
    image: registry.k8s.io/test-webserver
    volumeMounts:
    - mountPath: /foo
      name: example-volume
      readOnly: true
  volumes:
  - name: example-volume
    # 挂载 "/data/foo"，但仅当该目录已经存在时
    hostPath:
      path: /data/foo # 主机上的目录位置
      type: Directory # 此字段可选
{{< /tab >}}

<!--
Windows node
---
# This manifest mounts C:\Data\foo on the host as C:\foo, inside the
# single container that runs within the hostpath-example-windows Pod.
#
# The mount into the container is read-only.
apiVersion: v1
kind: Pod
metadata:
  name: hostpath-example-windows
spec:
  os: { name: windows }
  nodeSelector:
    kubernetes.io/os: windows
  containers:
  - name: example-container
    image: microsoft/windowsservercore:1709
    volumeMounts:
    - name: example-volume
      mountPath: "C:\\foo"
      readOnly: true
  volumes:
    # mount C:\Data\foo from the host, but only if that directory already exists
  - name: example-volume
    hostPath:
      path: "C:\\Data\\foo" # directory location on host
      type: Directory       # this field is optional
-->
{{< tab name="Windows 节点" codelang="yaml" >}}
---
# 此清单将主机上的 "C:\Data\foo" 目录挂载为 hostpath-example-windows Pod
# 中运行的单个容器内的 "C:\foo" 目录
#
# 容器中的挂载是只读的
apiVersion: v1
kind: Pod
metadata:
  name: hostpath-example-windows
spec:
  os: { name: windows }
  nodeSelector:
    kubernetes.io/os: windows
  containers:
  - name: example-container
    image: microsoft/windowsservercore:1709
    volumeMounts:
    - name: example-volume
      mountPath: "C:\\foo"
      readOnly: true
  volumes:
    # 从主机挂载 "C:\Data\foo"，但仅当该目录已经存在时
  - name: example-volume
    hostPath:
      path: "C:\\Data\\foo" # 主机上的目录位置
      type: Directory       # 此字段可选
{{< /tab >}}
{{< /tabs >}}

<!--
### hostPath FileOrCreate configuration example {#hostpath-fileorcreate-example}

The following manifest defines a Pod that mounts `/var/local/aaa`
inside the single container in the Pod. If the node does not
already have a path `/var/local/aaa`, the kubelet creates
it as a directory and then mounts it into the Pod.
-->
### hostPath FileOrCreate 配置示例   {#hostpath-fileorcreate-example}

以下清单定义了一个 Pod，将 `/var/local/aaa` 挂载到 Pod 中的单个容器内。
如果节点上还没有路径 `/var/local/aaa`，kubelet 会创建这一目录，然后将其挂载到 Pod 中。

<!--
If `/var/local/aaa` already exists but is not a directory,
the Pod fails. Additionally, the kubelet attempts to make
a file named `/var/local/aaa/1.txt` inside that directory
(as seen from the host); if something already exists at
that path and isn't a regular file, the Pod fails.

Here's the example manifest:
-->
如果 `/var/local/aaa` 已经存在但不是一个目录，Pod 会失败。
此外，kubelet 还会尝试在该目录内创建一个名为 `/var/local/aaa/1.txt` 的文件（从主机的视角来看）；
如果在该路径上已经存在某个东西且不是常规文件，则 Pod 会失败。

以下是清单示例：

<!--
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-webserver
spec:
  os: { name: linux }
  nodeSelector:
    kubernetes.io/os: linux
  containers:
  - name: test-webserver
    image: registry.k8s.io/test-webserver:latest
    volumeMounts:
    - mountPath: /var/local/aaa
      name: mydir
    - mountPath: /var/local/aaa/1.txt
      name: myfile
  volumes:
  - name: mydir
    hostPath:
      # Ensure the file directory is created.
      path: /var/local/aaa
      type: DirectoryOrCreate
  - name: myfile
    hostPath:
      path: /var/local/aaa/1.txt
      type: FileOrCreate
```
-->
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-webserver
spec:
  os: { name: linux }
  nodeSelector:
    kubernetes.io/os: linux
  containers:
  - name: test-webserver
    image: registry.k8s.io/test-webserver:latest
    volumeMounts:
    - mountPath: /var/local/aaa
      name: mydir
    - mountPath: /var/local/aaa/1.txt
      name: myfile
  volumes:
  - name: mydir
    hostPath:
      # 确保文件所在目录被创建成功。
      path: /var/local/aaa
      type: DirectoryOrCreate
  - name: myfile
    hostPath:
      path: /var/local/aaa/1.txt
      type: FileOrCreate
```

## image

{{< feature-state feature_gate_name="ImageVolume" >}}

<!--
An `image` volume source represents an OCI object (a container image or
artifact) which is available on the kubelet's host machine.

An example of using the `image` volume source is:
-->
`image` 卷源代表一个在 kubelet 主机上可用的 OCI 对象（容器镜像或工件）。

使用 `image` 卷源的一个例子是：

{{% code_sample file="pods/image-volumes.yaml" %}}

<!--
The volume is resolved at Pod startup, depending on which `pullPolicy` value is
provided:
-->
此卷在 Pod 启动时基于所提供的 `pullPolicy` 值进行解析：

<!--
`Always`
: The kubelet always attempts to pull the reference. If the pull fails,
  the kubelet sets the Pod to `Failed`.
-->
`Always`
: kubelet 始终尝试拉取此引用。如果拉取失败，kubelet 会将 Pod 设置为 `Failed`。

<!--
`Never`
: The kubelet never pulls the reference and only uses a local image or artifact.
  The Pod becomes `Failed` if any layers of the image aren't already present locally,
  or if the manifest for that image isn't already cached.
-->
`Never`
: kubelet 从不拉取此引用，仅使用本地镜像或工件。
  如果本地缺少该镜像的任意一层，或者该镜像的清单未被缓存，则 Pod 会变为 `Failed`。

<!--
`IfNotPresent`
: The kubelet pulls if the reference isn't already present on disk. The Pod becomes
  `Failed` if the reference isn't present and the pull fails.
-->
`IfNotPresent`
: 如果引用在磁盘上不存在，kubelet 会进行拉取。
  如果引用不存在且拉取失败，则 Pod 会变为 `Failed`。

<!--
The volume gets re-resolved if the Pod gets deleted and recreated, which means
that new remote content will become available on Pod recreation. A failure to
resolve or pull the image during Pod startup will block containers from starting
and may add significant latency. Failures will be retried using normal volume
backoff and will be reported on the Pod reason and message.
-->
如果 Pod 被删除并重新创建，此卷会被重新解析，
这意味着在 Pod 重新创建时将可以访问新的远程内容。
在 Pod 启动期间解析或拉取镜像失败将导致容器无法启动，并可能显著增加延迟。
失败会使用正常的卷回退机制进行重试，并在 Pod 的原因和消息中报告。

<!--
The types of objects that may be mounted by this volume are defined by the
container runtime implementation on a host machine. At a minimum, they must include
all valid types supported by the container image field. The OCI object gets
mounted in a single directory (`spec.containers[*].volumeMounts[*].mountPath`)
and will be mounted read-only.
-->
此卷可以挂载的对象类型由主机上的容器运行时实现负责定义，
至少必须包含容器镜像字段所支持的所有有效类型。
OCI 对象将以只读方式被挂载到单个目录（`spec.containers[*].volumeMounts[*].mountPath`）中。

<!--
Besides that:
-->
此外：

<!--
- [`subPath`](/docs/concepts/storage/volumes/#using-subpath) or
  [`subPathExpr`](/docs/concepts/storage/volumes/#using-subpath-expanded-environment)
  mounts for containers (`spec.containers[*].volumeMounts[*].subPath`, `spec.containers[*].volumeMounts[*].subPathExpr`)
  are only supported from Kubernetes v1.33.
- The field `spec.securityContext.fsGroupChangePolicy` has no effect on this
  volume type.
- The [`AlwaysPullImages` Admission Controller](/docs/reference/access-authn-authz/admission-controllers/#alwayspullimages)
  does also work for this volume source like for container images.
-->
- 从 Kubernetes v1.33 开始，才支持容器的
  [`subPath`](/zh-cn/docs/concepts/storage/volumes/#using-subpath) 或
  [`subPathExpr`](/zh-cn/docs/concepts/storage/volumes/#using-subpath-expanded-environment)
  挂载（`spec.containers[*].volumeMounts[*].subPath`、`spec.containers[*].volumeMounts[*].subPathExpr`）。
- `spec.securityContext.fsGroupChangePolicy` 字段对这种卷没有效果。
- [`AlwaysPullImages` 准入控制器](/zh-cn/docs/reference/access-authn-authz/admission-controllers/#alwayspullimages)
  也适用于此卷源，就像适用于容器镜像一样。

<!--
The following fields are available for the `image` type:
-->
`image` 类型可用的字段如下：

<!--
`reference`
: Artifact reference to be used. For example, you could specify
  `registry.k8s.io/conformance:v{{< skew currentPatchVersion >}}` to load the
  files from the Kubernetes conformance test image. Behaves in the same way as
  `pod.spec.containers[*].image`. Pull secrets will be assembled in the same way
  as for the container image by looking up node credentials, service account image
  pull secrets, and Pod spec image pull secrets. This field is optional to allow
  higher level config management to default or override container images in
  workload controllers like Deployments and StatefulSets.
  [More info about container images](/docs/concepts/containers/images).
-->
`reference`
: 要使用的工件引用。例如，你可以指定 `registry.k8s.io/conformance:v{{< skew currentPatchVersion >}}`
  来加载 Kubernetes 合规性测试镜像中的文件。其行为与 `pod.spec.containers[*].image` 相同。
  拉取 Secret 的组装方式与容器镜像所用的方式相同，即通过查找节点凭据、服务账号镜像拉取 Secret
  和 Pod 规约镜像拉取 Secret。此字段是可选的，允许更高层次的配置管理在 Deployment 和
  StatefulSet 这类工作负载控制器中默认使用或覆盖容器镜像。
  参阅[容器镜像的更多信息](/zh-cn/docs/concepts/containers/images)。

<!--
`pullPolicy`
: Policy for pulling OCI objects. Possible values are: `Always`, `Never`, or
  `IfNotPresent`. Defaults to `Always` if `:latest` tag is specified, or
  `IfNotPresent` otherwise.
-->
`pullPolicy`
: 拉取 OCI 对象的策略。可能的值为：`Always`、`Never` 或 `IfNotPresent`。
  如果指定了 `:latest` 标记，则默认为 `Always`，否则默认为 `IfNotPresent`。

<!--
See the [_Use an Image Volume With a Pod_](/docs/tasks/configure-pod-container/image-volumes)
example for more details on how to use the volume source.
-->
有关如何使用此卷源的更多细节，请参见
[**Pod 使用镜像卷**](/zh-cn/docs/tasks/configure-pod-container/image-volumes)示例。

<!--
### Pod status and `image` volumes {#image-volume-pod-status}
-->
### Pod 状态与 `image` 卷   {#image-volume-pod-status}

{{< feature-state feature_gate_name="ImageVolumeWithDigest" >}}

<!--
If the `ImageVolumeWithDigest` [feature gate](/docs/reference/command-line-tools-reference/feature-gates/)
is enabled in your cluster,
then whenever you specify an `image` volume for a Pod,
the kubelet updates the Pod status to record the _digest_
of the container image that's being used as a volume source.
-->
如果在你的集群中启用了
`ImageVolumeWithDigest` [特性门控](/zh-cn/docs/reference/command-line-tools-reference/feature-gates/)，
那么每当你为 Pod 指定一个 `image` 卷时，
kubelet 都会更新 Pod 状态，记录作为卷来源使用的容器镜像的**摘要**。

<!--
Here's a simplified example of a running Pod, represented as YAML, including the status update.
Note the new `ImageRef` field under `volumeMounts` in the container status.
-->
下面是一个正在运行的 Pod 的简化示例，以 YAML 表示，其中已包含状态更新。
请注意容器状态中 `volumeMounts` 下新增的 `imageRef` 字段。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  namespace: default
spec:
  containers:
  - name: shell
    command: ["sleep", "infinity"]
    image: docker.io/library/debian:12
    volumeMounts:
    - name: artifact
      mountPath: /data
  volumes:
  - name: artifact
    image:
      reference: quay.io/crio/artifact:v2
      pullPolicy: IfNotPresent
status:
  containerStatuses:
  - containerID: containerd://examplecontainerid1234567890abcdef
    image: docker.io/library/debian:12
    imageID: docker-pullable://docker.io/library/debian@sha256:3f1d6c17773a45c97bd8f158d665c9709d7b29ed7917ac934086ad96f92e4510
    volumeMounts:
    - name: artifact
      mountPath: /data
      readOnly: true
      imageRef: quay.io/crio/artifact@sha256:abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890
```

## iscsi

<!--
An `iscsi` volume allows an existing iSCSI (SCSI over IP) volume to be mounted
into your Pod. Unlike `emptyDir`, which is erased when a Pod is removed, the
contents of an `iscsi` volume are preserved, and the volume is merely
unmounted. This means that an iscsi volume can be pre-populated with data, and
that data can be shared between Pods.
-->
`iscsi` 卷能将 iSCSI（基于 IP 的 SCSI）卷挂载到你的 Pod 中。
不像 `emptyDir` 那样会在删除 Pod 的同时也被删除，`iscsi`
卷的内容在删除 Pod 时会被保留，卷只是被卸载。
这意味着 `iscsi` 卷可以被预先填充数据，并且这些数据可以在 Pod 之间共享。

{{< note >}}
<!--
You must have your own iSCSI server running with the volume created before you can use it.
-->
在使用 iSCSI 卷之前，你必须拥有自己的 iSCSI 服务器，并在上面创建卷。
{{< /note >}}

<!--
A feature of iSCSI is that it can be mounted as read-only by multiple consumers
simultaneously. This means that you can pre-populate a volume with your dataset
and then serve it in parallel from as many Pods as you need. Unfortunately,
iSCSI volumes can only be mounted by a single consumer in read-write mode.
Simultaneous writers are not allowed.
-->
iSCSI 的一个特点是它可以同时被多个使用者以只读方式挂载。
这意味着你可以用数据集预先填充卷，然后根据需要在尽可能多的 Pod 上并行提供这些数据。
不幸的是，iSCSI 卷只能由单个使用者以读写模式挂载。不允许同时写入。

## local

<!--
A `local` volume represents a mounted local storage device such as a disk,
partition or directory.

Local volumes can only be used as a statically created PersistentVolume. Dynamic
provisioning is not supported.
-->
`local` 卷所代表的是某个被挂载的本地存储设备，例如磁盘、分区或者目录。

`local` 卷只能用作静态创建的持久卷。不支持动态制备。

<!--
Compared to `hostPath` volumes, `local` volumes are used in a durable and
portable manner without manually scheduling Pods to nodes. The system is aware
of the volume's node constraints by looking at the node affinity on the PersistentVolume.
-->
与 `hostPath` 卷相比，`local` 卷能够以持久和可移植的方式使用，而无需手动将 Pod
调度到节点。系统通过查看 PersistentVolume 的节点亲和性配置，就能了解卷的节点约束。

<!--
However, `local` volumes are subject to the availability of the underlying
node and are not suitable for all applications. If a node becomes unhealthy,
then the `local` volume becomes inaccessible to the Pod. The Pod using this volume
is unable to run. Applications using `local` volumes must be able to tolerate this
reduced availability, as well as potential data loss, depending on the
durability characteristics of the underlying disk.
-->
然而，`local` 卷仍然取决于底层节点的可用性，并不适合所有应用程序。
如果节点变得不健康，那么 `local` 卷也将变得不可被 Pod 访问。使用它的 Pod 将不能运行。
使用 `local` 卷的应用程序必须能够容忍这种可用性的降低，
以及因底层磁盘的耐用性特征而带来的潜在的数据丢失风险。

<!--
The following example shows a PersistentVolume using a `local` volume and
`nodeAffinity`:
-->
下面是一个使用 `local` 卷和 `nodeAffinity` 的持久卷示例：

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: example-pv
spec:
  capacity:
    storage: 100Gi
  volumeMode: Filesystem
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Delete
  storageClassName: local-storage
  local:
    path: /mnt/disks/ssd1
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - example-node
```

<!--
You must set a PersistentVolume `nodeAffinity` when using `local` volumes.
The Kubernetes scheduler uses the PersistentVolume `nodeAffinity` to schedule
these Pods to the correct node.
-->
使用 `local` 卷时，你需要设置 PersistentVolume 对象的 `nodeAffinity` 字段。
Kubernetes 调度器使用 PersistentVolume 的 `nodeAffinity` 信息来将使用 `local`
卷的 Pod 调度到正确的节点。

<!--
PersistentVolume `volumeMode` can be set to "Block" (instead of the default
value "Filesystem") to expose the local volume as a raw block device.
-->
PersistentVolume 对象的 `volumeMode` 字段可被设置为 `"Block"`
（而不是默认值 `"Filesystem"`），以将 `local` 卷作为原始块设备暴露出来。

<!--
When using local volumes, it is recommended to create a StorageClass with
`volumeBindingMode` set to `WaitForFirstConsumer`. For more details, see the
local [StorageClass](/docs/concepts/storage/storage-classes/#local) example.
Delaying volume binding ensures that the PersistentVolumeClaim binding decision
will also be evaluated with any other node constraints the Pod may have,
such as node resource requirements, node selectors, Pod affinity, and Pod anti-affinity.
-->
使用 `local` 卷时，建议创建一个 StorageClass 并将其 `volumeBindingMode` 设置为
`WaitForFirstConsumer`。要了解更多详细信息，请参考
[local StorageClass 示例](/zh-cn/docs/concepts/storage/storage-classes/#local)。
延迟卷绑定可以确保在为 PersistentVolumeClaim 作出绑定决策时，
也会评估 Pod 可能具有的其他节点约束，
例如节点资源需求、节点选择器、Pod 亲和性和 Pod 反亲和性。

<!--
An external static provisioner can be run separately for improved management of
the local volume lifecycle. Note that this provisioner does not support dynamic
provisioning yet. For an example on how to run an external local provisioner, see the
[local volume provisioner user guide](https://github.com/kubernetes-sigs/sig-storage-local-static-provisioner).
-->
你可以单独运行外部静态制备器，以改进对 `local` 卷的生命周期管理。
请注意，此制备器尚不支持动态制备。
有关如何运行外部 `local` 卷制备器的示例，请参考
[`local` 卷制备器用户指南](https://github.com/kubernetes-sigs/sig-storage-local-static-provisioner)。

{{< note >}}
<!--
The local PersistentVolume requires manual cleanup and deletion by the
user if the external static provisioner is not used to manage the volume
lifecycle.
-->
如果不使用外部静态制备器来管理卷的生命周期，
用户需要手动清理和删除 `local` 类型的持久卷。
{{< /note >}}

## nfs

<!--
An `nfs` volume allows an existing NFS (Network File System) share to be
mounted into a Pod. Unlike `emptyDir`, which is erased when a Pod is
removed, the contents of an `nfs` volume are preserved, and the volume is merely
unmounted. This means that an NFS volume can be pre-populated with data, and
that data can be shared between Pods. NFS can be mounted by multiple
writers simultaneously.
-->
`nfs` 卷能将 NFS（网络文件系统）挂载到你的 Pod 中。
不像 `emptyDir` 那样会在删除 Pod 的同时也被删除，`nfs` 卷的内容在删除 Pod
时会被保留，卷只是被卸载。
这意味着 `nfs` 卷可以被预先填充数据，并且这些数据可以在 Pod 之间共享。
NFS 可以同时被多个写入者挂载。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pd
spec:
  containers:
  - image: registry.k8s.io/test-webserver
    name: test-container
    volumeMounts:
    - mountPath: /my-nfs-data
      name: test-volume
  volumes:
  - name: test-volume
    nfs:
      server: my-nfs-server.example.com
      path: /my-nfs-volume
      readOnly: true
```

{{< note >}}
<!--
You must have your own NFS server running with the share exported before you can use it.

Also note that you can't specify NFS mount options in a Pod spec. You can either set mount options server-side or
use [/etc/nfsmount.conf](https://man7.org/linux/man-pages/man5/nfsmount.conf.5.html).
You can also mount NFS volumes via PersistentVolumes, which do allow you to set mount options.
-->
在使用 NFS 卷之前，你必须运行自己的 NFS 服务器并将目标共享目录导出备用。

还需要注意，不能在 Pod 规约中指定 NFS 挂载可选项。
可以选择在服务端设置挂载可选项，或者使用
[`/etc/nfsmount.conf`](https://man7.org/linux/man-pages/man5/nfsmount.conf.5.html)。
此外，还可以通过允许设置挂载可选项的持久卷来挂载 NFS 卷。
{{< /note >}}

## persistentVolumeClaim {#persistentvolumeclaim}

<!--
A `persistentVolumeClaim` volume is used to mount a
[PersistentVolume](/docs/concepts/storage/persistent-volumes/) into a Pod. PersistentVolumeClaims
are a way for users to "claim" durable storage (such as an iSCSI volume)
without knowing the details of the particular cloud environment.
-->
`persistentVolumeClaim` 卷用来将[持久卷](/zh-cn/docs/concepts/storage/persistent-volumes/)挂载到 Pod 中。
持久卷申领（PersistentVolumeClaim）是用户在不知道特定云环境细节的情况下“申领”
持久存储（例如 iSCSI 卷）的一种方法。

<!--
See the information about [PersistentVolumes](/docs/concepts/storage/persistent-volumes/) for more
details.
-->
更多详情请参考[持久卷](/zh-cn/docs/concepts/storage/persistent-volumes/)。

## projected

<!--
A projected volume maps several existing volume sources into the same
directory. For more details, see [projected volumes](/docs/concepts/storage/projected-volumes/).
-->
投射卷能将若干现有的卷来源映射到同一目录上。
更多详情请参考[投射卷](/zh-cn/docs/concepts/storage/projected-volumes/)。

## secret

<!--
A `secret` volume is used to pass sensitive information, such as passwords, to
Pods. You can store secrets in the Kubernetes API and mount them as files for
use by Pods without coupling to Kubernetes directly. `secret` volumes are
backed by tmpfs (a RAM-backed filesystem), so they are never written to
non-volatile storage.
-->
`secret` 卷用来给 Pod 传递敏感信息，例如密码。你可以将 Secret 存储在 Kubernetes
API 服务器上，然后以文件的形式挂载到 Pod 中，无需直接与 Kubernetes 耦合。
`secret` 卷由 tmpfs（基于 RAM 的文件系统）提供存储，
因此它们永远不会被写入非易失性（持久化的）存储器。

{{< note >}}

<!--
* You must create a Secret in the Kubernetes API before you can use it.

* A Secret is always mounted as `readOnly`.

* A container using a Secret as a [`subPath`](/docs/concepts/storage/volumes/#using-subpath) volume mount will not
  receive Secret updates.
-->
* 使用前你必须在 Kubernetes API 中创建 Secret。

* Secret 总是以 `readOnly` 的模式挂载。

* 容器以 [`subPath`](/zh-cn/docs/concepts/storage/volumes/#using-subpath) 卷挂载方式使用 Secret 时，
  将无法接收 Secret 的更新。

{{< /note >}}

<!--
For more details, see [Configuring Secrets](/docs/concepts/configuration/secret/).
-->
更多详情请参考[配置 Secret](/zh-cn/docs/concepts/configuration/secret/)。

<!--
## Removed volume types {#removed-volume-types}
-->
## 已移除的卷类型   {#removed-volume-types}

<!--
Kubernetes {{< skew currentVersion >}} does not include the in-tree drivers
for the following volume types, though their fields still exist in the Pod
API.
Some of these types are redirected to a
{{< glossary_tooltip text="CSI" term_id="csi" >}} driver.
-->
Kubernetes {{< skew currentVersion >}} 不包含以下卷类型的树内驱动，
尽管这些类型对应的字段仍然存在于 Pod API 中。
其中一些类型会被重定向到 {{< glossary_tooltip text="CSI" term_id="csi" >}} 驱动。

<!--
### awsElasticBlockStore (removed) {#awselasticblockstore}

The in-tree `awsElasticBlockStore` driver was removed in Kubernetes v1.27.
Kubernetes redirects all operations for this type to the `ebs.csi.aws.com`
CSI driver.
Use the
[AWS EBS CSI driver](https://github.com/kubernetes-sigs/aws-ebs-csi-driver) instead.
-->
### awsElasticBlockStore（已移除）   {#awselasticblockstore}

树内 `awsElasticBlockStore` 驱动在 Kubernetes v1.27 中已被移除。
Kubernetes 会将此类型的所有操作重定向到 `ebs.csi.aws.com` CSI 驱动。
请改为使用 [AWS EBS CSI 驱动](https://github.com/kubernetes-sigs/aws-ebs-csi-driver)。

<!--
### azureDisk (removed) {#azuredisk}

The in-tree `azureDisk` driver was removed in Kubernetes v1.27.
Kubernetes redirects all operations for this type to the `disk.csi.azure.com`
CSI driver.
Use the
[Azure Disk CSI driver](https://github.com/kubernetes-sigs/azuredisk-csi-driver) instead.
-->
### azureDisk（已移除）   {#azuredisk}

树内 `azureDisk` 驱动在 Kubernetes v1.27 中已被移除。
Kubernetes 会将此类型的所有操作重定向到 `disk.csi.azure.com` CSI 驱动。
请改为使用 [Azure Disk CSI 驱动](https://github.com/kubernetes-sigs/azuredisk-csi-driver)。

<!--
### azureFile (removed) {#azurefile}

The in-tree `azureFile` driver was removed in Kubernetes v1.30.
Kubernetes redirects all operations for this type to the `file.csi.azure.com`
CSI driver.
Use the
[Azure File CSI driver](https://github.com/kubernetes-sigs/azurefile-csi-driver) instead.
-->
### azureFile（已移除）   {#azurefile}

树内 `azureFile` 驱动在 Kubernetes v1.30 中已被移除。
Kubernetes 会将此类型的所有操作重定向到 `file.csi.azure.com` CSI 驱动。
请改为使用 [Azure File CSI 驱动](https://github.com/kubernetes-sigs/azurefile-csi-driver)。

<!--
### cephfs (removed) {#cephfs}

The in-tree `cephfs` driver was removed in Kubernetes v1.31.
A `cephfs` volume no longer works.
Use the [Ceph CSI driver](https://github.com/ceph/ceph-csi/) instead.
-->
### cephfs（已移除）   {#cephfs}

树内 `cephfs` 驱动在 Kubernetes v1.31 中已被移除。`cephfs` 卷不再可用。
请改为使用 [Ceph CSI 驱动](https://github.com/ceph/ceph-csi/)。

<!--
### cinder (removed) {#cinder}

The in-tree `cinder` driver was removed in Kubernetes v1.26.
Kubernetes redirects all operations for this type to the
`cinder.csi.openstack.org` CSI driver.
Use the [OpenStack Cinder CSI driver](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/cinder-csi-plugin/using-cinder-csi-plugin.md) instead.
-->
### cinder（已移除）   {#cinder}

树内 `cinder` 驱动在 Kubernetes v1.26 中已被移除。
Kubernetes 会将此类型的所有操作重定向到 `cinder.csi.openstack.org` CSI 驱动。
请改为使用
[OpenStack Cinder CSI 驱动](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/cinder-csi-plugin/using-cinder-csi-plugin.md)。

<!--
### flocker (removed) {#flocker}

The in-tree `flocker` driver was removed in Kubernetes v1.25.
`flocker` volumes no longer work.
-->
### flocker（已移除）   {#flocker}

树内 `flocker` 驱动在 Kubernetes v1.25 中已被移除。
`flocker` 卷不再可用。

<!--
### gcePersistentDisk (removed) {#gcepersistentdisk}

The in-tree `gcePersistentDisk` driver was removed in Kubernetes v1.28.
Kubernetes redirects all operations for this type to the
`pd.csi.storage.gke.io` CSI driver.
Use the
[Google Compute Engine Persistent Disk CSI driver](https://github.com/kubernetes-sigs/gcp-compute-persistent-disk-csi-driver)
instead.
-->
### gcePersistentDisk（已移除）   {#gcepersistentdisk}

树内 `gcePersistentDisk` 驱动在 Kubernetes v1.28 中已被移除。
Kubernetes 会将此类型的所有操作重定向到 `pd.csi.storage.gke.io` CSI 驱动。请改为使用
[Google Compute Engine Persistent Disk CSI 驱动](https://github.com/kubernetes-sigs/gcp-compute-persistent-disk-csi-driver)。

<!--
### glusterfs (removed) {#glusterfs}

The in-tree `glusterfs` driver was removed in Kubernetes v1.26.
`glusterfs` volumes no longer work.
-->
### glusterfs（已移除）   {#glusterfs}

树内 `glusterfs` 驱动在 Kubernetes v1.26 中已被移除。
`glusterfs` 卷不再可用。

<!--
### photonPersistentDisk (removed) {#photonpersistentdisk}

The in-tree `photonPersistentDisk` driver was removed in Kubernetes v1.16.
`photonPersistentDisk` volumes no longer work.
-->
### photonPersistentDisk（已移除）   {#photonpersistentdisk}

树内 `photonPersistentDisk` 驱动在 Kubernetes v1.16 中已被移除。
`photonPersistentDisk` 卷不再可用。

<!--
### portworxVolume (removed) {#portworxvolume}

The in-tree `portworxVolume` driver was removed in Kubernetes v1.36.
Kubernetes redirects all operations for this type to the `pxd.portworx.com`
CSI driver.
Use the
[Portworx CSI driver](https://docs.portworx.com/portworx-enterprise/operations/operate-kubernetes/storage-operations/csi)
instead.
-->
### portworxVolume（已移除）   {#portworxvolume}

树内 `portworxVolume` 驱动在 Kubernetes v1.36 中已被移除。
Kubernetes 会将此类型的所有操作重定向到 `pxd.portworx.com` CSI 驱动。
请改为使用
[Portworx CSI 驱动](https://docs.portworx.com/portworx-enterprise/operations/operate-kubernetes/storage-operations/csi)。

<!--
### quobyte (removed) {#quobyte}

The in-tree `quobyte` driver was removed in Kubernetes v1.25.
`quobyte` volumes no longer work.
Use the [Quobyte CSI driver](https://github.com/quobyte/quobyte-csi-driver)
instead.
-->
### quobyte（已移除）   {#quobyte}

树内 `quobyte` 驱动在 Kubernetes v1.25 中已被移除。`quobyte` 卷不再可用。
请改为使用 [Quobyte CSI 驱动](https://github.com/quobyte/quobyte-csi-driver)。

<!--
### rbd (removed) {#rbd}

The in-tree `rbd` driver was removed in Kubernetes v1.31, together with its
CSI migration support.
`rbd` volumes no longer work.
Use the [Ceph CSI driver](https://github.com/ceph/ceph-csi/) instead.
-->
### rbd（已移除）   {#rbd}

树内 `rbd` 驱动在 Kubernetes v1.31 中已被移除，其 CSI 迁移支持也一并被移除。`rbd` 卷不再可用。
请改为使用 [Ceph CSI 驱动](https://github.com/ceph/ceph-csi/)。

<!--
### scaleIO (removed) {#scaleio}

The in-tree `scaleIO` driver was removed in Kubernetes v1.22.
`scaleIO` volumes no longer work.
ScaleIO is now called Dell PowerFlex.
Use the [PowerFlex CSI driver](https://github.com/dell/csi-powerflex) instead.
-->
### scaleIO（已移除）   {#scaleio}

树内 `scaleIO` 驱动在 Kubernetes v1.22 中已被移除。`scaleIO` 卷不再可用。
ScaleIO 现在称为 Dell PowerFlex。
请改为使用 [PowerFlex CSI 驱动](https://github.com/dell/csi-powerflex)。

<!--
### storageos (removed) {#storageos}

The in-tree `storageos` driver was removed in Kubernetes v1.25.
`storageos` volumes no longer work.
-->
### storageos（已移除）   {#storageos}

树内 `storageos` 驱动在 Kubernetes v1.25 中已被移除。
`storageos` 卷不再可用。

<!--
### vsphereVolume (removed) {#vspherevolume}

The in-tree `vsphereVolume` driver was removed in Kubernetes v1.30.
Kubernetes redirects all operations for this type to the
`csi.vsphere.vmware.com` CSI driver.
Use the
[vSphere CSI driver](https://github.com/kubernetes-sigs/vsphere-csi-driver)
instead.
-->
### vsphereVolume（已移除）   {#vspherevolume}

树内 `vsphereVolume` 驱动在 Kubernetes v1.30 中已被移除。
Kubernetes 会将此类型的所有操作重定向到 `csi.vsphere.vmware.com` CSI 驱动。
请改为使用 [vSphere CSI 驱动](https://github.com/kubernetes-sigs/vsphere-csi-driver)。
