---
title: "GAIA: Gateway for AI and Agents"
date: 2027-01-05
draft: true
slug: gaia-gateway-for-ai-and-agents
author: >
  [Nir Rozenbaum](https://github.com/nirrozenbaum) (NVIDIA),
  [Beka Modebadze](https://github.com/bexxmodd) (Google),
  [Flynn](https://github.com/kflynn) (Buoyant)
---

Kubernetes is shifting toward AI.  
As Chris Aniszczyk said in his keynote at KubeCon + CloudNativeCon North America 2026 in Salt Lake City: "over the next 18 months inference is going to be a massive opportunity".

![Chris Aniszczyk keynote - KubeCon + CloudNativeCon North America 2026](kubecon-na-2026-keynote.jpeg)

We already see parallel efforts starting to make AI workloads first-class citizens
in the ecosystem, in areas such as scheduling, device management, and model serving.

As 2027 begins, we're happy to announce Gateway for AI and Agents (GAIA), a new initiative inside the
[Gateway API](https://gateway-api.sigs.k8s.io) subproject of SIG Network.
GAIA is where the Kubernetes community will define and iterate on all Gateway-related
networking APIs for AI, inference and agents, making them first-class citizens in the gateway layer.

## What is GAIA?

GAIA is an initiative within Gateway API,
the Kubernetes API for routing traffic into, out of, and within a cluster.
It follows the pattern set by [GAMMA](https://gateway-api.sigs.k8s.io/docs/mesh/gamma/),
the initiative that brought service mesh use cases into Gateway API.
GAIA is not a new project, and it is not a new SIG or working group.
It works under the existing governance of Gateway API and SIG Network.

Any Gateway-related feature for AI, inference, and agents is in scope for GAIA.
Some examples of what that covers today:

- Inference routing: routing and load balancing traffic to model servers.
- Access control for agents: deciding which agents can call which tools and models.
  This includes tools that agents reach through the
  [Model Context Protocol](https://modelcontextprotocol.io/) (MCP).
- Callouts to external services, such as endpoint pickers, safety guardrails, and authorization services.
- Traffic in every direction: clients calling models, agents calling tools inside the cluster,
  and traffic that leaves the cluster to reach external AI services.

These are examples, not a limit.  
As AI workloads, agents, and their protocols evolve, new topics are expected to join the list.

GAIA reuses existing Gateway API resources, such as Gateway and HTTPRoute, wherever they already work.  
New resource kinds are added only when the existing ones are not enough.

## Why is GAIA needed?

Before GAIA, SIG Network started three closely related efforts to support AI workloads:

- [Gateway API Inference Extension](https://github.com/kubernetes-sigs/gateway-api-inference-extension) (GIE)
  defines InferencePool, an API for routing requests to model servers.
  It also defines the Endpoint Picker (EPP) protocol, which a gateway uses to ask
  which model server should handle a request.
  GIE includes conformance tests for gateways that implement these.
- [Kube Agentic Networking](https://github.com/kubernetes-sigs/kube-agentic-networking) (KAN)
  defines XAccessPolicy, an API that controls which agents can reach which tools and models,
  and the conformance tests for it.
- The [AI Gateway Working Group](https://github.com/kubernetes-sigs/ai-gateway)
  wrote proposals for topics such as payload processing and egress gateways.

Starting separately made early exploration fast.
Over time, it also created friction:

- Mostly the same people worked on all three efforts, and the same gateway projects implement
  Gateway API, InferencePool, and XAccessPolicy.
  Following everything took many hours of meetings each week.
- A gateway that supports core Gateway API together with InferencePool and XAccessPolicy
  had to depend on code from three repositories: Gateway API, GIE, and KAN.
  Each one has its own Go module, its own release schedule, and its own conformance tests.
- Proposals from the working group were reviewed twice: first in the working group,
  and then again in Gateway API.
- Newer ideas no longer fit inside one group. Payload processing, for example, touches inference routing,
  agent policy, and core Gateway API resources at the same time.

GAIA removes this friction by moving the work into one place, with one review process.

![GAIA consolidation](gaia-consolidation.svg)


## What is changing

### One community meeting

A single weekly GAIA meeting now covers inference, agentic networking, and the topics
that the AI Gateway Working Group used to discuss.
Contributors to core Gateway API, inference, and agentic networking meet in the same room.

### One home for the APIs

InferencePool and XAccessPolicy are moving into the
[Gateway API repository](https://github.com/kubernetes-sigs/gateway-api),
in a dedicated [`apis/ai`](https://github.com/kubernetes-sigs/gateway-api/tree/main/apis/ai) directory.

Only API definitions, conformance tests, and documentation move.
Gateway API continues to define APIs; it does not host controllers or other running components.
For example, the lightweight endpoint picker from GIE is not becoming part of the Gateway API repository.

Starting with Gateway API v1.8, the AI APIs are planned to share the Gateway API version number.
One version number means that all of the APIs, and their tests, are built against the same shared types.

### Opt-in installation

The AI APIs are not part of the standard Gateway API installation.
They are published as separate bundles that cluster operators choose to install.
Clusters that use Gateway API only for ingress or for service mesh do not get any new
custom resource definitions.

### One conformance report

The conformance tests for inference and for access policy are joining the Gateway API
[conformance](https://gateway-api.sigs.k8s.io/docs/concepts/conformance/) suite as opt-in profiles.
A gateway implementation can then run one test suite and publish one report
that covers core, mesh, inference, and agentic features.
People choosing a gateway can compare implementations in one place.

### A stability level for fast-moving APIs

The protocols behind traditional networking have been stable for many years.
AI protocols are different: they can change within months,
while people already need APIs that they can rely on in production.

Today, Gateway API has two [release channels](https://gateway-api.sigs.k8s.io/docs/concepts/versioning/):
Experimental and Standard.
The GAIA proposal describes a level in between for AI APIs.
An API at this level would not change in breaking ways without a new API version,
but it could be revised or retired faster than an API in the Standard channel.
The details of this level are still being discussed in the GAIA meetings.

## What comes next

The first milestone for GAIA is the Gateway API v1.8 release. The plan for that release includes:

- InferencePool and XAccessPolicy available from the Gateway API repository.
- Opt-in installation bundles and conformance profiles for the AI APIs.
- Documentation for inference and agentic networking on the Gateway API website.
- Automated monthly releases, so that the AI APIs can improve between minor releases.

Some details are still being worked out in the open.
That makes now a good time to join and help shape the result.

## Get involved

GAIA is open to everyone.
Gateway implementers, platform operators, people who build AI applications and agents,
and people who work on model servers all have useful experience to share.

- Join the weekly GAIA meeting, on Thursdays at 11:00 Pacific Time.
  The Gateway API [get involved](https://gateway-api.sigs.k8s.io/contributing/get-involved/) page
  has the video call link and the calendar.
- Read the [meeting notes](https://docs.google.com/document/d/1gUq424F658_TxXWmhbcJbFkROWucrqSEjrFFl9Fcvuw/edit),
  and add a topic to the agenda.
- Talk to other contributors in the
  [#sig-network-gateway-api](https://kubernetes.slack.com/messages/sig-network-gateway-api)
  channel on Kubernetes Slack.
- Join the SIG Network [mailing list](https://groups.google.com/a/kubernetes.io/g/sig-network).
- Browse the open [Gateway Enhancement Proposals](https://gateway-api.sigs.k8s.io/geps/overview/),
  and review the ones that matter to you.

Networking for AI and agents on Kubernetes is being designed right now, in one place.  
Join in, and help decide what it looks like.
