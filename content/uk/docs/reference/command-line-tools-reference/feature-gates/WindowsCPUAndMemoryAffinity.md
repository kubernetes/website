---
title: WindowsCPUAndMemoryAffinity
content_type: feature_gate

build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.32"
    toVersion: "1.37"
  - stage: beta
    defaultValue: true
    fromVersion: "1.38"
---

Додає підтримку спорідненості CPU та памʼяті до вузлів Windows за допомогою [CPUManager](/docs/tasks/administer-cluster/cpu-management-policies/#windows-support), [MemoryManager](/docs/tasks/administer-cluster/memory-manager/#windows-support) та [менеджера топології](/docs/tasks/administer-cluster/topology-manager/#windows-support).
