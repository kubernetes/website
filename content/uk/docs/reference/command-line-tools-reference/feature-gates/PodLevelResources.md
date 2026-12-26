---
title: PodLevelResources
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.32"
    toVersion: "1.33"
  - stage: beta
    defaultValue: true
    fromVersion: "1.34"
    toVersion: "1.37"
  - stage: stable
    defaultValue: true
    locked: true
    fromVersion: "1.38"
---

Вмикає _Pod level resources_: можливість визначати запити та ліміти ресурсів на рівні Podʼа, а не лише для контейнерів.
