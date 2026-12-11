---
layout: blog
title: 'Kubernetes 1.31: точне керування SupplementalGroups'
date: 2024-08-22
slug: fine-grained-supplementalgroups-control
author: >
  Shingo Omura (Woven By Toyota)
translator: >
  [Андрій Головін](https://github.com/Andygol)
---

У цьому дописі розглянуто нову функцію Kubernetes 1.31, яка покращує обробку додаткових груп у контейнерах Podʼів.

## Мотивація: неявне членство в групах, визначене у файлі `/etc/group` образу контейнера {#motivation-implicit-group-memberships-defined-in-etc-group-in-the-container-image}

Хоча багатьом користувачам та адміністраторам кластерів Kubernetes така поведінка може бути невідома, стандартно Kubernetes _обʼєднує_ відомості про групи з Podʼа з відомостями, визначеними у файлі `/etc/group` образу контейнера.

Розгляньмо приклад. У наведеному нижче Podʼі у контексті безпеки вказано `runAsUser=1000`, `runAsGroup=3000` і `supplementalGroups=4000`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: implicit-groups
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    supplementalGroups: [4000]
  containers:
  - name: ctr
    image: registry.k8s.io/e2e-test-images/agnhost:2.45
    command: [ "sh", "-c", "sleep 1h" ]
    securityContext:
      allowPrivilegeEscalation: false
```

Яким буде результат виконання команди `id` у контейнері `ctr`?

```console
# Створіть Pod:
$ kubectl apply -f https://k8s.io/blog/2024/08/22/fine-grained-supplementalgroups-control/implicit-groups.yaml

# Переконайтеся, що контейнер Podʼа запущено:
$ kubectl get pod implicit-groups

# Перевірте команду id:
$ kubectl exec implicit-groups -- id
```

Результат буде схожим на цей:

```none
uid=1000 gid=3000 groups=3000,4000,50000
```

Звідки взявся ідентифікатор групи `50000` у додаткових групах (поле `groups`), якщо його взагалі не вказано в маніфесті Podʼа? Відповідь — файл `/etc/group` в образі контейнера.

Перевірка вмісту файлу `/etc/group` в образі контейнера має показати щось подібне:

```console
$ kubectl exec implicit-groups -- cat /etc/group
...
user-defined-in-image:x:1000:
group-defined-in-image:x:50000:user-defined-in-image
```

Отже, основний користувач контейнера з ідентифікатором `1000` належить до групи `50000`, зазначеної в останньому рядку.

Таким чином, членство в групах, визначене у файлі `/etc/group` образу контейнера для його основного користувача, _неявно_ обʼєднується з відомостями з Podʼа. Зауважте, що це було проєктне рішення, успадковане поточними реалізаціями CRI від Docker; спільнота фактично не переглядала його до цього часу.

### У чому проблема? {#whats-wrong-with-it}

_Неявно_ обʼєднані відомості про групи з файлу `/etc/group` образу контейнера можуть викликати проблеми, зокрема під час доступу до томів (докладніше див. [kubernetes/kubernetes#112879](https://issue.k8s.io/112879)), оскільки дозволи на файли в Linux контролюються UID/GID. Ще гірше те, що неявні GID з `/etc/group` неможливо виявити або перевірити засобами контролю політик, адже маніфест не містить жодних відомостей про ці неявні групи. Це також може становити загрозу безпеці Kubernetes.

## Точне керування SupplementalGroups у Podʼі: `SupplementaryGroupsPolicy` {#fine-grained-supplementalgroups-control-in-a-pod-supplementarygroupspolicy}

Щоб розвʼязати цю проблему, у Kubernetes 1.31 до `.spec.securityContext` Podʼа додано нове поле `supplementalGroupsPolicy`.

Це поле дає змогу керувати способом обчислення додаткових груп для процесів контейнерів у Podʼі. Доступні такі політики:

* _Merge_: членство в групах, визначене у файлі `/etc/group` для основного користувача контейнера, буде обʼєднано. Якщо політику не вказано, застосовується саме вона (тобто зберігається попередня поведінка для зворотної сумісності).

* _Strict_: до додаткових груп процесів контейнера додаються лише ідентифікатори груп, указані в полях `fsGroup`, `supplementalGroups` або `runAsGroup`. Членство в групах, визначене у файлі `/etc/group` для основного користувача контейнера, не обʼєднується.

Розгляньмо роботу політики `Strict`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: strict-supplementalgroups-policy
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    supplementalGroups: [4000]
    supplementalGroupsPolicy: Strict
  containers:
  - name: ctr
    image: registry.k8s.io/e2e-test-images/agnhost:2.45
    command: [ "sh", "-c", "sleep 1h" ]
    securityContext:
      allowPrivilegeEscalation: false
```

```console
# Створіть Pod:
$ kubectl apply -f https://k8s.io/blog/2024/08/22/fine-grained-supplementalgroups-control/strict-supplementalgroups-policy.yaml

# Переконайтеся, що контейнер Podʼа запущено:
$ kubectl get pod strict-supplementalgroups-policy

# Перевірте ідентичність процесу:
$ kubectl exec -it strict-supplementalgroups-policy -- id
```

Результат буде схожим на цей:

```none
uid=1000 gid=3000 groups=3000,4000
```

Як бачите, політика `Strict` може вилучити групу `50000` зі списку `groups`.

Отже, застосування `supplementalGroupsPolicy: Strict` (з контролем за допомогою певного механізму політик) допомагає запобігти появі в Podʼі неявних додаткових груп.

{{< note >}}
Насправді цього недостатньо, оскільки контейнер із достатніми привілеями або можливостями може змінити ідентичність свого процесу. Докладніше див. наступний розділ.
{{< /note >}}

## Призначена ідентичність процесу у статусі Podʼа {#attached-process-identity-in-pod-status}

Ця функція також надає ідентичність процесу, призначену першому процесу контейнера, через поле `.status.containerStatuses[].user.linux`. Це допомагає перевірити, чи додано неявні ідентифікатори груп.

```yaml
...
status:
  containerStatuses:
  - name: ctr
    user:
      linux:
        gid: 3000
        supplementalGroups:
        - 3000
        - 4000
        uid: 1000
...
```

{{< note >}}
Зверніть увагу: значення в полі `.status.containerStatuses[].user.linux` — це ідентичність процесу, призначена під час запуску першого процесу контейнера. Якщо контейнер має достатні привілеї, щоб викликати системні виклики, повʼязані з ідентичністю процесу (наприклад, [`setuid(2)`](https://man7.org/linux/man-pages/man2/setuid.2.html), [`setgid(2)`](https://man7.org/linux/man-pages/man2/setgid.2.html) або [`setgroups(2)`](https://man7.org/linux/man-pages/man2/setgroups.2.html)), процес контейнера може змінити свою ідентичність. Тому _фактична_ ідентичність процесу може змінюватися.
{{< /note >}}

## Доступність функції {#feature-availability}

Щоб використовувати поле `supplementalGroupsPolicy`, потрібні такі компоненти:

* Kubernetes версії v1.31 або новішої з увімкненим [функціональним перемикачем](/docs/reference/command-line-tools-reference/feature-gates/) `SupplementalGroupsPolicy`. У v1.31 цей перемикач має статус альфа.
* Середовище виконання CRI:
  * containerd версії v2.0 або новішої
  * CRI-O версії v1.31 або новішої

Підтримку функції можна перевірити в полі `.status.features.supplementalGroupsPolicy` вузла.

```yaml
apiVersion: v1
kind: Node
...
status:
  features:
    supplementalGroupsPolicy: true
```

## Що далі? {#whats-next}

SIG Node Kubernetes сподівається та очікує, що в майбутніх випусках функція перейде до бета-версії, а згодом стане загальнодоступною (GA). Тоді користувачам більше не доведеться вручну вмикати функціональний перемикач.

Для зворотної сумісності застосовується політика `Merge`, якщо `supplementalGroupsPolicy` не вказано.

## Де дізнатися більше? {#how-can-i-learn-more}

<!-- https://github.com/kubernetes/website/pull/46920 -->
* [Налаштування контексту безпеки Podʼа або контейнера](/docs/tasks/configure-pod-container/security-context/) — докладніше про `supplementalGroupsPolicy`
* [KEP-3619: точне керування SupplementalGroups](https://github.com/kubernetes/enhancements/issues/3619)

## Як долучитися? {#how-to-get-involved}

Розвитком цієї функції керує спільнота SIG Node. Приєднуйтеся, щоб спілкуватися зі спільнотою, ділитися ідеями та відгуками щодо цієї та інших функцій. Будемо раді вашим відгукам!
