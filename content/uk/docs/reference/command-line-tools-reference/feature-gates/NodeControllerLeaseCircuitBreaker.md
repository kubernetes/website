---
title: NodeControllerLeaseCircuitBreaker
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: beta
    defaultValue: true
    fromVersion: "1.37"
---
Змушує контролер життєвого циклу вузлів перевіряти, чи справді застарів обʼєкт Lease вузла, перш ніж позначити вузол як несправний.
