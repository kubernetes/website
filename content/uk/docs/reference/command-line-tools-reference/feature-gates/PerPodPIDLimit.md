---
title: PerPodPIDLimit
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Дозволяє встановлювати обмеження кількості ідентифікаторів процесів (PID) на рівні Podʼа за допомогою `spec.resources.limits.pids`. Якщо на вузлі задано додатне значення `podPidsLimit`, kubelet застосовує до cgroup Podʼа менше з обмежень `podPidsLimit` вузла та обмеження Podʼа; якщо задано `podPidsLimit: -1` (обмеження вузла немає), безпосередньо застосовується обмеження Podʼа. Вузли мають використовувати cgroup v2. `pids` — це ресурс, для якого можна задавати лише обмеження (`requests.pids` не дозволено); він не впливає на клас QoS Podʼа або його планування. Докладніше див. [Обмеження PID на рівні Pod](/docs/concepts/policy/pid-limiting/#per-pod-pid-limits).
