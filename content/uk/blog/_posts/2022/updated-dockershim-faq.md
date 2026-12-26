---
layout: blog
title: "Оновлення: поширені запитання про вилучення Dockershim"
linkTitle: "Поширені запитання про вилучення Dockershim"
date: 2022-02-17
slug: dockershim-faq
aliases: [ '/uk/dockershim' ]
evergreen: true
translator: >
  [Андрій Головін](https://github.com/Andygol)
---

**Ця стаття замінює початкову статтю "[Поширені запитання про застарівання Dockershim](/uk/blog/2020/12/02/dockershim-faq/)", опубліковану наприкінці 2020 року. Вона містить оновлення для випуску Kubernetes v1.24.**

---

У цьому документі наведено відповіді на поширені запитання щодо вилучення _dockershim_ із Kubernetes. Про вилучення вперше [оголосили](/uk/blog/2020/12/08/kubernetes-1-20-release-announcement/) у межах випуску Kubernetes v1.20. У випуску Kubernetes [v1.24](/releases/#release-v1-24) dockershim було вилучено з Kubernetes.

Докладніше про значення цієї зміни читайте в дописі [Не панікуйте: Kubernetes і Docker](/blog/2020/12/02/dont-panic-kubernetes-and-docker/).

Щоб визначити, як вилучення dockershim вплине на вас або вашу організацію, прочитайте [як перевірити, чи вплине на вас вилучення dockershim](/docs/tasks/administer-cluster/migrating-from-dockershim/check-if-dockershim-removal-affects-you/).

За місяці й дні перед випуском Kubernetes 1.24 учасники проєкту Kubernetes доклали чимало зусиль, щоб забезпечити безперебійний перехід.

- Опублікували допис про [зобовʼязання та подальші кроки](/blog/2022/01/07/kubernetes-is-moving-on-from-dockershim/).
- Перевірили, чи існують суттєві перешкоди для переходу на [інші середовища виконання контейнерів](/docs/setup/production-environment/container-runtimes/#container-runtimes).
- Додали посібник із [переходу з dockershim](/docs/tasks/administer-cluster/migrating-from-dockershim/).
- Створили перелік [статей про вилучення dockershim і використання середовищ виконання, сумісних із CRI](/docs/reference/node/topics-on-dockershim-and-cri-compatible-runtimes/). До переліку входять згадані вище документи, а також вибрані зовнішні джерела, зокрема посібники постачальників.

### Чому dockershim вилучили з Kubernetes? {#why-was-the-dockershim-removed-from-kubernetes}

Перші версії Kubernetes працювали лише з одним середовищем виконання контейнерів: Docker Engine. Згодом Kubernetes додав підтримку інших середовищ виконання. Стандарт CRI було [створено](/blog/2016/12/container-runtime-interface-cri-in-kubernetes/), щоб забезпечити взаємодію між оркестраторами (як-от Kubernetes) і різними середовищами виконання контейнерів.

Docker Engine не реалізує цей інтерфейс (CRI), тому проєкт Kubernetes створив спеціальний код для спрощення переходу та включив цей код _dockershim_ безпосередньо до Kubernetes.

Код dockershim завжди задумувався як тимчасове рішення (звідси й назва shim). Про обговорення в спільноті та планування можна прочитати в [пропозиції щодо покращення Kubernetes про вилучення Dockershim][drkep]. Зрештою, підтримка dockershim стала значним тягарем для супроводжувачів Kubernetes.

Крім того, у новіших середовищах виконання CRI реалізуються функції, значною мірою несумісні з dockershim, зокрема cgroups v2 і простори імен користувачів. Вилучення dockershim із Kubernetes дає змогу продовжити розробку в цих напрямах.

[drkep]: https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/2221-remove-dockershim

### Docker і контейнери — це одне й те саме? {#are-docker-and-containers-the-same-thing}

Docker популяризував модель контейнерів Linux і відіграв важливу роль у розробці базових технологій, однак контейнери в Linux існують уже давно. Екосистема контейнерів стала значно ширшою за Docker. Такі стандарти, як OCI і CRI, допомогли багатьом інструментам розвиватися й процвітати в нашій екосистемі: деякі замінили окремі компоненти Docker, а інші розширили наявні можливості.

### Чи працюватимуть мої наявні образи контейнерів? {#will-my-existing-container-images-still-work}

Так. Образи, створені за допомогою `docker build`, працюватимуть з усіма реалізаціями CRI. Усі наявні образи працюватимуть так само, як і раніше.

#### А як щодо приватних образів? {#what-about-private-images}

Так. Усі середовища виконання CRI підтримують ту саму конфігурацію секретів для завантаження образів, що й Kubernetes, через PodSpec або ServiceAccount.

### Чи можу я використовувати Docker Engine у Kubernetes 1.23? {#can-i-still-use-docker-engine-in-kubernetes-1-23}

Так. Єдина зміна у версії 1.20 — одне попередження в логах, яке виводиться під час запуску [kubelet][], якщо як середовище виконання використовується Docker Engine. Це попередження відображатиметься в усіх версіях до 1.23 включно. Dockershim вилучили в Kubernetes 1.24.

Якщо ви використовуєте Kubernetes v1.24 або новішу версію, див. [Чи можу я й надалі використовувати Docker Engine як середовище виконання контейнерів?](#can-i-still-use-docker-engine-as-my-container-runtime).
(Памʼятайте: перейти з dockershim можна в будь-якому підтримуваному випуску Kubernetes; починаючи з v1.24, це обовʼязково, оскільки Kubernetes більше не містить dockershim.)

[kubelet]: /docs/reference/command-line-tools-reference/kubelet/

### Яку реалізацію CRI слід використовувати? {#which-cri-implementation-should-i-use}

Це складне запитання, і відповідь залежить від багатьох чинників. Якщо Docker Engine вам підходить, перехід на containerd має бути відносно простим і забезпечить кращу продуктивність та менші накладні витрати. Водночас радимо розглянути всі варіанти на [CNCF landscape][], адже інший варіант може краще відповідати вашому середовищу.

[CNCF landscape]: https://landscape.cncf.io/?group=projects-and-products&view-mode=card#runtime--container-runtime

#### Чи можу я використовувати Docker Engine як середовище виконання контейнерів? {#can-i-still-use-docker-engine-as-my-container-runtime}

Перш за все, якщо ви використовуєте Docker на власному компʼютері для розробки чи тестування контейнерів, нічого не змінюється. Ви можете й надалі локально використовувати Docker незалежно від того, які середовища виконання застосовуються у ваших кластерах Kubernetes. Саме це забезпечує взаємодія контейнерів.

Mirantis і Docker [зобовʼязалися][mirantis] підтримувати адаптер-заміну для Docker Engine і продовжувати його підтримку навіть після вилучення dockershim із Kubernetes. Цей адаптер називається [`cri-dockerd`](https://mirantis.github.io/cri-dockerd/).

Ви можете встановити `cri-dockerd` і використовувати його для зʼєднання kubelet із Docker Engine. Докладніше про налаштування див. у розділі [Docker Engine](/docs/setup/production-environment/container-runtimes/#docker).

[mirantis]: https://www.mirantis.com/blog/mirantis-to-take-over-support-of-kubernetes-dockershim-2/

### Чи є приклади використання інших середовищ виконання у виробничих системах? {#are-there-examples-of-folks-using-other-runtimes-in-production-today}

Артефакти, створені проєктом Kubernetes (бінарні файли Kubernetes), перевіряються під час кожного випуску.

Крім того, проєкт [kind][] уже певний час використовує containerd і відзначає покращення стабільності для своїх сценаріїв. Kind і containerd щодня багаторазово використовуються для перевірки змін у кодовій базі Kubernetes. Інші повʼязані проєкти дотримуються подібного підходу, демонструючи стабільність і зручність інших середовищ виконання контейнерів. Наприклад, OpenShift 4.x використовує середовище виконання [CRI-O][] у виробничих системах із червня 2019 року.

Інші приклади й посилання можна знайти серед користувачів containerd і CRI-O — двох середовищ виконання контейнерів у межах Cloud Native Computing Foundation ([CNCF][]).

- [containerd](https://github.com/containerd/containerd/blob/master/ADOPTERS.md)
- [CRI-O](https://github.com/cri-o/cri-o/blob/master/ADOPTERS.md)

[CRI-O]: https://cri-o.io/
[kind]: https://kind.sigs.k8s.io/
[CNCF]: https://cncf.io

### Постійно згадують OCI. Що це таке? {#people-keep-referencing-oci-what-is-that}

OCI — це [Open Container Initiative][], яка стандартизувала багато інтерфейсів між інструментами й технологіями контейнеризації. Вона підтримує стандартні специфікації для пакування образів контейнерів (OCI image-spec) і запуску контейнерів (OCI runtime-spec). Також вона підтримує фактичну реалізацію runtime-spec — [runc][], що є типовим базовим середовищем виконання і для [containerd][], і для [CRI-O][]. CRI спирається на ці низькорівневі специфікації, забезпечуючи наскрізний стандарт керування контейнерами.

[Open Container Initiative]: https://opencontainers.org/about/overview/
[runc]: https://github.com/opencontainers/runc
[containerd]: https://containerd.io/

### На що звернути увагу під час зміни реалізації CRI? {#what-should-i-look-out-for-when-changing-cri-implementations}

Базовий код контейнеризації в Docker і більшості CRI (зокрема containerd) однаковий, однак є кілька відмінностей у деталях. Під час міграції варто врахувати:

- конфігурацію логування;
- обмеження ресурсів середовища виконання;
- сценарії підготовки вузлів, які викликають `docker` або використовують Docker Engine через сокет управління;
- втулки kubectl, яким потрібен Docker CLI або сокет управління Docker Engine;
- інструменти Kubernetes, яким потрібен прямий доступ до Docker Engine (наприклад, застарілий інструмент `kube-imagepuller`);
- конфігурацію таких функцій, як `registry-mirrors` і незахищені реєстри;
- інші допоміжні сценарії чи демони, які очікують наявності Docker Engine і працюють поза Kubernetes (наприклад, агенти моніторингу або безпеки);
- графічні процесори та спеціальне обладнання, а також інтеграцію з вашим середовищем виконання та Kubernetes.

Якщо ви використовуєте запити й обмеження ресурсів Kubernetes або DaemonSet для збирання логів із файлів, вони й надалі працюватимуть так само. Але якщо ви налаштовували `dockerd`, ці налаштування, де це можливо, потрібно буде адаптувати для нового середовища виконання контейнерів.

Також зважайте, що перестане працювати все, що очікує запуску для обслуговування системи або всередині контейнера під час створення образів. У першому випадку інструмент [`crictl`][cr] може замінити Docker (див. [налагодження вузлів Kubernetes за допомогою crictl](/docs/tasks/debug/debug-cluster/crictl/)); у другому можна використовувати новіші засоби збирання контейнерів, як-от [img][], [buildah][], [kaniko][] або [buildkit-cli-for-kubectl][], яким Docker не потрібен.

[cr]: https://github.com/kubernetes-sigs/cri-tools
[img]: https://github.com/genuinetools/img
[buildah]: https://github.com/containers/buildah
[kaniko]: https://github.com/GoogleContainerTools/kaniko
[buildkit-cli-for-kubectl]: https://github.com/vmware-tanzu/buildkit-cli-for-kubectl

Для containerd ознайомтеся з [документацією][documentation], щоб дізнатися про доступні параметри конфігурації під час міграції.

[documentation]: https://github.com/containerd/cri/blob/master/docs/registry.md

Вказівки щодо використання containerd і CRI-O з Kubernetes див. у документації Kubernetes про [середовища виконання контейнерів][Container Runtimes].

[Container Runtimes]: /uk/docs/setup/production-environment/container-runtimes/

### Що робити, якщо в мене є додаткові запитання? {#what-if-i-have-more-questions}

Якщо ви використовуєте дистрибутив Kubernetes із підтримкою постачальника, запитайте його про плани оновлення продуктів. Кінцеві користувачі можуть ставити запитання на нашому форумі спільноти: <https://discuss.kubernetes.io/>.

Обговорити рішення про вилучення dockershim можна в окремому [тікеті на GitHub](https://github.com/kubernetes/kubernetes/issues/106917).

Також радимо прочитати чудовий допис «[То Docker тепер застарів у Kubernetes?][dep]», де докладніше обговорюються технічні аспекти змін.

[dep]: https://dev.to/inductor/wait-docker-is-deprecated-in-kubernetes-now-what-do-i-do-e4m

### Чи є інструменти, які допоможуть виявити використання dockershim? {#is-there-any-tooling-that-can-help-me-find-dockershim-in-use}

Так! [Detector for Docker Socket (DDS)][dds] — це втулок kubectl, який можна встановити й використати для перевірки кластера. DDS виявляє, чи підключають активні робочі навантаження Kubernetes сокет Docker Engine (`docker.sock`) як том. Докладніше про DDS і приклади використання див. у [README проєкту][dds].

[dds]: https://github.com/aws-containers/kubectl-detector-for-docker-socket

### Можна обійняти? {#can-i-have-a-hug}

Так, ми й надалі обіймаємо всіх, хто попросить. 🤗🤗🤗
