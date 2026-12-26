---
title: NodeMemoryReservationPolicy
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Вмикає значення `Soft` і `Hard` для поля конфігурації kubelet `memoryReservationPolicy`. Політика `Soft` захищає запити до памʼяті за допомогою `memory.low`, а політика `Hard` — за допомогою `memory.min`. Для цієї функціональної можливості потрібно ввімкнути `MemoryQoS`. Докладніше див. [QoS памʼяті з cgroup v2](/docs/concepts/workloads/pods/pod-qos/#memory-qos-with-cgroup-v2).
