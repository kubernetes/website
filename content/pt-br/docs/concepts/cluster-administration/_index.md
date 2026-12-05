---
title: Administração de Cluster
weight: 100
content_type: concept
description: >
  Detalhes de baixo nível relevantes para criar ou administrar um cluster Kubernetes.
no_list: true
card:
  name: setup
  weight: 60
  anchors:
  - anchor: "#securing-a-cluster"
    title: Protegendo um cluster
---

<!-- overview -->

A visão geral da administração de cluster é para qualquer pessoa que crie ou administre um cluster Kubernetes.
Ela pressupõe alguma familiaridade com os [conceitos](/docs/concepts/) principais do Kubernetes.

<!-- body -->

## Planejando um cluster

Consulte os guias em [Configuração](/docs/setup/) para exemplos de como planejar, instalar e configurar
clusters Kubernetes. As soluções listadas neste artigo são chamadas de *distros*.

{{< note  >}}
Nem todas as distros são mantidas ativamente. Escolha distros que tenham sido testadas com uma versão
recente do Kubernetes.
{{< /note >}}

Antes de escolher um guia, aqui estão algumas considerações:

- Você quer experimentar o Kubernetes no seu computador ou quer criar um cluster de alta disponibilidade
  com vários nós? Escolha as distros mais adequadas às suas necessidades.
- Você vai usar um **cluster Kubernetes gerenciado**, como o
  [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine/), ou **hospedar seu próprio cluster**?
- O seu cluster será **local (on-premises)** ou **na nuvem (IaaS)**? O Kubernetes não oferece suporte
  direto a clusters híbridos. Em vez disso, você pode configurar vários clusters.
- **Se você estiver configurando o Kubernetes localmente**, considere qual
  [modelo de rede](/docs/concepts/cluster-administration/networking/) se encaixa melhor.
- Você vai executar o Kubernetes em **hardware "bare metal"** ou em **máquinas virtuais (VMs)**?
- Você **quer apenas executar um cluster** ou espera **participar ativamente do desenvolvimento do código do projeto Kubernetes**?
  Se for a segunda opção, escolha uma distro desenvolvida ativamente. Algumas distros usam apenas versões
  binárias, mas oferecem uma variedade maior de opções.
- Familiarize-se com os [componentes](/docs/concepts/overview/components/) necessários para executar um cluster.

## Gerenciando um cluster

* Aprenda como [gerenciar nós](/docs/concepts/architecture/nodes/).
  * Leia sobre o [escalonamento automático de nós](/docs/concepts/cluster-administration/node-autoscaling/).

* Aprenda a configurar e gerenciar a [cota de recursos](/docs/concepts/policy/resource-quotas/) para clusters compartilhados.

## Protegendo um cluster

* [Gerar Certificados](/docs/tasks/administer-cluster/certificates/) descreve os passos para
  gerar certificados usando diferentes conjuntos de ferramentas.

* [Ambiente de Contêineres do Kubernetes](/docs/concepts/containers/container-environment/) descreve
  o ambiente dos contêineres gerenciados pelo kubelet em um nó Kubernetes.

* [Controlando o Acesso à API do Kubernetes](/docs/concepts/security/controlling-access) descreve
  como o Kubernetes implementa o controle de acesso para sua própria API.

* [Autenticação](/docs/reference/access-authn-authz/authentication/) explica a autenticação no
  Kubernetes, incluindo as várias opções de autenticação.

* [Autorização](/docs/reference/access-authn-authz/authorization/) é separada da
  autenticação e controla como as chamadas HTTP são tratadas.

* [Usando Controladores de Admissão](/docs/reference/access-authn-authz/admission-controllers/)
  explica os plugins que interceptam as requisições ao servidor da API do Kubernetes após a autenticação
  e a autorização.

* [Boas Práticas para Webhooks de Admissão](/docs/concepts/cluster-administration/admission-webhooks-good-practices/)
  traz boas práticas e pontos de atenção ao projetar webhooks de admissão de mutação
  e webhooks de admissão de validação.

* [Usando Sysctls em um Cluster Kubernetes](/docs/tasks/administer-cluster/sysctl-cluster/)
  descreve a um administrador como usar a ferramenta de linha de comando `sysctl` para definir
  parâmetros do kernel.

* [Auditoria](/docs/tasks/debug/debug-cluster/audit/) descreve como interagir com os *logs* de
  auditoria do Kubernetes.

### Protegendo o kubelet

* [Comunicação entre a camada de gerenciamento e os nós](/docs/concepts/architecture/control-plane-node-communication/)
* [TLS bootstrapping](/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/)
* [Autenticação/autorização do kubelet](/docs/reference/access-authn-authz/kubelet-authn-authz/)

## Serviços Opcionais para o Cluster

* [Integração com DNS](/docs/concepts/services-networking/dns-pod-service/) descreve como resolver
  um nome DNS diretamente para um serviço Kubernetes.

* [Registro e Monitoramento da Atividade do Cluster](/docs/concepts/cluster-administration/logging/)
  explica como funciona o *logging* no Kubernetes e como implementá-lo.
