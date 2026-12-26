---
api_metadata:
  apiVersion: "scheduling.k8s.io/v1"
  import: "k8s.io/api/scheduling/v1"
  kind: "WorkloadPodGroupGangSchedulingPolicy"
content_type: "api_reference"
description: "WorkloadPodGroupGangSchedulingPolicy визначає параметри групового планування за принципом «усе або нічого»."
title: "WorkloadPodGroupGangSchedulingPolicy"
weight: 750
auto_generated: false
---

`apiVersion: scheduling.k8s.io/v1`

`import "k8s.io/api/scheduling/v1"`

## WorkloadPodGroupGangSchedulingPolicy {#WorkloadPodGroupGangSchedulingPolicy}

WorkloadPodGroupGangSchedulingPolicy визначає параметри планування групи за принципом «усе або нічого».

<hr>

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>minCount</code><br/><em>integer</em></td>
      <td>minCount — це мінімальна кількість Podʼів, які мають бути заплановані одночасно, щоб планувальник допустив всю групу. Це необовʼязкове поле. Якщо його не вказано, контролер повинен підставити раціональне типове значення для контексту (наприклад, parallelism для Job). Якщо встановлено, має бути додатним цілим числом.</td>
    </tr>
  </tbody>
</table>
