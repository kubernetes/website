---
title: "Cargas de trabajo"
weight: 55
description: >
  Comprende los Pods, el objeto de computación desplegable más pequeño de Kubernetes, y las abstracciones de más alto nivel que te ayudan a ejecutarlos.
no_list: true
card:
  title: Cargas de trabajo y Pods
  name: concepts
  weight: 60
---

{{< glossary_definition term_id="workload" length="short" >}}
Tanto si tu carga de trabajo es un único componente como si son varios que trabajan juntos,
en Kubernetes la ejecutas dentro de un conjunto de [_Pods_](/docs/concepts/workloads/pods).
En Kubernetes, un Pod representa un conjunto de uno o más
{{< glossary_tooltip text="contenedores" term_id="container" >}} en ejecución en tu clúster.

Los Pods de Kubernetes tienen un [ciclo de vida definido](/docs/concepts/workloads/pods/pod-lifecycle/).
Por ejemplo, una vez que un Pod se está ejecutando en tu clúster, un fallo crítico en el
{{< glossary_tooltip text="nodo" term_id="node" >}} donde se ejecuta ese Pod significa que
todos los Pods de ese nodo fallan. Kubernetes trata ese nivel de fallo como definitivo:
tendrías que crear un nuevo Pod para recuperarte, incluso si el nodo vuelve a estar operativo más tarde.

Sin embargo, para facilitarte considerablemente las cosas, no necesitas gestionar cada Pod directamente.
En su lugar, puedes usar _recursos de carga de trabajo_ que gestionan un conjunto de Pods por ti.
Estos recursos configuran {{< glossary_tooltip term_id="controller" text="controladores" >}}
que se aseguran de que se esté ejecutando el número correcto de Pods del tipo correcto,
de acuerdo con el estado que especificaste.

Kubernetes proporciona varios recursos de carga de trabajo incorporados:

* [Deployment](/docs/concepts/workloads/controllers/deployment/) y [ReplicaSet](/docs/concepts/workloads/controllers/replicaset/)
  (que reemplazan al recurso heredado
  [ReplicationController](/docs/concepts/workloads/controllers/replicationcontroller/)).
  Un Deployment es una buena opción para gestionar una carga de trabajo de aplicación stateless en tu clúster,
  donde cualquier Pod del Deployment es intercambiable y puede reemplazarse si es necesario.
* [StatefulSet](/docs/concepts/workloads/controllers/statefulset/) te permite
  ejecutar uno o más Pods relacionados que sí mantienen un estado de alguna forma. Por ejemplo, si tu carga de trabajo
  guarda datos de forma persistente, puedes ejecutar un StatefulSet que asocie cada Pod con un
  [PersistentVolume](/docs/concepts/storage/persistent-volumes/). Tu código, ejecutándose en los
  Pods de ese StatefulSet, puede replicar datos a otros Pods del mismo StatefulSet
  para mejorar la resiliencia general.
* [DaemonSet](/docs/concepts/workloads/controllers/daemonset/) define Pods que proporcionan
  funcionalidades locales a los nodos.
  Cada vez que añades a tu clúster un nodo que coincide con la especificación de un DaemonSet,
  el plano de control programa un Pod de ese DaemonSet en el nuevo nodo.
  Cada Pod de un DaemonSet realiza una tarea similar a la de un daemon del sistema en un servidor
  Unix / POSIX clásico. Un DaemonSet puede ser fundamental para el funcionamiento de tu clúster, como
  un plugin para ejecutar la [red del clúster](/docs/concepts/cluster-administration/networking/#cómo-se-implementa-el-modelo-de-red-de-kubernetes),
  puede ayudarte a gestionar el nodo,
  o puede proporcionar un comportamiento opcional que mejore la plataforma de contenedores que estás ejecutando.
* [Job](/docs/concepts/workloads/controllers/job/) y
  [CronJob](/docs/concepts/workloads/controllers/cron-jobs/) proporcionan distintas formas de
  definir tareas que se ejecutan hasta completarse y luego se detienen.
  Puedes usar un [Job](/docs/concepts/workloads/controllers/job/) para
  definir una tarea que se ejecuta hasta completarse una sola vez. Puedes usar un
  [CronJob](/docs/concepts/workloads/controllers/cron-jobs/) para ejecutar
  el mismo Job varias veces según una programación.

En el ecosistema más amplio de Kubernetes, puedes encontrar recursos de carga de trabajo de terceros que proporcionan
comportamientos adicionales. Mediante una
[definición de recurso personalizado](/docs/concepts/extend-kubernetes/api-extension/custom-resources/),
puedes añadir un recurso de carga de trabajo de terceros si quieres un comportamiento específico que no forma parte
del núcleo de Kubernetes. Por ejemplo, si quisieras ejecutar un grupo de Pods para tu aplicación pero
detener el trabajo a menos que _todos_ los Pods estén disponibles (quizás para alguna tarea distribuida de alto rendimiento),
puedes implementar o instalar una extensión que proporcione esa funcionalidad.

## Ubicación de cargas de trabajo

{{< feature-state feature_gate_name="GenericWorkload" >}}

Aunque los recursos de carga de trabajo estándar (como Deployments y Jobs) gestionan el ciclo de vida de los Pods,
es posible que tengas requisitos de planificación complejos en los que grupos de Pods deban tratarse como una sola unidad.

La [API Workload](/docs/concepts/workloads/workload-api/) te permite definir `PodGroupTemplates` para agrupar Pods y aplicarles políticas de planificación avanzadas,
como la [planificación en grupo (_gang scheduling_)](/docs/concepts/scheduling-eviction/gang-scheduling/).
Los controladores crean objetos [PodGroup](/docs/concepts/workloads/podgroup-api/) a partir de estas plantillas en tiempo de ejecución,
y los `Pods` hacen referencia a su `PodGroup` mediante el campo
`spec.schedulingGroup`. Esto resulta especialmente útil para cargas de trabajo de procesamiento por lotes y de
aprendizaje automático en las que se requiere una ubicación de tipo "todo o nada".

## {{% heading "whatsnext" %}}

Además de leer sobre cada tipo de API para la gestión de cargas de trabajo, puedes leer cómo
realizar tareas específicas:

* [Ejecutar una aplicación stateless usando un Deployment](/docs/tasks/run-application/run-stateless-application-deployment/)
* Ejecutar una aplicación stateful como [instancia única](/docs/tasks/run-application/run-single-instance-stateful-application/)
  o como [conjunto replicado](/docs/tasks/run-application/run-replicated-stateful-application/)
* [Ejecutar tareas automatizadas con un CronJob](/docs/tasks/job/automated-tasks-with-cron-jobs/)

Para conocer los mecanismos de Kubernetes para separar el código de la configuración,
visita [Configuración](/docs/concepts/configuration/).

Hay dos conceptos complementarios que explican cómo Kubernetes gestiona los Pods
de las aplicaciones:
* La [recolección de basura](/docs/concepts/architecture/garbage-collection/) limpia los objetos
  de tu clúster después de que se haya eliminado su _recurso propietario_.
* El [controlador _time-to-live after finished_](/docs/concepts/workloads/controllers/ttlafterfinished/)
  elimina los Jobs una vez que ha transcurrido un tiempo definido desde que se completaron.

Una vez que tu aplicación se esté ejecutando, es posible que quieras hacerla accesible en internet como un
[Service](/docs/concepts/services-networking/service/) o, solo para aplicaciones web,
mediante un [Ingress](/docs/concepts/services-networking/ingress).
