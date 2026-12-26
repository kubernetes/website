---
title: WatchListClientConcurrentDecoding
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: beta
    defaultValue: true
    fromVersion: "1.38"
---
Дозволяє `client-go` паралельно декодувати обʼєкти у [відповідях WatchList](/docs/reference/using-api/api-concepts/#streaming-lists), зберігаючи порядок подій.
