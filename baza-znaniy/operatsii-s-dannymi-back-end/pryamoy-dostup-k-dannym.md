---
title: "Прямой доступ к данным"
description: "Формирование и выполнение SQL через классы BPMSoft.Core.DB (Select, Insert, Update, Delete) без ORM."
keywords: [прямой доступ, Select, Insert, Update, Delete, DBExecutor, BPMSoft.Core.DB]
related_classes: [Select, Insert, Update, Delete, DBExecutor]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Операции с данными (back-end)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/operatsii-s-dannymi-back-end/pryamoy-dostup-k-dannym/"
---

*[База знаний](../../INDEX.md)*

[↑ К оглавлению](../../INDEX.md)

# Прямой доступ к данным

> **Назначение:** выполнение SQL-запросов напрямую через классы пространства имён `BPMSoft.Core.DB` — без ORM-слоя, без проверки прав и событий Entity. Применяется для массовых операций, миграций и отчётов.

### Когда использовать

| Критерий | ORM (`EntitySchemaQuery` / `Entity`) | Прямой доступ (`Select` / `Insert` / ...) |
|----------|--------------------------------------|------------------------------------------|
| Права доступа | Проверяются автоматически | **Не проверяются** |
| События Entity | Срабатывают | **Не срабатывают** |
| Системные колонки | Заполняются автоматически | **Не заполняются** |
| Кэш | Используется | **Не используется** |
| Производительность | Overhead ORM | Минимальный overhead |
| Применение | Бизнес-логика, UI | Массовые операции, миграции, seed-данные, отчёты |

См. [Доступ к данным через ORM](dostup-k-dannym-cherez-orm.md).

## Классы

| Класс | SQL | Описание |
|-------|-----|----------|
| `Select` | `SELECT` | Выборка данных |
| `Insert` | `INSERT` | Вставка записей |
| `InsertSelect` | `INSERT INTO ... SELECT` | Вставка из подзапроса |
| `Update` | `UPDATE` | Изменение записей |
| `UpdateSelect` | `UPDATE ... FROM SELECT` | Изменение на основе подзапроса |
| `Delete` | `DELETE` | Удаление записей |
| `DBExecutor` | — | Управление транзакциями |

## Select — чтение данных

Класс `Select` не проверяет права и не использует кэш — возвращает актуальные данные из БД. Результат — `IDataReader` или скалярное значение.

```csharp
var select = new Select(UserConnection)
    .Column("Name")
    .Column("Phone")
    .From("Contact")
    .Where("City", "Name").IsEqual(Column.Parameter("Москва"))
    .OrderByAsc("Name") as Select;

using (var dbExecutor = UserConnection.EnsureDBConnection())
{
    using (var reader = select.ExecuteReader(dbExecutor))
    {
        while (reader.Read())
        {
            string name = reader.GetColumnValue<string>("Name");
            string phone = reader.GetColumnValue<string>("Phone");
        }
    }
}
```

Для выборок с учётом прав и кэша используйте `EntitySchemaQuery`.

## Insert — вставка данных

```csharp
var insert = new Insert(UserConnection)
    .Into("Account")
    .Set("Name", Column.Parameter("Новая компания"))
    .Set("Phone", Column.Parameter("+7-000-000-0000"));
int rows = insert.Execute();
```

### Множественная вставка

```csharp
new Insert(UserConnection)
    .Into("City")
    .Set("Name", Column.Parameter("Москва"))
    .Set("CountryId", Column.Parameter(russiaId))
    .Values()
    .Set("Name", Column.Parameter("Казань"))
    .Set("CountryId", Column.Parameter(russiaId))
    .Execute();
```

> Ограничение MS SQL: не более 2100 параметров в одном запросе при использовании `Column.Parameter()`.

## InsertSelect — вставка из подзапроса

```csharp
new InsertSelect(UserConnection)
    .Into("UsrArchive")
    .Set("Name", "AccountId")
    .FromSelect(
        new Select(UserConnection)
            .Column("Name").Column("AccountId")
            .From("Contact")
            .Where("ModifiedOn").IsLess(Column.Parameter(cutoffDate)) as Select)
    .Execute();
```

Выполняется целиком на стороне СУБД — данные не загружаются в память приложения.

## Update — изменение данных

```csharp
var update = new Update(UserConnection, "Contact")
    .Set("Name", Column.Parameter(newName))
    .Where("Name").IsEqual(Column.Parameter(oldName));
int count = update.Execute();
```

## Delete — удаление данных

```csharp
var delete = new Delete(UserConnection)
    .From("Contact")
    .Where("Name").IsEqual(Column.Parameter(name));
int count = delete.Execute();
```

## DBExecutor — транзакции

`DBExecutor` позволяет выполнить несколько запросов в одной транзакции. Получается через `UserConnection.EnsureDBConnection()`.

```csharp
using (var dbExecutor = UserConnection.EnsureDBConnection())
{
    dbExecutor.StartTransaction();
    try
    {
        new Insert(UserConnection)
            .Into("Account")
            .Set("Name", Column.Parameter("Компания A"))
            .Execute(dbExecutor);

        new Insert(UserConnection)
            .Into("Account")
            .Set("Name", Column.Parameter("Компания B"))
            .Execute(dbExecutor);

        dbExecutor.CommitTransaction();
    }
    catch
    {
        dbExecutor.RollbackTransaction();
        throw;
    }
}
```

### Правила работы с DBExecutor

- Один экземпляр на `UserConnection` — не создавайте новые экземпляры.
- Работает с неуправляемыми ресурсами — оборачивайте в `using`.
- Если `CommitTransaction()` не вызван до выхода из `using`, транзакция откатывается автоматически.
- **Не вызывайте** методы одного `DBExecutor` из разных потоков одновременно.

## Связанные темы

- [Доступ к данным через ORM](dostup-k-dannym-cherez-orm.md) — EntitySchemaQuery и Entity.
- [Класс Entity](klass-entity.md) — CRUD через ORM.
- [Кэширование](../servernaya-razrabotka/keshirovanie.md) — кэш и хранилища.
- [Прямой доступ к базе данных](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) — развёрнутый обзор.
