---
title: Métricas del estado de los objetos de Kubernetes
content_type: concept
weight: 75
description: >-
   kube-state-metrics, un agente complementario que genera y expone métricas a nivel de clúster.
---

El estado de los objetos de Kubernetes en la API de Kubernetes se puede exponer como métricas.
Un agente complementario llamado [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics) puede conectarse al servidor de la API de Kubernetes y exponer un endpoint HTTP con métricas generadas a partir del estado de cada objeto del clúster.
Expone información diversa sobre el estado de los objetos, como etiquetas y anotaciones, tiempos de inicio y de terminación, el estado o la fase en la que se encuentra el objeto.
Por ejemplo, los contenedores que se ejecutan en Pods generan la métrica `kube_pod_container_info`.
Esta incluye como etiquetas el nombre del contenedor, el nombre del Pod al que pertenece, el {{< glossary_tooltip text="Namespace" term_id="namespace" >}} en el que se ejecuta el Pod, el nombre de la imagen del contenedor, el ID de la imagen, el nombre de la imagen definido en la especificación del contenedor, el ID del contenedor en ejecución y el ID del Pod.

{{% thirdparty-content single="true" %}}

Un componente externo capaz de recopilar las métricas del endpoint de kube-state-metrics (por ejemplo, a través de Prometheus) puede usarse para habilitar los siguientes casos de uso.

## Ejemplo: usar métricas de kube-state-metrics para consultar el estado del clúster {#example-kube-state-metrics-query-1}

Las series de métricas que genera kube-state-metrics ayudan a obtener más información sobre el clúster, ya que se pueden usar en consultas.

La siguiente consulta de PromQL devuelve el número de Pods cuya condición `Ready` es `False`:

```
sum(kube_pod_status_ready{condition="false"})
```

## Ejemplo: alertas basadas en kube-state-metrics {#example-kube-state-metrics-alert-1}

Las métricas que genera kube-state-metrics también permiten crear alertas sobre problemas en el clúster.

Si usas Prometheus o una herramienta similar que emplee el mismo lenguaje de reglas de alerta, la siguiente alerta se activará si hay Pods que llevan más de 5 minutos en estado `Terminating`:

```yaml
groups:
- name: Pod state
  rules:
  - alert: PodsBlockedInTerminatingState
    expr: count(kube_pod_deletion_timestamp) by (namespace, pod) * count(kube_pod_status_reason{reason="NodeLost"} == 0) by (namespace, pod) > 0
    for: 5m
    labels:
      severity: page
    annotations:
      summary: Pod {{$labels.namespace}}/{{$labels.pod}} blocked in Terminating state.
```
