---
linktitle: История релизов
title: Релизы
type: docs
layout: release-info
notoc: true
---

<!-- overview -->

Проект Kubernetes поддерживает ветки трёх последних минорных версий
({{< skew latestVersion >}}, {{< skew prevMinorVersion >}}, {{< skew oldestMinorVersion >}}).
Начиная с Kubernetes 1.19, каждая минорная версия получает патч-релизы
[примерно в течение года](/releases/patch-releases/#support-period).
Для Kubernetes 1.18 и более ранних версий этот срок составлял около девяти месяцев.

Версии Kubernetes обозначаются как **x.y.z**, где **x** — мажорная версия,
**y** — минорная версия, а **z** — патч-версия. Эти термины соответствуют
[спецификации семантического версионирования](https://semver.org/lang/ru/).

Подробнее о том, какие версии компонентов могут работать вместе,
читайте в [политике совместимости версий](/releases/version-skew-policy/).

<!-- body -->

## История релизов

{{< release-data >}}

## Релизы с завершённой поддержкой

Ниже перечислены версии Kubernetes, поддержка которых завершилась.

<details>
  <summary>Показать релизы с завершённой поддержкой</summary>
  {{< note >}}
  Эти версии больше не получают обновлений безопасности и исправлений ошибок.
  Если вы используете одну из них, проект Kubernetes настоятельно рекомендует
  перейти на [поддерживаемую версию](#история-релизов).
  {{< /note >}}

  {{< eol-releases >}}
</details>

## Следующий релиз

См. [график подготовки](https://github.com/kubernetes/sig-release/tree/master/releases/release-{{< skew nextMinorVersion >}})
следующего релиза Kubernetes **{{< skew nextMinorVersion >}}**.

{{< note >}}
На ранних этапах планирования ссылка на график может быть временно недоступна.
Актуальную информацию можно найти в [репозитории SIG Release](https://github.com/kubernetes/sig-release/tree/master/releases).
{{< /note >}}

## Полезные ресурсы

В материалах [команды по выпуску Kubernetes](https://github.com/kubernetes/sig-release/tree/master/release-team)
описаны роли участников и процесс подготовки релизов.
