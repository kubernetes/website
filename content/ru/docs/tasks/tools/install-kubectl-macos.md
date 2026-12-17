---
title: Установка и настройка kubectl в macOS
content_type: task
weight: 10
---

## {{% heading "prerequisites" %}}

Минорный номер версии kubectl должен отличаться от номера версии кластера не более чем на единицу.
Например, клиент v{{< skew currentVersion >}} может работать с управляющим слоем
версий v{{< skew currentVersionAddMinor -1 >}}, v{{< skew currentVersionAddMinor 0 >}}
и v{{< skew currentVersionAddMinor 1 >}}.
Устанавливайте последнюю совместимую версию kubectl, чтобы избежать непредвиденных проблем.

## Установка kubectl в macOS {#install-kubectl-on-macos}

Выберите способ установки:

- [Скачать исполняемый файл kubectl с помощью curl](#install-kubectl-binary-with-curl-on-macos)
- [Установить kubectl через Homebrew](#install-with-homebrew-on-macos)
- [Установить kubectl через MacPorts](#install-with-macports-on-macos)

После установки [проверьте конфигурацию kubectl](#verify-kubectl-configuration).
При необходимости включите [автодополнение команд](#enable-shell-autocompletion),
[настройте kuberc](#configure-kuberc) или установите [плагин `kubectl convert`](#install-kubectl-convert-plugin).

### Установка с помощью curl {#install-kubectl-binary-with-curl-on-macos}

1. Скачайте последнюю версию командой для вашего процессора:

   {{< tabs name="download_binary_macos" >}}
   {{< tab name="Intel" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl"
   {{< /tab >}}
   {{< tab name="Apple Silicon" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl"
   {{< /tab >}}
   {{< /tabs >}}

   {{< note >}}
   Чтобы скачать нужную версию, замените в команде
   `$(curl -L -s https://dl.k8s.io/release/stable.txt)` на её номер с префиксом `v`.

   Например, для версии {{< skew currentPatchVersion >}} на Mac с процессором Intel выполните:

   ```bash
   curl -LO "https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/darwin/amd64/kubectl"
   ```

   На Mac с Apple Silicon выполните:

   ```bash
   curl -LO "https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/darwin/arm64/kubectl"
   ```

   {{< /note >}}

1. Проверьте контрольную сумму исполняемого файла. Этот шаг необязателен.

   Скачайте файл с контрольной суммой kubectl:

   {{< tabs name="download_checksum_macos" >}}
   {{< tab name="Intel" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl.sha256"
   {{< /tab >}}
   {{< tab name="Apple Silicon" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl.sha256"
   {{< /tab >}}
   {{< /tabs >}}

   Сверьте контрольную сумму скачанного файла kubectl со значением в этом файле:

   ```bash
   echo "$(cat kubectl.sha256)  kubectl" | shasum -a 256 --check
   ```

   Если суммы совпадают, вы увидите:

   ```console
   kubectl: OK
   ```

   Если суммы различаются, `shasum` завершится с ненулевым кодом и выведет примерно следующее:

   ```console
   kubectl: FAILED
   shasum: WARNING: 1 computed checksum did NOT match
   ```

   {{< note >}}
   Скачивайте исполняемый файл и контрольную сумму для одной и той же версии kubectl.
   {{< /note >}}

1. Сделайте файл kubectl исполняемым:

   ```bash
   chmod +x ./kubectl
   ```

1. Переместите исполняемый файл kubectl в каталог из переменной окружения `PATH`:

   ```bash
   sudo mv ./kubectl /usr/local/bin/kubectl
   sudo chown root: /usr/local/bin/kubectl
   ```

   {{< note >}}
   Убедитесь, что `/usr/local/bin` входит в `PATH`.
   {{< /note >}}

1. Проверьте версию установленного клиента:

   ```bash
   kubectl version --client
   ```

   Чтобы получить подробные сведения о версии, выполните:

   ```cmd
   kubectl version --client --output=yaml
   ```

1. Если вы скачали файл с контрольной суммой, удалите его после установки:

   ```bash
   rm kubectl.sha256
   ```

### Установка через Homebrew {#install-with-homebrew-on-macos}

1. Если вы пользуетесь пакетным менеджером [Homebrew](https://brew.sh/), выполните одну из команд:

   ```bash
   brew install kubectl
   ```

   Или:

   ```bash
   brew install kubernetes-cli
   ```

1. Проверьте версию установленного клиента:

   ```bash
   kubectl version --client
   ```

### Установка через MacPorts {#install-with-macports-on-macos}

1. Если вы пользуетесь пакетным менеджером [MacPorts](https://macports.org/), выполните:

   ```bash
   sudo port selfupdate
   sudo port install kubectl
   ```

1. Проверьте версию установленного клиента:

   ```bash
   kubectl version --client
   ```

## Проверка конфигурации kubectl {#verify-kubectl-configuration}

{{< include "included/verify-kubectl.md" >}}

## Дополнительная настройка и плагины kubectl {#optional-kubectl-configurations-and-plugins}

### Автодополнение команд {#enable-shell-autocompletion}

kubectl поддерживает автодополнение в Bash, Zsh, Fish и PowerShell. С ним вам
не придётся вводить команды и параметры целиком.

Ниже описано, как включить автодополнение в Bash, Fish и Zsh.

{{< tabs name="kubectl_autocompletion" >}}
{{< tab name="Bash" include="included/optional-kubectl-configs-bash-mac.md" />}}
{{< tab name="Fish" include="included/optional-kubectl-configs-fish.md" />}}
{{< tab name="Zsh" include="included/optional-kubectl-configs-zsh.md" />}}
{{< /tabs >}}

### Настройка kuberc {#configure-kuberc}

Подробнее см. в разделе [kuberc](/docs/reference/kubectl/kuberc/).

### Установка плагина `kubectl convert` {#install-kubectl-convert-plugin}

{{< include "included/kubectl-convert-overview.md" >}}

1. Скачайте последнюю версию командой для вашего процессора:

   {{< tabs name="download_convert_binary_macos" >}}
   {{< tab name="Intel" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl-convert"
   {{< /tab >}}
   {{< tab name="Apple Silicon" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl-convert"
   {{< /tab >}}
   {{< /tabs >}}

1. Проверьте контрольную сумму исполняемого файла. Этот шаг необязателен.

   Скачайте файл с контрольной суммой kubectl-convert:

   {{< tabs name="download_convert_checksum_macos" >}}
   {{< tab name="Intel" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl-convert.sha256"
   {{< /tab >}}
   {{< tab name="Apple Silicon" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl-convert.sha256"
   {{< /tab >}}
   {{< /tabs >}}

   Сверьте контрольную сумму скачанного файла kubectl-convert со значением в этом файле:

   ```bash
   echo "$(cat kubectl-convert.sha256)  kubectl-convert" | shasum -a 256 --check
   ```

   Если суммы совпадают, вы увидите:

   ```console
   kubectl-convert: OK
   ```

   Если суммы различаются, `shasum` завершится с ненулевым кодом и выведет примерно следующее:

   ```console
   kubectl-convert: FAILED
   shasum: WARNING: 1 computed checksum did NOT match
   ```

   {{< note >}}
   Скачивайте исполняемый файл и контрольную сумму для одной и той же версии kubectl-convert.
   {{< /note >}}

1. Сделайте файл kubectl-convert исполняемым:

   ```bash
   chmod +x ./kubectl-convert
   ```

1. Переместите исполняемый файл kubectl-convert в каталог из переменной окружения `PATH`:

   ```bash
   sudo mv ./kubectl-convert /usr/local/bin/kubectl-convert
   sudo chown root: /usr/local/bin/kubectl-convert
   ```

   {{< note >}}
   Убедитесь, что `/usr/local/bin` входит в `PATH`.
   {{< /note >}}

1. Проверьте, что плагин установлен:

   ```shell
   kubectl convert --help
   ```

   Если команда вывела справку, плагин установлен и доступен.

1. Если вы скачали файл с контрольной суммой, удалите его после установки:

   ```bash
   rm kubectl-convert.sha256
   ```

### Удаление kubectl в macOS {#uninstall-kubectl-on-macos}

Выберите способ удаления в зависимости от того, как вы установили kubectl.

### Удаление kubectl, установленного вручную {#uninstall-kubectl-using-the-command-line}

1. Найдите исполняемый файл kubectl:

    ```bash
    which kubectl
    ```

1. Удалите файл:

    ```bash
    sudo rm <path>
    ```

   Вместо `<path>` подставьте путь, который показала предыдущая команда.
   Например, `sudo rm /usr/local/bin/kubectl`.

### Удаление kubectl через Homebrew {#uninstall-kubectl-using-homebrew}

Если вы установили kubectl через Homebrew, выполните:

```bash
brew remove kubectl
```

## {{% heading "whatsnext" %}}

{{< include "included/kubectl-whats-next.md" >}}
