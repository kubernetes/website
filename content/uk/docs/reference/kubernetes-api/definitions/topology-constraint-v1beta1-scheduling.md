---
api_metadata:
  apiVersion: "scheduling.k8s.io/v1beta1"
  import: "k8s.io/api/scheduling/v1beta1"
  kind: "TopologyConstraint"
content_type: "api_reference"
description: "TopologyConstraint визначає обмеження топології для PodGroup."
title: "TopologyConstraint"
weight: 640
auto_generated: false
---

`apiVersion: scheduling.k8s.io/v1beta1`

`import "k8s.io/api/scheduling/v1beta1"`

## TopologyConstraint {#TopologyConstraint}

TopologyConstraint визначає обмеження топології для PodGroup.

---

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>key</code>&nbsp;<strong>*</strong><br/><em>string</em></td>
      <td>key вказує ключ мітки вузла, що представляє домен топології. Усі Podʼи в PodGroup мають бути розміщені в одному екземплярі домену. Різні PodGroup можуть потрапляти до різних екземплярів домену, навіть якщо вони походять з одного PodGroupTemplate. Вузли, на яких ця мітка відсутня або має порожнє значення, не належать до жодного екземпляра домену, тому Podʼи з PodGroup не можна на них запланувати. Наприклад: "topology.kubernetes.io/rack".</td>
    </tr>
  </tbody>
</table>
