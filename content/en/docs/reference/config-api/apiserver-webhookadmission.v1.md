---
title: WebhookAdmission Configuration (v1)
content_type: tool-reference
package: apiserver.config.k8s.io/v1
auto_generated: true
---
<p>Package v1 is the v1 version of the API.</p>


## Resource Types 


- [WebhookAdmission](#apiserver-config-k8s-io-v1-WebhookAdmission)
  

## `WebhookAdmission`     {#apiserver-config-k8s-io-v1-WebhookAdmission}
    


<p>WebhookAdmission provides configuration for the webhook admission controller.</p>


<table class="table">
<thead><tr><th width="30%">Field</th><th>Description</th></tr></thead>
<tbody>
    
<tr><td><code>apiVersion</code><br/>string</td><td><code>apiserver.config.k8s.io/v1</code></td></tr>
<tr><td><code>kind</code><br/>string</td><td><code>WebhookAdmission</code></td></tr>
    
  
<tr><td><code>kubeConfigFile</code> <B>[Required]</B><br/>
<code>string</code>
</td>
<td>
   <p>KubeConfigFile is the path to the kubeconfig file.</p>
</td>
</tr>
<tr><td><code>staticManifestsDir</code><br/>
<code>string</code>
</td>
<td>
   <p>StaticManifestsDir is the path to a directory containing static webhook
configurations to be loaded at startup. Files with extensions .yaml,
.yml, and .json are read. Only admissionregistration.k8s.io/v1
ValidatingWebhookConfiguration and MutatingWebhookConfiguration
resources are supported.
Using this field requires the ManifestBasedAdmissionControlConfig
feature gate to be enabled.</p>
</td>
</tr>
<tr><td><code>staticOrder</code><br/>
<a href="#apiserver-config-k8s-io-v1-StaticOrder"><code>StaticOrder</code></a>
</td>
<td>
   <p>StaticOrder determines where the webhooks loaded from staticManifestsDir are
placed relative to the webhooks read from the API. Mutating webhooks are
dispatched sequentially, so this controls the order in which they observe and
mutate an object.</p>
<p>Allowed values are:</p>
<ul>
<li>&quot;StaticFirst&quot;: manifest-based webhooks run before all API-based webhooks.</li>
<li>&quot;StaticLast&quot;: manifest-based webhooks run after all API-based webhooks.</li>
<li>&quot;ByName&quot;: manifest-based and API-based webhooks are interleaved and stably
sorted together by the name of the webhook configuration that contains them,
which is how API-based webhooks are already ordered relative to each other.</li>
</ul>
<p>Empty means &quot;StaticFirst&quot;, which preserves the behavior from before this field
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
to be enabled.</p>
</td>
</tr>
</tbody>
</table>

## `StaticOrder`     {#apiserver-config-k8s-io-v1-StaticOrder}
    
(Alias of `string`)

**Appears in:**

- [WebhookAdmission](#apiserver-config-k8s-io-v1-WebhookAdmission)


<p>StaticOrder determines where manifest-based webhooks are placed relative to
webhooks read from the API.</p>



  