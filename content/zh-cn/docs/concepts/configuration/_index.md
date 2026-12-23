---
title: "配置"
weight: 80
description: >
  Kubernetes 中的配置机制。
simple_list: true
---
<!--
title: "Configuration"
weight: 80
description: >
  Configuration mechanisms within Kubernetes.
simple_list: true
-->

<!--
Kubernetes provides ways to _separate configuration from code_. This is a common
practice that aligns with DevOps as a practice, and with cloud native architecture.
-->
Kubernetes 提供了**将配置与代码分离**的方式。
这是一种常见做法，与 DevOps 实践以及云原生架构相一致。

<!--
If you have a {{< glossary_tooltip text="container image" term_id="image" >}} that
allows separate configuration, you can deploy the **same** application code in
different contexts. For example, you can run tests against the built image, and
then run that exact same image in a production context. Doing that gives you
better confidence in your testing, compared with if you deployed the application
one way for tests and a different way in production.
-->
如果你的{{< glossary_tooltip text="容器镜像" term_id="image" >}}允许将配置分离出来，
你就可以在不同的场景中部署**同一份**应用代码。
例如，你可以针对构建好的镜像运行测试，然后把这个完全相同的镜像用于生产环境。
与在测试环境中以一种方式部署应用、在生产环境中以另一种方式部署相比，
这样做能让你的测试更有把握。

<!--
To learn about configuring the `kubectl` command-line tool,
read [configure access to multiple clusters](/docs/tasks/access-application-cluster/configure-access-multiple-clusters/).
-->
要了解如何配置 `kubectl` 命令行工具，请阅读
[配置对多集群的访问](/zh-cn/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)。

<!-- body -->

<!--
## Kubernetes configuration-related APIs {#api-kinds}
-->
## 与 Kubernetes 配置相关的 API {#api-kinds}

<!--
Kubernetes provides two main API kinds that you can use to store configuration,
ready for a Pod (or other component) to load and use:
[ConfigMap](/docs/concepts/configuration/configmap/), and
[Secret](/docs/concepts/configuration/secret/).
-->
Kubernetes 提供了两种主要的 API 类别，你可以用它们来存储配置，
供 Pod（或其他组件）加载和使用：
[ConfigMap](/zh-cn/docs/concepts/configuration/configmap/) 和
[Secret](/zh-cn/docs/concepts/configuration/secret/)。

<!--
The special-use
[CertificateSigningRequest](/docs/reference/access-authn-authz/certificate-signing-requests/#certificate-signing-requests)
and
[ClusterTrustBundle](/docs/reference/access-authn-authz/certificate-signing-requests/#cluster-trust-bundles)
API kinds also hold configuration data that's relevant to some specific cases,
such as TLS configuration.
-->
用于特殊用途的
[CertificateSigningRequest](/zh-cn/docs/reference/access-authn-authz/certificate-signing-requests/#certificate-signing-requests) 和
[ClusterTrustBundle](/zh-cn/docs/reference/access-authn-authz/certificate-signing-requests/#cluster-trust-bundles)
API 类别也存放着与某些特定场景（例如 TLS 配置）相关的配置数据。

<!--
All of these configuration mechanisms, even for certificates, are designed so that configuration
can be reused and shared across multiple Pods. You typically don't have to write the configuration
out once per Pod, and you should design applications where possible so that they can work with
shared configuration.
-->
所有这些配置机制（包括证书）在设计上都考虑了配置可以跨多个 Pod 复用和共享。
通常你不需要为每个 Pod 分别写出一份配置；
在设计应用时，应尽可能使其能够使用共享配置。

<!--
To learn about using configuration in your applications, read
[inject data into applications](/docs/tasks/inject-data-application/).
-->
要了解如何在应用中使用配置，请阅读[给应用注入数据](/zh-cn/docs/tasks/inject-data-application/)。

<!--
### ConfigMaps
-->
### ConfigMap

{{< glossary_definition term_id="configmap" length="all" >}}

<!--
### Secrets
-->
### Secret

<!--
A Secret is an object that contains an amount of confidential data,
such as a password, a token, or a key.
-->
Secret 是一个包含一定数量的机密数据的对象，例如密码、令牌或密钥。

<!--
Secrets are similar to {{< glossary_tooltip text="ConfigMaps" term_id="configmap" >}}
but are specifically intended to hold confidential data. Read the page about [Secrets](/docs/concepts/configuration/secret/)
to learn about the benefits (and limitations) around information security and Secrets.
-->
Secret 与 {{< glossary_tooltip text="ConfigMap" term_id="configmap" >}} 类似，
但专门用于存放机密数据。请阅读 [Secret](/zh-cn/docs/concepts/configuration/secret/) 页面，
了解有关信息安全和 Secret 的优势（以及局限）。

<!--
## Configuration via sidecar containers or init containers {#config-helper-overview}
-->
## 通过边车容器或 Init 容器提供配置 {#config-helper-overview}

<!--
You can also use an 
{{< glossary_tooltip text="init container" term_id="init-container" >}} or a
{{< glossary_tooltip text="sidecar container" term_id="sidecar-container" >}}
to provide configuration to your workload.
-->
你也可以使用
{{< glossary_tooltip text="Init 容器" term_id="init-container" >}}或
{{< glossary_tooltip text="边车容器" term_id="sidecar-container" >}}
来为你的工作负载提供配置。

<!--
This is useful if you already have some means, outside of Kubernetes, to store
configuration or security keys or other information that your containers must
use, and that shouldn't be stored in container images.
-->
如果你已经有一些 Kubernetes 之外的手段来存储配置、安全密钥或其他信息，
而这些信息是容器必须使用且不应存放在容器镜像中的，那么这种方式就很有用。

<!--
### Sidecar container helper {#config-helper-sidecar}
-->
### 边车容器辅助程序   {#config-helper-sidecar}

<!--
A _sidecar_ configuration helper runs in the same Pod as the application container, so
each Pod has its own sidecar. A typical configuration sidecar fetches configuration data over the
Pod network, and then writes it into a {{< glossary_tooltip text="volume" term_id="volume" >}}
that is mounted into both containers.
-->
**边车**（Sidecar）配置辅助程序与应用容器运行在同一个 Pod 中，
因此每个 Pod 都有自己的边车。典型的配置边车通过 Pod 网络获取配置数据，
然后将其写入一个同时挂载到两个容器中的{{< glossary_tooltip text="卷" term_id="volume" >}}。

<!--
There are many variations on this basic pattern, that still have a helper
container writing configuration for the app container to consume.
-->
这一基本模式有许多变体，它们都由某个辅助容器写出配置，供应用容器使用。

<!--
### Init container helper {#config-helper-init-container}
-->
### Init 容器辅助程序 {#config-helper-init-container}

<!--
Pods can have _init_ containers that start before the main application. Unlike sidecars,
init containers complete before the Pod's main (application) containers start up, so the
configuration only gets set once.
-->
Pod 可以含有在主应用之前启动的 **Init** 容器。
与边车不同，Init 容器在 Pod 的主（应用）容器启动之前就已经运行结束，
因此配置只会被设置一次。

<!--
You have two main options for configuration using init containers:
-->
使用 Init 容器提供配置有两种主要选择：

<!--
#### Configuration via the filesystem {#init-container-shared-volume}
-->
#### 通过文件系统提供配置 {#init-container-shared-volume}

<!--
With this option, the init container fetches configuration and writes the configuration to
a file, or several files, typically to a Pod-local
{{< glossary_tooltip text="volume" term_id="volume" >}}.
-->
采用这种方式时，Init 容器获取配置并将其写入一个或多个文件，
通常写入 Pod 本地的{{< glossary_tooltip text="卷" term_id="volume" >}}。

<!--
#### Configuration via environment variables {#init-container-env-files}
-->
#### 通过环境变量提供配置 {#init-container-env-files}

{{< feature-state feature_gate_name="EnvFiles" >}}

<!--
This is done using a local volume, but only the init container mounts that volume. The kubelet then reads from that volume before starting the app container.
-->
这种方式使用一个本地卷，但只有 Init 容器挂载该卷。
随后，kubelet 在启动应用容器之前从该卷读取内容。

<!--
Read [Define Environment Variable Values Using An Init Container](/docs/tasks/inject-data-application/define-environment-variable-via-file/)
to learn more.
-->
阅读[使用 Init 容器定义环境变量值](/zh-cn/docs/tasks/inject-data-application/define-environment-variable-via-file/)
以了解更多信息。

<!--
## Cluster configuration
-->
## 集群配置

<!--
This section of the documentation is about configuration. However,
if you are doing platform-level or cluster-level configuration, read
the [cluster administration](/docs/concepts/cluster-administration/) pages
and look through the list of [cluster administration tasks](/docs/tasks/administer-cluster/).
-->
文档的这一部分是介绍配置的。不过，如果你要做的是平台级别或集群级别的配置，
请阅读[集群管理](/zh-cn/docs/concepts/cluster-administration/)相关页面，
并浏览[集群管理任务](/zh-cn/docs/tasks/administer-cluster/)列表。

## {{% heading "whatsnext" %}}

<!--
The following links are all relevant to the overall idea of _configuration_ and Kubernetes:
-->
以下链接都与**配置**和 Kubernetes 这一整体概念相关：

<!--
* [Configure Pods and Containers](/docs/tasks/configure-pod-container/)
* [Inject Data Into Applications](/docs/tasks/inject-data-application/)
* [Policies](/docs/concepts/policy/), another form of configuration
* [Management of Kubernetes Objects Using Configuration Files](/docs/tasks/manage-kubernetes-objects/declarative-config/),
  which is about Kubernetes {{< glossary_tooltip text="manifests" term_id="manifest" >}}
  * [Kubernetes Object Management](/docs/concepts/overview/working-with-objects/object-management/) is also about object management / configuration
* [Configure Redis Using A ConfigMap](/docs/tutorials/configuration/configure-redis-using-configmap/)
  (a tutorial)
* [Updating Configuration via a ConfigMap](/docs/tutorials/configuration/updating-configuration-via-a-configmap/)
  (another tutorial)
-->
* [配置 Pod 和容器](/zh-cn/docs/tasks/configure-pod-container/)
* [给应用注入数据](/zh-cn/docs/tasks/inject-data-application/)
* [策略](/zh-cn/docs/concepts/policy/)，配置的另一种形式
* [使用配置文件对 Kubernetes 对象进行声明式管理](/zh-cn/docs/tasks/manage-kubernetes-objects/declarative-config/)，
  其中涉及 Kubernetes {{< glossary_tooltip text="清单" term_id="manifest" >}}
   * [Kubernetes 对象管理](/zh-cn/docs/concepts/overview/working-with-objects/object-management/) 也与对象管理、配置相关
* [使用 ConfigMap 来配置 Redis](/zh-cn/docs/tutorials/configuration/configure-redis-using-configmap/)（教程）
* [通过 ConfigMap 更新配置](/zh-cn/docs/tutorials/configuration/updating-configuration-via-a-configmap/)（另一篇教程）

<!--
and you can review the [list of configuration file formats](/docs/reference/config-api/)
in the reference section.
-->
此外，你可以在参考部分查阅[配置文件格式列表](/zh-cn/docs/reference/config-api/)。

<!--
Within **this** section of the documentation, you can read about:  
-->
在文档的**这一**部分中，你可以阅读以下内容：
