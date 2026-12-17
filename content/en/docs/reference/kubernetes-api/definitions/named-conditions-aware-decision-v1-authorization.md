---
api_metadata:
  apiVersion: "authorization.k8s.io/v1"
  import: "k8s.io/api/authorization/v1"
  kind: "NamedConditionsAwareDecision"
content_type: "api_reference"
description: "NamedConditionsAwareDecision is a named ConditionsAwareDecision, returned by a unioned authorizer."
title: "NamedConditionsAwareDecision"
weight: 290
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


## NamedConditionsAwareDecision {#NamedConditionsAwareDecision}

NamedConditionsAwareDecision is a named ConditionsAwareDecision, returned by a unioned authorizer.

<hr>

<table>
  <thead><tr><th>Field</th><th>Description</th></tr></thead>
  <tbody>
    <tr>
      <td><code>authorizerName</code>&nbsp;<strong>*</strong><br/><em>string</em></td>
      <td>authorizerName details the name of the authorizer that authored the condition, such that the right Decision can be paired with the right authorizer when evaluating the conditions, even across API server replicas. The name must be stable over time. This name must be unique within a given union authorizer, not necessarily globally.</td>
    </tr>
    <tr>
      <td><code>decision</code>&nbsp;<strong>*</strong><br/><em><a href="{{< ref "conditions-aware-decision-v1-authorization#ConditionsAwareDecision" >}}">ConditionsAwareDecision</a></em></td>
      <td>decision carries the inner decision returned from the authorizer.</td>
    </tr>
  </tbody>
</table>
















