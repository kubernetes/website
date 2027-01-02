---
title: Налаштування kubectl за допомогою файлу kuberc
description: >-
  Налаштування типових параметрів kubectl, псевдонімів і політики втулків облікових даних за допомогою kuberc.
content_type: task
---

<!-- overview -->

На цій сторінці показано, як створити файл `kuberc` для налаштування типових параметрів і визначення псевдонімів команд для kubectl версії 1.38 або новішої. Почніть з одного типового параметра, а потім додайте скорочення, попередньо задані аргументи та політику втулків облікових даних.

Детальніше про цю функцію та її поведінку див. у розділі [Налаштування користувача kubectl (kuberc)](/docs/reference/kubectl/kuberc/).

{{< feature-state state="stable" for_k8s_version="1.38" >}}

## {{% heading "prerequisites" %}} {#before-you-begin}

* [Встановіть або оновіть kubectl](/docs/tasks/tools/) до версії 1.38 або новішої. Перевірте версію клієнта командою `kubectl version --client`.
* Підготуйте текстовий редактор і теку, де можна зберегти приклад файлу.
* Якщо раніше ви вимкнули kuberc, переконайтеся, що для `KUBERC` не задано значення `off`.

У прикладах для конкретних платформ використовується POSIX-оболонка, наприклад Bash або Zsh, у Linux і macOS, а також PowerShell у Windows. Спільні приклади YAML і команди kubectl працюють у всіх трьох операційних системах.

<!-- steps -->

## Налаштування типового формату виводу {#set-a-default-output-format}

Типовий параметр позбавляє потреби вводити той самий прапорець щоразу під час запуску команди. Почніть із налаштування `kubectl create configmap`, щоб команда виводила YAML. У прикладі маніфест створюється локально, тож можна перевірити налаштування, не створюючи ресурс у кластері.

1. У поточному каталозі створіть файл `kuberc-example` із таким вмістом. Якщо такий файл уже існує, виберіть інше імʼя та використовуйте його в наведених нижче командах. Збережіть файл у кодуванні UTF-8. У Windows переконайтеся, що редактор не додає до імені файлу розширення `.txt`.

   ```yaml
   apiVersion: kubectl.config.k8s.io/v1
   kind: Preference
   defaults:
   - command: create configmap
     options:
     - name: output
       default: yaml
   ```

   Запис `defaults` задає значення `yaml` для параметра `output` команди `create configmap`. Використовуйте повне імʼя параметра без початкових дефісів, наприклад `output`, а не `-o` чи `--output`. Кожне значення `default` має бути рядком; значення на зразок `"true"` або `"10"` беріть у лапки. Інші приклади див. у розділі [defaults](/docs/reference/kubectl/kuberc/#defaults).

1. Створіть маніфест ConfigMap за допомогою файлу-прикладу:

   ```shell
   kubectl --kuberc=kuberc-example create configmap kuberc-demo --from-literal=mode=demo --dry-run=client
   ```

   Параметр `--kuberc` вибирає файл налаштувань. Команда використовує заданий типовий формат виводу, тому передавати `--output=yaml` не потрібно. Параметр `--from-literal=mode=demo` задає приклад даних ConfigMap. Явний параметр `--dry-run=client` залишає операцію локальною. Результат:

   ```yaml
   apiVersion: v1
   data:
     mode: demo
   kind: ConfigMap
   metadata:
     name: kuberc-demo
   ```

## Перевизначення типового параметра для однієї команди {#override-a-default-for-one-command}

Можна вибрати інше значення параметра для одного запуску, не редагуючи файл налаштувань. Щоб вивести той самий маніфест у форматі JSON, явно передайте `--output=json`:

```shell
kubectl --kuberc=kuberc-example create configmap kuberc-demo --from-literal=mode=demo --dry-run=client --output=json
```

Параметр, переданий у командному рядку, має перевагу над типовим налаштуванням. У файлі й надалі буде вказано YAML для наступних запусків.

## Використання налаштувань у наступних командах {#use-your-preferences-for-subsequent-commands}

Щоб завантажувати налаштування без передавання `--kuberc` щоразу, створіть або відредагуйте файл у типовому розташуванні для своєї операційної системи. Якщо у вас уже є файл kuberc, обʼєднайте в ньому потрібні налаштування, зберігши наявні параметри та політику втулків облікових даних. Інакше скопіюйте вміст файлу-прикладу до нового файлу.

{{< tabs name="kuberc-default-location" >}}
{{% tab name="Linux і macOS" %}}

Якщо типового каталогу ще немає, створіть його:

```shell
mkdir -p "$HOME/.kube"
```

За допомогою текстового редактора створіть або відредагуйте `$HOME/.kube/kuberc` і збережіть там свої налаштування. Потім скасуйте значення `KUBERC` у поточній оболонці, щоб kubectl використовував типовий файл, і виконайте команду без `--kuberc`:

```shell
unset KUBERC
kubectl create configmap kuberc-demo --from-literal=mode=demo --dry-run=client
```

{{% /tab %}}
{{% tab name="Windows (PowerShell)" %}}

Якщо типового каталогу ще немає, створіть його:

```powershell
New-Item -ItemType Directory -Path "$env:USERPROFILE\.kube" -Force | Out-Null
```

За допомогою текстового редактора створіть або відредагуйте файл `$env:USERPROFILE\.kube\kuberc` і збережіть налаштування в кодуванні UTF-8. Переконайтеся, що імʼя файлу — `kuberc`, без розширення `.txt`. Потім видаліть `KUBERC` із поточного сеансу PowerShell, щоб kubectl використовував типовий файл, і виконайте команду без `--kuberc`:

```powershell
Remove-Item Env:\KUBERC -ErrorAction SilentlyContinue
kubectl create configmap kuberc-demo --from-literal=mode=demo --dry-run=client
```

{{% /tab %}}
{{< /tabs >}}

Це локальний файл налаштувань; не використовуйте `kubectl apply`, щоб встановити його.

Також можна задати змінну середовища `KUBERC`, вказавши шлях до потрібного файлу. Перебуваючи в каталозі з `kuberc-example`, виконайте команду для своєї оболонки:

{{< tabs name="kuberc-custom-location" >}}
{{% tab name="Linux і macOS" %}}

```shell
export KUBERC="$PWD/kuberc-example"
kubectl create configmap kuberc-demo --from-literal=mode=demo --dry-run=client
```

Щоб повернутися до типового розташування, виконайте `unset KUBERC`.

{{% /tab %}}
{{% tab name="Windows (PowerShell)" %}}

```powershell
$env:KUBERC = (Resolve-Path -LiteralPath .\kuberc-example).Path
kubectl create configmap kuberc-demo --from-literal=mode=demo --dry-run=client
```

Щоб повернутися до типового розташування, виконайте:

```powershell
Remove-Item Env:\KUBERC -ErrorAction SilentlyContinue
```

{{% /tab %}}
{{< /tabs >}}

Ці призначення діють у поточному сеансі оболонки та програмах, запущених із нього. kubectl вибирає один файл kuberc у такому порядку:

1. Файл, указаний параметром `--kuberc`.
1. Файл, указаний змінною `KUBERC`.
1. Типовий шлях для вашої операційної системи.

Налаштування з цих розташувань не обʼєднуються. Вибрані налаштування діють незалежно від того, який kubeconfig або контекст ви використовуєте; kuberc не вибирає налаштування автоматично відповідно до контексту. За потреби використовуйте окремі файли kuberc для різних робочих процесів. Щоб поведінка сценаріїв була передбачуваною, явно передавайте потрібні їм параметри або вимикайте kuberc для відповідного запуску.

## Створення псевдоніма команди {#create-a-command-shortcut}

Псевдонім дає змогу скоротити часто вживану команду до коротшого імені, яке легко запамʼятати. У назвах псевдонімів використовуйте лише літери (`a-z` або `A-Z`) і не використовуйте імена вбудованих команд kubectl. У цьому прикладі визначено `previewcm`, щоб локально створювати маніфест ConfigMap у форматі YAML. Під час запуску псевдоніма потрібно буде вказати імʼя ConfigMap і дані. Докладніше про налаштування псевдонімів див. у розділі [aliases](/docs/reference/kubectl/kuberc/#aliases).

У решті прикладів змінюється файл `kuberc-example`. Якщо ви використовуєте інший файл, замініть `--kuberc=kuberc-example` його шляхом. Додавайте записи до наявного списку `defaults` або `aliases`, а під час редагування замінюйте наявний запис. Не створюйте дублікати ключів верхнього рівня чи записи для тієї самої команди або псевдоніма. Щоб надалі використовувати зміни за замовчуванням, також скопіюйте їх у свій типовий файл kuberc.

1. Додайте до файлу розділ `aliases`, залишивши наявний розділ `defaults`:

   ```yaml
   aliases:
   - name: previewcm
     command: create configmap
     options:
     - name: dry-run
       default: client
     - name: output
       default: yaml
   ```

   Псевдонім задає обидва параметри: `dry-run` і `output`. Типові параметри, налаштовані для вбудованої команди, **не** діють для її псевдонімів, тому потрібні параметри слід указати безпосередньо в псевдонімі.

1. Запустіть скорочену команду:

   ```shell
   kubectl --kuberc=kuberc-example previewcm kuberc-demo --from-literal=mode=demo
   ```

   Скорочена команда виводить той самий маніфест YAML, що й у першому прикладі, і не створює нічого в кластері.

## Автоматичне передавання аргументів {#supply-arguments-automatically}

Псевдонім також може автоматично передавати аргументи, які інакше довелося б вводити щоразу. Використовуйте `appendArgs` для аргументів, які додаються після ваших, або `prependArgs` для аргументів, які вставляються перед ними.

### Додавання заздалегідь заданих даних ConfigMap {#append-preset-configmap-data}

Змініть `previewcm`, щоб щоразу додавати ті самі дані `mode=demo`. Тоді для створення прикладу маніфесту потрібно буде вказати лише його імʼя.

1. Замініть наявний запис `previewcm` на такий:

   ```yaml
   - name: previewcm
     command: create configmap
     options:
     - name: dry-run
       default: client
     - name: output
       default: yaml
     appendArgs:
     - --from-literal=mode=demo
   ```

1. Запустіть псевдонім, не повторюючи літеральне значення:

   ```shell
   kubectl --kuberc=kuberc-example previewcm kuberc-demo
   ```

   kubectl додає `--from-literal=mode=demo` і виводить той самий маніфест YAML. Псевдонім і надалі створює маніфест локально.

Інші комбінації аргументів, зокрема передавання аргументів після `--`, див. у розділі [appendArgs](/docs/reference/kubectl/kuberc/#appendargs).

### Додавання типу ресурсу перед аргументами для отримання списку Podʼів {#prepend-a-resource-type-for-listing-pods}

Псевдонім для ресурсу дає змогу не вводити тип ресурсу для кожного запиту. У цьому прикладі визначено `getpods` для отримання списку Podʼів у широкому форматі. Для цього потрібен доступ до кластера та дозвіл на отримання списку Podʼів.

Додайте цей запис до наявного списку `aliases`, залишивши `previewcm`:

```yaml
- name: getpods
  command: get
  prependArgs:
  - pods
  options:
  - name: output
    default: wide
```

Запустіть скорочену команду:

```shell
kubectl --kuberc=kuberc-example getpods --namespace=default
```

Це еквівалентно команді `kubectl get pods --namespace=default --output=wide`. Можна передавати додаткові аргументи та параметри, наприклад імʼя Podʼа, `--selector=app=example` або `--output=json`.

Тут `command` задає команду `get`, а `prependArgs` передає тип ресурсу `pods`. Інші приклади див. у розділі [prependArgs](/docs/reference/kubectl/kuberc/#prependargs).

## Налаштування типових параметрів для apply і delete {#set-defaults-for-apply-and-delete}

Щоб використовувати [Server-Side Apply](/docs/reference/using-api/server-side-apply/) і запитувати підтвердження перед видаленням ресурсів, додайте такі записи до `defaults`:

```yaml
- command: apply
  options:
  - name: server-side
    default: "true"
- command: delete
  options:
  - name: interactive
    default: "true"
```

Ці типові параметри застосовуються під час запуску `kubectl apply` або `kubectl delete`. Явне передавання `--server-side=false` або `--interactive=false` перевизначає відповідне налаштування для цього запуску. Додаткові рекомендації див. у розділі [рекомендовані типові параметри](/docs/reference/kubectl/kuberc/#suggested-defaults).

## Редагування налаштувань із командного рядка {#edit-preferences-from-the-command-line}

Починаючи з kubectl версії 1.38, для редагування налаштувань із командного рядка використовуйте `kubectl kuberc set`. Наприклад, додайте широкий формат виводу як типовий для `get` у файл-приклад:

```shell
kubectl kuberc set --kuberc=kuberc-example --section=defaults --command=get --option=output=wide
```

Перегляньте збережені налаштування:

```shell
kubectl kuberc view --kuberc=kuberc-example
```

Якщо запис команди або псевдоніма вже існує, для його заміни команді `set` потрібен параметр `--overwrite`. Наприклад, змініть типовий формат виводу команди `get` на JSON:

```shell
kubectl kuberc set --kuberc=kuberc-example --section=defaults --command=get --option=output=json --overwrite
```

Замінюючи параметри запису, додайте всі параметри, які потрібно зберегти. Повний перелік параметрів і прикладів налаштування типових значень, псевдонімів і політик облікових даних див. у розділах [`kubectl kuberc set`](/docs/reference/kubectl/generated/kubectl_kuberc/kubectl_kuberc_set/) і [`kubectl kuberc view`](/docs/reference/kubectl/generated/kubectl_kuberc/kubectl_kuberc_view/).

## Керування втулками облікових даних exec {#control-exec-credential-plugins}

Використовуйте політику втулків облікових даних, щоб контролювати, які допоміжні засоби автентифікації kubectl може запускати з вашого kubeconfig. Наприклад, можна дозволити запуск лише потрібних для вашого постачальника та довірених вам допоміжних засобів.

Додайте ці поля верхнього рівня, щоб дозволити довірений допоміжний засіб:

```yaml
credentialPluginPolicy: Allowlist
credentialPluginAllowlist:
- command: my-trusted-credential-helper
```

Замініть `my-trusted-credential-helper` на фактичний допоміжний засіб, потрібний вашому постачальнику та встановлений на вашому компʼютері. Додайте запис для кожного довіреного допоміжного засобу. Перш ніж обмежувати втулки, ознайомтеся з документацією постачальника; якщо не вказати потрібний допоміжний засіб, автентифікація у кластері може стати неможливою.

Інші варіанти політики, зокрема `AllowAll` і `DenyAll`, див. у розділі [політика втулків облікових даних](/docs/reference/kubectl/kuberc/#credentialpluginpolicy). Допустимі записи та правила зіставлення команд описано в розділі [credentialPluginAllowlist](/docs/reference/kubectl/kuberc/#credentialpluginallowlist).

## Усунення проблем із налаштуваннями {#troubleshoot-your-preferences}

Якщо kubectl не використовує очікувані налаштування, перевірте версію клієнта, шлях до вибраного файлу та чи не вимкнули ви kuberc. Також перевірте, чи використовуються повні назви параметрів і чи є типові значення рядками. Некоректний YAML, невідомий параметр або значення, яке параметр не може прийняти, можуть завадити роботі налаштувань.

Додайте `--v=5` до команди, щоб побачити додаткові діагностичні повідомлення під час читання файлу налаштувань kubectl. Щоб перевірити політику облікових даних, використайте команду, яка автентифікується у кластері; клієнтський пробний запуск не перевіряє, чи можна запустити втулок облікових даних.

Щоб порівняти поведінку без налаштувань, задайте для `KUBERC` значення `off` і запустіть kubectl **без** `--kuberc`. Щоб тимчасово вимкнути налаштування для однієї команди:

{{< tabs name="kuberc-disable-preferences" >}}
{{% tab name="Linux і macOS" %}}

Задайте `KUBERC` лише для цієї команди:

```shell
KUBERC=off kubectl create configmap kuberc-demo \
  --from-literal=mode=demo --dry-run=client --output=yaml
```

{{% /tab %}}
{{% tab name="Windows (PowerShell)" %}}

Збережіть поточне значення та відновіть його після виконання команди:

```powershell
$previousKuberc = $env:KUBERC
try {
    $env:KUBERC = 'off'
    kubectl create configmap kuberc-demo `
      --from-literal=mode=demo --dry-run=client --output=yaml
} finally {
    if ($null -eq $previousKuberc) {
        Remove-Item Env:\KUBERC -ErrorAction SilentlyContinue
    } else {
        $env:KUBERC = $previousKuberc
    }
}
```

{{% /tab %}}
{{< /tabs >}}

## {{% heading "whatsnext" %}} {#what-s-next}

* Дізнайтеся більше про [налаштування користувача kubectl](/docs/reference/kubectl/kuberc/).
* Перегляньте [правила використання kubectl](/docs/reference/kubectl/conventions/) під час написання сценаріїв.
