---
title: "Добавление данных в базу данных"
description: "Прямая вставка записей классом BPMSoft.Core.DB.Insert: сравнение с Entity.Save(), примеры, множественная вставка."
keywords: [Insert, добавление данных, прямой доступ, BPMSoft.Core.DB]
related_classes: [Insert, Select]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Добавление данных"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/dobavlenie-dannykh/dobavit-dannye-v-bazu-dannykh/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Добавление данных***

[↑ К оглавлению](../../INDEX.md)

# Добавление данных в базу данных

> **Назначение:** класс `Insert` (`BPMSoft.Core.DB`) генерирует и выполняет SQL `INSERT` напрямую, минуя ORM — без проверки прав и без событий Entity. Применяется для массовых вставок, миграций и seed-данных.

## Insert vs Entity.Save()

| Критерий | `Insert` (BPMSoft.Core.DB) | `Entity.Save()` (ORM) |
|----------|---------------------------|----------------------|
| Уровень абстракции | SQL-запрос напрямую | ORM через EntitySchema |
| Права доступа | **Не проверяются и не назначаются** | Учитываются (AdminUnitInRole) |
| События Entity | **Не срабатывают** (Inserting, Inserted, Saving, Saved) | Срабатывают |
| Значения по умолчанию | **Не подставляются** (CreatedOn, CreatedBy и т. д.) | Устанавливаются автоматически |
| Производительность | Выше (нет overhead ORM) | Ниже |
| Применение | Массовые вставки, миграции, seed-данные | Бизнес-логика с контролем прав и событий |

> При использовании `Insert` ответственность за назначение прав доступа, заполнение системных колонок (`Id`, `CreatedOn`, `CreatedBy`, `ModifiedOn`, `ModifiedBy`) и генерацию `Id` лежит на разработчике.

## Минимальный рабочий пример

```csharp
// Контекст: вставка одной записи контрагента.
// Предусловия: UserConnection, таблица Account с колонкой Name.

public string InsertAccount(string accountName)
{
    accountName = accountName ?? "Unknown account";
    var insert = new Insert(UserConnection)
        .Into("Account")
        .Set("Name", Column.Parameter(accountName));
    var affectedRows = insert.Execute();
    return $"Добавлен контрагент «{accountName}». Затронуто строк: {affectedRows}";
}
```

Метод `Column.Parameter()` обеспечивает параметризацию и защиту от SQL-инъекций.

## Основное содержание

### Вставка с привязкой к справочной записи

При вставке значения в колонку типа `Lookup` используется имя колонки с суффиксом `Id` (например, `AccountId` вместо `Account`), поскольку на уровне БД это колонка с внешним ключом типа `Guid`.

```csharp
public string InsertContact(string contactName, string accountName)
{
    contactName = contactName ?? "unknown contact";
    accountName = accountName ?? "unknown account";
    var insert = new Insert(UserConnection)
        .Into("Contact")
        .Set("Name", Column.Parameter(contactName))
        .Set("AccountId",
            new Select(UserConnection)
                .Top(1)
                .Column("Id")
                .From("Account")
                .Where("Name").IsEqual(Column.Parameter(accountName)));
    var affectedRows = insert.Execute();
    return $"Добавлен контакт «{contactName}» → контрагент «{accountName}». Затронуто строк: {affectedRows}";
}
```

Подзапрос `Select` в методе `Set` вычисляется на стороне БД в рамках одного SQL-выражения — дополнительного round-trip нет.

## Множественная вставка

Для добавления нескольких записей одним запросом используйте метод `Values()`:

```csharp
var insert = new Insert(UserConnection)
    .Into("City")
    .Set("Name", Column.Parameter("Москва"))
    .Set("CountryId", Column.Parameter(russiaId))
    .Values()
    .Set("Name", Column.Parameter("Санкт-Петербург"))
    .Set("CountryId", Column.Parameter(russiaId));
insert.Execute();
```

Это генерирует один `INSERT ... VALUES (...), (...)` — эффективнее, чем несколько отдельных `Insert`.

## Рекомендации

- Для бизнес-логики с контролем прав и событий — используйте `Entity.Save()`.
- Для массовых операций, миграций, заполнения seed-данных — `Insert`.
- Всегда используйте `Column.Parameter()` для значений — это параметризация.
- Если необходимо задать `Id` вручную — добавьте `.Set("Id", Column.Parameter(Guid.NewGuid()))`.
- Для копирования данных между таблицами используйте [InsertSelect](klass-insertselect.md).

## Связанные темы

- [Класс Insert — справочник API](klass-insert.md) — методы и параметры.
- [Класс InsertSelect](klass-insertselect.md) — вставка из результата Select.
- [Добавление данных с помощью подзапросов](dobavit-dannye-v-bazu-dannykh-s-pomoshchyu-podzaprosov.md) — Set с подзапросом.
- [Прямой доступ к данным](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) — обзор прямого доступа.
- [Получение данных из базы данных](../chtenie-dannykh/poluchit-dannye-iz-bazy-dannykh.md) — класс Select.
- [Работа с данными через ORM](../rabota-s-dannymi-cherez-orm-model/README.md) — Entity.Save() при учёте прав.
