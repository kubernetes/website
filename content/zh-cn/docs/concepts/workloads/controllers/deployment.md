---
title: Deployments
api_metadata:
- apiVersion: "apps/v1"
  kind: "Deployment"
feature:
  title: 自动化上线和回滚
  description: >-
    Kubernetes 会分步骤地将针对应用或其配置的更改上线，
    同时监视应用程序运行状况以确保你不会同时终止所有实例。
    如果出现问题，Kubernetes 会为你回滚所作更改。你应该充分利用不断成长的部署方案生态系统。
description: >-
  Deployment 用于管理运行一个应用负载的一组 Pod，通常适用于不保持状态的负载。
content_type: concept
weight: 10
hide_summary: true # 在章节索引中单独列出
---
<!--
reviewers:
- janetkuo
title: Deployments
api_metadata:
- apiVersion: "apps/v1"
  kind: "Deployment"
feature:
  title: Automated rollouts and rollbacks
  description: >
    Kubernetes progressively rolls out changes to your application or its configuration, while monitoring application health to ensure it doesn't kill all your instances at the same time. If something goes wrong, Kubernetes will rollback the change for you. Take advantage of a growing ecosystem of deployment solutions.
description: >-
  A Deployment manages a set of Pods to run an application workload, usually one that doesn't maintain state.
content_type: concept
weight: 10
hide_summary: true # Listed separately in section index
-->

<!-- overview -->

<!--
A _Deployment_ provides declarative updates for {{< glossary_tooltip text="Pods" term_id="pod" >}} and
{{< glossary_tooltip term_id="replica-set" text="ReplicaSets" >}}.
-->
一个 Deployment 为 {{< glossary_tooltip text="Pod" term_id="pod" >}}
和 {{< glossary_tooltip term_id="replica-set" text="ReplicaSet" >}}
提供声明式的更新能力。

<!--
You describe a _desired state_ in a Deployment, and the Deployment {{< glossary_tooltip term_id="controller" >}} changes the actual state to the desired state at a controlled rate. You can define Deployments to create new ReplicaSets, or to remove existing Deployments and adopt all their resources with new Deployments.
-->
你负责描述 Deployment 中的**目标状态**，而 Deployment {{< glossary_tooltip term_id="controller" >}}
以受控速率更改实际状态，
使其变为期望状态。你可以定义 Deployment 以创建新的 ReplicaSet，或删除现有 Deployment，
并通过新的 Deployment 收养其资源。

{{< note >}}
<!--
Do not manage ReplicaSets owned by a Deployment. Consider opening an issue in the main Kubernetes repository if your use case is not covered below.
-->
不要管理 Deployment 所拥有的 ReplicaSet。
如果存在下面未覆盖的使用场景，请考虑在 Kubernetes 仓库中提出 Issue。
{{< /note >}}

<!-- body -->

<!--
## Use Case

The following are typical use cases for Deployments:
-->
## 用例   {#use-case}

以下是 Deployment 的典型用例：

<!--
* [Create a Deployment to rollout a ReplicaSet](#creating-a-deployment). The ReplicaSet creates Pods in the background. Check the status of the rollout to see if it succeeds or not.
* [Declare the new state of the Pods](#updating-a-deployment) by updating the PodTemplateSpec of the Deployment. A new ReplicaSet is created, and the Deployment gradually scales it up while scaling down the old ReplicaSet, ensuring Pods are replaced at a controlled rate. Each new ReplicaSet updates the revision of the Deployment.
-->
* [创建 Deployment 以将 ReplicaSet 上线](#creating-a-deployment)。ReplicaSet 在后台创建 Pod。
  检查 ReplicaSet 的上线状态，查看其是否成功。
* 通过更新 Deployment 的 PodTemplateSpec，[声明 Pod 的新状态](#updating-a-deployment)。
  新的 ReplicaSet 会被创建，同时 Deployment 会逐渐增加它的规模，
  而减少旧的 ReplicaSet 的规模，确保以受控速率替换 Pod。
  每个新的 ReplicaSet 都会更新 Deployment 的修订版本。
<!--
* [Rollback to an earlier Deployment revision](#rolling-back-a-deployment) if the current state of the Deployment is not stable. Each rollback updates the revision of the Deployment.
* [Scale up the Deployment to facilitate more load](#scaling-a-deployment).
* [Pause the rollout of a Deployment](#pausing-and-resuming-a-deployment) to apply multiple fixes to its PodTemplateSpec and then resume it to start a new rollout.
* [Use the status of the Deployment](#deployment-status) as an indicator that a rollout has stuck.
* [Clean up older ReplicaSets](#clean-up-policy) that you don't need anymore.
-->
* 如果 Deployment 的当前状态不稳定，[回滚到较早的 Deployment 版本](#rolling-back-a-deployment)。
  每次回滚都会更新 Deployment 的修订版本。
* [扩大 Deployment 规模以承担更多负载](#scaling-a-deployment)。
* [暂停 Deployment 的上线](#pausing-and-resuming-a-deployment)以应用对 PodTemplateSpec 所作的多项修改，
  然后恢复其执行以启动新的上线版本。
* [使用 Deployment 状态](#deployment-status)来判定上线过程是否出现停滞。
* [清理较旧的不再需要的 ReplicaSet](#clean-up-policy)。

<!--
The following is an example of a Deployment. It creates a ReplicaSet to bring up three `nginx` Pods:
-->
下面是一个 Deployment 示例。其中创建了一个 ReplicaSet，负责启动三个 `nginx` Pod：

{{% code_sample file="controllers/nginx-deployment.yaml" %}}

<!--
In this example:
-->
在该例中：

<!--
* A Deployment named `nginx-deployment` is created, indicated by the
  `.metadata.name` field. This name will become the basis for the ReplicaSets
  and Pods which are created later. See [Writing a Deployment Spec](#writing-a-deployment-spec)
  for more details.
* The Deployment creates a ReplicaSet that creates three replicated Pods, indicated by the `.spec.replicas` field.
* The `.spec.selector` field defines how the created ReplicaSet finds which Pods to manage.
  In this case, you select a label that is defined in the Pod template (`app: nginx`).
  However, more sophisticated selection rules are possible,
  as long as the Pod template itself satisfies the rule.
-->
* 创建名为 `nginx-deployment`（由 `.metadata.name` 字段标明）的 Deployment。
  该名称将成为后续创建 ReplicaSet 和 Pod 的命名基础。
  参阅[编写 Deployment 规约](#writing-a-deployment-spec)获取更多详细信息。
* 该 Deployment 创建一个 ReplicaSet，它创建三个（由 `.spec.replicas` 字段标明）Pod 副本。
* `.spec.selector` 字段定义所创建的 ReplicaSet 如何查找要管理的 Pod。
  在这里，你选择在 Pod 模板中定义的标签（`app: nginx`）。
  不过，更复杂的选择规则是也可能的，只要 Pod 模板本身满足所给规则即可。

  {{< note >}}
  <!--
  The `.spec.selector.matchLabels` field is a map of {key,value} pairs.
  A single {key,value} in the `matchLabels` map is equivalent to an element of `matchExpressions`,
  whose `key` field is "key", the `operator` is "In", and the `values` array contains only "value".
  All of the requirements, from both `matchLabels` and `matchExpressions`, must be satisfied in order to match.
  -->
  `.spec.selector.matchLabels` 字段是 `{key,value}` 键值对映射。
  在 `matchLabels` 映射中的每个 `{key,value}` 映射等效于 `matchExpressions` 中的一个元素，
  即其 `key` 字段是 “key”，`operator` 为 “In”，`values` 数组仅包含 “value”。
  在 `matchLabels` 和 `matchExpressions` 中给出的所有条件都必须满足才能匹配。
  {{< /note >}}

<!--
* The `.spec.template` field contains the following sub-fields:
  * The Pods are labeled `app: nginx`using the `.metadata.labels` field.
  * The Pod template's specification, or `.spec` field, indicates that
    the Pods run one container, `nginx`, which runs the `nginx`
    [Docker Hub](https://hub.docker.com/) image at version 1.14.2.
  * Create one container and name it `nginx` using the `.spec.containers[0].name` field.
-->
* `.spec.template` 字段包含以下子字段：
  * Pod 被使用 `.metadata.labels` 字段打上 `app: nginx` 标签。
  * Pod 模板规约（即 `.spec` 字段）指示 Pod 运行一个 `nginx` 容器，
    该容器运行版本为 1.14.2 的 `nginx` [Docker Hub](https://hub.docker.com/) 镜像。
  * 创建一个容器并使用 `.spec.containers[0].name` 字段将其命名为 `nginx`。

<!--
Before you begin, make sure your Kubernetes cluster is up and running.
Follow the steps given below to create the above Deployment:
-->
开始之前，请确保的 Kubernetes 集群已启动并运行。
按照以下步骤创建上述 Deployment：

<!--
1. Create the Deployment by running the following command:
-->
1. 通过运行以下命令创建 Deployment：

   ```shell
   kubectl apply -f https://k8s.io/examples/controllers/nginx-deployment.yaml
   ```

<!--
2. Run `kubectl get deployments` to check if the Deployment was created.

   If the Deployment is still being created, the output is similar to the following:
-->
2. 运行 `kubectl get deployments` 检查 Deployment 是否已创建。
   如果仍在创建 Deployment，则输出类似于：

   ```
   NAME               READY   UP-TO-DATE   AVAILABLE   AGE
   nginx-deployment   0/3     0            0           1s
   ```

   <!--
   When you inspect the Deployments in your cluster, the following fields are displayed:
   -->
   在检查集群中的 Deployment 时，所显示的字段有：

   <!--
   * `NAME` lists the names of the Deployments in the namespace.
   * `READY` displays how many replicas of the application are available to your users. It follows the pattern ready/desired.
   * `UP-TO-DATE` displays the number of replicas that have been updated to achieve the desired state.
   * `AVAILABLE` displays how many replicas of the application are available to your users.
   * `AGE` displays the amount of time that the application has been running.
   -->
   * `NAME` 列出了名字空间中 Deployment 的名称。
   * `READY` 显示应用程序的可用的“副本”数。显示的模式是“就绪个数/期望个数”。
   * `UP-TO-DATE` 显示为了达到期望状态已经更新的副本数。
   * `AVAILABLE` 显示应用可供用户使用的副本数。
   * `AGE` 显示应用程序运行的时间。

   <!--
   Notice how the number of desired replicas is 3 according to `.spec.replicas` field.
   -->
   请注意期望副本数是根据 `.spec.replicas` 字段设置 3。

<!--
3. To see the Deployment rollout status, run `kubectl rollout status deployment/nginx-deployment`.

   The output is similar to:
-->
3. 要查看 Deployment 上线状态，运行 `kubectl rollout status deployment/nginx-deployment`。

   输出类似于：

   ```
   Waiting for rollout to finish: 2 out of 3 new replicas have been updated...
   deployment "nginx-deployment" successfully rolled out
   ```

<!--
4. Run the `kubectl get deployments` again a few seconds later.
   The output is similar to this:
-->
4. 几秒钟后再次运行 `kubectl get deployments`。输出类似于：

   ```
   NAME               READY   UP-TO-DATE   AVAILABLE   AGE
   nginx-deployment   3/3     3            3           18s
   ```

   <!--
   Notice that the Deployment has created all three replicas, and all replicas are up-to-date (they contain the latest Pod template) and available.
   -->
   注意 Deployment 已创建全部三个副本，并且所有副本都是最新的（它们包含最新的 Pod 模板）
   并且可用。

<!--
5. To see the ReplicaSet (`rs`) created by the Deployment, run `kubectl get rs`. The output is similar to this:
-->
5. 要查看 Deployment 创建的 ReplicaSet（`rs`），运行 `kubectl get rs`。
   输出类似于：

   ```
   NAME                          DESIRED   CURRENT   READY   AGE
   nginx-deployment-75675f5897   3         3         3       18s
   ```

   <!--
   ReplicaSet output shows the following fields:

   * `NAME` lists the names of the ReplicaSets in the namespace.
   * `DESIRED` displays the desired number of _replicas_ of the application, which you define when you create the Deployment. This is the _desired state_.
   * `CURRENT` displays how many replicas are currently running.
   * `READY` displays how many replicas of the application are available to your users.
   * `AGE` displays the amount of time that the application has been running.
   -->
   ReplicaSet 输出中包含以下字段：

   * `NAME` 列出名字空间中 ReplicaSet 的名称。
   * `DESIRED` 显示应用的期望副本个数，即在创建 Deployment 时所定义的值。
     此为**期望状态**。
   * `CURRENT` 显示当前运行状态中的副本个数。
   * `READY` 显示应用中有多少副本可以为用户提供服务。
   * `AGE` 显示应用已经运行的时间长度。

   <!--
   Notice that the name of the ReplicaSet is always formatted as
   `[DEPLOYMENT-NAME]-[HASH]`. This name will become the basis for the Pods
   which are created.
   The `HASH` string is the same as the `pod-template-hash` label on the ReplicaSet.
   -->
   注意 ReplicaSet 的名称格式始终为 `[Deployment 名称]-[哈希]`。
   该名称将成为所创建的 Pod 的命名基础。
   其中的`哈希`字符串与 ReplicaSet 上的 `pod-template-hash` 标签一致。

<!--
6. To see the labels automatically generated for each Pod, run `kubectl get pods --show-labels`.
   The output is similar to:
-->
6. 要查看每个 Pod 自动生成的标签，运行 `kubectl get pods --show-labels`。
   输出类似于：

   ```
   NAME                                READY     STATUS    RESTARTS   AGE       LABELS
   nginx-deployment-75675f5897-7ci7o   1/1       Running   0          18s       app=nginx,pod-template-hash=75675f5897
   nginx-deployment-75675f5897-kzszj   1/1       Running   0          18s       app=nginx,pod-template-hash=75675f5897
   nginx-deployment-75675f5897-qqcnn   1/1       Running   0          18s       app=nginx,pod-template-hash=75675f5897
   ```

   <!--
   The created ReplicaSet ensures that there are three `nginx` Pods.
   -->
   所创建的 ReplicaSet 确保总是存在三个 `nginx` Pod。

{{< note >}}
<!--
You must specify an appropriate selector and Pod template labels in a Deployment
(in this case, `app: nginx`).

Do not overlap labels or selectors with other controllers (including other Deployments and StatefulSets). Kubernetes doesn't stop you from overlapping, and if multiple controllers have overlapping selectors those controllers might conflict and behave unexpectedly.
-->
你必须在 Deployment 中指定适当的选择算符和 Pod 模板标签（在本例中为 `app: nginx`）。

标签或者选择算符不要与其他控制器（包括其他 Deployment 和 StatefulSet）重叠。
Kubernetes 不会阻止你这样做，但是如果多个控制器具有重叠的选择算符，
它们可能会发生冲突执行难以预料的操作。
{{< /note >}}

<!--
### Pod-template-hash label
-->
### Pod-template-hash 标签   {#pod-template-hash-label}

{{< caution >}}
<!--
Do not change this label.
-->
不要更改此标签。
{{< /caution >}}

<!--
The `pod-template-hash` label is added by the Deployment controller to every ReplicaSet that a Deployment creates or adopts.
-->
Deployment 控制器将 `pod-template-hash` 标签添加到 Deployment
所创建或收留的每个 ReplicaSet。

<!--
This label ensures that child ReplicaSets of a Deployment do not overlap. It is generated by hashing the `PodTemplate` of the ReplicaSet and using the resulting hash as the label value that is added to the ReplicaSet selector, Pod template labels,
and in any existing Pods that the ReplicaSet might have.
-->
此标签可确保 Deployment 的子 ReplicaSet 不重叠。
标签是通过对 ReplicaSet 的 `PodTemplate` 进行哈希处理。
所生成的哈希值被添加到 ReplicaSet 选择算符、Pod 模板标签，并存在于在 ReplicaSet
可能拥有的任何现有 Pod 中。

<!--
## Updating a Deployment
-->
## 更新 Deployment   {#updating-a-deployment}

{{< note >}}
<!--
A Deployment's rollout is triggered if and only if the Deployment's Pod template (that is, `.spec.template`)
is changed, for example if the labels or container images of the template are updated. Other updates, such as scaling the Deployment, do not trigger a rollout.
-->
仅当 Deployment Pod 模板（即 `.spec.template`）发生改变时，例如模板的标签或容器镜像被更新，
才会触发 Deployment 上线。其他更新（如对 Deployment 执行扩缩容的操作）不会触发上线动作。
{{< /note >}}

<!--
Follow the steps given below to update your Deployment:
-->
按照以下步骤更新 Deployment：

<!--
1. Let's update the nginx Pods to use the `nginx:1.16.1` image instead of the `nginx:1.14.2` image.
-->
1. 先来更新 nginx Pod 以使用 `nginx:1.16.1` 镜像，而不是 `nginx:1.14.2` 镜像。

   ```shell
   kubectl set image deployment.v1.apps/nginx-deployment nginx=nginx:1.16.1
   ```

   <!--
   or use the following command:
   -->
   或者使用下面的命令：

   ```shell
   kubectl set image deployment/nginx-deployment nginx=nginx:1.16.1
   ```
   
   <!--
   where `deployment/nginx-deployment` indicates the Deployment,
   `nginx` indicates the Container the update will take place and
   `nginx:1.16.1` indicates the new image and its tag.
   -->
   在这里，`deployment/nginx-deployment` 表明 Deployment 的名称，`nginx` 表明需要进行更新的容器，
   而 `nginx:1.16.1` 则表示镜像的新版本以及它的标签。

   <!--
   The output is similar to:
   -->
   输出类似于：

   ```
   deployment.apps/nginx-deployment image updated
   ```

   <!--
   Alternatively, you can `edit` the Deployment and change `.spec.template.spec.containers[0].image` from `nginx:1.14.2` to `nginx:1.16.1`:
   -->
   或者，可以对 Deployment 执行 `edit` 操作并将 `.spec.template.spec.containers[0].image` 从
   `nginx:1.14.2` 更改至 `nginx:1.16.1`。

   ```shell
   kubectl edit deployment/nginx-deployment
   ```

   <!--
   The output is similar to:
   -->
   输出类似于：

   ```
   deployment.apps/nginx-deployment edited
   ```

<!--
2. To see the rollout status, run:
-->
2. 要查看上线状态，运行：

   ```shell
   kubectl rollout status deployment/nginx-deployment
   ```

   <!--
   The output is similar to this:
   -->
   输出类似于：

   ```
   Waiting for rollout to finish: 2 out of 3 new replicas have been updated...
   ```

   <!--
   or
   -->
   或者

   ```
   deployment "nginx-deployment" successfully rolled out
   ```

<!--
Get more details on your updated Deployment:
-->
获取关于已更新的 Deployment 的更多信息：

<!--
* After the rollout succeeds, you can view the Deployment by running `kubectl get deployments`.
  The output is similar to this:
-->
* 在上线成功后，可以通过运行 `kubectl get deployments` 来查看 Deployment。
  输出类似于：

  ```
  NAME               READY   UP-TO-DATE   AVAILABLE   AGE
  nginx-deployment   3/3     3            3           36s
  ```

<!--
* Run `kubectl get rs` to see that the Deployment updated the Pods by creating a new ReplicaSet and scaling it
up to 3 replicas, as well as scaling down the old ReplicaSet to 0 replicas.
-->
* 运行 `kubectl get rs` 以查看 Deployment 通过创建新的 ReplicaSet 并将其扩容到
  3 个副本并将旧 ReplicaSet 缩容到 0 个副本完成了 Pod 的更新操作：

  ```shell
  kubectl get rs
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  NAME                          DESIRED   CURRENT   READY   AGE
  nginx-deployment-1564180365   3         3         3       6s
  nginx-deployment-2035384211   0         0         0       36s
  ```

<!--
* Running `get pods` should now show only the new Pods:
-->
* 现在运行 `get pods` 应仅显示新的 Pod：

  ```shell
  kubectl get pods
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  NAME                                READY     STATUS    RESTARTS   AGE
  nginx-deployment-1564180365-khku8   1/1       Running   0          14s
  nginx-deployment-1564180365-nacti   1/1       Running   0          14s
  nginx-deployment-1564180365-z9gth   1/1       Running   0          14s
  ```

  <!--
  Next time you want to update these Pods, you only need to update the Deployment's Pod template again.

  Deployment ensures that only a certain number of Pods are down while they are being updated. By default,
  it ensures that at least 75% of the desired number of Pods are up (25% max unavailable).
  -->
  下次要更新这些 Pod 时，只需再次更新 Deployment Pod 模板即可。

  Deployment 可确保在更新时仅关闭一定数量的 Pod。默认情况下，它确保至少所需
  Pod 的 75% 处于运行状态（最大不可用比例为 25%）。

  <!--
  Deployment also ensures that only a certain number of Pods are created above the desired number of Pods.
  By default, it ensures that at most 125% of the desired number of Pods are up (25% max surge).
  -->
  Deployment 还确保仅所创建 Pod 数量只可能比期望 Pod 数高一点点。
  默认情况下，它可确保启动的 Pod 个数比期望个数最多多出 125%（最大峰值 25%）。

  <!--
  For example, if you look at the above Deployment closely, you will see that it first creates a new Pod,
  then deletes an old Pod, and creates another new one. It does not kill old Pods until a sufficient number of
  new Pods have come up, and does not create new Pods until a sufficient number of old Pods have been killed.
  It makes sure that at least 3 Pods are available and that at max 4 Pods in total are available. In case of
  a Deployment with 4 replicas, the number of Pods would be between 3 and 5.
  -->
  例如，如果仔细查看上述 Deployment ，将看到它首先创建了一个新的 Pod，然后删除旧的 Pod，
  并创建了新的 Pod。它不会杀死旧 Pod，直到有足够数量的新 Pod 已经出现。
  在足够数量的旧 Pod 被杀死前并没有创建新 Pod。它确保至少 3 个 Pod 可用，
  同时最多总共 4 个 Pod 可用。
  当 Deployment 设置为 4 个副本时，Pod 的个数会介于 3 和 5 之间。

<!--
* Get details of your Deployment:
-->
* 获取 Deployment 的更多信息

  ```shell
  kubectl describe deployments
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  Name:                   nginx-deployment
  Namespace:              default
  CreationTimestamp:      Thu, 30 Nov 2017 10:56:25 +0000
  Labels:                 app=nginx
  Annotations:            deployment.kubernetes.io/revision=2
  Selector:               app=nginx
  Replicas:               3 desired | 3 updated | 3 total | 3 available | 0 unavailable
  StrategyType:           RollingUpdate
  MinReadySeconds:        0
  RollingUpdateStrategy:  25% max unavailable, 25% max surge
  Pod Template:
    Labels:  app=nginx
     Containers:
      nginx:
        Image:        nginx:1.16.1
        Port:         80/TCP
        Environment:  <none>
        Mounts:       <none>
      Volumes:        <none>
    Conditions:
      Type           Status  Reason
      ----           ------  ------
      Available      True    MinimumReplicasAvailable
      Progressing    True    NewReplicaSetAvailable
    OldReplicaSets:  <none>
    NewReplicaSet:   nginx-deployment-1564180365 (3/3 replicas created)
    Events:
      Type    Reason             Age   From                   Message
      ----    ------             ----  ----                   -------
      Normal  ScalingReplicaSet  2m    deployment-controller  Scaled up replica set nginx-deployment-2035384211 to 3
      Normal  ScalingReplicaSet  24s   deployment-controller  Scaled up replica set nginx-deployment-1564180365 to 1
      Normal  ScalingReplicaSet  22s   deployment-controller  Scaled down replica set nginx-deployment-2035384211 to 2
      Normal  ScalingReplicaSet  22s   deployment-controller  Scaled up replica set nginx-deployment-1564180365 to 2
      Normal  ScalingReplicaSet  19s   deployment-controller  Scaled down replica set nginx-deployment-2035384211 to 1
      Normal  ScalingReplicaSet  19s   deployment-controller  Scaled up replica set nginx-deployment-1564180365 to 3
      Normal  ScalingReplicaSet  14s   deployment-controller  Scaled down replica set nginx-deployment-2035384211 to 0
  ```

  <!--
  Here you see that when you first created the Deployment, it created a ReplicaSet (nginx-deployment-2035384211)
  and scaled it up to 3 replicas directly. When you updated the Deployment, it created a new ReplicaSet
  (nginx-deployment-1564180365) and scaled it up to 1 and waited for it to come up. Then it scaled down the old ReplicaSet
  to 2 and scaled up the new ReplicaSet to 2 so that at least 3 Pods were available and at most 4 Pods were created at all times.
  It then continued scaling up and down the new and the old ReplicaSet, with the same rolling update strategy.
  Finally, you'll have 3 available replicas in the new ReplicaSet, and the old ReplicaSet is scaled down to 0.
  -->
  你可以看到，当第一次创建 Deployment 时，它创建了一个 ReplicaSet（`nginx-deployment-2035384211`）
  并将其直接扩容至 3 个副本。更新 Deployment 时，它创建了一个新的 ReplicaSet
  （nginx-deployment-1564180365），并将其扩容为 1，等待其就绪；然后将旧 ReplicaSet 缩容到 2，
  将新的 ReplicaSet 扩容到 2 以便至少有 3 个 Pod 可用且最多创建 4 个 Pod。
  然后，它使用相同的滚动更新策略继续对新的 ReplicaSet 扩容并对旧的 ReplicaSet 缩容。
  最后，你将有 3 个可用的副本在新的 ReplicaSet 中，旧 ReplicaSet 将缩容到 0。

{{< note >}}
<!--
Kubernetes doesn't count terminating Pods when calculating the number of `availableReplicas`, which must be between
`replicas - maxUnavailable` and `replicas + maxSurge`. As a result, you might notice that there are more Pods than
expected during a rollout, and that the total resources consumed by the Deployment is more than `replicas + maxSurge`
until the `terminationGracePeriodSeconds` of the terminating Pods expires.
-->
Kubernetes 在计算 `availableReplicas` 数值时不考虑终止过程中的 Pod，
`availableReplicas` 的值一定介于 `replicas - maxUnavailable` 和 `replicas + maxSurge` 之间。
因此，你可能在上线期间看到 Pod 个数比预期的多，Deployment 所消耗的总的资源也大于
`replicas + maxSurge` 个 Pod 所用的资源，直到被终止的 Pod 所设置的
`terminationGracePeriodSeconds` 到期为止。
{{< /note >}}

<!--
### Rollover (aka multiple updates in-flight)

Each time a new Deployment is observed by the Deployment controller, a ReplicaSet is created to bring up
the desired Pods. If the Deployment is updated, the existing ReplicaSet that controls Pods whose labels
match `.spec.selector` but whose template does not match `.spec.template` is scaled down. Eventually, the new
ReplicaSet is scaled to `.spec.replicas` and all old ReplicaSets is scaled to 0.
-->
### 翻转（多 Deployment 动态更新）   {#rollover-aka-multiple-updates-in-flight}

Deployment 控制器每次注意到新的 Deployment 时，都会创建一个 ReplicaSet 以启动所需的 Pod。
如果更新了 Deployment，则控制标签匹配 `.spec.selector` 但模板不匹配
`.spec.template` 的 Pod 的现有 ReplicaSet 被缩容。
最终，新的 ReplicaSet 缩放为 `.spec.replicas` 个副本，
所有旧 ReplicaSet 缩放为 0 个副本。

<!--
If you update a Deployment while an existing rollout is in progress, the Deployment creates a new ReplicaSet
as per the update and start scaling that up, and rolls over the ReplicaSet that it was scaling up previously
-- it will add it to its list of old ReplicaSets and start scaling it down.
-->
当 Deployment 正在上线时被更新，Deployment 会针对更新创建一个新的 ReplicaSet
并开始对其扩容，之前正在被扩容的 ReplicaSet 会被翻转，添加到旧 ReplicaSet 列表并开始缩容。

<!--
For example, suppose you create a Deployment to create 5 replicas of `nginx:1.14.2`,
but then update the Deployment to create 5 replicas of `nginx:1.16.1`, when only 3
replicas of `nginx:1.14.2` had been created. In that case, the Deployment immediately starts
killing the 3 `nginx:1.14.2` Pods that it had created, and starts creating
`nginx:1.16.1` Pods. It does not wait for the 5 replicas of `nginx:1.14.2` to be created
before changing course.
-->
例如，假定你在创建一个 Deployment 以生成 `nginx:1.14.2` 的 5 个副本，但接下来更新
Deployment 以创建 5 个 `nginx:1.16.1` 的副本，而此时只有 3 个 `nginx:1.14.2`
副本已创建。在这种情况下，Deployment 会立即开始杀死 3 个 `nginx:1.14.2` Pod，
并开始创建 `nginx:1.16.1` Pod。它不会等待 `nginx:1.14.2` 的 5
个副本都创建完成后才开始执行变更动作。

<!--
### Label selector updates
-->
### 更改标签选择算符   {#label-selector-updates}

<!--
A Deployment's label selector is **immutable** after creation;
it cannot be updated via `kubectl patch`, `kubectl edit`, `kubectl apply`, or tools like `helm upgrade`.

If you must change the selector, you have to delete the Deployment and recreate it.
By default, deleting the Deployment also deletes its running Pods, causing downtime; use
`--cascade=orphan` if you need those Pods to keep running while you recreate the Deployment
(see the implications below).
Exercise great caution and ensure you grasp the following implications:
-->
Deployment 的标签选择算符在创建后**不可更改**；
它无法通过 `kubectl patch`、`kubectl edit`、`kubectl apply`
或 `helm upgrade` 等工具进行更新。

如果必须更改选择算符，则必须删除 Deployment 并重新创建。
默认情况下，删除 Deployment 也会删除其正在运行的 Pod，从而导致停机；
如果你需要在重建 Deployment 的同时保持这些 Pod 继续运行，
请使用 `--cascade=orphan`（请参阅下文了解相关影响）。
你务必要谨慎操作，并确保自己理解以下潜在影响：

<!--
* **Additions:** When you create a new Deployment with a narrower selector, the new Deployment **must** also have a suitable Pod template.
  If you have an existing manifest and you edit the manifest to narrow the selector, you need to edit the metadata of the Pod template inside that Deployment, adding the
  new labels
  to match, as otherwise the API server returns a validation error. This is a _non-overlapping_ change:
  the new Deployment will not "see" the old Pods (which lack the new label), causing the old
  ReplicaSet to be **orphaned** and a brand-new ReplicaSet to be created.
* **Value Updates:** Changing the existing value in a selector key (e.g., from `v1` to `v2`)
  results in the same behavior as additions (orphaning and recreation).
* **Removals:** Removing an existing key from the Deployment selector does not require any changes
  in the Pod template labels. This is an _overlapping_ change: the new, broader selector would
  match the old Pods. Existing ReplicaSets are not orphaned, and a new ReplicaSet is not created,
  but note that the removed label still exists in any existing Pods and ReplicaSets.
  You can clean that up by triggering a rollout for the Deployment.
-->
* **新增内容：** 当你使用条件更苛刻的选择算符创建新的 Deployment
  时，新 Deployment **必须**拥有合适的 Pod 模板。
  如果你已有清单文件，并对其进行编辑以缩小选择算符的范围，则需要编辑该
  Deployment 中 Pod 模板的元数据，添加新的标签以与之匹配，否则
  API 服务器将返回验证错误。
  将被执行的变更是一个**非覆盖性质**的变更：新的 Deployment 将无法“看到”旧的
  Pod（缺少新标签），导致旧的 ReplicaSet 被**孤立**，与此同时一个全新的 ReplicaSet 会被创建。
* **值更新：** 更改选择算符中某些键的现有值（例如，从 `v1` 到 `v2`）会导致与添加相同的行为（孤立加上重新创建）。
* **移除操作：** 从 Deployment 选择算符中移除已有的键时不需要更改 Pod 模板标签。
  这类变更是**覆盖性质**的：新的、范围更广的选择算符将匹配旧的 Pod。
  现有的 ReplicaSet 不会被孤立，也不会创建新的 ReplicaSet，
  但请注意，已移除的标签仍然存在于任何现有的 Pod 和 ReplicaSet 中。
  你可以通过触发 Deployment 的滚动更新来清理这些标签。

<!--
## Rolling Back a Deployment
-->
## 回滚 Deployment {#rolling-back-a-deployment}

<!--
Sometimes, you may want to rollback a Deployment; for example, when the Deployment is not stable, such as crash looping.
By default, all of the Deployment's rollout history is kept in the system so that you can rollback anytime you want
(you can change that by modifying revision history limit).
-->
有时，你可能想要回滚 Deployment；例如，当 Deployment 不稳定时（例如进入反复崩溃状态）。
默认情况下，Deployment 的所有上线记录都保留在系统中，以便可以随时回滚
（你可以通过修改修订历史记录限制来更改这一约束）。

{{< note >}}
<!--
A Deployment's revision is created when a Deployment's rollout is triggered. This means that the
new revision is created if and only if the Deployment's Pod template (`.spec.template`) is changed,
for example if you update the labels or container images of the template. Other updates, such as scaling the Deployment,
do not create a Deployment revision, so that you can facilitate simultaneous manual- or auto-scaling.
This means that when you roll back to an earlier revision, only the Deployment's Pod template part is
rolled back.
-->
Deployment 被触发上线时，系统就会创建 Deployment 的新的修订版本。
这意味着仅当 Deployment 的 Pod 模板（`.spec.template`）发生更改时，才会创建新修订版本
-- 例如，模板的标签或容器镜像发生变化。
其他更新，如 Deployment 的扩缩容操作不会创建 Deployment 修订版本。
这是为了方便同时执行手动缩放或自动缩放。
换言之，当你回滚到较早的修订版本时，只有 Deployment 的 Pod 模板部分会被回滚。
{{< /note >}}

<!--
* Suppose that you made a typo while updating the Deployment, by putting the image name as `nginx:1.161` instead of `nginx:1.16.1`:
-->
* 假设你在更新 Deployment 时犯了一个拼写错误，将镜像名称命名设置为
  `nginx:1.161` 而不是 `nginx:1.16.1`：

  ```shell
  kubectl set image deployment/nginx-deployment nginx=nginx:1.161
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  deployment.apps/nginx-deployment image updated
  ```

<!--
* The rollout gets stuck. You can verify it by checking the rollout status:
-->
* 此上线进程会出现停滞。你可以通过检查上线状态来验证：

  ```shell
  kubectl rollout status deployment/nginx-deployment
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  Waiting for rollout to finish: 1 out of 3 new replicas have been updated...
  ```

<!--
* Press Ctrl-C to stop the above rollout status watch. For more information on stuck rollouts,
[read more here](#deployment-status).
-->
* 按 Ctrl-C 停止上述上线状态观测。有关上线停滞的详细信息，[参考这里](#deployment-status)。

<!--
* You see that the number of old replicas (adding the replica count from
  `nginx-deployment-1564180365` and `nginx-deployment-2035384211`) is 3, and the number of
  new replicas (from `nginx-deployment-3066724191`) is 1.
-->
* 你可以看到旧的副本（算上来自 `nginx-deployment-1564180365` 和
  `nginx-deployment-2035384211` 的副本）有 3 个，
  新的副本（来自 `nginx-deployment-3066724191`）有 1 个：

  ```shell
  kubectl get rs
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  NAME                          DESIRED   CURRENT   READY   AGE
  nginx-deployment-1564180365   3         3         3       25s
  nginx-deployment-2035384211   0         0         0       36s
  nginx-deployment-3066724191   1         1         0       6s
  ```

<!--
* Looking at the Pods created, you see that 1 Pod created by new ReplicaSet is stuck in an image pull loop.
-->
* 查看所创建的 Pod，你会注意到新 ReplicaSet 所创建的 1 个 Pod
  卡顿在镜像拉取循环中。

  ```shell
  kubectl get pods
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  NAME                                READY     STATUS             RESTARTS   AGE
  nginx-deployment-1564180365-70iae   1/1       Running            0          25s
  nginx-deployment-1564180365-jbqqo   1/1       Running            0          25s
  nginx-deployment-1564180365-hysrc   1/1       Running            0          25s
  nginx-deployment-3066724191-08mng   0/1       ImagePullBackOff   0          6s
  ```

  {{< note >}}
  <!--
  The Deployment controller stops the bad rollout automatically, and stops scaling up the new ReplicaSet. This depends on the rollingUpdate parameters (`maxUnavailable` specifically) that you have specified. Kubernetes by default sets the value to 25%.
  -->
  Deployment 控制器自动停止有问题的上线过程，并停止对新的 ReplicaSet 扩容。
  这行为取决于所指定的 rollingUpdate 参数（具体为 `maxUnavailable`）。
  默认情况下，Kubernetes 将此值设置为 25%。
  {{< /note >}}

<!--
* Get the description of the Deployment:
-->
* 获取 Deployment 描述信息：

  ```shell
  kubectl describe deployment
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  Name:           nginx-deployment
  Namespace:      default
  CreationTimestamp:  Tue, 15 Mar 2016 14:48:04 -0700
  Labels:         app=nginx
  Selector:       app=nginx
  Replicas:       3 desired | 1 updated | 4 total | 3 available | 1 unavailable
  StrategyType:       RollingUpdate
  MinReadySeconds:    0
  RollingUpdateStrategy:  25% max unavailable, 25% max surge
  Pod Template:
    Labels:  app=nginx
    Containers:
     nginx:
      Image:        nginx:1.161
      Port:         80/TCP
      Host Port:    0/TCP
      Environment:  <none>
      Mounts:       <none>
    Volumes:        <none>
  Conditions:
    Type           Status  Reason
    ----           ------  ------
    Available      True    MinimumReplicasAvailable
    Progressing    True    ReplicaSetUpdated
  OldReplicaSets:     nginx-deployment-1564180365 (3/3 replicas created)
  NewReplicaSet:      nginx-deployment-3066724191 (1/1 replicas created)
  Events:
    FirstSeen LastSeen    Count   From                    SubObjectPath   Type        Reason              Message
    --------- --------    -----   ----                    -------------   --------    ------              -------
    1m        1m          1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled up replica set nginx-deployment-2035384211 to 3
    22s       22s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled up replica set nginx-deployment-1564180365 to 1
    22s       22s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled down replica set nginx-deployment-2035384211 to 2
    22s       22s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled up replica set nginx-deployment-1564180365 to 2
    21s       21s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled down replica set nginx-deployment-2035384211 to 1
    21s       21s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled up replica set nginx-deployment-1564180365 to 3
    13s       13s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled down replica set nginx-deployment-2035384211 to 0
    13s       13s         1       {deployment-controller }                Normal      ScalingReplicaSet   Scaled up replica set nginx-deployment-3066724191 to 1
  ```

  <!--
  To fix this, you need to rollback to a previous revision of Deployment that is stable.
  -->
  要解决此问题，需要回滚到以前稳定的 Deployment 版本。

<!--
### Checking Rollout History of a Deployment

Follow the steps given below to check the rollout history:
-->
### 检查 Deployment 上线历史   {#checking-rollout-history-of-a-deployment}

按照如下步骤检查回滚历史：

<!--
1. First, check the revisions of this Deployment:
-->
1. 首先，检查 Deployment 修订历史：

   ```shell
   kubectl rollout history deployment/nginx-deployment
   ```

   <!--
   The output is similar to this:
   -->
   输出类似于：

   ```
   deployments "nginx-deployment"
   REVISION    CHANGE-CAUSE
   1           <none>
   2           <none>
   3           <none>
   ```

   <!--
   `CHANGE-CAUSE` is copied from the Deployment annotation `kubernetes.io/change-cause` to its revisions upon creation. You can specify the`CHANGE-CAUSE` message by:
   -->
   `CHANGE-CAUSE` 的内容是从 Deployment 的 `kubernetes.io/change-cause` 注解复制过来的。
   复制动作发生在修订版本创建时。你可以通过以下方式设置 `CHANGE-CAUSE` 消息：

   <!--
   * Annotating the Deployment with `kubectl annotate deployment/nginx-deployment kubernetes.io/change-cause="image updated to 1.16.1"`
   * Manually editing the manifest of the resource.
   * Using tooling that sets the annotation automatically.
   -->
   * 使用 `kubectl annotate deployment/nginx-deployment kubernetes.io/change-cause="image updated to 1.16.1"`
     为 Deployment 添加注解。
   * 手动编辑资源的清单。
   * 使用可自动设置注解的工具。

   {{< note >}}
   <!--
   In older versions of Kubernetes, you could use the `--record` flag with kubectl commands to automatically populate the `CHANGE-CAUSE` field. This flag is deprecated and will be removed in a future release.
   -->
   在 Kubernetes 旧版本中，可以使用 kubectl 命令的 `--record` 标志自动填充 `CHANGE-CAUSE` 字段。
   此标志已弃用，并将在未来的版本中移除。
   {{< /note >}}

<!--
2. To see the details of each revision, run:
-->
2. 要查看修订历史的详细信息，运行：

   ```shell
   kubectl rollout history deployment/nginx-deployment --revision=2
   ```

   <!--
   The output is similar to this:
   -->
   输出类似于：

   ```
   deployments "nginx-deployment" revision 2
     Labels:       app=nginx
             pod-template-hash=1159050644
     Containers:
      nginx:
       Image:      nginx:1.16.1
       Port:       80/TCP
        QoS Tier:
           cpu:      BestEffort
           memory:   BestEffort
       Environment Variables:      <none>
     No volumes.
   ```

<!--
### Rolling Back to a Previous Revision
Follow the steps given below to rollback the Deployment from the current version to the previous version, which is version 2.
-->
### 回滚到之前的修订版本   {#rolling-back-to-a-previous-revision}

按照下面给出的步骤将 Deployment 从当前版本回滚到以前的版本（即版本 2）。

<!--
1. Now you've decided to undo the current rollout and rollback to the previous revision:
-->
1. 假定现在你已决定撤消当前上线并回滚到以前的修订版本：

   ```shell
   kubectl rollout undo deployment/nginx-deployment
   ```

   <!--
   The output is similar to this:
   -->
   输出类似于：

   ```
   deployment.apps/nginx-deployment rolled back
   ```

   <!--
   Alternatively, you can rollback to a specific revision by specifying it with `--to-revision`:
   -->
   或者，你也可以通过使用 `--to-revision` 来回滚到特定修订版本：

   ```shell
   kubectl rollout undo deployment/nginx-deployment --to-revision=2
   ```

   <!--
   The output is similar to this:
   -->
   输出类似于：

   ```
   deployment.apps/nginx-deployment rolled back
   ```

   <!--
   For more details about rollout related commands, read [`kubectl rollout`](/docs/reference/generated/kubectl/kubectl-commands#rollout).
   -->
   与回滚相关的指令的更详细信息，请参考
   [`kubectl rollout`](/docs/reference/generated/kubectl/kubectl-commands#rollout)。

   <!--
   The Deployment is now rolled back to a previous stable revision. As you can see, a `DeploymentRollback` event
   for rolling back to revision 2 is generated from Deployment controller.
   -->
   现在，Deployment 正在回滚到以前的稳定版本。正如你所看到的，Deployment
   控制器生成了回滚到修订版本 2 的 `DeploymentRollback` 事件。

<!--
2. Check if the rollback was successful and the Deployment is running as expected, run:
-->
2. 检查回滚是否成功以及 Deployment 是否正在运行，你可以运行：

   ```shell
   kubectl get deployment nginx-deployment
   ```

   <!--
   The output is similar to this:
   -->
   输出类似于：

   ```
   NAME               READY   UP-TO-DATE   AVAILABLE   AGE
   nginx-deployment   3/3     3            3           30m
   ```

<!--
3. Get the description of the Deployment:
-->
3. 获取 Deployment 描述信息：

   ```shell
   kubectl describe deployment nginx-deployment
   ```

   <!--
   The output is similar to this:
   -->
   输出类似于：

   ```
   Name:                   nginx-deployment
   Namespace:              default
   CreationTimestamp:      Sun, 02 Sep 2018 18:17:55 -0500
   Labels:                 app=nginx
   Annotations:            deployment.kubernetes.io/revision=4
   Selector:               app=nginx
   Replicas:               3 desired | 3 updated | 3 total | 3 available | 0 unavailable
   StrategyType:           RollingUpdate
   MinReadySeconds:        0
   RollingUpdateStrategy:  25% max unavailable, 25% max surge
   Pod Template:
     Labels:  app=nginx
     Containers:
      nginx:
       Image:        nginx:1.16.1
       Port:         80/TCP
       Host Port:    0/TCP
       Environment:  <none>
       Mounts:       <none>
     Volumes:        <none>
   Conditions:
     Type           Status  Reason
     ----           ------  ------
     Available      True    MinimumReplicasAvailable
     Progressing    True    NewReplicaSetAvailable
   OldReplicaSets:  <none>
   NewReplicaSet:   nginx-deployment-c4747d96c (3/3 replicas created)
   Events:
     Type    Reason              Age   From                   Message
     ----    ------              ----  ----                   -------
     Normal  ScalingReplicaSet   12m   deployment-controller  Scaled up replica set nginx-deployment-75675f5897 to 3
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled up replica set nginx-deployment-c4747d96c to 1
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled down replica set nginx-deployment-75675f5897 to 2
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled up replica set nginx-deployment-c4747d96c to 2
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled down replica set nginx-deployment-75675f5897 to 1
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled up replica set nginx-deployment-c4747d96c to 3
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled down replica set nginx-deployment-75675f5897 to 0
     Normal  ScalingReplicaSet   11m   deployment-controller  Scaled up replica set nginx-deployment-595696685f to 1
     Normal  DeploymentRollback  15s   deployment-controller  Rolled back deployment "nginx-deployment" to revision 2
     Normal  ScalingReplicaSet   15s   deployment-controller  Scaled down replica set nginx-deployment-595696685f to 0
   ```

<!--
## Scaling a Deployment

You can scale a Deployment by using the following command:
-->
## 缩放 Deployment   {#scaling-a-deployment}

你可以使用如下指令缩放 Deployment：

```shell
kubectl scale deployment/nginx-deployment --replicas=10
```

<!--
The output is similar to this:
-->
输出类似于：

```
deployment.apps/nginx-deployment scaled
```

<!--
Assuming [horizontal Pod autoscaling](/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) is enabled
in your cluster, you can set up an autoscaler for your Deployment and choose the minimum and maximum number of
Pods you want to run based on the CPU utilization of your existing Pods.
-->
假设集群启用了 [Pod 的水平自动缩放](/zh-cn/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)，
你可以为 Deployment 设置自动缩放器，并基于现有 Pod 的 CPU 利用率选择要运行的
Pod 个数下限和上限。

```shell
kubectl autoscale deployment/nginx-deployment --min=10 --max=15 --cpu-percent=80
```

<!--
The output is similar to this:
-->
输出类似于：

```
deployment.apps/nginx-deployment scaled
```

{{< alert color="info" title="Note" >}}
<!--
When the
[`WorkloadWithDeployment`](/docs/reference/command-line-tools-reference/feature-gates/)
feature gate is enabled and a Deployment uses
[gang scheduling](#automatic-podgroup-management), the gang size follows
`schedulingPolicy.gang.minCount`, or `.spec.replicas` when `minCount` is unset.

The gang size can be changed in two ways:

- Set, update, or unset `.spec.scheduling.schedulingPolicy.gang.minCount`.
- Change `.spec.replicas` when `minCount` is unset.
-->
当启用 [`WorkloadWithDeployment`](/zh-cn/docs/reference/command-line-tools-reference/feature-gates/)
特性门控，且 Deployment 使用 [Gang 调度](#automatic-podgroup-management)时，组大小取自
`schedulingPolicy.gang.minCount`；若未设置 `minCount`，则取 `.spec.replicas`。

组大小可以通过两种方式更改：

- 设置、更新或取消设置 `.spec.scheduling.schedulingPolicy.gang.minCount`。
- 在未设置 `minCount` 时更改 `.spec.replicas`。

<!--
The Deployment controller updates the Workload template, and the ReplicaSet
controller reconciles the PodGroup's minimum count before managing Pods.
For positive replica counts, updates apply to future scheduling cycles without
recreating the PodGroup or evicting running Pods. Additional Pods remain Pending
if scheduling requirements cannot be met.

For a positive replica count, `gang.minCount` must not exceed `.spec.replicas`.
An explicit `minCount` therefore acts as a minimum for manual scaling and
horizontal Pod autoscaling. Leaving `minCount` unset allows the gang size to
follow the replica count.

Scaling to zero is allowed with an explicit `minCount`. The Workload retains
the explicit value, or 1 when unset, while the PodGroup is deleted. Scaling above
zero recreates the PodGroup before creating Pods. A positive replica count below
an explicit `minCount` is rejected.
-->
Deployment 控制器会更新 Workload 模板，而 ReplicaSet 控制器在管理 Pod 之前会协调 PodGroup
的最小数量。对于正数副本数，此类更新仅作用于后续的调度周期，不会重建 PodGroup，也不会驱逐正在运行的 Pod。
如果无法满足调度要求，额外的 Pod 将保持 Pending 状态。

对于正数副本数，`gang.minCount` 不得大于 `.spec.replicas`。因此，显式设置的
`minCount` 会作为手动扩缩与水平 Pod 自动扩缩的最小值。保持 `minCount` 未设置，
则允许组大小随副本数变化。

允许在显式设置 `minCount` 的情况下扩容到零。此时 Workload 会保留该显式值（未设置时为 1），
同时 PodGroup 被删除。扩容到零以上会先重建 PodGroup，然后创建 Pod。
若正数副本数小于显式设置的 `minCount`，则该请求会被拒绝。
{{< /alert >}}


<!--
### Proportional scaling

RollingUpdate Deployments support running multiple versions of an application at the same time. When you
or an autoscaler scales a RollingUpdate Deployment that is in the middle of a rollout (either in progress
or paused), the Deployment controller balances the additional replicas in the existing active
ReplicaSets (ReplicaSets with Pods) in order to mitigate risk. This is called *proportional scaling*.
-->
### 比例缩放  {#proportional-scaling}

RollingUpdate 的 Deployment 支持同时运行应用程序的多个版本。
当自动缩放器缩放处于上线进程（仍在进行中或暂停）中的 RollingUpdate Deployment 时，
Deployment 控制器会平衡现有的活跃状态的 ReplicaSet（含 Pod 的 ReplicaSet）中的额外副本，
以降低风险。这称为**比例缩放（Proportional Scaling）**。

<!--
For example, you are running a Deployment with 10 replicas, [maxSurge](#max-surge)=3, and [maxUnavailable](#max-unavailable)=2.
-->
例如，你正在运行一个 10 个副本的 Deployment，其
[maxSurge](#max-surge)=3，[maxUnavailable](#max-unavailable)=2。

<!--
* Ensure that the 10 replicas in your Deployment are running.
-->
* 确保 Deployment 的这 10 个副本都在运行。

  ```shell
  kubectl get deploy
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  NAME                 DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
  nginx-deployment     10        10        10           10          50s
  ```

<!--
* You update to a new image which happens to be unresolvable from inside the cluster.
-->
* 更新 Deployment 使用新镜像，碰巧该镜像无法从集群内部解析。

  ```shell
  kubectl set image deployment/nginx-deployment nginx=nginx:sometag
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  deployment.apps/nginx-deployment image updated
  ```

<!--
* The image update starts a new rollout with ReplicaSet nginx-deployment-1989198191, but it's blocked due to the
`maxUnavailable` requirement that you mentioned above. Check out the rollout status:
-->
* 镜像更新使用 ReplicaSet `nginx-deployment-1989198191` 启动新的上线过程，
  但由于上面提到的 `maxUnavailable` 要求，该进程被阻塞了。检查上线状态：

  ```shell
  kubectl get rs
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  NAME                          DESIRED   CURRENT   READY     AGE
  nginx-deployment-1989198191   5         5         0         9s
  nginx-deployment-618515232    8         8         8         1m
  ```

<!--
* Then a new scaling request for the Deployment comes along. The autoscaler increments the Deployment replicas
to 15. The Deployment controller needs to decide where to add these new 5 replicas. If you weren't using
proportional scaling, all 5 of them would be added in the new ReplicaSet. With proportional scaling, you
spread the additional replicas across all ReplicaSets. Bigger proportions go to the ReplicaSets with the
most replicas and lower proportions go to ReplicaSets with less replicas. Any leftovers are added to the
ReplicaSet with the most replicas. ReplicaSets with zero replicas are not scaled up.
-->
* 然后，出现了新的 Deployment 扩缩请求。自动缩放器将 Deployment 副本增加到 15。
  Deployment 控制器需要决定在何处添加 5 个新副本。如果未使用比例缩放，所有 5 个副本
  都将添加到新的 ReplicaSet 中。使用比例缩放时，可以将额外的副本分布到所有 ReplicaSet。
  较大比例的副本会被添加到拥有最多副本的 ReplicaSet，而较低比例的副本会进入到
  副本较少的 ReplicaSet。所有剩下的副本都会添加到副本最多的 ReplicaSet。
  具有零副本的 ReplicaSet 不会被扩容。

<!--
In our example above, 3 replicas are added to the old ReplicaSet and 2 replicas are added to the
new ReplicaSet. The rollout process should eventually move all replicas to the new ReplicaSet, assuming
the new replicas become healthy. To confirm this, run:
-->
在上面的示例中，3 个副本被添加到旧 ReplicaSet 中，2 个副本被添加到新 ReplicaSet。
假定新的副本都很健康，上线过程最终应将所有副本迁移到新的 ReplicaSet 中。
要确认这一点，请运行：

```shell
kubectl get deploy
```

<!--
The output is similar to this:
-->
输出类似于：

```
NAME                 DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment     15        18        7            8           7m
```

<!--
The rollout status confirms how the replicas were added to each ReplicaSet.
-->
上线状态确认了副本是如何被添加到每个 ReplicaSet 的。

```shell
kubectl get rs
```

<!--
The output is similar to this:
-->
输出类似于：

```
NAME                          DESIRED   CURRENT   READY     AGE
nginx-deployment-1989198191   7         7         0         7m
nginx-deployment-618515232    11        11        11        7m
```

<!--
## Pausing and Resuming a rollout of a Deployment {#pausing-and-resuming-a-deployment}

When you update a Deployment, or plan to, you can pause rollouts
for that Deployment before you trigger one or more updates. When
you're ready to apply those changes, you resume rollouts for the
Deployment. This approach allows you to
apply multiple fixes in between pausing and resuming without triggering unnecessary rollouts.
-->
## 暂停、恢复 Deployment 的上线过程  {#pausing-and-resuming-a-deployment}

在你更新一个 Deployment 的时候，或者计划更新它的时候，
你可以在触发一个或多个更新之前暂停 Deployment 的上线过程。
当你准备应用这些变更时，你可以重新恢复 Deployment 上线过程。
这样做使得你能够在暂停和恢复执行之间应用多个修补程序，而不会触发不必要的上线操作。

<!--
* For example, with a Deployment that was created:

  Get the Deployment details:
-->
* 例如，对于一个刚刚创建的 Deployment：

  获取该 Deployment 信息：

  ```shell
  kubectl get deploy
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  NAME      DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
  nginx     3         3         3            3           1m
  ```

  <!--
  Get the rollout status:
  -->
  获取上线状态：

  ```shell
  kubectl get rs
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  NAME               DESIRED   CURRENT   READY     AGE
  nginx-2142116321   3         3         3         1m
  ```

<!--
* Pause by running the following command:
-->
* 使用如下指令暂停上线：

  ```shell
  kubectl rollout pause deployment/nginx-deployment
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  deployment.apps/nginx-deployment paused
  ```

<!--
* Then update the image of the Deployment:
-->
* 接下来更新 Deployment 镜像：

  ```shell
  kubectl set image deployment/nginx-deployment nginx=nginx:1.16.1
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  deployment.apps/nginx-deployment image updated
  ```

<!--
* Notice that no new rollout started:
-->
* 注意没有新的上线被触发：

  ```shell
  kubectl rollout history deployment/nginx-deployment
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  deployments "nginx"
  REVISION  CHANGE-CAUSE
  1   <none>
  ```

<!--
* Get the rollout status to verify that the existing ReplicaSet has not changed:
-->
* 获取上线状态验证现有的 ReplicaSet 没有被更改：

  ```shell
  kubectl get rs
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  NAME               DESIRED   CURRENT   READY     AGE
  nginx-2142116321   3         3         3         2m
  ```

<!--
* You can make as many updates as you wish, for example, update the resources that will be used:
-->
* 你可以根据需要执行很多更新操作，例如，可以要使用的资源：

  ```shell
  kubectl set resources deployment/nginx-deployment -c=nginx --limits=cpu=200m,memory=512Mi
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  deployment.apps/nginx-deployment resource requirements updated
  ```

  <!--
  The initial state of the Deployment prior to pausing its rollout will continue its function, but new updates to
  the Deployment will not have any effect as long as the Deployment rollout is paused.
  -->
  暂停 Deployment 上线之前的初始状态将继续发挥作用，但新的更新在 Deployment
  上线被暂停期间不会产生任何效果。

<!--
* Eventually, resume the Deployment rollout and observe a new ReplicaSet coming up with all the new updates:
-->
* 最终，恢复 Deployment 上线并观察新的 ReplicaSet 的创建过程，其中包含了所应用的所有更新：

  ```shell
  kubectl rollout resume deployment/nginx-deployment
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于这样：

  ```
  deployment.apps/nginx-deployment resumed
  ```

<!--
* {{< glossary_tooltip text="Watch" term_id="watch" >}} the status of the rollout until it's done.
-->
* {{< glossary_tooltip text="监视" term_id="watch" >}}上线的状态，直到完成。

  ```shell
  kubectl get rs --watch
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  NAME               DESIRED   CURRENT   READY     AGE
  nginx-2142116321   2         2         2         2m
  nginx-3926361531   2         2         0         6s
  nginx-3926361531   2         2         1         18s
  nginx-2142116321   1         2         2         2m
  nginx-2142116321   1         2         2         2m
  nginx-3926361531   3         2         1         18s
  nginx-3926361531   3         2         1         18s
  nginx-2142116321   1         1         1         2m
  nginx-3926361531   3         3         1         18s
  nginx-3926361531   3         3         2         19s
  nginx-2142116321   0         1         1         2m
  nginx-2142116321   0         1         1         2m
  nginx-2142116321   0         0         0         2m
  nginx-3926361531   3         3         3         20s
  ```

<!--
* Get the status of the latest rollout:
-->
* 获取最近上线的状态：

  ```shell
  kubectl get rs
  ```

  <!--
  The output is similar to this:
  -->
  输出类似于：

  ```
  NAME               DESIRED   CURRENT   READY     AGE
  nginx-2142116321   0         0         0         2m
  nginx-3926361531   3         3         3         28s
  ```

{{< note >}}
<!--
You cannot rollback a paused Deployment until you resume it.
-->
你不可以回滚处于暂停状态的 Deployment，除非先恢复其执行状态。
{{< /note >}}

<!--
## Deployment status

A Deployment enters various states during its lifecycle. It can be [progressing](#progressing-deployment) while
rolling out a new ReplicaSet, it can be [complete](#complete-deployment), or it can [fail to progress](#failed-deployment).
-->
## Deployment 状态 {#deployment-status}

Deployment 的生命周期中会有许多状态。上线新的 ReplicaSet 期间可能处于
[Progressing（进行中）](#progressing-deployment)，可能是
[Complete（已完成）](#complete-deployment)，也可能是
[Failed（失败）](#failed-deployment)以至于无法继续进行。

<!--
### Progressing Deployment

Kubernetes marks a Deployment as _progressing_ when one of the following tasks is performed:
-->
### 进行中的 Deployment  {#progressing-deployment}

执行下面的任务期间，Kubernetes 标记 Deployment 为**进行中**（Progressing）：

<!--
* The Deployment creates a new ReplicaSet.
* The Deployment is scaling up its newest ReplicaSet.
* The Deployment is scaling down its older ReplicaSet(s).
* New Pods become ready or available (ready for at least [MinReadySeconds](#min-ready-seconds)).
-->
* Deployment 创建新的 ReplicaSet。
* Deployment 正在为其最新的 ReplicaSet 扩容。
* Deployment 正在为其旧有的 ReplicaSet 缩容。
* 新的 Pod 已经就绪或者可用（就绪至少持续了 [MinReadySeconds](#min-ready-seconds) 秒）。

<!--
When the rollout becomes “progressing”, the Deployment controller adds a condition with the following
attributes to the Deployment's `.status.conditions`:
-->
当上线过程进入 “Progressing” 状态时，Deployment 控制器会向 Deployment 的
`.status.conditions` 中添加包含下面属性的状况条目：

* `type: Progressing`
* `status: "True"`
* `reason: NewReplicaSetCreated` | `reason: FoundNewReplicaSet` | `reason: ReplicaSetUpdated`

<!--
You can monitor the progress for a Deployment by using `kubectl rollout status`.
-->
你可以使用 `kubectl rollout status` 监视 Deployment 的进度。

<!--
### Complete Deployment

Kubernetes marks a Deployment as _complete_ when it has the following characteristics:
-->
### 完成的 Deployment    {#complete-deployment}

当 Deployment 具有以下特征时，Kubernetes 将其标记为**完成（Complete）**：

<!--
* All of the replicas associated with the Deployment have been updated to the latest version you've specified, meaning any
updates you've requested have been completed.
* All of the replicas associated with the Deployment are available.
* No old replicas for the Deployment are running.
-->
* 与 Deployment 关联的所有副本都已更新到指定的最新版本，这意味着之前请求的所有更新都已完成。
* 与 Deployment 关联的所有副本都可用。
* 未运行 Deployment 的旧副本。

<!--
When the rollout becomes “complete”, the Deployment controller sets a condition with the following
attributes to the Deployment's `.status.conditions`:
-->
当上线过程进入 “Complete” 状态时，Deployment 控制器会向 Deployment 的
`.status.conditions` 中添加包含下面属性的状况条目：

* `type: Progressing`
* `status: "True"`
* `reason: NewReplicaSetAvailable`

<!--
This `Progressing` condition will retain a status value of `"True"` until a new rollout
is initiated. The condition holds even when availability of replicas changes (which
does instead affect the `Available` condition).
-->
这一 `Progressing` 状况的状态值会持续为 `"True"`，直至新的上线动作被触发。
即使副本的可用状态发生变化（进而影响 `Available` 状况），`Progressing` 状况的值也不会变化。

<!--
You can check if a Deployment has completed by using `kubectl rollout status`. If the rollout completed
successfully, `kubectl rollout status` returns a zero exit code.
-->
你可以使用 `kubectl rollout status` 检查 Deployment 是否已完成。
如果上线成功完成，`kubectl rollout status` 返回退出代码 0。

```shell
kubectl rollout status deployment/nginx-deployment
```

<!--
The output is similar to this:
-->
输出类似于：

```
Waiting for rollout to finish: 2 of 3 updated replicas are available...
deployment "nginx-deployment" successfully rolled out
```

<!--
and the exit status from `kubectl rollout` is 0 (success):
-->
从 `kubectl rollout` 命令获得的返回状态为 0（成功）：

```shell
echo $?
```

```
0
```

<!--
### Failed Deployment
-->
### 失败的 Deployment   {#failed-deployment}

<!--
Your Deployment may get stuck trying to deploy its newest ReplicaSet without ever completing. This can occur
due to some of the following factors:
-->
你的 Deployment 可能会在尝试部署其最新的 ReplicaSet 受挫，一直处于未完成状态。
造成此情况一些可能因素如下：

<!--
* Insufficient quota
* Readiness probe failures
* Image pull errors
* Insufficient permissions
* Limit ranges
* Application runtime misconfiguration
-->
* 配额（Quota）不足
* 就绪探测（Readiness Probe）失败
* 镜像拉取错误
* 权限不足
* 限制范围（Limit Ranges）问题
* 应用程序运行时的配置错误

<!--
One way you can detect this condition is to specify a deadline parameter in your Deployment spec:
([`.spec.progressDeadlineSeconds`](#progress-deadline-seconds)). `.spec.progressDeadlineSeconds` denotes the
number of seconds the Deployment controller waits before indicating (in the Deployment status) that the
Deployment progress has stalled.
-->
检测此状况的一种方法是在 Deployment 规约中指定截止时间参数：
（[`.spec.progressDeadlineSeconds`](#progress-deadline-seconds)）。
`.spec.progressDeadlineSeconds` 给出的是一个秒数值，Deployment 控制器在（通过 Deployment 状态）
标示 Deployment 进展停滞之前，需要等待所给的时长。

<!--
The following `kubectl` command sets the spec with `progressDeadlineSeconds` to make the controller report
lack of progress of a rollout for a Deployment after 10 minutes:
-->
以下 `kubectl` 命令设置规约中的 `progressDeadlineSeconds`，从而告知控制器在
10 分钟后报告 Deployment 的上线没有进展：

```shell
kubectl patch deployment/nginx-deployment -p '{"spec":{"progressDeadlineSeconds":600}}'
```

<!--
The output is similar to this:
-->
输出类似于：

```
deployment.apps/nginx-deployment patched
```

<!--
Once the deadline has been exceeded, the Deployment controller adds a DeploymentCondition with the following
attributes to the Deployment's `.status.conditions`:
-->
超过截止时间后，Deployment 控制器将添加具有以下属性的 Deployment 状况到
Deployment 的 `.status.conditions` 中：

* `type: Progressing`
* `status: "False"`
* `reason: ProgressDeadlineExceeded`

<!--
This condition can also fail early and is then set to status value of `"False"` due to reasons as `ReplicaSetCreateError`.
Also, the deadline is not taken into account anymore once the Deployment rollout completes.
-->
这一状况也可能会比较早地失败，因而其状态值被设置为 `"False"`，
其原因为 `ReplicaSetCreateError`。
一旦 Deployment 上线完成，就不再考虑其期限。

<!--
See the [Kubernetes API conventions](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#typical-status-properties) for more information on status conditions.
-->
参考
[Kubernetes API Conventions](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#typical-status-properties)
获取更多状态状况相关的信息。

{{< note >}}
<!--
Kubernetes takes no action on a stalled Deployment other than to report a status condition with
`reason: ProgressDeadlineExceeded`. Higher level orchestrators can take advantage of it and act accordingly, for
example, rollback the Deployment to its previous version.
-->
除了报告 `Reason=ProgressDeadlineExceeded` 状态之外，Kubernetes 对已停止的
Deployment 不执行任何操作。更高级别的编排器可以利用这一设计并相应地采取行动。
例如，将 Deployment 回滚到其以前的版本。
{{< /note >}}

{{< note >}}
<!--
If you pause a Deployment rollout, Kubernetes does not check progress against your specified deadline.
You can safely pause a Deployment rollout in the middle of a rollout and resume without triggering
the condition for exceeding the deadline.
-->
如果你暂停了某个 Deployment 上线，Kubernetes 不再根据指定的截止时间检查 Deployment 上线的进展。
你可以在上线过程中间安全地暂停 Deployment 再恢复其执行，这样做不会导致超出最后时限的问题。
{{< /note >}}

<!--
You may experience transient errors with your Deployments, either due to a low timeout that you have set or
due to any other kind of error that can be treated as transient. For example, let's suppose you have
insufficient quota. If you describe the Deployment you will notice the following section:
-->
Deployment 可能会出现瞬时性的错误，可能因为设置的超时时间过短，
也可能因为其他可认为是临时性的问题。例如，假定所遇到的问题是配额不足。
如果描述 Deployment，你将会注意到以下部分：

```shell
kubectl describe deployment nginx-deployment
```

<!--
The output is similar to this:
-->
输出类似于：

```
<...>
Conditions:
  Type            Status  Reason
  ----            ------  ------
  Available       True    MinimumReplicasAvailable
  Progressing     True    ReplicaSetUpdated
  ReplicaFailure  True    FailedCreate
<...>
```

<!--
If you run `kubectl get deployment nginx-deployment -o yaml`, the Deployment status is similar to this:
-->
如果运行 `kubectl get deployment nginx-deployment -o yaml`，
Deployment 状态输出将类似于这样：

```
status:
  availableReplicas: 2
  conditions:
  - lastTransitionTime: 2016-10-04T12:25:39Z
    lastUpdateTime: 2016-10-04T12:25:39Z
    message: Replica set "nginx-deployment-4262182780" is progressing.
    reason: ReplicaSetUpdated
    status: "True"
    type: Progressing
  - lastTransitionTime: 2016-10-04T12:25:42Z
    lastUpdateTime: 2016-10-04T12:25:42Z
    message: Deployment has minimum availability.
    reason: MinimumReplicasAvailable
    status: "True"
    type: Available
  - lastTransitionTime: 2016-10-04T12:25:39Z
    lastUpdateTime: 2016-10-04T12:25:39Z
    message: 'Error creating: pods "nginx-deployment-4262182780-" is forbidden: exceeded quota:
      object-counts, requested: pods=1, used: pods=3, limited: pods=2'
    reason: FailedCreate
    status: "True"
    type: ReplicaFailure
  observedGeneration: 3
  replicas: 2
  unavailableReplicas: 2
```

<!--
Eventually, once the Deployment progress deadline is exceeded, Kubernetes updates the status and the
reason for the Progressing condition:
-->
最终，一旦超过 Deployment 进度限期，Kubernetes 将更新状态和进度状况的原因：

```
Conditions:
  Type            Status  Reason
  ----            ------  ------
  Available       True    MinimumReplicasAvailable
  Progressing     False   ProgressDeadlineExceeded
  ReplicaFailure  True    FailedCreate
```

<!--
You can address an issue of insufficient quota by scaling down your Deployment, by scaling down other
controllers you may be running, or by increasing quota in your namespace. If you satisfy the quota
conditions and the Deployment controller then completes the Deployment rollout, you'll see the
Deployment's status update with a successful condition (`status: "True"` and `reason: NewReplicaSetAvailable`).
-->
可以通过缩容 Deployment 或者缩容其他运行状态的控制器，或者直接在命名空间中增加配额
来解决配额不足的问题。如果配额条件满足，Deployment 控制器完成了 Deployment 上线操作，
Deployment 状态会更新为成功状况（`status: "True"` 和 `reason: NewReplicaSetAvailable`）。

```
Conditions:
  Type          Status  Reason
  ----          ------  ------
  Available     True    MinimumReplicasAvailable
  Progressing   True    NewReplicaSetAvailable
```

<!--
`type: Available` with `status: "True"` means that your Deployment has minimum availability. Minimum availability is dictated
by the parameters specified in the deployment strategy. `type: Progressing` with `status: "True"` means that your Deployment
is either in the middle of a rollout and it is progressing or that it has successfully completed its progress and the minimum
required new replicas are available (see the Reason of the condition for the particulars - in our case
`reason: NewReplicaSetAvailable` means that the Deployment is complete).
-->
`type: Available` 加上 `status: True` 意味着 Deployment 具有最低可用性。
最低可用性由 Deployment 策略中的参数指定。
`type: Progressing` 加上 `status: True` 表示 Deployment 处于上线过程中，并且正在运行，
或者已成功完成进度，最小所需新副本处于可用。
请参阅对应状况的 Reason 了解相关细节。
在我们的案例中 `reason: NewReplicaSetAvailable` 表示 Deployment 已完成。

<!--
You can check if a Deployment has failed to progress by using `kubectl rollout status`. `kubectl rollout status`
returns a non-zero exit code if the Deployment has exceeded the progression deadline.
-->
你可以使用 `kubectl rollout status` 检查 Deployment 是否未能取得进展。
如果 Deployment 已超过进度限期，`kubectl rollout status` 返回非零退出代码。

```shell
kubectl rollout status deployment/nginx-deployment
```

<!--
The output is similar to this:
-->
输出类似于：

```
Waiting for rollout to finish: 2 out of 3 new replicas have been updated...
error: deployment "nginx" exceeded its progress deadline
```
<!--
and the exit status from `kubectl rollout` is 1 (indicating an error):
-->
`kubectl rollout` 命令的退出状态为 1（表明发生了错误）：

```shell
echo $?
```

```
1
```

<!--
### Operating on a failed deployment

All actions that apply to a complete Deployment also apply to a failed Deployment. You can scale it up/down, roll back
to a previous revision, or even pause it if you need to apply multiple tweaks in the Deployment Pod template.
-->
### 对失败 Deployment 的操作   {#operating-on-a-failed-deployment}

可应用于已完成的 Deployment 的所有操作也适用于失败的 Deployment。
你可以对其执行扩缩容、回滚到以前的修订版本等操作，或者在需要对 Deployment 的
Pod 模板应用多项调整时，将 Deployment 暂停。

<!--
## Clean up Policy

You can set `.spec.revisionHistoryLimit` field in a Deployment to specify how many old ReplicaSets for
this Deployment you want to retain. The rest will be garbage-collected in the background. By default,
it is 10.
-->
## 清理策略   {#clean-up-policy}

你可以在 Deployment 中设置 `.spec.revisionHistoryLimit` 字段以指定保留此
Deployment 的多少个旧有 ReplicaSet。其余的 ReplicaSet 将在后台被垃圾回收。
默认情况下，此值为 10。

{{< note >}}
<!--
Explicitly setting this field to 0, will result in cleaning up all the history of your Deployment
thus that Deployment will not be able to roll back.
-->
显式将此字段设置为 0 将导致 Deployment 的所有历史记录被清空，因此
Deployment 将无法回滚。
{{< /note >}}

<!--
The cleanup only starts **after** a Deployment reaches a
[complete state](/docs/concepts/workloads/controllers/deployment/#complete-deployment).
If you set `.spec.revisionHistoryLimit` to 0, any rollout nonetheless triggers creation of a new
ReplicaSet before Kubernetes removes the old one.
-->
清理仅在 Deployment
达到[完整状态](/zh-cn/docs/concepts/workloads/controllers/deployment/#complete-deployment)**之后**才会开始。
如果你将 `.spec.revisionHistoryLimit` 设置为 0，任何上线更新都会触发创建一个新的 ReplicaSet，
然后 Kubernetes 才会移除旧的 ReplicaSet。

<!--
Even with a non-zero revision history limit, you can have more ReplicaSets than the limit
you configure. For example, if pods are crash looping, and there are multiple rolling updates
events triggered over time, you might end up with more ReplicaSets than the
`.spec.revisionHistoryLimit` because the Deployment never reaches a complete state.
-->
即使使用非零的修订历史限制，你可以使用的 ReplicaSet 的数量仍可能超过你配置的限制值。
例如，如果 Pod 反复崩溃，并且在一段时间内触发了多个滚动更新事件，
你可能会由于 Deployment 从未达到完整状态而导致 ReplicaSet 数量超过 `.spec.revisionHistoryLimit`。

<!--
## Canary deployments

If you want to roll out releases to a subset of users or servers using the Deployment, you
can create multiple Deployments, one for each release, following the canary pattern described in
[managing resources](/docs/concepts/workloads/management/#canary-deployments).
-->
## 金丝雀部署 {#canary-deployment}

如果要使用 Deployment 向用户子集或服务器子集上线版本，
则可以遵循[资源管理](/zh-cn/docs/concepts/workloads/management/#canary-deployments)所描述的金丝雀模式，
创建多个 Deployment，每个版本一个。

<!--
To learn what's involved, follow the [Deploy a Release Using a Canary Deployment](/docs/tutorials/stateless-application/canary-deployment/) tutorial.
-->
要了解具体内容，请阅读[使用金丝雀部署发布版本](/zh-cn/docs/tutorials/stateless-application/canary-deployment/)教程。

<!--
## Automatic PodGroup management
-->
## PodGroup 自动管理

{{< feature-state feature_gate_name="WorkloadWithDeployment" >}}

<!--
When the
[`WorkloadWithDeployment`](/docs/reference/command-line-tools-reference/feature-gates/)
feature gate is enabled, the Deployment controller compiles a Deployment's
`.spec.scheduling` configuration into a
[Workload](/docs/concepts/workloads/workload-api/).
The ReplicaSet controller creates a
[PodGroup](/docs/concepts/workloads/podgroup-api/) for each active ReplicaSet
revision before creating its Pods. This supports explicit scheduling intent
such as [gang scheduling](/docs/concepts/scheduling-eviction/gang-scheduling/),
topology co-location, and disruption behavior.

This feature requires the `WorkloadWithDeployment` and `GenericWorkload`
feature gates and the `scheduling.k8s.io/v1beta1`
{{< glossary_tooltip text="API group" term_id="api-group" >}} to be enabled.
Topology co-location additionally requires the
`TopologyAwareWorkloadScheduling` feature gate, and shared resource claims
require the `DRAWorkloadResourceClaims` feature gate.

When `.spec.scheduling` is omitted, the controllers do not create Workload or
PodGroup objects, and the Deployment uses standard pod-by-pod scheduling.
-->
当启用 [`WorkloadWithDeployment`](/zh-cn/docs/reference/command-line-tools-reference/feature-gates/)
特性门控时，Deployment 控制器会把 Deployment 的 `.spec.scheduling` 配置编译成
[Workload](/zh-cn/docs/concepts/workloads/workload-api/)。ReplicaSet 控制器会在创建其 Pod
之前，为每个活跃的 ReplicaSet 修订版本创建一个 [PodGroup](/zh-cn/docs/concepts/workloads/podgroup-api/)。
这样便支持显式的调度意图，例如 [Gang 调度](/zh-cn/docs/concepts/scheduling-eviction/gang-scheduling/)、拓扑共置以及干扰行为。

此特性要求启用 `WorkloadWithDeployment` 和 `GenericWorkload` 特性门控，
以及 `scheduling.k8s.io/v1beta1` {{< glossary_tooltip text="API 组" term_id="api-group" >}} 。
拓扑共置还需启用 `TopologyAwareWorkloadScheduling` 特性门控，共享资源申领则需要
`DRAWorkloadResourceClaims` 特性门控。

当省略 `.spec.scheduling` 时，控制器不会创建 Workload 或 PodGroup 对象，Deployment
将采用标准的逐 Pod 调度方式。

<!--
### Scheduling configuration

The `.spec.scheduling` field accepts the following fields:

- `schedulingPolicy`: when specified, exactly one of `basic` or `gang` must be
  set. When omitted within a configured `.spec.scheduling`, the policy defaults
  to basic. With gang scheduling, `minCount` specifies the minimum number of Pods
  that must be schedulable together. For a positive replica count, an omitted
  `gang.minCount` defaults to the Deployment's `.spec.replicas`. See
  [PodGroup scheduling policies](/docs/concepts/workloads/workload-api/policies/).
- `schedulingConstraints`:
  [topology](/docs/concepts/workloads/workload-api/topology-aware-scheduling/)
  co-location constraints for the Deployment's Pods.
- `disruptionMode`: whether scheduler preemption disrupts Pods individually
  (`single`) or as a group (`all`). See
  [disruption and priority](/docs/concepts/workloads/workload-api/disruption-and-priority/).
- `resourceClaims`: dynamic resource claims shared across the Pods in each
  PodGroup.
-->
### 调度配置

`.spec.scheduling` 字段接受以下字段：

- `schedulingPolicy`：指定后，必须且只能设置 `basic` 或 `gang` 之一。
  在已配置的 `.spec.scheduling` 中省略该字段时，策略默认为 basic。
  使用 Gang 调度时，`minCount` 指定必须能够一起被调度的 Pod 的最小数量。对于正数副本数，省略
  `gang.minCount` 时默认取 Deployment 的 `.spec.replicas`。参见
  [PodGroup 调度策略](/zh-cn/docs/concepts/workloads/workload-api/policies/)。
- `schedulingConstraints`：针对 Deployment 的 Pod
  的[拓扑](/zh-cn/docs/concepts/workloads/workload-api/topology-aware-scheduling/)共置约束。
- `disruptionMode`：调度器抢占时是逐个中断 Pod（`single`），还是以组为单位中断（`all`）。
  参见[干扰与优先级](/zh-cn/docs/concepts/workloads/workload-api/disruption-and-priority/)。
- `resourceClaims`：在每个 PodGroup 内的各 Pod 之间共享的动态资源申领。

<!--
All `.spec.scheduling` fields are immutable after the Deployment is created,
except for `schedulingPolicy.gang.minCount`, which can be set, updated, or unset
to change the gang size. The `.spec.scheduling` field cannot be added or removed
after creation.
-->
Deployment 创建后，`.spec.scheduling` 下的所有字段均不可变，唯独
`schedulingPolicy.gang.minCount` 可以设置、更新或取消设置，以改变组大小。
`.spec.scheduling` 字段在创建后不能新增，也不能删除。

<!--
### Gang scheduling example {#example-gang-scheduling}

The following Deployment requests gang scheduling for its 3 Pods, co-located
within a single zone, and disrupted together:
-->
### Gang 调度示例 {#example-gang-scheduling}

下面的 Deployment 请求对其 3 个 Pod 进行 Gang 调度，要求它们共置于同一个可用区内，并作为一个整体被中断：

{{% code_sample file="controllers/deployment-gang-scheduling.yaml" %}}

<!--
For the Alpha release, gang-scheduled Deployments require the Recreate deployment
strategy. The API server rejects the RollingUpdate strategy for Deployments that
use gang scheduling.

When the Deployment and ReplicaSet controllers process this Deployment, they:

1. Create a [Workload](/docs/concepts/workloads/workload-api/) object in the same
   namespace, containing a `podGroupTemplate` compiled from `.spec.scheduling`
   (here, a [gang policy](/docs/concepts/workloads/workload-api/policies/) with
   `minCount: 3`).
1. Create a ReplicaSet for the Deployment revision.
1. Create a PodGroup object from that template. The PodGroup is the runtime
   scheduling unit and carries an inline copy of the policy.
1. Create Pods with `.spec.schedulingGroup.podGroupName` set to the PodGroup's
   name, linking each Pod to its scheduling group.
-->
在 Alpha 版本中，使用 Gang 调度的 Deployment 需要采用 Recreate 部署策略。
对于使用 Gang 调度的 Deployment，API 服务器会拒绝 RollingUpdate 策略。

当 Deployment 和 ReplicaSet 控制器处理该 Deployment 时，它们会：

1. 在同一命名空间中创建一个 [Workload](/zh-cn/docs/concepts/workloads/workload-api/)
   对象，其中包含由 `.spec.scheduling` 编译而来的 `podGroupTemplate`（此处为一个带
   `minCount: 3` 的[成组策略](/zh-cn/docs/concepts/workloads/workload-api/policies/)）。
1. 为该 Deployment 修订版本创建一个 ReplicaSet。
1. 根据该模板创建一个 PodGroup 对象。PodGroup 是运行时的调度单元，并携带该策略的内联副本。
1. 创建 Pod，其中 `.spec.schedulingGroup.podGroupName` 被设置为该 PodGroup 的名称，
   将每个 Pod 与其调度组关联起来。

<!--
The Workload is owned by the Deployment and retained across rollouts. Each
PodGroup is owned by its ReplicaSet and references the Workload through
`spec.workloadRef`. Each ReplicaSet revision has an independent scheduling context.
Deleting the Deployment removes its Workload, ReplicaSets, PodGroups, and Pods
through garbage collection.
-->
Workload 由该 Deployment 拥有，并在多次上线过程中保留。每个 PodGroup
由其对应的 ReplicaSet 拥有，并通过 `spec.workloadRef` 引用该 Workload。
每个 ReplicaSet 修订版本都拥有独立的调度上下文。删除该 Deployment 时，
会通过垃圾回收移除其 Workload、ReplicaSet、PodGroup 和 Pod。

<!--
### Default scheduling example {#example-default-scheduling}

A Deployment that omits `.spec.scheduling` uses standard pod-by-pod scheduling:
the Deployment creates a ReplicaSet defining all the expected Pods, the
ReplicaSet creates Pods, and the scheduler only considers one new Pod at a time
when deciding where it should run. No Workload or PodGroup objects are created.

The following Deployment uses this default behavior:
-->
### 默认调度示例 {#example-default-scheduling}

省略 `.spec.scheduling` 的 Deployment 使用标准的逐 Pod 调度方式：Deployment
创建一个 ReplicaSet 来定义所有预期的 Pod，ReplicaSet 再创建 Pod，
而调度器在决定 Pod 的运行位置时每次只考虑一个新 Pod。此过程中不会创建任何 Workload 或 PodGroup 对象。

下面的 Deployment 即采用这种默认行为：


<!--
# .spec.scheduling omitted → no Workload or PodGroup objects are created.
-->
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-server
spec:
  replicas: 3
  # 省略 `.spec.scheduling` → 不会创建 Workload 或 PodGroup 对象。
  selector:
    matchLabels:
      app.kubernetes.io/name: web-server
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web-server
    spec:
      containers:
      - name: server
        image: server-image:v1
```

<!--
Setting `.spec.scheduling: {}` instead defaults to the basic scheduling policy.
In this case, the controllers create Workload and PodGroup objects, but do not
enforce a gang minimum count.
-->
改为设置 `.spec.scheduling: {}` 时，默认使用 basic 调度策略。
在这种情况下，控制器会创建 Workload 和 PodGroup 对象，但不会强制执行组最小数量。

<!--
### Limitations for Alpha release {#workload-integration-limitations}

- Each active ReplicaSet maps to exactly one PodGroup. A `gang.minCount` lower
  than `.spec.replicas` does not split the replicas into multiple independently
  scheduled PodGroups.
- Gang scheduling requires the Recreate deployment strategy. RollingUpdate with
  gang scheduling is rejected.
- Only `schedulingPolicy.gang.minCount` is mutable. All other `.spec.scheduling`
  fields are immutable after creation.
- Controller-managed scheduling does not support externally managed Workload or
  PodGroup objects. Setting `.spec.scheduling` together with
  `.spec.template.spec.schedulingGroup` is rejected.
- Topology binding is fixed for the lifetime of a PodGroup. Replacement Pods can
  remain Pending if the selected topology domain lacks capacity, even when
  capacity is available in another domain.
-->
### Alpha 版本的限制 {#workload-integration-limitations}

- 每个活跃的 ReplicaSet 恰好对应一个 PodGroup。`gang.minCount` 小于 `.spec.replicas`
  时，并不会将副本拆分为多个独立调度的 PodGroup。
- Gang 调度要求采用 Recreate 部署策略。Gang 调度搭配 RollingUpdate 会被拒绝。
- 仅 `schedulingPolicy.gang.minCount` 可变。创建后，`.spec.scheduling` 下的其他所有字段均不可变。
- 控制器管理的调度不支持外部管理的 Workload 或 PodGroup 对象。同时设置 `.spec.scheduling`
  和 `.spec.template.spec.schedulingGroup` 会被拒绝。
- 拓扑绑定在 PodGroup 的整个生命周期内固定。如果所选拓扑域容量不足，替换用的 Pod 可能一直保持
  Pending 状态，即使其他拓扑域尚有可用容量。
<!--
- `disruptionMode` only affects scheduler preemption, not voluntary evictions
  through the eviction API. PodDisruptionBudgets are enforced independently
  during voluntary evictions and do not block Recreate rollouts or
  controller-driven scaling.
- Shared resource claims require the `DRAWorkloadResourceClaims` feature gate.
  When this gate is disabled, `.spec.scheduling.resourceClaims` is retained on
  the Deployment but stripped from the PodGroup by the API server.
- Disabling `WorkloadWithDeployment` while scheduling-enabled Deployments have
  running Pods can result in a mixture of Pods with and without scheduling-group
  references. After the gate is re-enabled, recovery can require recreating the
  inconsistent Pods or their ReplicaSet.
-->
- `disruptionMode` 只影响调度器抢占，不影响通过驱逐 API 发起的主动驱逐。在主动驱逐期间，
  PodDisruptionBudget 会独立生效，且不会阻止 Recreate 上线或由控制器触发的扩缩。
- 共享资源申领需要启用 `DRAWorkloadResourceClaims` 特性门控。该门控被禁用时，
  `.spec.scheduling.resourceClaims` 会保留在 Deployment 上，但被 API 服务器从 PodGroup 中剥离。
- 在启用调度的 Deployment 仍有 Pod 正在运行时禁用 `WorkloadWithDeployment`，可能导致部分
  Pod 带有调度组引用、另一部分不带有。重新启用该门控后，恢复可能需要重建状态不一致的 Pod 或其 ReplicaSet。

<!--
## Writing a Deployment Spec

As with all other Kubernetes configs, a Deployment needs `.apiVersion`, `.kind`, and `.metadata` fields.
For general information about working with config files, see
[deploying applications](/docs/tasks/run-application/run-stateless-application-deployment/),
configuring containers, and [using kubectl to manage resources](/docs/concepts/overview/working-with-objects/object-management/) documents.
-->
## 编写 Deployment 规约       {#writing-a-deployment-spec}

同其他 Kubernetes 配置一样，Deployment 需要 `.apiVersion`，`.kind` 和 `.metadata` 字段。
有关配置文件的其他信息，请参考[部署 Deployment](/zh-cn/docs/tasks/run-application/run-stateless-application-deployment/)、
配置容器和[使用 kubectl 管理资源](/zh-cn/docs/concepts/overview/working-with-objects/object-management/)等相关文档。

<!--
When the control plane creates new Pods for a Deployment, the `.metadata.name` of the
Deployment is part of the basis for naming those Pods. The name of a Deployment must be a valid
[DNS subdomain](/docs/concepts/overview/working-with-objects/names#dns-subdomain-names)
value, but this can produce unexpected results for the Pod hostnames. For best compatibility,
the name should follow the more restrictive rules for a
[DNS label](/docs/concepts/overview/working-with-objects/names#dns-label-names).

A Deployment also needs a [`.spec` section](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#spec-and-status).
-->
当控制面为 Deployment 创建新的 Pod 时，Deployment 的 `.metadata.name` 是命名这些 Pod 的部分基础。
Deployment 的名称必须是一个合法的
[DNS 子域](/zh-cn/docs/concepts/overview/working-with-objects/names/#dns-subdomain-names)值，
但这会对 Pod 的主机名产生意外的结果。为获得最佳兼容性，名称应遵循更严格的
[DNS 标签](/zh-cn/docs/concepts/overview/working-with-objects/names#dns-label-names)规则。

Deployment 还需要
[`.spec` 部分](https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#spec-and-status)。

<!--
### Pod Template

The `.spec.template` and `.spec.selector` are the only required fields of the `.spec`.
-->
### Pod 模板     {#pod-template}

`.spec` 中只有 `.spec.template` 和 `.spec.selector` 是必需的字段。

<!--
The `.spec.template` is a [Pod template](/docs/concepts/workloads/pods/#pod-templates). It has exactly the same schema as a {{< glossary_tooltip text="Pod" term_id="pod" >}}, except it is nested and does not have an `apiVersion` or `kind`.
-->
`.spec.template` 是一个 [Pod 模板](/zh-cn/docs/concepts/workloads/pods/#pod-templates)。
它和 {{< glossary_tooltip text="Pod" term_id="pod" >}} 的语法规则完全相同。
只是这里它是嵌套的，因此不需要 `apiVersion` 或 `kind`。

<!--
In addition to required fields for a Pod, a Pod template in a Deployment must specify appropriate
labels and an appropriate restart policy. For labels, make sure not to overlap with other controllers. See [selector](#selector).
-->
除了 Pod 的必填字段外，Deployment 中的 Pod 模板必须指定适当的标签和适当的重新启动策略。
对于标签，请确保不要与其他控制器重叠。请参考[选择算符](#selector)。

<!--
Only a [`.spec.template.spec.restartPolicy`](/docs/concepts/workloads/pods/pod-lifecycle/#restart-policy) equal to `Always` is
allowed, which is the default if not specified.
-->
只有 [`.spec.template.spec.restartPolicy`](/zh-cn/docs/concepts/workloads/pods/pod-lifecycle/#restart-policy)
等于 `Always` 才是被允许的，这也是在没有指定时的默认设置。

<!--
### Replicas

`.spec.replicas` is an optional field that specifies the number of desired Pods. It defaults to 1.
-->
### 副本   {#replicas}

`.spec.replicas` 是指定所需 Pod 的可选字段。它的默认值是 1。

<!--
Should you manually scale a Deployment, example via `kubectl scale deployment
deployment --replicas=X`, and then you update that Deployment based on a manifest
(for example: by running `kubectl apply -f deployment.yaml`),
then applying that manifest overwrites the manual scaling that you previously did.
-->
如果你对某个 Deployment 执行了手动扩缩操作（例如，通过
`kubectl scale deployment deployment --replicas=X`），
之后基于清单对 Deployment 执行了更新操作（例如通过运行
`kubectl apply -f deployment.yaml`），那么通过应用清单而完成的更新会覆盖之前手动扩缩所作的变更。

<!--
If a [HorizontalPodAutoscaler](/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) (or any
similar API for horizontal scaling) is managing scaling for a Deployment, don't set `.spec.replicas`.
-->
如果一个 [HorizontalPodAutoscaler](/zh-cn/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
（或者其他执行水平扩缩操作的类似 API）在管理 Deployment 的扩缩，
则不要设置 `.spec.replicas`。

<!--
Instead, allow the Kubernetes
{{< glossary_tooltip text="control plane" term_id="control-plane" >}} to manage the
`.spec.replicas` field automatically.
-->
恰恰相反，应该允许 Kubernetes
{{< glossary_tooltip text="控制面" term_id="control-plane" >}}来自动管理
`.spec.replicas` 字段。

<!--
### Selector

`.spec.selector` is a required field that specifies a [label selector](/docs/concepts/overview/working-with-objects/labels/)
for the Pods targeted by this Deployment.

`.spec.selector` must match `.spec.template.metadata.labels`, or it will be rejected by the API.
-->
### 选择算符   {#selector}

`.spec.selector` 是指定本 Deployment 的 Pod
[标签选择算符](/zh-cn/docs/concepts/overview/working-with-objects/labels/)的必需字段。

`.spec.selector` 必须匹配 `.spec.template.metadata.labels`，否则请求会被 API 拒绝。

<!--
In API version `apps/v1`, `.spec.selector` and `.metadata.labels` do not default to `.spec.template.metadata.labels` if not set. So they must be set explicitly. Also note that `.spec.selector` is immutable after creation of the Deployment in `apps/v1`.
-->
在 API `apps/v1`版本中，`.spec.selector` 和 `.metadata.labels` 如果没有设置的话，
不会被默认设置为 `.spec.template.metadata.labels`，所以需要明确进行设置。
同时在 `apps/v1`版本中，Deployment 创建后 `.spec.selector` 是不可变的。

<!--
A Deployment may terminate Pods whose labels match the selector if their template is different
from `.spec.template` or if the total number of such Pods exceeds `.spec.replicas`. It brings up new
Pods with `.spec.template` if the number of Pods is less than the desired number.
-->
当 Pod 的标签和选择算符匹配，但其模板和 `.spec.template` 不同时，或者此类 Pod
的总数超过 `.spec.replicas` 的设置时，Deployment 会终结之。
如果 Pod 总数未达到期望值，Deployment 会基于 `.spec.template` 创建新的 Pod。

{{< note >}}
<!--
You should not create other Pods whose labels match this selector, either directly, by creating
another Deployment, or by creating another controller such as a ReplicaSet or a ReplicationController. If you
do so, the first Deployment thinks that it created these other Pods. Kubernetes does not stop you from doing this.
-->
你不应直接创建与此选择算符匹配的 Pod，也不应通过创建另一个 Deployment 或者类似于
ReplicaSet 或 ReplicationController 这类控制器来创建标签与此选择算符匹配的 Pod。
如果这样做，第一个 Deployment 会认为它创建了这些 Pod。
Kubernetes 不会阻止你这么做。
{{< /note >}}

<!--
If you have multiple controllers that have overlapping selectors, the controllers will fight with each
other and won't behave correctly.
-->
如果有多个控制器的选择算符发生重叠，则控制器之间会因冲突而无法正常工作。

<!--
### Strategy

`.spec.strategy` specifies the strategy used to replace old Pods by new ones.
`.spec.strategy.type` can be "Recreate" or "RollingUpdate". "RollingUpdate" is
the default value.
-->
### 策略   {#strategy}

`.spec.strategy` 策略指定用于用新 Pod 替换旧 Pod 的策略。
`.spec.strategy.type` 可以是 `Recreate` 或 `RollingUpdate`。`RollingUpdate` 是默认值。

<!--
#### Recreate Deployment

All existing Pods are killed before new ones are created when `.spec.strategy.type==Recreate`.
-->
#### 重新创建 Deployment   {#recreate-deployment}

如果 `.spec.strategy.type==Recreate`，在创建新 Pod 之前，所有现有的 Pod 会被杀死。

{{< note >}}
<!--
This will only guarantee Pod termination previous to creation for upgrades. If you upgrade a Deployment, all Pods
of the old revision will be terminated immediately. Successful removal is awaited before any Pod of the new
revision is created. If you manually delete a Pod, the lifecycle is controlled by the ReplicaSet and the
replacement will be created immediately (even if the old Pod is still in a Terminating state). If you need an
"at most" guarantee for your Pods, you should consider using a
[StatefulSet](/docs/concepts/workloads/controllers/statefulset/).
-->
这只会确保为了升级而创建新 Pod 之前其他 Pod 都已终止。如果你升级一个 Deployment，
所有旧版本的 Pod 都会立即被终止。控制器等待这些 Pod 被成功移除之后，
才会创建新版本的 Pod。如果你手动删除一个 Pod，其生命周期是由 ReplicaSet 来控制的，
后者会立即创建一个替换 Pod（即使旧的 Pod 仍然处于 Terminating 状态）。
如果你需要一种“最多 n 个”的 Pod 个数保证，你需要考虑使用
[StatefulSet](/zh-cn/docs/concepts/workloads/controllers/statefulset/)。
{{< /note >}}

<!--
#### Rolling Update Deployment

The Deployment updates Pods in a rolling update
fashion (gradually scale down the old ReplicaSets and scale up the new one) when `.spec.strategy.type==RollingUpdate`. You can specify `maxUnavailable` and `maxSurge` to control
the rolling update process.
-->
#### 滚动更新 Deployment   {#rolling-update-deployment}

Deployment 会在 `.spec.strategy.type==RollingUpdate`时，
采取滚动更新的方式（逐步缩减旧的 ReplicaSet，并扩容新的 ReplicaSet）更新 Pod。
你可以指定 `maxUnavailable` 和 `maxSurge`来控制滚动更新过程。

<!--
##### Max Unavailable
-->
##### 最大不可用   {#max-unavailable}

<!--
`.spec.strategy.rollingUpdate.maxUnavailable` is an optional field that specifies the maximum number
of Pods that can be unavailable during the update process. The value can be an absolute number (for example, 5)
or a percentage of desired Pods (for example, 10%). The absolute number is calculated from percentage by
rounding down. The value cannot be 0 if `.spec.strategy.rollingUpdate.maxSurge` is 0. The default value is 25%.
-->
`.spec.strategy.rollingUpdate.maxUnavailable` 是一个可选字段，
用来指定更新过程中不可用的 Pod 的个数上限。该值可以是绝对数字（例如，5），也可以是所需
Pod 的百分比（例如，10%）。百分比值会转换成绝对数并去除小数部分。
如果 `.spec.strategy.rollingUpdate.maxSurge` 为 0，则此值不能为 0。
默认值为 25%。

<!--
For example, when this value is set to 30%, the old ReplicaSet can be scaled down to 70% of desired
Pods immediately when the rolling update starts. Once new Pods are ready, old ReplicaSet can be scaled
down further, followed by scaling up the new ReplicaSet, ensuring that the total number of Pods available
at all times during the update is at least 70% of the desired Pods.
-->
例如，当此值设置为 30% 时，滚动更新开始时会立即将旧 ReplicaSet 缩容到期望 Pod 个数的 70%。
新 Pod 准备就绪后，可以继续缩容旧有的 ReplicaSet，然后对新的 ReplicaSet 扩容，
确保在更新期间可用的 Pod 总数在任何时候都至少为所需的 Pod 个数的 70%。

<!--
##### Max Surge

`.spec.strategy.rollingUpdate.maxSurge` is an optional field that specifies the maximum number of Pods
that can be created over the desired number of Pods. The value can be an absolute number (for example, 5) or a
percentage of desired Pods (for example, 10%). The value cannot be 0 if `maxUnavailable` is 0. The absolute number
is calculated from the percentage by rounding up. The default value is 25%.
-->
##### 最大峰值   {#max-surge}

`.spec.strategy.rollingUpdate.maxSurge` 是一个可选字段，用来指定可以创建的超出期望
Pod 个数的 Pod 数量。此值可以是绝对数（例如，5）或所需 Pod 的百分比（例如，10%）。
如果 `MaxUnavailable` 为 0，则此值不能为 0。百分比值会通过向上取整转换为绝对数。
此字段的默认值为 25%。

<!--
For example, when this value is set to 30%, the new ReplicaSet can be scaled up immediately when the
rolling update starts, such that the total number of old and new Pods does not exceed 130% of desired
Pods. Once old Pods have been killed, the new ReplicaSet can be scaled up further, ensuring that the
total number of Pods running at any time during the update is at most 130% of desired Pods.

Here are some Rolling Update Deployment examples that use the `maxUnavailable` and `maxSurge`:
-->
例如，当此值为 30% 时，启动滚动更新后，会立即对新的 ReplicaSet 扩容，同时保证新旧 Pod
的总数不超过所需 Pod 总数的 130%。一旦旧 Pod 被杀死，新的 ReplicaSet 可以进一步扩容，
同时确保更新期间的任何时候运行中的 Pod 总数最多为所需 Pod 总数的 130%。

以下是一些使用 `maxUnavailable` 和 `maxSurge` 的滚动更新 Deployment 的示例：

{{< tabs name="tab_with_md" >}}
{{% tab name="最大不可用" %}}

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
```

{{% /tab %}}
{{% tab name="最大峰值" %}}

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
```

{{% /tab %}}
{{% tab name="两项混合" %}}

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
```

{{% /tab %}}
{{< /tabs >}}

<!--
### Progress Deadline Seconds

`.spec.progressDeadlineSeconds` is an optional field that specifies the number of seconds you want
to wait for your Deployment to progress before the system reports back that the Deployment has
[failed progressing](#failed-deployment) - surfaced as a condition with `type: Progressing`, `status: "False"`.
and `reason: ProgressDeadlineExceeded` in the status of the resource. The Deployment controller will keep
retrying the Deployment.
-->
### 进度期限秒数    {#progress-deadline-seconds}

`.spec.progressDeadlineSeconds` 是一个可选字段，用于指定系统在报告 Deployment
[进展失败](#failed-deployment)之前等待 Deployment 取得进展的秒数。
这类报告会在资源状态中体现为 `type: Progressing`、`status: False`、
`reason: ProgressDeadlineExceeded`。Deployment 控制器将在默认 600 毫秒内持续重试 Deployment。

<!--
If specified, this field needs to be greater than `.spec.minReadySeconds`.
-->
如果指定，则此字段值需要大于 `.spec.minReadySeconds` 取值。

<!--
### Min Ready Seconds

`.spec.minReadySeconds` is an optional field that specifies the minimum number of seconds for which a newly
created Pod should be ready without any of its containers crashing, for it to be considered available.
This defaults to 0 (the Pod will be considered available as soon as it is ready). To learn more about when
a Pod is considered ready, see [Container Probes](/docs/concepts/workloads/pods/pod-lifecycle/#container-probes).
-->
### 最短就绪时间    {#min-ready-seconds}

`.spec.minReadySeconds` 是一个可选字段，用于指定新创建的 Pod
在没有任意容器崩溃情况下的最小就绪时间，
只有超出这个时间 Pod 才被视为可用。默认值为 0（Pod 在准备就绪后立即将被视为可用）。
要了解何时 Pod 被视为就绪，
可参考[容器探针](/zh-cn/docs/concepts/workloads/pods/pod-lifecycle/#container-probes)。

<!--
### Terminating Pods

{{< feature-state feature_gate_name="DeploymentReplicaSetTerminatingReplicas" >}}

You can enable this feature by setting the `DeploymentReplicaSetTerminatingReplicas`
[feature gate](/docs/reference/command-line-tools-reference/feature-gates/)
on the [API server](/docs/reference/command-line-tools-reference/kube-apiserver/)
and on the [kube-controller-manager](/docs/reference/command-line-tools-reference/kube-controller-manager/)
Pods that become terminating due to deletion or scale down may take a long time to terminate, and may consume
additional resources during that period. As a result, the total number of all pods can temporarily exceed
`.spec.replicas`. Terminating pods can be tracked using the `.status.terminatingReplicas` field of the Deployment.
-->
### 终止 Pod  {#terminating-pods}

{{< feature-state feature_gate_name="DeploymentReplicaSetTerminatingReplicas" >}}

你可以通过在 [API 服务器](/zh-cn/docs/reference/command-line-tools-reference/kube-apiserver/)
和 [kube-controller-manager](/zh-cn/docs/reference/command-line-tools-reference/kube-controller-manager/)
上启用 `DeploymentReplicaSetTerminatingReplicas`
[特性门控](/zh-cn/docs/reference/command-line-tools-reference/feature-gates/)来开启此功能。

由于删除或缩减副本导致的终止中的 Pod 可能需要较长时间才能完成终止，且在此期间可能会消耗额外资源。
因此，所有 Pod 的总数可能会暂时超过 `.spec.replicas` 指定的数量。
可以通过 Deployment 的 `.status.terminatingReplicas` 字段来跟踪终止中的 Pod。

<!--
### Revision History Limit

A Deployment's revision history is stored in the ReplicaSets it controls.
-->
### 修订历史限制   {#revision-history-limit}

Deployment 的修订历史记录存储在它所控制的 ReplicaSet 中。

<!--
`.spec.revisionHistoryLimit` is an optional field that specifies the number of old ReplicaSets to retain
to allow rollback. These old ReplicaSets consume resources in `etcd` and crowd the output of `kubectl get rs`.
The configuration of each Deployment revision is stored in its ReplicaSets; therefore, once an old ReplicaSet is deleted,
you lose the ability to rollback to that revision of Deployment. By default, 10 old ReplicaSets will be kept,
however its ideal value depends on the frequency and stability of new Deployments.
-->
`.spec.revisionHistoryLimit` 是一个可选字段，用来设定出于回滚目的所要保留的旧 ReplicaSet 数量。
这些旧 ReplicaSet 会消耗 etcd 中的资源，并占用 `kubectl get rs` 的输出。
每个 Deployment 修订版本的配置都存储在其 ReplicaSet 中；因此，一旦删除了旧的 ReplicaSet，
将失去回滚到 Deployment 的对应修订版本的能力。
默认情况下，系统保留 10 个旧 ReplicaSet，但其理想值取决于新 Deployment 的频率和稳定性。

<!--
More specifically, setting this field to zero means that all old ReplicaSets with 0 replicas will be cleaned up.
In this case, a new Deployment rollout cannot be undone, since its revision history is cleaned up.
-->
更具体地说，将此字段设置为 0 意味着将清理所有具有 0 个副本的旧 ReplicaSet。
在这种情况下，无法撤消新的 Deployment 上线，因为它的修订历史被清除了。

<!--
### Paused

`.spec.paused` is an optional boolean field for pausing and resuming a Deployment. The only difference between
a paused Deployment and one that is not paused, is that any changes into the PodTemplateSpec of the paused
Deployment will not trigger new rollouts as long as it is paused. A Deployment is not paused by default when
it is created.
-->
### paused（暂停的）  {#paused}

`.spec.paused` 是用于暂停和恢复 Deployment 的可选布尔字段。
暂停的 Deployment 和未暂停的 Deployment 的唯一区别是，Deployment 处于暂停状态时，
PodTemplateSpec 的任何修改都不会触发新的上线。
Deployment 在创建时是默认不会处于暂停状态。

## {{% heading "whatsnext" %}}

<!--
* Learn more about [Pods](/docs/concepts/workloads/pods).
* [Run a stateless application using a Deployment](/docs/tasks/run-application/run-stateless-application-deployment/).
* Read the {{< api-reference page="apps/deployment-v1" >}} to understand the Deployment API.
* Read about [PodDisruptionBudget](/docs/concepts/workloads/pods/disruptions/) and how
  you can use it to manage application availability during disruptions.
* Use kubectl to [create a Deployment](/docs/tutorials/kubernetes-basics/deploy-app/deploy-intro/).
-->
* 进一步了解 [Pod](/zh-cn/docs/concepts/workloads/pods)。
* [使用 Deployment 运行一个无状态应用](/zh-cn/docs/tasks/run-application/run-stateless-application-deployment/)。
* 阅读 {{< api-reference page="apps/deployment-v1" >}}，
  以了解 Deployment API 的细节。
* 阅读 [PodDisruptionBudget](/zh-cn/docs/concepts/workloads/pods/disruptions/)
  了解如何使用它来在可能出现干扰的情况下管理应用的可用性。
* 使用 kubectl 来[创建一个 Deployment](/zh-cn/docs/tutorials/kubernetes-basics/deploy-app/deploy-intro/)。
