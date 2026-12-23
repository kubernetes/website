---
title: API-initiated eviction
id: api-eviction
full_link: /docs/concepts/scheduling-eviction/api-eviction/
short_description: >
  API-initiated eviction is the process by which you use the Eviction API to post an
  Eviction object to the eviction subresource of a Pod, which triggers graceful pod termination.
aka:
tags:
- operation
---
API-initiated eviction is the process by which you use the [Eviction API](/docs/reference/generated/kubernetes-api/{{<param "version">}}/#create-eviction-pod-v1-core)
to post an `Eviction` object to the `pods/<name>/eviction` subresource, which triggers graceful pod termination.

<!--more-->

You can request eviction either by directly calling the Eviction API 
using a client of the kube-apiserver, like the `kubectl drain` command.
If the eviction is allowed, the API server terminates the Pod.

API-initiated evictions respect your configured [`PodDisruptionBudgets`](/docs/tasks/run-application/configure-pdb/)
and [`terminationGracePeriodSeconds`](/docs/concepts/workloads/pods/pod-termination/).

API-initiated eviction is not the same as [node-pressure eviction](/docs/concepts/scheduling-eviction/node-pressure-eviction/).

The [EvictionRequest API](/docs/concepts/scheduling-eviction/evictionrequest-api/) is an alternative approach
that lets you request an eviction declaratively and asynchronously.

* See [API-initiated eviction](/docs/concepts/scheduling-eviction/api-eviction/) for more information.
