---
title: Сервис (Service)
api_metadata:
- apiVersion: "v1"
  kind: "Service"
feature:
  title: Обнаружение сервисов и балансировка нагрузки
  description: >
    Для обнаружения сервисов не нужно изменять приложение.
    Каждый под получает собственный IP-адрес, а группа подов — общее DNS-имя.
    Kubernetes может распределять нагрузку между подами.
description: >-
  Откройте доступ к приложению в кластере через единую точку входа,
  даже если рабочая нагрузка распределена между несколькими бэкендами.
content_type: concept
weight: 10
---

<!-- overview -->

Сервис (Service) в Kubernetes — это абстракция, которая представляет приложение,
запущенное в наборе [подов](/docs/concepts/workloads/pods/), в виде сетевого сервиса.

Одна из основных задач сервисов Kubernetes — обеспечить обнаружение сервисов
без необходимости менять существующее приложение под новый для него механизм.
В подах можно запускать и приложения, изначально рассчитанные на облачную среду,
и более старые приложения, которые вы упаковали в контейнеры. Сервис открывает
сетевой доступ к набору подов, чтобы клиенты могли взаимодействовать с приложением.

Если вы запускаете приложение с помощью [Deployment](/docs/concepts/workloads/controllers/deployment/),
этот объект может динамически создавать и удалять поды. В каждый конкретный момент
вы можете не знать, сколько подов работает исправно и как они называются.
Kubernetes создаёт и удаляет [поды](/docs/concepts/workloads/pods/),
чтобы поддерживать желаемое состояние кластера. Поды — временные ресурсы.
Не рассчитывайте на надёжность и долговечность отдельного пода.

Каждый под получает собственный IP-адрес. Kubernetes возлагает это на сетевые
плагины. Набор подов, в которых выполняется приложение одного Deployment,
может измениться в любой момент.

Представьте, что одни поды (бэкенды) предоставляют функции другим подам
(фронтендам) в том же кластере. Как фронтендам узнать, по каким IP-адресам
доступны бэкенды, и отслеживать изменения этих адресов?

Эту задачу решают _сервисы_.

<!-- body -->

## Сервисы в Kubernetes {#services-in-kubernetes}

API Service в Kubernetes предоставляет абстракцию для сетевого доступа к группам
подов. Каждый объект Service определяет логический набор конечных точек (обычно
это поды) и политику доступа к ним.

Например, у бэкенда обработки изображений, который не хранит состояние, есть
три взаимозаменяемые реплики. Фронтендам подходит любая из них. Состав подов
бэкенда может меняться, а клиентам фронтенда не нужно знать об этих изменениях
или самостоятельно отслеживать состав бэкенда.

Сервис позволяет отделить фронтенд от конкретных экземпляров бэкенда.

Один из распространённых сценариев использования сервисов — канареечные
развёртывания. Подробнее см. руководство
[«Выпуск релиза с помощью канареечного развёртывания»](/docs/tutorials/stateless-application/canary-deployment/).

Обычно набор подов, на которые направляет трафик сервис, определяет заданный вами
{{< glossary_tooltip text="селектор" term_id="selector" >}}.
Другие способы определить конечные точки описаны в разделе
[«Сервисы без селекторов»](#services-without-selectors).

Если рабочая нагрузка использует HTTP, вы можете управлять входящим веб-трафиком
с помощью [Ingress](/docs/concepts/services-networking/ingress/).
Ingress служит точкой входа в кластер и представляет собой отдельный ресурс
Kubernetes. Он позволяет объединить правила маршрутизации в одном ресурсе
и открыть доступ к нескольким компонентам, работающим в кластере отдельно,
через одну точку приёма соединений.

API [Gateway](https://gateway-api.sigs.k8s.io/docs/concepts/api-overview/) для
Kubernetes расширяет возможности Ingress и Service. Gateway можно добавить
в кластер. Это семейство расширений API, реализованных с помощью
[объектов CustomResourceDefinition](/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/).
С их помощью можно настроить доступ к сетевым сервисам, работающим в кластере.

### Обнаружение сервисов в облачно-нативных приложениях {#cloud-native-service-discovery}

Если ваше приложение может использовать API Kubernetes для обнаружения сервисов,
оно может запрашивать соответствующие объекты EndpointSlice у
{{< glossary_tooltip text="API-сервера" term_id="kube-apiserver" >}}.
Kubernetes обновляет объекты EndpointSlice сервиса при каждом изменении его набора подов.

Для приложений без интеграции с API Kubernetes можно открыть сетевой порт
или использовать балансировщик нагрузки между приложением и подами бэкенда.

В обоих случаях рабочая нагрузка может определить, куда подключаться, используя
механизмы [обнаружения сервисов](#discovering-services).

## Определение сервиса {#defining-a-service}

Service — это {{< glossary_tooltip text="объект" term_id="object" >}},
как и Pod или ConfigMap. Определения сервисов можно создавать, просматривать
и изменять через API Kubernetes. Обычно для таких вызовов API используют
инструмент вроде `kubectl`.

Допустим, у вас есть набор подов, каждый из которых принимает TCP-соединения
на порту 9376 и имеет метку `app.kubernetes.io/name=MyApp`. Чтобы открыть доступ
к этому TCP-порту, определите сервис:

{{% code_sample file="service/simple-service.yaml" %}}

Применение этого манифеста создаёт сервис `my-service` со значением ClusterIP
в качестве [типа сервиса](#publishing-services-service-types) по умолчанию.
Сервис направляет трафик на TCP-порт 9376 любого пода с меткой
`app.kubernetes.io/name: MyApp`.

Kubernetes назначает сервису IP-адрес (_кластерный IP-адрес_), который используется
механизмом виртуальных IP-адресов. Подробнее см.
[«Виртуальные IP-адреса и прокси сервисов»](/docs/reference/networking/virtual-ips/).

Контроллер сервиса постоянно отслеживает поды, соответствующие его селектору,
и при необходимости обновляет набор объектов EndpointSlice для сервиса.

Имя объекта Service должно соответствовать
[требованиям RFC 1123 к именам меток DNS](/ru/docs/concepts/overview/working-with-objects/names/#имена-меток-dns).

{{< note >}}
Сервис позволяет сопоставить _любой_ входящий `port` с `targetPort`.
По умолчанию `targetPort` получает значение поля `port`.
{{< /note >}}

### Определение портов {#field-spec-ports}

Портам в определении пода можно давать имена и ссылаться на эти имена
в поле `targetPort` сервиса. Например, так можно связать `targetPort` сервиса
с портом пода:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app.kubernetes.io/name: proxy
  ports:
  - name: name-of-service-port
    protocol: TCP
    port: 80
    targetPort: http-web-svc

---
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    app.kubernetes.io/name: proxy
spec:
  containers:
  - name: nginx
    image: nginx:stable
    ports:
      - containerPort: 80
        name: http-web-svc
```

Это работает, даже если разные поды сервиса используют одно имя порта
и один сетевой протокол, но слушают на разных номерах портов. Это упрощает
развёртывание и обновление сервисов. Например, в следующей версии бэкенда
можно поменять номера портов подов без нарушения работы клиентов.

По умолчанию сервисы используют
[TCP](/docs/reference/networking/service-protocols/#protocol-tcp). Можно выбрать
и любой другой [поддерживаемый протокол](/docs/reference/networking/service-protocols/).

Kubernetes позволяет [определить несколько портов](#multi-port-services)
для одного сервиса. Для каждого из них можно задать свой `protocol` или
использовать один и тот же протокол.

### Сервисы без селекторов {#services-without-selectors}

Обычно сервис предоставляет доступ к подам Kubernetes с помощью селектора.
Если вместо селектора указать конечные точки в соответствующих объектах
[EndpointSlice](/docs/concepts/services-networking/endpoint-slices/),
через сервис можно обращаться и к другим бэкендам, в том числе к работающим
вне кластера.

Например:

* В рабочей среде нужен внешний кластер баз данных, а в тестовой среде
  используются собственные базы данных.
* Нужно направить трафик сервиса на сервис в другом
  {{< glossary_tooltip term_id="namespace" text="пространстве имён" >}}
  или в другом кластере.
* Вы переносите рабочую нагрузку в Kubernetes и на время оценки запускаете
  в Kubernetes только часть бэкендов.

В каждом из этих случаев можно определить сервис _без_ селектора для подов.
Например:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 9376
```

Для сервиса без селектора Kubernetes не создаёт соответствующие объекты
EndpointSlice автоматически. Вы можете сами добавить объект EndpointSlice
с сетевым адресом и портом бэкенда. Например:

```yaml
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: my-service-1 # by convention, use the name of the Service
                     # as a prefix for the name of the EndpointSlice
  labels:
    # You should set the "kubernetes.io/service-name" label.
    # Set its value to match the name of the Service
    kubernetes.io/service-name: my-service
addressType: IPv4
ports:
  - name: http # should match with the name of the service port defined above
    appProtocol: http
    protocol: TCP
    port: 9376
endpoints:
  - addresses:
      - "10.4.5.6"
  - addresses:
      - "10.1.2.3"
```

#### Пользовательские объекты EndpointSlice {#custom-endpointslices}

При создании объекта [EndpointSlice](#endpointslices) для сервиса можно выбрать
любое допустимое имя. Оно должно быть уникальным среди объектов EndpointSlice
в пределах пространства имён. Чтобы связать EndpointSlice с сервисом,
задайте в EndpointSlice {{< glossary_tooltip text="метку" term_id="label" >}}
`kubernetes.io/service-name`.

{{< note >}}
Конечным точкам нельзя назначать адреса обратной петли (127.0.0.0/8 для IPv4
и ::1/128 для IPv6) и локальные для канала адреса (169.254.0.0/16 и 224.0.0.0/24
для IPv4, fe80::/64 для IPv6).

Нельзя использовать и кластерные IP-адреса других сервисов Kubernetes, поскольку
{{< glossary_tooltip term_id="kube-proxy" >}} не поддерживает виртуальные
IP-адреса в качестве адресов назначения.
{{< /note >}}

Если вы создаёте EndpointSlice вручную или из своего кода, выберите значение метки
[`endpointslice.kubernetes.io/managed-by`](/docs/reference/labels-annotations-taints/#endpointslicekubernetesiomanaged-by).
Если объектами EndpointSlice управляет ваш контроллер, подойдёт значение вида
`my-domain.example/name-of-controller`. Для стороннего инструмента используйте
его имя в нижнем регистре, заменив пробелы и другие знаки препинания дефисами (`-`).
Если объекты EndpointSlice ведутся вручную, например через `kubectl`, используйте
имя, обозначающее способ управления, например _staff_ или _cluster-admins_.
Избегайте зарезервированного значения _controller_. Оно обозначает объекты
EndpointSlice, которыми управляет плоскость управления Kubernetes.

#### Доступ к сервису без селектора {#service-no-selector-access}

Доступ к сервису без селектора работает так же, как к сервису с селектором.
В [примере](#services-without-selectors) с сервисом без селектора TCP-соединение
направляется на одну из двух конечных точек в манифесте EndpointSlice:
10.1.2.3 или 10.4.5.6 на порту 9376.

{{< note >}}
API-сервер Kubernetes не проксирует трафик к конечным точкам, которые не связаны
с подами. Поэтому для сервиса без селектора, например, завершится ошибкой команда
`kubectl port-forward service/<service-name> forwardedPort:servicePort`.
Это ограничение не позволяет использовать API-сервер Kubernetes как прокси
к конечным точкам, к которым у вызывающей стороны может не быть прав доступа.
{{< /note >}}

Сервис типа `ExternalName` — частный случай сервиса без селекторов. Он использует
DNS-имя. Подробнее см. раздел [ExternalName](#externalname).

### Объекты EndpointSlice {#endpointslices}

{{< feature-state for_k8s_version="v1.21" state="stable" >}}

[EndpointSlice](/docs/concepts/services-networking/endpoint-slices/) — объект,
который представляет подмножество (_срез_) сетевых конечных точек бэкенда сервиса.

Кластер Kubernetes отслеживает число конечных точек в каждом EndpointSlice.
Когда число конечных точек сервиса достигает порога, Kubernetes добавляет
пустой объект EndpointSlice и записывает в него сведения о новых конечных точках.
По умолчанию новый EndpointSlice создаётся, когда в каждом из существующих
объектов уже есть не менее 100 конечных точек и требуется добавить ещё одну.

Подробнее об этом API см.
[«Объекты EndpointSlice»](/docs/concepts/services-networking/endpoint-slices/).

### Объекты Endpoints (устарело) {#endpoints}

{{< feature-state for_k8s_version="v1.33" state="deprecated" >}}

API EndpointSlice развивает прежний API
[Endpoints](/docs/reference/kubernetes-api/core/endpoints-v1/).
У устаревшего API Endpoints есть несколько ограничений:

* Он не поддерживает двухстековые кластеры.
* Он не содержит данных для более новых возможностей, таких как
  [`trafficDistribution`](#traffic-distribution).
* Он обрезает список конечных точек, если тот не помещается в один объект.

Поэтому всем клиентам рекомендуется перейти с API Endpoints на API EndpointSlice.

#### Превышение лимита конечных точек {#over-capacity-endpoints}

Kubernetes ограничивает число конечных точек в одном объекте Endpoints.
Если у сервиса более 1000 конечных точек бэкенда, Kubernetes обрезает данные
в объекте Endpoints. Сервис можно связать с несколькими объектами EndpointSlice,
поэтому ограничение в 1000 конечных точек касается только устаревшего API Endpoints.

В этом случае Kubernetes выбирает не более 1000 конечных точек бэкенда для объекта
Endpoints и добавляет в него {{< glossary_tooltip text="аннотацию" term_id="annotation" >}}
[`endpoints.kubernetes.io/over-capacity: truncated`](/docs/reference/labels-annotations-taints/#endpoints-kubernetes-io-over-capacity).
Плоскость управления удаляет эту аннотацию, когда число подов бэкенда
падает ниже 1000.

Трафик по-прежнему поступает на бэкенды. Однако балансировщик, который
использует устаревший API Endpoints, направляет трафик не более чем на 1000
доступных конечных точек бэкенда.

Это же ограничение не позволяет вручную добавить в объект Endpoints
более 1000 конечных точек.

### Протокол прикладного уровня {#application-protocol}

{{< feature-state for_k8s_version="v1.20" state="stable" >}}

Поле `appProtocol` позволяет указать протокол прикладного уровня для каждого
порта сервиса. Это подсказка для реализаций, которые могут предоставлять
дополнительные возможности для известных им протоколов.
Значение поля отражается в соответствующих объектах Endpoints и EndpointSlice.

Это поле следует стандартному синтаксису меток Kubernetes и допускает
следующие значения:

* [Стандартные имена сервисов IANA](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml).
* Имена с префиксом, заданные реализацией, например `mycompany.com/my-custom-protocol`.
* Имена с префиксом, которые определяет Kubernetes:

| Протокол | Описание |
|----------|----------|
| `kubernetes.io/h2c` | HTTP/2 без шифрования согласно [RFC 9113](https://www.rfc-editor.org/rfc/rfc9113) |
| `kubernetes.io/ws` | WebSocket без шифрования согласно [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455) |
| `kubernetes.io/wss` | WebSocket поверх TLS согласно [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455) |

### Сервисы с несколькими портами {#multi-port-services}

Некоторым сервисам нужно открывать несколько портов. Kubernetes позволяет
задать несколько портов в одном объекте Service. В этом случае каждому порту
нужно дать имя, чтобы различать их. Например:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app.kubernetes.io/name: MyApp
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 9376
    - name: https
      protocol: TCP
      port: 443
      targetPort: 9377
```

{{< note >}}
Как и другие {{< glossary_tooltip term_id="name" text="имена">}} в Kubernetes,
имена портов могут содержать только строчные латинские буквы, цифры и дефисы
(`-`). Имя порта должно начинаться и заканчиваться буквой или цифрой.

Например, имена `123-abc` и `web` допустимы, а `123_abc` и `-web` — нет.
{{< /note >}}

## Типы сервисов {#publishing-services-service-types}

Для некоторых частей приложения, например фронтендов, может понадобиться
открыть доступ к сервису по IP-адресу, доступному извне кластера.

Тип сервиса Kubernetes определяет, как к нему можно обращаться.
Поле `type` принимает следующие значения:

[`ClusterIP`](#type-clusterip)
: Открывает доступ к сервису по внутреннему IP-адресу кластера.
  Сервис доступен только из кластера. Этот тип используется по умолчанию,
  если не указать `type` явно. Чтобы открыть доступ к сервису из интернета,
  можно использовать [Ingress](/docs/concepts/services-networking/ingress/)
  или [Gateway](https://gateway-api.sigs.k8s.io/).

[`NodePort`](#type-nodeport)
: Открывает доступ к сервису по IP-адресу каждого узла на фиксированном порту
  (`NodePort`). Для этого Kubernetes назначает сервису кластерный IP-адрес
  так же, как для сервиса типа `ClusterIP`.

[`LoadBalancer`](#loadbalancer)
: Открывает доступ к сервису извне через внешний балансировщик нагрузки.
  Kubernetes не включает компонент для такой балансировки. Предоставьте его
  самостоятельно или интегрируйте кластер Kubernetes с облачным провайдером.

[`ExternalName`](#externalname)
: Сопоставляет сервис со значением поля `externalName`
  (например, с именем хоста `api.foo.bar.example`). DNS-сервер кластера возвращает
  запись `CNAME` с этим внешним именем хоста. Проксирование не настраивается.

Поле `type` в API Service устроено так, что каждый уровень дополняет предыдущий.
Исключением может быть сервис `LoadBalancer`, для которого можно
[отключить выделение порта `NodePort`](#load-balancer-nodeport-allocation).

### `type: ClusterIP` {#type-clusterip}

Это тип сервиса по умолчанию. Он выделяет IP-адрес из пула, зарезервированного
кластером для этой цели.

На `ClusterIP` основаны несколько других типов сервисов.

Если в определении сервиса указать `"None"` в поле `.spec.clusterIP`,
Kubernetes не выделит IP-адрес. Подробнее см.
[«Headless-сервисы»](#headless-services).

#### Выбор собственного IP-адреса {#choosing-your-own-ip-address}

В запросе на создание `Service` можно указать собственный кластерный IP-адрес
в поле `.spec.clusterIP`. Это пригодится, если нужно использовать
существующую DNS-запись или если устаревшие системы настроены на конкретный
IP-адрес и их сложно перенастроить.

Выбранный адрес должен быть допустимым IPv4- или IPv6-адресом в диапазоне
CIDR `service-cluster-ip-range`, настроенном для API-сервера.
При создании сервиса с недопустимым значением `clusterIP` API-сервер вернёт
код состояния HTTP 422.

Как Kubernetes помогает избежать повторного назначения одного адреса,
см. в разделе [«Предотвращение конфликтов»](/docs/reference/networking/virtual-ips/#avoiding-collisions).

### `type: NodePort` {#type-nodeport}

Если задать в поле `type` значение `NodePort`, плоскость управления Kubernetes
выделит порт из диапазона, заданного флагом `--service-node-port-range`
(по умолчанию 30000–32767). Каждый узел перенаправляет трафик с этого порта
на сервис. Номер порта одинаков на всех узлах. Сервис указывает выделенный
порт в поле `.spec.ports[*].nodePort`.

NodePort позволяет настроить собственную балансировку нагрузки, работать
в средах, которые Kubernetes поддерживает лишь частично, или открыть доступ
напрямую по IP-адресам одного или нескольких узлов.

Для сервиса NodePort Kubernetes дополнительно выделяет порт TCP, UDP или SCTP,
в зависимости от протокола сервиса. Каждый узел кластера начинает слушать
назначенный порт и перенаправляет трафик на одну из готовых конечных точек
сервиса. Чтобы обратиться к сервису `type: NodePort` извне кластера, подключитесь
к любому узлу по соответствующему протоколу (например, TCP) на порт, который
выделен для этого сервиса.

#### Выбор собственного порта {#nodeport-custom-port}

Чтобы запросить определённый номер порта, укажите его в поле `nodePort`.
Плоскость управления выделит этот порт либо вернёт ошибку операции API.
В этом случае нужно самостоятельно следить за возможными конфликтами портов.
Выбирайте допустимый номер из диапазона, настроенного для NodePort.

Вот пример манифеста сервиса `type: NodePort` с явно заданным значением
NodePort (30007):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: NodePort
  selector:
    app.kubernetes.io/name: MyApp
  ports:
    - port: 80
      # By default and for convenience, the `targetPort` is set to
      # the same value as the `port` field.
      targetPort: 80
      # Optional field
      # By default and for convenience, the Kubernetes control plane
      # will allocate a port from a range (default: 30000-32767)
      nodePort: 30007
```

#### Резервирование диапазонов NodePort для предотвращения конфликтов {#avoid-nodeport-collisions}

Политика выделения портов для сервисов NodePort действует при автоматическом
и ручном назначении. При создании сервиса NodePort с заданным портом
этот порт может оказаться уже выделенным.

Чтобы снизить риск такого конфликта, диапазон портов NodePort разбит на две
части. При динамическом выделении сначала используется верхняя часть диапазона.
Когда она исчерпана, можно выделять порты из нижней. Пользователи могут выбирать
порты из нижней части диапазона с меньшим риском конфликта.

Диапазон NodePort по умолчанию (30000–32767) делится так:

* Статическая часть: 30000–30085.
* Динамическая часть: 30086–32767.

Подробнее о расчёте границ см. в статье
[«Предотвращение конфликтов при назначении портов сервисам NodePort»](/blog/2023/05/11/nodeport-dynamic-and-static-allocation/).

#### Настройка IP-адресов для сервисов `type: NodePort` {#service-nodeport-custom-listen-address}

Когда kube-proxy работает в режиме
[`iptables`](/docs/reference/networking/virtual-ips/#proxy-mode-iptables),
сервисы NodePort по умолчанию доступны на всех IP-адресах узла.
В режиме [`nftables`](/docs/reference/networking/virtual-ips/#proxy-mode-nftables)
они по умолчанию доступны только на основном IP-адресе узла (или на обоих
основных IP-адресах в двухстековой конфигурации).

Набор IP-адресов узла, на которых доступны сервисы NodePort, можно изменить
флагом `--nodeport-addresses` для kube-proxy или соответствующим полем
`nodePortAddresses` в [файле конфигурации kube-proxy](/docs/reference/config-api/kube-proxy-config.v1alpha1/).
Укажите через запятую диапазоны IP-адресов (например, `10.0.0.0/8` или
`192.0.2.0/25`) либо используйте одно или несколько ключевых слов:

* `primary` — основной IPv4- и/или IPv6-адрес узла согласно объекту Node.
  Это значение по умолчанию для режима `nftables`.
* `localhost` — адреса обратной петли узла (`127.0.0.0/8`, `::1/128`).
* `all` — все адреса. Это значение по умолчанию для режимов `iptables` и `ipvs`.

Например, при запуске kube-proxy с флагом `--nodeport-addresses=192.168.0.0/24`
он будет искать на каждом узле локальный IP-адрес в этой подсети и обслуживать
сервисы NodePort только на этом адресе.

#### Доступ к сервисам `type: NodePort` через localhost {#localhost-nodeports}

Возможность открыть сервисы NodePort на localhost зависит от реализации прокси
сервисов. Для kube-proxy действуют следующие правила:

* В режиме `iptables` сервисы NodePort доступны на `127.0.0.1`, если
  `--nodeport-addresses` включает `127.0.0.1`. Для этого нужно включить параметр
  ядра `route_localnet` через sysctl. В некоторых кластерах это может иметь
  побочные эффекты для безопасности. Чтобы отключить NodePort на localhost
  в этом режиме, передайте kube-proxy флаг `--iptables-localhost-nodeports false`
  или задайте через `--nodeport-addresses` диапазон без `127.0.0.1`.
* В режиме `ipvs`, а также в режиме `iptables` в кластерах, использующих только
  IPv6, сервисы NodePort недоступны на localhost.

{{< feature-state feature_gate_name="KubeProxyNFTablesLocalhostNodePorts" >}}

* В режиме `nftables` сервисы NodePort доступны на localhost, если включён
  переключатель возможности `KubeProxyNFTablesLocalhostNodePorts` и в значении
  `--nodeport-addresses` явно указано `localhost`. Одного значения `all`
  для этого недостаточно. Соединения с NodePort на localhost перенаправляются
  через прокси в пользовательском пространстве, поэтому работают менее
  эффективно, чем обычное проксирование сервисов.

Сторонние сетевые плагины с собственной реализацией прокси могут поддерживать
NodePort на localhost. Сведения о поддержке см. в документации к плагину.

### `type: LoadBalancer` {#loadbalancer}

Если облачный провайдер поддерживает внешние балансировщики нагрузки,
значение `LoadBalancer` в поле `type` выделяет такой балансировщик для сервиса.
Балансировщик создаётся асинхронно, а сведения о нём публикуются в поле сервиса
`.status.loadBalancer`. Например:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app.kubernetes.io/name: MyApp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 9376
  clusterIP: 10.0.171.239
  type: LoadBalancer
status:
  loadBalancer:
    ingress:
    - ip: 192.0.2.127
```

Трафик с внешнего балансировщика поступает на поды бэкенда.
Способ его распределения определяет облачный провайдер.

При настройке сервиса `type: LoadBalancer` Kubernetes обычно сначала выполняет
те же действия, что и при создании сервиса `type: NodePort`.
Затем компонент cloud-controller-manager настраивает внешний балансировщик,
чтобы тот перенаправлял трафик на выделенный порт узла.

Можно [отключить](#load-balancer-nodeport-allocation) выделение порта узла
для сервиса с балансировщиком, если реализация облачного провайдера это поддерживает.

Некоторые облачные провайдеры позволяют задать `loadBalancerIP`. В таком случае
балансировщик создаётся с указанным IP-адресом. Если поле `loadBalancerIP`
не задано, балансировщик получает временный IP-адрес. Если провайдер не поддерживает
это поле, он проигнорирует заданное значение `loadBalancerIP`.

{{< note >}}
Поле сервиса `.spec.loadBalancerIP` объявлено устаревшим в Kubernetes v1.24.

Поведение этого поля было определено недостаточно точно и зависит от реализации.
Поле также не поддерживает двухстековые сети и может быть удалено в будущей
версии API.

Если провайдер позволяет задать IP-адреса балансировщика сервиса с помощью
своей аннотации, перейдите на эту аннотацию.

Если вы разрабатываете интеграцию балансировщика с Kubernetes, избегайте
этого поля. Вы можете интегрировать балансировщик с
[Gateway](https://gateway-api.sigs.k8s.io/docs/introduction/) вместо Service или определить
собственные аннотации сервиса, передающие те же сведения.
{{< /note >}}

#### Влияние состояния узлов на распределение трафика {#node-liveness-impact-on-load-balancer-traffic}

Проверки работоспособности в балансировщиках важны для современных приложений.
По результатам этих проверок балансировщик выбирает, на какой сервер
(виртуальную машину или IP-адрес) направлять трафик. API Kubernetes не определяет,
как реализовывать проверки работоспособности в управляемых Kubernetes
балансировщиках. Поведение определяют облачные провайдеры и разработчики
интеграций. Проверки работоспособности активно используются для поддержки поля
`externalTrafficPolicy` у сервисов.

#### Балансировщики с разными протоколами на разных портах {#load-balancers-with-mixed-protocol-types}

{{< feature-state feature_gate_name="MixedProtocolLBService" >}}

По умолчанию, если у сервиса типа LoadBalancer задано несколько портов,
у всех портов должен быть один протокол, поддерживаемый облачным провайдером.

Переключатель возможности `MixedProtocolLBService` (включён по умолчанию
в kube-apiserver начиная с v1.24) позволяет использовать разные протоколы
для портов сервиса типа LoadBalancer.

{{< note >}}
Набор протоколов для сервисов с балансировкой определяет облачный провайдер.
Провайдер может вводить дополнительные ограничения сверх ограничений API Kubernetes.
{{< /note >}}

#### Отключение выделения портов NodePort для балансировщика {#load-balancer-nodeport-allocation}

{{< feature-state for_k8s_version="v1.24" state="stable" >}}

Чтобы отключить выделение портов узла для сервиса `type: LoadBalancer`,
задайте полю `spec.allocateLoadBalancerNodePorts` значение `false`. Используйте
эту настройку только для балансировщиков, направляющих трафик напрямую в поды
без использования портов узлов. По умолчанию `spec.allocateLoadBalancerNodePorts`
равно `true`, и сервисы типа LoadBalancer продолжают выделять порты узлов. Если
у сервиса уже выделены порты узлов, установка `spec.allocateLoadBalancerNodePorts`
в `false` **не** освободит их автоматически. Чтобы освободить их, явно удалите
запись `nodePorts` для каждого порта сервиса.

#### Выбор класса реализации балансировщика {#load-balancer-class}

{{< feature-state for_k8s_version="v1.24" state="stable" >}}

Для сервиса типа `LoadBalancer` поле `.spec.loadBalancerClass` позволяет
выбрать реализацию балансировщика, отличную от стандартной реализации
облачного провайдера.

По умолчанию `.spec.loadBalancerClass` не задано. Сервис типа `LoadBalancer`
использует стандартную реализацию балансировщика облачного провайдера,
если провайдер настроен для кластера флагом компонента `--cloud-provider`.

Если задано поле `.spec.loadBalancerClass`, предполагается, что реализация
балансировщика указанного класса отслеживает сервисы. Реализация по умолчанию
(например, реализация облачного провайдера) игнорирует сервисы с этим полем.
Задать `spec.loadBalancerClass` можно только для сервиса типа `LoadBalancer`.
После установки изменить значение нельзя.
Значение `spec.loadBalancerClass` должно быть идентификатором в формате метки,
с необязательным префиксом, например `internal-vip` или `example.com/internal-vip`.
Имена без префикса зарезервированы для конечных пользователей.

#### Режим IP-адреса балансировщика {#load-balancer-ip-mode}

Для сервиса `type: LoadBalancer` контроллер может задать поле
`.status.loadBalancer.ingress.ipMode`. Оно определяет поведение IP-адреса
балансировщика и допускается только при наличии поля
`.status.loadBalancer.ingress.ip`.

У `.status.loadBalancer.ingress.ipMode` два возможных значения: `VIP` и `Proxy`.
По умолчанию используется `VIP`. В этом режиме трафик поступает на узел,
при этом адрес и порт назначения — IP-адрес и порт балансировщика.
При значении `Proxy` возможны два варианта в зависимости от того, как
балансировщик облачного провайдера доставляет трафик:

* Если трафик поступает на узел, а затем направляется в под через DNAT,
  адресом и портом назначения служат IP-адрес и порт узла.
* Если трафик поступает непосредственно в под, адресом и портом назначения
  служат IP-адрес и порт пода.

Реализации сервиса могут использовать эти сведения для настройки маршрутизации.

#### Внутренний балансировщик нагрузки {#internal-load-balancer}

В смешанной среде иногда нужно маршрутизировать трафик от сервисов в пределах
одного диапазона (виртуальных) сетевых адресов.

В среде с раздельными представлениями DNS для маршрутизации внешнего и внутреннего
трафика к одним и тем же конечным точкам нужны два сервиса.

Чтобы настроить внутренний балансировщик, добавьте в сервис аннотацию,
соответствующую вашему облачному провайдеру:

{{< tabs name="service_tabs" >}}
{{% tab name="По умолчанию" %}}
Выберите вкладку для своего облачного провайдера.
{{% /tab %}}

{{% tab name="GCP" %}}

```yaml
metadata:
  name: my-service
  annotations:
    networking.gke.io/load-balancer-type: "Internal"
```
{{% /tab %}}
{{% tab name="AWS" %}}

```yaml
metadata:
  name: my-service
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-scheme: "internal"
```

{{% /tab %}}
{{% tab name="Azure" %}}

```yaml
metadata:
  name: my-service
  annotations:
    service.beta.kubernetes.io/azure-load-balancer-internal: "true"
```

{{% /tab %}}
{{% tab name="IBM Cloud" %}}

```yaml
metadata:
  name: my-service
  annotations:
    service.kubernetes.io/ibm-load-balancer-cloud-provider-ip-type: "private"
```

{{% /tab %}}
{{% tab name="OpenStack" %}}

```yaml
metadata:
  name: my-service
  annotations:
    service.beta.kubernetes.io/openstack-internal-load-balancer: "true"
```

{{% /tab %}}
{{% tab name="Baidu Cloud" %}}

```yaml
metadata:
  name: my-service
  annotations:
    service.beta.kubernetes.io/cce-load-balancer-internal-vpc: "true"
```

{{% /tab %}}
{{% tab name="Tencent Cloud" %}}

```yaml
metadata:
  annotations:
    service.kubernetes.io/qcloud-loadbalancer-internal-subnetid: subnet-xxxxx
```

{{% /tab %}}
{{% tab name="Alibaba Cloud" %}}

```yaml
metadata:
  annotations:
    service.beta.kubernetes.io/alibaba-cloud-loadbalancer-address-type: "intranet"
```

{{% /tab %}}
{{% tab name="OCI" %}}

```yaml
metadata:
  name: my-service
  annotations:
    service.beta.kubernetes.io/oci-load-balancer-internal: true
```
{{% /tab %}}
{{< /tabs >}}

### `type: ExternalName` {#externalname}

Сервис типа ExternalName сопоставляется с DNS-именем вместо обычного
селектора вроде `my-service` или `cassandra`. DNS-имя задаётся
в поле `spec.externalName`.

Например, это определение сопоставляет сервис `my-service` в пространстве имён
`prod` с именем `my.database.example.com`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
  namespace: prod
spec:
  type: ExternalName
  externalName: my.database.example.com
```

{{< note >}}
Сервис типа `ExternalName` принимает строку с IPv4-адресом, но интерпретирует её
как DNS-имя из цифр. Такие имена не допускаются в DNS в интернете, поэтому
DNS-серверы не разрешают внешние имена, похожие на IPv4-адреса.

Чтобы сопоставить сервис непосредственно с конкретным IP-адресом, можно
использовать [headless-сервис](#headless-services).
{{< /note >}}

При поиске хоста `my-service.prod.svc.cluster.local` DNS-сервис кластера возвращает
запись `CNAME` со значением `my.database.example.com`. Клиенты обращаются
к `my-service` как к другим сервисам, при этом перенаправление происходит
на уровне DNS, без проксирования или пересылки трафика. Если позже вы захотите
перенести базу данных в кластер, запустите её поды, добавьте подходящие селекторы
или конечные точки и измените `type` сервиса.

{{< caution >}}
При использовании ExternalName с некоторыми распространёнными протоколами,
включая HTTP и HTTPS, могут возникнуть проблемы. Клиенты внутри кластера
используют имя хоста, отличное от имени, на которое ссылается ExternalName.

В протоколах, использующих имена хостов, это различие может привести к ошибкам
или неожиданным ответам. Исходный сервер может не распознать заголовок `Host:`
в HTTP-запросе, а TLS-сервер может не предоставить сертификат с именем хоста,
к которому подключился клиент.
{{< /caution >}}

## Headless-сервисы {#headless-services}

Бывают случаи, когда балансировка нагрузки и единый IP-адрес сервиса не нужны.
В таком случае можно создать так называемый _headless-сервис_, явно указав
значение `"None"` для кластерного IP-адреса (`.spec.clusterIP`).

Headless-сервис позволяет работать с другими механизмами обнаружения сервисов
без привязки к реализации Kubernetes.

Для headless-сервисов не выделяется кластерный IP-адрес. kube-proxy не обрабатывает
эти сервисы, и Kubernetes не выполняет для них балансировку и проксирование.

Headless-сервис позволяет клиенту подключаться напрямую к любому выбранному
поду. Такие сервисы не настраивают маршруты и пересылку пакетов с помощью
[виртуальных IP-адресов и прокси](/docs/reference/networking/virtual-ips/).
Вместо этого [DNS-сервис кластера](/docs/concepts/services-networking/dns-pod-service/)
возвращает IP-адреса отдельных конечных точек подов во внутренних DNS-записях.
Чтобы определить headless-сервис, задайте полю `.spec.type` значение
`ClusterIP` (оно же используется для `type` по умолчанию), а полю
`.spec.clusterIP` — значение `None`.

Строка `None` — специальное значение. Если оставить `.spec.clusterIP`
незаполненным, поведение будет другим.

Автоматическая настройка DNS зависит от наличия селектора у сервиса.

### С селекторами {#with-selectors}

Для headless-сервисов с селекторами контроллер конечных точек создаёт объекты
EndpointSlice через API Kubernetes и меняет конфигурацию DNS так, чтобы
возвращались записи A или AAAA (IPv4- или IPv6-адреса), указывающие
непосредственно на поды бэкенда сервиса.

### Без селекторов {#without-selectors}

Для headless-сервисов без селекторов плоскость управления не создаёт объекты
EndpointSlice. При этом система DNS ищет и настраивает:

* Записи DNS CNAME для сервисов [`type: ExternalName`](#externalname).
* Записи DNS A или AAAA для IP-адресов всех готовых конечных точек сервиса
  любого типа, кроме `ExternalName`.
  * Для конечных точек IPv4 система DNS создаёт записи A.
  * Для конечных точек IPv6 система DNS создаёт записи AAAA.

У headless-сервиса без селектора `port` должен совпадать с `targetPort`.

## Обнаружение сервисов {#discovering-services}

Клиенты внутри кластера Kubernetes могут находить сервисы двумя основными
способами: по переменным окружения и через DNS.

### Переменные окружения {#environment-variables}

При запуске пода на узле kubelet добавляет набор переменных окружения
для каждого активного сервиса. В именах переменных `{SVCNAME}_SERVICE_HOST`
и `{SVCNAME}_SERVICE_PORT` имя сервиса переводится в верхний регистр,
а дефисы заменяются подчёркиваниями.

Например, для сервиса `redis-primary`, который открывает TCP-порт 6379
и получил кластерный IP-адрес 10.0.0.11, появятся такие переменные окружения:

```shell
REDIS_PRIMARY_SERVICE_HOST=10.0.0.11
REDIS_PRIMARY_SERVICE_PORT=6379
REDIS_PRIMARY_PORT=tcp://10.0.0.11:6379
REDIS_PRIMARY_PORT_6379_TCP=tcp://10.0.0.11:6379
REDIS_PRIMARY_PORT_6379_TCP_PROTO=tcp
REDIS_PRIMARY_PORT_6379_TCP_PORT=6379
REDIS_PRIMARY_PORT_6379_TCP_ADDR=10.0.0.11
```

{{< note >}}
Если поду нужен доступ к сервису, а его порт и кластерный IP-адрес передаются
клиентским подам через переменные окружения, создайте сервис *до* создания
клиентских подов. Иначе переменные окружения в этих подах не будут заполнены.

Если для обнаружения кластерного IP-адреса сервиса используется только DNS,
порядок создания ресурсов не важен.
{{< /note >}}

Kubernetes также предоставляет переменные, совместимые с механизмом
«[устаревшие связи между контейнерами](https://docs.docker.com/engine/network/links/)»
в Docker Engine. Реализацию в Kubernetes см. в функции
[`makeLinkVariables`](https://github.com/kubernetes/kubernetes/blob/dd2d12f6dc0e654c15d5db57a5f9f6ba61192726/pkg/kubelet/envvars/envvars.go#L72).

### DNS {#dns}

Вы можете настроить DNS-сервис кластера Kubernetes с помощью
[дополнения](/docs/concepts/cluster-administration/addons/).
Эта настройка рекомендуется почти во всех случаях.

DNS-сервер с поддержкой обнаружения сервисов кластера, например CoreDNS,
отслеживает новые сервисы через API Kubernetes и создаёт набор DNS-записей
для каждого из них. Если DNS включён во всём кластере, все поды должны
автоматически разрешать DNS-имена сервисов.

Например, для сервиса `my-service` в пространстве имён Kubernetes `my-ns`
плоскость управления и DNS-сервис совместно создают DNS-запись
`my-service.my-ns`. Поды в пространстве имён `my-ns` смогут найти сервис
по имени `my-service`. Имя `my-service.my-ns` тоже сработает.

Из другого пространства имён нужно указывать имя вместе с пространством имён:
`my-service.my-ns`. Эти имена разрешаются в кластерный IP-адрес сервиса.

Kubernetes также поддерживает записи DNS SRV для именованных портов.
Если у сервиса `my-service.my-ns` есть порт с именем `http` и протоколом
`TCP`, запрос записи SRV для `_http._tcp.my-service.my-ns` позволяет
узнать номер порта `http` и IP-адрес.

Сервисы типа `ExternalName` доступны только через DNS-сервер Kubernetes.
Подробнее о разрешении имён для `ExternalName` см. в разделе
[«DNS для сервисов и подов»](/docs/concepts/services-networking/dns-pod-service/).

<!-- preserve existing hyperlinks -->
<a id="shortcomings" />
<a id="the-gory-details-of-virtual-ips" />
<a id="proxy-modes" />
<a id="proxy-mode-userspace" />
<a id="proxy-mode-iptables" />
<a id="proxy-mode-ipvs" />
<a id="ips-and-vips" />

## Механизм виртуальных IP-адресов {#virtual-ip-addressing-mechanism}

Как Kubernetes открывает доступ к сервису по виртуальному IP-адресу,
описано в разделе [«Виртуальные IP-адреса и прокси сервисов»](/docs/reference/networking/virtual-ips/).

### Политики трафика {#traffic-policies}

Поля `.spec.internalTrafficPolicy` и `.spec.externalTrafficPolicy` позволяют
управлять тем, как Kubernetes направляет трафик на исправные (готовые) бэкенды.

Подробнее см. раздел
[«Политики трафика»](/docs/reference/networking/virtual-ips/#traffic-policies).

### Управление распределением трафика {#traffic-distribution}

Поле `.spec.trafficDistribution` позволяет дополнительно влиять на маршрутизацию
трафика в сервисе Kubernetes. Политики трафика задают строгие гарантии,
а распределение трафика позволяет выразить _предпочтения_ (например, направлять
трафик к топологически более близким конечным точкам). Это может улучшить
производительность и надёжность или снизить стоимость.
В Kubernetes {{< skew currentVersion >}} поддерживаются следующие значения:

`PreferSameZone`
: Предпочтительны конечные точки, находящиеся в той же зоне, что и клиент.

`PreferSameNode`
: Предпочтительны конечные точки на том же узле, что и клиент.

`PreferClose` (устарело)
: Прежнее имя для `PreferSameZone`, менее явно выражающее его смысл.

Если поле не задано, реализация применяет свою стратегию маршрутизации
по умолчанию.

Подробнее см. раздел
[«Распределение трафика»](/docs/reference/networking/virtual-ips/#traffic-distribution).

### Привязка сеансов {#session-stickiness}

Чтобы соединения конкретного клиента всегда направлялись на один и тот же под,
настройте привязку сеанса по IP-адресу клиента. Подробнее см. раздел
[«Привязка сеансов»](/docs/reference/networking/virtual-ips/#session-affinity).

## Внешние IP-адреса {#external-ips}

{{< feature-state for_k8s_version="v1.36" state="deprecated" >}}

Всем пользователям следует начать переход с `externalIPs` на другие
механизмы. В качестве замены можно использовать контроллер внешнего
балансировщика нагрузки или реализацию Gateway API.

Если трафик на внешние IP-адреса маршрутизируется к одному или нескольким
узлам кластера, сервисы Kubernetes можно открыть на этих адресах через
`externalIPs`. Когда трафик поступает в кластер на внешний IP-адрес и порт
сервиса, правила и маршруты Kubernetes направляют его на одну из конечных
точек этого сервиса.

Поле `externalIPs` можно указать для любого
[типа сервиса](#publishing-services-service-types). Например, клиенты могут
обращаться к сервису `"my-service"` по TCP на `"198.51.100.32:80"`. Этот
адрес и порт определяются полями `.spec.externalIPs[]` и `.spec.ports[].port`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app.kubernetes.io/name: MyApp
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 49152
  externalIPs:
    - 198.51.100.32
```

{{< note >}}
За выделение адресов `externalIPs` отвечает администратор кластера.
Kubernetes этими адресами не управляет.
{{< /note >}}

## Объект API {#api-object}

Service — ресурс верхнего уровня в REST API Kubernetes. Подробнее см. описание
[объекта Service в API](/docs/reference/kubernetes-api/core/service-v1/).

## {{% heading "whatsnext" %}} {#what-s-next}

Подробнее о сервисах и их роли в Kubernetes:

* Выполните шаги из руководства
  [«Подключение приложений с помощью сервисов»](/docs/tutorials/services/connect-applications-service/).
* Прочитайте об [Ingress](/docs/concepts/services-networking/ingress/), который
  открывает доступ к сервисам внутри кластера через маршруты HTTP и HTTPS.
* Прочитайте о [Gateway](/docs/concepts/services-networking/gateway/), расширении
  Kubernetes с более гибкими настройками, чем у Ingress.

Дополнительные материалы:

* [Виртуальные IP-адреса и прокси сервисов](/docs/reference/networking/virtual-ips/)
* [Объекты EndpointSlice](/docs/concepts/services-networking/endpoint-slices/)
* [Справочник API Service](/docs/reference/kubernetes-api/core/service-v1/)
* [Справочник API EndpointSlice](/docs/reference/kubernetes-api/discovery/endpoint-slice-v1/)
* [Справочник API Endpoints (устарело)](/docs/reference/kubernetes-api/core/endpoints-v1/)
