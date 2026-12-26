---
title: PodFailurePolicyName
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Дозволяє задавати необовʼязкове поле `name` для правил у `.spec.podFailurePolicy.rules` обʼєкта Job. Коли правило з назвою та дією `FailJob` спричиняє невдале завершення Job, контролер Job додає назву правила до повідомлення умови збою Job, залишаючи причину умови як `PodFailurePolicy`. Докладніше див. [Назви правил політики збоїв Pod](/docs/concepts/workloads/controllers/job/#pod-failure-policy-rule-names).
