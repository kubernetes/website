---
title: Gerenciando Cargas de Trabalho
content_type: concept
weight: 40
---

<!-- overview -->

O gerenciamento de cargas de trabalho no Kubernetes cobre como você organiza,
instala, atualiza, escala, e mantém suas aplicações. Depois de instalar uma
aplicação e expor ela através de um Service, você precisa de estratégias para
mantê-las executando de forma resiliente: atualizando para novas versões sem
impactar usuários, escalando para atender a mudança de demanda, e recuperando-se
de falhas. Esta página explica os principais conceitos e estratégias por trás
dessas atividades, e direciona para páginas de tarefas com passo a passo.

<!-- body -->

## Organizando as configurações de recursos

A maioria das aplicações exigem múltiplos recursos Kubernetes trabalhando em
conjunto. Uma aplicação web típica pode precisar de um Deployment, um Service,
um ConfigMap, um PersistentVolumeClaim, e um Gateway (usando o complemento Gateway API).
Organizar de forma efetiva esses recursos torna mais fácil a instalação, atualização,
e resolução de problemas.

O Kubernetes suporta diversas abordagens para organizar recursos:

- **Agrupamento em arquivo único**: combine recursos relacionados em um (YAML) _manifest_,
  separado por `---`. Você pode definir os recursos em qualquer ordem.
- **Organização baseada em diretório**: agrupe todos os manifestos de uma aplicação em
  um mesmo diretório, organizado por microsserviço ou nível de aplicação.
- **Configuração baseada em URL**: instala diretamente de manifestos hospedados em sistemas
  de controle de versão.

Para mais detalhes do `kubectl` que suporta essas abordagens, veja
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
remover, ou atualizar as opções de configuração. Está disponível como binário e também como
[funcionalidade nativa](/docs/tasks/manage-kubernetes-objects/kustomization/) do
`kubectl`.

## Estratégias de atualização

Quando você entrega uma nova versão da sua aplicação, a forma como o Kubernetes
transiciona da versão antiga para a nova, determina se os usuários irão
experienciar indisponibilidade e quanto risco a atualização carrega.
O Kubernetes suporta diversas estratégias de atualização, cada uma
adequada para diferentes cenários.

### Atualização gradual

A atualização gradual substitui gradualmente os Pods antigos por novos. Em qualquer momento
da atualização, haverão Pods antigos e novos atendendo o tráfego, mantendo a
aplicação disponível durante esse processo. Essa é a estratégia padrão para
Deployments.

Dois parâmetros controlam o ritmo da atualização gradual:

- **`maxUnavailable`**: o número máximo de Pods que podem ficar indisponíveis
  durante a atualização (padrão: 25%).
- **`maxSurge`**: o número máximo de Pods extras que podem existir acima do
  contador desejado durante a atualização (padrão: 25%).

Atualizações graduais também suportam ser pausadas e retomadas, o que permite
você inspecionar uma atualização parcial ou agrupar múltiplas alterações
em uma única virada. Se uma nova versão introduzir problemas, você
consegue retornar para uma revisão anterior.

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
- Você precisa de uma mudança limpa sem a sobreposição dos Pods antigos para os novos.

Para detalhes, veja a documentação
[Estratégias do Deployment](/docs/concepts/workloads/controllers/deployment/#strategy).

Você também pode aplicar a estratégia Recreate para um StatefulSet.
Como essas cargas de trabalho (ou componentes da carga de trabalho) geralmente
gerenciam um estado consistente, você precisa adicionar seus próprios mecanismos
para garantir que a aplicação mantenha-se consistente mesmo após substituir
todos os seus Pods.

### Instalações Canário

Uma instalação canário executa uma nova versão da sua aplicação ao lado
da versão existente, roteando apenas uma pequena fração do tráfego para
a nova versão. Isso permite você monitorar a nova versão sob condições
reais de produção antes de comprometer com uma virada completa.

O padrão canário no Kubernetes utiliza labels para diferenciar entre Pods estáveis
e canário. Ambos os Deployments compartilham uma label em comum (por exemplo,
`app: my-app`) que permite um único Service rotear o tráfego para ambos os grupos de Pods.
Uma label `track` (`stable` ou `canary`) diferencia as duas releases.
Você consegue controlar a proporção de tráfego entre a estável e canário ajustando
a quantidade de Pods de cada uma.

Para um passo a passo prático, veja
[Instale uma Release Usando Canário](/docs/tutorials/stateless-application/canary-deployment/).

Se você deseja usar canário em um StatefulSet, você precisará adicionar seu próprio
mecanismo para fazer isso. Um detalhe relevante do StatefulSet é que ele não precisa ter
um ordinal (número do Pod) que inicie em zero.
Por exemplo, você tem um StatefulSet principal que inicia ordenado com zero e 7 réplicas
(pod número 0 até pod número 6), e um StatefulSet canário iniciando com a ordem 7 (pod número
7). Gerenciando quanto tráfego ou trabalho o Pod canário recebe, você consegue aumentar
gradualmente a sua confiança de que o novo código ou configuração está correta.

O desenvolvimento completo desse padrão para uma aplicação stateful está fora do escopo do núcleo do Kubernetes.

### Comparando estratégias de atualização

| Estratégia | Indisponibilidade | Nível de Risco | Adequado para |
|----------|----------|------------|----------|
| Atualização Gradual | Nenhuma | Baixo — entrega gradual | Maioria das cargas de trabalho |
| Recreate | Sim | Baixo — mudança limpa | Incompatibilidade entre versões |
| Canário | Nenhuma | Mais Baixo — pequena porcentagem de tráfego | Alterações de alto risco que requerem validação em produção |

## Escalando cargas de trabalho

O escalonamento altera o número de réplicas de Pods que executam sua aplicação
para atender a demanda. O Kubernetes suporta duas abordagens:

- **Escalonamento Manual**: você define as réplicas diretamente. Funciona bem para
  mudanças de capacidade previsíveis, agendadas ou pontuais, nas quais você sabe 
  antecipadamente o número necessário de réplicas
- **Escalonamento Automático**: um HorizontalPodAutoscaler (HPA) monitora métricas
  como utilização de CPU, uso de memória, ou métricas customizadas, e ajusta a quantidade
  de réplicas automaticamente. Isso funciona bem para cargas de trabalho onde a demanda
  é variável ou imprevisível.

{{< caution >}}
Se um HorizontalPodAutoscaler gerencia um Deployment ou StatefulSet, não defina o campo `replicas` manualmente.
O HPA faz a reconciliação continuamente do número de réplicas e sobrescreve qualquer alteração manual.
{{< /caution >}}

Para um passo a passo sobre escalonamento manual, veja
[Escalando um Deployment Manualmente](/docs/tasks/run-application/scale-deployment/).
Para escalonamento automático, veja
[HorizontalPodAutoscaler na prática](/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/).

## Atualizando recursos in-place

Após entregar recursos, você geralmente precisa fazer alterações sem substituir
o objeto inteiro. O Kubernetes provê várias abordagens para atualizações em tempo
execução, cada um adequada para diferentes fluxos de execução:

- **Gerenciamento Declarativo** (`kubectl apply`): compara o seu arquivo de configuração
  contra o estado atual e aplica apenas as diferenças. Essa abordagem funciona bem quando
  você mantém configuração como código no seu controle de versão. Para mais detalhes, veja
  [server-side apply](/docs/reference/using-api/server-side-apply/).
- **Edição Interativa** (`kubectl edit`): Abre o recurso ao vivo em um editor de texto,
  permitindo você fazer alterações diretamente. É útil para alterações pontuais ou para exploração.
- **Operações de Patch** (`kubectl patch`): Atualiza campos específicos usando JSON patch,
  JSON merge patch, ou strategic merge patch. Ideal para scripts ou alterações automatizadas.
  Para mais detalhes, veja
  [Atualizar Objetos de API em Execução Usando kubectl patch](/docs/tasks/manage-kubernetes-objects/update-api-object-kubectl-patch/).

## Atualizações disruptivas

Alguns campos dos recursos são imutáveis após a criação (por exemplo, o nome
do contêiner de um Pod ou o `clusterIP` de um Service). Quando você precisa
alterar um campo imutável, você deve excluir e recriar o recurso. O comando
`kubectl replace --force` efetua essa operação em um único passo.

{{< caution >}}
Atualizações disruptivas causam indisponibilidade pois o Kubernetes exclui
o recurso existente antes de criar o substituto. Use essa abordagem
apenas quando alterações em tempo de execução não forem possíveis.
{{< /caution >}}

## Considerações para administradores de cluster

Como administrador de cluster, você pode definir mecanismos de proteção
que influenciam como os times de aplicações gerenciam suas cargas de trabalho:

- [**ResourceQuotas**](/docs/concepts/policy/resource-quotas/): limita o total
  de recursos computacionais que um namespace pode consumir, prevenindo que um
  time use em excesso a capacidade do cluster.
- [**PodDisruptionBudgets**](/docs/concepts/workloads/pods/disruptions/):
  garante um número mínimo de Pods permaneça disponível durante interrupções
  voluntárias como a manutenção de nós ou virada de Deployment. Veja também
  [Configurando um PodDisruptionBudget](/docs/tasks/run-application/configure-pdb/).
- [**Topology spread constraints**](/docs/concepts/scheduling-eviction/topology-spread-constraints/):
  encoraja ou requer que Pods sejam distribuídos entre de domínios de falha (zonas, nós)
  para maior disponibilidade.
- [**Taints and Tolerations**](/docs/concepts/scheduling-eviction/taint-and-toleration/):
  Controla quais Pods podem ser alocados em nós específicos, útil para dedicar hardware ou
  isolar cargas de trabalho.

## {{% heading "whatsnext" %}}

- [Escalando um Deployment Manualmente](/docs/tasks/run-application/scale-deployment/)
- [Atualize um Deployment Sem Indisponibilidade](/docs/tasks/run-application/update-deployment-rolling/)
- [Instale uma Release Usando Canário](/docs/tutorials/stateless-application/canary-deployment/)
- [HorizontalPodAutoscaler na prática](/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)
- [Deployments](/docs/concepts/workloads/controllers/deployment/)
- [Depuração de Pods em Execução](/docs/tasks/debug/debug-application/debug-running-pod/)
