---
title: Установка и настройка kubectl в Linux
content_type: task
weight: 10
---

## {{% heading "prerequisites" %}}

Минорный номер версии kubectl должен отличаться от номера версии кластера не более чем на единицу.
Например, клиент v{{< skew currentVersion >}} может работать с управляющим слоем
версий v{{< skew currentVersionAddMinor -1 >}}, v{{< skew currentVersionAddMinor 0 >}}
и v{{< skew currentVersionAddMinor 1 >}}.
Устанавливайте последнюю совместимую версию kubectl, чтобы избежать непредвиденных проблем.

## Установка kubectl в Linux {#install-kubectl-on-linux}

Выберите способ установки:

- [Скачать исполняемый файл kubectl с помощью curl](#install-kubectl-binary-with-curl-on-linux)
- [Воспользоваться пакетным менеджером дистрибутива](#install-using-native-package-management)
- [Воспользоваться Snap или Homebrew](#install-using-other-package-management)

### Установка с помощью curl {#install-kubectl-binary-with-curl-on-linux}

1. Скачайте последнюю версию командой для вашей архитектуры:

   {{< tabs name="download_binary_linux" >}}
   {{< tab name="x86-64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   {{< /tab >}}
   {{< tab name="ARM64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/arm64/kubectl"
   {{< /tab >}}
   {{< /tabs >}}

   {{< note >}}
   Чтобы скачать нужную версию, замените в команде
   `$(curl -L -s https://dl.k8s.io/release/stable.txt)` на её номер с префиксом `v`.

   Например, для версии {{< skew currentPatchVersion >}} в Linux на x86-64 выполните:

   ```bash
   curl -LO https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/linux/amd64/kubectl
   ```

   Для Linux на ARM64 выполните:

   ```bash
   curl -LO https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/linux/arm64/kubectl
   ```

   {{< /note >}}

1. Проверьте контрольную сумму исполняемого файла. Этот шаг необязателен.

   Скачайте файл с контрольной суммой kubectl:

   {{< tabs name="download_checksum_linux" >}}
   {{< tab name="x86-64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
   {{< /tab >}}
   {{< tab name="ARM64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/arm64/kubectl.sha256"
   {{< /tab >}}
   {{< /tabs >}}

   Сверьте контрольную сумму скачанного файла kubectl со значением в этом файле:

   ```bash
   echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
   ```

   Если суммы совпадают, вы увидите:

   ```console
   kubectl: OK
   ```

   Если суммы различаются, `sha256sum` завершится с ненулевым кодом и выведет примерно следующее:

   ```console
   kubectl: FAILED
   sha256sum: WARNING: 1 computed checksum did NOT match
   ```

   {{< note >}}
   Скачивайте исполняемый файл и контрольную сумму для одной и той же версии kubectl.
   {{< /note >}}

1. Установите kubectl:

   ```bash
   sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
   ```

   {{< note >}}
   Если у вас нет прав root, установите kubectl в каталог `~/.local/bin`:

   ```bash
   chmod +x kubectl
   mkdir -p ~/.local/bin
   mv ./kubectl ~/.local/bin/kubectl
   # Добавьте ~/.local/bin в начало или конец $PATH
   ```

   {{< /note >}}

1. Проверьте версию установленного клиента:

   ```bash
   kubectl version --client
   ```

   Чтобы получить подробные сведения о версии, выполните:

   ```cmd
   kubectl version --client --output=yaml
   ```

### Установка с помощью пакетного менеджера дистрибутива {#install-using-native-package-management}

{{< tabs name="kubectl_install" >}}
{{% tab name="Дистрибутивы на базе Debian" %}}

1. Обновите индекс пакетов `apt` и установите пакеты, необходимые для работы с репозиторием Kubernetes:

   ```shell
   sudo apt-get update
   # Если apt-transport-https присутствует только для совместимости, его можно пропустить
   sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
   ```

2. Скачайте открытый ключ подписи пакетов Kubernetes. Во всех репозиториях Kubernetes
   используется один и тот же ключ, поэтому версия в его URL не имеет значения.

   ```shell
   # Если каталога /etc/apt/keyrings нет, создайте его перед вызовом curl. См. примечание ниже.
   # sudo mkdir -p -m 755 /etc/apt/keyrings
   curl -fsSL https://pkgs.k8s.io/core:/stable:/{{< param "version" >}}/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
   sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg # Разрешить программам APT читать файл ключей без прав root
   ```

{{< note >}}
В версиях до Debian 12 и Ubuntu 22.04 каталога `/etc/apt/keyrings` по умолчанию нет.
Создайте его перед выполнением команды `curl`.
{{< /note >}}

3. Добавьте репозиторий Kubernetes для `apt`. Если вам нужна другая минорная версия,
   замените {{< param "version" >}} в команде ниже на нужную версию.

   ```shell
   # Команда перезаписывает существующие настройки в /etc/apt/sources.list.d/kubernetes.list
   echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/{{< param "version" >}}/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
   sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list   # Разрешить чтение настроек таким инструментам, как command-not-found
   ```

{{< note >}}
Чтобы перейти на другую минорную версию kubectl, измените номер версии в
`/etc/apt/sources.list.d/kubernetes.list`, затем выполните `apt-get update`
и `apt-get upgrade`. Подробнее см. в разделе
[«Смена репозитория пакетов Kubernetes»](/docs/tasks/administer-cluster/kubeadm/change-package-repository/).
{{< /note >}}

4. Обновите индекс пакетов и установите kubectl:

   ```shell
   sudo apt-get update
   sudo apt-get install -y kubectl
   ```

{{% /tab %}}

{{% tab name="Дистрибутивы на базе Red Hat" %}}

1. Добавьте репозиторий Kubernetes для `yum`. Если вам нужна другая минорная версия,
   замените {{< param "version" >}} в команде ниже на нужную версию.

   ```bash
   # Команда перезаписывает существующие настройки в /etc/yum.repos.d/kubernetes.repo
   cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
   [kubernetes]
   name=Kubernetes
   baseurl=https://pkgs.k8s.io/core:/stable:/{{< param "version" >}}/rpm/
   enabled=1
   gpgcheck=1
   gpgkey=https://pkgs.k8s.io/core:/stable:/{{< param "version" >}}/rpm/repodata/repomd.xml.key
   EOF
   ```

{{< note >}}
Чтобы перейти на другую минорную версию kubectl, измените номер версии в
`/etc/yum.repos.d/kubernetes.repo` перед выполнением `dnf update`.
Подробнее см. в разделе
[«Смена репозитория пакетов Kubernetes»](/docs/tasks/administer-cluster/kubeadm/change-package-repository/).
{{< /note >}}

2. Установите kubectl с помощью `dnf`:

   ```bash
   sudo dnf install -y kubectl
   ```

{{% /tab %}}

{{% tab name="Дистрибутивы на базе SUSE" %}}

1. Добавьте репозиторий Kubernetes для `zypper`. Если вам нужна другая минорная версия,
   замените {{< param "version" >}} в команде ниже на нужную версию.

   ```bash
   # Команда перезаписывает существующие настройки в /etc/zypp/repos.d/kubernetes.repo
   cat <<EOF | sudo tee /etc/zypp/repos.d/kubernetes.repo
   [kubernetes]
   name=Kubernetes
   baseurl=https://pkgs.k8s.io/core:/stable:/{{< param "version" >}}/rpm/
   enabled=1
   gpgcheck=1
   gpgkey=https://pkgs.k8s.io/core:/stable:/{{< param "version" >}}/rpm/repodata/repomd.xml.key
   EOF
   ```

{{< note >}}
Чтобы перейти на другую минорную версию kubectl, измените номер версии в
`/etc/zypp/repos.d/kubernetes.repo` перед выполнением `zypper update`.
Подробнее см. в разделе
[«Смена репозитория пакетов Kubernetes»](/docs/tasks/administer-cluster/kubeadm/change-package-repository/).
{{< /note >}}

2. Обновите пакеты с помощью `zypper` и подтвердите добавление репозитория:

   ```bash
   sudo zypper update
   ```

   Когда `zypper` предложит принять ключ подписи, проверьте его отпечаток.
   Нажмите `t`, чтобы принять ключ на время, или `a`, чтобы доверять ему постоянно.

   ```
   New repository or package signing key received:

   Repository:       Kubernetes
   Key Fingerprint:  1111 2222 3333 4444 5555 6666 7777 8888 9999 AAAA
   Key Name:         isv:kubernetes OBS Project <isv:kubernetes@build.opensuse.org>
   Key Algorithm:    RSA 2048
   Key Created:      Thu 25 Aug 2022 01:21:11 PM -03
   Key Expires:      Sat 02 Nov 2024 01:21:11 PM -03 (expires in 85 days)
   Rpm Name:         gpg-pubkey-9a296436-6307a177

   Note: Signing data enables the recipient to verify that no modifications occurred after the data
   were signed. Accepting data with no, wrong or unknown signature can lead to a corrupted system
   and in extreme cases even to a system compromise.

   Note: A GPG pubkey is clearly identified by its fingerprint. Do not rely on the key's name. If
   you are not sure whether the presented key is authentic, ask the repository provider or check
   their web site. Many providers maintain a web page showing the fingerprints of the GPG keys they
   are using.

   Do you want to reject the key, trust temporarily, or trust always? [r/t/a/?] (r): a
   ```

3. Установите kubectl с помощью `zypper`:

   ```bash
   sudo zypper install -y kubectl
   ```

{{% /tab %}}
{{< /tabs >}}

### Установка с помощью Snap или Homebrew {#install-using-other-package-management}

{{< tabs name="other_kubectl_install" >}}
{{% tab name="Snap" %}}
Если в Ubuntu или другом дистрибутиве Linux вы используете пакетный менеджер
[Snap](https://snapcraft.io/docs/installing-snapd), установите kubectl как
[snap-пакет](https://snapcraft.io/).

```shell
snap install kubectl --classic
kubectl version --client
```

{{% /tab %}}

{{% tab name="Homebrew" %}}
В Linux с пакетным менеджером [Homebrew](https://docs.brew.sh/Homebrew-on-Linux)
вы можете [установить kubectl через него](https://docs.brew.sh/Homebrew-on-Linux#install).

```shell
brew install kubectl
kubectl version --client
```

{{% /tab %}}

{{< /tabs >}}

## Проверка конфигурации kubectl {#verify-kubectl-configuration}

{{< include "included/verify-kubectl.md" >}}

## Дополнительная настройка и плагины kubectl {#optional-kubectl-configurations-and-plugins}

### Автодополнение команд {#enable-shell-autocompletion}

kubectl поддерживает автодополнение в Bash, Zsh, Fish и PowerShell. С ним вам
не придётся вводить команды и параметры целиком.

Ниже описано, как включить автодополнение в Bash, Fish и Zsh.

{{< tabs name="kubectl_autocompletion" >}}
{{< tab name="Bash" include="included/optional-kubectl-configs-bash-linux.md" />}}
{{< tab name="Fish" include="included/optional-kubectl-configs-fish.md" />}}
{{< tab name="Zsh" include="included/optional-kubectl-configs-zsh.md" />}}
{{< /tabs >}}

### Настройка kuberc {#configure-kuberc}

Подробнее см. в разделе [kuberc](/docs/reference/kubectl/kuberc/).

### Установка плагина `kubectl convert` {#install-kubectl-convert-plugin}

{{< include "included/kubectl-convert-overview.md" >}}

1. Скачайте последнюю версию командой для вашей архитектуры:

   {{< tabs name="download_convert_binary_linux" >}}
   {{< tab name="x86-64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl-convert"
   {{< /tab >}}
   {{< tab name="ARM64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/arm64/kubectl-convert"
   {{< /tab >}}
   {{< /tabs >}}

1. Проверьте контрольную сумму исполняемого файла. Этот шаг необязателен.

   Скачайте файл с контрольной суммой kubectl-convert:

   {{< tabs name="download_convert_checksum_linux" >}}
   {{< tab name="x86-64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl-convert.sha256"
   {{< /tab >}}
   {{< tab name="ARM64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/arm64/kubectl-convert.sha256"
   {{< /tab >}}
   {{< /tabs >}}

   Сверьте контрольную сумму скачанного файла kubectl-convert со значением в этом файле:

   ```bash
   echo "$(cat kubectl-convert.sha256) kubectl-convert" | sha256sum --check
   ```

   Если суммы совпадают, вы увидите:

   ```console
   kubectl-convert: OK
   ```

   Если суммы различаются, `sha256sum` завершится с ненулевым кодом и выведет примерно следующее:

   ```console
   kubectl-convert: FAILED
   sha256sum: WARNING: 1 computed checksum did NOT match
   ```

   {{< note >}}
   Скачивайте исполняемый файл и контрольную сумму для одной и той же версии kubectl-convert.
   {{< /note >}}

1. Установите kubectl-convert:

   ```bash
   sudo install -o root -g root -m 0755 kubectl-convert /usr/local/bin/kubectl-convert
   ```

1. Проверьте, что плагин установлен:

   ```shell
   kubectl convert --help
   ```

   Если команда вывела справку, плагин установлен и доступен.

1. После установки удалите скачанные файлы:

   ```bash
   rm kubectl-convert kubectl-convert.sha256
   ```

## {{% heading "whatsnext" %}}

{{< include "included/kubectl-whats-next.md" >}}
