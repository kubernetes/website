---
title: CgroupNamespacesSupport
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"

---
Вмикання підтримки простору імен cgroup для контейнерів.
