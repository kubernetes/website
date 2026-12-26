---
title: CloudNodeAdditionalLabelsReconciliation
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.38"
---
Вмикає періодичне узгодження додаткових міток вузлів, наданих провайдером, у компонентах Cloud Controller Manager, які використовують спільний контролер вузлів із бібліотеки Kubernetes `k8s.io/cloud-provider`. Провайдери надають ці мітки через `InstanceMetadata.AdditionalLabels`. Докладніше див. [Узгодження додаткових міток вузлів](/docs/concepts/architecture/cloud-controller/#reconcile-additional-node-labels).
