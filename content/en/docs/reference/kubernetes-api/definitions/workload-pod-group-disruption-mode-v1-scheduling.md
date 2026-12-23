---
api_metadata:
  apiVersion: "scheduling.k8s.io/v1"
  import: "k8s.io/api/scheduling/v1"
  kind: "WorkloadPodGroupDisruptionMode"
content_type: "api_reference"
description: "WorkloadPodGroupDisruptionMode defines how individual pods within a group can be disrupted. Exactly one mode must be set."
title: "WorkloadPodGroupDisruptionMode"
weight: 740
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


## WorkloadPodGroupDisruptionMode {#WorkloadPodGroupDisruptionMode}

WorkloadPodGroupDisruptionMode defines how individual pods within a group can be disrupted. Exactly one mode must be set.

<hr>

<table>
  <thead><tr><th>Field</th><th>Description</th></tr></thead>
  <tbody>
    <tr>
      <td><code>all</code><br/><em><a href="{{< ref "workload-pod-group-all-disruption-mode-v1-scheduling#WorkloadPodGroupAllDisruptionMode" >}}">WorkloadPodGroupAllDisruptionMode</a></em></td>
      <td>all specifies that all pods in the group must be disrupted together.</td>
    </tr>
    <tr>
      <td><code>single</code><br/><em><a href="{{< ref "workload-pod-group-single-disruption-mode-v1-scheduling#WorkloadPodGroupSingleDisruptionMode" >}}">WorkloadPodGroupSingleDisruptionMode</a></em></td>
      <td>single specifies that pods can be disrupted independently from each other.</td>
    </tr>
  </tbody>
</table>
















