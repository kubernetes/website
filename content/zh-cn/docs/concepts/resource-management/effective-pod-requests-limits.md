---
title: 有效的 Pod 请求和限制
content_type: concept
weight: 5
---
<!--
title: Effective Pod requests and limits
content_type: concept
weight: 5
-->

<!-- overview -->

<!--
This page explains the _effective request_ and _effective limit_ of a
{{< glossary_tooltip text="Pod" term_id="pod" >}}, and how Kubernetes calculates them
from the [resource requests and limits](/docs/concepts/configuration/manage-resources-containers/)
that you specify for the containers in that Pod.
Kubernetes uses these values for the Pod as a whole, for example when it schedules the Pod,
enforces resource quota, or sizes the Pod-level cgroup on Linux.
-->
本页介绍 {{< glossary_tooltip text="Pod" term_id="pod" >}} 的**有效请求**和**有效限制**，
以及 Kubernetes 如何根据你为 Pod 中各个容器设置的[资源请求和限制](/zh-cn/docs/concepts/configuration/manage-resources-containers/)计算出这两个值。
Kubernetes 会把这两个值当作整个 Pod 的资源量来使用，例如在调度 Pod、实施资源配额，
或者在 Linux 上确定 Pod 级 cgroup 的大小时。

<!--
The {{< glossary_tooltip text="kube-scheduler" term_id="kube-scheduler" >}}
places the Pod only on a node that has enough resources for the effective request,
and the node keeps the effective request reserved for the Pod,
even after initialization finishes.
The effective values are not always a simple sum of the container values,
because init containers run one at a time,
while sidecar containers keep running during and after initialization.
Understanding this calculation helps you set requests on init and sidecar containers
without reserving more node resources than the Pod needs.
-->
{{< glossary_tooltip text="kube-scheduler" term_id="kube-scheduler" >}}
只会把 Pod 放到资源足以满足其有效请求的节点上，而且即使初始化已经完成，
节点仍会为这个 Pod 保留有效请求所对应的资源。
有效值并不总是各容器取值的简单相加，因为 Init 容器是逐个运行的，
而边车容器在初始化期间和初始化之后都会一直运行。
理解这个计算过程，有助于你为 Init 容器和边车容器设置合适的请求，
避免为 Pod 预留超出实际需要的节点资源。

<!-- body -->

<!--
## Calculating effective requests and limits

For each resource, Kubernetes calculates a request/limit for two phases:
-->
## 计算有效请求和限制   {#calculating-effective-requests-and-limits}

对于每种资源，Kubernetes 会分别计算两个阶段的请求/限制：

<!--
* During initialization: init containers run one at a time, alongside any
  sidecar containers that have already started. The request/limit for this phase
  is the *effective init request/limit*, which is the highest amount needed at any
  point during initialization:
  * For each init container, take its request/limit for the resource and add the
    requests/limits of all sidecar containers that are listed before it in the
    `initContainers` field.
  * The highest of these values is the effective init request/limit.

  If any resource has no resource limit specified this is considered as the highest limit.
* After initialization: all sidecar containers and app containers run at the
  same time. The request/limit for this phase is the sum of the requests/limits of
  all non-init containers (app and sidecar containers).
-->
* 初始化期间：Init 容器逐个运行，同时运行的还有已经启动的边车容器。
  这个阶段的请求/限制称为**有效初始请求/限制**，即初始化过程中任一时刻所需资源量的最大值：
  * 对每个 Init 容器，取它对该资源的请求/限制，再加上 `initContainers`
    字段中排在它前面的所有边车容器的请求/限制。
  * 这些值中的最大值就是有效初始请求/限制。

  如果某种资源没有设置资源限制，则这里的限制值会被视为该资源的限制值上限。
* 初始化之后：所有边车容器和应用容器同时运行。
  这个阶段的请求/限制是所有非 Init 容器（应用容器和边车容器）的请求/限制之和。

<!--
The Pod's *effective request/limit* for a resource is the higher of the value during
initialization (the effective init request/limit) and the value after initialization
(the sum for all non-init containers), plus the
[pod overhead](/docs/concepts/scheduling-eviction/pod-overhead/).
See [Examples of effective requests](#examples-of-effective-requests) to learn how
this calculation works for specific Pods.
-->
Pod 对某种资源的**有效请求/限制**，等于初始化期间的值（有效初始请求/限制）
与初始化之后的值（所有非 Init 容器之和）两者中的较大者，
再加上 [Pod 开销](/zh-cn/docs/concepts/scheduling-eviction/pod-overhead/)。
参阅[有效请求示例](#examples-of-effective-requests)，了解具体的 Pod 是如何套用这个计算过程的。

<!--
The following rules also apply:

* Scheduling is done based on effective requests/limits, which means
  init containers can reserve resources for initialization that are not used
  during the life of the Pod.
* The QoS (quality of service) tier of the Pod's *effective QoS tier* is the
  QoS tier for all init, sidecar and app containers alike.
-->
此外还适用以下规则：

* 调度是基于有效请求/限制进行的，这意味着 Init 容器可能会为初始化过程预留一些资源，
  而这些资源在 Pod 后续的生命周期中并不会被用到。
* Pod 的**有效 QoS 级别**（QoS 即服务质量）对 Init 容器、边车容器和应用容器都是一样的。

<!--
Quota and limits are applied based on the effective Pod request and
limit.
-->
配额和限制是基于 Pod 的有效请求和有效限制来实施的。

<!--
## Examples of effective requests

The following examples show how the effective CPU request of a Pod is calculated.
None of these Pods has any pod overhead.

In this Pod, the sidecar container is listed before the init container:
-->
## 有效请求示例   {#examples-of-effective-requests}

下面的示例展示了 Pod 的有效 CPU 请求是如何计算的。这些 Pod 都没有 Pod 开销。

在这个 Pod 中，边车容器排在 Init 容器前面：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-before-init
spec:
  initContainers:
  - name: sidecar
    image: busybox:1.38
    command: ["sleep", "infinity"]
    restartPolicy: Always # 使此容器成为边车容器
    resources:
      requests:
        cpu: 100m
  - name: init
    image: busybox:1.38
    command: ["sleep", "5"]
    resources:
      requests:
        cpu: 200m
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "infinity"]
    resources:
      requests:
        cpu: 50m
```

<!--
* During initialization, the `sidecar` container is already running when the `init`
  container starts, so the effective init request is 100m + 200m = 300m.
* After initialization, the `sidecar` and `app` containers run at the same time,
  so the sum of their requests is 100m + 50m = 150m.
* The effective CPU request of the Pod is the higher of the two values
  (300m and 150m), which is 300m.
-->
* 初始化期间，`init` 容器启动时 `sidecar` 容器已经在运行，
  因此有效初始请求为 100m + 200m = 300m。
* 初始化之后，`sidecar` 和 `app` 容器同时运行，
  二者的请求之和为 100m + 50m = 150m。
* Pod 的有效 CPU 请求取两者（300m 和 150m）中的较大者，即 300m。

<!--
This Pod has the same containers, but the init container is listed before the
sidecar container:
-->
下面这个 Pod 的容器相同，但 Init 容器排在边车容器前面：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-before-sidecar
spec:
  initContainers:
  - name: init
    image: busybox:1.38
    command: ["sleep", "5"]
    resources:
      requests:
        cpu: 200m
  - name: sidecar
    image: busybox:1.38
    command: ["sleep", "infinity"]
    restartPolicy: Always # 使此容器成为边车容器
    resources:
      requests:
        cpu: 100m
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "infinity"]
    resources:
      requests:
        cpu: 50m
```

<!--
* During initialization, no sidecar container is running when the `init` container
  starts, so the effective init request is 200m.
* After initialization, the `sidecar` and `app` containers run at the same time,
  so the sum of their requests is 100m + 50m = 150m.
* The effective CPU request of the Pod is the higher of the two values
  (200m and 150m), which is 200m.
-->
* 初始化期间，`init` 容器启动时还没有任何边车容器在运行，
  因此有效初始请求为 200m。
* 初始化之后，`sidecar` 和 `app` 容器同时运行，
  二者的请求之和为 100m + 50m = 150m。
* Pod 的有效 CPU 请求取两者（200m 和 150m）中的较大者，即 200m。

<!--
In this Pod, the sidecar container is again listed before the init container, but this
time the app container requests more CPU:
-->
在这个 Pod 中，边车容器同样排在 Init 容器前面，但这次应用容器请求的 CPU 更多：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: large-app
spec:
  initContainers:
  - name: sidecar
    image: busybox:1.38
    command: ["sleep", "infinity"]
    restartPolicy: Always # 使此容器成为边车容器
    resources:
      requests:
        cpu: 100m
  - name: init
    image: busybox:1.38
    command: ["sleep", "5"]
    resources:
      requests:
        cpu: 200m
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "infinity"]
    resources:
      requests:
        cpu: 400m
```

<!--
* During initialization, the effective init request is 100m + 200m = 300m.
* After initialization, the `sidecar` and `app` containers run at the same time,
  so the sum of their requests is 100m + 400m = 500m.
* The effective CPU request of the Pod is the higher of the two values
  (300m and 500m), which is 500m.
-->
* 初始化期间，有效初始请求为 100m + 200m = 300m。
* 初始化之后，`sidecar` 和 `app` 容器同时运行，
  二者的请求之和为 100m + 400m = 500m。
* Pod 的有效 CPU 请求取两者（300m 和 500m）中的较大者，即 500m。

<!--
## Linux cgroups {#cgroups}

On Linux, resource allocations for Pod level control groups (cgroups) are based on the effective Pod
request and limit, the same as the scheduler.
-->
## Linux cgroup   {#cgroups}

在 Linux 上，Pod 级控制组（cgroup）的资源分配同样基于 Pod 的有效请求和有效限制，
这一点与调度器一致。

## {{% heading "whatsnext" %}}

<!--
* Read about [resource management for Pods and containers](/docs/concepts/configuration/manage-resources-containers/).
* Learn about [init containers](/docs/concepts/workloads/pods/init-containers/).
* Learn about [sidecar containers](/docs/concepts/workloads/pods/sidecar-containers/).
* Learn about [resource quotas](/docs/concepts/policy/resource-quotas/).
* Learn about [Pod Quality of Service classes](/docs/concepts/workloads/pods/pod-qos/).
-->
* 阅读 [Pod 和容器的资源管理](/zh-cn/docs/concepts/configuration/manage-resources-containers/)。
* 了解 [Init 容器](/zh-cn/docs/concepts/workloads/pods/init-containers/)。
* 了解[边车容器](/zh-cn/docs/concepts/workloads/pods/sidecar-containers/)。
* 了解[资源配额](/zh-cn/docs/concepts/policy/resource-quotas/)。
* 了解 [Pod 的服务质量（QoS）类](/zh-cn/docs/concepts/workloads/pods/pod-qos/)。
