---
layout: blog
title: 'Kubernetes v1.26：对 kubelet 凭据提供程序的支持进阶至 GA'
date: 2022-12-22
slug: kubelet-credential-providers
author: >
  Andrew Sy Kim (Google),
  Dixita Narang (Google)
translator: >
  [Jin Li](https://github.com/qlijin) (UOS)
---

<!--
layout: blog
title: 'Kubernetes v1.26: GA Support for Kubelet Credential Providers'
date: 2022-12-22
slug: kubelet-credential-providers
author: >
  Andrew Sy Kim (Google),
  Dixita Narang (Google)
-->

<!--
Kubernetes v1.26 introduced generally available (GA) support for [_kubelet credential
provider plugins_]( /docs/tasks/kubelet-credential-provider/kubelet-credential-provider/),
offering an extensible plugin framework to dynamically fetch credentials
for any container image registry.
-->
Kubernetes v1.26 对
[**kubelet 凭据提供程序插件**](/zh-cn/docs/tasks/administer-cluster/kubelet-credential-provider/)
的支持已正式发布（General Availability，GA）。
该插件机制提供了一个可扩展框架，可动态获取任意容器镜像仓库的凭据。

<!--
## Background

Kubernetes supports the ability to dynamically fetch credentials for a container registry service.
Prior to Kubernetes v1.20, this capability was compiled into the kubelet and only available for
Amazon Elastic Container Registry, Azure Container Registry, and Google Cloud Container Registry.
-->
## 背景 {#background}

Kubernetes 支持动态获取容器镜像仓库服务的凭据。
在 Kubernetes v1.20 之前，此能力被编译进 kubelet，仅支持
Amazon Elastic Container Registry（ECR）、Azure Container Registry（ACR）和
Google Cloud Container Registry（GCR）。

<!--
{{< figure src="kubelet-credential-providers-in-tree.png" caption="Figure 1: Kubelet built-in credential provider support for Amazon Elastic Container Registry, Azure Container Registry, and Google Cloud Container Registry." >}}
-->
{{< figure src="kubelet-credential-providers-in-tree.png" caption="图 1：kubelet 内置凭据提供程序对 ECR、ACR 和 GCR 的支持。" >}}

<!--
Kubernetes v1.20 introduced alpha support for kubelet credential providers plugins,
which provides a mechanism for the kubelet to dynamically authenticate and pull images
for arbitrary container registries - whether these are public registries, managed services,
or even a self-hosted registry.
In Kubernetes v1.26, this feature is now GA
-->
Kubernetes v1.20 引入了对 kubelet 凭据提供程序插件的 Alpha 支持。
该机制使 kubelet 能够针对任意容器镜像仓库动态完成身份验证并拉取镜像，
无论这些仓库是公共仓库、托管服务，还是自托管仓库。
在 Kubernetes v1.26 中，此特性现已正式发布（GA）。

<!--
{{< figure src="kubelet-credential-providers-plugin.png" caption="Figure 2: Kubelet credential provider overview" >}}
-->
{{< figure src="kubelet-credential-providers-plugin.png" caption="图 2：kubelet 凭据提供程序概览" >}}

<!--
## Why is it important?

Prior to Kubernetes v1.20,  if you wanted to dynamically fetch credentials for image registries
other than ACR (Azure Container Registry), ECR (Elastic Container Registry), or GCR
(Google Container Registry), you needed to modify the kubelet code.
The new plugin mechanism can be used in any cluster, and lets you authenticate to new registries without
any changes to Kubernetes itself. Any cloud provider or vendor can publish a plugin that lets you authenticate with their image registry.
-->
## 为什么这一特性很重要？ {#why-is-it-important}

在 Kubernetes v1.20 之前，如果你需要动态获取 ACR、ECR 或 GCR 之外的镜像仓库凭据，
就必须修改 kubelet 代码。
新的插件机制可用于任意集群，无需修改 Kubernetes 本身即可向新的镜像仓库进行身份验证。
任何云服务供应商或厂商都可以发布插件，让你能够通过其镜像仓库进行身份验证。

<!--
## How it works

The kubelet and the exec plugin binary communicate through stdio (stdin, stdout, and stderr) by sending and receiving
json-serialized api-versioned types. If the exec plugin is enabled and the kubelet requires authentication information for an image
that matches against a plugin, the kubelet will execute the plugin binary, passing the `CredentialProviderRequest` API via stdin. Then
the exec plugin communicates with the container registry to dynamically fetch the credentials and returns the credentials in an
encoded response of the `CredentialProviderResponse` API to the kubelet via stdout.
-->
## 工作原理 {#how-it-works}

kubelet 与 exec 插件二进制文件通过标准输入输出（stdio，即 stdin、stdout 和 stderr）通信，
收发经 JSON 序列化、带 API 版本信息的类型。
如果启用了 exec 插件，当 kubelet 需要某个镜像的身份验证信息，且该镜像与插件匹配时，
kubelet 将执行插件二进制文件，并通过 stdin 传入 `CredentialProviderRequest` API。
随后 exec 插件与容器镜像仓库通信以动态获取凭据，
再通过 stdout 将编码后的 `CredentialProviderResponse` API 响应返回给 kubelet。

<!--
{{< figure src="kubelet-credential-providers-how-it-works.png" caption="Figure 3: Kubelet credential provider plugin flow" >}}
-->
{{< figure src="kubelet-credential-providers-how-it-works.png" caption="图 3：kubelet 凭据提供程序插件流程" >}}

<!--
On receiving credentials from the kubelet, the plugin can also indicate how long credentials can be cached for, to prevent unnecessary
execution of the plugin by the kubelet for subsequent image pull requests to the same registry. In cases where the cache duration
is not specified by the plugin, a default cache duration can be specified by the kubelet (more details below).
-->
插件从 kubelet 接收到凭据后，还可以指示这些凭据的缓存时长，
以避免 kubelet 在处理同一仓库的后续镜像拉取请求时不必要地执行插件。
如果插件未指定缓存时长，kubelet 可以指定默认缓存时长（详见下文）。

```json
{
  "apiVersion": "kubelet.k8s.io/v1",
  "kind": "CredentialProviderResponse",
  "auth": {
    "cacheDuration": "6h",
    "private-registry.io/my-app": {
      "username": "exampleuser",
      "password": "token12345"
    }
  }
}
```

<!--
In addition, the plugin can specify the scope in which cached credentials are valid for. This is specified through the `cacheKeyType` field
in `CredentialProviderResponse`. When the value is `Image`, the kubelet will only use cached credentials for future image pulls that exactly
match the image of the first request. When the value is `Registry`, the kubelet will use cached credentials for any subsequent image pulls
destined for the same registry host but using different paths (for example, `gcr.io/foo/bar` and `gcr.io/bar/foo` refer to different images
from the same registry). Lastly, when the value is `Global`, the kubelet will use returned credentials for all images that match against
the plugin, including images that can map to different registry hosts (for example, gcr.io vs registry.k8s.io (previously k8s.gcr.io)). The `cacheKeyType` field is required by plugin
implementations.
-->
此外，插件还可以指定缓存凭据的有效范围，该范围由
`CredentialProviderResponse` 中的 `cacheKeyType` 字段指定。
当该字段的值为 `Image` 时，只有在后续镜像拉取与首次请求的镜像完全匹配时，
kubelet 才会使用缓存的凭据。
当值为 `Registry` 时，对于后续发往同一仓库主机但使用不同路径的镜像拉取，
kubelet 都会使用缓存的凭据（例如，
`gcr.io/foo/bar` 和 `gcr.io/bar/foo` 表示同一仓库中的不同镜像）。
最后，当值为 `Global` 时，kubelet 会将返回的凭据用于与该插件匹配的所有镜像，
包括可映射到不同仓库主机的镜像（例如，gcr.io 与 registry.k8s.io，后者此前为 k8s.gcr.io）。
`cacheKeyType` 字段是插件实现的必填字段。

```json
{
  "apiVersion": "kubelet.k8s.io/v1",
  "kind": "CredentialProviderResponse",
  "auth": {
    "cacheKeyType": "Registry",
    "private-registry.io/my-app": {
      "username": "exampleuser",
      "password": "token12345"
    }
  }
}
```

<!--
## Using kubelet credential providers

You can configure credential providers by installing the exec plugin(s) into
a local directory accessible by the kubelet on every node. Then you set two command line arguments for the kubelet:
* `--image-credential-provider-config`: the path to the credential provider plugin config file.
* `--image-credential-provider-bin-dir`: the path to the directory where credential provider plugin binaries are located.
-->
## 使用 kubelet 凭据提供程序 {#using-kubelet-credential-providers}

要配置凭据提供程序，需在每个节点上将 exec 插件安装到 kubelet 能访问的本地目录，
然后为 kubelet 设置两个命令行参数：
* `--image-credential-provider-config`：凭据提供程序插件配置文件的路径。
* `--image-credential-provider-bin-dir`：凭据提供程序插件二进制文件所在目录的路径。

<!--
The configuration file passed into `--image-credential-provider-config` is read by the kubelet to determine which exec plugins should be invoked for a container image used by a Pod.
Note that the name of each _provider_ must match the name of the binary located in the local directory specified in `--image-credential-provider-bin-dir`, otherwise the kubelet
cannot locate the path of the plugin to invoke.
-->
kubelet 会读取通过 `--image-credential-provider-config` 传入的配置文件，
来确定应该为 Pod 使用的容器镜像调用哪些 exec 插件。
注意，每个**提供程序**的名称必须与
`--image-credential-provider-bin-dir` 所指定本地目录中的二进制文件名称一致，
否则 kubelet 将无法找到要调用的插件路径。

```yaml
kind: CredentialProviderConfig
apiVersion: kubelet.config.k8s.io/v1
providers:
- name: auth-provider-gcp
  apiVersion: credentialprovider.kubelet.k8s.io/v1
  matchImages:
  - "container.cloud.google.com"
  - "gcr.io"
  - "*.gcr.io"
  - "*.pkg.dev"
  args:
  - get-credentials
  - --v=3
  defaultCacheDuration: 1m
```

<!--
Below is an overview of how the Kubernetes project is using kubelet credential providers for end-to-end testing.
-->
下文概述 Kubernetes 项目如何在端到端测试（end-to-end testing，e2e）中使用 kubelet 凭据提供程序。

<!--
{{< figure src="kubelet-credential-providers-enabling.png" caption="Figure 4: Kubelet credential provider configuration used for Kubernetes e2e testing" >}}
-->
{{< figure src="kubelet-credential-providers-enabling.png" caption="图 4：Kubernetes e2e 测试所用的 kubelet 凭据提供程序配置" >}}

<!--
For more configuration details, see [Kubelet Credential Providers](/docs/tasks/kubelet-credential-provider/kubelet-credential-provider/).
-->
有关更多配置细节，请参阅
[kubelet 凭据提供程序](/zh-cn/docs/tasks/administer-cluster/kubelet-credential-provider/)。

<!--
## Getting Involved

Come join SIG Node if you want to report bugs or have feature requests for the Kubelet Credential Provider. You can reach us through the following ways:
* Slack: [#sig-node](https://kubernetes.slack.com/messages/sig-node)
* [Mailing list](https://groups.google.com/forum/#!forum/kubernetes-sig-node)
* [Open Community Issues/PRs](https://github.com/kubernetes/community/labels/sig%2Fnode)
* [Biweekly meetings](https://github.com/kubernetes/community/tree/master/sig-node#meetings)
-->
## 参与其中 {#getting-involved}

如果你想报告 kubelet 凭据提供程序相关的 Bug 或提出特性请求，欢迎加入 SIG Node。
你可以通过以下方式联系我们：
* Slack：[#sig-node](https://kubernetes.slack.com/messages/sig-node)
* [邮件列表](https://groups.google.com/forum/#!forum/kubernetes-sig-node)
* [提交社区 Issue 或 PR](https://github.com/kubernetes/community/labels/sig%2Fnode)
* [双周会议](https://github.com/kubernetes/community/tree/master/sig-node#meetings)
