---
title: AuthorizePodWebsocketUpgradeCreatePermission
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: beta
    defaultValue: true
    fromVersion: "1.35"
    toVersion: "1.37"
  - stage: stable
    locked: true
    defaultValue: true
    fromVersion: "1.38"
---
Коли функціональна можливість `AuthorizePodWebsocketUpgradeCreatePermission` має значення `true`, клієнти повинні мати дозвіл на **створення** (**create**) субресурсів Podʼів, навіть якщо їх створення ініціюється за допомогою WebSocket.

Запит на оновлення зʼєднання відбувається для кожного з наступних субресурсів: `pods/exec`, `pods/attach` та `pods/portforward`. Ця функція усуває прогалину в безпеці, спричинену переходом на новий протокол: тоді як запити SPDY використовують HTTP `POST` (що природно узгоджується з дозволом **create** RBAC), протокол WebSocket вимагає запиту HTTP `GET` для встановлення зʼєднання. Щоб виправити цей недолік, тепер застосовується синтетична перевірка RBAC, щоб гарантувати, що оновлення WebSocket суворо дотримуються дозволу **create**, що відповідає чинній моделі безпеки SPDY.
