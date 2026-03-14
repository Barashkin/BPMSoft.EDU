---
title: "Операции с данными (back-end)"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/operatsii-s-dannymi-back-end/"
indexed_for_agents: true
section: "Операции с данными (back-end)"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Операции с данными (back-end)

Серверная работа с данными в BPMSoft реализуется двумя API.

## ORM-модель (`BPMSoft.Core.Entities`)

- **Entity** — CRUD над одной записью схемы объекта. Методы `FetchFromDB`, `Save`, `Delete` выполняются с проверкой прав и срабатыванием событийных обработчиков (Before/After). Подходит для бизнес-логики, где важна целостность прав и событий.
- **EntitySchemaQuery (ESQ)** — построитель выборок: колонки, фильтры, сортировка, агрегация (`EntitySchemaQueryFunction`), постраничность (`EntitySchemaQueryOptions`). Автоматически учитывает права текущего пользователя и поддерживает кэширование результатов.

Справочник API: [Работа с данными через ORM-модель](rabota-s-dannymi-cherez-orm-model.md).

## Прямой доступ к БД

Классы `Select`, `Insert`, `Update`, `Delete` формируют SQL без проверки прав и без событийной модели. Применяются для массовых операций, миграций, служебных скриптов и отчётных выборок, где overhead ORM нежелателен.

Справочник API: [Прямой доступ к базе данных](pryamoy-dostup-k-baze-dannykh.md).

## Дополнительные механизмы

- [Автоматическая привязка данных](operatsii-s-dannymi-back-end/avtomaticheskaya-privyazka-dannykh.md) — цепочка Service → Obtainer → Controller → Manufacturer для объектов со сложной моделью.
- [Копирование иерархических данных](operatsii-s-dannymi-back-end/kopirovanie-ierarkhicheskikh-dannykh.md) — дублирование древовидных структур с сохранением ссылочной целостности.
- [Сопоставление данных](operatsii-s-dannymi-back-end/sopostavlenie-dannykh.md) — матчинг записей из разных источников.
