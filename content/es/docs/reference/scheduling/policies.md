---
title: Políticas de planificación
content_type: concept
sitemap:
  priority: 0.2 # Las prioridades de planificación están obsoletas
weight: 30
---

<!-- overview -->

En las versiones de Kubernetes anteriores a la v1.23, se puede utilizar una política de planificación para especificar el proceso de *predicados* y *prioridades*. Por ejemplo, puedes establecer una política de planificación ejecutando `kube-scheduler --policy-config-file <filename>` o `kube-scheduler --policy-configmap <ConfigMap>`.

Esta política de planificación no es compatible desde Kubernetes v1.23. Las opciones asociadas `policy-config-file`, `policy-configmap`, `policy-configmap-namespace` y `use-legacy-policy-config` tampoco son compatibles. En su lugar, utiliza la [Configuración del planificador](/docs/reference/scheduling/config/) para lograr un comportamiento similar.

## {{% heading "whatsnext" %}}

* Aprende sobre la [planificación](/docs/concepts/scheduling-eviction/kube-scheduler/)
* Aprende sobre la [configuración de kube-scheduler](/docs/reference/scheduling/config/)
* Lee la [referencia de configuración de kube-scheduler (v1)](/docs/reference/config-api/kube-scheduler-config.v1/)
