---
title: Interface de execução de contêiner (CRI)
id: cri
full_link: /docs/concepts/architecture/cri
short_description: >
  Protocolo de comunicação entre o kubelet e o agente de execução de contêineres local.

aka:
tags:
  - fundamental
---

O principal protocolo para a comunicação entre o {{< glossary_tooltip text="kubelet" term_id="kubelet" >}} e o agente de execução de contêineres.

<!--more-->

A interface de execução de contêiner (CRI) do Kubernetes define o principal
protocolo [gRPC](https://grpc.io) para a comunicação entre os
[componentes do nó](/docs/concepts/architecture/#node-components)
{{< glossary_tooltip text="kubelet" term_id="kubelet" >}} e
{{< glossary_tooltip text="agente de execução de contêiner" term_id="container-runtime" >}}.
