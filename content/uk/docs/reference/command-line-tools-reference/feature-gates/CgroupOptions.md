---
title: CgroupOptions
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"

---
Вмикає поле `cgroupOptions` у `securityContext` контейнера. Це поле визначає, чи монтує середовище виконання контейнера файлову систему cgroup лише для читання чи з можливістю запису для цього контейнера. Див. [Налаштування параметрів cgroup для контейнера](/docs/tasks/configure-pod-container/security-context/#cgroupoptions).
