---
title: HPAOptimizedSelectorStore
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: beta
    defaultValue: true
    fromVersion: "1.37"
---
Використовує оптимізоване сховище селекторів у контролері HorizontalPodAutoscaler, щоб виявляти обʼєкти HorizontalPodAutoscaler, селектори яких перетинаються.
