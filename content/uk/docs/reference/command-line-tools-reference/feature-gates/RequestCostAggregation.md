---
title: RequestCostAggregation
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Дозволяє `kube-apiserver` передавати метрики навантаження точки доступу Open Request Cost Aggregation (ORCA) (`cpu_utilization` і `rps_fractional`) у заголовках HTTP-відповідей, якщо задано `--enable-endpoint-load-metrics` і upstream-балансувальник навантаження узгодив їх використання. Докладніше див. [Балансування навантаження з урахуванням ваги для kube-apiserver](/docs/concepts/cluster-administration/weighted-load-balancing/).
