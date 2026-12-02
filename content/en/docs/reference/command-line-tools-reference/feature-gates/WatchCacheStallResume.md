---
title: WatchCacheStallResume
content_type: feature_gate
_build:
  list: never
  render: false

stages:
  - stage: beta
    defaultValue: true
    fromVersion: "1.38"
---
Enables the `kube-apiserver` watch cache to pause slow watchers when their
buffers are full and resume them from the watch cache event history once they
drain, instead of force-closing the watch connection. A stalled watch ends with
a `410 Gone` error only if its position ages out of the watch cache history.

This behavior is controlled solely by `kube-apiserver` and cannot be configured
by watch clients; it does not change functional watch semantics. It is enabled
by default to isolate healthy watchers from slow ones and reduce watch reconnect
storms during transient client stalls or write bursts. Cluster administrators
may wish to disable this feature gate if they need to revert to terminating
stalled watchers immediately when their buffers fill.
