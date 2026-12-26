---
title: DynamicContainers
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Дозволяє додавати й видаляти контейнери застосунку в запущеному Podʼі через його субресурс `dynamic`. Для цього також потрібно ввімкнути функціональні можливості `InPlacePodLevelResourcesVerticalScaling` і `NodeDeclaredFeatures`. Докладніше див. [Динамічні контейнери](/docs/concepts/workloads/pods/dynamic-containers/).
