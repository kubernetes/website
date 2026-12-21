---
title: GitRepoVolumeDriver
content_type: feature_gate
_build:
  list: never
  render: false

stages:
  - stage: deprecated
    defaultValue: false
    fromVersion: "1.33"
    toVersion: "1.35"
  - stage: deprecated
    defaultValue: false
    locked: true
    fromVersion: "1.36"
    toVersion: "1.38"

removed: true
---
This controls if the `gitRepo` volume plugin is supported or not.
