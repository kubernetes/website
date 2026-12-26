---
title: DRAPreemption
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Дозволяє `kube-scheduler` витісняти Podʼи з нижчим пріоритетом, які використовують пристрої динамічного виділення ресурсів (DRA), чекати на деалокацію `ResourceClaim` витіснених Podʼів і резервувати вивільнені пристрої для Podʼа, визначеного як витіснювач. Докладніше див. розділ [Витіснення](/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#preemption) у документації з динамічного виділення ресурсів.
