---
api_metadata:
  apiVersion: "authorization.k8s.io/v1"
  import: "k8s.io/api/authorization/v1"
  kind: "ConditionsAwareDecision"
content_type: "api_reference"
description: "ConditionsAwareDecision представляє рішення одного авторизатора. Це тип-перелік із варіантами, описаними в ConditionsAwareDecisionType, а також причиною й помилкою."
title: "ConditionsAwareDecision"
weight: 90
auto_generated: false
---

`apiVersion: authorization.k8s.io/v1`

`import "k8s.io/api/authorization/v1"`

## ConditionsAwareDecision {#ConditionsAwareDecision}

ConditionsAwareDecision представляє рішення одного авторизатора. Це тип-перелік із варіантами, описаними в ConditionsAwareDecisionType, а також причиною й помилкою.

<hr>

<table>
  <thead><tr><th>Поле</th><th>Опис</th></tr></thead>
  <tbody>
    <tr>
      <td><code>allow</code><br/><em><a href="{{< ref "unconditional-decision-v1-authorization#UnconditionalDecision" >}}">UnconditionalDecision</a></em></td>
      <td>allow представляє безумовне рішення Allow. Має бути непорожнім, якщо type має значення "Allow"; в іншому разі поле має бути не встановленим.</td>
    </tr>
    <tr>
      <td><code>conditionsMap</code><br/><em><a href="{{< ref "conditions-map-v1-authorization#ConditionsMap" >}}">ConditionsMap</a></em></td>
      <td>conditionsMap представляє умовне рішення, змодельоване як мапа умов. Має бути непорожнім, якщо type має значення "ConditionsMap"; в іншому разі поле має бути не встановленим.</td>
    </tr>
    <tr>
      <td><code>deny</code><br/><em><a href="{{< ref "unconditional-decision-v1-authorization#UnconditionalDecision" >}}">UnconditionalDecision</a></em></td>
      <td>deny представляє безумовне рішення Deny. Має бути непорожнім, якщо type має значення "Deny"; в іншому разі поле має бути не встановленим.</td>
    </tr>
    <tr>
      <td><code>noOpinion</code><br/><em><a href="{{< ref "unconditional-decision-v1-authorization#UnconditionalDecision" >}}">UnconditionalDecision</a></em></td>
      <td>noOpinion представляє безумовне рішення NoOpinion. Має бути непорожнім, якщо type має значення "NoOpinion"; в іншому разі поле має бути не встановленим.</td>
    </tr>
    <tr>
      <td><code>type</code>&nbsp;<strong>*</strong><br/><em>string</em></td>
      <td>type описує тип рішення й функціонує як дискримінатор переліку.<br/><br/>Можливі значення enum:<br/> - <code>"Allow"</code> представляє безумовне рішення Allow.<br/> - <code>"ConditionsMap"</code> представляє рішення авторизатора, яке залежить від даних запиту, доступних пізніше в ланцюжку запиту, і на цьому етапі є умовним.<br/> - <code>"Deny"</code> представляє безумовне рішення Deny.<br/> - <code>"NoOpinion"</code> представляє безумовне рішення NoOpinion: авторизатор не має конкретного рішення щодо дозволу чи відхилення запиту, тому наступні авторизатори в ланцюжку обʼєднання можуть висловити свою думку.<br/> - <code>"Union"</code> — це тип рішення, остаточне рішення якого обчислюється впорядкованим списком підавторизаторів і їхніх окремих рішень. Рішення може представляти дерево, де Union є внутрішніми вузлами, а Deny, Allow, NoOpinion і ConditionsMap — листками, які відвідуються у порядку глибини.</td>
    </tr>
    <tr>
      <td><code>union</code><br/><em><a href="{{< ref "named-conditions-aware-decision-v1-authorization#NamedConditionsAwareDecision" >}}">NamedConditionsAwareDecision array</a></em></td>
      <td>union утворює впорядковане дерево рішень: Union є внутрішнім вузлом, а всі інші типи рішень — листками. Під час оцінювання листкові рішення обробляються в порядку глибини, доки не буде знайдено Allow або Deny. Порядок рішень має відповідати порядку авторизаторів в Union-authorizer для зрозумілості, а authorizerName є ключем мапи. Принаймні одне листкове рішення має бути типу ConditionsMap, інакше Union можна тривіально звести до одного Allow, Deny або NoOpinion. Union має містити принаймні один елемент, якщо type має значення "Union"; в іншому разі поле має бути не встановленим.</td>
    </tr>
  </tbody>
</table>
