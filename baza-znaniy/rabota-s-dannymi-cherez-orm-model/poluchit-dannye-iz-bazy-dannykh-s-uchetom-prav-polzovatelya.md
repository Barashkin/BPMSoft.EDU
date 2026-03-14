---
title: "Получение данных из базы данных с учётом прав пользователя"
description: "Примеры использования EntitySchemaQuery для выборки данных с правами, кэшем и постраничным выводом."
keywords: [EntitySchemaQuery, ESQ, кэш, постраничный вывод]
related_classes: [EntitySchemaQuery, EntitySchemaQueryOptions]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Работа с данными через ORM"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-dannymi-cherez-orm-model/poluchit-dannye-iz-bazy-dannykh-s-uchetom-prav-polzovatelya/?version=1.9"
---

# Примеры EntitySchemaQuery

> **Назначение:** типовые сценарии серверного использования `EntitySchemaQuery` — создание запроса, получение SQL-текста, клонирование, кэширование и постраничный вывод с учётом прав пользователя.

## Минимальный рабочий пример

```csharp
// Контекст: создание ESQ по схеме Activity с колонками Id и Title.
// Предусловия: SystemUserConnection (или UserConnection), схема Activity.

public EntitySchemaQuery CreateESQ()
{
    EntitySchemaManager esqManager = SystemUserConnection.EntitySchemaManager;
    var rootEntitySchema = esqManager.GetInstanceByName("Activity") as EntitySchema;
    var esq = new EntitySchemaQuery(rootEntitySchema);
    esq.AddColumn("Id");
    esq.AddColumn("Title");
    return esq;
}
// Результат: экземпляр ESQ, готовый к GetEntityCollection или GetEntity.
```

## Основное содержание

### Создание экземпляра ESQ

См. пример выше.

### Получение SQL-текста запроса

Метод `GetSelectQuery()` возвращает объект `Select`, из которого можно извлечь генерируемый SQL:

```csharp
// Контекст: получение текста SQL для отладки или логирования.
// Предусловия: SystemUserConnection, схема Activity.

public string GetEsqSQLText()
{
    EntitySchemaManager esqManager = SystemUserConnection.EntitySchemaManager;
    var rootEntitySchema = esqManager.GetInstanceByName("Activity") as EntitySchema;
    var esq = new EntitySchemaQuery(rootEntitySchema);
    esq.AddColumn("Type.Name");
    esq.AddColumn("Title");
    Select selectEsq = esq.GetSelectQuery(SystemUserConnection);
    return selectEsq.GetSqlText();
}
```

## Клонирование запроса

```csharp
var clone1 = (EntitySchemaQuery)esqSource.Clone();
var clone2 = new EntitySchemaQuery(esqSource);
```

## Получение значения колонки по Id

```csharp
public string GetEntityColumnValueById(EntitySchemaQuery esq, string colName, Guid id)
{
    var column = esq.AddColumn(colName);
    var entity = esq.GetEntity(UserConnection, id);
    return entity.GetColumnValue(column.Name).ToString();
}
```

## Итерация по результатам

```csharp
public string GetEntityColumnValues(EntitySchemaQuery esq, string colName)
{
    var column = esq.AddColumn(colName);
    var entities = esq.GetEntityCollection(UserConnection);
    var result = "";
    foreach (var entity in entities)
    {
        result += $"{entity.GetColumnValue(column.Name)}\n";
    }
    return result;
}
```

## Использование кэша

Свойство `CacheItemName` определяет ключ в кэше уровня сессии. После `GetEntityCollection()` результат автоматически помещается в кэш. Повторное обращение по тому же ключу возвращает данные из кэша без обращения к БД.

```csharp
public Collection<string> UsingCacheExample()
{
    var esq = new EntitySchemaQuery(UserConnection.EntitySchemaManager, "Contact");
    esq.AddColumn("Name");
    esq.CacheItemName = "MyUniqueContactsCacheKey";

    var entities = esq.GetEntityCollection(UserConnection);

    var names = new Collection<string>();
    foreach (var entity in entities)
    {
        names.Add(entity.GetTypedColumnValue<string>("Name"));
    }

    // Чтение из кэша
    var cacheTable = esq.Cache[esq.CacheItemName] as DataTable;
    if (cacheTable != null)
    {
        foreach (DataRow row in cacheTable.Rows)
        {
            // row[0] — первая колонка результата
        }
    }
    return names;
}
```

## Постраничный вывод

```csharp
public Collection<string> ESQOptionsExample()
{
    var esqContacts = new EntitySchemaQuery(UserConnection.EntitySchemaManager, "Contact");
    esqContacts.AddColumn("Name");

    var firstPage = new EntitySchemaQueryOptions {
        PageableDirection = PageableSelectDirection.First,
        PageableRowCount = 10,
        PageableConditionValues = new Dictionary<string, object>()
    };

    var nextPage = new EntitySchemaQueryOptions {
        PageableDirection = PageableSelectDirection.Next,
        PageableRowCount = 10,
        PageableConditionValues = new Dictionary<string, object>()
    };

    var contacts = esqContacts.GetEntityCollection(UserConnection, firstPage);
    // ... обработка результатов ...
}
```

## Связанные темы

- [Класс EntitySchemaQuery](./klass-entityschemaquery-dannye.md) — API и свойства ESQ.
- [CRUD-операции через Entity](./upravlyat-sushchnostyami-bazy-dannykh.md) — работа с Entity.
- [Доступ к данным через ORM](./dostup-k-dannym-cherez-orm.md) — пути колонок, фильтры, кэш.
