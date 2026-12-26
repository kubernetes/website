---
title: CSIControllerGetNodeInfo
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Дозволяє драйверам CSI повідомляти топологію вузла та обмеження на приєднання томів зі свого контролера, а не з кожного вузла. Вмикає поле `spec.driverRegistrations` у CSINode. Докладніше див. [Інформація про вузол на стороні контролера](/docs/concepts/storage/storage-limits/#controller-side-node-information).
