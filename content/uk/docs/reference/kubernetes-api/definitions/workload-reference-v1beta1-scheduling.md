---
api_metadata:
  apiVersion: "scheduling.k8s.io/v1beta1"
  import: "k8s.io/api/scheduling/v1beta1"
  kind: "WorkloadReference"
content_type: "api_reference"
description: "WorkloadReference посилається на обʼєкт Workload разом із шаблоном, використаним для створення певної PodGroup."
title: "WorkloadReference"
weight: 800
auto_generated: false
---

`apiVersion: scheduling.k8s.io/v1beta1`

`import "k8s.io/api/scheduling/v1beta1"`

## WorkloadReference {#WorkloadReference}

WorkloadReference посилається на обʼєкт Workload разом із шаблоном, використаним для створення певної PodGroup.

---

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>templateName</code>&nbsp;<strong>*</strong><br/><em>string</em></td>
      <td>templateName — назва шаблону в обʼєкті Workload, який було використано для створення групи Podʼів. Це має бути мітка DNS. Це поле є обовʼязковим.</td>
    </tr>
    <tr>
      <td><code>workloadName</code>&nbsp;<strong>*</strong><br/><em>string</em></td>
      <td>workloadName — назва обʼєкта Workload, який містить шаблон, використаний для створення групи Podʼів. Це має бути імʼя DNS. Це поле є обовʼязковим.</td>
    </tr>
  </tbody>
</table>
