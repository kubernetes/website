---
layout: blog
title: "Read-Only by Default: Giving LLM Diagnosis Agents Safe Access to Your Cluster"
draft: true
slug: read-only-llm-diagnosis-agents
author: >
  Annamalai Arumugam
---

During an incident, the first ten minutes are mostly reading: which pods are crashing, what the
events say, what changed in the last deploy. That makes incident diagnosis an attractive job for an
LLM agent. It can run the same `get`, `describe`, and `logs` commands an on-call engineer would, and
summarize what it finds while the human is still opening a terminal.

The risky part isn't the model. It's the credentials. The fastest way to wire an agent into a
cluster is to hand it an existing kubeconfig, and the kubeconfig nearest to hand is usually an
admin one. At that point, a prompt injection hidden in a log line or a confused tool call can
delete a Deployment as easily as it can list one.

You don't need a new product to fix this. Kubernetes already has everything required to give an
agent exactly the access it needs for diagnosis, and nothing more:

- a **ServiceAccount** so the agent has its own identity
- **RBAC** to make that identity read-only, deliberately
- a **separate identity** for remediation, gated by a human
- an **audit policy** that records every request the agent makes
- a **ValidatingAdmissionPolicy** that blocks writes even if the RBAC is wrong

This post walks through each layer with manifests you can apply. Everything here is
vendor-neutral and works the same way whatever agent framework or model you use.

## Give the agent its own identity

Start by creating a namespace and a ServiceAccount for the agent:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ai-agents
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: diagnosis-agent
  namespace: ai-agents
automountServiceAccountToken: false
```

A dedicated identity matters for two reasons. You can grant it precise permissions, and every
request it makes shows up under its own name
(`system:serviceaccount:ai-agents:diagnosis-agent`) instead of blending in with your engineers'
activity.

If the agent runs outside the cluster, issue it a short-lived token instead of a long-lived Secret:

```shell
kubectl create token diagnosis-agent --namespace ai-agents --duration 1h
```

The token expires automatically. Although this example requests a one-hour lifetime,
the API server determines the actual expiration time. (Setting `automountServiceAccountToken: false` keeps the token
from being mounted into Pods that happen to use this ServiceAccount; if your agent runs in-cluster,
mount it explicitly in that Pod's spec instead.)

## Decide what "read-only" means

The obvious move is to bind the built-in `view` ClusterRole. It's a reasonable starting point, and
it already gets one important thing right: `view` doesn't allow reading Secrets.

But "read-only" is subtler than it sounds, and two things about `view` are worth knowing before you
rely on it:

1. **It grows over time.** `view` is an
   [aggregated ClusterRole](/docs/reference/access-authn-authz/rbac/#aggregated-clusterroles).
   Any ClusterRole labeled `rbac.authorization.k8s.io/aggregate-to-view: "true"`, which many
   operators and CRD installers add, extends it automatically. The agent's access changes whenever
   someone installs a new operator.
2. **Reading isn't always harmless.** `view` includes `pods/log` and ConfigMaps. Application logs
   and ConfigMaps regularly contain tokens, connection strings, and customer data, all of which
   would then flow into a model's context window and possibly into a third-party API.

For an agent, a custom ClusterRole is more predictable. Here's one that covers typical diagnosis
work:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: diagnosis-agent-read
rules:
- apiGroups: [""]
  resources: ["pods", "pods/status", "events", "services", "endpoints",
              "namespaces", "nodes", "persistentvolumeclaims"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets", "statefulsets", "daemonsets"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["batch"]
  resources: ["jobs", "cronjobs"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["events.k8s.io"]
  resources: ["events"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["discovery.k8s.io"]
  resources: ["endpointslices"]
  verbs: ["get", "list", "watch"]
```

Notice what's missing on purpose:

- **Secrets and ConfigMaps.** If the agent needs a specific ConfigMap, grant it by name with
  `resourceNames`.
- **`pods/log`.** Logs are often the most useful diagnostic signal, so you may well want this. Make
  it a deliberate decision, ideally scoped to the namespaces where you've checked what the logs
  contain.
- **`pods/exec`, `pods/attach`, and `pods/portforward`.** These turn read access into the ability
  to run code or reach into the network. A diagnosis agent should never have them.

Bind the role. A ClusterRoleBinding covers the whole cluster; for many teams, RoleBindings in the
namespaces the agent supports are a better fit (nodes are cluster-scoped, so they need a
ClusterRoleBinding either way):

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: diagnosis-agent-read
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: diagnosis-agent-read
subjects:
- kind: ServiceAccount
  name: diagnosis-agent
  namespace: ai-agents
```

Then check what you actually granted, rather than what you meant to grant:

```shell
kubectl auth can-i --list --as=system:serviceaccount:ai-agents:diagnosis-agent
kubectl auth can-i get secrets --as=system:serviceaccount:ai-agents:diagnosis-agent
kubectl auth can-i create pods/exec --as=system:serviceaccount:ai-agents:diagnosis-agent
```

The last two should both answer `no`.

## Separate diagnosis from remediation

Sooner or later, someone will want the agent to fix things too: restart a Deployment, delete a
stuck Pod, scale something up. Resist the urge to widen the diagnosis role. Create a second
identity instead:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: remediation-agent
  namespace: ai-agents
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: remediation-agent
  namespace: shop
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "patch"]
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: remediation-agent
  namespace: shop
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: remediation-agent
subjects:
- kind: ServiceAccount
  name: remediation-agent
  namespace: ai-agents
```

The split gives you a clean workflow. The diagnosis agent runs freely, because it can only read.
When it proposes a fix, a human reviews the proposal and, only then, issues a short-lived token for
the remediation identity:

```shell
kubectl create token remediation-agent --namespace ai-agents --duration 10m
```

Ten minutes is the shortest lifetime the API server allows. The remediation agent can't act until
someone approves, and it loses access shortly after. The permissions are also scoped to one
namespace and to the specific verbs the fix needs, so even an approved action has a limited blast
radius.

## Record every request with an audit policy

When an agent is involved in an incident, the postmortem will ask what it looked at and what it
changed. [Kubernetes auditing](/docs/tasks/debug/debug-cluster/audit/) can answer both, as long as
your audit policy covers the agent identities.

Audit policy rules are evaluated in order and the first match wins, so put the agent rules near
the top of your existing policy:

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages:
- "RequestReceived"
rules:
# Every read by the diagnosis agent: who, what, when; no response bodies.
- level: Metadata
  users: ["system:serviceaccount:ai-agents:diagnosis-agent"]
# Every write by the remediation agent, with full request and response.
- level: RequestResponse
  users: ["system:serviceaccount:ai-agents:remediation-agent"]
  verbs: ["create", "update", "patch", "delete"]
# ... the rest of your existing rules
```

The diagnosis agent is logged at `Metadata` level on purpose. Recording full responses for its
reads would copy every Pod spec and log line it fetched into your audit backend. For the
remediation agent, the full request and response is exactly what a postmortem needs.

One more tip: set a distinctive user agent in your agent's Kubernetes client, ideally including an
incident or session ID. The `userAgent` field appears in every audit event, which makes it easy to
reconstruct one agent session out of thousands of requests.

On managed Kubernetes services, you usually can't edit the API server's audit policy directly.
Check how your provider exposes audit logs and whether you can filter them by user.

## Add a guardrail that doesn't depend on RBAC

RBAC is the primary control, but RBAC can be wrong. Someone binds the `edit` role to the wrong
ServiceAccount, or an aggregated role picks up more than expected. A
[ValidatingAdmissionPolicy](/docs/reference/access-authn-authz/validating-admission-policy/)
gives you a second, independent layer: even if the diagnosis agent is somehow allowed to write,
the write is rejected.

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: diagnosis-agent-read-only
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
    - apiGroups: ["*"]
      apiVersions: ["*"]
      operations: ["CREATE", "UPDATE", "DELETE"]
      resources: ["*", "*/*"]
  matchConditions:
  - name: is-diagnosis-agent
    expression: >-
      request.userInfo.username == "system:serviceaccount:ai-agents:diagnosis-agent"
  validations:
  - expression: "false"
    message: "The diagnosis agent is read-only. Request a remediation token instead."
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: diagnosis-agent-read-only
spec:
  policyName: diagnosis-agent-read-only
  validationActions: ["Deny"]
```

The `matchConditions` expression limits the policy to the agent's own requests, so it adds no
overhead for anything else in the cluster. ValidatingAdmissionPolicy is stable since Kubernetes
v1.30 and runs in the API server itself, so there's no webhook to deploy or keep available.

You can confirm the guardrail works by temporarily granting the agent a write permission in a test
cluster, then trying a write with its token. RBAC allows the request, and the admission policy
rejects it with your message.

## Putting it together

With all four layers in place, the agent's path through the cluster looks like this:

1. The diagnosis agent authenticates with a short-lived token for its own ServiceAccount.
2. RBAC lets it read the workload state it needs, and nothing sensitive by default.
3. Every request it makes is recorded in the audit log under its own identity.
4. If it tries to change anything, the admission policy rejects the request, even if RBAC was
   misconfigured.
5. Fixes go through a separate identity, with a human issuing a 10-minute token for each approved
   action.

None of this is specific to LLMs. It's the principle of least privilege applied to a new kind of
client, one that reads untrusted input and acts on it faster than a human can review. Kubernetes
already gives you the tools to treat it that way. The work is in deciding, deliberately, what
"read-only" should mean for your cluster.
