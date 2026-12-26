---
title: DRADeviceBindingConditions
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.34"
    toVersion: "1.35"
  - stage: beta
    defaultValue: true
    fromVersion: "1.36"
    toVersion: "1.37"
  - stage: stable
    defaultValue: true
    fromVersion: "1.38"
---

Дозволяє підтримку [умов привʼязування пристроїв](/docs/concepts/resource-management/dynamic-resource-allocation/how-dra-works/#device-binding-conditions) у полях, повʼязаних із {{< glossary_tooltip text="DRA" term_id="dra" >}}. Це дає змогу ретельно перевіряти готовність пристроїв і виконувати їх приєднання перед етапом привʼязування.
