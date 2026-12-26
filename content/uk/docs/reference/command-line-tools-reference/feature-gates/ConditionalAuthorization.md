---
title: ConditionalAuthorization
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Дозволяє авторизаторам повертати умовні відповіді, у яких остаточне рішення про авторизацію залежить від вмісту запиту до API або збереженого обʼєкта. Докладніше див. [Умовна авторизація](/docs/reference/access-authn-authz/authorization/#conditional-authorization).
