---
title: "CRUD-операции через Entity"
description: "Серверные операции создания, чтения, обновления и удаления записей через Entity с учётом прав и событий."
keywords: [Entity, CRUD, ESQ, Save, Delete, FetchFromDB]
related_classes: [Entity, EntitySchema, EntitySchemaQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Работа с данными через ORM"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-dannymi-cherez-orm-model/upravlyat-sushchnostyami-bazy-dannykh/?version=1.9"
---

# CRUD-операции через Entity

> **Назначение:** выполнение серверных операций с данными через `Entity`: вставка, чтение, обновление и удаление записей с автоматическим учётом прав доступа и вызовом событий жизненного цикла (`Saving`, `Inserting`, `Updating`, `Deleting` и т.д.).

## Минимальный рабочий пример

```csharp
// Контекст: создание новой активности и сохранение в БД.
// Предусловия: UserConnection, схема Activity.

var schema = _userConnection.EntitySchemaManager.GetInstanceByName("Activity");
var entity = schema.CreateEntity(_userConnection);
entity.SetDefColumnValues();
entity.SetColumnValue("Title", "Тестовая активность");
entity.Save();

// Результат: запись вставлена в БД, вызваны события Inserting/Inserted.
```

## Основное содержание

### Создание записи (INSERT)

```csharp
// Контекст: создание одной активности.
// Предусловия: _userConnection.

public void CreateActivity()
{
    var schema = _userConnection.EntitySchemaManager.GetInstanceByName("Activity");
    var entity = schema.CreateEntity(_userConnection);
    entity.SetDefColumnValues();
    entity.SetColumnValue("Title", "Тестовая активность");
    entity.Save();
}
```

### Создание связанных записей

```csharp
// Контекст: создание контрагента и контакта со связью AccountId.
// Предусловия: _userConnection, схемы Account и Contact.

public bool CreateAccountAndContact(string contactName, string accountName)
{
    var accountSchema = _userConnection.EntitySchemaManager.GetInstanceByName("Account");
    var account = accountSchema.CreateEntity(_userConnection);
    account.SetDefColumnValues();
    account.SetColumnValue("Name", accountName);
    account.Save();

    var contactSchema = _userConnection.EntitySchemaManager.GetInstanceByName("Contact");
    var contact = contactSchema.CreateEntity(_userConnection);
    contact.SetDefColumnValues();
    contact.SetColumnValue("Name", contactName);
    contact.SetColumnValue("AccountId", account.GetTypedColumnValue<Guid>("Id"));
    return contact.Save();
}
// Результат: две записи в БД, контакт связан с контрагентом.
```

## Чтение данных (SELECT)

### Получение колонок через ESQ

```csharp
// Контекст: чтение Title и CreatedBy.Name активности по Id.
// Предусловия: UserConnection, схема Activity.

public string GetEntityColumnData(Guid activityId)
{
    var esq = new EntitySchemaQuery(_userConnection.EntitySchemaManager, "Activity");
    var titleCol = esq.AddColumn("Title");
    var createdByCol = esq.AddColumn("CreatedBy.Name");
    var entity = esq.GetEntity(_userConnection, activityId);
    var title = entity.GetColumnValue(titleCol.Name).ToString();
    var createdBy = entity.GetTypedColumnValue<string>(createdByCol.Name);
    return $"Title: {title}, CreatedBy: {createdBy}";
}
// Результат: строка с заголовком и именем создателя.
```

### Получение названий всех колонок схемы

```csharp
// Контекст: получение списка имён колонок загруженной записи.
// Предусловия: UserConnection, schemaUId и entityId.

public IEnumerable<string> GetEntityColumns(Guid schemaId, Guid entityId)
{
    var entity = new Entity(_userConnection, schemaId);
    entity.FetchFromDB(entityId, true);
    return entity.GetColumnValueNames();
}
```

## Обновление записи (UPDATE)

### По словарю условий

```csharp
// Контекст: обновление Title по произвольным условиям выборки.
// Предусловия: UserConnection, схема Activity.

public bool UpdateActivityTitle(Dictionary<string, object> fetchConditions)
{
    var schema = _userConnection.EntitySchemaManager.GetInstanceByName("Activity");
    var entity = schema.CreateEntity(_userConnection);
    if (!entity.FetchFromDB(fetchConditions))
        return false;
    entity.SetColumnValue("Title", "Тестовая активность 2");
    return entity.Save();
}
```

### Обновление справочного поля по имени

```csharp
// Контекст: установка статуса активности по имени справочника.
// Предусловия: UserConnection, схемы Activity и ActivityStatus.

public bool UpdateActivityStatus(Guid activityId, string statusName)
{
    var esq = new EntitySchemaQuery(_userConnection.EntitySchemaManager, "Activity");
    esq.AddAllSchemaColumns();
    var entity = esq.GetEntity(_userConnection, activityId);

    var statusSchema = _userConnection.EntitySchemaManager.GetInstanceByName("ActivityStatus");
    var status = statusSchema.CreateEntity(_userConnection);
    status.FetchFromDB("Name", statusName);

    entity.SetColumnValue("StatusId", status.GetTypedColumnValue<Guid>("Id"));
    return entity.Save();
}
```

## Удаление записи (DELETE)

```csharp
// Контекст: удаление активности по Id с проверкой отсутствия в БД.
// Предусловия: UserConnection, схема Activity.

public bool DeleteActivity(Guid activityId)
{
    var esq = new EntitySchemaQuery(_userConnection.EntitySchemaManager, "Activity");
    var entity = esq.GetEntity(_userConnection, activityId);
    entity.Delete();
    return !entity.ExistInDB(activityId);
}
```

## Фильтрация в ESQ

```csharp
// Контекст: ESQ с фильтрами по владельцу и SourceAccountId через обратную связь.
// Предусловия: UserConnection, схема Activity, ActivityCorrespondence.

public EntitySchemaQuery CreateESQWithFilters(Guid ownerId, Guid sourceAccountId)
{
    var esq = new EntitySchemaQuery(_userConnection.EntitySchemaManager, "Activity");
    esq.AddAllSchemaColumns();
    esq.Filters.Add(esq.CreateFilterWithParameters(
        FilterComparisonType.Equal, "Owner", ownerId));
    esq.Filters.Add(esq.CreateFilterWithParameters(
        FilterComparisonType.IsNotNull,
        "[ActivityCorrespondence:Activity].SourceAccountId", sourceAccountId));
    return esq;
}
```

## Связанные темы

- [Примеры EntitySchemaQuery](./poluchit-dannye-iz-bazy-dannykh-s-uchetom-prav-polzovatelya.md) — создание ESQ, кэш, постраничный вывод.
- [Класс Entity](./klass-entity.md) — CRUD-методы и события.
- [Доступ к данным через ORM](./dostup-k-dannym-cherez-orm.md) — архитектура ORM.
- [Пакет с реализацией примера](https://educloud.omnichannel.ru/s/2Tk5SKkNZlKaGAy/download)
