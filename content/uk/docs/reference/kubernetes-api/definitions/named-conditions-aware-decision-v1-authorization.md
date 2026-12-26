---
api_metadata:
  apiVersion: "authorization.k8s.io/v1"
  import: "k8s.io/api/authorization/v1"
  kind: "NamedConditionsAwareDecision"
content_type: "api_reference"
description: "NamedConditionsAwareDecision — це іменоване ConditionsAwareDecision, яке повертається обʼєднаним авторизатором."
title: "NamedConditionsAwareDecision"
weight: 290
auto_generated: false
---

`apiVersion: authorization.k8s.io/v1`

`import "k8s.io/api/authorization/v1"`

## NamedConditionsAwareDecision {#NamedConditionsAwareDecision}

NamedConditionsAwareDecision — це іменоване ConditionsAwareDecision, яке повертається обʼєднаним авторизатором.

<hr>

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>authorizerName</code>&nbsp;<strong>*</strong><br/><em>string</em></td>
      <td>authorizerName деталізує назву авторизатора, який створив умову, щоб правильне Decision можна було зіставити з правильним авторизатором під час обчислення умов навіть на різних репліках API-сервера. Назва має залишатися стабільною з часом. Вона повинна бути унікальною в межах даного Union-authorizer, але не обовʼязково глобально.</td>
    </tr>
    <tr>
      <td><code>decision</code>&nbsp;<strong>*</strong><br/><em><a href="{{< ref "conditions-aware-decision-v1-authorization#ConditionsAwareDecision" >}}">ConditionsAwareDecision</a></em></td>
      <td>decision містить внутрішнє рішення, повернуте авторизатором.</td>
    </tr>
  </tbody>
</table>
