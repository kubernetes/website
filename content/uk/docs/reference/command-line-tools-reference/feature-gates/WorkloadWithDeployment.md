---
title: WorkloadWithDeployment
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Вмикає створення контролерами Deployment і ReplicaSet обʼєктів Workload та PodGroup на основі конфігурації `.spec.scheduling` у Deployment. Якщо `.spec.scheduling` не задано, обʼєкти Workload і PodGroup не створюються. Докладніше див. [Автоматичне керування PodGroup](/docs/concepts/workloads/controllers/deployment/#automatic-podgroup-management).
