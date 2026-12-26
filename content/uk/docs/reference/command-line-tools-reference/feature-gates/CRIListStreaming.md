---
title: CRIListStreaming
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
    defaultValue: true
    fromVersion: "1.38"
---
Дозволяє потокові RPC для операцій list CRI (`ListContainers`, `ListPodSandbox`, `ListImages`). Коли увімкнено, kubelet використовує серверні потокові RPC (наприклад, `StreamContainers`, `StreamPodSandboxes`), які дозволяють середовищу виконання контейнерів розділяти результати на кілька відповідей, що дає змогу кожному повідомленню залишатися в межах ліміту 16 МіБ, установленого бібліотекою клієнта CRI. Це дозволяє отримувати список контейнерів на вузлах із тисячами контейнерів без збоїв. Якщо середовище виконання контейнерів не підтримує потокові RPC, kubelet повертається до унарних RPC.
