---
api_metadata:
  apiVersion: "authorization.k8s.io/v1"
  import: "k8s.io/api/authorization/v1"
  kind: "ConditionsMap"
content_type: "api_reference"
description: "ConditionsMap представляє мапу умов, що індексується за ID для всіх умов і ефектів. Має містити принаймні одну умову Allow або Deny, а загальна кількість умов не може перевищувати 128."
title: "ConditionsMap"
weight: 100
auto_generated: false
---

`apiVersion: authorization.k8s.io/v1`

`import "k8s.io/api/authorization/v1"`

## ConditionsMap {#ConditionsMap}

ConditionsMap представляє мапу умов, індексовану за ID для всіх умов і ефектів. ConditionsMap має містити принаймні одну умову Allow або принаймні одну умову Deny. Загальна кількість умов не може перевищувати 128. Умови обчислюються за даними, доступними пізніше, щоб визначити, чи авторизатор, який створив умови, дозволяє чи відхиляє запит. Якщо всі умови в мапі обчислюються як false, остаточним рішенням має бути NoOpinion.

<hr>

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>allowConditions</code><br/><em><a href="{{< ref "condition-v1-authorization#Condition" >}}">Condition array</a></em></td>
      <td>allowConditions містить умови з ефектом Allow. Якщо будь-яка така умова обчислюється як true, ConditionsMap загалом має обчислюватися як Allow.</td>
    </tr>
    <tr>
      <td><code>denyConditions</code><br/><em><a href="{{< ref "condition-v1-authorization#Condition" >}}">Condition array</a></em></td>
      <td>denyConditions містить умови з ефектом Deny. Якщо будь-яка така умова обчислюється як true або завершується помилкою, ConditionsMap загалом має обчислюватися як Deny.</td>
    </tr>
    <tr>
      <td><code>noOpinionConditions</code><br/><em><a href="{{< ref "condition-v1-authorization#Condition" >}}">Condition array</a></em></td>
      <td>noOpinionConditions містить умови з ефектом NoOpinion. Якщо будь-яка така умова обчислюється як true або завершується помилкою, ConditionsMap загалом має обчислюватися як NoOpinion.</td>
    </tr>
  </tbody>
</table>
