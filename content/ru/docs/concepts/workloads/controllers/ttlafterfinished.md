---
title: Автоматическая очистка завершённых Job
content_type: concept
weight: 70
description: >-
  Механизм TTL (time-to-live) для очистки старых Job, выполнение которых завершено.
---

<!-- overview -->

{{< feature-state for_k8s_version="v1.23" state="stable" >}}

Когда Job завершился, полезно какое-то время хранить его в API (а не удалять сразу),
чтобы можно было узнать, выполнился ли он успешно или завершился с ошибкой.

В Kubernetes {{<glossary_tooltip text="контроллер" term_id="controller">}} TTL-after-finished
предоставляет механизм TTL (time to live — время жизни), который ограничивает время жизни
объектов Job, завершивших выполнение.

<!-- body -->

## Очистка завершённых Job {#cleanup-for-finished-jobs}

Контроллер TTL-after-finished поддерживается только для Job. С помощью этого механизма можно
автоматически очищать завершённые Job (в состоянии `Complete` или `Failed`), указав
поле `.spec.ttlSecondsAfterFinished` в Job, как в этом
[примере](/docs/concepts/workloads/controllers/job/#clean-up-finished-jobs-automatically).

Контроллер TTL-after-finished считает, что Job можно очистить через TTL секунд
после его завершения. Отсчёт начинается, когда условие статуса Job меняется и показывает,
что Job находится в состоянии `Complete` или `Failed`; как только TTL истекает,
Job становится доступен для
[каскадного](/ru/docs/concepts/architecture/garbage-collection/#cascading-deletion) удаления.
Когда контроллер TTL-after-finished очищает Job, он удаляет его каскадно, то есть вместе
с зависимыми от него объектами.

Kubernetes соблюдает гарантии жизненного цикла объекта Job, например ожидает
выполнения [финализаторов](/ru/docs/concepts/overview/working-with-objects/finalizers/).

Задать TTL в секундах можно в любой момент. Вот несколько примеров того, как задать
поле `.spec.ttlSecondsAfterFinished` у Job:

* Указать это поле в манифесте Job, чтобы Job автоматически очищался через некоторое
  время после завершения.
* Вручную задать это поле у существующих, уже завершённых Job, чтобы они стали доступны
  для очистки.
* Использовать
  [изменяющий вебхук допуска (mutating admission webhook)](/docs/reference/access-authn-authz/admission-controllers/#mutatingadmissionwebhook),
  чтобы динамически задавать это поле при создании Job. Администраторы кластера могут
  использовать это, чтобы применять политику TTL для завершённых Job.
* Использовать
  [изменяющий вебхук допуска (mutating admission webhook)](/docs/reference/access-authn-authz/admission-controllers/#mutatingadmissionwebhook),
  чтобы динамически задавать это поле после завершения Job и выбирать разные значения TTL
  в зависимости от статуса Job и меток. В этом случае вебхук должен отслеживать изменения
  `.status` у Job и задавать TTL только тогда, когда Job помечается как завершённый.
* Написать собственный контроллер для управления TTL очистки у Job, которые соответствуют
  определённому {{< glossary_tooltip term_id="selector" text="селектору" >}}.

## Ограничения {#caveats}

### Изменение TTL для завершённых Job {#updating-ttl-for-finished-jobs}

Период TTL, например поле `.spec.ttlSecondsAfterFinished` у Job, можно изменить
после создания или завершения Job. Если продлить период TTL после того, как текущий
период `ttlSecondsAfterFinished` уже истёк, Kubernetes не гарантирует сохранение этого Job,
даже если запрос на продление TTL вернул успешный ответ API.

### Расхождение времени {#time-skew}

Поскольку контроллер TTL-after-finished определяет, истёк ли TTL, по временным меткам,
хранящимся в Job, эта функция чувствительна к расхождению времени в кластере. Из-за него
управляющий слой (control plane) может очистить объекты Job не в тот момент.

Часы не всегда идут точно, но расхождение должно быть очень небольшим.
Учитывайте этот риск, когда задаёте ненулевой TTL.

## {{% heading "whatsnext" %}}

* Прочитайте об [автоматической очистке Job](/docs/concepts/workloads/controllers/job/#clean-up-finished-jobs-automatically)

* Ознакомьтесь с [предложением по улучшению Kubernetes](https://github.com/kubernetes/enhancements/blob/master/keps/sig-apps/592-ttl-after-finish/README.md)
  (KEP, Kubernetes Enhancement Proposal) о добавлении этого механизма.
