---
title: NetworkIsolatedPods
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Вмикає поле `podNetwork` у специфікації Podʼа. Pod, для якого задано `podNetwork: Isolated`, не підʼєднується до мережі Podʼів: він працює у власному мережевому просторі імен лише з інтерфейсом loopback і не має IP-адреси Podʼа. Докладніше див. [Ізольовані від мережі Pod](/docs/concepts/workloads/pods/#network-isolated-pods).
