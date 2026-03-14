---
title: "Доступ к данным через ORM"
description: "Краткий обзор ORM: EntitySchemaQuery, Entity, права и события; сравнение с прямым доступом."
keywords: [ORM, EntitySchemaQuery, Entity, права доступа]
related_classes: [EntitySchemaQuery, Entity]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Операции с данными (back-end)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/operatsii-s-dannymi-back-end/dostup-k-dannym-cherez-orm/"
---

*[База знаний](../../INDEX.md)*

[↑ К оглавлению](../../INDEX.md)

# Доступ к данным через ORM

> **Назначение:** обзор серверного доступа к БД через ORM — учёт прав, событий и кэша. Для деталей см. раздел [Работа с данными через ORM](../rabota-s-dannymi-cherez-orm-model/dostup-k-dannym-cherez-orm.md).

Два способа работы с БД на сервере:

| Способ | Классы | Права доступа | События Entity | Кэш |
|--------|--------|--------------|----------------|-----|
| **ORM** | `EntitySchemaQuery`, `Entity` | Да | Да | Да |
| **Прямой доступ** | `Select`, `Insert`, `Update`, `Delete` | Нет | Нет | Нет |

ORM рекомендуется для бизнес-логики; прямой доступ — для массовых операций. См. [Прямой доступ к данным](pryamoy-dostup-k-dannym.md).

## EntitySchemaQuery (ESQ)

**Пространство имён:** `BPMSoft.Core.Entities`

Класс для построения запросов на выборку с учётом прав доступа. Генерирует SQL `SELECT` с автоматическим применением фильтров безопасности.

### Концепция корневой схемы

ESQ строится относительно **корневой схемы** (root schema). Пути к колонкам формируются через связи:

```csharp
var esq = new EntitySchemaQuery(UserConnection.EntitySchemaManager, "Contact");
esq.AddColumn("Name");                  // колонка корневой схемы
esq.AddColumn("Account.Name");          // прямая связь: Contact.AccountId → Account.Name
esq.AddColumn("[Activity:Contact].Title"); // обратная связь: Activity.ContactId → Contact.Id
```

### Прямые связи (FK → PK)

Формат: `{LookupColumn}.{TargetColumn}` — переход по внешнему ключу корневой схемы.

```csharp
esq.AddColumn("Account.Industry.Name"); // Contact → Account → Industry → Name
```

### Обратные связи (PK ← FK)

Формат: `[{Schema}:{FKColumn}:{PKColumn}].{TargetColumn}`. Если FK ссылается на стандартный `Id`, его можно опустить:

```csharp
esq.AddColumn("[Activity:Contact].Title");   // Activity.ContactId → Contact.Id
esq.AddColumn("[Activity:Contact:Id].Title"); // эквивалентно
```

### Управление типом JOIN

Префикс перед именем колонки определяет тип соединения:

| Префикс | SQL JOIN | По умолчанию |
|---------|---------|-------------|
| _(нет)_ | `LEFT OUTER JOIN` | Да |
| `=` | `INNER JOIN` | |
| `>` | `RIGHT OUTER JOIN` | |

```csharp
esq.AddColumn("=Account.Name");  // INNER JOIN на Account
```

Права доступа к присоединённым таблицам управляются через `esq.JoinRightState`:

| Значение | Поведение |
|----------|-----------|
| `EnabledAlways` | Права проверяются для всех JOIN |
| `EnabledForAdditionalColumns` | Только для дополнительных колонок |
| `Disabled` | Права не проверяются |

### Фильтры

Фильтры — аналог `WHERE`. Создаются через фабричные методы ESQ:

```csharp
var esq = new EntitySchemaQuery(UserConnection.EntitySchemaManager, "Contact");
esq.AddColumn("Name");

// Простой фильтр
esq.Filters.Add(
    esq.CreateFilterWithParameters(FilterComparisonType.Equal, "City.Name", "Москва"));

// Фильтр с макросом (текущий пользователь)
esq.Filters.Add(
    esq.CreateFilterWithParameters(FilterComparisonType.Equal, "Owner",
        new QueryMacrosValue(QueryMacrosType.CurrentUser)));

var collection = esq.GetEntityCollection(UserConnection);
```

Фильтры по умолчанию объединяются оператором `AND`. Для `OR` — группа фильтров с `LogicalOperationFilterType.Or`. Фильтр можно отключить через свойство `IsEnabled`.

### Получение данных

```csharp
// Коллекция записей
EntityCollection collection = esq.GetEntityCollection(UserConnection);

// Одна запись по Id
Entity entity = esq.GetEntity(UserConnection, recordId);
```

Ограничение: не более **20 000** записей на запрос (настройка `MaxEntityRowCount`). ESQ не поддерживает `UNION`, `INTERSECT`, `EXCEPT`.

Результаты кэшируются через `ICacheStore`. Для принудительного чтения из БД используйте `esq.Cache = null`.

### Агрегации (GROUP BY)

```csharp
var esq = new EntitySchemaQuery(UserConnection.EntitySchemaManager, "Account");
var cityColumn = esq.AddColumn("City.Name");
cityColumn.OrderByAsc();
esq.AddColumn(esq.CreateAggregationFunction(AggregationTypeStrict.Count, "Id"));
var collection = esq.GetEntityCollection(UserConnection);
```

Поддерживаемые функции: `Count`, `Sum`, `Avg`, `Min`, `Max`.

## Класс Entity

`Entity` представляет экземпляр записи для CRUD-операций с учётом прав и событий. Подробнее: [Класс Entity](klass-entity.md).

```csharp
// Создание
var schema = UserConnection.EntitySchemaManager.GetInstanceByName("Contact");
var entity = schema.CreateEntity(UserConnection);
entity.SetDefColumnValues();
entity.SetColumnValue("Name", "Иванов");
entity.Save();

// Чтение
entity.FetchFromDB(contactId);
string name = entity.GetTypedColumnValue<string>("Name");

// Изменение
entity.SetColumnValue("Phone", "+7-999-000-0000");
entity.Save();

// Удаление
entity.Delete();
```

## Связанные темы

- [Класс Entity](klass-entity.md) — полный справочник методов
- [Прямой доступ к данным](pryamoy-dostup-k-dannym.md) — Select, Insert, Update, Delete
- [Кэширование](../servernaya-razrabotka/keshirovanie.md) — хранилища данных и ICacheStore
- [Схемы сущностей](../../../../Base/docs/server/entity-schemas.md) — структура сущностей и типы колонок
