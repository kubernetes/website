---
title: InPlacePodVerticalScalingExclusiveCPUs
content_type: feature_gate
_build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.32"
---

<!--
Enables in-place CPU resizing for containers in Guaranteed Pods that use
exclusive CPUs allocated by the static CPU manager policy.
Requires the static CPU manager policy on the node.
The feature is implemented starting with v1.38. Versions v1.32 to v1.37 have
this feature gate, but do not implement the feature.
-->
为使用静态 CPU 管理器策略所分配的独占 CPU 的 Guaranteed Pod 中的容器启用原地 CPU 调整。
要求节点使用静态 CPU 管理器策略。
此特性从 v1.38 开始实现。v1.32 至 v1.37 具有此特性门控，但并未实现此特性。
