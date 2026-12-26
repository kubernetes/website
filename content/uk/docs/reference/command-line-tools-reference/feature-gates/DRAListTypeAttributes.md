---
title: DRAListTypeAttributes
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: alpha
    defaultValue: false
    fromVersion: "1.36"
    toVersion: "1.37"
  - stage: beta
    defaultValue: true
    fromVersion: "1.38"
---
Дозволяє використовувати поля атрибутів типу список (`bools`, `ints`, `strings`, `versions`) для пристроїв у `ResourceSlice`, що дозволяє пристрою оголошувати кілька значень для одного атрибуту.

Коли увімкнено, `matchAttribute` використовує семантику перетину множин (множини значень атрибутів для всіх вибраних пристроїв повинні мати непорожній перетин), а `distinctAttribute` використовує семантику попарної роздільності (множини не повинні мати спільних значень). Скаляри залишаються сумісними з попередніми версіями, розглядаються як одноелементні множини.

Також додає допоміжну функцію `includes()` до виразів селектора пристроїв CEL, яка працює як зі скалярами, так і з атрибутами типу список.

Для отримання додаткової інформації див. [Атрибути типу список](/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#list-type-attributes) у документації з динамічного розподілу ресурсів.
