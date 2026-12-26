---
title: TopologyAwareWorkloadScheduling
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.36"
    toVersion: "1.37"
  - stage: beta
    defaultValue: false
    fromVersion: "1.38"
---
Вмикає топологічно-орієнтоване планування для робочих навантажень.
