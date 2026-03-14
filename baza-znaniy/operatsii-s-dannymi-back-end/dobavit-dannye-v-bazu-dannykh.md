---
title: "Добавить данные в базу данных"
description: "Вставка записей классом Insert (BPMSoft.Core.DB): примеры, подзапросы, сравнение с ORM."
keywords: [Insert, добавление данных, BPMSoft.Core.DB]
related_classes: [Insert, Select]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Операции с данными (back-end)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/operatsii-s-dannymi-back-end/dobavit-dannye-v-bazu-dannykh/"
---

*[База знаний](../../INDEX.md)*

[↑ К оглавлению](../../INDEX.md)

# Добавление данных через класс Insert

> **Назначение:** формирование и выполнение SQL `INSERT` через класс `Insert` (`BPMSoft.Core.DB`) — без ORM, без проверки прав и событий Entity. См. [Прямой доступ к данным](pryamoy-dostup-k-dannym.md) для выбора подхода.

## Вставка записи

```csharp
public string InsertAccount(string accountName)
{
    accountName = accountName ?? "Unknown account";
    var insert = new Insert(UserConnection)
        .Into("Account")
        .Set("Name", Column.Parameter(accountName));
    var affectedRows = insert.Execute();
    return $"Добавлен контрагент «{accountName}». Строк: {affectedRows}";
}
```

`Column.Parameter()` генерирует параметризованный SQL — значение передаётся как `@P1`, а не конкатенируется в текст запроса.

## Вставка с привязкой к справочной записи

Для колонок типа `Lookup` на уровне БД используется имя с суффиксом `Id` (например, `AccountId`). Значение можно вычислить подзапросом `Select`, который выполняется на стороне СУБД в рамках одного SQL-выражения:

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
    return $"Добавлен контакт «{contactName}» → «{accountName}». Строк: {affectedRows}";
}
```

## Связанные темы

- [Прямой доступ к данным](pryamoy-dostup-k-dannym.md) — полный обзор классов `Select`, `Insert`, `Update`, `Delete`
- [Доступ к данным через ORM](dostup-k-dannym-cherez-orm.md) — альтернативный подход через `Entity.Save()`
- [Класс Entity](klass-entity.md)
