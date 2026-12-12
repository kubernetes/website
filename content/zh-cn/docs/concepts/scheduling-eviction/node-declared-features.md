---
title: 节点声明式特性
content_type: concept
weight: 160
---

<!--
title: Node Declared Features
content_type: concept
weight: 160
-->

<!-- overview -->

{{< feature-state feature_gate_name="NodeDeclaredFeatures" >}}

<!--
Kubernetes nodes use _declared features_ to report the availability of specific
features that are new or feature-gated. Control plane components
use this information to make better decisions. The kube-scheduler, via the
`NodeDeclaredFeatures` plugin, ensures Pods are only placed on nodes that
explicitly support the features the Pod requires. Additionally, the
`NodeDeclaredFeatureValidator` admission controller validates Pod updates
against a node's declared features.
-->
Kubernetes 节点使用 _声明式特性_ 来报告特定功能的可用性，包括新功能和特性门控功能。
kube-scheduler 通过 `NodeDeclaredFeatures` 插件，
确保 Pod 只被调度到明确支持该 Pod 所需特性的节点上。此外，
`NodeDeclaredFeatureValidator` 准入控制器会根据节点的声明式特性验证 Pod 更新。

<!--
This mechanism helps manage version skew and improve cluster stability,
especially during cluster upgrades or in mixed-version environments where nodes
might not all have the same features enabled. This is intended for Kubernetes
feature developers introducing new node-level features and works in the
background; application developers deploying Pods do not need to interact with
this framework directly.
-->
这一机制帮助管理版本偏移并改善集群稳定性，尤其是集群在升级期间或集群处于混合版本环境时，
这些情况下各个节点可能没有都启用相同的特性。这是为 Kubernetes 特性开发人员准备的，
用于引入新的节点级特性并在后台运行；部署 Pod 的应用程序开发人员无需直接与此框架交互。

<!-- body -->

<!--
## How it works

A declared feature is a string that a node lists in the
`.status.declaredFeatures` field of the Node object. Each declarable feature
identifies a node-level feature that is still graduating through the
Kubernetes feature stages.
-->
## 工作原理 {#how-it-works}

声明特性（declared feature）是节点在 Node 对象的 `.status.declaredFeatures`
字段中列出的字符串。每个可声明特性都标识了一个仍在 Kubernetes 特性各阶段之间演进的节点级特性。

<!--
1.  **Kubelet Feature Reporting:** At startup, the kubelet on each node detects
    which managed Kubernetes features are currently enabled and reports them
    in the `.status.declaredFeatures` field of the Node. Only features
    under active development are included in this field.
-->
1.  **kubelet 特性报告：** 在启动时，每个节点上的 kubelet 会监测哪些受管理的
    Kubernetes 特性目前是启用的，并将其报告在节点的 `.status.declaredFeatures`
    字段中。只有积极开发的特性才会在此字段中列出。

<!--
2.  **Scheduler Filtering:** The default kube-scheduler uses the
    `NodeDeclaredFeatures` plugin. This plugin:
    * In the `PreFilter` stage, checks the `PodSpec` to infer the set of node
      features required by the Pod.
    * In the `Filter` stage, checks if the features listed in the node's
      `.status.declaredFeatures` satisfy the requirements inferred for the Pod.
      Pods are not scheduled onto nodes that lack the required features.

    Custom schedulers can also utilize the
    `.status.declaredFeatures` field to enforce similar constraints.
-->
2.  **调度过滤：** 默认的 kube-scheduler 使用 `NodeDeclaredFeatures` 插件。此插件：
    * 在 `PreFilter` 阶段，通过检查 `PodSpec` 来推断 Pod 所需要的阶段特性集。
    * 在 `Filter` 阶段，检查在节点 `.status.declaredFeatures`
      字段列出的特性是否满足推测的 Pod 需求。在缺少所需特性的节点上，Pod
      将不会被调度。
      
      自定义调度器同样可以利用 `.status.declaredFeatures`
      字段来确保执行类似的约束。

<!--
3.  **Admission Control:** The
    [`NodeDeclaredFeatureValidator`](/docs/reference/access-authn-authz/admission-controllers/#nodedeclaredfeaturevalidator)
    admission controller can reject Pods that require features not declared by
    the node they are bound to, preventing issues during Pod updates.
4.  **Kubelet Admission:** As a final safeguard, the kubelet re-checks a Pod's
    feature requirements against the features available on its node before
    running the Pod, and rejects the Pod if a required feature is missing.
-->
3. **准入控制：** [`NodeDeclaredFeatureValidator`](/zh-cn/docs/reference/access-authn-authz/admission-controllers/#nodedeclaredfeaturevalidator)
   准入控制器可以拒绝那些要求使用其绑定节点未声明的特性的 Pod，从而避免在
   Pod 更新期间出现问题。
4. **kubelet 准入：** 作为最后一道防线，kubelet 会在运行 Pod 之前，
   将该 Pod 的特性需求与其所在节点上可用的特性重新核对，并在缺少必需特性时拒绝该 Pod。
<!--
5.  **Post-GA Cleanup:** Once a feature is available on all nodes of a
    cluster (after the feature graduates to GA and the supported version skew
    between the control plane and nodes has passed), nodes stop declaring the
    feature. This is achieved by setting a maximum version (`MaxVersion`) for
    each declared feature: kubelets newer than this version stop listing
    the feature in `.status.declaredFeatures`, and the scheduler and the
    admission controller treat the feature as universally available and stop
    checking for it. The feature is eventually removed from the set of declared
    features as part of the standard post-GA feature cleanup.
-->
5. **GA 后清理：** 一旦某特性在集群的所有节点上均可用（即该特性已晋级为
   GA（正式发布），且控制平面与节点之间受支持的版本偏差已满足要求），节点就不再声明该特性。
   这是通过为每个声明特性设置一个最大版本（`MaxVersion`）实现的：版本高于此版本的
   kubelet 将不再在 `.status.declaredFeatures` 中列出该特性，
   而调度器和准入控制器则将该特性视为普遍可用，不再对其进行检查。
   作为标准 GA 后特性清理工作的一部分，该特性最终会从声明特性集合中移除。

<!--
## Example of a declared feature

The `RestartAllContainersOnContainerExits` declared feature indicates that a
node supports
[in-place restarts of all containers in a Pod](/docs/concepts/workloads/pods/pod-lifecycle/#restart-all-containers).
When the
[`RestartAllContainersOnContainerExits`](/docs/reference/command-line-tools-reference/feature-gates/RestartAllContainersOnContainerExits)
feature gate is enabled for the kubelet, the kubelet declares this feature in
the status of its Node:
-->
## 声明特性的示例

`RestartAllContainersOnContainerExits`
声明特性表示节点支持[就地重启 Pod 中的所有容器](/zh-cn/docs/concepts/workloads/pods/pod-lifecycle/#restart-all-containers)。
当为 kubelet 启用 [`RestartAllContainersOnContainerExits`](/zh-cn/docs/reference/command-line-tools-reference/feature-gates/RestartAllContainersOnContainerExits)
特性门控时，kubelet 会在其 Node 的 status 中声明该特性：

```yaml
apiVersion: v1
kind: Node
metadata:
  name: example-node
status:
  declaredFeatures:
  - RestartAllContainersOnContainerExits
```

<!--
A Pod requires this feature if one of its containers specifies a restart rule
with the `RestartAllContainers` action:
-->
如果 Pod 的某个容器以 `RestartAllContainers` 为操作指定了重启规则，则该 Pod 需要此特性：

<!--
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: example-pod
spec:
  containers:
  - name: main
    image: registry.k8s.io/busybox:1.27.2
    restartPolicy: Never     # Container restart policy must be specified if rules are specified
    restartPolicyRules:      # Restart the whole Pod in place on exit code 42
    - action: RestartAllContainers
      exitCodes:
        operator: In
        values: [42]
```
-->
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: example-pod
spec:
  containers:
  - name: main
    image: registry.k8s.io/busybox:1.27.2
    restartPolicy: Never     # 如果指定了规则，则必须指定容器重启策略。
    restartPolicyRules:      # 当容器退出码为 42 时，重启 Pod 中的所有容器
    - action: RestartAllContainers
      exitCodes:
        operator: In
        values: [42]
```


<!--
When scheduling this Pod, the kube-scheduler only considers nodes that list
`RestartAllContainersOnContainerExits` in their `.status.declaredFeatures`.
In a cluster where only some nodes have that feature gate enabled (for
example, part way through a cluster upgrade), this prevents the Pod from being
assigned to a node whose kubelet would ignore the restart rule.

Declared features also gate updates to running Pods. For example, the
`InPlacePodVerticalScalingInitContainers` declared feature indicates that a
node supports resizing the resources of init containers in place. 
If there is an attempt to resize an init container in a running Pod, the
`NodeDeclaredFeatureValidator` admission controller rejects the update unless
the node running that Pod declares this feature.
-->
在调度该 Pod 时，kube-scheduler 只考虑在 `.status.declaredFeatures` 中列出
`RestartAllContainersOnContainerExits` 的节点。
在只有部分节点启用了该特性门控的集群中（例如集群升级进行到一半时），这样可以避免将
Pod 分配到 kubelet 会忽略该重启规则的节点上。

声明特性也用于管控对运行中 Pod 的更新。例如，`InPlacePodVerticalScalingInitContainers`
声明特性表示节点支持就地调整 Init 容器的大小。如果尝试调整运行中 Pod 中某个 Init 容器的大小，
除非运行该 Pod 的节点声明了此特性，否则 `NodeDeclaredFeatureValidator` 准入控制器将拒绝此次更新。

## {{% heading "whatsnext" %}}

<!--
* Read about the [`NodeDeclaredFeatureValidator` admission controller](/docs/reference/access-authn-authz/admission-controllers/#nodedeclaredfeaturevalidator).
* Read the KEP for more details:
    [KEP-5328: Node Declared Features](https://github.com/kubernetes/enhancements/blob/6d3210f7dd5d547c8f7f6a33af6a09eb45193cd7/keps/sig-node/5328-node-declared-features/README.md)
-->
* 阅读关于 [`NodeDeclaredFeatureValidator` 准入控制器](/zh-cn/docs/reference/access-authn-authz/admission-controllers/#nodedeclaredfeaturevalidator)
* 阅读 KEP 以了解更多细节：
  [KEP-5328: Node Declared Features](https://github.com/kubernetes/enhancements/blob/6d3210f7dd5d547c8f7f6a33af6a09eb45193cd7/keps/sig-node/5328-node-declared-features/README.md)
