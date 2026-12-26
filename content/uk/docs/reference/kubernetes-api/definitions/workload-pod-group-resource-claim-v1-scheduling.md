---
api_metadata:
  apiVersion: "scheduling.k8s.io/v1"
  import: "k8s.io/api/scheduling/v1"
  kind: "WorkloadPodGroupResourceClaim"
content_type: "api_reference"
description: "WorkloadPodGroupResourceClaim посилається на динамічну заявку на ресурс, спільну для Podʼів у групі."
title: "WorkloadPodGroupResourceClaim"
weight: 760
auto_generated: false
---

`apiVersion: scheduling.k8s.io/v1`

`import "k8s.io/api/scheduling/v1"`

## WorkloadPodGroupResourceClaim {#WorkloadPodGroupResourceClaim}

WorkloadPodGroupResourceClaim посилається на динамічну заявку на ресурс, спільну для Podʼів у групі.

<hr>

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>name</code>&nbsp;<strong>*</strong><br/><em>string</em></td>
      <td>name унікально ідентифікує цю заявку на ресурс у межах групи. Це поле є обовʼязковим і має бути DNS_LABEL.</td>
    </tr>
    <tr>
      <td><code>resourceClaimName</code><br/><em>string</em></td>
      <td>resourceClaimName — це назва обʼєкта ResourceClaim у тому самому просторі імен. Це необовʼязкове поле. Якщо його не вказано, заявка на ресурс не використовується. Якщо встановлено, має бути DNS-піддоменом.</td>
    </tr>
    <tr>
      <td><code>resourceClaimTemplateName</code><br/><em>string</em></td>
      <td>resourceClaimTemplateName — це назва обʼєкта ResourceClaimTemplate у тому самому просторі імен. Це необовʼязкове поле. Якщо його не вказано, шаблон заявки на ресурс не використовується. Якщо встановлено, має бути DNS-піддоменом.</td>
    </tr>
  </tbody>
</table>
