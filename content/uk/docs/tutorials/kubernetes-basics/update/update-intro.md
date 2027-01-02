---
title: Виконання поетапного оновлення
weight: 10
---

## {{% heading "objectives" %}} {#objectives}

Виконайте поетапне оновлення (rolling update) за допомогою kubectl.

## {{% heading "prerequisites" %}} {#before-you-begin}

Команди оболонки в цьому посібнику використовують синтаксис оболонки POSIX, який підтримується стандартними оболонками у більшості систем Linux та macOS (наприклад, bash, zsh або sh). Користувачі Windows повинні використовувати оболонку, сумісну з POSIX, таку як [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/install) або [Git Bash](https://gitforwindows.org/), щоб виконувати команди у наведеному вигляді. Команди, що використовують `export`, `$()` та подібні конструкції, **не** сумісні з PowerShell або командним рядком Windows.

## Оновлення застосунку {#updating-an-application}

{{% alert %}}
_Поетапні оновлення дають змогу оновлювати Deployment без простою, поступово замінюючи екземпляри Podʼів новими._
{{% /alert %}}

Користувачі очікують, що застосунки будуть доступні постійно, а від розробників очікують випуску нових версій по кілька разів на день. У Kubernetes це робиться за допомогою поетапних оновлень. **Поетапне оновлення (rolling update)** дає змогу оновити Deployment без простою. Це досягається поступовою заміною поточних Podʼів новими. Нові Podʼи плануються на вузли з доступними ресурсами, а Kubernetes чекає, доки ці нові Podʼи запустяться, перш ніж видалити старі Podʼи.

У попередньому модулі ми масштабували наш застосунок до кількох екземплярів. Це потрібно, щоб виконувати оновлення без впливу на доступність застосунку. Стандартно максимальна кількість Podʼів, які можуть бути недоступні під час оновлення, і максимальна кількість нових Podʼів, які можуть бути створені, дорівнює одному. Обидва параметри можна задати як числом, так і у відсотках (від кількості Podʼів). У Kubernetes оновлення мають версії, і будь-яке оновлення Deployment можна повернути до попередньої (стабільної) версії.

## Огляд поетапних оновлень {#rolling-updates-overview}

<!-- animation -->

{{< tutorials/carousel id="myCarousel" interval="3000" >}}
  {{< tutorials/carousel-item
      image="/docs/tutorials/kubernetes-basics/public/images/module_06_rollingupdates1.svg"
      active="true" >}}

  {{< tutorials/carousel-item
      image="/docs/tutorials/kubernetes-basics/public/images/module_06_rollingupdates2.svg" >}}

  {{< tutorials/carousel-item
      image="/docs/tutorials/kubernetes-basics/public/images/module_06_rollingupdates3.svg" >}}

  {{< tutorials/carousel-item
      image="/docs/tutorials/kubernetes-basics/public/images/module_06_rollingupdates4.svg" >}}
{{< /tutorials/carousel >}}

{{% alert %}}
Якщо Deployment публічно доступний, Service спрямовуватиме трафік лише на Podʼи, які можуть обробляти запити. Це гарантує, що користувачі й далі матимуть доступ до застосунку під час оновлення.
{{% /alert %}}

Під час поетапного оновлення така поведінка підтримує доступність застосунку, спрямовуючи трафік лише до Podʼів, які обслуговують запити. Поетапні оновлення дають змогу виконувати такі дії:

* Просування застосунку з одного середовища в інше (через оновлення образів контейнерів)
* Відкат до попередніх версій
* Безперервна інтеграція та безперервна доставка застосунків без простою

У цьому інтерактивному посібнику ми оновимо наш застосунок до нової версії, а також виконаємо відкат.

### Оновлення версії застосунку {#update-the-version-of-the-app}

Щоб вивести список Deployment, виконайте підкоманду `get deployments`:

```shell
kubectl get deployments
```

Для виведення списку запущених Podʼів виконайте команду `get pods`:

```shell
kubectl get pods
```

Щоб переглянути поточну версію образу застосунку, виконайте підкоманду `describe pods` і знайдіть поле `Image`:

```shell
kubectl describe pods
```

Для оновлення образу застосунку до версії 2 використовуйте команду `set image`, за якою йде назва Deployment та нова версія образу:

```shell
kubectl set image deployments/kubernetes-bootcamp kubernetes-bootcamp=docker.io/jocatalin/kubernetes-bootcamp:v2
```

Команда повідомила Deployment, що для вашого застосунку слід використовувати інший образ, і запустила поетапне оновлення. Перевірте стан нових Podʼів і подивіться, як старий завершує роботу, за допомогою підкоманди `get pods`:

```shell
kubectl get pods
```

### Перевірка оновлення {#verify-an-update}

Спочатку перевірте, чи працює Service, оскільки ви могли видалити його на попередньому кроці посібника: виконайте `describe services/kubernetes-bootcamp`. Якщо його немає, ви можете створити його знову так:

```shell
kubectl expose deployment/kubernetes-bootcamp --type="NodePort" --port 8080
```

Створіть змінну середовища з іменем `NODE_PORT` зі значенням призначеного порту вузла:

```shell
export NODE_PORT="$(kubectl get services/kubernetes-bootcamp -o go-template='{{(index .spec.ports 0).nodePort}}')"
echo "NODE_PORT=$NODE_PORT"
```

Потім виконайте `curl` на відкриті IP-адресу та порт:

```shell
curl http://"$(minikube ip):$NODE_PORT"
```

Щоразу, коли ви виконуєте команду `curl`, ви потраплятимете на інший Pod. Зверніть увагу, що всі Podʼи тепер працюють на останній версії (`v2`).

Ви також можете підтвердити оновлення, використовуючи команду `rollout status`:

```shell
kubectl rollout status deployments/kubernetes-bootcamp
```

Для перегляду поточної версії образу застосунку виконайте команду `describe pods`:

```shell
kubectl describe pods
```

У полі `Image` виводу переконайтеся, що ви використовуєте останню версію образу (`v2`).

### Відкат оновлення {#roll-back-an-update}

Виконаймо ще одне оновлення і спробуймо розгорнути образ з теґом `v10`:

```shell
kubectl set image deployments/kubernetes-bootcamp kubernetes-bootcamp=gcr.io/google-samples/kubernetes-bootcamp:v10
```

Скористайтеся `get deployments`, щоб переглянути стан Deployment:

```shell
kubectl get deployments
```

Зверніть увагу, що вивід не вказує бажану кількість доступних Podʼів. Використайте команду `get pods`, щоб вивести список всіх Podʼів:

```shell
kubectl get pods
```

Зверніть увагу, що деякі Podʼи мають статус `ImagePullBackOff`.

Щоб отримати більше відомостей про проблему, використовуйте команду `describe pods` із прапорцем `--show-events`:

```shell
kubectl describe pods --show-events=true
```

У розділі `Events` виводу для проблемних Podʼів зверніть увагу, що версії образу `v10` у репозиторії немає.

Щоб повернути Deployment до останньої робочої версії, скористайтеся підкомандою `rollout undo`:

```shell
kubectl rollout undo deployments/kubernetes-bootcamp
```

Команда `rollout undo` повертає Deployment до попереднього відомого стану (`v2` образу). Оновлення мають версії, і ви можете повернутися до будь-якого раніше відомого стану Deployment.

Використайте команду `get pods`, щоб знову вивести список Podʼів:

```shell
kubectl get pods
```

Щоб перевірити образ, розгорнутий на запущених Podʼах, скористайтеся підкомандою `describe pods`:

```shell
kubectl describe pods
```

Deployment знову використовує стабільну версію застосунку (`v2`). Відкат був успішним.

Не забудьте очистити свій локальний кластер.

```shell
kubectl delete deployments/kubernetes-bootcamp services/kubernetes-bootcamp
```

## {{% heading "whatsnext" %}} {#what-s-next}

* Дізнайтесь більше про [Deployments](/docs/concepts/workloads/controllers/deployment/).
