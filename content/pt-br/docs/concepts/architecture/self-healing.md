---
title: Autorrecuperação do Kubernetes
content_type: concept
weight: 50
feature:
  title: Autorrecuperação
  anchor: Recuperação automática de falhas
  description: >
    O Kubernetes reinicia contêineres que falham, substitui Pods inteiros quando
    necessário, reanexa o armazenamento em resposta a falhas mais amplas e pode
    se integrar a escalonadores automáticos de nós para se recuperar até mesmo
    no nível do nó.
---
<!-- overview -->

O Kubernetes foi projetado com capacidades de autorrecuperação que ajudam a manter a saúde e a disponibilidade das cargas de trabalho.
Ele substitui automaticamente contêineres que falharam, reagenda cargas de trabalho quando nós ficam indisponíveis e garante que o estado desejado do sistema seja mantido.

<!-- body -->

## Capacidades de autorrecuperação {#self-healing-capabilities}

- **Reinício no nível do contêiner:** se um contêiner dentro de um Pod falha, o Kubernetes o reinicia de acordo com a [`restartPolicy`](/docs/concepts/workloads/pods/pod-lifecycle/#restart-policy).

- **Substituição de réplicas:** se um Pod de um [Deployment](/docs/concepts/workloads/controllers/deployment/) ou de um [StatefulSet](/docs/concepts/workloads/controllers/statefulset/) falha, o Kubernetes cria um Pod substituto para manter o número especificado de réplicas.
  Se um Pod que faz parte de um [DaemonSet](/docs/concepts/workloads/controllers/daemonset/) falha, o control plane
  cria um Pod substituto para ser executado no mesmo nó.

- **Recuperação do armazenamento persistente:** se um nó está executando um Pod com um PersistentVolume (PV) anexado e o nó falha, o Kubernetes pode reanexar o volume a um novo Pod em outro nó.

- **Balanceamento de carga para Services:** se um Pod por trás de um [Service](/docs/concepts/services-networking/service/) falha, o Kubernetes o remove automaticamente dos endpoints do Service, para que o tráfego seja direcionado apenas aos Pods saudáveis.

Estes são alguns dos principais componentes responsáveis pela autorrecuperação do Kubernetes:

- **[kubelet](/docs/concepts/architecture/#kubelet):** garante que os contêineres estejam em execução e reinicia os que falham.

- **Controladores de Deployment (via ReplicaSet), ReplicaSet, StatefulSet e DaemonSet:** mantêm o número desejado de réplicas de Pods.

- **Controlador de PersistentVolume:** gerencia a anexação e a desanexação de volumes para cargas de trabalho com estado.

## Considerações {#considerations}

- **Falhas de armazenamento:** se um volume persistente fica indisponível, podem ser necessárias etapas de recuperação.

- **Erros da aplicação:** o Kubernetes pode reiniciar contêineres, mas os problemas da própria aplicação precisam ser resolvidos separadamente.

## {{% heading "whatsnext" %}}

- Leia mais sobre [Pods](/docs/concepts/workloads/pods/)
- Saiba mais sobre [controladores do Kubernetes](/docs/concepts/architecture/controller/)
- Explore os [PersistentVolumes](/docs/concepts/storage/persistent-volumes/)
- Leia sobre o [escalonamento automático de nós](/docs/concepts/cluster-administration/node-autoscaling/). O escalonamento
  automático de nós também oferece recuperação automática se ou quando nós do seu cluster falharem.
