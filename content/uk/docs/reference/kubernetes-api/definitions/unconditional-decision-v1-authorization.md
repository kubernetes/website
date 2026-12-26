---
api_metadata:
  apiVersion: "authorization.k8s.io/v1"
  import: "k8s.io/api/authorization/v1"
  kind: "UnconditionalDecision"
content_type: "api_reference"
description: "UnconditionalDecision представляє дані, повʼязані з безумовним рішенням."
title: "UnconditionalDecision"
weight: 670
auto_generated: false
---

`apiVersion: authorization.k8s.io/v1`

`import "k8s.io/api/authorization/v1"`

## UnconditionalDecision {#UnconditionalDecision}

UnconditionalDecision представляє дані, повʼязані з безумовним рішенням.

<hr>

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>evaluationError</code><br/><em>string</em></td>
      <td>evaluationError вказує, що під час перевірки авторизації сталася помилка. Можлива помилка, але визначення стану авторизації можна продовжити. Наприклад, ролі RBAC можуть бути відсутніми, але достатньо інших ролей все одно присутні й привʼязані, щоб визначити результат для запиту.</td>
    </tr>
    <tr>
      <td><code>reason</code><br/><em>string</em></td>
      <td>reason необовʼязкове поле. Воно пояснює, чому запит дозволено або відхилено.</td>
    </tr>
  </tbody>
</table>
