---
layout: blog
title: "Kubernetes v1.38: Налаштування користувача kubectl (kuberc) тепер мають статус стабільного функціоналу"
date: 2026-12-21T10:30:00-08:00
slug: kubernetes-v1-38-kubectl-kuberc-stable
author: >
  [Maciej Szulik](https://github.com/soltysh) (Defense Unicorns, Inc.)
translator: >
  [Андрій Головін](https://github.com/Andygol)
---

Kubernetes завжди досить суворо дотримувався зворотної сумісності. Про це можна прочитати в [політиці сумісності версій](/releases/version-skew-policy/#kubectl) або [політиці застарівання](/docs/reference/deprecation-policy/#deprecating-a-flag-or-cli). З одного боку, така надійна гарантія дає змогу користувачам покладатися на незмінну поведінку kubectl у різних версіях. Водночас це створює значний тиск на супроводжувачів kubectl, які мають забезпечувати виконання цієї обіцянки. На жаль, іноді це не дає змоги запроваджувати несумісні зміни, навіть якщо вони захистили б користувачів від ненавмисного видалення даних. `kuberc` розвʼязує цю проблему, даючи кожному користувачеві змогу добровільно ввімкнути безпечнішу поведінку, не порушуючи роботу чужих сценаріїв. Тому від імені Kubernetes SIG CLI радий повідомити, що в межах випуску 1.38 налаштування користувача kubectl (`kuberc`) переходять до стабільного статусу.

Функціональність `kuberc` можна поділити на три основні категорії:

1. _Псевдоніми_ дають змогу створювати коротші варіанти вбудованих команд kubectl, за потреби з наперед заданими прапорцями й аргументами.
2. _Типові значення_ дають змогу задавати стандартні значення прапорців kubectl.
3. _Політика втулків облікових даних_ визначає, які втулки облікових даних може запускати kubectl.

## Як це працює {#how-it-works}

Повний опис функції доступний у [нашій офіційній документації](/docs/reference/kubectl/kuberc/), а цей допис коротко познайомить вас із налаштуванням kubectl.

`kuberc` — це файл конфігурації, подібний до інших знайомих вам файлів. Типово він розташований у `~/.kube/kuberc` і завантажується kubectl під час кожного запуску команди. Створювати його вручну не потрібно: запустіть `kubectl kuberc view`, і якщо файл відсутній, kubectl запропонує створити його:

{{< note >}}
Переконайтеся, що використовуєте kubectl v1.38 або новішу версію.
{{< /note >}}

```
$ kubectl kuberc view
kuberc file not found at /home/user/.kube/kuberc
Would you like to generate a default kuberc file with recommended options? (y/N): y
Updated /home/user/.kube/kuberc
```

Якщо відповісти `y`, файл буде створено з [рекомендованими типовими параметрами Kubernetes](/docs/reference/kubectl/kuberc/#suggested-defaults):

- команди `apply` типово використовуватимуть `--server-side`;
- команди `delete` типово використовуватимуть `--interactive`.

Нижче показано записи `kuberc` для цих двох параметрів:

```yaml
apiVersion: kubectl.config.k8s.io/v1
kind: Preference
defaults:
- command: apply
  options:
  - default: "true"
    name: server-side
- command: delete
  options:
  - default: "true"
    name: interactive
```

Керувати файлом можна безпосередньо, редагуючи його, або за допомогою команди `kubectl kuberc`, що має дві підкоманди: `view`, показану раніше, для перегляду поточного файлу, і `set` для задання значень у його розділах.

## Псевдоніми {#aliases}

Псевдоніми призначені для скорочення часто вживаних команд або налаштування поведінки команд kubectl. Наприклад, можна створити скорочення для розширеної команди `kubectl get`:

```bash
kubectl kuberc set --section aliases --name gj --command get --option output=json
```

У файлі `kuberc` буде додано такий розділ:

```yaml
aliases:
- command: get
  name: gj
  options:
  - default: json
    name: output
```

Тепер команда `kubectl gj` виконає `kubectl get`, типово задавши `output=json`.

## Типові значення {#defaults}

Розділ типових значень було заповнено раніше, коли я показував приклад запуску `kubectl kuberc view`. Наразі він містить два значення: `--server-side=true` для `kubectl apply` і `--interactive=true` для `kubectl delete`. Як і раніше, інші команди можна налаштувати за допомогою `kubectl kuberc set`. Еквівалентні команди `kubectl kuberc set` для цих двох значень:

```bash
kubectl kuberc set --section defaults --command apply --option server-side=true
```

```bash
kubectl kuberc set --section defaults --command delete --option interactive=true
```

## Політика втулків облікових даних {#credential-plugin-policy}

[Втулки облікових даних](/docs/reference/access-authn-authz/authentication/#client-go-credential-plugins) дають користувачам змогу запускати бінарні файли, які отримують облікові дані для автентифікації клієнта в кластері. На жаль, цей механізм не дає змоги обмежити перелік бінарних файлів, які можна запускати. Тому [SIG CLI](https://www.kubernetes.dev/community/community-groups/sigs/cli/) спільно із [SIG Auth](https://git.k8s.io/community/sig-auth) вирішила дозволити користувачам обмежувати бінарні файли, які можуть запускатися як втулки облікових даних.

Найпростіший і [рекомендований](/docs/reference/kubectl/kuberc/#credential-plugin-policy) варіант — політика `DenyAll`, яка забороняє запуск усіх втулків exec:

```bash
kubectl kuberc set --section credentialplugin --policy DenyAll
```

Це еквівалентно такому запису `kuberc`:

```yaml
credentialPluginPolicy: DenyAll
```

Користувачі можуть вибрати одну з трьох доступних політик:

- `AllowAll` — обмежень на бінарні файли немає; це типова поведінка для зворотної сумісності.
- `DenyAll` — жоден бінарний файл не може запускатися як втулок облікових даних.
- `Allowlist` — запускати як втулки облікових даних можна лише бінарні файли з явного списку дозволених.

Уся потрібна інформація доступна в [нашій офіційній документації](/docs/reference/kubectl/kuberc/#credential-plugin-policy).

## Налагодження {#debugging}

Якщо маєте сумніви, запускайте `kubectl` із підвищеною деталізацією виводу. Рівень `-v=5` надає всю налагоджувальну інформацію цієї функції, яка буде важливою під час повідомлення про проблеми.

## Що далі? {#what-s-next}

Сподіваюся, налаштування користувача kubectl відкриють нові можливості для Kubernetes і його користувачів. Існує ще багато налаштувань і параметрів, які дають змогу змінювати роботу kubectl, але в цьому короткому дописі ми не змогли розглянути їх усі. Докладніше можна дізнатися в офіційній [документації kuberc](/docs/reference/kubectl/kuberc/).

## Долучайтеся {#get-involved}

Налаштування користувача kubectl перейшли до стабільного статусу, але це не означає, що роботу завершено. Ми хотіли б почути, які ще проблеми ви хочете розвʼязати. Долучайтеся до каналу [Slack SIG CLI](https://kubernetes.slack.com/archives/C2GL57FJ4) або створіть запит у [репозиторії kubectl](https://git.k8s.io/kubectl/). Також можна долучатися до наших [зустрічей спільноти](https://www.kubernetes.dev/community/community-groups/sigs/cli/#meetings), які проходять щосереди через тиждень, і поділитися своїм досвідом.
