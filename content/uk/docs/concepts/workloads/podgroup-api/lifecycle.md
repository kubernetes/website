---
title: Життєвий цикл PodGroup
content_type: concept
weight: 10
---

<!-- overview -->
{{< feature-state feature_gate_name="GenericWorkload" >}}

[PodGroup](/docs/concepts/workloads/podgroup-api/) планується як єдине ціле і захищений від передчасного видалення, поки його Podʼи все ще працюють.

<!-- body -->

## Володіння та життєвий цикл {#ownership-and-lifecycle}

`PodGroups` належать контролеру робочого навантаження, який їх створив (наприклад, Job), через стандартні `ownerReferences`. Коли обʼєкт-власник видаляється, `PodGroups` автоматично видаляються збирачем сміття.

Назви `PodGroup` повинні бути унікальними в межах простору імен і бути дійсними [DNS-піддоменами](/docs/concepts/overview/working-with-objects/names#dns-subdomain-names).

{{< caution >}}
Планувальник не може відрізнити екземпляри часу виконання `PodGroup`, які повторно використовують той самий простір імен і імʼя. Завжди використовуйте нове імʼя `PodGroup` для кожного екземпляра часу виконання (наприклад, включаючи UID обʼєкта-власника); повторне використання імені для `PodGroup` з різними політиками планування може призвести до розміщення Podʼів, що не відповідає очікуваній політиці.
{{< /caution >}}

## Порядок створення {#creation-ordering}

Контролери повинні створювати обʼєкти в такому порядку:

1. `Workload` — шаблон політики планування.
2. `PodGroup` — екземпляр під час виконання.
3. `Pods` — з `spec.schedulingGroup.podGroupName`, що вказує на `PodGroup`.

Якщо `PodGroup` включає `spec.workloadRef`, який вказує на `Workload`, що не існує (або видаляється), API-сервер відхиляє запит на створення `PodGroup`. Вказаний `Workload` повинен існувати перед створенням `PodGroup`.

Якщо `Pod` посилається на `PodGroup`, який ще не існує, `Pod` залишається в стані очікування. Планувальник автоматично ставить `Pod` у чергу для планування, як тільки `PodGroup` буде створено.

## Захист від видалення {#deletion-protection}

`PodGroup` не може бути повністю видалено, поки будь-які його Podʼи все ще працюють. Спеціальний завершувач забезпечує блокування видалення, поки всі `Pods`, що посилаються на `PodGroup`, не досягнуть термінальної фази (`Succeeded` або `Failed`).

## PodGroups, керовані контролером та користувачем {#controller-managed-and-user-managed-podgroups}

У більшості випадків контролери робочих навантажень (наприклад, Job) створюють `PodGroups` автоматично (керовані контролером). Контролер визначає `podGroupName` для кожного Podʼа під час створення, аналогічно тому, як `DaemonSet` встановлює спорідненість вузлів для кожного Podʼа.

Якщо вам потрібно більше контролю над іменуванням та життєвим циклом, ви можете безпосередньо створювати обʼєкти `PodGroup` та самостійно встановлювати `spec.schedulingGroup.podGroupName` у своїх шаблонах Podʼів (керовані користувачем). Це надає вам повний контроль над створенням та іменуванням `PodGroup`.

## Обмеження {#limitations}

* Всі Podʼи в `PodGroup` мають використовувати той самий `.spec.schedulerName`. Якщо виявлено невідповідність, планувальник установлює стан `PodGroupInitiallyScheduled=False` з причиною `PodGroupError` і не планує групу.
* Всі Podʼи в `PodGroup` мають використовувати той самий `.spec.priority`, що й сам PodGroup. Якщо виявлено невідповідність, планувальник установлює стан `PodGroupInitiallyScheduled=False` з причиною `PodGroupError` і не планує групу.
* Всі Podʼи в `PodGroup` мають використовувати ту саму `.spec.preemptionPolicy`, що й сам PodGroup (або для застарілих обʼєктів PodGroup без установленого `preemptionPolicy`, усі Podʼи в групі мають спільну `.spec.preemptionPolicy`). Якщо виявлено невідповідність, планувальник установлює стан `PodGroupInitiallyScheduled=False` з причиною `PodGroupError` і не планує групу.
* Поле `spec.schedulingGroup` Podʼа є незмінним. Після встановлення Pod не може перейти до іншого PodGroup.
* Максимальна кількість `PodGroupTemplates` в одному `Workload` становить 8.
* Планувальник не оновлює інформацію про статус поточного робочого стану PodGroup або подальші спроби планування після початкового розміщення. Отже, статус PodGroup не оновлюється, коли наявні Podʼи зазнають збою, виселяються або завершуються, або коли нововиявлені Podʼи не вдається запланувати.

## {{% heading "whatsnext" %}} {#what-s-next}

* Ознайомтеся з оглядом та структурою [API PodGroup](/docs/concepts/workloads/podgroup-api/).
* Дізнайтеся про [Workload API](/docs/concepts/workloads/workload-api/), який надає `PodGroupTemplates`.
* Дізнайтеся, як Podʼи посилаються на свій PodGroup через поле [групи планування](/docs/concepts/workloads/pods/scheduling-group/).
* Ознайомтеся з алгоритмом [групового планування](/docs/concepts/scheduling-eviction/gang-scheduling/).
* Прочитайте [політики планування PodGroup](/docs/concepts/workloads/workload-api/policies/), щоб дізнатися більше про `basic` та `gang`.
