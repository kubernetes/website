---
api_metadata:
  apiVersion: "authorization.k8s.io/v1"
  import: "k8s.io/api/authorization/v1"
  kind: "AuthorizationOptions"
content_type: "api_reference"
description: "AuthorizationOptions містить параметри для визначення можливостей авторизації клієнта."
title: "AuthorizationOptions"
weight: 50
auto_generated: false
---

`apiVersion: authorization.k8s.io/v1`

`import "k8s.io/api/authorization/v1"`

## AuthorizationOptions {#AuthorizationOptions}

AuthorizationOptions містить параметри для визначення можливостей авторизації клієнта.

---

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>handledDecisionTypes</code>&nbsp;<strong>*</strong><br/><em>string array</em></td>
      <td>handledDecisionTypes визначає, які типи рішень клієнт може обробляти у цьому контексті. Наразі допустимі значення:
      <ul>
        <li>[Allow, Deny, NoOpinion] для клієнтів, які не враховують умови;</li>
        <li>[Allow, Deny, NoOpinion, ConditionsMap, Union, ...] для клієнтів, які враховують умови.</li>
      </ul>
      Якщо авторизатор може повернути умови, а клієнт не ввімкнув їх обробку в цьому полі, авторизатор повинен перейти до безпечного безумовного рішення: Deny, якщо було присутні умови Deny, інакше NoOpinion. Порядок елементів у цьому списку не має значення: слід використовувати семантику набору. Сервер не відхиляє нерозпізнані типи рішень, а перевіряє, чи клієнт підтримує режим, який підтримує сервер. Усі клієнти мають підтримувати режим "classic" — авторизацію без врахування умов.</td>
    </tr>
  </tbody>
</table>
