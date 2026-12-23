---
title: MemoryManagerDriftTolerance
content_type: feature_gate
_build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.39"
---
Enable use of the `memory-drift-tolerance`
[policy option](/docs/tasks/administer-cluster/memory-manager/#policy-option-memory-drift-tolerance)
of the memory manager `Static` policy on Linux nodes.

With the option set to `auto` or
to a quantity, the kubelet tolerates a bounded change of the memory
reported for a NUMA node across a restart (for example after a reboot) instead
of failing to start because the persisted memory manager state no longer matches
the machine exactly.
