---
title: Pod Security Admission
description: >
  Обзор контроллера допуска Pod Security Admission, который может применять стандарты
  безопасности подов.
content_type: concept
weight: 20
---

<!-- overview -->

{{< feature-state for_k8s_version="v1.25" state="stable" >}}

[Стандарты безопасности подов](/docs/concepts/security/pod-security-standards/) (Pod Security
Standards) в Kubernetes определяют различные уровни изоляции для подов. С их помощью можно
понятно и единообразно задавать, как ограничивать поведение подов.

В Kubernetes есть встроенный {{< glossary_tooltip text="контроллер допуска"
term_id="admission-controller" >}} _Pod Security_, который применяет стандарты безопасности подов.
Ограничения безопасности подов применяются на уровне
{{< glossary_tooltip text="пространства имён" term_id="namespace" >}} при создании подов.

### Встроенное применение Pod Security Admission {#built-in-pod-security-admission-enforcement}

Эта страница — часть документации Kubernetes v{{< skew currentVersion >}}.
Если вы используете другую версию Kubernetes, обратитесь к документации для этой версии.

<!-- body -->

## Уровни безопасности подов {#pod-security-levels}

Pod Security Admission предъявляет требования к
[контексту безопасности](/docs/tasks/configure-pod-container/security-context/) пода (Security
Context) и другим связанным полям в соответствии с тремя уровнями, определёнными
[стандартами безопасности подов](/docs/concepts/security/pod-security-standards):
`privileged`, `baseline` и `restricted`. Подробное описание этих требований приведено на странице
[Стандарты безопасности подов](/docs/concepts/security/pod-security-standards).

## Метки Pod Security Admission для пространств имён {#pod-security-admission-labels-for-namespaces}

Когда функциональность включена или вебхук установлен, для каждого пространства имён можно
настроить режим контроля допуска, который будет использоваться для безопасности подов.
Kubernetes определяет набор {{< glossary_tooltip term_id="label" text="меток" >}}, с помощью
которых можно указать, какой из предопределённых уровней стандартов безопасности подов
использовать в пространстве имён. Выбранная метка определяет, что делает
{{< glossary_tooltip text="управляющий слой" term_id="control-plane" >}} при обнаружении
возможного нарушения:

{{< table caption="Режимы Pod Security Admission" >}}
Режим | Описание
:---------|:------------
**enforce** | Нарушение политики приводит к отклонению пода.
**audit** | Нарушение политики приводит к добавлению аннотации аудита к событию, записанному в [журнал аудита](/docs/tasks/debug/debug-cluster/audit/), но в остальном под разрешается.
**warn** | Нарушение политики приводит к показу предупреждения пользователю, но в остальном под разрешается.
{{< /table >}}

Пространство имён может настроить любой из режимов или все режимы сразу и даже задать разные
уровни для разных режимов.

Для каждого режима есть две метки, которые определяют используемую политику:

```yaml
# Метка уровня для режима указывает, какой уровень политики применять в этом режиме.
#
# MODE должен быть одним из `enforce`, `audit` или `warn`.
# LEVEL должен быть одним из `privileged`, `baseline` или `restricted`.
pod-security.kubernetes.io/<MODE>: <LEVEL>

# Необязательно: метка версии для режима, с помощью которой можно закрепить политику
# в той версии, которая поставлялась с определённой минорной версией Kubernetes
# (например, v{{< skew currentVersion >}}).
#
# MODE должен быть одним из `enforce`, `audit` или `warn`.
# VERSION должна быть допустимой минорной версией Kubernetes или `latest`.
pod-security.kubernetes.io/<MODE>-version: <VERSION>
```

Пример использования приведён на странице
[Применение стандартов безопасности подов с помощью меток пространства имён](/docs/tasks/configure-pod-container/enforce-standards-namespace-labels).

## Ресурсы рабочих нагрузок и шаблоны подов {#workload-resources-and-pod-templates}

Поды часто создаются косвенно — через [объект рабочей нагрузки](/docs/concepts/workloads/controllers/),
например {{< glossary_tooltip term_id="deployment" >}} или {{< glossary_tooltip term_id="job">}}.
Объект рабочей нагрузки определяет _шаблон пода_, а
{{< glossary_tooltip term_id="controller" text="контроллер" >}} ресурса рабочей нагрузки создаёт
поды на основе этого шаблона. Чтобы нарушения обнаруживались как можно раньше, режимы audit и
warn применяются и к ресурсам рабочих нагрузок. Однако режим enforce к ресурсам рабочих нагрузок
**не** применяется — только к создаваемым на их основе объектам подов.

## Исключения {#exemptions}

Можно задать _исключения_ из применения политики безопасности подов, чтобы разрешить создание
подов, которые иначе были бы запрещены политикой соответствующего пространства имён.
Исключения можно статически задать в
[конфигурации контроллера допуска](/docs/tasks/configure-pod-container/enforce-standards-admission-controller/#configure-the-admission-controller).

Исключения нужно перечислять явно. Запросы, соответствующие критериям исключения,
контроллер допуска _игнорирует_ (все действия `enforce`, `audit` и `warn` пропускаются).
Исключения задаются по следующим признакам:

- **Имена пользователей (Usernames):** игнорируются запросы от пользователей, чьё
  аутентифицированное (или используемое при имперсонации) имя входит в исключения.
- **Имена RuntimeClass (RuntimeClassNames):** игнорируются поды и
  [ресурсы рабочих нагрузок](#workload-resources-and-pod-templates), в которых указано имя
  класса среды выполнения из исключений.
- **Пространства имён (Namespaces):** игнорируются поды и
  [ресурсы рабочих нагрузок](#workload-resources-and-pod-templates) в пространстве имён из
  исключений.

{{< caution >}}

Большинство подов создаётся контроллером в ответ на
[ресурс рабочей нагрузки](#workload-resources-and-pod-templates). Это значит, что исключение
для конечного пользователя освободит его от проверок только при создании подов напрямую, но не
при создании ресурса рабочей нагрузки. Служебные учётные записи контроллеров (например,
`system:serviceaccount:kube-system:replicaset-controller`), как правило, не следует добавлять в
исключения: это неявно освободит от проверок любого пользователя, который может создавать
соответствующий ресурс рабочей нагрузки.

{{< /caution >}}

Обновления следующих полей пода не проверяются политикой. Это значит, что если запрос на
обновление пода изменяет только эти поля, он не будет отклонён, даже если под нарушает текущий
уровень политики:

- Любые обновления метаданных, **кроме** изменений аннотаций seccomp или AppArmor:
  - `seccomp.security.alpha.kubernetes.io/pod` (устарела)
  - `container.seccomp.security.alpha.kubernetes.io/*` (устарела)
  - `container.apparmor.security.beta.kubernetes.io/*` (устарела)
- Допустимые обновления `.spec.activeDeadlineSeconds`
- Допустимые обновления `.spec.tolerations`

## Метрики {#metrics}

kube-apiserver предоставляет следующие метрики Prometheus:

- `pod_security_errors_total`: количество ошибок, которые помешали обычной проверке.
  Некритичные ошибки могут привести к тому, что для применения будет использован последний
  профиль restricted.
- `pod_security_evaluations_total`: количество выполненных проверок политики, не считая
  игнорируемых или исключённых запросов.
- `pod_security_exemptions_total`: количество исключённых запросов, не считая игнорируемых или
  не подпадающих под проверку.

## {{% heading "whatsnext" %}}

- [Стандарты безопасности подов](/docs/concepts/security/pod-security-standards)
- [Применение стандартов безопасности подов](/docs/setup/best-practices/enforcing-pod-security-standards)
- [Применение стандартов безопасности подов с помощью настройки встроенного контроллера допуска](/docs/tasks/configure-pod-container/enforce-standards-admission-controller)
- [Применение стандартов безопасности подов с помощью меток пространства имён](/docs/tasks/configure-pod-container/enforce-standards-namespace-labels)

Если вы используете более старую версию Kubernetes и хотите обновиться до версии, в которой
нет PodSecurityPolicy, прочитайте руководство
[Миграция с PodSecurityPolicy на встроенный контроллер допуска PodSecurity](/docs/tasks/configure-pod-container/migrate-from-psp).
