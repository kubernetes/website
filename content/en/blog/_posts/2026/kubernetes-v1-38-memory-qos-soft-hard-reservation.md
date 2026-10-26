---
layout: blog
title: "Kubernetes v1.38: Soft and Hard Memory Reservation Policies for Memory QoS"
slug: kubernetes-v1-38-memory-qos-soft-hard-reservation
draft: true
author: >
  Qi Wang (Red Hat),
  Sohan Kunkerkar (Red Hat)
---

On behalf of SIG Node, we are pleased to announce that Kubernetes v1.38 adds
two node-wide memory reservation policies to Memory QoS: `Soft` and `Hard`.
They are available behind the new Alpha feature gate
`NodeMemoryReservationPolicy`, which is disabled by default.

Memory QoS uses cgroup v2 to protect container memory and optionally throttle
allocations. It
[graduated to Beta in v1.37](/blog/2026/09/14/kubernetes-v1-37-memory-qos-graduates-to-beta/).
The `MemoryQoS` gate remains enabled by default, but protection and throttling
still require explicit configuration.

## Why two more policies?

`TieredReservation` gives Guaranteed Pods hard protection (`memory.min`) and
Burstable Pods soft protection (`memory.low`). However, a workload can need
Guaranteed QoS without needing all of its memory protected from reclaim.

As discussed in
[kubernetes/kubernetes#140246](https://github.com/kubernetes/kubernetes/issues/140246)
and [kubernetes/kubernetes#137880](https://github.com/kubernetes/kubernetes/issues/137880),
hard protection can prevent page-cache reclaim, increasing OOM risk for
other Pods on the same node and, when memory requests equal limits
(`memory.min == memory.max`), for the protected container itself.

The new policies let operators choose protection independently of QoS class:

- `Soft` uses `memory.low` for Guaranteed and Burstable Pods, allowing page
  cache to be reclaimed under severe pressure without reducing requests or
  changing QoS class.
- `Hard` uses `memory.min` for both classes, extending hard protection to
  Burstable workloads that need memory protected from reclaim.

The choice still applies to every Pod on the node; individual Pods cannot opt
in or out.

## What's new in v1.38

To use `Soft` or `Hard`, enable both the `NodeMemoryReservationPolicy` and
`MemoryQoS` feature gates. Without `NodeMemoryReservationPolicy`, only `None`
and `TieredReservation` are accepted.

The kubelet maps each Pod's and container's memory request as follows:

| Policy | Guaranteed | Burstable |
| ------ | ---------- | --------- |
| `None` (default) | No protection | No protection |
| `TieredReservation` (Beta) | `memory.min` | `memory.low` |
| `Soft` (Alpha) | `memory.low` | `memory.low` |
| `Hard` (Alpha) | `memory.min` | `memory.min` |

These values protect actual memory usage up to the request.
`memory.min` prevents reclaim of protected memory.
`memory.low` allows reclaim when no unprotected memory can be reclaimed.

BestEffort Pods receive no direct protection. For ancestor cgroup settings, see
[configuring memory reservation](/docs/concepts/workloads/pods/pod-qos/#configuring-memory-reservation).

## Choosing between Soft and Hard

Choose `Soft` to protect memory while allowing reclaim under severe pressure.
Choose `Hard` when memory usage up to each Pod's request must remain protected
from reclaim, even under severe memory pressure.

With `Hard`, leave headroom between total requests and node capacity to reduce
OOM risk. If a container's memory request equals its limit, `memory.min` equals
`memory.max`, which can prevent page-cache reclaim and cause OOM kills. Include
headroom for page cache when sizing limits.

With the `memory_recursiveprot` mount option, BestEffort cgroups can inherit a
parent's unclaimed protection. This protection is hard under `Hard` and soft
under `Soft`; see
[BestEffort memory and `memory_recursiveprot`](/docs/concepts/workloads/pods/pod-qos/#memory-recursiveprot)
for details.

## How to enable

Use a Linux node with cgroup v2 and a supported container runtime; see
[system requirements](/docs/concepts/workloads/pods/pod-qos/#system-requirements).
To enable `Soft`, set both feature gates and the policy in the kubelet
configuration, then restart the kubelet:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
featureGates:
  MemoryQoS: true
  NodeMemoryReservationPolicy: true
memoryReservationPolicy: Soft
```

For `Hard`, change the policy to `memoryReservationPolicy: Hard`.

## Changing or rolling back

Restart the kubelet after changing `memoryReservationPolicy`, and recreate
affected Pods when enabling or changing protection. Existing Pod and container
cgroups keep their previous settings until recreated or resized in place.

Before disabling `NodeMemoryReservationPolicy`, set the policy to
`TieredReservation` or `None`. For complete steps, including cgroup cleanup
after using `Hard`, see the
[rollback instructions](/docs/concepts/workloads/pods/pod-qos/#disabling-or-rolling-back-memory-qos)
and [kubelet downgrade precautions](/docs/concepts/workloads/pods/pod-qos/#downgrading-the-kubelet).

## What's next

Per-Pod and per-container control remains future work, tracked in
[kubernetes/kubernetes#140246](https://github.com/kubernetes/kubernetes/issues/140246).

## How can I learn more?

- [KEP-2570: Memory QoS](https://kep.k8s.io/2570)
- [Memory QoS with cgroup v2](/docs/concepts/workloads/pods/pod-qos/#memory-qos-with-cgroup-v2)
- [Configuring memory reservation](/docs/concepts/workloads/pods/pod-qos/#configuring-memory-reservation)
- [NodeMemoryReservationPolicy feature gate](/docs/reference/command-line-tools-reference/feature-gates/#nodememoryreservationpolicy)
- [Pod Quality of Service Classes](/docs/concepts/workloads/pods/pod-qos/)
- [Linux kernel cgroups v2 documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)

## Getting involved

This feature is driven by
[SIG Node](https://www.kubernetes.dev/community/community-groups/sigs/node/). If
you are interested in contributing or have feedback, you can reach out through:

- Slack: [#sig-node](https://kubernetes.slack.com/messages/sig-node)
- [Mailing list](https://groups.google.com/forum/#!forum/kubernetes-sig-node)
- [SIG Node meetings](https://www.kubernetes.dev/community/community-groups/sigs/node/#meetings)

Please file bugs at
[kubernetes/kubernetes](https://github.com/kubernetes/kubernetes/issues) and
enhancement proposals at
[kubernetes/enhancements](https://github.com/kubernetes/enhancements/issues/2570).
