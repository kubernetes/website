---
title: DRANodeAllocatableResources
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.36"
    toVersion: "1.37"
  - stage: beta
    defaultValue: false
    fromVersion: "1.38"
---
Дозволяє `kube-scheduler` враховувати ресурси вузла, доступні для виділення (такі як CPU, памʼять, hugepages та ефемерне сховище), керовані Dynamic Resource Allocation (DRA), у своєму стандартному обліку ресурсів вузла. У v1.38 ця функціональна можливість типово вимкнена, якщо `--min-compatibility-version` має типове значення `1.37`, і типово увімкнена, коли `--min-compatibility-version` має значення `1.38` або пізніше.

Коли увімкнено, драйвери DRA можуть використовувати поле `nodeAllocatableResources` на пристроях `ResourceSlice`, щоб вказати, як їхні пристрої споживають ресурси вузла, доступні для виділення. Це поле підтримує два різні варіанти використання:

- `mapping`: для драйверів, які безпосередньо надають власний ресурс вузла (наприклад, драйвер DRA для CPU або памʼяті). Підтримує масштабування ємностей або кількості пристроїв.
- `overhead`: для пристроїв, які потребують додаткових залежностей вузла (наприклад, прискорювач, який споживає памʼять хоста). Підтримує витрати на рівні Podʼа або контейнера.

Це дозволяє планувальнику поєднувати ці розподіли DRA зі стандартними запитами Podʼа, щоб запобігти надмірному розподілу ресурсів вузла під час допуску Podʼа, а також враховувати їх під час оцінювання та витіснення.

Також ця функціональна можливість відкриває в API Pod поле `status.extraNodeAllocatableResources` (замість альфа-поля `status.nodeAllocatableResourceClaimStatuses`) для відстеження приросту ресурсів на рівні Podʼа і окремих контейнерів. `kubelet` використовує це поле, щоб оновлювати налаштування cgroup Podʼа і контейнерів, коригувати оцінки OOM та враховувати ресурси DRA під час виселення й витіснення. `ResourceQuota`, HorizontalPodAutoscaler (HPA) і `kubectl describe node` також враховують `status.extraNodeAllocatableResources`.

Для отримання додаткової інформації див. [Ресурси вузла, доступні для виділення](/docs/concepts/resource-management/dynamic-resource-allocation/how-dra-works/#node-allocatable-resources) у документації з Dynamic Resource Allocation.
