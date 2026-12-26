---
title: DRAFractionalCapacityRange
content_type: feature_gate
build:
  list: never
  render: false

stages:
  - stage: beta
    defaultValue: true
    fromVersion: "1.37"
    toVersion: "1.37"
  - stage: stable
    defaultValue: true
    fromVersion: "1.38"
---
Вмикає дробові значення в міліодиницях (наприклад, `100m`) у допустимому діапазоні та типовому значенні політики запиту споживної ємності пристрою. Це розширює функціональну можливість [DRAConsumableCapacity](/docs/reference/command-line-tools-reference/feature-gates/#DRAConsumableCapacity), яку також потрібно ввімкнути.

У версії 1.37 ця функціональна можливість типово увімкнена, якщо мінімальна версія сумісності є 1.37 або новішою.

Докладніше див. [Діапазон дробової ємності](/docs/concepts/resource-management/dynamic-resource-allocation/capacity-sharing/#fractional-capacity-range).
