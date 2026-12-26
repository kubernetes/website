---
title: SchedulerPreQueueingHints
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
Вмикає [PreQueueingHint](/docs/concepts/scheduling-eviction/scheduling-framework/#prequeueinghint) у планувальнику. Це дозволяє втулку обмежити перевірки [QueueingHint](/docs/concepts/scheduling-eviction/scheduling-framework/#queueinghint) для події кластера лише тими Podʼами, які не вдалося запланувати й на які ця подія може вплинути.
