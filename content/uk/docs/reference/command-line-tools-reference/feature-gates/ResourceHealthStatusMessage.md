---
title: ResourceHealthStatusMessage
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: beta
    defaultValue: true
    fromVersion: "1.36"
---
Вмикає поле `message` у записах `allocatedResourcesStatus` у статусі контейнера, повʼязаних із _динамічним виділенням ресурсів_. Це надає клієнтам API додаткові зрозумілі людині відомості про справність кожного призначеного пристрою.
