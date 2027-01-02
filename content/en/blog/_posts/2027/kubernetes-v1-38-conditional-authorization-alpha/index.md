---
layout: blog
title: 'Kubernetes v1.38: Introducing Conditional Authorization (Alpha)'
draft: true
slug: kubernetes-v1-38-conditional-authorization-alpha
author: >
   [Lucas Käldström](https://github.com/luxas) (Amazon Web Services)
---

Kubernetes users have for a long time expressed interest in extending Kubernetes RBAC with label and field selectors ([kubernetes/kubernetes#44703](https://github.com/kubernetes/kubernetes/issues/44703)) and have asked Kubernetes to provide a more cohesive access control policy interface ([kubernetes/kubernetes#118985](https://github.com/kubernetes/kubernetes/issues/118985)). 

With the introduction of conditional authorization, [KEP-5681](https://www.kubernetes.dev/resources/keps/5681) at Alpha maturity in v1.38, we in [SIG Auth](https://www.kubernetes.dev/community/community-groups/sigs/auth/) are happy to report that we've made progress towards both of the goals above. Inspired by the CNCF project [Cedar Policy](https://github.com/cedar-policy/cedar/)'s [Typed Partial Evaluation feature](https://cedarpolicy.com/blog/tpe), I realized that applying the [partial evaluation](https://en.wikipedia.org/wiki/Partial_evaluation) technique to Kubernetes' API server request flow might solve the technical blockers that had been referred to in the above issue threads.

Without conditional authorization, the expressiveness of [Kubernetes authorization](/docs/reference/access-authn-authz/authorization/) policies is limited to [request metadata](/docs/reference/access-authn-authz/authorization/#request-attributes-used-in-authorization), for example, `lucas can create pods`. 

With conditional authorization in v1.38, the administrator can express access control policies that also restrict the shape of the new and old API objects for a write request that passes initial authorization phase, for example, as follows:

- Allow `lucas` to **create** pods, but only Pod objects with containers set to run as a user that isn't `root`.
- Allow `alice` to **update** deployments, but only to change the Deployment object's labels (and no other fields)
- Allow `alice` to **create** configmaps in namespace `team-a`, but only when the name is `webapp-config`
   - This use-case has been requested and discussed in [kubernetes/kubernetes#54080](https://github.com/kubernetes/kubernetes/issues/54080), [kubernetes/kubernetes#80295](https://github.com/kubernetes/kubernetes/issues/80295), and [kubernetes/kubernetes#132213](https://github.com/kubernetes/kubernetes/issues/132213) throughout the years
- Allow `bob` to **create** or **update** persistentvolumeclaims, but only PersistentVolumeClaim objects with the `storageClassName` field set to `basic-ssd`.
- Allow `bob` to **create** resourceclaims in namespace `prod`, but only with `adminAccess: false`
   - In this sense, conditional authorization is a generalization of the [Dynamic Resource Allocation (DRA) AdminAccess](https://www.kubernetes.dev/resources/keps/5018/) feature.
- Allow a controller to only add or remove its own [finalizer](/docs/concepts/overview/working-with-objects/finalizers/)

This blog post will walk you through:

1. how these use-cases can be realized,
1. some of the considerations that went into this design,
1. how you can try out the feature today,
1. where SIG Auth is planning to develop this feature further, and crucially
1. how you can contribute feedback, ideas and the new API shape to the effort

However, if you're in a hurry, here's a summary of the blog post:

- [Kubernetes authorizers](/docs/reference/access-authn-authz/authorization/#authorization-modules) can now return a conditional [`ConditionsMap` or `Union`](/docs/reference/kubernetes-api/definitions/subject-access-review-v1-authorization/#ConditionsAwareDecisionType) ("it depends on this object condition") decision, in addition to existing `Allow`, `Deny` and `NoOpinion` decisions.
   - See the [Authorization verdicts](/docs/reference/access-authn-authz/authorization/#determine-whether-a-request-is-allowed-or-denied) section in the authorization documentation for more information.
- Conditional authorization empowers administrators to write uniform access control policies across the authorization and [admission control](/docs/reference/access-authn-authz/admission-controllers/) request phases in one single policy.
- In v1.38, you can only use conditional authorization through a [webhook authorizer](/docs/reference/access-authn-authz/webhook/) and only for write requests.
- Next, SIG Auth plans to build a new, built-in, and object-aware authorization API codenamed "RBAC++" that would be served by the Kubernetes API server (similarly to the existing [Kubernetes RBAC](/docs/reference/access-authn-authz/rbac/)).
   - We in SIG Auth would love your feedback on what this should look like! Join the [#sig-auth-authorizers-dev](https://kubernetes.slack.com/archives/C05EZFX1Z2L) channel on [Kubernetes Slack](https://slack.k8s.io/) and/or the [SIG Auth biweekly meetings](https://www.kubernetes.dev/community/community-groups/sigs/auth#meetings).
- If you want a video introduction to this feature, take a look at the latter part of [this KubeCon Atlanta 2025 talk](https://youtu.be/JBM0PRyDaPs), [this KubeCon Amsterdam 2026 talk](https://youtu.be/7aRWwlU_ewE) or [this KubeCon Salt Lake City 2026 talk](https://youtu.be/lIVHcjLrCs4).

## Background: Why not Kubernetes RBAC + ValidatingAdmissionPolicy?

If you are familiar with [Kubernetes RBAC](/docs/reference/access-authn-authz/rbac/) and [ValidatingAdmissionPolicies](/docs/reference/access-authn-authz/validating-admission-policy/), you might be thinking: "_I can express that with a combination of Kubernetes RBAC and ValidatingAdmissionPolicy rules; how is this different?_"

This is partially true, but it is a workaround (to a part of what users have asked for), not a solution to the fundamental problem.

A Kubernetes API **write** request goes through the following [phases](/docs/concepts/security/controlling-access/) (on a high level), as Figure 1 shows:

1. **[Authentication](/docs/reference/access-authn-authz/authentication/)**: This phase resolves who the user _is_, in terms of a username, a set of groups, and extra user metadata.
1. **[Authorization](/docs/reference/access-authn-authz/authorization/)**: This phase checks _can this user perform this type of API request?_, based on the user information and request metadata (API group, resource, namespace, name, selectors) alone.
   - Kubernetes RBAC operates only in this phase.
1. **Payload decoding**: For **create**, **update** and **patch** requests, the request payload is decoded and normalized.
1. **[Mutating Admission](/docs/reference/access-authn-authz/admission-controllers/#admission-control-phases)**: Admission plugins can change fields on the request object according to various policies.
1. **[Validating Admission](/docs/reference/access-authn-authz/admission-controllers/#admission-control-phases)**: Admission plugins ensure the new (request payload) object and the old (stored) API objects are compliant to the rules of the cluster administrator.
   - Validating Admission Policy (VAP) or [validating admission webhooks](/docs/reference/access-authn-authz/extensible-admission-controllers/) operate only in this phase.
1. **Storage**: If the authorizer and all admission plugins accepted the request, the write request is applied and written to etcd.

Note: A read request skips phases 3-5, and thus goes directly from Authorization to Storage, where the requested object is read instead of being written.

<!-- mermaid source, HTML encoded
flowchart TD
    client([Request]) -- &quot;+ RequestInfo&quot; --&gt; authn
    authn[&quot;Authentication&quot;] -- &quot;+ UserInfo&quot; --&gt; authz
    authz[&quot;Authorization&quot;]
    authz -- &quot;reads (get, list, watch)&lt;br&gt;skip decoding and admission&quot; --&gt; storage
    authz -- &quot;writes&lt;br&gt;(create, update, patch, delete, deletecollection)&quot; --&gt; decode
    decode[&quot;Decode request body (if any)&quot;] -- &quot;+ new/old object&quot; --&gt; mutating
    mutating[&quot;Mutating admission&quot;] --&gt; validating
    validating[&quot;Validating admission&quot;] --&gt; storage
    storage[&quot;Storage&lt;br&gt;&lt;i&gt;etcd&lt;/i&gt;&quot;] --&gt; ok([200])
    authn --&gt; e401([401])
    authz --&gt; e403([403])
    decode --&gt; e400([400])
    mutating --&gt; e4xx([4xx])
    validating --&gt; e4xx
    %% hidden links (styled stroke:none below) keep the status codes in one row
    e401 --- e403 --- e400 --- e4xx
    linkStyle 13,14,15 stroke:none,stroke-width:0

    classDef k8s fill:#326ce5,stroke:#fff,stroke-width:2px,color:#fff;
    classDef err fill:#fff,stroke:#d32f2f,stroke-width:2px,color:#d32f2f;
    classDef ok fill:#fff,stroke:#2e7d32,stroke-width:2px,color:#2e7d32;
    classDef plain fill:#fff,stroke:#000,stroke-width:1px,color:#000;
    class authn,authz,decode,mutating,validating,storage k8s;
    class e401,e403,e400,e4xx err;
    class ok ok;
    class client plain;
-->

{{< figure
  src="figure-1.svg"
  alt="A flow chart diagram showing the flow of requests through Kubernetes authorization and admission checks, to be read top to bottom. Blue boxes with white text signify stages in request processing."
  class="diagram-large" clicktozoom="true"
  title="Figure 1"
  caption="Read and write requests through the API server stages, and the information each stage adds."
>}}

Because Kubernetes RBAC authorizer can only grant, and validating admission control could only deny, the administrator first had to _over-grant_ using RBAC API objects, then create a deny policy using ValidatingAdmissionPolicies to compensate for the over-grant to get the intended right-sized behavior.
This approach has certain limitations:

1. **Administrator complexity**: The administrator needs to create and understand four separate API objects, how they relate to each other, and two different paradigms (first Kubernetes RBAC, then admission policies using CEL).
   - Ideally, the administrator could define their intended access control policy once, and then let the system figure it out under the hood.
1. **Non-atomicity**: Because multiple API objects are needed, the desired policy cannot be atomically applied. Thus, the administrator needs to first apply the VAP deny policy, and when successfully applied, apply the RBAC allow rule, and perform removals in the opposite order. This avoids a situation where only the overly broad RBAC allow rule is applied.
   - Ideally, creates, updates and deletes of the access control policy itself are atomic, either applying or not as a unit.
1. **User experience**: If a user tries to understand their permissions, `kubectl auth can-i` will answer `yes`, even though the user actually is restricted to only write certain objects.
   - Ideally, the user can introspect the conditions that restrict their abilities to perform requests of a given type.
1. **No read support**: ValidatingAdmissionPolicy (and admission plugins in general) only apply to write requests. Webhook authorizers in Kubernetes can restrict read requests since [KEP-4601](https://www.kubernetes.dev/resources/keps/4601/), but not through a built-in API, and not in a way that resembles VAP.
   - Ideally, access control policies for writes and reads should be uniform, that is, as close to each other as possible. Conditional authorization covers writes; for reads, see [below](#limitations-and-future-work).

With these user requirements in mind, let's take a look at the solution.

## Solution: authorization decisions with conditions

The solution to this problem is to:

1. extend the set of decisions an authorizer can return to the Kubernetes API server with a way to express _it depends on this object condition_,
1. make the Kubernetes API server promise to the authorizer that any conditional decision returned by the authorizer will be enforced by the Kubernetes API server's `AuthorizationConditionsEnforcer` admission plugin to evaluate to `Allow`, before the corresponding API request can complete, and
1. extend the authorizer interface with a new method to evaluate any conditions returned (`EvaluateConditions`).

Figure 2 shows how this splits evaluation of a uniform authorization decision into two stages for a write request.

<!-- mermaid source, HTML encoded
flowchart TD
    authorizer[&quot;Authorizer&lt;br&gt;&lt;i&gt;for example a webhook&lt;/i&gt;&quot;]
    client([Request]) -- &quot;+ RequestInfo&quot; --&gt; authn
    authn[&quot;Authentication&quot;] -- &quot;+ UserInfo&quot; --&gt; authz
    authz[&quot;Authorization&quot;] &lt;-. &quot;partial evaluation of SubjectAccessReview&lt;br&gt;=&gt; Allow / Deny / NoOpinion / Conditions&quot; .-&gt; authorizer
    authorizer &lt;-. &quot;AuthorizationConditionsReview, if not evaluated in-process:&lt;br&gt;evaluate the ConditionsAwareDecision&lt;br&gt;on the new/old object&quot; .-&gt; enforcer
    authz -- &quot;+ ConditionsAwareDecision&quot; --&gt; decode
    decode[&quot;Decode request body&quot;] -- &quot;+ new/old object&quot; --&gt; mutating
    mutating[&quot;Mutating admission&quot;] --&gt; enforcer
    subgraph validating [Validating admission]
        enforcer[&quot;AuthorizationConditionsEnforcer&quot;]
    end
    enforcer --&gt; storage
    storage[&quot;Storage&lt;br&gt;&lt;i&gt;etcd&lt;/i&gt;&quot;] --&gt; ok([200])
    authn --&gt; e401([401])
    authz --&gt; e403a([403])
    enforcer --&gt; e403b([403])
    %% hidden links (styled stroke:none below) keep the status codes in one row
    e401 --- e403a --- e403b
    linkStyle 12,13 stroke:none,stroke-width:0

    style validating fill:#e8eefb,stroke:#326ce5,stroke-width:2px,color:#326ce5
    classDef k8s fill:#326ce5,stroke:#fff,stroke-width:2px,color:#fff;
    classDef ext fill:#fff,stroke:#2e7d32,stroke-width:2px,color:#000;
    classDef err fill:#fff,stroke:#d32f2f,stroke-width:2px,color:#d32f2f;
    classDef ok fill:#fff,stroke:#2e7d32,stroke-width:2px,color:#2e7d32;
    classDef plain fill:#fff,stroke:#000,stroke-width:1px,color:#000;
    class authn,authz,decode,mutating,enforcer,storage k8s;
    class authorizer ext;
    class e401,e403a,e403b err;
    class ok ok;
    class client plain;
-->

{{< figure
  src="figure-2.svg"
  alt="A flow chart diagram showing the flow of requests through Kubernetes authorization and admission checks, including conditional authorization. It is to be read top to bottom. Blue boxes with white text signify stages in write request processing."
  class="diagram-large" clicktozoom="true"
  title="Figure 2"
  caption="Conditional authorization: the authorizer returns a SubjectAccessReview result that includes a [`ConditionsAwareDecision`](/docs/reference/kubernetes-api/definitions/conditions-aware-decision-v1-authorization/) at authorization time, the AuthorizationConditionsEnforcer validating admission plugin evaluates it against the objects for write requests."
>}}



The authorizer can realize this by implementing partial evaluation, by marking the data that is unknown at authorization time (the new and old API objects) as _unknown_ during the authorization-time evaluation. On a high level, expressions relating only to known data are evaluated normally, but expressions related to unknown data are left unchanged. The output of partial evaluation of a boolean expression is thus `true`, `false` or another (_residual_) expression. Partial evaluation is supported by for example [Cedar Policy](https://cedarpolicy.com/blog/tpe), [CEL](https://pkg.go.dev/cel.dev/cel-go@v0.33.4/cel#PartialVars), and [OPA](https://www.openpolicyagent.org/docs/filtering/partial-evaluation). The conditional authorization feature is not specific to any single format, but works with any authorization engine.

The net effect of this is that administrators can write their access control policies as if all data existed up front, without having to understand the internal ordering of when what data becomes available. For example, consider this example uniform and atomic allow policy expressed in CEL (which here uses variable names similarly to ValidatingAdmissionPolicy):

```cel
# This is an illustrative example of what an access control
# policy _could_ look like if expressed in CEL, and if similar
# variables and structure are used as in ValidatingAdmissionPolicy
request.verb in ["create", "update", "patch"] &&
request.apiGroup == "apps" &&
request.resource == "deployments" &&
request.apiVersion == "v1" &&
"engineers" in request.user.groups &&
object != null &&
!(has(object.spec.template.spec.hostNetwork) && object.spec.template.spec.hostNetwork)
```

which declares _users in the 'engineers' group can_ **create** / **update** / **patch** `deployments`, _but only when the `hostNetwork` field is disabled_. I'll call this policy `example.com/engineers-write-deployments-but-no-hostnetwork`.

What happens when the engineer `alice` tries to create a Deployment? Given the following authorization-time partially-specified data

```yaml
request:
  verb: create
  apiGroup: apps
  resource: deployments
  apiVersion: v1
  user:
    name: alice
    groups:
    - engineers
    - team-a
# object is kept unknown at authorization time
```

the sample CEL-like access control policy above partially evaluates to

```cel
object != null && !(has(object.spec.template.spec.hostNetwork) && object.spec.template.spec.hostNetwork)
```

as all other terms evaluated to `true`.

This simplified expression becomes the condition returned as a conditional decision to the Kubernetes API server. The Kubernetes API server then knows that if the returned condition evaluates to true later when the `object` variable is known, the request can become authorized.

Thus, the API server saves the conditional decision in the request context, proceeds with the request chain (decoding the request payload and performing mutating admission), and then invokes the `AuthorizationConditionsEnforcer` validating admission plugin to call the authorizer on its newly-added `EvaluateConditions` method.

For a webhook authorizer, this corresponds to the [AuthorizationConditionsReview API](/docs/reference/kubernetes-api/definitions/authorization-conditions-review-v1alpha1-authorization/#AuthorizationConditionsReview). As an optimization, the API server might support evaluating some well-known condition types (for example, CEL with type `authorizer.kubernetes.io/cel`), which means that in some cases, another webhook might not be needed.

If the conditional decision together with the complete set of data available at validating admission time evaluates to `Allow`, the request proceeds to storage, otherwise the request is rejected with `403 Forbidden`.

### Requests that cannot become allowed are denied early

However, consider an API request with the attributes

```yaml
request:
  verb: create
  apiGroup: apps
  resource: deployments
  apiVersion: v1
  user:
    name: bob
    groups:
    - notrelevant
```

This will partially evaluate to:

```cel
true &&
true &&
true &&
true &&
false &&
object != null &&
!(has(object.spec.template.spec.hostNetwork) && object.spec.template.spec.hostNetwork)
```

which can be simplified to just `false` in normal CEL-like semantics.

This means that even though the access control policy was conditional on the object, the evaluation result in this case is always `false`, irrespective of the `object`. If this is the case, the authorizer should return a `NoOpinion` decision instead of a conditional one, as no allow policy matched. 

Similar in spirit is the Kubernetes API server's rule of rejecting requests already at authorization time that are conditional, but cannot become authorized. This can happen, for example, if all authorizers return only deny conditions or `NoOpinion`. This helps the Kubernetes API server protect its own resources and not spend CPU time and RAM to decode a (potentially malicious and large) request payload.

### Surfacing the conditions in (Self)SubjectAccessReview

I noted earlier that, ideally, a user should be able to introspect the conditions they are subject to when performing a certain type of request. With conditional authorization, this is now surfaced through the [SubjectAccessReview](/docs/reference/kubernetes-api/definitions/subject-access-review-v1-authorization/) and [SelfSubjectAccessReview](/docs/reference/kubernetes-api/definitions/self-subject-access-review-v1-authorization/) APIs that [empower users and administrators to inspect API access](/docs/reference/access-authn-authz/authorization/#checking-api-access).

Surfacing this information in `kubectl auth can-i` is not implemented yet, but planned for the next implementation phase.
The information is however visible in the APIs, when the `ConditionalAuthorization` feature gate is enabled.

However, you can use `kubectl create` in the meantime as follows:

```
kubectl create -f can-alice-create-deployments.yaml -oyaml
```

with, for example, the following SubjectAccessReview query:

```yaml
# can-alice-create-deployments.yaml
# Describes "can user alice in groups [engineers, team-a] create apps/deployments objects in v1?"
apiVersion: authorization.k8s.io/v1
kind: SubjectAccessReview
spec:
  user: alice
  groups:
  - engineers
  - team-a
  resourceAttributes:
    verb: create
    group: apps
    resource: deployments
    version: v1
  # SubjectAccessReview client declares it supports conditional decisions
  authorizationOptions:
    handledDecisionTypes: [Allow, Deny, NoOpinion, ConditionsMap, Union]

```

If the API server and kubectl are on v1.38, and configured with the sample policy mentioned here, the response output from `kubectl create` should be:

```yaml
apiVersion: authorization.k8s.io/v1
kind: SubjectAccessReview
# spec is same as the input
status:
  conditionalDecision:
    type: ConditionsMap
    conditionsMap:
      allowConditions:
      - id: example.com/engineers-write-deployments-but-no-hostnetwork
        condition: 'object != null && !(has(object.spec.template.spec.hostNetwork) && object.spec.template.spec.hostNetwork)'
        type: authorizer.kubernetes.io/cel # Well-known conditions type for CEL
```

## Try it out!

Right now, only the [webhook authorizer](/docs/reference/access-authn-authz/webhook/) in Kubernetes supports returning conditions. See the documentation on the [webhook authorizer](/docs/reference/access-authn-authz/webhook/) or the [generic authorization documentation](/docs/reference/access-authn-authz/authorization/) for more detailed information about the conditional authorization feature and how to take it into use. The set of authorizers that support conditional authorization is expected to grow over time.

In practice, it means that for now, you can try this out for example in a [kind](https://kind.sigs.k8s.io/) cluster or wherever you can configure authorizers (however, this is usually not possible in managed Kubernetes cloud offerings). Enable the `ConditionalAuthorization` feature gate on the kube-apiserver (alpha, off by default in v1.38); the `AuthorizationConditionsEnforcer` admission plugin then becomes active automatically, unless disabled.

A year ago, when I prototyped these ideas and was writing up the [KEP](https://www.kubernetes.dev/resources/keps/5681), I implemented a sample conditional authorizer [`kubernetes-cedar-authorizer`] for Kubernetes using [Cedar Policy](https://github.com/cedar-policy/cedar), a CNCF Sandbox project. Cedar Policy is an authorization language and engine, a library that you can use to implement access control easier in your application. It supports attribute-, role- and relation-based access control (ABAC, RBAC and ReBAC), is designed to be fast and safe to execute, and provides advanced [policy querying](https://cedarpolicy.com/blog/tpe) and [policy analysis](https://cedarpolicy.com/blog/introducing-cedar-analysis) features to help you understand whether your policies actually do what you intended. (Disclaimer: I am a maintainer of the Cedar Policy project.)

I performed most of the design and implementation work on the conditional authorization KEP and [`kubernetes-cedar-authorizer`] repository while I was at [Upbound](https://www.upbound.io/) Jan 2024 - Aug 2026. I want to thank Upbound for dedicating time for me to contribute to these upstream efforts, and for now also donating the [`kubernetes-cedar-authorizer`] project to CNCF, as part of the Cedar Policy project!

In September 2026, I joined AWS where I'll continue the open source contributions to this area. Now that Kubernetes supports conditional authorization, work on the `kubernetes-cedar-authorizer` integration can resume, in order to move the project from the current proof of concept state to something production-ready the ecosystem can rely on. Also I look forward to collaborating with Kyverno and other community members that are looking to [implement conditional authorization](https://github.com/kyverno/kyverno/issues/15778).

For now, using Cedar and the `kubernetes-cedar-authorizer` project, the administrator could define the above mentioned policy uniformly and atomically as follows:

```cedar
permit(
  principal is k8s::User,
  action in [k8s::Action::"create", k8s::Action::"update", k8s::Action::"patch"],
  resource is apps::deployments
) when {
  principal.groups.contains("engineers") &&
  resource has request.v1.spec.template.spec &&
  !(resource.request.v1.spec.template.spec has hostNetwork && resource.request.v1.spec.template.spec.hostNetwork)
};
```

Try it out today by following the getting started guide mentioned in the [`kubernetes-cedar-authorizer`] README or build your own conditional authorizer!

{{< alert color="caution" title="Caution" >}}
Note that while the Cedar Policy core authorization engine is stable and production-ready, the [`kubernetes-cedar-authorizer`] repository is at the time of writing **experimental** and a proof of concept implementation of conditional authorization. We envision to evolve it over time to something production-ready (through user feedback), in lockstep with maturing the conditional authorization feature itself. Feel free to use the [Cedar core engine](https://github.com/cedar-policy/cedar/) or its language bindings in production, but do not use [`kubernetes-cedar-authorizer`] in production until a general availability release of that repository.
{{< /alert >}}

### Explorations using formal verification

It is critical to get the implementation of an access control engine correct. Any bug could have severe effects: the implementation returning `Deny` when it should have returned `Allow` is an availability issue and getting `Allow` when it should have been `Deny` is a security issue. What techniques are available to increase the assurance of correctness? Unit and integration tests are standard methods, but in addition, [property-based testing and formal verification] can help.

In order to be able to serve as a rock-solid building block for the rest of the cloud native ecosystem, [Cedar is formally verified in the proof language Lean].

Given the complexity of the conditional authorization feature implementation and design in Kubernetes, I'm exploring if lessons learned from Cedar's formal verification journey can be applied to increase assurance of implementation correctness of this Kubernetes feature. This is still in the very early stages, but if this is something you are interested in, let me know! 

Ideally, I and other conditional authorizer implementers would be able to prove end-to-end implementation correctness (under as minimal assumptions as possible) of both the Kubernetes part and a given authorizer, for example `kubernetes-cedar-authorizer` (which in turn can rely on the Lean proofs of Cedar correctness). The formalization effort already proved valuable, as a [subtle correctness bug was already found](https://github.com/kubernetes/kubernetes/issues/144957) (will be fixed in v1.39 and possibly a later v1.38.x patch release). Stefan Schimanski and I [will be speaking at KubeCon Barcelona](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/program/schedule/?id=1355133) about these topics as well, hopefully we can discuss these efforts there further or on Slack.

[`kubernetes-cedar-authorizer`]: https://github.com/cedar-policy/kubernetes-cedar-authorizer
[property-based testing and formal verification]: https://dl.acm.org/doi/10.1145/3663529.3663854
[Cedar is formally verified in the proof language Lean]: https://lean-lang.org/use-cases/cedar/

## Limitations and future work

In v1.38, conditional authorization is subject to the following limitations:

- The Kubernetes API server only enforces conditions for write requests.
   - However, the _authorization with selectors_ ([KEP-4601](https://www.kubernetes.dev/resources/keps/4601/)) feature and [automated reasoning](https://dl.acm.org/doi/10.1145/3649835) may be combined to build an authorizer implementation that [uniformly protects read requests](https://github.com/luxas/research#usable-access-control-in-cloud-management-systems) based on label and/or field selectors, like [kubernetes/kubernetes#44703](https://github.com/kubernetes/kubernetes/issues/44703) asked for.
   - This means in practice that it is possible for authorizers today to support policies of the form _alice can_ **create** / **list** / **watch** / **update** / **delete** Secrets _labelled as_ `owner=alice`.
   - Authorizing based on label- and/or field selectors has been possible for webhook authorizers since Kubernetes v1.34, when [KEP-4601](https://www.kubernetes.dev/resources/keps/4601/) became generally available. However, with conditional authorization now handling the write path, the policy authoring experience for both reads and writes can become unified.
   - In the future, if Kubernetes [added a unified selector format](https://github.com/kubernetes/kubernetes/issues/128154), conditional authorizers could return this in a way that any client can understand, in order to discover what the client has access to and to be able to apply the right selector accordingly. See [Appendix B](https://www.kubernetes.dev/resources/keps/5681/#appendix-b-future-addition-sketch-conditional-reads) of the KEP for more details.
- The Kubernetes API server does not serve the `AuthorizationConditionsReview` API, which means conditional authorization decisions are not propagated all the way to [aggregated API servers](/docs/concepts/extend-kubernetes/api-extension/apiserver-aggregation/) yet.
- Until `kubectl` supports displaying conditions, `kubectl auth can-i` reports `no` for a request that is only conditionally allowed.
- Only connect requests that use `POST`, `PUT`, `PATCH` or `DELETE` verbs are classified as conditions-aware, although technically it might be possible to also allow `GET` requests for connectable resources like `nodes/proxy`
  - This would empower, for instance, allow a node agent `kube-apiserver`-proxied access to the `/pods` endpoint of the `kubelet` API of the same node the agent is running on, but only in a read-only manner (no `exec` capabilities in particular)
  - Such a policy then generalizes the [Fine-grained Kubelet API Authorization](https://www.kubernetes.dev/resources/keps/2862/) feature, but in addition empowers the node agent (traditionally deployed as a DaemonSet) to be bound to the specific node it's scheduled to.
- The only metric support is a new `conditional` result label on the existing authorization metrics. There are no metrics for condition evaluation yet.

## Next stop: help shape RBAC++

Conditional authorization is at the [Alpha](/docs/reference/using-api/#api-versioning) maturity and off by default in Kubernetes v1.38. You have to opt in to use it.

I want to thank everyone that's been contributing to this feature along the way, including, but not limited to (in alphabetical order):

- David Eads, Red Hat
- Evan Hearne, Red Hat
- Jordan Liggitt, Google
- Micah Hausler, AWS
- Mo Khan, Microsoft
- Standa Láznička, Microsoft
- Tim Bannister

Next, we in SIG Auth also want to provide the community with a core Kubernetes API which implements conditional authorization under the hood, not just for webhook authorizers. This effort has the codename "RBAC++". [This KubeCon Salt Lake City 2026 talk](https://youtu.be/lIVHcjLrCs4) gives an introduction to conditional authorization, next steps, and how you can get involved.

The **floor is open for anyone** to propose API shapes for what this should look like. If you have a proposal or ideas related to this effort, you are welcome and encouraged to present at the [SIG Auth biweekly meeting](https://www.kubernetes.dev/community/community-groups/sigs/auth/) by adding yourself to the [meeting agenda](https://docs.google.com/document/d/1BiW9kcQYDeMtaItFMz5qG1XdCd5jNeJcQMRdb3UORdI/edit?tab=t.0#heading=h.ucn6b5acqauf). Alternatively, send a message in the [#sig-auth-authorizers-dev](https://kubernetes.slack.com/archives/C05EZFX1Z2L) channel on [Kubernetes Slack](https://slack.k8s.io/).

If you are interested in evolving the sample [`kubernetes-cedar-authorizer`] conditional authorizer implementation using Cedar, join the [#cedar-general](https://cloud-native.slack.com/archives/C0AQXC9M4G1) Slack channel on the CNCF Slack and our weekly community meetings (invites sent to the [cedar-policy-group@lists.cncf.io](https://lists.cncf.io/g/cedar-policy-general) mailing list).

What do you think about this Kubernetes feature? How will you use it? What is missing? What should Kubernetes authorization with object-level permissions look like? Let us in SIG Auth know, thanks!
