---
title: TranslateStreamCloseWebsocketRequests
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.29"
    toVersion: "1.29"
  - stage: beta
    defaultValue: true
    fromVersion: "1.30"
    toVersion: "1.37"
  - stage: stable
    locked: true
    defaultValue: true
    fromVersion: "1.38"
---

Дозволити WebSocket стримінг підпротоколу віддалених команд (`exec`, `cp`, `attach`) від клієнтів, які запитують версію 5 (v5) підпротоколу.
