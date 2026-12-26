---
title: PreferSameTrafficDistribution
content_type: feature_gate

build:
  list: never
  render: false

stages:
- stage: alpha
  defaultValue: false
  fromVersion: "1.33"
  toVersion: "1.33"
- stage: beta
  defaultValue: true
  fromVersion: "1.34"
  toVersion: "1.34"
- stage: stable
  defaultValue: true
  locked: true
  fromVersion: "1.35"
  toVersion: "1.38"
removed: true
---
Дозволяє використовувати значення `PreferSameZone` та `PreferSameNode` у полі Service [`trafficDistribution`](/docs/reference/networking/virtual-ips/#traffic-distribution).
