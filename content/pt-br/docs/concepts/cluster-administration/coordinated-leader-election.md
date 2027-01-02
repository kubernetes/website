---
reviewers:
- jpbetz
title: Eleição Coordenada de Líder
content_type: concept
weight: 200
---

<!-- overview -->

{{< feature-state feature_gate_name="CoordinatedLeaderElection" >}}

O Kubernetes {{< skew currentVersion >}} inclui um recurso beta que permite que
componentes do {{< glossary_tooltip text="plano de controle"
term_id="control-plane" >}} selecionem um líder de forma determinística por
meio da _eleição coordenada de líder_.
Isso é útil para satisfazer as restrições de diferença de versão
(version skew) do Kubernetes durante atualizações do cluster.
Atualmente, a única estratégia de seleção integrada é
`OldestEmulationVersion`, que prefere o líder com a menor versão de
emulação, seguida pela versão do binário e, depois, pelo carimbo de tempo
de criação.

## Habilitando a eleição coordenada de líder

Certifique-se de que o [feature
gate](/docs/reference/command-line-tools-reference/feature-gates/)
`CoordinatedLeaderElection` esteja habilitado ao iniciar o {{<
glossary_tooltip text="servidor de API" term_id="kube-apiserver" >}} e de que
o grupo de API `coordination.k8s.io/v1beta1` esteja habilitado.

Isso pode ser feito definindo as flags
`--feature-gates="CoordinatedLeaderElection=true"` e
`--runtime-config="coordination.k8s.io/v1beta1=true"`.

## Configuração dos componentes

Desde que você tenha habilitado o feature gate `CoordinatedLeaderElection`
_e_ o grupo de API `coordination.k8s.io/v1beta1` esteja habilitado, os
componentes compatíveis do plano de controle usam automaticamente as APIs
LeaseCandidate e Lease para eleger um líder conforme necessário.

No Kubernetes {{< skew currentVersion >}}, dois componentes do plano de
controle (kube-controller-manager e kube-scheduler) usam automaticamente a
eleição coordenada de líder quando o feature gate e o grupo de API estão
habilitados.

## Seleção de líder para componentes do Kubernetes

O Kubernetes usa a [API Lease](/docs/concepts/architecture/leases/) para
realizar a eleição de líder entre várias instâncias do mesmo componente do
plano de controle em um cluster de alta disponibilidade, como
`kube-controller-manager` ou `kube-scheduler`.

Um [Lease](/docs/concepts/architecture/leases/) funciona como um bloqueio
distribuído leve, armazenado pelo [servidor de API do
Kubernetes](/docs/reference/command-line-tools-reference/kube-apiserver/).
Todas as instâncias em execução de um componente observam ou leem
periodicamente o objeto Lease relevante para determinar qual instância está
atuando como líder no momento.

A [API Lease](/docs/reference/kubernetes-api/cluster-resources/lease-v1/)
define campos como:

`holderIdentity`
: a identidade (por exemplo, o nome do Pod ou uma string baseada no hostname)
do líder atual.

`acquireTime`
: carimbo de tempo de quando a liderança foi adquirida.

`renewTime`
: carimbo de tempo da renovação mais recente feita pelo líder.

`leaseDurationSeconds`
: o período de validade do lease (os candidatos devem aguardar esse tempo
mais um pequeno período de tolerância antes de tentar adquirir um lease
expirado).

`leaseTransitions`
: contador de quantas vezes a liderança mudou de mãos.

Esses campos indicam qual instância detém a liderança e por quanto tempo
essa liderança permanece válida.

Quando o [Lease](/docs/concepts/architecture/leases/) não existe ou expirou
(hora atual > `renewTime` + `leaseDurationSeconds`), as instâncias candidatas
tentam atualizar o Lease com a sua identidade. O Kubernetes se apoia no
_controle de concorrência otimista_ por meio do `resourceVersion` do objeto:
apenas uma atualização é bem-sucedida, devido à divergência de versão nas
tentativas simultâneas. A instância cuja atualização é aceita se torna o
_líder_.

O Kubernetes usa a API
[LeaseCandidate](/docs/reference/kubernetes-api/cluster-resources/lease-candidate-v1beta1/)
para gerenciar as eleições de líder. Componentes do plano de controle como
`kube-controller-manager` e `kube-scheduler` registram seu papel como
candidatos criando objetos LeaseCandidate, que acompanham todas as instâncias
que disputam a liderança e carregam metadados, incluindo a identidade do
candidato, a versão do binário e a versão de emulação.

Durante uma eleição, os candidatos se coordenam por meio de um
[Lease](/docs/concepts/architecture/leases/) compartilhado.
O plano de controle do Kubernetes garante que apenas um candidato adquira o
[Lease](/docs/concepts/architecture/leases/) com sucesso e assuma o papel de
_líder_, enquanto todos os outros permanecem como seguidores. Se o _líder_
atual não renovar o [Lease](/docs/concepts/architecture/leases/) dentro do
tempo limite selecionado, os candidatos restantes disputam a aquisição da
liderança e elegem um novo _líder_.

Depois de eleito, o líder renova periodicamente o seu Lease atualizando o
campo `renewTime` (por exemplo, realizando a renovação a cada
`leaseDurationSeconds` ÷ 2, para evitar conflitos quando o
[Lease](/docs/concepts/architecture/leases/) está prestes a expirar).
Desde que as renovações ocorram antes de o lease expirar, a instância líder
atual mantém a liderança.
Se o líder falhar, ficar inacessível ou parar de renovar o Lease, esse Lease
expira. Outras instâncias saudáveis detectam o Lease expirado e tentam uma
nova eleição.

Esse mecanismo garante que, mesmo que várias réplicas de um componente possam
estar em execução por estabilidade e recuperação, _apenas uma instância
executa ativamente as tarefas de controle por vez_, enquanto as outras
permanecem em espera, observando o Lease e prontas para assumir rapidamente
se necessário.
