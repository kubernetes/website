---
title: PodGroupPreemptionPolicy
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.37"
    toVersion: "1.37"
removed: true
---

Вмикає підтримку поля `preemptionPolicy` в [API PodGroup](/docs/concepts/workloads/podgroup-api/), [API CompositePodGroup](/docs/concepts/workloads/compositepodgroup-api/) та [API Workload](/docs/concepts/workloads/workload-api/). Цю функціональну можливість вилучено у v1.38 і обʼєднано з функціональною можливістю [`GenericWorkload`](/docs/reference/command-line-tools-reference/feature-gates/#GenericWorkload) (а для CompositePodGroup — із [`CompositePodGroup`](/docs/reference/command-line-tools-reference/feature-gates/#CompositePodGroup)).

Коли увімкнено, якщо PodGroup має `preemptionPolicy: Never`, він не виконує витіснення з урахуванням робочого навантаження.
