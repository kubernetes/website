---
title: PLEGOnDemandRelist
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: beta
    defaultValue: true
    fromVersion: "1.36"
    toVersion: "1.36"
  - stage: stable
    locked: true
    defaultValue: true
    fromVersion: "1.37"
---
Дозволяє kubelet за потреби просити свій генератор подій життєвого циклу Pod (PLEG) повторно отримувати перелік для окремого Podʼа на додачу до періодичного повторного переліку всіх Podʼів.

Удосконалений механізм зменшує затримку, з якою kubelet виявляє зміни, внесені ним до Podʼа через середовище виконання контейнерів.
