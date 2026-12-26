---
title: Concepts
main_menu: true
content_type: concept
weight: 40
---

<!-- overview -->

The Concepts section helps you learn about the parts of the Kubernetes system and the abstractions Kubernetes uses to represent your {{< glossary_tooltip text="cluster" term_id="cluster" length="all" >}}, and helps you obtain a deeper understanding of how Kubernetes works.



<!-- body -->

## What You'll Learn

- **Architecture:** Understand control planes, worker nodes, and cluster components.
- **Workloads:** Explore Pods, Deployments, ReplicaSets, and StatefulSets.
- **Networking:** Learn how Services, Ingress, and DNS enable communication.
- **Storage:** Understand Volumes and PersistentVolumeClaims.
- **Configuration:** Work with ConfigMaps and Secrets.
- **Scaling:** Discover how Kubernetes manages resources and application availability.

## Getting Started

Use `kubectl` to explore your cluster:

```bash
kubectl get nodes
kubectl get pods -A
kubectl get services -A
kubectl cluster-info
