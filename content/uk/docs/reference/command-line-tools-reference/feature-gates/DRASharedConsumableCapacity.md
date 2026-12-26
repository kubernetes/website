---
title: DRASharedConsumableCapacity
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Вмикає кероване запитами споживання спільних лічильників.

Коли функціональну можливість увімкнено, драйвери DRA можуть визначати спільну ємність у межах батьківського ресурсу, яку повʼязані дочірні пристрої споживають під час кожного виділення. Планувальник веде облік, що запобігає сумарному перевиділенню ресурсів.

Потрібно також увімкнути функціональні можливості `DRAPartitionableDevices` і `DRAConsumableCapacity`. Див. [Спільна споживна ємність](/docs/concepts/resource-management/dynamic-resource-allocation/capacity-sharing/#consumable-capacity-shared), щоб ознайомитися з прикладами конфігурації та стану виділення.
