---
api_metadata:
  apiVersion: "scheduling.k8s.io/v1"
  import: "k8s.io/api/scheduling/v1"
  kind: "WorkloadPodGroupSchedulingPolicy"
content_type: "api_reference"
description: "WorkloadPodGroupSchedulingPolicy defines the scheduling policy for a group of pods managed by a workload controller. Exactly one policy must be set."
title: "WorkloadPodGroupSchedulingPolicy"
weight: 780
auto_generated: true
---

<!--
The file is auto-generated from the Go source code of the component using a generic
[generator](https://github.com/kubernetes-sigs/reference-docs/). To learn how
to generate the reference documentation, please read
[Contributing to the reference documentation](/docs/contribute/generate-ref-docs/).
To update the reference content, please follow the
[Contributing upstream](/docs/contribute/generate-ref-docs/contribute-upstream/)
guide. You can file document formatting bugs against the
[reference-docs](https://github.com/kubernetes-sigs/reference-docs/) project.
-->


`apiVersion: scheduling.k8s.io/v1`

`import "k8s.io/api/scheduling/v1"`


## WorkloadPodGroupSchedulingPolicy {#WorkloadPodGroupSchedulingPolicy}

WorkloadPodGroupSchedulingPolicy defines the scheduling policy for a group of pods managed by a workload controller. Exactly one policy must be set.

<hr>

<table>
  <thead><tr><th>Field</th><th>Description</th></tr></thead>
  <tbody>
    <tr>
      <td><code>basic</code><br/><em><a href="{{< ref "workload-pod-group-basic-scheduling-policy-v1-scheduling#WorkloadPodGroupBasicSchedulingPolicy" >}}">WorkloadPodGroupBasicSchedulingPolicy</a></em></td>
      <td>basic specifies that standard, pod-by-pod Kubernetes scheduling behavior should be used.</td>
    </tr>
    <tr>
      <td><code>gang</code><br/><em><a href="{{< ref "workload-pod-group-gang-scheduling-policy-v1-scheduling#WorkloadPodGroupGangSchedulingPolicy" >}}">WorkloadPodGroupGangSchedulingPolicy</a></em></td>
      <td>gang specifies all-or-nothing scheduling semantics.</td>
    </tr>
  </tbody>
</table>
















