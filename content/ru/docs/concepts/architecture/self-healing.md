---
title: Самовосстановление в Kubernetes
content_type: concept
weight: 50
feature:
  title: Самовосстановление
  anchor: Автоматическое восстановление после сбоев
  description: >
    Kubernetes перезапускает упавшие контейнеры, при необходимости заменяет поды
    целиком и заново подключает хранилище после более серьёзных сбоев. А вместе
    с автомасштабированием узлов он справляется даже с отказом самих узлов.
---
<!-- overview -->

Kubernetes умеет сам восстанавливаться после сбоев, чтобы приложения продолжали
работать и оставались доступны. Он заменяет упавшие контейнеры, переносит нагрузку
с недоступных узлов на другие и следит, чтобы кластер всегда соответствовал
желаемому состоянию.

<!-- body -->

## Что Kubernetes восстанавливает сам {#self-healing-capabilities}

- **Контейнеры.** Если контейнер в поде упал, Kubernetes перезапустит его по правилам из
  [`restartPolicy`](/docs/concepts/workloads/pods/pod-lifecycle/#restart-policy).

- **Реплики.** Если упал под из
  [Deployment](/docs/concepts/workloads/controllers/deployment/) или
  [StatefulSet](/docs/concepts/workloads/controllers/statefulset/), Kubernetes создаст
  новый, чтобы реплик снова стало столько, сколько нужно.
  Под из [DaemonSet](/docs/concepts/workloads/controllers/daemonset/) управляющий слой
  заново создаст на том же узле.

- **Постоянное хранилище.** Если вышел из строя узел, на котором работал под
  с томом PersistentVolume (PV), Kubernetes может подключить этот том к новому поду
  на другом узле.

- **Трафик сервисов.** Если упал под, на который направляет запросы
  [сервис (Service)](/docs/concepts/services-networking/service/), Kubernetes уберёт
  его из эндпоинтов сервиса, и трафик пойдёт только на рабочие поды.

За самовосстановление отвечают прежде всего эти компоненты:

- **[kubelet](/docs/concepts/architecture/#kubelet)** следит, чтобы контейнеры работали,
  и перезапускает упавшие.

- **Контроллеры Deployment (через ReplicaSet), ReplicaSet, StatefulSet и DaemonSet**
  поддерживают нужное число реплик.

- **Контроллер PersistentVolume** подключает и отключает тома для приложений,
  которые хранят состояние.

## О чём стоит помнить {#considerations}

- **Сбои хранилища.** Если постоянный том стал недоступен, для восстановления могут
  понадобиться дополнительные шаги.

- **Ошибки в приложении.** Kubernetes перезапустит контейнер, но саму ошибку
  в приложении придётся исправлять отдельно.

## {{% heading "whatsnext" %}}

- Как устроены [поды](/docs/concepts/workloads/pods/)
- Что делают [контроллеры Kubernetes](/docs/concepts/architecture/controller/)
- Как работают тома [PersistentVolume](/docs/concepts/storage/persistent-volumes/)
- Как настроить [автомасштабирование узлов](/docs/concepts/cluster-administration/node-autoscaling/):
  оно тоже помогает кластеру восстановиться, если узлы выходят из строя
