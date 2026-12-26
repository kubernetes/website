---
api_metadata:
  apiVersion: "scheduling.k8s.io/v1"
  import: "k8s.io/api/scheduling/v1"
  kind: "WorkloadTopologyConstraint"
content_type: "api_reference"
description: "WorkloadTopologyConstraint визначає топологічне обмеження для групи Podʼів, керованої контролером робочого навантаження."
title: "WorkloadTopologyConstraint"
weight: 810
auto_generated: false
---

`apiVersion: scheduling.k8s.io/v1`

`import "k8s.io/api/scheduling/v1"`

## WorkloadTopologyConstraint {#WorkloadTopologyConstraint}

WorkloadTopologyConstraint визначає топологічне обмеження для групи Podʼів, керованої контролером робочого навантаження.

---

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>key</code>&nbsp;<strong>*</strong><br/><em>string</em></td>
      <td>key визначає ключ мітки вузла, який представляє топологічний домен. Усі Podʼи в PodGroup (або CompositePodGroup) мають розташовуватися в тому самому екземплярі домену. Різні групи можуть розміщуватися в різних екземплярах домену, навіть якщо походять з того самого шаблону. Вузли, на яких ця мітка відсутня або має порожнє значення, не належать до жодного екземпляра домену, тому Podʼи в PodGroup/CompositePodGroup не можуть бути заплановані на них. Приклад: "topology.kubernetes.io/rack"</td>
    </tr>
  </tbody>
</table>
