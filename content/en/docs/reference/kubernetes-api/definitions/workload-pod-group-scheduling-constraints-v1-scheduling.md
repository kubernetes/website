---
api_metadata:
  apiVersion: "scheduling.k8s.io/v1"
  import: "k8s.io/api/scheduling/v1"
  kind: "WorkloadPodGroupSchedulingConstraints"
content_type: "api_reference"
description: "WorkloadPodGroupSchedulingConstraints defines leaf-level scheduling constraints, such as topology."
title: "WorkloadPodGroupSchedulingConstraints"
weight: 770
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


## WorkloadPodGroupSchedulingConstraints {#WorkloadPodGroupSchedulingConstraints}

WorkloadPodGroupSchedulingConstraints defines leaf-level scheduling constraints, such as topology.

<hr>

<table>
  <thead><tr><th>Field</th><th>Description</th></tr></thead>
  <tbody>
    <tr>
      <td><code>topology</code><br/><em><a href="{{< ref "workload-topology-constraint-v1-scheduling#WorkloadTopologyConstraint" >}}">WorkloadTopologyConstraint array</a></em></td>
      <td>topology specifies desired topological placements for all pods within the pod group. If unset, no topology placement is requested.</td>
    </tr>
  </tbody>
</table>
















