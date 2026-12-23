---
layout: blog
title: "Kueue Now Works with Karpenter: Capacity-Aware Admission with CapacityBuffers"
date: 2026-12-08T10:00:00-08:00
slug: kueue-karpenter-capacitybuffers
author: >
  [Jigisha Patil](https://github.com/jigisha620) (Amazon)
---

Many teams run batch and AI/ML workloads on clusters that grow and shrink with demand.
[Kueue](https://kueue.sigs.k8s.io/) decides when those workloads can start,
and an autoscaler such as [Karpenter](https://karpenter.sh/) adds the nodes they need.
Until now, Kueue could admit a job before Karpenter had the nodes for it, because Kueue had no way to ask Karpenter for capacity and wait until it was ready.

Kueue v0.21 adds a [CapacityBuffer admission check](https://kueue.sigs.k8s.io/docs/concepts/admission_check/capacity_buffer/), an alpha feature that closes this gap.
Kueue now asks the autoscaler for capacity through the
[CapacityBuffer](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler/apis/capacitybuffer) API,
which Karpenter supports, and admits a workload only after Karpenter reports that it has room for it.

## Quota is not capacity

Kueue admits a workload when its ClusterQueue has enough quota for it.
Quota is a budget: it says how much CPU, GPUs, or other resources a team may use, not how many nodes exist right now.
On a cluster that scales with demand, the nodes for that quota may not exist yet.
For example, a team can have quota for 16 GPUs while the cluster has no GPU nodes at all, because they are only added when needed.

When Kueue admits such a workload, the job starts and creates its Pods, but there is nowhere to run them yet.
The Pods stay `Pending` until the new nodes are ready, and while they wait, the workload holds quota that other workloads in the queue could have used.
For a distributed training job, whose workers only make progress together, it is worse: the workers that start first sit idle on expensive accelerators until the nodes for the other workers are ready.

Kueue already solves this for [Cluster Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler)
with the [ProvisioningRequest admission check](https://kueue.sigs.k8s.io/docs/concepts/admission_check/provisioning_request/):
Kueue asks Cluster Autoscaler for the capacity and admits the workload once it is provisioned.
Karpenter does not implement ProvisioningRequest, so clusters that use Karpenter had no way to make Kueue wait for capacity.
The CapacityBuffer admission check brings the same idea to Karpenter.

## How it works

A CapacityBuffer asks an autoscaler to keep room in the cluster for a number of Pods with a given shape.
The CapacityBuffer admission check uses it to make Kueue wait for capacity:

1. Kueue reserves quota for the workload, as usual.
2. Kueue creates a CapacityBuffer for the workload's Pods.
3. Karpenter sees the [CapacityBuffer](https://karpenter.sh/docs/concepts/capacitybuffers/) and tries to make room for the Pods, adding nodes if needed.
4. Once Karpenter reports that the buffer has room, Kueue admits the workload, and the job starts on that capacity.
   If the capacity does not arrive before the configured timeout, Kueue releases the quota so other workloads can use it,
   puts the workload back in the queue, and tries again later.

The [CapacityBuffer admission check documentation](https://kueue.sigs.k8s.io/docs/concepts/admission_check/capacity_buffer/) describes the details,
such as which parts of a workload get a CapacityBuffer and the states the check goes through.

## Getting started

You need Kueue v0.21 or later, with the alpha APIs installed and the `CapacityBufferACC` feature gate
[enabled](https://kueue.sigs.k8s.io/docs/concepts/admission_check/capacity_buffer/#enable-the-capacitybuffer-admission-check),
and Karpenter v1.14 or later, with its alpha `CapacityBuffer`
[feature gate](https://karpenter.sh/docs/reference/settings/#feature-gates) enabled.

The setup is small. A CapacityBufferConfig says which resources need capacity first and how long to wait for it:

```yaml
apiVersion: kueue.x-k8s.io/v1alpha1
kind: CapacityBufferConfig
metadata:
  name: capacity-buffer-config
spec:
  managedResources:
  - nvidia.com/gpu
  timeoutSeconds: 600
```

`timeoutSeconds` is optional. If it is unset, Kueue waits for the capacity without a limit.
Set it long enough to cover how long new nodes take to start in your cluster.

An AdmissionCheck with the `kueue.x-k8s.io/capacity-buffer` controller refers to it, and a ClusterQueue lists that AdmissionCheck.
From then on, Kueue waits for Karpenter's capacity before it admits workloads that request GPUs from that ClusterQueue.
The [documentation](https://kueue.sigs.k8s.io/docs/concepts/admission_check/capacity_buffer/) has the complete setup and an example Job.

## What's next

The CapacityBuffer admission check is alpha, and the [documentation](https://kueue.sigs.k8s.io/docs/concepts/admission_check/capacity_buffer/#limitations) lists its current limitations.
Upstream work on CapacityBuffers would improve the integration:

- Today, Kueue deletes a workload's CapacityBuffer once the workload's Pods are created.
  [Capped CapacityBuffers](https://github.com/kubernetes/autoscaler/issues/9774) would let the autoscaler count the workload's own Pods against the buffer,
  so Kueue could keep the buffer for as long as the workload runs.
- Each autoscaler currently reports CapacityBuffer status in its own way, and Karpenter's can say that a buffer has room while its new nodes are still starting.
  A common status condition across autoscalers would report capacity only on nodes that are ready to run Pods,
  so Kueue could read the same signal from any autoscaler that implements CapacityBuffers.
- Karpenter does not yet report whether missing capacity is only temporarily unavailable or cannot be provisioned at all,
  so Kueue cannot decide whether a workload should keep waiting or be rejected, and waits until the timeout.
  A [signal for capacity that cannot be provisioned](https://github.com/kubernetes-sigs/karpenter/issues/3223) would let Kueue reject such workloads instead of waiting.

## Get involved

The design is described in [KEP-5133](https://github.com/kubernetes-sigs/kueue/tree/main/keps/5133-capacity-buffer-support).
If you try the feature, feedback is very welcome, whether it works well for you or you run into problems.
You can share it in the [Kueue](https://github.com/kubernetes-sigs/kueue/issues)
or [Karpenter](https://github.com/kubernetes-sigs/karpenter/issues) repositories,
or in the [#wg-batch](https://kubernetes.slack.com/messages/wg-batch)
or [#karpenter](https://kubernetes.slack.com/archives/C02SFFZSA2K) channels on Kubernetes Slack.
