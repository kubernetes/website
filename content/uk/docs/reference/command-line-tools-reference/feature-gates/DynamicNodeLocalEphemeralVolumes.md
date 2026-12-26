---
title: DynamicNodeLocalEphemeralVolumes
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Дозволяє динамічно додавати й видаляти ефемерні томи, розташовані на вузлі (`configMap`, `secret`, `projected`, `emptyDir` та `image`), у запущених Podʼах за допомогою субресурсу `/dynamic` Podʼа. Докладніше див. [Динамічне додавання та видалення ефемерних томів](/docs/tasks/configure-pod-container/configure-dynamic-volumes/).
