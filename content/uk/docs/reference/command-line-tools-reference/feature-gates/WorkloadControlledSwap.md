---
title: WorkloadControlledSwap
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Дозволяє встановлювати обмеження swap для контейнерів і Podʼів за допомогою `resources.limits.swap`, змінювати ці обмеження без перезапуску та використовувати поведінку swap `WorkloadControlledSwap` у kubelet. Докладніше див. [Обмеження swap, керовані робочим навантаженням](/docs/concepts/cluster-administration/swap-memory-management/#workload-controlled-swap-limits).
