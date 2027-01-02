---
title: Política de tráfego interno de Service
content_type: concept
weight: 120
description: >-
  Quando dois Pods no seu cluster precisam se comunicar e ambos estão em execução
  no mesmo nó, você pode usar a _política de tráfego interno de Service_ para manter
  esse tráfego de rede dentro do próprio nó. Evitar o trajeto de ida e volta pela
  rede do cluster ajuda a melhorar a confiabilidade, o desempenho (latência e vazão)
  e a reduzir custos.
---


<!-- overview -->

{{< feature-state for_k8s_version="v1.26" state="stable" >}}

A _política de tráfego interno de Service_ (_Service Internal Traffic Policy_) permite
restringir o tráfego interno para que ele seja encaminhado apenas a endpoints localizados
no mesmo nó de origem. Nesse contexto, tráfego "interno" significa o tráfego originado
por Pods do próprio cluster. Essa configuração ajuda a reduzir custos e melhorar o
desempenho.

<!-- body -->

## Usando a política de tráfego interno de Service {#using-service-internal-traffic-policy}

Para habilitar a política de tráfego exclusivamente interno em um
{{< glossary_tooltip text="Service" term_id="service" >}}, defina o campo
`.spec.internalTrafficPolicy` como `Local`. Com isso, o kube-proxy passa a usar
apenas endpoints locais do próprio nó para o tráfego interno do cluster.

{{< note >}}
Se um nó não tiver endpoints para um determinado Service, esse Service se comporta
como se não tivesse nenhum endpoint para os Pods em execução nesse nó — mesmo que
existam endpoints disponíveis em outros nós.
{{< /note >}}

O exemplo a seguir mostra como configurar um Service com
`.spec.internalTrafficPolicy` definido como `Local`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app.kubernetes.io/name: MyApp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 9376
  internalTrafficPolicy: Local
```

## Como funciona {#how-it-works}

O kube-proxy filtra os endpoints de destino com base no valor configurado em
`spec.internalTrafficPolicy`. Quando o valor é `Local`, apenas os endpoints locais
do nó são considerados. Quando o valor é `Cluster` (padrão) ou o campo não está
definido, o Kubernetes considera todos os endpoints.

## {{% heading "whatsnext" %}}

* Leia sobre [Roteamento com reconhecimento de topologia](/docs/concepts/services-networking/topology-aware-routing)
* Leia sobre [Política de tráfego externo de Service](/pt-br/docs/tasks/access-application-cluster/create-external-load-balancer/#preservando-o-ip-de-origem-do-cliente)
* Siga o tutorial [Conectando aplicações com Services](/docs/tutorials/services/connect-applications-service/)
