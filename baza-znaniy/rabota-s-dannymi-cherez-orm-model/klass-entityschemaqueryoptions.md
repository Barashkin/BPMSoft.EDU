---
title: "Класс EntitySchemaQueryOptions"
description: "Конфигурация EntitySchemaQuery: постраничный вывод, иерархические запросы, смещение строк."
keywords: [EntitySchemaQueryOptions, постраничный вывод, PageableDirection, RowsOffset]
related_classes: [EntitySchemaQuery, EntitySchemaQueryOptions]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Работа с данными через ORM"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-dannymi-cherez-orm-model/klass-entityschemaqueryoptions/?version=1.9"
---

# Класс EntitySchemaQueryOptions

> **Назначение:** настройка опций запроса `EntitySchemaQuery` — постраничный вывод (First/Next/Prior), количество строк на страницу, иерархические запросы и смещение (OFFSET). Пространство имён: `BPMSoft.Core.Entities`.

## Конструкторы

| Конструктор | Описание |
|-------------|----------|
| `EntitySchemaQueryOptions()` | Значение по умолчанию `PageableRowCount = 14` |

## Свойства

| Свойство | Тип | Описание |
|----------|-----|----------|
| `PageableRowCount` | `int` | Количество записей на страницу (по умолчанию `14`) |
| `PageableDirection` | `PageableSelectDirection` | Направление навигации: `First`, `Current`, `Next`, `Prior` |
| `PageableConditionValues` | `Dictionary<string, object>` | Значения условий для определения позиции текущей страницы |
| `RowsOffset` | `int` | Пропуск N записей (по умолчанию `-1` — не используется) |
| `HierarchicalMaxDepth` | `int` | Максимальная глубина рекурсии иерархического запроса |
| `HierarchicalColumnName` | `string` | Имя колонки для построения иерархии |
| `HierarchicalColumnValue` | `Guid` | Начальный идентификатор иерархического запроса |

## Минимальный рабочий пример

```csharp
// Контекст: выборка первой страницы контактов (10 записей).
// Предусловия: UserConnection, схема Contact.

var esq = new EntitySchemaQuery(UserConnection.EntitySchemaManager, "Contact");
esq.AddColumn("Name");

var options = new EntitySchemaQueryOptions {
    PageableDirection = PageableSelectDirection.First,
    PageableRowCount = 10,
    PageableConditionValues = new Dictionary<string, object>()
};

var contacts = esq.GetEntityCollection(UserConnection, options);
// Результат: EntityCollection с не более чем 10 записями.
```

## Связанные темы

- [Доступ к данным через ORM](./dostup-k-dannym-cherez-orm.md) — построение ESQ и кэш.
- [Примеры EntitySchemaQuery](./poluchit-dannye-iz-bazy-dannykh-s-uchetom-prav-polzovatelya.md) — постраничный вывод.
- [Класс EntitySchemaQuery](./klass-entityschemaquery-dannye.md) — метод GetEntityCollection(..., options).
