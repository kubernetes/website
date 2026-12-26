---
title: PortForwardWebsockets
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.30"
    toVersion: "1.30"
  - stage: beta
    defaultValue: true
    fromVersion: "1.31"
    toVersion: "1.37"
  - stage: stable
    locked: true
    defaultValue: true
    fromVersion: "1.38"
---
Дозволити потокове передавання WebSocket підпротоколу portforward (`port-forward`) від клієнтів, які запитують версію v2 (`v2.portforward.k8s.io`) підпротоколу.
