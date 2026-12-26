---
title: KubeServingCertificatesSigner
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Додає підписувача `kubernetes.io/service-serving` для сертифікатів обслуговування Pod/Service. Podʼи можуть запитувати сертифікати обслуговування в цього підписувача за допомогою проєкційного тому `podCertificate`.
