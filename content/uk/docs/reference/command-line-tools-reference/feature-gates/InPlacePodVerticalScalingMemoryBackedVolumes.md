---
title: InPlacePodVerticalScalingMemoryBackedVolumes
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
Вмикає вертикальне масштабування на місці для обмежень розміру томів `emptyDir` на основі памʼяті. Докладніше див. [Зміна розміру томів emptyDir на основі памʼяті](/docs/tasks/configure-pod-container/resize-container-resources/#resizing-memory-backed-emptydir-volumes).
