---
title: WebhookAdmission 配置（v1）
content_type: tool-reference
package: apiserver.config.k8s.io/v1
---
<!--
title: WebhookAdmission Configuration (v1)
content_type: tool-reference
package: apiserver.config.k8s.io/v1
auto_generated: true
-->

<p>
<!--
Package v1 is the v1 version of the API.
-->
此 API 的版本是 v1。
</p>

<!--
## Resource Types 
-->
## 资源类型   {#resource-types}

- [WebhookAdmission](#apiserver-config-k8s-io-v1-WebhookAdmission)

## `WebhookAdmission`     {#apiserver-config-k8s-io-v1-WebhookAdmission}

<p>
<!--
WebhookAdmission provides configuration for the webhook admission controller.
-->
WebhookAdmission 为 Webhook 准入控制器提供配置信息。
</p>

<table class="table">
<thead><tr><th width="30%"><!--Field-->字段</th><th><!--Description-->描述</th></tr></thead>
<tbody>

<tr><td><code>apiVersion</code><br/>string</td><td><code>apiserver.config.k8s.io/v1</code></td></tr>
<tr><td><code>kind</code><br/>string</td><td><code>WebhookAdmission</code></td></tr>

<tr><td><code>kubeConfigFile</code> <B><!--[Required]-->[必需]</B><br/>
<code>string</code>
</td>
<td>
<p>
<!--
KubeConfigFile is the path to the kubeconfig file.
-->
字段 <code>kubeConfigFile</code> 包含指向 kubeconfig 文件的路径。
</p>
</td>
</tr>

<tr><td><code>staticManifestsDir</code><br/>
<code>string</code>
</td>
<td>
<p>
<!--
StaticManifestsDir is the path to a directory containing static webhook
configurations to be loaded at startup. Files with extensions .yaml,
.yml, and .json are read. Only admissionregistration.k8s.io/v1
ValidatingWebhookConfiguration and MutatingWebhookConfiguration
resources are supported.
Using this field requires the ManifestBasedAdmissionControlConfig
feature gate to be enabled.
-->
<code>staticManifestsDir</code> 是一个目录路径，用于存放在启动时加载的静态 Webhook 配置文件。
会读取扩展名为 <code>.yaml</code>、<code>.yml</code> 和 <code>.json</code>
的文件。仅支持 <code>admissionregistration.k8s.io/v1</code>
ValidatingWebhookConfiguration 和 MutatingWebhookConfiguration 资源。
使用此字段需要启用 ManifestBasedAdmissionControlConfig 特性门控。
</p>
</td>
</tr>

<tr><td><code>staticOrder</code><br/>
<a href="#apiserver-config-k8s-io-v1-StaticOrder"><code>StaticOrder</code></a>
</td>
<td>
<p>
<!--  
StaticOrder determines where the webhooks loaded from staticManifestsDir are
placed relative to the webhooks read from the API. Mutating webhooks are
dispatched sequentially, so this controls the order in which they observe and
mutate an object.
-->  
staticOrder 决定从 staticManifestsDir 加载的 Webhook 相对于从 API
读取的 Webhook 所处的位置。变更型 Webhook（Mutating Webhook）按顺序依次调用，
因此它决定了这些 Webhook 观察和修改对象的先后次序。
</p>
<p>
<!--  
Allowed values are:
-->  
允许的值有：
</p>
<ul>
<!--
<li>&quot;StaticFirst&quot;: manifest-based webhooks run before all API-based webhooks.</li>
<li>&quot;StaticLast&quot;: manifest-based webhooks run after all API-based webhooks.</li>
<li>&quot;ByName&quot;: manifest-based and API-based webhooks are interleaved and stably
sorted together by the name of the webhook configuration that contains them,
which is how API-based webhooks are already ordered relative to each other.</li>
-->
<li>"StaticFirst"：基于清单的 Webhook 在所有基于 API 的 Webhook 之前运行。</li>
<li>"StaticLast"：基于清单的 Webhook 在所有基于 API 的 Webhook 之后运行。</li>
<li>"ByName"：基于清单和基于 API 的 Webhook 相互穿插，并按包含它们的 Webhook 配置名称一起进行稳定排序，这正是基于 API 的 Webhook 之间已有的排序方式。</li>
</ul>
<p>
<!--
Empty means &quot;StaticFirst&quot;, which preserves the behavior from before this field
existed.
&quot;StaticFirst&quot; also guarantees that manifest-based webhooks observe an object
before any webhook registered through the API does. &quot;StaticLast&quot; and &quot;ByName&quot;
give up that guarantee: a webhook registered by anyone with write access to
mutatingwebhookconfigurations can then mutate the object first.
May only be set when staticManifestsDir is set.
This field is only honored by the MutatingAdmissionWebhook plugin. Setting it to
any value other than &quot;StaticFirst&quot; on the ValidatingAdmissionWebhook plugin is a
configuration error, because validating webhooks are dispatched in parallel
against the same object and cannot have ordering dependencies.
Using this field requires the ManifestBasedAdmissionControlConfig feature gate
to be enabled.
-->
留空表示 "StaticFirst"，这保持了该字段出现之前的行为。
"StaticFirst" 还可保证基于清单的 Webhook 在任何通过 API 注册的 Webhook
之前观察到对象。"StaticLast" 和 "ByName" 则放弃这一保证：
此时，任何拥有 mutatingwebhookconfigurations 写权限的用户所注册的
Webhook 都可能抢先修改对象。

仅在设置了 staticManifestsDir 时才能设置本字段。

此字段仅被 MutatingAdmissionWebhook 插件采纳。
在 ValidatingAdmissionWebhook 插件上将其设置为 "StaticFirst"
以外的任何值都是配置错误，因为校验型 Webhook 是针对同一对象并行调用的，
不能存在顺序依赖。

使用此字段需要启用 ManifestBasedAdmissionControlConfig 特性门控。
</p>
</td>
</tr>

</tbody>
</table>

## `StaticOrder`     {#apiserver-config-k8s-io-v1-StaticOrder}
    
<!--  
(Alias of `string`)
  
**Appears in:**
-->  
（`string` 的别名）
  
**出现于：**

- [WebhookAdmission](#apiserver-config-k8s-io-v1-WebhookAdmission)

<p>
<!--  
StaticOrder determines where manifest-based webhooks are placed relative to
webhooks read from the API.
-->  
StaticOrder 决定了基于清单的 Webhook 在相对于从 API 读取的 Webhook 时所处的位置。
</p>
