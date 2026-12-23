---
title: "Автодополнение kubectl в Bash на Linux"
description: "Как настроить автодополнение команд kubectl в Bash на Linux."
headless: true
_build:
  list: never
  render: never
  publishResources: false
---

### Как устроено автодополнение {#introduction}

Команда `kubectl completion bash` генерирует скрипт автодополнения для Bash.
Загрузите скрипт в текущую оболочку, чтобы включить автодополнение kubectl.

Скрипту нужен пакет [**bash-completion**](https://github.com/scop/bash-completion).
Чтобы проверить, доступен ли он в вашей оболочке, выполните `type _init_completion`.

### Установка bash-completion {#install-bash-completion}

Пакет bash-completion есть во многих [пакетных менеджерах](https://github.com/scop/bash-completion#installation).
Например, его можно установить с помощью `apt-get install bash-completion` или `dnf install bash-completion`.

После установки появится основной скрипт `/usr/share/bash-completion/bash_completion`.
В зависимости от пакетного менеджера его может потребоваться загрузить вручную из файла `~/.bashrc`.

Откройте новый сеанс Bash и выполните `type _init_completion`. Если команда завершится с ошибкой,
добавьте следующую строку в `~/.bashrc`:

```bash
source /usr/share/bash-completion/bash_completion
```

Перезапустите оболочку и снова выполните `type _init_completion`, чтобы убедиться, что bash-completion загружается.

### Включение автодополнения kubectl {#enable-kubectl-autocompletion}

#### Bash

Чтобы автодополнение работало во всех сеансах Bash, настройте загрузку скрипта
для текущего пользователя или для всей системы:

{{< tabs name="kubectl_bash_autocompletion" >}}
{{< tab name="Для пользователя" codelang="bash" >}}
echo 'source <(kubectl completion bash)' >>~/.bashrc
{{< /tab >}}
{{< tab name="Для всей системы" codelang="bash" >}}
kubectl completion bash | sudo tee /etc/bash_completion.d/kubectl > /dev/null
sudo chmod a+r /etc/bash_completion.d/kubectl
{{< /tab >}}
{{< /tabs >}}

Если вы используете псевдоним для kubectl, настройте автодополнение и для него:

```bash
echo 'alias k=kubectl' >>~/.bashrc
echo 'complete -o default -F __start_kubectl k' >>~/.bashrc
```

{{< note >}}
bash-completion загружает все скрипты автодополнения из каталога `/etc/bash_completion.d`.
{{< /note >}}

Оба способа включают автодополнение в новых сеансах Bash.
Чтобы применить изменения в текущем сеансе, загрузите файл `~/.bashrc`:

```bash
source ~/.bashrc
```
