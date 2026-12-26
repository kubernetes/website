---
title: ConsistentGetFromCache
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: beta
    defaultValue: true
    fromVersion: "1.38"
---
Дозволяє `kube-apiserver` обслуговувати узгоджені запити **get** (коли `resourceVersion` не задано) та читати внутрішній стан обʼєктів під час повторних спроб запису й видалення з оптимістичним контролем паралельного доступу з кешу Watch, а не безпосередньо з etcd. Потрібна версія etcd зі сповіщеннями про прогрес Watch (`v3.4.31+`, `v3.5.13+` або новіша); якщо кеш Watch не готовий, час очікування вичерпано або ресурс використовує трансформатор значень сховища, наприклад шифрування даних у сховищі, запит виконується до etcd.

Докладніше див. документацію Kubernetes про [семантику **get** і **list**](/docs/reference/using-api/api-concepts/#semantics-for-get-and-list) та [узгоджені читання й відновлення після конфліктів запису з кешу Watch](/docs/reference/using-api/api-concepts/#consistent-get-from-cache).
