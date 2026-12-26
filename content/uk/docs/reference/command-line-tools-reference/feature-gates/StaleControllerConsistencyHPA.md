---
title: StaleControllerConsistencyHPA
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: beta
    defaultValue: true
    fromVersion: "1.37"
---
Вмикає в контролері HorizontalPodAutoscaler поведінку, що забезпечує врахування попередніх записів до API-сервера перед продовженням узгодження того самого обʼєкта HorizontalPodAutoscaler. Це запобігає некоректним або зайвим оновленням HorizontalPodAutoscaler через застарілі дані в кеші.
