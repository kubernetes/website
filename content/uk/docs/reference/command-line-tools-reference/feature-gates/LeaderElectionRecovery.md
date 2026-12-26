---
title: LeaderElectionRecovery
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Дозволяє `kube-controller-manager` продовжувати роботу, якщо йому не вдалося поновити Lease виборів лідера, замість того щоб завершувати роботу. До успішного поновлення Lease контролери не можуть записувати дані через API. Прапорець `--leader-elect-recovery-deadline` обмежує час, протягом якого компонент намагатиметься поновити Lease, перш ніж завершити роботу. Докладніше див. [Відновлення після втрати лідерства](/docs/concepts/architecture/leases/#leader-election-recovery).
