---
title: "Автодополнение kubectl в Bash на macOS"
description: "Как настроить автодополнение команд kubectl в Bash на macOS."
headless: true
_build:
  list: never
  render: never
  publishResources: false
---

### Как устроено автодополнение {#introduction}

Команда `kubectl completion bash` генерирует скрипт автодополнения для Bash.
Загрузите скрипт в текущую оболочку, чтобы включить автодополнение kubectl.
Для работы скрипта нужен пакет [bash-completion](https://github.com/scop/bash-completion).

{{< warning >}}
Встроенная в macOS версия Bash 3.2 работает с bash-completion v1.
Для автодополнения kubectl понадобится bash-completion v2. Текущая версия пакета
[bash-completion@2](https://formulae.brew.sh/formula/bash-completion@2) в Homebrew рассчитана на Bash 4.2 и новее.
{{< /warning >}}

### Обновление Bash {#upgrade-bash}

Проверьте версию Bash:

```bash
echo $BASH_VERSION
```

Если нужна более новая версия, установите её через Homebrew:

```bash
brew install bash
```

Откройте новый сеанс Bash и проверьте версию и путь к оболочке:

```bash
echo $BASH_VERSION $SHELL
```

Путь к Bash, установленному через Homebrew, зависит от
[каталога установки Homebrew](https://docs.brew.sh/Installation).
Исполняемый файл находится по пути `$(brew --prefix)/bin/bash`.

### Установка bash-completion {#install-bash-completion}

Выполните `type _init_completion`, чтобы проверить, загружается ли bash-completion v2.
Если команда завершится с ошибкой, установите пакет через Homebrew:

```bash
brew install bash-completion@2
```

Добавьте следующую строку в файл `~/.bash_profile`:

```bash
brew_etc="$(brew --prefix)/etc" && [[ -r "${brew_etc}/profile.d/bash_completion.sh" ]] && . "${brew_etc}/profile.d/bash_completion.sh"
```

Откройте новый сеанс Bash и снова выполните `type _init_completion`, чтобы убедиться, что скрипт загружается.

### Включение автодополнения kubectl {#enable-kubectl-autocompletion}

Чтобы включить автодополнение во всех сеансах Bash, выберите подходящий способ:

- Добавьте загрузку скрипта в `~/.bash_profile`:

    ```bash
    echo 'source <(kubectl completion bash)' >>~/.bash_profile
    ```

- Сохраните скрипт в каталоге `etc/bash_completion.d` внутри каталога установки Homebrew:

    ```bash
    kubectl completion bash >"$(brew --prefix)/etc/bash_completion.d/kubectl"
    ```

- Если вы используете псевдоним для kubectl, настройте автодополнение и для него:

    ```bash
    echo 'alias k=kubectl' >>~/.bash_profile
    echo 'complete -o default -F __start_kubectl k' >>~/.bash_profile
    ```

- Если вы [установили kubectl через Homebrew](/docs/tasks/tools/install-kubectl-macos/#install-with-homebrew-on-macos),
  Homebrew уже поставляет скрипт автодополнения. После настройки bash-completion откройте новый сеанс Bash.

   {{< note >}}
   Пакет bash-completion v2, установленный через Homebrew, загружает скрипты
   из каталога, заданного в `BASH_COMPLETION_COMPAT_DIR`.
   {{< /note >}}

Перезапустите оболочку, чтобы применить изменения.
