---
api_metadata:
  apiVersion: "authorization.k8s.io/v1"
  import: "k8s.io/api/authorization/v1"
  kind: "Condition"
content_type: "api_reference"
description: "Condition represents a single authorization condition to be evaluated against data available later in the request chain, e.g. objects available in admission."
title: "Condition"
weight: 100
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


`apiVersion: authorization.k8s.io/v1`

`import "k8s.io/api/authorization/v1"`


## Condition {#Condition}

Condition represents a single authorization condition to be evaluated against data available later in the request chain, e.g. objects available in admission.

<hr>

<table>
  <thead><tr><th>Field</th><th>Description</th></tr></thead>
  <tbody>
    <tr>
      <td><code>condition</code><br/><em>string</em></td>
      <td>condition returns a string encoding of the condition to be evaluated. It is a pure, deterministic function from ConditionsData to a boolean (or error). Might or might not be human-readable. Optional, if the ID alone is enough for the authorizer to know how to evaluate the condition.</td>
    </tr>
    <tr>
      <td><code>description</code><br/><em>string</em></td>
      <td>description is an optional human-friendly description that can be shown as an error message or for debugging. Optional.</td>
    </tr>
    <tr>
      <td><code>id</code>&nbsp;<strong>*</strong><br/><em>string</em></td>
      <td>id uniquely identifies this condition within the scope of the authorizer that authored it and ConditionsMap it is part of. Validated as a Kubernetes label key. Any domain of form *.k8s.io or *.kubernetes.io is reserved for Kubernetes use.</td>
    </tr>
    <tr>
      <td><code>type</code><br/><em>string</em></td>
      <td>type describes the type of the condition, if there are multiple possibilities. Should be formatted as a Kubernetes label key. Any domain of form *.k8s.io or *.kubernetes.io is reserved for Kubernetes use. authorizer.kubernetes.io/cel is a conditions type for CEL, handled by kube-apiserver. Optional. Can be omitted if the authorizer already knows how to evaluate the condition.</td>
    </tr>
  </tbody>
</table>
















