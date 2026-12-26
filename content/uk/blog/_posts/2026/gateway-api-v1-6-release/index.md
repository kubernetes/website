---
layout: blog
title: "Gateway API v1.6: TCPRoute і UDPRoute переходять до стандартного статусу"
date: 2026-08-03T08:00:00-08:00
slug: gateway-api-v1-6-release
author: >
  [Beka Modebadze](https://github.com/bexxmodd) (Google),
  [Ricardo Katz](https://github.com/rikatz) (Red Hat)
translator: >
  [Андрій Головін](https://github.com/Andygol)
---

![Логотип Gateway API](/blog/2026/08/03/gateway-api-v1-6-release/gateway-api-logo.svg)

Спільнота Kubernetes SIG Network із задоволенням повідомляє про випуск **Gateway API v1.6.0**, який відбувся 30 червня цього року!

Gateway API став стандартом для сучасної, рольової та виразної мережевої взаємодії служб у Kubernetes. У попередніх випусках Gateway API заклав виробничу основу для трафіку HTTP і TLS на рівні 7 моделі OSI. У версії 1.6.0 Gateway API робить важливий крок уперед: розширює стандартну маршрутизацію протоколів рівня 4 і вводить чіткіші межі API для експериментальних нововведень.

Коротко про нове у Gateway API v1.6.0:

* **TCPRoute і UDPRoute переходять до стандартного статусу**: маршрутизація необробленого трафіку TCP та UDP рівня 4 досягає стабільності GA у версії API `v1`.
* **Виокремлення групи експериментального API**: нові експериментальні ресурси визначаються в окремій групі API (`gateway.networking.x-k8s.io`) і отримують префікс `X`, щоб чітко розмежувати експериментальні й стандартні ресурси.

Розгляньмо деталі!

## TCPRoute і UDPRoute переходять до стандартного статусу {#tcproute-and-udproute-graduate-to-standard}

Відповідальні: [Nick Young](https://github.com/youngnick), [Ricardo Katz](https://github.com/rikatz) і [Zac Nixon](https://github.com/zac-nixon)

* [GEP-2644 — TCPRoute](https://gateway-api.sigs.k8s.io/geps/gep-2644/)
* [GEP-2645 — UDPRoute](https://gateway-api.sigs.k8s.io/geps/gep-2645/)

Досі Gateway API надавав стабільну модель маршрутизації лише для трафіку HTTP і TLS. Робочі навантаження, що використовують необроблений протокол поверх TCP або UDP (бази даних, DNS, VoIP, ігри, телеметрія IoT), не мали переносимого способу підʼєднання до Gateway. Користувачам доводилося використовувати звичайний Kubernetes Service або CRD, специфічний для конкретної реалізації, який неможливо перенести між контролерами Gateway.

[TCPRoute] і [UDPRoute] усувають цю прогалину: маршрутизація трафіку до серверних компонентів відбувається лише на основі протоколу й порту, без урахування рівня 7. У цьому випуску обидва ресурси переходять з експериментального каналу до стандартного та версії API `v1`. Версії `v1alpha2` для кожного ресурсу застаріли у випуску v1.6, їх буде вилучено в майбутньому випуску.

### Як це працює {#how-it-works}

Gateway потрібен слухач, який дозволяє підʼєднання TCPRoute:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: example-gateway
spec:
  gatewayClassName: example-gateway-class
  listeners:
    - name: foo
      protocol: TCP
      port: 12345
      allowedRoutes:
        kinds:
          - kind: TCPRoute
```

Після цього TCPRoute підʼєднується до слухача й пересилає трафік до серверного компонента:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: TCPRoute
metadata:
  name: tcp-app
spec:
  parentRefs:
    - name: example-gateway
      sectionName: foo
  rules:
    - backendRefs:
        - name: my-foo-service
          port: 6000
```

Трафік, що надходить на порт Gateway `12345`, проксується до точок доступу `my-foo-service` на порту `6000`. Якщо не вказати `sectionName` і `port` у `parentRefs`, маршрут підʼєднається до кожного слухача TCP Gateway, а не лише до одного.

UDPRoute працює так само; замініть протокол слухача й тип маршруту:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: example-gateway
spec:
  gatewayClassName: example-gateway-class
  listeners:
    - name: foo
      protocol: UDP
      port: 12345
      allowedRoutes:
        kinds:
          - kind: UDPRoute
---
apiVersion: gateway.networking.k8s.io/v1
kind: UDPRoute
metadata:
  name: udp-app
spec:
  parentRefs:
    - name: example-gateway
      sectionName: foo
  rules:
    - backendRefs:
        - name: my-foo-service
          port: 6000
```

## XBackend зʼявляється в експериментальному каналі {#xbackend-arrives-in-experimental}

Відповідальний: [Keith Mattix II](https://github.com/keithmattix)

* [GEP-4894 — ресурс Backend](https://github.com/kubernetes-sigs/gateway-api/issues/4894)

Gateway API v1.6 представляє новий ресурс `XBackend` — універсальний декоратор Service (та інших типів серверних компонентів) у Gateway API.

Ресурс Service — чудовий, стабільний і гнучкий обʼєкт, але за це доводиться платити: його гнучкість створює багато граничних випадків, які Gateway API має обробляти, а стабільність не дає додавати в Service нові концепції.

Ресурс XBackend розвиває ідеї з основної [пропозиції KEP щодо `EndpointSelector`](https://github.com/kubernetes/enhancements/issues/6116), додаючи власний обʼєкт Gateway API, який і надалі спрямовує трафік до програми-серверного компонента, але дає спільноті змогу розширювати його для сценаріїв, які складно або небезпечно обробляти через Service.

Перша версія XBackend підтримує призначення `ExternalHostname`. Gateway API не дозволяє використовувати Service для таких призначень через ризик атак із неправильно делегованими повноваженнями (confused deputy).

Для XBackend ця підтримка є розширеною та необовʼязковою функцією: реалізації й користувачі можуть увімкнути її, розуміючи повʼязані з безпекою компроміси.

Ця підтримка дуже корисна для сценаріїв вихідного трафіку (найчастіше вони застосовуються робочими навантаженнями агентів, розміщених у кластері). Спільнота також працює над формалізацією цих сценаріїв у GEP про Gateway для вихідного трафіку. Робота триває — стежте за новинами!

**API XBackend експериментальний, а його поведінка може змінитися. Не вважайте його готовим до виробничого використання.**

Нижче наведено приклад Gateway із серверним компонентом ExternalHostname для вихідного запиту до хмарного API ШІ:

```yaml

# TLS на рівні Gateway і надалі визначає параметри вхідних зʼєднань
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
spec:
  listeners:
  - name: https
    protocol: HTTPS
    tls:
      certificateRefs:
      - name: gateway-cert
---
# Ресурс серверного компонента для зовнішнього призначення
apiVersion: gateway.networking.x-k8s.io/v1alpha1
kind: XBackend
metadata:
  name: ai-provider-api
  namespace: ai-apps
spec:
  type: ExternalHostname
  externalHostname:
    hostname: api.ai-provider.com

---
# HTTPRoute із посиланням на XBackend
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
spec:
  rules:
  - backendRefs:
    - name: ai-provider-api
      kind: XBackend
      group: gateway.networking.x-k8s.io
```

Спільнота також працює над перенесенням конфігурації збереження сеансів із `XBackendTrafficPolicy` до `XBackend`, а також над іншими сценаріями, як-от повторні спроби, ініціація TLS та подібна конфігурація, яку корисно задавати для кожної програми, а не для кожного маршруту.

## Експериментальні ресурси переходять до іншої групи API {#experimental-resources-move-off-the-standard-api-group}

Раніше експериментальні ресурси використовували ту саму групу API, що й стандартні — `gateway.networking.k8s.io`; їх розрізняла лише версія на кшталт `v1alpha2`. TCPRoute і UDPRoute були останніми ресурсами, які переходили до стандартного статусу за цією схемою.

Надалі нові експериментальні ресурси визначатимуться в окремій групі `gateway.networking.x-k8s.io`, а назви їхніх типів API матимуть префікс `X` — наприклад, XBackend і XMesh. Коли такий ресурс переходить до стандартного статусу, його перейменовують, переносять до групи `gateway.networking.k8s.io` і прибирають префікс `X`; наприклад, очікується, що XMesh стане Mesh.

Таке розділення чітко позначає межу між експериментальним і стандартним статусами на рівні групи API, а не лише рядка версії.

## Подальші плани й долучення {#what-s-next-getting-involved}

Перехід TCPRoute і UDPRoute до стандартного статусу — важливий крок на шляху до повноцінного універсального API для вхідного трафіку й сітки служб у робочих навантаженнях Kubernetes, що охоплює протоколи рівнів 4 і 7.

### Спробуйте {#try-it-out}

Уже сьогодні можна почати використовувати Gateway API v1.6.0 з улюбленою реалізацією контролера Gateway:

* Докладні посібники й довідку API див. у [документації Gateway API](https://gateway-api.sigs.k8s.io/).
* Повну інформацію про встановлення CRD і зміни див. у [примітках до випуску v1.6.0](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.6.0).

У Gateway API є великий набір тестів відповідності, щоб забезпечити однакову переносиму поведінку в усіх реалізаціях. Нижче наведено реалізації, сумісні з v1.6 на момент публікації статті:

* [Agentgateway](https://github.com/kubernetes-sigs/gateway-api/tree/main/conformance/reports/v1.6/agentgateway-agentgateway)
* [Airlock Microgateway](https://github.com/kubernetes-sigs/gateway-api/tree/main/conformance/reports/v1.6/airlock-microgateway)
* [GKE Gateway](https://github.com/kubernetes-sigs/gateway-api/tree/main/conformance/reports/v1.6/gke-gateway)
* [kgateway](https://github.com/kubernetes-sigs/gateway-api/tree/main/conformance/reports/v1.6/kgateway)
* [NGINX Gateway Fabric](https://github.com/kubernetes-sigs/gateway-api/tree/main/conformance/reports/v1.6/nginx-nginx-gateway-fabric)
* [Traefik Proxy](https://github.com/kubernetes-sigs/gateway-api/tree/main/conformance/reports/v1.6/traefik-traefik)

### Долучайтеся {#get-involved}

Gateway API — відкритий проєкт, яким керує спільнота в межах Kubernetes SIG Network. Ми раді внескам, відгукам і участі кожного!

* **Долучайтеся до каналу Slack**: приєднуйтеся до `#sig-network-gateway-api` у [Kubernetes Slack](https://slack.k8s.io/).
* **Відвідуйте зустрічі спільноти**: зустрічі спільноти відбуваються щотижня. Дати й порядок денний див. у [календарі SIG Network](https://www.kubernetes.dev/community/community-groups/sigs/network/).
* **Долучайтеся на GitHub**: створюйте задачі, пропонуйте покращення (GEP) або надсилайте PR до [kubernetes-sigs/gateway-api](https://github.com/kubernetes-sigs/gateway-api).

### Подяки {#acknowledgments}

Щиро дякуємо всім учасникам, рецензентам, супроводжувачам і авторам реалізацій, чия наполеглива праця зробила Gateway API v1.6.0 можливим!

[TCPRoute]: https://gateway-api.sigs.k8s.io/guides/user-guides/tcp/
[UDPRoute]: https://gateway-api.sigs.k8s.io/guides/user-guides/udp/
