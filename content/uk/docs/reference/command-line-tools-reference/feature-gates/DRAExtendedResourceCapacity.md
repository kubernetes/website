---
title: DRAExtendedResourceCapacity
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Вмикає запити ємності для [розширених ресурсів, виділених за допомогою DRA](/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#extended-resource-capacity). `DeviceClass` може задавати `extendedResourceRequest.capacity`; планувальник копіює це значення до запитів ємності кожного запиту пристрою, який він створює для розширеного ресурсу цього `DeviceClass`. `Pod`, що запитує цей розширений ресурс, отримує фіксовану частку пристрою, який підтримує [споживну ємність](/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#consumable-capacity). Ця функціональна можливість залежить від функціональної можливості `DRAConsumableCapacity`.
