---
title: KubeAPIServerWorkloadsTrust
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Змушує `kube-apiserver` використовувати `ClusterTrustBundle` з підписувачем `kubernetes.io/kube-apiserver-serving`, коли він передає навантаженням набір довірених сертифікатів для сертифіката обслуговування `kube-apiserver`. Цей набір додається замість `ConfigMap` `kube-root-ca.crt` до автоматично змонтованих томів `ServiceAccount`.
