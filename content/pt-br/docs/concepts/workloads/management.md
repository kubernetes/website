---
title: Gerenciando Cargas de Trabalho
content_type: concept
weight: 40
---

<!-- overview -->

O gerenciamento de cargas de trabalho no Kubernetes cobre como você organiza,
instala, atualiza, escalona e mantém suas aplicações. Depois de instalar uma
aplicação e expô-la através de um Service, você precisa de estratégias para
mantê-la executando de forma confiável: atualizar para novas versões sem
impactar usuários, escalonar para atender a mudanças de demanda e recuperar-se
de falhas. Esta página explica os principais conceitos e estratégias por trás
dessas atividades e direciona para páginas de tarefas com passo a passo.

<!-- body -->

## Organizando as configurações de recursos

A maioria das aplicações exige múltiplos recursos Kubernetes trabalhando em
conjunto. Uma aplicação web típica pode precisar de um Deployment, um Service,
um ConfigMap, um PersistentVolumeClaim e um Gateway (usando o complemento Gateway API).
Organizar esses recursos de forma efetiva torna suas aplicações mais fáceis de
instalar, atualizar e depurar.

O Kubernetes suporta diversas abordagens para organizar recursos:

- **Agrupamento em arquivo único**: combine recursos relacionados em um único _manifesto_ (YAML),
  separados por `---`. Você pode definir os recursos em qualquer ordem.
- **Organização baseada em diretório**: agrupe todos os manifestos de uma aplicação em
  um mesmo diretório, organizado por microsserviço ou nível de aplicação.
- **Configuração baseada em URL**: instale diretamente a partir de manifestos hospedados em sistemas
  de controle de versão.

Para detalhes sobre os comandos do `kubectl` que suportam essas abordagens, veja
[Ferramenta de linha de comando (kubectl)](/docs/reference/kubectl/).

### Ferramentas externas

Diversas ferramentas estendem o gerenciamento de objetos Kubernetes além
do que o `kubectl` fornece nativamente.

#### Helm {#external-tool-helm}

{{% thirdparty-content single="true" %}}

[Helm](https://helm.sh/) é uma ferramenta para gerenciar pacotes de recursos
Kubernetes pré-configurados. Esses pacotes são conhecidos como _Helm charts_.

#### Kustomize {#external-tool-kustomize}

[Kustomize](https://kustomize.io/) percorre um manifesto Kubernetes para adicionar,
remover ou atualizar opções de configuração. Está disponível tanto como um binário independente quanto como uma
[funcionalidade nativa](/docs/tasks/manage-kubernetes-objects/kustomization/) do
`kubectl`.

## Estratégias de atualização

Quando você lança uma nova versão da sua aplicação, a forma como o Kubernetes
transiciona da versão antiga para a nova determina se os usuários enfrentarão
indisponibilidade e quanto risco a atualização envolve.
O Kubernetes suporta diversas estratégias de atualização, cada uma
adequada para diferentes cenários.

### Atualizações graduais

A atualização gradual substitui aos poucos os Pods antigos por novos. Em qualquer momento
da atualização, haverá Pods antigos e novos atendendo o tráfego, mantendo a
aplicação disponível durante esse processo. Essa é a estratégia padrão para
Deployments.

Dois parâmetros controlam o ritmo da atualização gradual:

- **`maxUnavailable`**: o número máximo de Pods que podem ficar indisponíveis
  durante a atualização (padrão: 25%).
- **`maxSurge`**: o número máximo de Pods extras que podem existir acima da
  quantidade desejada durante a atualização (padrão: 25%).

Atualizações graduais também podem ser pausadas e retomadas, o que permite que
você inspecione uma atualização parcial ou agrupe múltiplas alterações
em uma única implantação. Se uma nova versão introduzir problemas, você
pode reverter para uma revisão anterior.

Para instruções com passo a passo, veja
[Atualize um Deployment Sem Indisponibilidade](/docs/tasks/run-application/update-deployment-rolling/).
Para detalhes de configuração, veja a página de conceitos do
[Deployment](/docs/concepts/workloads/controllers/deployment/#strategy).

### Recreate

A estratégia Recreate encerra todos os Pods existentes antes de criar novos.
Isso causa um breve período de indisponibilidade, mas garante que apenas uma versão
da aplicação execute por vez.

Utilize a estratégia Recreate quando:

- Sua aplicação não tolera executar duas versões simultaneamente
  (por exemplo, devido a uma incompatibilidade de esquema do banco de dados).
- Você precisa de uma mudança limpa, sem sobreposição entre os Pods antigos e os novos.

Para detalhes, veja a documentação
[Estratégia do Deployment](/docs/concepts/workloads/controllers/deployment/#strategy).

Você também pode aplicar a estratégia Recreate a um StatefulSet.
Como essas cargas de trabalho (ou componentes de cargas de trabalho) com muita
frequência gerenciam algum estado persistente, você precisa adicionar seu próprio
mecanismo para garantir que a aplicação continue durável mesmo que você
substitua todos os Pods.

### Implantações canário

Uma implantação canário executa uma nova versão da sua aplicação ao lado
da versão estável existente, roteando apenas uma pequena fração do tráfego para
a nova versão. Isso permite que você monitore a nova versão sob condições
reais de produção antes de se comprometer com uma implantação completa.

O padrão canário no Kubernetes utiliza rótulos para diferenciar Pods estáveis
e canário. Ambos os Deployments compartilham um rótulo em comum (por exemplo,
`app: my-app`) que permite que um único Service roteie o tráfego para ambos os grupos de Pods.
Um rótulo `track` (`stable` ou `canary`) diferencia as duas versões.
Ajustando o número de réplicas, você controla a proporção de tráfego entre os Pods
estáveis e canário.

Para um passo a passo prático, veja
[Implante uma Versão Usando uma Implantação Canário](/docs/tutorials/stateless-application/canary-deployment/).

Se você deseja usar canário em um StatefulSet, normalmente precisará adicionar seu próprio
mecanismo para fazer isso. Um detalhe relevante do StatefulSet é que ele não precisa ter
um ordinal (número do Pod) que inicie em zero.
Por exemplo, você tem um StatefulSet principal com ordinal inicial zero e 7 réplicas
(pod número 0 até pod número 6), e um StatefulSet canário com ordinal inicial 7 (pod número
7). Ao gerenciar quanto tráfego ou trabalho o Pod canário recebe, você pode aumentar
gradualmente a sua confiança de que o novo código ou configuração está correto.

O desenvolvimento completo desse padrão para uma aplicação com estado está fora do escopo do núcleo do Kubernetes.

### Comparando estratégias de atualização

| Estratégia | Indisponibilidade | Nível de Risco | Adequado para |
|----------|----------|------------|----------|
| Atualização gradual | Nenhuma | Baixo — implantação gradual | Maioria das cargas de trabalho |
| Recreate | Sim | Baixo — mudança limpa | Incompatibilidade entre versões |
| Canário | Nenhuma | Mínimo — pequena porcentagem de tráfego | Alterações de alto risco que requerem validação em produção |

## Escalonando cargas de trabalho

O escalonamento altera o número de réplicas de Pods que executam sua aplicação
para atender a demanda. O Kubernetes suporta duas abordagens:

- **Escalonamento manual**: você define a quantidade de réplicas diretamente. Funciona bem para
  mudanças de capacidade previsíveis, agendadas ou pontuais, nas quais você sabe
  antecipadamente o número necessário de réplicas.
- **Escalonamento automático**: um HorizontalPodAutoscaler (HPA) monitora métricas
  como utilização de CPU, uso de memória, ou métricas customizadas, e ajusta a quantidade
  de réplicas automaticamente. Isso funciona bem para cargas de trabalho onde a demanda
  é variável ou imprevisível.

{{< caution >}}
Se um HorizontalPodAutoscaler gerencia um Deployment ou StatefulSet, não defina o campo `replicas` manualmente.
O HPA faz a reconciliação continuamente do número de réplicas e sobrescreve qualquer alteração manual.
{{< /caution >}}

Para um passo a passo sobre escalonamento manual, veja
[Escalone um Deployment Manualmente](/docs/tasks/run-application/scale-deployment/).
Para escalonamento automático, veja
[HorizontalPodAutoscaler na prática](/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/).

## Atualizando recursos in-place

Após implantar recursos, você frequentemente precisa fazer alterações sem substituir
o objeto inteiro. O Kubernetes provê várias abordagens para atualizações em tempo
de execução, cada uma adequada para diferentes fluxos de execução:

- **Gerenciamento Declarativo** (`kubectl apply`): compara o seu arquivo de configuração
  com o estado atual e aplica apenas as diferenças. Essa abordagem funciona bem quando
  você mantém configuração como código no seu controle de versão. Para mais detalhes, veja
  [server-side apply](/docs/reference/using-api/server-side-apply/).
- **Edição Interativa** (`kubectl edit`): abre o recurso em execução em um editor de texto,
  permitindo que você faça alterações diretamente. É útil para ajustes pontuais ou para exploração.
- **Operações de Patch** (`kubectl patch`): atualiza campos específicos usando JSON patch,
  JSON merge patch, ou strategic merge patch. Ideal para alterações via scripts ou automatizadas.
  Para mais detalhes, veja
  [Atualize Objetos de API em Execução Usando kubectl patch](/docs/tasks/manage-kubernetes-objects/update-api-object-kubectl-patch/).

## Atualizações disruptivas

Alguns campos dos recursos são imutáveis após a criação (por exemplo, o nome
do contêiner de um Pod ou o `clusterIP` de um Service). Quando você precisa
alterar um campo imutável, você deve excluir e recriar o recurso. O comando
`kubectl replace --force` efetua essa operação em um único passo.

{{< caution >}}
Atualizações disruptivas causam indisponibilidade pois o Kubernetes exclui
o recurso existente antes de criar o substituto. Use essa abordagem
apenas quando atualizações em tempo de execução não forem possíveis.
{{< /caution >}}

## Considerações para administradores de cluster

Como administrador de cluster, você pode definir mecanismos de proteção
que influenciam como os times de aplicações gerenciam suas cargas de trabalho:

- [**ResourceQuotas**](/docs/concepts/policy/resource-quotas/): limita o total
  de recursos computacionais que um namespace pode consumir, evitando que um único
  time use em excesso a capacidade do cluster.
- [**PodDisruptionBudgets**](/docs/concepts/workloads/pods/disruptions/):
  garante que um número mínimo de Pods permaneça disponível durante interrupções
  voluntárias, como a manutenção de nós ou implantações de Deployments. Veja também
  [Configurando um PodDisruptionBudget](/docs/tasks/run-application/configure-pdb/).
- [**Restrições de distribuição de topologia**](/docs/concepts/scheduling-eviction/topology-spread-constraints/):
  encoraja ou requer que Pods sejam distribuídos entre domínios de falha (zonas, nós)
  para maior disponibilidade.
- [**Taints e Tolerâncias**](/docs/concepts/scheduling-eviction/taint-and-toleration/):
  controla quais Pods podem ser alocados em nós específicos, útil para dedicar hardware ou
  isolar cargas de trabalho.

## {{% heading "whatsnext" %}}

- [Escalone um Deployment Manualmente](/docs/tasks/run-application/scale-deployment/)
- [Atualize um Deployment Sem Indisponibilidade](/docs/tasks/run-application/update-deployment-rolling/)
- [Implante uma Versão Usando uma Implantação Canário](/docs/tutorials/stateless-application/canary-deployment/)
- [Escalonamento Horizontal de Pods](/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)
- [Deployments](/docs/concepts/workloads/controllers/deployment/)
- [Depuração de Pods em Execução](/docs/tasks/debug/debug-application/debug-running-pod/)
