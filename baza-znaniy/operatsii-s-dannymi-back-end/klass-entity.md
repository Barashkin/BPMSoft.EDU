---
title: "Класс Entity"
description: "Экземпляр записи сущности (ORM): CRUD с учётом прав, событий и системных колонок."
keywords: [Entity, ORM, CRUD, BPMSoft.Core.Entities]
related_classes: [Entity, EntitySchema, EntitySchemaQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Операции с данными (back-end)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/operatsii-s-dannymi-back-end/klass-entity/"
---

*[База знаний](../../INDEX.md)*

[↑ К оглавлению](../../INDEX.md)

# Класс Entity

> **Назначение:** представление экземпляра записи сущности (строка таблицы БД) в пространстве имён `BPMSoft.Core.Entities`. ORM-уровень: проверка прав, события жизненного цикла (`Inserting`, `Saving`, `Updating`, `Deleting` и др.), автоматическое заполнение системных колонок.

## Создание экземпляра

```csharp
// Через EntitySchemaManager
var schema = userConnection.EntitySchemaManager.GetInstanceByName("Contact");
var entity = schema.CreateEntity(userConnection);
entity.SetDefColumnValues();
entity.SetColumnValue("Name", "Иванов Иван");
entity.Save();

// Через EntitySchemaQuery
var esq = new EntitySchemaQuery(userConnection.EntitySchemaManager, "Contact");
esq.AddAllSchemaColumns();
var entity = esq.GetEntity(userConnection, contactId);
```

## Системные колонки (BaseEntitySchema)

Все сущности, наследующие `BaseEntitySchema`, имеют стандартные колонки, заполняемые автоматически при `Save()`:

| Колонка | Тип | Описание |
|---------|-----|----------|
| `Id` | `Guid` (AutoGuid) | Первичный ключ |
| `CreatedOn` | `DateTime` | Дата создания |
| `CreatedBy` | `Lookup → Contact` | Автор |
| `ModifiedOn` | `DateTime` | Дата последнего изменения |
| `ModifiedBy` | `Lookup → Contact` | Кто изменил |
| `ProcessListeners` | `int` | Флаги слушателей процессов |

## События жизненного цикла

При вызове `Save()` / `Delete()` срабатывают события, на которые можно подписаться через `EntityEventListener`:

| Событие | Когда срабатывает |
|---------|------------------|
| `Validating` | Перед валидацией |
| `Inserting` | Перед INSERT |
| `Inserted` | После INSERT |
| `Saving` | Перед сохранением (INSERT или UPDATE) |
| `Saved` | После сохранения |
| `Updating` | Перед UPDATE |
| `Updated` | После UPDATE |
| `Deleting` | Перед DELETE |
| `Deleted` | После DELETE |

## Основные методы

### Чтение

| Метод | Описание |
|-------|----------|
| `FetchFromDB(Guid primaryColumnValue)` | Загрузить запись по Id |
| `FetchFromDB(string columnName, object columnValue, IEnumerable<string> columnsToFetch)` | Загрузить по условию с указанием колонок |
| `FetchPrimaryInfoFromDB(string columnName, object columnValue)` | Загрузить только первичные колонки |
| `ExistInDB(string columnName, object columnValue)` | Проверить существование записи |
| `GetColumnValue(string columnName)` | Получить значение колонки (`object`) |
| `GetTypedColumnValue<T>(string columnName)` | Типизированное значение колонки |
| `GetColumnOldValue(string columnName)` | Предыдущее значение (до изменения) |
| `GetColumnDisplayValue(EntitySchemaColumn column)` | Отображаемое значение (для Lookup — Name) |
| `GetChangedColumnValues()` | Коллекция изменённых колонок |
| `GetStreamValue(string columnName)` | Значение как `MemoryStream` (для Blob) |

### Запись

| Метод | Описание |
|-------|----------|
| `SetColumnValue(string columnName, object value)` | Установить значение колонки |
| `SetDefColumnValues()` | Заполнить значения по умолчанию из схемы |
| `Save()` | Сохранить (INSERT или UPDATE в зависимости от состояния) |
| `Save(bool validateRequired)` | Сохранить с опциональной валидацией |

### Удаление

| Метод | Описание |
|-------|----------|
| `Delete()` | Удалить текущую запись |
| `Delete(object keyValue)` | Удалить запись по ключу |
| `DeleteWithCancelProcess()` | Удалить и отменить связанные процессы |

### Права доступа

| Метод | Описание |
|-------|----------|
| `AddDefRights()` | Назначить права по умолчанию |
| `AddDefRights(Guid recordId)` | Назначить права для указанной записи |
| `AddDefRights(IEnumerable<Guid> recordIds)` | Назначить права для набора записей |

### Прочее

| Метод | Описание |
|-------|----------|
| `Clone()` | Глубокая копия экземпляра |
| `CreateInsert(bool skipLookupColumnValues)` | Создать `Insert`-запрос из текущего состояния |
| `CreateUpdate(bool skipLookupColumnValues)` | Создать `Update`-запрос из текущего состояния |
| `DeserializeFromJson(UserConnection, string json)` | Создать `Entity` из JSON |

## Свойства

| Свойство | Тип | Описание |
|----------|-----|----------|
| `Schema` | `EntitySchema` | Схема сущности |
| `SchemaName` | `string` | Имя схемы |
| `PrimaryColumnValue` | `Guid` | Значение первичного ключа (Id) |
| `IsOptimizeFieldsWithUseModeNever` | `bool` | Оптимизация полей с режимом «Никогда» |

## Пример: CRUD через Entity

```csharp
// CREATE
var schema = userConnection.EntitySchemaManager.GetInstanceByName("Account");
var entity = schema.CreateEntity(userConnection);
entity.SetDefColumnValues();
entity.SetColumnValue("Name", "Новая компания");
entity.Save();
var newId = entity.PrimaryColumnValue;

// READ
var readEntity = schema.CreateEntity(userConnection);
if (readEntity.FetchFromDB(newId)) {
    string name = readEntity.GetTypedColumnValue<string>("Name");
}

// UPDATE
readEntity.SetColumnValue("Name", "Обновлённая компания");
readEntity.Save();

// DELETE
readEntity.Delete();
```

## Связанные темы

- [Доступ к данным через ORM](dostup-k-dannym-cherez-orm.md) — EntitySchemaQuery и Entity
- [Прямой доступ к данным](pryamoy-dostup-k-dannym.md) — классы Select, Insert, Update, Delete
- [Схемы сущностей](../../../../Base/docs/server/entity-schemas.md) — структура BaseEntitySchema, типы колонок
- [EventListeners](../../../../Base/docs/server/event-listeners.md) — обработка событий Entity
