---
api_metadata:
  apiVersion: "scheduling.k8s.io/v1beta1"
  import: "k8s.io/api/scheduling/v1beta1"
  kind: "WorkloadReference"
content_type: "api_reference"
description: "WorkloadReference references the Workload object together with the template that was used to create a particular PodGroup."
title: "WorkloadReference"
weight: 800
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


`apiVersion: scheduling.k8s.io/v1beta1`

`import "k8s.io/api/scheduling/v1beta1"`


## WorkloadReference {#WorkloadReference}

WorkloadReference references the Workload object together with the template that was used to create a particular PodGroup.

<hr>

<table>
  <thead><tr><th>Field</th><th>Description</th></tr></thead>
  <tbody>
    <tr>
      <td><code>templateName</code>&nbsp;<strong>*</strong><br/><em>string</em></td>
      <td>templateName is the name of a template within the Workload object that was used to create a pod group. It must be a DNS label. This field is required.</td>
    </tr>
    <tr>
      <td><code>workloadName</code>&nbsp;<strong>*</strong><br/><em>string</em></td>
      <td>workloadName is the name of the Workload object that contains a template that was used when creating a pod group. It must be a DNS name. This field is required.</td>
    </tr>
  </tbody>
</table>
















