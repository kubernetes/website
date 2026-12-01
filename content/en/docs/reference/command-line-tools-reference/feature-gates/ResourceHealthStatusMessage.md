---
title: ResourceHealthStatusMessage
content_type: feature_gate
_build:
  list: never
  render: false

stages:
  - stage: beta
    defaultValue: true
    fromVersion: "1.36"
---
Enable the `message` field to the entries of `allocatedResourcesStatus` in a container status
associated with a _dynamic resource allocation_.
This provides API clients
with extra human-readable details about the health of each assigned device.
