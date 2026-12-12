---
title: "Рабочие нагрузки"
weight: 55
description: >
  Познакомьтесь с подами, наименьшими вычислительными единицами, которые можно развернуть в Kubernetes, и с ресурсами, которые управляют их запуском.
no_list: true
card:
  title: Рабочие нагрузки и поды
  name: concepts
  weight: 60
---

{{< glossary_definition term_id="workload" length="short" >}}
Рабочая нагрузка может состоять из одного компонента или из нескольких,
которые работают вместе. В Kubernetes рабочая нагрузка выполняется в наборе
[_подов_](/docs/concepts/workloads/pods/). Каждый под содержит один или несколько
{{< glossary_tooltip text="контейнеров" term_id="container" >}}, работающих в кластере.

У подов есть определённый [жизненный цикл](/docs/concepts/workloads/pods/pod-lifecycle/).
Например, при критическом сбое на
{{< glossary_tooltip text="узле" term_id="node" >}} все запущенные на нём поды
выходят из строя. Kubernetes считает такой сбой пода окончательным.
Для восстановления понадобится новый под, даже если узел снова заработает.

Для управления набором подов можно использовать _ресурсы рабочих нагрузок_.
Эти ресурсы задают, как должны работать
{{< glossary_tooltip term_id="controller" text="контроллеры" >}}.
Контроллеры поддерживают нужное количество подов нужного типа,
чтобы фактическое состояние соответствовало заданному.

В Kubernetes есть несколько встроенных ресурсов для рабочих нагрузок.

* [Deployment](/docs/concepts/workloads/controllers/deployment/) и [ReplicaSet](/docs/concepts/workloads/controllers/replicaset/)
  заменили устаревший ресурс
  {{< glossary_tooltip text="ReplicationController" term_id="replication-controller" >}}.
  Deployment подходит для приложений без состояния. В таком Deployment любой под
  при необходимости можно заменить другим.
* [StatefulSet](/docs/concepts/workloads/controllers/statefulset/) позволяет запускать
  один или несколько связанных подов, которые сохраняют состояние.
  Например, если приложению нужно хранить данные, StatefulSet может сопоставить
  каждому поду [PersistentVolume](/docs/concepts/storage/persistent-volumes/).
  Приложение может реплицировать данные между подами одного StatefulSet,
  чтобы повысить отказоустойчивость.
* [DaemonSet](/docs/concepts/workloads/controllers/daemonset/) описывает поды,
  которые предоставляют функции на отдельных узлах. Когда в кластере появляется
  узел, соответствующий спецификации DaemonSet, управляющий слой планирует для
  этого узла под из DaemonSet. Такой под выполняет роль, похожую на роль системного
  демона на сервере с Unix или другой POSIX-совместимой ОС. DaemonSet может обеспечивать работу кластера,
  например запускать плагин для
  [сети кластера](/ru/docs/concepts/cluster-administration/networking/#реализация-сетевой-модели-kubernetes),
  помогать управлять узлами или добавлять возможности контейнерной платформы.
* [Job](/docs/concepts/workloads/controllers/job/) и
  [CronJob](/docs/concepts/workloads/controllers/cron-jobs/) запускают задачи,
  которые останавливаются после выполнения. Job запускает задачу один раз
  и доводит её до завершения. CronJob повторно запускает такую задачу по расписанию.

В экосистеме Kubernetes есть сторонние ресурсы для рабочих нагрузок
с дополнительными возможностями. С помощью
[определения пользовательского ресурса](/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
можно добавить ресурс с нужным поведением. Например, для распределённой
задачи с высокой пропускной способностью можно реализовать или установить
расширение, которое приостанавливает работу, если хотя бы один под в группе недоступен.

## Размещение рабочих нагрузок {#workload-placement}

{{< feature-state feature_gate_name="GenericWorkload" >}}

Deployment, Job и другие стандартные ресурсы рабочих нагрузок управляют жизненным
циклом подов. Для более сложных задач может понадобиться планировать группу подов
как единое целое.

[Workload API](/docs/concepts/workloads/workload-api/) позволяет задавать
шаблоны `PodGroupTemplates` для объединения подов в группы и применения к ним
политик, например [группового планирования (gang scheduling)](/docs/concepts/scheduling-eviction/gang-scheduling/).
Контроллеры создают из этих шаблонов объекты
[PodGroup](/docs/concepts/workloads/podgroup-api/), а поды ссылаются на свой
PodGroup через поле `spec.schedulingGroup`. Это полезно для пакетной обработки
данных и машинного обучения, когда группа должна размещаться по принципу «всё или ничего».

## {{% heading "whatsnext" %}}

Подробнее о том, как использовать ресурсы рабочих нагрузок на практике:

* [Запустите приложение без состояния с помощью Deployment](/docs/tasks/run-application/run-stateless-application-deployment/).
* Запустите приложение с состоянием в [одном экземпляре](/docs/tasks/run-application/run-single-instance-stateful-application/)
  или [в нескольких репликах](/docs/tasks/run-application/run-replicated-stateful-application/).
* [Запустите задачи по расписанию с помощью CronJob](/docs/tasks/job/automated-tasks-with-cron-jobs/).

Узнайте, как отделить код приложения от его [конфигурации](/docs/concepts/configuration/).

Два механизма Kubernetes помогают удалять объекты, которые больше не нужны.

* [Сборка мусора](/docs/concepts/architecture/garbage-collection/) удаляет зависимые объекты
  после удаления ресурса-владельца.
* [Контроллер времени жизни завершённых заданий](/docs/concepts/workloads/controllers/ttlafterfinished/)
  удаляет объекты Job через заданное время после завершения задания.

После запуска приложения откройте доступ к нему через
[Service](/docs/concepts/services-networking/service/). Для веб-приложений
можно также использовать [Ingress](/docs/concepts/services-networking/ingress/).
