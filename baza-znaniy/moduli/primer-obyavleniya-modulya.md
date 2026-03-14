---
title: "Пример объявления модуля"
description: "Минимальный пример объявления AMD-модуля без зависимостей с возвратом объекта."
keywords: [модуль, define, AMD, пример]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Модули"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/moduli/primer-obyavleniya-modulya/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Модули***

[↑ К оглавлению](../../INDEX.md)

# Пример объявления модуля

> **Назначение:** показать минимальную структуру объявления модуля через define(): имя, пустой массив зависимостей и возврат объекта с методами.

## Минимальный рабочий пример

```javascript
// Контекст: модуль SumModule — суммирование двух чисел.
// Предусловия: зависимостей нет; второй аргумент define — пустой массив.

define("SumModule", [], function () {
    var calculate = function (a, b) { return a + b; };
    return {
        summ: calculate
    };
});

// Результат: модуль доступен по имени "SumModule", свойство summ — функция суммы двух аргументов.
```

## Связанные темы

- [Понятие модуля](./ponyatiya-modulya.md)
- [Функция define()](./funktsiya-define.md)
