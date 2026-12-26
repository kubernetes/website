---
title: ReloadKubeletClientCAFile
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: beta
    defaultValue: true
    fromVersion: "1.36"
---
Дозволяє kubelet відстежувати файл центру сертифікації клієнта (CA), який він використовує для автентифікації запитів до своєї HTTPS-точки доступу, і застосовувати зміни з цього файла без перезапуску.
