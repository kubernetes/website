---
title: Встановлення та налаштування kubectl у macOS
content_type: task
weight: 10
---

## {{% heading "prerequisites" %}} {#before-you-begin}

Вам потрібно використовувати версію kubectl, яка має мінорну версію, що відрізняється не більше ніж на одиницю від мінорної версії вашого кластера. Наприклад, клієнт v{{< skew currentVersion >}} може співпрацювати з панелями управління v{{< skew currentVersionAddMinor -1 >}}, v{{< skew currentVersionAddMinor 0 >}} та v{{< skew currentVersionAddMinor 1 >}}. Використання останньої сумісної версії kubectl допомагає уникнути непередбачуваних проблем.

## Встановлення kubectl у macOS {#install-kubectl-on-macos}

Існують наступні методи встановлення kubectl у macOS:

- [Встановлення kubectl у macOS](#install-kubectl-on-macos)
  - [Встановлення бінарного файлу kubectl за допомогою curl у macOS](#install-kubectl-binary-with-curl-on-macos)
  - [Встановлення за допомогою Homebrew у macOS](#install-with-homebrew-on-macos)
  - [Встановлення за допомогою Macports у macOS](#install-with-macports-on-macos)
- [Перевірка конфігурації kubectl](#verify-kubectl-configuration)
- [Необовʼязкові налаштування та втулки kubectl](#optional-kubectl-configurations-and-plugins)
  - [Увімкнення автодоповнення оболонки](#enable-shell-autocompletion)
  - [Встановлення втулка `kubectl convert`](#install-kubectl-convert-plugin)

### Встановлення бінарного файлу kubectl за допомогою curl у macOS {#install-kubectl-binary-with-curl-on-macos}

1. Завантажте останній випуск:

   {{< tabs name="download_binary_macos" >}}
   {{< tab name="Intel" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl"
   {{< /tab >}}
   {{< tab name="Apple Silicon" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl"
   {{< /tab >}}
   {{< /tabs >}}

   {{< note >}}
   Щоб завантажити певну версію, замініть частину `$(curl -L -s https://dl.k8s.io/release/stable.txt)` команди на конкретну версію.

   Наприклад, щоб завантажити версію {{< skew currentPatchVersion >}} на Intel macOS, введіть:

   ```bash
   curl -LO "https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/darwin/amd64/kubectl"
   ```

   А для macOS на Apple Silicon, введіть:

   ```bash
   curl -LO "https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/darwin/arm64/kubectl"
   ```

   {{< /note >}}

1. Перевірте бінарний файл (необовʼязково)

   Завантажте файл контрольної суми для kubectl:

   {{< tabs name="download_checksum_macos" >}}
   {{< tab name="Intel" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl.sha256"
   {{< /tab >}}
   {{< tab name="Apple Silicon" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl.sha256"
   {{< /tab >}}
   {{< /tabs >}}

   Перевірте бінарний файл kubectl за допомогою файлу контрольної суми:

   ```bash
   echo "$(cat kubectl.sha256)  kubectl" | shasum -a 256 --check
   ```

   Якщо перевірка пройшла успішно, вивід буде таким:

   ```console
   kubectl: OK
   ```

   Якщо перевірка не вдалася, `shasum` виходить з ненульовим статусом і виводить подібне повідомлення:

   ```console
   kubectl: FAILED
   shasum: WARNING: 1 computed checksum did NOT match
   ```

   {{< note >}}
   Завантажте ту саму версію бінарного файлу та файлу контрольної суми.
   {{< /note >}}

1. Зробіть бінарний файл kubectl виконуваним.

   ```bash
   chmod +x ./kubectl
   ```

1. Перемістіть бінарний файл kubectl до теки, що входить до `PATH` вашої системи.

   ```bash
   sudo mv ./kubectl /usr/local/bin/kubectl
   sudo chown root: /usr/local/bin/kubectl
   ```

   {{< note >}}
   Переконайтеся, що `/usr/local/bin` є у вашій змінній середовища PATH.
   {{< /note >}}

1. Перевірте, що встановлена версія kubectl актуальна:

   ```bash
   kubectl version --client
   ```

   Або використовуйте це для детального перегляду версії:

   ```cmd
   kubectl version --client --output=yaml
   ```

1. Після встановлення та перевірки kubectl видаліть файл контрольної суми:

   ```bash
   rm kubectl.sha256
   ```

### Встановлення за допомогою Homebrew у macOS {#install-with-homebrew-on-macos}

Якщо ви користуєтеся macOS і пакетним менеджером [Homebrew](https://brew.sh/), ви можете встановити kubectl за допомогою Homebrew.

1. Виконайте команду встановлення:

   ```bash
   brew install kubectl
   ```

   або

   ```bash
   brew install kubernetes-cli
   ```

1. Перевірте, що встановлена версія актуальна:

   ```bash
   kubectl version --client
   ```

### Встановлення за допомогою Macports у macOS {#install-with-macports-on-macos}

Якщо ви користуєтеся macOS і пакетним менеджером [Macports](https://macports.org/), ви можете встановити kubectl за допомогою Macports.

1. Виконайте команду встановлення:

   ```bash
   sudo port selfupdate
   sudo port install kubectl
   ```

1. Перевірте, що встановлена версія актуальна:

   ```bash
   kubectl version --client
   ```

## Перевірка конфігурації kubectl {#verify-kubectl-configuration}

{{< include "included/verify-kubectl.md" >}}

## Необовʼязкові налаштування та втулки kubectl {#optional-kubectl-configurations-and-plugins}

### Увімкнення автодоповнення оболонки {#enable-shell-autocompletion}

kubectl надає підтримку автодоповнення для оболонок Bash, Zsh, Fish та PowerShell, що може значно зекономити ваш час при введенні команд.

Нижче подані процедури для налаштування автодоповнення для оболонок Bash, Fish та Zsh.

{{< tabs name="kubectl_autocompletion" >}}
{{< tab name="Bash" include="included/optional-kubectl-configs-bash-mac.md" />}}
{{< tab name="Fish" include="included/optional-kubectl-configs-fish.md" />}}
{{< tab name="Zsh" include="included/optional-kubectl-configs-zsh.md" />}}
{{< /tabs >}}

### Налаштування kuberc {#configure-kuberc}

Дивіться [kuberc](/docs/reference/kubectl/kuberc) для отримання докладної інформації.

Покрокові інструкції дивіться в розділі [Налаштування kubectl за допомогою файлу kuberc](/docs/tasks/extend-kubectl/configure-kuberc/).

### Встановлення втулка `kubectl convert` {#install-kubectl-convert-plugin}

{{< include "included/kubectl-convert-overview.md" >}}

1. Завантажте останній випуск за допомогою команди:

   {{< tabs name="download_convert_binary_macos" >}}
   {{< tab name="Intel" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl-convert"
   {{< /tab >}}
   {{< tab name="Apple Silicon" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl-convert"
   {{< /tab >}}
   {{< /tabs >}}

1. Перевірте бінарний файл (необовʼязково)

   Завантажте файл контрольної суми для kubectl-convert:

   {{< tabs name="download_convert_checksum_macos" >}}
   {{< tab name="Intel" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl-convert.sha256"
   {{< /tab >}}
   {{< tab name="Apple Silicon" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl-convert.sha256"
   {{< /tab >}}
   {{< /tabs >}}

   Перевірте бінарний файл kubectl-convert за допомогою файлу контрольної суми:

   ```bash
   echo "$(cat kubectl-convert.sha256)  kubectl-convert" | shasum -a 256 --check
   ```

   Якщо перевірка пройшла успішно, вивід буде таким:

   ```console
   kubectl-convert: OK
   ```

   Якщо перевірка не вдалася, `shasum` виходить з ненульовим статусом і виводить подібне повідомлення:

   ```console
   kubectl-convert: FAILED
   shasum: WARNING: 1 computed checksum did NOT match
   ```

   {{< note >}}
   Завантажте ту саму версію бінарного файлу та файлу контрольної суми.
   {{< /note >}}

1. Зробіть бінарний файл kubectl-convert виконуваним.

   ```bash
   chmod +x ./kubectl-convert
   ```

1. Перемістіть бінарний файл kubectl-convert до теки, що входить до `PATH` вашої системи.

   ```bash
   sudo mv ./kubectl-convert /usr/local/bin/kubectl-convert
   sudo chown root: /usr/local/bin/kubectl-convert
   ```

   {{< note >}}
   Переконайтеся, що `/usr/local/bin` є у вашій змінній середовища PATH.
   {{< /note >}}

1. Перевірте, що втулок успішно встановлено

   ```shell
   kubectl convert --help
   ```

   Якщо ви не бачите жодних помилок, втулок було встановлено успішно.

1. Після встановлення втулка вилучіть файли встановлення:

   ```bash
   rm kubectl-convert kubectl-convert.sha256
   ```

### Видалення kubectl у macOS {#uninstall-kubectl-on-macos}

Залежно від того, як ви встановили `kubectl`, використовуйте один з наступних методів.

### Видалення kubectl за допомогою командного рядка {#uninstall-kubectl-using-the-command-line}

1. Знайдіть бінарний файл `kubectl` у вашій системі:

   ```bash
   which kubectl
   ```

1. Видаліть бінарний файл `kubectl`:

   ```bash
   sudo rm <path>
   ```

   Замініть `<path>` на шлях до бінарного файлу `kubectl` з попереднього кроку. Наприклад, `sudo rm /usr/local/bin/kubectl`.

### Видалення kubectl за допомогою Homebrew {#uninstall-kubectl-using-homebrew}

Якщо ви встановили `kubectl` за допомогою Homebrew, виконайте наступну команду:

```bash
brew remove kubectl
```

## {{% heading "whatsnext" %}} {#what-s-next}

{{< include "included/kubectl-whats-next.md" >}}
