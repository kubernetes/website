---
title: DRAPartitionableDevicesType
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.37"
---
Вмикає поле `PartitionTypeAttribute` у ResourceSlices, яке додає до [подільного](/docs/concepts/resource-management/dynamic-resource-allocation/capacity-sharing/#partitionable-devices) пулу ресурсів типізоване зведене представлення розділів [ResourcePoolStatusRequest](/docs/concepts/resource-management/dynamic-resource-allocation/dra-observability/#resource-pool-partition-summary). Поле називає атрибут пристрою (наприклад, профіль MIG), значення якого групує кожен тип розділу, щоб ResourcePoolStatusRequest міг повідомляти, скільки пристроїв кожного типу розділу все ще доступні для розподілу. Для цього потрібно ввімкнути функціональну можливість [`DRAResourcePoolStatus`](/docs/reference/command-line-tools-reference/feature-gates/#DRAResourcePoolStatus).
