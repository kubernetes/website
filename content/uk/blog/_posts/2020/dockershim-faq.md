---
layout: blog
title: "Поширені запитання про застарівання Dockershim"
date: 2020-12-02
slug: dockershim-faq
translator: >
  [Андрій Головін](https://github.com/Andygol)
---

_**Оновлення**: доступна [новіша версія](/uk/blog/2022/02/17/dockershim-faq/) цієї статті._

У цьому документі наведено відповіді на поширені запитання щодо застарівання Dockershim, оголошеного в межах випуску Kubernetes v1.20. Докладніше про застарівання Docker як середовища виконання контейнерів для kubelet Kubernetes і про те, що це означає, читайте в дописі [Не панікуйте: Kubernetes і Docker](/blog/2020/12/02/dont-panic-kubernetes-and-docker/).

Також можна прочитати, [як перевірити, чи вплине на вас вилучення Dockershim](/docs/tasks/administer-cluster/migrating-from-dockershim/check-if-dockershim-removal-affects-you/).

### Чому Dockershim застаріває? {#why-is-dockershim-being-deprecated}

Підтримка Dockershim стала значним тягарем для супроводжувачів Kubernetes. Стандарт CRI було створено, щоб зменшити цей тягар і забезпечити безперебійну взаємодію різних середовищ виконання контейнерів. Сам Docker наразі не реалізує CRI, і саме в цьому полягає проблема.

Dockershim завжди задумувався як тимчасове рішення (звідси й назва shim). Про обговорення в спільноті та планування можна прочитати в [пропозиції щодо покращення Kubernetes про вилучення Dockershim][drkep].

Крім того, у новіших середовищах виконання CRI реалізуються функції, значною мірою несумісні з Dockershim, зокрема cgroups v2 і простори імен користувачів. Вилучення підтримки Dockershim дасть змогу продовжити розробку в цих напрямах.

[drkep]: https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/2221-remove-dockershim

### Чи можу я й надалі використовувати Docker у Kubernetes 1.20? {#can-i-still-use-docker-in-kubernetes-1-20}

Так, у версії 1.20 змінюється лише одне: під час запуску [kubelet] з Docker як середовищем виконання виводиться одне попередження в журнал.

[kubelet]: /docs/reference/command-line-tools-reference/kubelet/

### Коли Dockershim буде вилучено? {#when-will-dockershim-be-removed}

З огляду на масштаби цієї зміни, ми застосовуємо більш тривалий графік виведення функції з використання. Dockershim не буде вилучено раніше Kubernetes 1.22, тобто найраніший випуск без Dockershim — 1.23 наприкінці 2021 року.

_Оновлення_: вилучення Dockershim заплановано у Kubernetes v1.24; див. [пропозицію щодо покращення Kubernetes про вилучення Dockershim][drkep].

Ми тісно співпрацюватимемо з постачальниками та іншими групами екосистеми, щоб забезпечити перехід, і оцінюватимемо ситуацію в міру її розвитку.

### Чи зможу я використовувати Dockershim після його вилучення з Kubernetes? {#can-i-still-use-dockershim-after-it-is-removed-from-kubernetes}

Оновлення:

Mirantis і Docker [зобовʼязалися][mirantis] підтримувати Dockershim після його вилучення з Kubernetes.

[mirantis]: https://www.mirantis.com/blog/mirantis-to-take-over-support-of-kubernetes-dockershim-2/

### Чи працюватимуть мої наявні образи Docker? {#will-my-existing-docker-images-still-work}

Так. Образи, створені за допомогою `docker build`, працюватимуть з усіма реалізаціями CRI. Усі наявні образи працюватимуть так само, як і раніше.

### А як щодо приватних образів? {#what-about-private-images}

Так. Усі середовища виконання CRI підтримують ту саму конфігурацію секретів для завантаження образів, що й Kubernetes, через PodSpec або ServiceAccount.

### Docker і контейнери — це одне й те саме? {#are-docker-and-containers-the-same-thing}

Docker популяризував модель контейнерів Linux і відіграв важливу роль у розробці базових технологій, однак контейнери в Linux існують уже давно. Екосистема контейнерів стала значно ширшою за Docker. Такі стандарти, як OCI та CRI, сприяли розвитку та вдосконаленню багатьох інструментів у нашій екосистемі: одні з них замінюють певні функції Docker, а інші — розширюють доступні можливості.

### Чи є приклади використання інших середовищ виконання у виробничих системах? {#are-there-examples-of-folks-using-other-runtimes-in-production-today}

Артефакти, створені проєктом Kubernetes (бінарні файли Kubernetes), перевіряються під час кожного випуску.

Крім того, проєкт [kind] уже певний час використовує containerd і відзначає покращення стабільності для своїх сценаріїв. Kind і containerd щодня багаторазово використовуються для перевірки змін у кодовій базі Kubernetes. Інші повʼязані проєкти дотримуються подібного підходу, демонструючи стабільність і зручність інших середовищ виконання контейнерів. Наприклад, OpenShift 4.x використовує середовище виконання [CRI-O] у виробничих системах із червня 2019 року.

Інші приклади й посилання можна знайти серед користувачів containerd і CRI-O — двох середовищ виконання контейнерів у межах Cloud Native Computing Foundation ([CNCF]).

- [containerd](https://github.com/containerd/containerd/blob/master/ADOPTERS.md)
- [CRI-O](https://github.com/cri-o/cri-o/blob/master/ADOPTERS.md)

[CRI-O]: https://cri-o.io/
[kind]: https://kind.sigs.k8s.io/
[CNCF]: https://cncf.io

### Постійно згадують OCI. Що це таке? {#people-keep-referencing-oci-what-is-that}

OCI — це [Open Container Initiative], яка стандартизувала багато інтерфейсів між інструментами й технологіями контейнеризації. Вона підтримує стандартні специфікації для пакування образів контейнерів (OCI image-spec) і запуску контейнерів (OCI runtime-spec). Також вона підтримує фактичну реалізацію runtime-spec — [runc], що є типовим базовим середовищем виконання і для [containerd], і для [CRI-O]. CRI спирається на ці низькорівневі специфікації, забезпечуючи наскрізний стандарт керування контейнерами.

[Open Container Initiative]: https://opencontainers.org/about/overview/
[runc]: https://github.com/opencontainers/runc
[containerd]: https://containerd.io/

### Яку реалізацію CRI слід використовувати? {#which-cri-implementation-should-i-use}

Це складне запитання, і відповідь залежить від багатьох чинників. Якщо Docker вам підходить, перехід на containerd має бути відносно простим і забезпечить кращу продуктивність та менші накладні витрати. Водночас радимо розглянути всі варіанти на [CNCF landscape], адже інший варіант може краще відповідати вашому середовищу.

[CNCF landscape]: https://landscape.cncf.io/?group=projects-and-products&view-mode=card#runtime--container-runtime

### На що звернути увагу під час зміни реалізації CRI? {#what-should-i-look-out-for-when-changing-cri-implementations}

Базовий код контейнеризації в Docker і більшості CRI (зокрема containerd) однаковий, однак є кілька відмінностей у деталях. Під час міграції варто врахувати:

- конфігурацію журналювання;
- обмеження ресурсів середовища виконання;
- сценарії підготовки вузлів, які викликають Docker або використовують його через сокет управління;
- втулки kubectl, яким потрібен Docker CLI або сокет управління;
- інструменти Kubernetes, яким потрібен прямий доступ до Docker (наприклад, kube-imagepuller);
- конфігурацію таких функцій, як `registry-mirrors` і незахищені реєстри;
- інші допоміжні сценарії чи служби, які очікують наявності Docker і працюють поза Kubernetes (наприклад, агенти моніторингу або безпеки);
- графічні процесори та спеціальне обладнання, а також інтеграцію з вашим середовищем виконання та Kubernetes.

Якщо ви використовуєте запити й обмеження ресурсів Kubernetes або DaemonSet для збирання журналів із файлів, вони й надалі працюватимуть так само. Але якщо ви налаштовували `dockerd`, ці налаштування, де це можливо, потрібно буде адаптувати для нового середовища виконання контейнерів.

Також зважайте, що перестане працювати все, що розраховує на запуск Docker для обслуговування системи або всередині контейнера під час створення образів. У першому випадку інструмент [`crictl`][cr] може безпосередньо замінити Docker (див. [налагодження вузлів Kubernetes за допомогою crictl](/docs/tasks/debug/debug-cluster/crictl/)); у другому можна використовувати новіші засоби збирання контейнерів, як-от [img], [buildah], [kaniko] або [buildkit-cli-for-kubectl], яким Docker не потрібен.

[cr]: https://github.com/kubernetes-sigs/cri-tools
[img]: https://github.com/genuinetools/img
[buildah]: https://github.com/containers/buildah
[kaniko]: https://github.com/GoogleContainerTools/kaniko
[buildkit-cli-for-kubectl]: https://github.com/vmware-tanzu/buildkit-cli-for-kubectl

Для containerd ознайомтеся з [документацією][documentation], щоб дізнатися про доступні параметри конфігурації під час міграції.

[documentation]: https://github.com/containerd/cri/blob/master/docs/registry.md

Вказівки щодо використання containerd і CRI-O з Kubernetes див. в документації Kubernetes про [середовища виконання контейнерів][Container Runtimes].

[Container Runtimes]: /docs/setup/production-environment/container-runtimes

### Що робити, якщо в мене є додаткові запитання? {#what-if-i-have-more-questions}

Якщо ви використовуєте дистрибутив Kubernetes із підтримкою постачальника, запитайте його про плани оновлення продуктів. Кінцеві користувачі можуть ставити запитання на нашому форумі спільноти: <https://discuss.kubernetes.io/>.

Також радимо прочитати чудовий допис [То Docker тепер застарів у Kubernetes?][dep], де докладніше обговорюються технічні аспекти змін.

[dep]: https://dev.to/inductor/wait-docker-is-deprecated-in-kubernetes-now-what-do-i-do-e4m

### Можна обійняти? {#can-i-have-a-hug}

Завжди, коли забажаєте! 🤗🤗
