---
title: Pod 的终止
content_type: concept
weight: 45
---
<!--
title: Termination of Pods
content_type: concept
weight: 45
-->

<!-- overview -->

<!--
Because Pods represent processes running on nodes in the cluster, it is important to
allow those processes to gracefully terminate when they are no longer needed (rather
than being abruptly stopped with a `KILL` signal and having no chance to clean up).
-->
Pod 代表的是在集群节点上运行的进程，因此当不再需要这些进程时，让它们体面地终止很重要，
而不是直接用 `KILL` 信号粗暴地停掉，让它们没有机会完成清理工作。

<!--
The design aim is for you to be able to request deletion and know when processes
terminate, but also be able to ensure that deletes eventually complete.
When you request deletion of a Pod, the cluster records and tracks the intended grace period
before the Pod is allowed to be forcefully killed. With that forceful shutdown tracking in
place, the {{< glossary_tooltip text="kubelet" term_id="kubelet" >}} attempts graceful
shutdown.
-->
这样设计的目的是：你既能发起删除请求并知道进程何时终止，也能确保删除操作最终一定会完成。
当你请求删除某个 Pod 时，集群会记录并跟踪预期的宽限期，在宽限期结束之前不会强制杀死该 Pod。
在有了这种强制关闭跟踪机制的前提下，
{{< glossary_tooltip text="kubelet" term_id="kubelet" >}} 会尝试体面地关闭 Pod。

<!-- body -->

<!--
Typically, with this graceful termination of the pod, kubelet makes requests to the container runtime
to attempt to stop the containers in the pod by first sending a TERM (aka. SIGTERM) signal,
with a grace period timeout, to the main process in each container.
The requests to stop the containers are processed by the container runtime asynchronously.
There is no guarantee to the order of processing for these requests.
Many container runtimes respect the `STOPSIGNAL` value defined in the container image and,
if different, send the container image configured STOPSIGNAL instead of TERM.
Once the grace period has expired, the KILL signal is sent to any remaining
processes, and the Pod is then deleted from the
{{< glossary_tooltip text="API Server" term_id="kube-apiserver" >}}. If the kubelet or the
container runtime's management service is restarted while waiting for processes to terminate, the
cluster retries from the start including the full original grace period.
-->
通常，在体面终止 Pod 时，kubelet 会请求容器运行时停止 Pod 中的容器：
先向每个容器的主进程发送 TERM（即 SIGTERM）信号，并设定一个宽限期超时。
容器运行时以异步方式处理这些停止容器的请求，不保证处理顺序。
许多容器运行时会遵循容器镜像中定义的 `STOPSIGNAL` 值；如果它与 TERM 不同，
就会发送镜像中配置的 STOPSIGNAL，而不是 TERM。
宽限期结束后，所有仍在运行的进程都会收到 KILL 信号，随后 Pod 会从
{{< glossary_tooltip text="API 服务器" term_id="kube-apiserver" >}}中删除。
如果在等待进程终止期间 kubelet 或容器运行时的管理服务重启了，
集群会从头开始重试，并重新给出完整的原始宽限期。

<!--
## Stop Signals {#pod-termination-stop-signals}

The stop signal used to kill the container can be defined in the container image with the `STOPSIGNAL` instruction.
If no stop signal is defined in the image, the default signal of the container runtime
(SIGTERM for both containerd and CRI-O) would be used to kill the container.
-->
## 终止信号 {#pod-termination-stop-signals}

用于终止容器的信号可以在容器镜像中通过 `STOPSIGNAL` 指令定义。
如果镜像中没有定义终止信号，则使用容器运行时的默认信号来终止容器
（containerd 和 CRI-O 的默认信号都是 SIGTERM）。

<!--
### Defining custom stop signals
-->
### 定义自定义终止信号  {#defining-custom-stop-signals}

{{< feature-state feature_gate_name="ContainerStopSignals" >}}

<!--
If the `ContainerStopSignals` feature gate is enabled, you can configure a custom stop signal
for your containers from the container Lifecycle. We require the Pod's `spec.os.name` field
to be present as a requirement for defining stop signals in the container lifecycle.
The list of signals that are valid depends on the OS the Pod is scheduled to.
For Pods scheduled to Windows nodes, we only support SIGTERM and SIGKILL as valid signals.

Here is an example Pod spec defining a custom stop signal:
-->
如果启用了 `ContainerStopSignals` 特性门控（feature gate），
你可以通过容器的生命周期（Lifecycle）配置自定义的终止信号。
在容器生命周期中定义终止信号时，Pod 的 `spec.os.name` 字段必须存在。
可用的信号列表取决于 Pod 调度到的操作系统。
对于调度到 Windows 节点的 Pod，仅支持 SIGTERM 和 SIGKILL 信号。

以下是一个定义了自定义终止信号的 Pod 示例：

```yaml
spec:
  os:
    name: linux
  containers:
    - name: my-container
      image: container-image:latest
      lifecycle:
        stopSignal: SIGUSR1
```

<!--
If a stop signal is defined in the lifecycle, this will override the signal defined in the container image.
If no stop signal is defined in the container spec, the container would fall back to the default behavior.
-->
如果在生命周期中定义了终止信号，则会覆盖容器镜像中定义的信号。
如果容器规约中未定义终止信号，则容器将回退到默认行为。

<!--
## Pod Termination Flow {#pod-termination-flow}

Pod termination flow, illustrated with an example:

1. You use the `kubectl` tool to manually delete a specific Pod, with the default grace period
   (30 seconds).

1. The Pod in the API server is updated with the time beyond which the Pod is considered "dead"
   along with the grace period.
   If you use `kubectl describe` to check the Pod you're deleting, that Pod shows up as "Terminating".
   On the node where the Pod is running: as soon as the kubelet sees that a Pod has been marked
   as terminating (a graceful shutdown duration has been set), the kubelet begins the local Pod
   shutdown process.
-->
## Pod 终止流程 {#pod-termination-flow}

下面通过一个例子来说明 Pod 的终止流程：

1. 你使用 `kubectl` 工具手动删除某个 Pod，该 Pod 使用默认的宽限期（30 秒）。

2. API 服务器中的 Pod 对象会被更新，记下一个时间点和宽限期，超过这个时间点 Pod 就被视为“已死（dead）”。
   如果你使用 `kubectl describe` 查看正在删除的 Pod，会看到该 Pod 显示为
   "Terminating"（正在终止）。
   在 Pod 所在的节点上：kubelet 一旦发现 Pod 被标记为正在终止（即已经设置了体面关闭的时长），
   就会开始在本地关闭这个 Pod。

   <!--
   1. If one of the Pod's containers has defined a `preStop`
      [hook](/docs/concepts/containers/container-lifecycle-hooks) and the `terminationGracePeriodSeconds`
      in the Pod spec is not set to 0, the kubelet runs that hook inside of the container.
      The default `terminationGracePeriodSeconds` setting is 30 seconds.

      If the `preStop` hook is still running after the grace period expires, the kubelet requests
      a small, one-off grace period extension of 2 seconds.
   -->

   1. 如果 Pod 中的容器之一定义了 `preStop`
      [回调](/zh-cn/docs/concepts/containers/container-lifecycle-hooks)
      且 Pod 规约中的 `terminationGracePeriodSeconds` 未设为 0，
      `kubelet` 就会在容器内运行该回调。`terminationGracePeriodSeconds`
      的默认值为 30 秒。

      如果宽限期结束后 `preStop` 回调仍在运行，kubelet 会请求一次短暂的宽限期延长，时长为 2 秒。

   {{% note %}}
   <!--
   If the `preStop` hook needs longer to complete than the default grace period allows,
   you must modify `terminationGracePeriodSeconds` to suit this.
   -->
   
   如果 `preStop` 回调需要的时间比默认宽限期更长，你必须相应地调整
   `terminationGracePeriodSeconds`。
   {{% /note %}}

   <!--
   1. The kubelet triggers the container runtime to send a TERM signal to process 1 inside each
      container.
   -->

   2. kubelet 触发容器运行时向每个容器内的 1 号进程发送 TERM 信号。

      <!--
      There is [special ordering](#termination-with-sidecars) if the Pod has any
      {{< glossary_tooltip text="sidecar containers" term_id="sidecar-container" >}} defined.
      Otherwise, the containers in the Pod receive the TERM signal at different times and in
      an arbitrary order. If the order of shutdowns matters, consider using a `preStop` hook
      to synchronize (or switch to using sidecar containers).
      -->

      如果 Pod 中定义了{{< glossary_tooltip text="边车容器" term_id="sidecar-container" >}}，
      则会按[特殊顺序](#termination-with-sidecars)处理。否则，Pod 中各容器收到 TERM
      信号的时间和顺序都是不确定的。如果关闭顺序很重要，可以考虑使用 `preStop`
      回调进行同步（或者改用边车容器）。

<!--
1. At the same time as the kubelet is starting graceful shutdown of the Pod, the control plane
   evaluates whether to remove that shutting-down Pod from EndpointSlice objects,
   where those objects represent a {{< glossary_tooltip term_id="service" text="Service" >}}
   with a configured {{< glossary_tooltip text="selector" term_id="selector" >}}.
   {{< glossary_tooltip text="ReplicaSets" term_id="replica-set" >}} and other workload resources
   no longer treat the shutting-down Pod as a valid, in-service replica.

   Pods that shut down slowly should not continue to serve regular traffic and should start
   terminating and finish processing open connections.  Some applications need to go beyond
   finishing open connections and need more graceful termination, for example, session draining
   and completion.
-->
3. 在 kubelet 开始体面关闭 Pod 的同时，控制平面会评估是否要把这个正在关闭的 Pod
   从 EndpointSlice 对象中移除；这些 EndpointSlice 对象对应的是配置了
   {{< glossary_tooltip text="选择算符" term_id="selector" >}}的
   {{< glossary_tooltip term_id="service" text="Service" >}}。
   {{< glossary_tooltip text="ReplicaSet" term_id="replica-set" >}}
   和其他工作负载资源不再把正在关闭的 Pod 视为有效的、可提供服务的副本。

   关闭得比较慢的 Pod 不应再继续处理常规流量，而应开始终止，并处理完已打开的连接。
   有些应用除了处理完已打开的连接之外，还需要更完善的体面终止逻辑，
   例如排空并完成会话。

   <!--
   Any endpoints that represent the terminating Pods are not immediately removed from
   EndpointSlices, and a status indicating [terminating state](/docs/concepts/services-networking/endpoint-slices/#conditions)
   is exposed from the EndpointSlice API.
   Terminating endpoints always have their `ready` status as `false` (for backward compatibility
   with versions before 1.26), so load balancers will not use it for regular traffic.

   If traffic draining on terminating Pod is needed, the actual readiness can be checked as a
   condition `serving`.  You can find more details on how to implement connections draining in the
   tutorial [Pods And Endpoints Termination Flow](/docs/tutorials/services/pods-and-endpoint-termination-flow/)
   -->
   正在终止的 Pod 所对应的端点不会立即从 EndpointSlice 中删除，
   EndpointSlice API 会公开一个表示其处于[终止状态](/zh-cn/docs/concepts/services-networking/endpoint-slices/#conditions)的状况。
   正在终止的端点的 `ready` 状态始终为 `false`（为了向后兼容 1.26 之前的版本），
   因此负载均衡器不会把常规流量发给它。

   如果需要排空正在终止的 Pod 上的流量，可以通过 `serving` 状况来判断其实际的就绪状态。你可以在教程
   [探索 Pod 及其端点的终止行为](/zh-cn/docs/tutorials/services/pods-and-endpoint-termination-flow/)
   中找到有关如何实现连接排空的更多详细信息。

   <a id="pod-termination-beyond-grace-period" />

<!--
1. The kubelet ensures the Pod is shut down and terminated
   1. When the grace period expires, if there is still any container running in the Pod, the
      kubelet triggers forcible shutdown.
      The container runtime sends `SIGKILL` to any processes still running in any container in the Pod.
      The kubelet also cleans up a hidden `pause` container if that container runtime uses one.
   1. The kubelet transitions the Pod into a terminal phase (`Failed` or `Succeeded` depending on
      the end state of its containers).
   1. The kubelet triggers forcible removal of the Pod object from the API server, by setting grace period
      to 0 (immediate deletion).
   1. The API server deletes the Pod's API object, which is then no longer visible from any client.
-->
4. kubelet 确保 Pod 被关闭和终止：

   1. 宽限期结束时，如果 Pod 中仍有容器在运行，kubelet 会触发强制关闭。
      容器运行时会向 Pod 中所有容器内仍在运行的进程发送 `SIGKILL` 信号。
      如果容器运行时使用了隐藏的 `pause` 容器，kubelet 也会把它清理掉。

   1. kubelet 将 Pod 转入终止阶段（`Failed` 或 `Succeeded`，取决于其容器的结束状态）。

   1. kubelet 将宽限期设置为 0（立即删除），触发从 API 服务器中强制移除 Pod 对象。

   1. API 服务器删除该 Pod 的 API 对象，此后任何客户端都无法再看到它。

<!--
## Forced Pod termination {#pod-termination-forced}
-->
## 强制终止 Pod     {#pod-termination-forced}

{{< caution >}}
<!--
Forced deletions can be potentially disruptive for some workloads and their Pods.
-->
对于某些工作负载及其 Pod 而言，强制删除很可能会带来某种破坏。
{{< /caution >}}

<!--
By default, all deletes are graceful within 30 seconds. The `kubectl delete` command supports
the `--grace-period=<seconds>` option which allows you to override the default and specify your
own value.
-->
默认情况下，所有删除操作都有 30 秒的宽限期。
`kubectl delete` 命令支持 `--grace-period=<seconds>` 选项，你可以用它覆盖默认值，
设置你想要的宽限期。

<!--
Setting the grace period to `0` forcibly and immediately deletes the Pod from the API
server. If the Pod was still running on a node, that forcible deletion triggers the kubelet to
begin immediate cleanup.
-->
将宽限期强制设置为 `0` 意味着立即从 API 服务器中删除 Pod。
如果该 Pod 仍在某个节点上运行，强制删除会触发 `kubelet` 立即开始清理。

<!--
Using kubectl, You must specify an additional flag `--force` along with `--grace-period=0`
in order to perform force deletions.
-->
使用 kubectl 时，你必须在设置 `--grace-period=0` 的同时额外设置 `--force`
参数才能发起强制删除请求。

<!--
When a force deletion is performed, the API server does not wait for confirmation
from the kubelet that the Pod has been terminated on the node it was running on. It
removes the Pod in the API immediately so a new Pod can be created with the same
name. On the node, Pods that are set to terminate immediately will still be given
a small grace period before being force killed.
-->
执行强制删除时，API 服务器不会等待 `kubelet` 确认 Pod 已经在原来的节点上终止。
API 服务器会直接删除 Pod 对象，这样就可以创建一个同名的新 Pod。
在节点上，被设置为立即终止的 Pod 在被强制杀死之前，仍然会得到一小段宽限时间。

{{< caution >}}
<!--
Immediate deletion does not wait for confirmation that the running resource has been terminated.
The resource may continue to run on the cluster indefinitely.
-->
立即删除不会等待确认正在运行的资源是否已经终止。这些资源可能会无限期地在集群上继续运行。
{{< /caution >}}

<!--
If you need to force-delete Pods that are part of a StatefulSet, refer to the task
documentation for
[deleting Pods from a StatefulSet](/docs/tasks/run-application/force-delete-stateful-set-pod/).
-->
如果你需要强制删除 StatefulSet 的 Pod，
请参阅任务文档[强制删除 StatefulSet 中的 Pod](/zh-cn/docs/tasks/run-application/force-delete-stateful-set-pod/)。

<!--
## Pod shutdown and sidecar containers {#termination-with-sidecars}

If your Pod includes one or more
[sidecar containers](/docs/concepts/workloads/pods/sidecar-containers/)
(init containers with an `Always` restart policy), the kubelet will delay sending
the TERM signal to these sidecar containers until the last main container has fully terminated.
The sidecar containers will be terminated in the reverse order they are defined in the Pod spec.
This ensures that sidecar containers continue serving the other containers in the Pod until they
are no longer needed.
-->
## Pod 关闭和边车容器 {#termination-with-sidecars}

如果你的 Pod 包含一个或多个[边车容器](/zh-cn/docs/concepts/workloads/pods/sidecar-containers/)
（重启策略为 `Always` 的 Init 容器），kubelet 会推迟向这些边车容器发送 TERM 信号，
直到最后一个主容器完全终止。边车容器会按照它们在 Pod 规约中定义顺序的相反顺序被终止。
这样可以确保边车容器一直为 Pod 中的其他容器提供服务，直到不再需要为止。

<!--
This means that slow termination of a main container will also delay the termination of the sidecar containers.
If the grace period expires before the termination process is complete, the Pod may enter [forced termination](#pod-termination-beyond-grace-period).
In this case, all remaining containers in the Pod will be terminated simultaneously with a short grace period.

Similarly, if the Pod has a `preStop` hook that exceeds the termination grace period, emergency termination may occur.
In general, if you have used `preStop` hooks to control the termination order without sidecar containers, you can now
remove them and allow the kubelet to manage sidecar termination automatically.
-->
这意味着，主容器终止得慢，边车容器的终止也会被推迟。
如果在终止过程完成之前宽限期就到了，Pod 可能会进入[强制终止](#pod-termination-beyond-grace-period)。
这时，Pod 中所有剩余的容器会在一个很短的宽限期内被同时终止。

同样，如果 Pod 的 `preStop` 回调运行时间超过了终止宽限期，也可能会发生紧急终止。
总的来说，如果你以前在没有边车容器的情况下用 `preStop` 回调来控制终止顺序，
现在可以去掉这些回调，让 kubelet 自动管理边车容器的终止。

<!--
## Garbage collection of Pods {#pod-garbage-collection}

For failed Pods, the API objects remain in the cluster's API until a human or
{{< glossary_tooltip term_id="controller" text="controller" >}} process
explicitly removes them.

The Pod garbage collector (PodGC), which is a controller in the control plane, cleans up
terminated Pods (with a phase of `Succeeded` or `Failed`), when the number of Pods exceeds the
configured threshold (determined by `terminated-pod-gc-threshold` in the kube-controller-manager).
This avoids a resource leak as Pods are created and terminated over time.
-->
## Pod 的垃圾收集    {#pod-garbage-collection}

对于已失败的 Pod，其 API 对象会一直保留在集群的 API 中，
直到用户或{{< glossary_tooltip term_id="controller" text="控制器" >}}进程显式地将其删除。

Pod 的垃圾收集器（PodGC）是控制平面的控制器，它会在 Pod 个数超出所配置的阈值
（根据 `kube-controller-manager` 的 `terminated-pod-gc-threshold` 设置）时删除已终止的
Pod（阶段值为 `Succeeded` 或 `Failed`）。
这样可以避免 Pod 随着时间推移不断被创建和终止而导致的资源泄漏。

<!--
Additionally, PodGC cleans up any Pods which satisfy any of the following conditions:

1. are orphan Pods - bound to a node which no longer exists,
1. are unscheduled terminating Pods,
1. are terminating Pods, bound to a non-ready node tainted with
   [`node.kubernetes.io/out-of-service`](/docs/reference/labels-annotations-taints/#node-kubernetes-io-out-of-service).
-->
此外，PodGC 会清理满足以下任一条件的所有 Pod：

1. 孤儿 Pod：绑定到了已经不存在的节点上，
2. 未被调度但正处于终止过程中的 Pod，
3. 正在终止且绑定到未就绪节点上的 Pod，该节点带有
   [`node.kubernetes.io/out-of-service`](/zh-cn/docs/reference/labels-annotations-taints/#out-of-service)
   污点。

<!--
Along with cleaning up the Pods, PodGC will also mark them as failed if they are in a non-terminal
phase. Also, PodGC adds a Pod disruption condition when cleaning up an orphan Pod.
See [Pod disruption conditions](/docs/concepts/workloads/pods/disruptions#pod-disruption-conditions)
for more details.
-->
在清理 Pod 时，如果 Pod 还处于非终止阶段，PodGC 还会将其标记为失败。
此外，PodGC 在清理孤儿 Pod 时会为其添加 Pod 干扰状况。参阅
[Pod 干扰状况](/zh-cn/docs/concepts/workloads/pods/disruptions#pod-disruption-conditions)了解更多详情。

## {{% heading "whatsnext" %}}

<!--
* Learn more about the [Pod lifecycle](/docs/concepts/workloads/pods/pod-lifecycle/).
* Learn more about [container lifecycle hooks](/docs/concepts/containers/container-lifecycle-hooks/),
  including the `preStop` hook used during termination.
* Learn more about [sidecar containers](/docs/concepts/workloads/pods/sidecar-containers/).
* Follow the tutorial [Pods And Endpoints Termination Flow](/docs/tutorials/services/pods-and-endpoint-termination-flow/)
  to learn how to drain connections during termination.
* Learn how to [safely drain a node](/docs/tasks/administer-cluster/safely-drain-node/).
* Learn how to [force delete Pods from a StatefulSet](/docs/tasks/run-application/force-delete-stateful-set-pod/).
-->
* 进一步了解 [Pod 的生命周期](/zh-cn/docs/concepts/workloads/pods/pod-lifecycle/)。
* 进一步了解[容器生命周期回调](/zh-cn/docs/concepts/containers/container-lifecycle-hooks/)，
  其中包括终止过程中会用到的 `preStop` 回调。
* 进一步了解[边车容器](/zh-cn/docs/concepts/workloads/pods/sidecar-containers/)。
* 跟随[探索 Pod 及其端点的终止行为](/zh-cn/docs/tutorials/services/pods-and-endpoint-termination-flow/)教程，
  了解如何在终止过程中排空连接。
* 了解如何[安全地清空节点](/zh-cn/docs/tasks/administer-cluster/safely-drain-node/)。
* 了解如何[强制删除 StatefulSet 中的 Pod](/zh-cn/docs/tasks/run-application/force-delete-stateful-set-pod/)。
