---
api_metadata:
  apiVersion: "scheduling.k8s.io/v1"
  import: "k8s.io/api/scheduling/v1"
  kind: "WorkloadPodGroupSchedulingPolicy"
content_type: "api_reference"
description: "WorkloadPodGroupSchedulingPolicy визначає політику планування для групи Podʼів, керованої контролером робочого навантаження. Має бути встановлено рівно одну політику."
title: "WorkloadPodGroupSchedulingPolicy"
weight: 780
auto_generated: false
---

`apiVersion: scheduling.k8s.io/v1`

`import "k8s.io/api/scheduling/v1"`

## WorkloadPodGroupSchedulingPolicy {#WorkloadPodGroupSchedulingPolicy}

WorkloadPodGroupSchedulingPolicy визначає політику планування для групи Podʼів, керованої контролером робочого навантаження. Має бути встановлено рівно одну політику.

<hr>

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>basic</code><br/><em><a href="{{< ref "workload-pod-group-basic-scheduling-policy-v1-scheduling#WorkloadPodGroupBasicSchedulingPolicy" >}}">WorkloadPodGroupBasicSchedulingPolicy</a></em></td>
      <td>basic вказує, що слід використовувати стандартну поведінку планування Kubernetes окремо для кожного Podʼа.</td>
    </tr>
    <tr>
      <td><code>gang</code><br/><em><a href="{{< ref "workload-pod-group-gang-scheduling-policy-v1-scheduling#WorkloadPodGroupGangSchedulingPolicy" >}}">WorkloadPodGroupGangSchedulingPolicy</a></em></td>
      <td>gang вказує семантику планування за принципом «усі або нічого».</td>
    </tr>
  </tbody>
</table>
