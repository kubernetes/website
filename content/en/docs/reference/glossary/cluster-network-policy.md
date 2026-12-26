---
title: Cluster Network Policy
id: cluster-network-policy
date: 2026-12-01
full_link: /docs/concepts/services-networking/cluster-network-policy/
short_description: >
  A cluster-scoped specification of how groups of Pods are allowed to communicate across the whole cluster, set by a cluster administrator.

aka:
tags:
- networking
- security
- extension
---
 A cluster-scoped specification of how groups of Pods are allowed to communicate across the whole cluster, set by a cluster administrator.

<!--more-->

ClusterNetworkPolicy is an add-on API in the `policy.networking.k8s.io` group. It lets a
cluster administrator set cluster-wide traffic rules, using an Admin tier for rules that
application developers cannot override and a Baseline tier for defaults that they can.
It works alongside the developer-facing {{< glossary_tooltip text="NetworkPolicy" term_id="network-policy" >}} API.
