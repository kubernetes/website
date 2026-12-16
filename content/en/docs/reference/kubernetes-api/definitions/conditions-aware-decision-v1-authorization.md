---
api_metadata:
  apiVersion: "authorization.k8s.io/v1"
  import: "k8s.io/api/authorization/v1"
  kind: "ConditionsAwareDecision"
content_type: "api_reference"
description: "ConditionsAwareDecision represents one authorizer's decision. It is an enum type, with variants described in ConditionsAwareDecisionType, plus a reason and error."
title: "ConditionsAwareDecision"
weight: 120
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


## ConditionsAwareDecision {#ConditionsAwareDecision}

ConditionsAwareDecision represents one authorizer's decision. It is an enum type, with variants described in ConditionsAwareDecisionType, plus a reason and error.

<hr>

<table>
  <thead><tr><th>Field</th><th>Description</th></tr></thead>
  <tbody>
    <tr>
      <td><code>allow</code><br/><em><a href="{{< ref "unconditional-decision-v1-authorization#UnconditionalDecision" >}}">UnconditionalDecision</a></em></td>
      <td>allow represents an unconditional Allow decision. Must be non-null when type == "Allow", otherwise this field must be unset.</td>
    </tr>
    <tr>
      <td><code>conditionsMap</code><br/><em><a href="{{< ref "conditions-map-v1-authorization#ConditionsMap" >}}">ConditionsMap</a></em></td>
      <td>conditionsMap represents a conditional decision, modelled as a map of conditions. Must be non-null when type == "ConditionsMap", otherwise this field must be unset.</td>
    </tr>
    <tr>
      <td><code>deny</code><br/><em><a href="{{< ref "unconditional-decision-v1-authorization#UnconditionalDecision" >}}">UnconditionalDecision</a></em></td>
      <td>deny represents an unconditional Deny decision. Must be non-null when type == "Deny", otherwise this field must be unset.</td>
    </tr>
    <tr>
      <td><code>noOpinion</code><br/><em><a href="{{< ref "unconditional-decision-v1-authorization#UnconditionalDecision" >}}">UnconditionalDecision</a></em></td>
      <td>noOpinion represents an unconditional NoOpinion decision. Must be non-null when type == "NoOpinion", otherwise this field must be unset.</td>
    </tr>
    <tr>
      <td><code>type</code>&nbsp;<strong>*</strong><br/><em>string</em></td>
      <td>type describes the type of the decision, and acts as an enum discriminator.<br/><br/>Possible enum values:<br/> - `"Allow"` represents an unconditional Allow authorizer decision.<br/> - `"ConditionsMap"` represents an authorizer decision that is dependent on request data available later in the request chain, and thus at this stage conditional.<br/> - `"Deny"` represents an unconditional Deny authorizer decision.<br/> - `"NoOpinion"` represents an unconditional NoOpinion authorizer decision, which means that the authorizer does not have a specific opinion on whether the request should be allowed or denied, and thus can other authorizers later in the union have their say.<br/> - `"Union"` is a decision type whose final decision is computed by an ordered list of sub-authorizers, with their individual decisions. A decision can thus be represented as a tree, with Union decisions being internal nodes, and Deny/Allow/NoOpinion/ConditionsMap decisions being leaf nodes, which are visited in depth-first order.</td>
    </tr>
    <tr>
      <td><code>union</code><br/><em><a href="{{< ref "named-conditions-aware-decision-v1-authorization#NamedConditionsAwareDecision" >}}">NamedConditionsAwareDecision array</a></em></td>
      <td>union forms an ordered tree of decisions, where the union decision is represented by an internal node, and all other decision types are leaf nodes. During evaluation, the leaf decisions are evaluated in depth-first order, until an Allow or Deny decision is found. The order of the decisions should match the order of the authorizers in the union authorizer for interpretability, but the authorizerName is the map key. At least one of the leaves must be of type ConditionsMap, as otherwise the union could be trivially reduced to just a single Allow/Deny/NoOpinion.  Must have at least one element when type == "Union", otherwise this field must be unset.</td>
    </tr>
  </tbody>
</table>
















