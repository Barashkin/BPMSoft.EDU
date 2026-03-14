---
title: "Удалить данные из базы данных"
description: "Удаление записей классом BPMSoft.Core.DB.Delete: подзапросы, транзакции, сравнение с Entity.Delete()."
keywords: [Delete, удаление данных, прямой доступ, BPMSoft.Core.DB]
related_classes: [Delete, Entity]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Удаление данных"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/udalenie-dannykh/udalit-dannye-iz-bazy-dannykh/"
---

*[База знаний](../../INDEX.md) \| **Удаление данных***

[↑ К оглавлению](../../INDEX.md)

# Удалить данные из базы данных

> **Назначение:** удаление записей через класс `BPMSoft.Core.DB.Delete` — прямой SQL без проверки прав и без событий Entity. Для массового удаления и подзапросов — `Delete`; для удаления с правами и событиями — `Entity.Delete()`.

**Когда использовать:** `Delete` — массовое удаление, подзапросы, транзакция через `DBExecutor`. События Entity не срабатывают. `Entity.Delete()` — проверка прав, события `Deleting`/`Deleted`, каскады на уровне схемы.

## Пример 1. Удаление по подзапросу

Удаление всех контактов, связанных с указанным контрагентом. Подзапрос `Select` используется для определения `AccountId` по имени.

```csharp
public int DeleteContactsByAccount(string accountName)
{
    var delete = new Delete(UserConnection)
        .From("Contact")
        .Where("AccountId").IsEqual(
            new Select(UserConnection).Top(1)
                .Column("Id")
                .From("Account")
                .Where("Name").IsEqual(Column.Parameter(accountName)));
    return delete.Execute();
}
```

Генерируемый SQL:

```sql
DELETE FROM "Contact"
WHERE "AccountId" = (
    SELECT TOP 1 "Id" FROM "Account" WHERE "Name" = @P1
)
```

> `Column.Parameter()` формирует параметризованный запрос, предотвращая SQL-инъекции.

## Пример 2. Удаление по Id

Простейший случай — удаление единственной записи по первичному ключу:

```csharp
var delete = new Delete(UserConnection)
    .From("Activity")
    .Where("Id").IsEqual(Column.Parameter(activityId));
int affected = delete.Execute();
```

## Пример 3. Удаление с несколькими условиями

Удаление записей из детали по составному условию:

```csharp
var delete = new Delete(UserConnection)
    .From("ContactCommunication")
    .Where("ContactId").IsEqual(Column.Parameter(contactId))
    .And("CommunicationTypeId").IsEqual(Column.Parameter(communicationTypeId));
delete.Execute();
```

## Пример 4. Удаление через DBExecutor (в транзакции)

Для выполнения нескольких операций в рамках одной транзакции:

```csharp
using (DBExecutor executor = UserConnection.EnsureDBConnection()) {
    executor.StartTransaction();
    try {
        new Delete(UserConnection)
            .From("ContactAddress")
            .Where("ContactId").IsEqual(Column.Parameter(contactId))
            .Execute(executor);

        new Delete(UserConnection)
            .From("Contact")
            .Where("Id").IsEqual(Column.Parameter(contactId))
            .Execute(executor);

        executor.CommitTransaction();
    } catch {
        executor.RollbackTransaction();
        throw;
    }
}
```

## Пример 5. Удаление через Entity (с правами и событиями)

Для сравнения — удаление через ORM с вызовом событийного слоя:

```csharp
var schema = UserConnection.EntitySchemaManager.GetInstanceByName("Contact");
var entity = schema.CreateEntity(UserConnection);
if (entity.FetchFromDB(contactId)) {
    entity.Delete();
}
```

При таком подходе срабатывают `Deleting`/`Deleted`-события, проверяются права доступа, выполняется каскадное удаление на уровне Entity-схемы.

## Рекомендации

1. **Параметризация.** Всегда используйте `Column.Parameter()` для значений — это предотвращает SQL-инъекции и обеспечивает корректную типизацию.
2. **Массовые операции.** Для удаления большого числа записей `Delete` значительно эффективнее, чем поштучный `Entity.Delete()`.
3. **Транзакции.** При удалении связанных данных из нескольких таблиц используйте `DBExecutor` с явным управлением транзакцией.
4. **Осторожность.** `Delete` без `Where` удалит **все** записи таблицы. Всегда проверяйте наличие условий.
5. **Каскады.** Помните, что `Delete` не выполняет каскадное удаление на уровне Entity-схемы (только FK-каскады СУБД). Если логика приложения зависит от каскадов BPMSoft — используйте `Entity.Delete()`.

## Связанные темы

- [Класс Delete](klass-delete.md) — API и методы.
- [Прямой доступ к данным](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) — обзор Delete, Update, Select.
- [Класс Entity](../rabota-s-dannymi-cherez-orm-model/klass-entity.md) — Entity.Delete() с правами и событиями.
- [Добавление данных в базу данных](../dobavlenie-dannykh/dobavit-dannye-v-bazu-dannykh.md) — класс Insert.
- [Изменение данных в базе данных](../izmenenie-dannykh/izmenit-dannye-v-baze-dannykh.md) — класс Update.
