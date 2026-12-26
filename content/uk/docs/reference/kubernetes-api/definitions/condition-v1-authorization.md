---
api_metadata:
  apiVersion: "authorization.k8s.io/v1"
  import: "k8s.io/api/authorization/v1"
  kind: "Condition"
content_type: "api_reference"
description: "Condition представляє окрему умову авторизації, яку слід оцінювати за даними, доступними пізніше в ланцюжку запиту, наприклад обʼєктами, доступними на етапі допуску."
title: "Condition"
weight: 70
auto_generated: false
---

`apiVersion: authorization.k8s.io/v1`

`import "k8s.io/api/authorization/v1"`

## Condition {#Condition}

Condition представляє окрему умову авторизації, яку слід оцінювати за даними, доступними пізніше в ланцюжку запиту, наприклад обʼєктами, доступними на етапі допуску.

---

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>condition</code><br/><em>string</em></td>
      <td>condition повертає рядкове кодування умови для оцінювання. Це чиста детермінована функція від ConditionsData до логічного значення (або помилки). Умова може бути зрозумілою людині або ні. Необовʼязкове поле: його можна не вказувати, якщо одного id достатньо авторизатору для визначення способу оцінювання умови.</td>
    </tr>
    <tr>
      <td><code>description</code><br/><em>string</em></td>
      <td>description — необовʼязковий зрозумілий людині опис, який можна показати як повідомлення про помилку або для налагодження. Необовʼязкове поле.</td>
    </tr>
    <tr>
      <td><code>id</code>&nbsp;<strong>*</strong><br/><em>string</em></td>
      <td>id однозначно ідентифікує цю умову в межах авторизатора, який її створив, та ConditionsMap, частиною якого вона є. Перевіряється як ключ мітки Kubernetes. Будь-який домен виду *.k8s.io або *.kubernetes.io зарезервовано для Kubernetes.</td>
    </tr>
    <tr>
      <td><code>type</code><br/><em>string</em></td>
      <td>type описує тип умови, якщо існує кілька можливостей. Має бути форматований як ключ мітки Kubernetes. Будь-який домен виду *.k8s.io або *.kubernetes.io зарезервовано для Kubernetes. <code>authorizer.kubernetes.io/cel</code> — тип умови для CEL, який обробляється kube-apiserver. Необовʼязкове поле. Його можна пропустити, якщо авторизатор уже знає, як оцінювати умову.</td>
    </tr>
  </tbody>
</table>
