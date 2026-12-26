---
title: NFTablesNetlink
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: beta
    defaultValue: true
    fromVersion: "1.37"
---
Дозволяє `kube-proxy` у режимі `nftables` виконувати операції з `nftables` безпосередньо через `netlink`, замість запуску інструмента командного рядка `nft`.
