---
reviewers:
- gjtempleton
- jonathan-innis
- maciekpytel
title: Escalonamento automático de nós
linkTitle: Escalonamento automático de nós
description: >-
  Provisione e consolide automaticamente os nós do seu cluster para se adaptar à demanda e otimizar custos.
content_type: concept
weight: 15
---

Para executar cargas de trabalho no seu cluster, você precisa de
{{< glossary_tooltip text="nós" term_id="node" >}}. Os nós do seu cluster podem ser
_escalonados automaticamente_: [_provisionados_](#provisioning) ou [_consolidados_](#consolidation)
dinamicamente para fornecer a capacidade necessária, otimizando o custo. O escalonamento automático
é realizado por [_autoscalers_](#autoscalers) de nós.

## Provisionamento de nós {#provisioning}

Se existirem Pods no cluster que não podem ser escalonados nos nós existentes, novos nós podem ser
adicionados automaticamente ao cluster&mdash;_provisionados_&mdash;para acomodar esses Pods. Isso é
especialmente útil quando o número de Pods varia ao longo do tempo, por exemplo, como resultado da
[combinação do escalonamento automático horizontal de cargas de trabalho com o escalonamento automático de nós](#horizontal-workload-autoscaling).

Os autoscalers provisionam os nós criando e excluindo os recursos do provedor de nuvem que os
sustentam. Na maioria dos casos, esses recursos são máquinas virtuais.

O principal objetivo do provisionamento é tornar todos os Pods escalonáveis. Nem sempre é possível
atingir esse objetivo devido a várias limitações, incluindo o alcance dos limites de provisionamento
configurados, a configuração de provisionamento não ser compatível com um determinado conjunto de
Pods, ou a falta de capacidade do provedor de nuvem. Ao provisionar, os autoscalers de nós
frequentemente tentam atingir objetivos adicionais (por exemplo, minimizar o custo dos nós
provisionados ou balancear o número de nós entre domínios de falha).

Há duas entradas principais para um autoscaler de nós ao determinar quais nós provisionar:
as [restrições de escalonamento dos Pods](#provisioning-pod-constraints) e as
[restrições de nó impostas pela configuração do autoscaler](#provisioning-node-constraints).

A configuração do autoscaler também pode incluir outros gatilhos de provisionamento de nós (por
exemplo, o número de nós ficar abaixo de um limite mínimo configurado).

{{< note >}}
O provisionamento era anteriormente conhecido como _scale-up_ no Cluster Autoscaler.
{{< /note >}}

### Restrições de escalonamento dos Pods {#provisioning-pod-constraints}

Os Pods podem expressar [restrições de escalonamento](/docs/concepts/scheduling-eviction/assign-pod-node/)
para limitar os tipos de nós nos quais podem ser executados. Os autoscalers de nós levam essas
restrições em consideração para garantir que os Pods pendentes possam ser escalonados nos nós
provisionados.

O tipo mais comum de restrição de escalonamento são as requisições de recursos especificadas pelos
contêineres dos Pods. Os autoscalers garantem que os nós provisionados tenham recursos suficientes
para atender a essas requisições. No entanto, eles não levam em conta diretamente o uso real de
recursos dos Pods depois que começam a ser executados. Para escalonar automaticamente os nós com base
no uso real de recursos da carga de trabalho, você pode combinar o
[escalonamento automático horizontal de cargas de trabalho](#horizontal-workload-autoscaling) com o
escalonamento automático de nós.

Outras restrições de escalonamento de Pods comuns incluem
[afinidade de nó](/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity),
[afinidade entre Pods](/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity),
ou a exigência de um [volume de armazenamento](/docs/concepts/storage/volumes/) específico.

### Restrições de nó impostas pela configuração do autoscaler {#provisioning-node-constraints}

As características dos nós provisionados (por exemplo, a quantidade de recursos ou a presença de um
determinado rótulo) dependem da configuração do autoscaler. Os autoscalers podem escolhê-las a partir
de um conjunto predefinido de configurações de nó, ou usar o [auto-provisionamento](#autoprovisioning).

### Auto-provisionamento {#autoprovisioning}

O auto-provisionamento de nós é um modo de provisionamento no qual o usuário não precisa configurar
completamente as características dos nós que podem ser provisionados. Em vez disso, o autoscaler
escolhe dinamicamente a configuração do nó com base nos Pods pendentes aos quais está reagindo, bem
como em restrições pré-configuradas (por exemplo, a quantidade mínima de recursos ou a necessidade de
um determinado rótulo).

## Consolidação de nós {#consolidation}

A principal preocupação ao operar um cluster é garantir que todos os Pods escalonáveis estejam em
execução, mantendo o custo do cluster o mais baixo possível. Para isso, as requisições de recursos
dos Pods devem utilizar o máximo possível dos recursos dos nós. Sob essa perspectiva, a utilização
geral dos nós em um cluster pode ser usada como um indicador de quão econômico o cluster é.

{{< note >}}
Definir corretamente as requisições de recursos dos seus Pods é tão importante para a eficiência de
custo geral de um cluster quanto otimizar a utilização dos nós.
Combinar o escalonamento automático de nós com o
[escalonamento automático vertical de cargas de trabalho](#vertical-workload-autoscaling) pode ajudar
você a alcançar isso.
{{< /note >}}

Os nós do seu cluster podem ser _consolidados_ automaticamente para melhorar a utilização geral dos
nós e, consequentemente, a eficiência de custo do cluster. A consolidação ocorre por meio da remoção
de um conjunto de nós subutilizados do cluster. Opcionalmente, um conjunto diferente de nós pode ser
[provisionado](#provisioning) para substituí-los.

A consolidação, assim como o provisionamento, considera apenas as requisições de recursos dos Pods, e
não o uso real de recursos, ao tomar decisões.

Para fins de consolidação, um nó é considerado _vazio_ se tiver apenas Pods de DaemonSet e Pods
estáticos em execução. Remover nós vazios durante a consolidação é mais simples do que remover nós
não vazios, e os autoscalers frequentemente possuem otimizações projetadas especificamente para
consolidar nós vazios.

Remover nós não vazios durante a consolidação é disruptivo&mdash;os Pods em execução neles são
encerrados e, possivelmente, precisam ser recriados (por exemplo, por um Deployment). No entanto,
todos esses Pods recriados devem conseguir ser escalonados nos nós existentes no cluster ou nos nós
de substituição provisionados como parte da consolidação. __Normalmente, nenhum Pod deve ficar
pendente como resultado da consolidação.__

{{< note >}}
Os autoscalers preveem como um Pod recriado provavelmente será escalonado após um nó ser provisionado
ou consolidado, mas não controlam o escalonamento em si. Por isso, alguns Pods podem ficar pendentes
como resultado da consolidação - por exemplo, se um Pod completamente novo aparecer enquanto a
consolidação está sendo realizada.
{{< /note >}}

A configuração do autoscaler também pode habilitar o acionamento da consolidação por outras condições
(por exemplo, o tempo decorrido desde a criação de um nó), a fim de otimizar propriedades diferentes
(por exemplo, o tempo de vida máximo dos nós em um cluster).

Os detalhes de como a consolidação é realizada dependem da configuração de cada autoscaler.

{{< note >}}
A consolidação era anteriormente conhecida como _scale-down_ no Cluster Autoscaler.
{{< /note >}}

## Autoscalers {#autoscalers}

As funcionalidades descritas nas seções anteriores são fornecidas por _autoscalers_ de nós. Além da
API do Kubernetes, os autoscalers também precisam interagir com as APIs dos provedores de nuvem para
provisionar e consolidar nós. Isso significa que eles precisam ser explicitamente integrados a cada
provedor de nuvem suportado. O desempenho e o conjunto de funcionalidades de um determinado
autoscaler podem variar entre as integrações com os provedores de nuvem.

{{< mermaid >}}
graph TD
    na[Autoscaler de nós]
    k8s[Kubernetes]
    cp[Provedor de nuvem]

    k8s --> |obtém Pods/nós|na
    na --> |drena nós|k8s
    na --> |cria/remove recursos que sustentam os nós|cp
    cp --> |obtém recursos que sustentam os nós|na

    classDef white_on_blue fill:#326ce5,stroke:#fff,stroke-width:4px,color:#fff;
    classDef blue_on_white fill:#fff,stroke:#bbb,stroke-width:2px,color:#326ce5;
    class na blue_on_white;
    class k8s,cp white_on_blue;
{{</ mermaid >}}

### Implementações de autoscalers

O [Cluster Autoscaler](https://github.com/kubernetes-sigs/cluster-autoscaler) e o
[Karpenter](https://github.com/kubernetes-sigs/karpenter) são os dois autoscalers de nós
atualmente patrocinados pelo [SIG Autoscaling](https://github.com/kubernetes/community/tree/main/sig-autoscaling).

Do ponto de vista de quem usa o cluster, ambos os autoscalers devem oferecer uma experiência
semelhante de escalonamento automático de nós. Ambos provisionam novos nós para Pods não
escalonáveis e ambos consolidam os nós que deixaram de ser utilizados de forma ideal.

Autoscalers diferentes também podem fornecer funcionalidades fora do escopo de escalonamento
automático de nós descrito nesta página, e essas funcionalidades adicionais podem diferir entre eles.

Consulte as seções abaixo e a documentação vinculada de cada autoscaler para decidir qual deles se
adapta melhor ao seu caso de uso.

#### Cluster Autoscaler

O Cluster Autoscaler adiciona ou remove nós em _grupos de nós_ pré-configurados. Os grupos de nós
geralmente correspondem a algum tipo de grupo de recursos do provedor de nuvem (mais comumente, um
grupo de máquinas virtuais). Uma única instância do Cluster Autoscaler pode gerenciar vários grupos
de nós simultaneamente. Ao provisionar, o Cluster Autoscaler adiciona nós ao grupo que melhor atende
às requisições dos Pods pendentes. Ao consolidar, o Cluster Autoscaler sempre seleciona nós
específicos para remover, em vez de apenas redimensionar o grupo de recursos do provedor de nuvem
subjacente.

Contexto adicional:

* [Visão geral da documentação](https://github.com/kubernetes-sigs/cluster-autoscaler/blob/main/pkg/README.md)
* [Integrações com provedores de nuvem](https://github.com/kubernetes-sigs/cluster-autoscaler/blob/main/pkg/README.md#faqdocumentation)
* [FAQ do Cluster Autoscaler](https://github.com/kubernetes-sigs/cluster-autoscaler/blob/main/pkg/FAQ.md)
* [Contato](https://github.com/kubernetes/community/tree/main/sig-autoscaling#contact)

#### Karpenter

O Karpenter provisiona nós automaticamente com base nas configurações de
[NodePool](https://karpenter.sh/docs/concepts/nodepools/) fornecidas pelo operador do cluster. O
Karpenter cuida de todos os aspectos do ciclo de vida dos nós, não apenas do escalonamento
automático. Isso inclui atualizar automaticamente os nós quando atingem um determinado tempo de vida
e atualizar automaticamente os nós quando novas imagens de nós de trabalho são lançadas. Ele trabalha
diretamente com recursos individuais do provedor de nuvem (mais comumente, máquinas virtuais
individuais) e não depende de grupos de recursos do provedor de nuvem.

Contexto adicional:

* [Documentação](https://karpenter.sh/)
* [Integrações com provedores de nuvem](https://github.com/kubernetes-sigs/karpenter?tab=readme-ov-file#karpenter-implementations)
* [FAQ do Karpenter](https://karpenter.sh/docs/faq/)
* [Contato](https://github.com/kubernetes-sigs/karpenter#community-discussion-contribution-and-support)

#### Comparação entre as implementações

Principais diferenças entre o Cluster Autoscaler e o Karpenter:

* O Cluster Autoscaler oferece funcionalidades relacionadas apenas ao escalonamento automático de
  nós. O Karpenter tem um escopo mais amplo e também oferece funcionalidades voltadas ao
  gerenciamento do ciclo de vida dos nós como um todo (por exemplo, usar a disrupção para recriar
  automaticamente os nós quando atingem um determinado tempo de vida, ou atualizá-los
  automaticamente para novas versões).
* O Cluster Autoscaler não oferece suporte a auto-provisionamento; os grupos de nós a partir dos
  quais ele pode provisionar precisam ser pré-configurados. O Karpenter oferece suporte a
  auto-provisionamento, de modo que o usuário só precisa configurar um conjunto de restrições para
  os nós provisionados, em vez de configurar completamente grupos homogêneos.
* O Cluster Autoscaler fornece as integrações com provedores de nuvem diretamente, o que significa
  que elas fazem parte do projeto Kubernetes. No caso do Karpenter, o projeto Kubernetes publica o
  Karpenter como uma biblioteca com a qual os provedores de nuvem podem se integrar para construir
  um autoscaler de nós.
* O Cluster Autoscaler oferece integrações com diversos provedores de nuvem, incluindo provedores
  menores e menos populares. Há menos provedores de nuvem que se integram ao Karpenter, incluindo a
  [AWS](https://github.com/aws/karpenter-provider-aws) e o
  [Azure](https://github.com/Azure/karpenter-provider-azure).

## Combinando escalonamento automático de cargas de trabalho e de nós

### Escalonamento automático horizontal de cargas de trabalho {#horizontal-workload-autoscaling}

O escalonamento automático de nós geralmente funciona em resposta aos Pods&mdash;ele provisiona novos
nós para acomodar Pods não escalonáveis e, em seguida, consolida os nós quando eles deixam de ser
necessários.

O [escalonamento automático horizontal de cargas de trabalho](/docs/concepts/workloads/autoscaling#scaling-workloads-horizontally)
ajusta automaticamente o número de réplicas de uma carga de trabalho para manter uma utilização média
de recursos desejada entre as réplicas. Em outras palavras, ele cria automaticamente novos Pods em
resposta à carga da aplicação e remove os Pods quando a carga diminui.

Você pode usar o escalonamento automático de nós em conjunto com o escalonamento automático
horizontal de cargas de trabalho para escalonar automaticamente os nós do seu cluster com base na
utilização média real de recursos dos seus Pods.

Se a carga da aplicação aumentar, a utilização média de seus Pods também deve aumentar, levando o
escalonamento automático da carga de trabalho a criar novos Pods. O escalonamento automático de nós
deve então provisionar novos nós para acomodar os novos Pods.

Quando a carga da aplicação diminuir, o escalonamento automático da carga de trabalho deve remover os
Pods desnecessários. O escalonamento automático de nós deve, por sua vez, consolidar os nós que não
são mais necessários.

Se configurado corretamente, esse padrão garante que sua aplicação sempre tenha capacidade de nós
para lidar com picos de carga, se necessário, mas sem que você precise pagar pela capacidade quando
ela não é necessária.

### Escalonamento automático vertical de cargas de trabalho {#vertical-workload-autoscaling}

Ao usar o escalonamento automático de nós, é importante definir corretamente as requisições de
recursos dos Pods. Se as requisições de um determinado Pod forem muito baixas, provisionar um novo nó
para ele pode não ajudar o Pod a realmente ser executado. Se as requisições de um determinado Pod
forem muito altas, isso pode impedir indevidamente a consolidação do nó em que ele está.

O [escalonamento automático vertical de cargas de trabalho](/docs/concepts/workloads/autoscaling#scaling-workloads-vertically)
ajusta automaticamente as requisições de recursos dos seus Pods com base no histórico de uso de
recursos.

Você pode usar o escalonamento automático de nós em conjunto com o escalonamento automático vertical
de cargas de trabalho para ajustar as requisições de recursos dos seus Pods, preservando as
capacidades de escalonamento automático de nós no seu cluster.

{{< caution >}}
Ao usar o escalonamento automático de nós, não é recomendado configurar o escalonamento automático
vertical de cargas de trabalho para Pods de DaemonSet. Os autoscalers precisam prever como serão os
Pods de DaemonSet em um novo nó para prever os recursos disponíveis no nó. O escalonamento automático
vertical de cargas de trabalho pode tornar essas previsões pouco confiáveis, levando a decisões de
escalonamento incorretas.
{{</ caution >}}

## Componentes relacionados

Esta seção descreve componentes que fornecem funcionalidades relacionadas ao escalonamento automático
de nós.

### Descheduler

O [descheduler](https://github.com/kubernetes-sigs/descheduler) é um componente que fornece
funcionalidade de consolidação de nós com base em políticas personalizadas, bem como outras
funcionalidades relacionadas à otimização de nós e Pods (por exemplo, excluir Pods que reiniciam com
frequência).

### Autoscalers de cargas de trabalho baseados no tamanho do cluster

O [Cluster Proportional Autoscaler](https://github.com/kubernetes-sigs/cluster-proportional-autoscaler)
e o [Cluster Proportional Vertical
Autoscaler](https://github.com/kubernetes-sigs/cluster-proportional-vertical-autoscaler) fornecem
escalonamento automático horizontal e vertical de cargas de trabalho com base no número de nós do
cluster. Você pode ler mais em
[escalonamento automático baseado no tamanho do cluster](/docs/concepts/workloads/autoscaling#autoscaling-based-on-cluster-size).

## {{% heading "whatsnext" %}}

- Leia sobre o [escalonamento automático em nível de carga de trabalho](/docs/concepts/workloads/autoscaling/)
