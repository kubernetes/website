---
api_metadata:
  apiVersion: "scheduling.k8s.io/v1"
  import: "k8s.io/api/scheduling/v1"
  kind: "WorkloadPodGroupDisruptionMode"
content_type: "api_reference"
description: "WorkloadPodGroupDisruptionMode визначає, як окремі Podʼи в групі можуть бути порушені. Має бути встановлено рівно один режим."
title: "WorkloadPodGroupDisruptionMode"
weight: 740
auto_generated: false
---

`apiVersion: scheduling.k8s.io/v1`

`import "k8s.io/api/scheduling/v1"`

## WorkloadPodGroupDisruptionMode {#WorkloadPodGroupDisruptionMode}

WorkloadPodGroupDisruptionMode визначає, як окремі Podʼи в групі можуть бути порушені. Має бути встановлено рівно один режим.

<hr>

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>all</code><br/><em><a href="{{< ref "workload-pod-group-all-disruption-mode-v1-scheduling#WorkloadPodGroupAllDisruptionMode" >}}">WorkloadPodGroupAllDisruptionMode</a></em></td>
      <td>all вказує, що всі Podʼи в групі мають бути порушені разом.</td>
    </tr>
    <tr>
      <td><code>single</code><br/><em><a href="{{< ref "workload-pod-group-single-disruption-mode-v1-scheduling#WorkloadPodGroupSingleDisruptionMode" >}}">WorkloadPodGroupSingleDisruptionMode</a></em></td>
      <td>single вказує, що Podʼи можуть бути порушені незалежно один від одного.</td>
    </tr>
  </tbody>
</table>
