---
api_metadata:
  apiVersion: "scheduling.k8s.io/v1"
  import: "k8s.io/api/scheduling/v1"
  kind: "WorkloadPodGroupSchedulingConstraints"
content_type: "api_reference"
description: "WorkloadPodGroupSchedulingConstraints визначає обмеження планування найнижчого рівня, наприклад топологію."
title: "WorkloadPodGroupSchedulingConstraints"
weight: 770
auto_generated: false
---

`apiVersion: scheduling.k8s.io/v1`

`import "k8s.io/api/scheduling/v1"`

## WorkloadPodGroupSchedulingConstraints {#WorkloadPodGroupSchedulingConstraints}

WorkloadPodGroupSchedulingConstraints визначає обмеження планування найнижчого рівня, наприклад топологію.

<hr>

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>topology</code><br/><em><a href="{{< ref "workload-topology-constraint-v1-scheduling#WorkloadTopologyConstraint" >}}">WorkloadTopologyConstraint array</a></em></td>
      <td>topology визначає бажані топологічні розміщення для всіх Podʼів у групі. Якщо не встановлено, топологічне розміщення не запитується.</td>
    </tr>
  </tbody>
</table>
