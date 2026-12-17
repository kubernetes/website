---
title: Установка и настройка kubectl в Windows
content_type: task
weight: 10
---

## {{% heading "prerequisites" %}}

Минорный номер версии kubectl должен отличаться от номера версии кластера не более чем на единицу.
Например, клиент v{{< skew currentVersion >}} может работать с управляющим слоем
версий v{{< skew currentVersionAddMinor -1 >}}, v{{< skew currentVersionAddMinor 0 >}}
и v{{< skew currentVersionAddMinor 1 >}}.
Устанавливайте последнюю совместимую версию kubectl, чтобы избежать непредвиденных проблем.

## Установка kubectl в Windows {#install-kubectl-on-windows}

Выберите способ установки:

- [Скачать исполняемый файл kubectl напрямую или с помощью curl](#install-kubectl-binary-on-windows-via-direct-download-or-curl)
- [Установить kubectl через Chocolatey, Scoop или winget](#install-nonstandard-package-tools)

### Загрузка исполняемого файла kubectl напрямую или с помощью curl {#install-kubectl-binary-on-windows-via-direct-download-or-curl}

1. Скачайте исполняемый файл одним из двух способов:

   - **Напрямую.** На [странице загрузок Kubernetes](/releases/download/#бинарные-файлы)
     выберите Windows и нужную архитектуру, например amd64 или arm64.
     Скачайте kubectl для последнего патч-релиза версии {{< skew currentVersion >}}.

   - **С помощью curl.** Если у вас установлен curl, выполните следующую команду в PowerShell.
     В примере используется amd64:

     ```powershell
     curl.exe -LO "https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/windows/amd64/kubectl.exe"
     ```

   Для Windows на ARM64 замените `amd64` на `arm64` в командах загрузки
   исполняемого файла и его контрольной суммы.

   {{< note >}}
   Номер последней стабильной версии можно получить из файла
   [stable.txt](https://dl.k8s.io/release/stable.txt), например при загрузке из скрипта.
   {{< /note >}}

1. Проверьте контрольную сумму исполняемого файла. Этот шаг необязателен.

   Скачайте файл с контрольной суммой для той же версии и архитектуры, что и у скачанного `kubectl.exe`:

   ```powershell
   curl.exe -LO "https://dl.k8s.io/v{{< skew currentPatchVersion >}}/bin/windows/amd64/kubectl.exe.sha256"
   ```

   Сравните контрольные суммы одним из способов:

   - В командной строке Windows (`cmd.exe`) сравните вывод `CertUtil` со значением в скачанном файле:

     ```cmd
     CertUtil -hashfile kubectl.exe SHA256
     type kubectl.exe.sha256
     ```

   - В PowerShell используйте оператор `-eq`. Результат `True` означает, что суммы совпадают,
     а `False` — что они различаются:

     ```powershell
      $(Get-FileHash -Algorithm SHA256 .\kubectl.exe).Hash -eq $(Get-Content .\kubectl.exe.sha256)
     ```

1. Добавьте каталог с `kubectl.exe` в начало или конец переменной окружения `PATH`.

1. Убедитесь, что версия kubectl совпадает с той, которую вы скачали:

   ```cmd
   kubectl version --client
   ```

   Чтобы получить подробные сведения о версии, выполните:

   ```cmd
   kubectl version --client --output=yaml
   ```

{{< note >}}
[Docker Desktop для Windows](https://docs.docker.com/desktop/use-desktop/kubernetes/)
добавляет свою версию kubectl в `PATH`. Чтобы Windows запускала скачанную вами версию,
поместите её каталог в `PATH` перед каталогом Docker Desktop или удалите копию kubectl,
установленную Docker Desktop.
{{< /note >}}

### Установка через Chocolatey, Scoop или winget {#install-nonstandard-package-tools}

1. Установите kubectl через [Chocolatey](https://chocolatey.org),
   [Scoop](https://scoop.sh) или [winget](https://learn.microsoft.com/ru-ru/windows/package-manager/winget/).

   {{< tabs name="kubectl_win_install" >}}
   {{% tab name="choco" %}}
   ```powershell
   choco install kubernetes-cli
   ```
   {{% /tab %}}
   {{% tab name="scoop" %}}
   ```powershell
   scoop install kubectl
   ```
   {{% /tab %}}
   {{% tab name="winget" %}}
   ```powershell
   winget install -e --id Kubernetes.kubectl
   ```
   {{% /tab %}}
   {{< /tabs >}}

1. Проверьте версию установленного клиента:

   ```powershell
   kubectl version --client
   ```

1. Перейдите в домашний каталог:

   ```powershell
   # В cmd.exe выполните команду cd %USERPROFILE%
   cd ~
   ```

1. Если каталога `.kube` ещё нет, создайте его:

   ```powershell
   mkdir .kube
   ```

1. Перейдите в каталог `.kube`:

   ```powershell
   cd .kube
   ```

1. Для подключения к удалённому кластеру поместите полученный от его администратора
   файл kubeconfig в этот каталог под именем `config`. Если вы настраиваете подключение
   вручную и файла ещё нет, создайте его:

   ```powershell
   New-Item config -type file
   ```

{{< note >}}
Файл `config` можно отредактировать в текстовом редакторе, например в Блокноте.
Подробнее см. в [руководстве по настройке доступа к кластерам](/docs/tasks/access-application-cluster/configure-access-multiple-clusters/).
{{< /note >}}

## Проверка конфигурации kubectl {#verify-kubectl-configuration}

{{< include "included/verify-kubectl.md" >}}

## Дополнительная настройка и плагины kubectl {#optional-kubectl-configurations-and-plugins}

### Автодополнение команд {#enable-shell-autocompletion}

kubectl поддерживает автодополнение в Bash, Zsh, Fish и PowerShell. С ним вам
не придётся вводить команды и параметры целиком.

Ниже описано, как включить автодополнение в PowerShell.

{{< include "included/optional-kubectl-configs-pwsh.md" >}}

### Настройка kuberc {#configure-kuberc}

Подробнее см. в разделе [kuberc](/docs/reference/kubectl/kuberc/).

### Установка плагина `kubectl convert` {#install-kubectl-convert-plugin}

{{< include "included/kubectl-convert-overview.md" >}}

1. Скачайте последнюю версию плагина. В примере используется amd64:

   ```powershell
   curl.exe -LO "https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/windows/amd64/kubectl-convert.exe"
   ```

1. Проверьте контрольную сумму исполняемого файла. Этот шаг необязателен.

   Скачайте файл с контрольной суммой для той же версии и архитектуры:

   ```powershell
   curl.exe -LO "https://dl.k8s.io/v{{< skew currentPatchVersion >}}/bin/windows/amd64/kubectl-convert.exe.sha256"
   ```

   Сравните контрольные суммы одним из способов:

   - В командной строке Windows (`cmd.exe`) сравните вывод `CertUtil` со значением в скачанном файле:

     ```cmd
     CertUtil -hashfile kubectl-convert.exe SHA256
     type kubectl-convert.exe.sha256
     ```

   - В PowerShell используйте оператор `-eq`. Результат `True` означает, что суммы совпадают,
     а `False` — что они различаются:

     ```powershell
     $($(CertUtil -hashfile .\kubectl-convert.exe SHA256)[1] -replace " ", "") -eq $(type .\kubectl-convert.exe.sha256)
     ```

1. Добавьте каталог с `kubectl-convert.exe` в начало или конец переменной окружения `PATH`.

1. Проверьте, что плагин установлен:

   ```shell
   kubectl convert --help
   ```

   Если команда вывела справку, плагин установлен и доступен.

1. Если вы скачали файл с контрольной суммой, удалите его после установки.
   Исполняемый файл нужен для запуска плагина:

   ```powershell
   Remove-Item kubectl-convert.exe.sha256
   ```

## {{% heading "whatsnext" %}}

{{< include "included/kubectl-whats-next.md" >}}
