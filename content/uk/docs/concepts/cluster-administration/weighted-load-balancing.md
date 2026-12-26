---
reviewers:
- serathius
title: Зважене балансування навантаження для kube-apiserver
content_type: concept
weight: 120
---

<!-- overview -->

{{< feature-state feature_gate_name="RequestCostAggregation" >}}

У високодоступних кластерах Kubernetes із кількома репліками {{< glossary_tooltip text="сервера API" term_id="kube-apiserver" >}} за балансувальником навантаження трафік і використання CPU між репліками часто розподілені нерівномірно. Контролери, для яких обирається лідер, і клієнти, що використовують довготривалі зʼєднання HTTP/2 або потоки watch, можуть перевантажити один екземпляр `kube-apiserver`, тоді як інші репліки матимуть вільні ресурси.

Зважене балансування навантаження дає змогу `kube-apiserver` повідомляти про показники свого поточного навантаження балансувальнику навантаження рівня 7 за стандартом Open Request Cost Aggregation (ORCA). Сумісні балансувальники використовують ці звіти для застосування політик зваженої маршрутизації (наприклад, зваженого циклічного перебору або зваженого вибору з найменшою кількістю запитів) і спрямовують трафік до менш завантажених реплік сервера API.

<!-- body -->

## Увімкнення метрик навантаження точки доступу {#enabling}

Звітування метрик навантаження точки доступу типово вимкнено. Щоб увімкнути його, увімкніть [функціональну можливість `RequestCostAggregation`](/docs/reference/command-line-tools-reference/feature-gates/#RequestCostAggregation) і встановіть прапорець `--enable-endpoint-load-metrics` на кожній репліці `kube-apiserver`:

```shell
kube-apiserver \
  --feature-gates=RequestCostAggregation=true \
  --enable-endpoint-load-metrics=true
```

Потрібні обидва параметри:

- Якщо ввімкнути `RequestCostAggregation` без `--enable-endpoint-load-metrics=true`, можливість буде доступна, але звіти про навантаження не додаватимуться до відповідей.
- Прапорець `--enable-endpoint-load-metrics=true` не матиме ефекту, якщо `RequestCostAggregation` вимкнено.

{{< alert color="info" title="Примітка" >}}
Вибірка CPU для метрик навантаження точки доступу підтримується лише в Linux. Запуск `kube-apiserver` із `RequestCostAggregation=true` і `--enable-endpoint-load-metrics=true` на платформах, відмінних від Linux, завершується помилкою під час запуску.
{{< /alert >}}

Щоб вимкнути надавання метрик навантаження точки доступу, вилучіть `--enable-endpoint-load-metrics` (або задайте для нього значення `false`) чи вимкніть `RequestCostAggregation` і перезапустіть `kube-apiserver`. Коли надавання метрик припиниться, балансувальник навантаження повернеться до маршрутизації без зважування.

## Як працює звітування про навантаження ORCA {#how-it-works}

### Вибірка навантаження {#load-sampling}

Коли цю функцію ввімкнено, `kube-apiserver` запускає фоновий засіб вибірки, який кожні 250 мілісекунд записує накопичений час роботи CPU процесу та кількість вхідних HTTP-запитів за ковзне вікно тривалістю 5 секунд. Після накопичення повного вікна на кожному такті обчислюється та кешується оновлений звіт про навантаження:

`cpu_utilization`
: Середнє використання CPU процесом за ковзне вікно тривалістю 5 секунд, поділене на ліміт ядер CPU процесу (`GOMAXPROCS`, який враховує логічні CPU хоста, привʼязку процесу до CPU та квоти CPU cgroup у Linux). Відповідно до специфікації CNCF xDS ORCA, значення `cpu_utilization` невідʼємне й може перевищувати `1.0`, якщо використання CPU потоками ОС перевищує `GOMAXPROCS`.

`rps_fractional`
: Середня швидкість вхідних запитів (запитів за секунду), спостережена за ковзне вікно тривалістю 5 секунд.

Протягом перших 5 секунд після запуску `kube-apiserver` (або після того, як помилка вибірки скине вікно) звіт ще не готовий, тому `kube-apiserver` не додає заголовок відповіді з метриками навантаження, доки не буде доступне повне вікно. Оскільки найновіший звіт заздалегідь обчислюється у фоновому режимі та читається без блокування в обробнику HTTP-запитів, додавання заголовка створює мінімальні накладні витрати на кожен запит.

### Узгодження заголовків і формат {#header-negotiation-and-format}

ORCA не визначає стандартного заголовка запиту для узгодження, тому `kube-apiserver` використовує окремий заголовок явної згоди, щоб не розкривати звіти про навантаження довільним клієнтам. Запити без очікуваного заголовка узгодження не отримують метрик навантаження.

{{< table caption="HTTP-заголовки для метрик навантаження точки доступу ORCA" >}}
Заголовок | Напрямок | Підтримуване значення та формат | Опис
:-------- | :-------- | :------------------------------ | :---
`endpoint-load-metrics-request` | Запит | `TEXT` | Запитує звіт ORCA про навантаження у відповіді. `kube-apiserver` вилучає цей заголовок перед пересиланням запитів далі.
`endpoint-load-metrics` | Відповідь | `TEXT cpu_utilization=<float>, rps_fractional=<float>` | Містить останній звіт ORCA про навантаження, відформатований із чотирма знаками після коми, якщо узгодження відбулося.
`endpoint-load-metrics-bin` | Відповідь | Двійковий protobuf (не надсилається) | `kube-apiserver` вилучає цей заголовок із відповідей проксійованих серверних компонентів, щоб вони не могли підробити звіт.
{{< /table >}}

Приклад заголовка відповіді, який надсилає `kube-apiserver`:

```http
endpoint-load-metrics: TEXT cpu_utilization=0.3125, rps_fractional=42.8000
```

## Захист метрик навантаження {#securing-load-metrics}

Використання ресурсів API-сервера розкриває робоче навантаження та активність орендарів і може допомогти зловмиснику націлитися на перевантажені екземпляри. Оскільки обробник метрик навантаження точки доступу запускається до автентифікації та авторизації запиту, будь-який клієнт, який може надіслати `endpoint-load-metrics-request: TEXT` безпосередньо до `kube-apiserver` (зокрема до неавтентифікованих точок доступу, як-от `/livez` або `/version`), отримає метрики навантаження, якщо функцію ввімкнено.

Щоб зменшити розкриття даних і запобігти підробці, `kube-apiserver` застосовує такі правила:

- **Явна згода**: метрики навантаження надсилаються лише тоді, коли ввімкнено `RequestCostAggregation` і `--enable-endpoint-load-metrics=true`, а запит містить `endpoint-load-metrics-request: TEXT`.
- **Вилучення заголовка запиту перед пересиланням**: `kube-apiserver` вилучає `endpoint-load-metrics-request` перед передаванням запиту, щоб цей заголовок не потрапив до агрегованих серверів API, вебхуків допуску або проксійованих Podʼів, вузлів чи Services.
- **Очищення відповіді від серверного компонента**: `kube-apiserver` вилучає `endpoint-load-metrics-bin` і замінює або вилучає `endpoint-load-metrics` у відповідях, щоб проксійовані серверні компоненти не могли підмінити власний звіт сервера API про навантаження.

{{< alert color="caution" title="Застереження" >}}
Заголовок `endpoint-load-metrics-request` вказує на згоду отримати метрики, але не автентифікує балансувальник навантаження. Вмикайте `--enable-endpoint-load-metrics` лише тоді, коли `kube-apiserver` доступний виключно через довірені балансувальники навантаження рівня 7, які вилучають `endpoint-load-metrics` і `endpoint-load-metrics-bin` із відповідей перед надсиланням їх клієнтам.
{{< /alert >}}

## Налаштування балансувальника навантаження рівня 7 {#load-balancer-configuration}

Будь-який балансувальник навантаження рівня 7, який отримує звіти ORCA про навантаження від `kube-apiserver`, має:

1. Додавати `endpoint-load-metrics-request: TEXT` до запитів, які пересилаються до `kube-apiserver`.
1. Після читання звіту про навантаження вилучати `endpoint-load-metrics` і `endpoint-load-metrics-bin` з кожної відповіді, перш ніж надсилати її клієнтам.

{{% thirdparty-content single="true" %}}

Наприклад, у конфігурації маршруту [Envoy Proxy](https://www.envoyproxy.io/):

```yaml
routes:
- match:
    prefix: "/"
  route:
    cluster: kube-apiserver
  request_headers_to_add:
  - header:
      key: endpoint-load-metrics-request
      value: TEXT
    append_action: OVERWRITE_IF_EXISTS_OR_ADD
  response_headers_to_remove:
  - endpoint-load-metrics
  - endpoint-load-metrics-bin
```

Якщо ви використовуєте [Envoy Gateway](https://gateway.envoyproxy.io/), його балансувальник навантаження `BackendUtilization` типово вилучає `endpoint-load-metrics` і `endpoint-load-metrics-bin`, якщо не встановити `keepResponseHeaders` у `true`.

## Обмеження альфа-версії {#alpha-limitations}

У Kubernetes v1.38 (Alpha):

- Підтримується лише звітування в тілі HTTP-відповіді у форматі `TEXT` (`endpoint-load-metrics-request: TEXT`). Запити з іншими форматами ORCA (наприклад, `JSON` або `BIN`) не отримують звіту про навантаження, а звітування gRPC ORCA поза каналом не підтримується.
- Звіти про навантаження містять лише `cpu_utilization` і `rps_fractional`.
- Звітування метрик навантаження точки доступу підтримується лише на хостах `kube-apiserver` під Linux.
- Інтервал вибірки 250 мс і ковзне вікно тривалістю 5 секунд є фіксованими значеннями типово.

## {{% heading "whatsnext" %}} {#what-s-next}

- Дізнайтеся про [пріоритетність та справедливість API](/docs/concepts/cluster-administration/flow-control/) для керування паралельністю запитів на кожному сервері.
- Прочитайте про [проксі в Kubernetes](/docs/concepts/cluster-administration/proxies/) для балансувальників навантаження перед сервером API.
- Перегляньте [функціональну можливість `RequestCostAggregation`](/docs/reference/command-line-tools-reference/feature-gates/#RequestCostAggregation).
- Ознайомтеся з [KEP-6315: зважене балансування навантаження для Kube-Apiserver](https://github.com/kubernetes/enhancements/tree/master/keps/sig-api-machinery/6315-weighted-load-balancing), щоб дізнатися про пропозицію дизайну.
