---
title: InPlacePodVerticalScalingSchedulerPreemption
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.37"
    toVersion: "1.37"
  - stage: beta
    defaultValue: true
    fromVersion: "1.38"
---
Вмикає витіснення планувальником Podʼів із нижчим пріоритетом для виконання відкладених запитів на зміну розміру Podʼів на місці. Докладніше див. [Витіснення для зміни розміру Podʼа на місці](/docs/concepts/scheduling-eviction/pod-priority-preemption/#preemption-for-in-place-pod-resize).
