---
title: "Понятие модуля"
description: "Модуль как инкапсулированный блок кода, AMD и RequireJS в клиентской части BPMSoft."
keywords: [модуль, AMD, RequireJS, асинхронная загрузка]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Модули"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/moduli/ponyatiya-modulya/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Модули***

[↑ К оглавлению](../../INDEX.md)

# Понятие модуля

> **Назначение:** введение в концепцию модуля как изолированного блока кода для загрузки и выполнения по требованию и обоснование использования AMD/RequireJS в BPMSoft.

Модуль — фрагмент кода, выделенный в отдельный инкапсулированный блок, загружаемый и выполняемый при необходимости.

## Асинхронное определение модуля (AMD)

Клиентская часть BPMSoft использует **AMD** ([Asynchronous Module Definition](https://en.wikipedia.org/wiki/Asynchronous_module_definition)) для асинхронной загрузки модулей и зависимостей через загрузчик [RequireJS](https://requirejs.org/), что обеспечивает загрузку только нужных в данный момент блоков функциональности.

## Модульный подход к разработке

В BPMSoft модули реализуют паттерн «Модуль» в JavaScript: объекты с приватными и публичными свойствами и методами, защита кода от случайных изменений и доступность публичного API. Подробнее: [JavaScript-паттерн «Модуль»](https://www.adequatelygood.com/JavaScript-Module-Pattern-In-Depth.html).

Без RequireJS не рекомендуется из-за:

- сложности объявления и использования зависимостей;
- необходимости контролировать порядок загрузки;
- невозможности обращения к элементам управления страницы для пользовательской логики.

В архитектуре BPMSoft это приводит к отсутствию динамической загрузки, усложнению загрузки модулей и трудностям при большом количестве модулей и зависимостей.

## Преимущества загрузчика RequireJS

- Декларирование модулей через **define()** с функцией-фабрикой без немедленной загрузки.
- Зависимости передаются массивом строк в define().
- Асинхронная загрузка зависимостей без контроля порядка объявления.

Результат обработки define() — итоговое значение модуля со всеми зависимостями. Подробнее: [Функция define()](./funktsiya-define.md).

## Связанные темы

- [Asynchronous Module Definition (AMD)](https://en.wikipedia.org/wiki/Asynchronous_module_definition)
- [Документация RequireJS](https://requirejs.org/)
- [JavaScript-паттерн «Модуль»](https://www.adequatelygood.com/JavaScript-Module-Pattern-In-Depth.html)
- [Функция define()](./funktsiya-define.md)
