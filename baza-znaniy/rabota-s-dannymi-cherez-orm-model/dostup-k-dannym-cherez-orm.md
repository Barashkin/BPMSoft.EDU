---
title: "Доступ к данным через ORM"
description: "Обзор ORM-модели BPMSoft: EntitySchemaQuery, Entity, пути колонок, JOIN, фильтры, агрегация."
keywords: [ORM, EntitySchemaQuery, Entity, ESQ, права доступа, фильтры, GROUP BY]
related_classes: [EntitySchemaQuery, Entity, EntitySchemaQueryOptions, EntitySchemaQueryFunction]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Работа с данными через ORM"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-dannymi-cherez-orm-model/dostup-k-dannym-cherez-orm/?version=1.9"
---

# Доступ к данным через ORM-модель

> **Назначение:** описание серверного доступа к данным через ORM (`BPMSoft.Core.Entities`) — построение запросов с учётом прав, путей к колонкам, JOIN, фильтрации и агрегации; выбор между ORM и прямым SQL.

Пространство имён: `BPMSoft.Core.Entities`. Два способа серверного доступа к данным:

| Подход | Классы | Особенности |
|--------|--------|-------------|
| **ORM-модель** | `EntitySchemaQuery`, `Entity` | Учёт прав, события, валидация, кэширование |
| **Прямой SQL** | `Select`, `Insert`, `Update`, `Delete` (`BPMSoft.Core.DB`) | Нет прав/событий, массовые операции, полный контроль SQL |

Рекомендуется использовать ORM для стандартных CRUD — права применяются автоматически; прямой доступ — для массовых операций. См. [Прямой доступ к данным](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md).

## Основные классы ORM

| Класс | Назначение |
|-------|-----------|
| [`EntitySchemaQuery`](./klass-entityschemaquery-dannye.md) | Построение запросов `SELECT` с правами, фильтрами, кэшированием |
| [`Entity`](./klass-entity.md) | CRUD-операции над единичной записью (аналог DataRow + ActiveRecord) |
| [`EntitySchemaQueryOptions`](./klass-entityschemaqueryoptions.md) | Постраничный вывод, иерархические запросы |
| [`EntitySchemaQueryFunction`](./klass-entityschemaqueryfunction.md) | Функции выражений: агрегация, CASE, CAST, DATEPART, COALESCE и др. |
| [`QueryFunction`](./klass-queryfunction.md) | Функции выражений для прямых SQL-запросов (`BPMSoft.Core.DB`) |

## Класс EntitySchemaQuery

Класс `BPMSoft.Core.Entities.EntitySchemaQuery` генерирует SQL `SELECT` с автоматическим учётом прав доступа текущего пользователя. Поддерживает:

- колонки (включая колонки присоединённых схем)
- фильтры (`WHERE`)
- агрегацию (`GROUP BY`)
- постраничный вывод (`OFFSET/FETCH`)
- иерархические запросы
- кэширование результатов

### Формирование пути к колонке

ESQ использует концепцию **корневой схемы** — таблицы, от которой строятся все пути к колонкам. Путь формируется по цепочке справочных связей: `КорневаяСхема.[…].ИмяСхемыN.ИмяКолонки`.

![Путь к колонке относительно корневой схемы](../../media/upload/whcwoe2c4ossxdnca9mh22socoeu46ay.png)

> **Ограничение.** Символ `_` в коде колонки объекта приводит к ошибке ESQ — он зарезервирован для внутренних составных имён справочных колонок и заменяется точкой при обработке запроса.

### Прямые связи

Прямая связь — справочная колонка корневой схемы ссылается на другую схему. Формат: `ИмяСправочнойКолонки.ИмяКолонкиИзСправочнойСхемы`.

```
Корневая: Task
Task.Type → TaskType.Id

Путь: Type.Name
SQL:  LEFT OUTER JOIN TaskType ON TaskType.Id = Task.TypeId
```

![Путь к колонке по прямым связям](../../media/upload/0zffxwf5r0314gv9ldd4ekf4z4hli0lw.png)

### Обратные связи

Обратная связь — присоединяемая схема ссылается на корневую. Формат:

```
[ИмяПрисоединяемойСхемы:ИмяКолонкиСвязиПрисоединяемой:ИмяКолонкиСвязиТекущей].ИмяКолонки
```

Если колонка связи текущей схемы — `Id`, её можно опустить: `[Activity:Contact].Name`.

```
Корневая: Contact
Activity.Contact → Contact.Id

Полный путь:  [Activity:Contact:Id].Name
Сокращённый:  [Activity:Contact].Name
SQL:          LEFT OUTER JOIN Activity ON Activity.ContactId = Contact.Id
```

## Управление типом JOIN

Тип соединения задаётся спецсимволом перед именем колонки:

| Тип | Символ | Пример |
|-----|--------|--------|
| `LEFT OUTER JOIN` (по умолч.) | _(нет)_ | `Contact.Name` |
| `INNER JOIN` | `=` | `=Contact.Name` |
| `RIGHT OUTER JOIN` | `<` | `<Contact.Name` |
| `FULL OUTER JOIN` | `<>` | `<>Contact.Name` |
| `CROSS JOIN` | `*` | `*Contact.Name` |

```csharp
var esq = new EntitySchemaQuery(UserConnection.EntitySchemaManager, "Activity");

// LEFT OUTER JOIN (по умолчанию)
esq.AddColumn("Contact.Name");

// INNER JOIN
esq.AddColumn("=Contact.Name");

// LEFT OUTER JOIN + RIGHT OUTER JOIN (цепочка)
esq.AddColumn(">Contact.<CreatedBy.Name");
```

Результирующий SQL:

```sql
SELECT
  [Contact].[Name]      [Contact.Name],
  [Contact1].[Name]     [Contact1.Name],
  [CreatedBy].[Name]    [CreatedBy.Name]
FROM [dbo].[Activity] [Activity]
  LEFT OUTER JOIN  [dbo].[Contact] [Contact]    ON [Contact].[Id]    = [Activity].[ContactId]
  INNER JOIN       [dbo].[Contact] [Contact1]   ON [Contact1].[Id]   = [Activity].[ContactId]
  LEFT OUTER JOIN  [dbo].[Contact] [Contact2]   ON [Contact2].[Id]   = [Activity].[ContactId]
  RIGHT OUTER JOIN [dbo].[Contact] [CreatedBy]  ON [CreatedBy].[Id]  = [Contact2].[CreatedById]
```

### Права доступа к присоединённым схемам

Перечисление `BPMSoft.Core.DB.QueryJoinRightLevel` управляет применением прав к JOIN-таблицам:

| Значение | Поведение |
|----------|-----------|
| `EnabledAlways` | Права применяются ко всем присоединённым схемам |
| `EnabledForAdditionalColumns` | Права применяются только если запрашиваются колонки помимо `Id` и `Name` (значение по умолчанию) |
| `Disabled` | Права к присоединённым схемам не применяются |

Настраивается через свойство `esq.JoinRightState`. Значение по умолчанию берётся из системной настройки `QueryJoinRightLevel`.

## Фильтрация

Фильтр — аналог `WHERE`-условия в SQL. Структура:

```
Filter = {[AggregationType] {LeftExpression | LeftExprColumnPath}
           ComparisonType
           {RightExpression | RightExprColumnPath | {Macros, [MacrosValue]}}}
```

| Элемент | Описание |
|---------|----------|
| `AggregationType` | Тип агрегирующей функции (`Count`, `Sum`, `Avg`, `Min`, `Max`) |
| `LeftExpression` / `LeftExpressionColumnPath` | Левый операнд |
| `ComparisonType` | Тип сравнения (`Equal`, `Greater`, `Like`, `IsNull`…) |
| `RightExpression` / `RightExpressionColumnPath` | Правый операнд |
| `Macros` / `MacrosValue` | Макрос (`CurrentUser`, `CurrentDate`…) |

См. [Классы Filters и BaseExpression](../opisanie-klassov-dataservice/klassy-filters-i-baseexpression-c.md).

### Работа с коллекцией фильтров

```csharp
// 1. Создать фильтр
var filter = esq.CreateFilterWithParameters(
    FilterComparisonType.Equal, "Status.Name", "Completed");

// 2. Добавить в коллекцию
esq.Filters.Add(filter);

// 3. Логическая операция (по умолчанию AND)
esq.Filters.LogicalOperation = LogicalOperationStrict.Or;

// Включение/выключение фильтра без удаления из коллекции
filter.IsEnabled = false;
```

> **Примечание.** Коллекция `Filters` может содержать вложенные `EntitySchemaQueryFilterCollection` для построения сложных условий с комбинацией `AND`/`OR`.

## Получение данных

### Кэширование

Результаты ESQ-запроса автоматически помещаются в кэш. Управление:

| Свойство | Описание |
|----------|----------|
| `Cache` | Хранилище (`ICacheStore`), по умолчанию — кэш сессии |
| `CacheItemName` | Уникальный ключ элемента в кэше |

См. [Хранилища данных и кэш](../servernaya-razrabotka/keshirovanie.md).

### Ограничения

- **Максимум записей**: 20 000 на один запрос (настройка `MaxEntityRowCount` в `Web.config`)
- `UNION`, `INTERSECT`, `EXCEPT` — не поддерживаются

### Результат запроса

- `GetEntity(userConnection, id)` → `Entity` (одна запись)
- `GetEntityCollection(userConnection)` → `EntityCollection` (коллекция `Entity`)

Каждый `Entity` — одна строка результата. Доступ к значениям:

```csharp
var value = entity.GetTypedColumnValue<string>(column.Name);
```

## Управление сущностями (Entity)

Класс `Entity` реализует CRUD: `Save()`, `FetchFromDB()`, `Delete()`. См. [Класс Entity](./klass-entity.md).

## Группировка (GROUP BY)

ESQ автоматически применяет `GROUP BY`, когда запрос содержит агрегатную функцию (`AggregationTypeStrict`) в сочетании с обычными колонками:

```csharp
var esq = new EntitySchemaQuery(UserConnection.EntitySchemaManager, "Contact");
esq.AddColumn("Name");
esq.AddColumn(esq.CreateAggregationFunction(AggregationTypeStrict.Count, "Name"));
var collection = esq.GetEntityCollection(UserConnection);
```

См. [Получение агрегированных данных с помощью оператора apply](../odata/veb-servis-odata-odata-4.md) (OData 4).

### Примеры агрегации

#### COUNT — количество контрагентов по городам

```csharp
public EntityCollection GetCountOfAccountByCity()
{
    var esq = new EntitySchemaQuery(UserConnection, "Account");
    esq.AddColumn(">City.Name");
    esq.AddColumn(esq.CreateAggregationFunction(AggregationTypeStrict.Count, "Id"));
    return esq.GetEntityCollection(UserConnection);
}
```

```sql
SELECT
  COALESCE("SysCityLcz"."Name", "City"."Name") "City.Name",
  COUNT("Account"."Id") "Count"
FROM "public"."Account" "Account"
  LEFT OUTER JOIN "public"."City" "City" ON ("City"."Id" = "Account"."CityId")
  LEFT OUTER JOIN "public"."SysCityLcz" "SysCityLcz"
    ON ("SysCityLcz"."RecordId" = "City"."Id" AND "SysCityLcz"."SysCultureId" = @P1)
GROUP BY COALESCE("SysCityLcz"."Name", "City"."Name")
```

#### SUM — общая сумма продаж по контрагентам

```csharp
public EntityCollection GetTotalSalesAmountByAccount()
{
    var esq = new EntitySchemaQuery(UserConnection, "Opportunity");
    esq.AddColumn("=Account.Name");
    esq.AddColumn(esq.CreateAggregationFunction(AggregationTypeStrict.Sum, "Amount"));
    return esq.GetEntityCollection(UserConnection);
}
```

```sql
SELECT "Account"."Name" "Account.Name", SUM("Opportunity"."Amount") "Sum"
FROM "public"."Opportunity" "Opportunity"
  INNER JOIN "public"."Account" "Account" ON ("Account"."Id" = "Opportunity"."AccountId")
GROUP BY "Account"."Name"
```

#### AVG — средняя сумма продаж

```csharp
public EntityCollection GetAverageSalesAmountByAccount()
{
    var esq = new EntitySchemaQuery(UserConnection, "Opportunity");
    esq.AddColumn("=Account.Name");
    esq.AddColumn(esq.CreateAggregationFunction(AggregationTypeStrict.Avg, "Amount"));
    return esq.GetEntityCollection(UserConnection);
}
```

```sql
SELECT "Account"."Name" "Account.Name", AVG("Opportunity"."Amount") "Avg"
FROM "public"."Opportunity" "Opportunity"
  INNER JOIN "public"."Account" "Account" ON ("Account"."Id" = "Opportunity"."AccountId")
GROUP BY "Account"."Name"
```

#### MIN — минимальный возраст по департаментам

```csharp
public EntityCollection GetMinimumEmployeeAgeByDepartment()
{
    var esq = new EntitySchemaQuery(UserConnection, "Contact");
    esq.AddColumn("=Department.Name");
    esq.AddColumn(esq.CreateAggregationFunction(AggregationTypeStrict.Min, "Age"));
    return esq.GetEntityCollection(UserConnection);
}
```

```sql
SELECT
  COALESCE("SysDepartmentLcz"."Name", "Department"."Name") "Department.Name",
  MIN("Contact"."Age") "Min"
FROM "public"."Contact" "Contact"
  INNER JOIN "public"."Department" "Department" ON ("Department"."Id" = "Contact"."DepartmentId")
  LEFT OUTER JOIN "public"."SysDepartmentLcz" "SysDepartmentLcz"
    ON ("SysDepartmentLcz"."RecordId" = "Department"."Id" AND "SysDepartmentLcz"."SysCultureId" = @P1)
GROUP BY COALESCE("SysDepartmentLcz"."Name", "Department"."Name")
```

#### MAX — максимальная сумма продаж

```csharp
public EntityCollection GetMaximumSalesAmountByAccount()
{
    var esq = new EntitySchemaQuery(UserConnection, "Opportunity");
    esq.AddColumn("=Account.Name");
    esq.AddColumn(esq.CreateAggregationFunction(AggregationTypeStrict.Max, "Amount"));
    return esq.GetEntityCollection(UserConnection);
}
```

```sql
SELECT "Account"."Name" "Account.Name", MAX("Opportunity"."Amount") "Max"
FROM "public"."Opportunity" "Opportunity"
  INNER JOIN "public"."Account" "Account" ON ("Account"."Id" = "Opportunity"."AccountId")
GROUP BY "Account"."Name"
```

## Связанные темы

- [Прямой доступ к данным](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) — классы Select, Insert, Update, Delete.
- [Класс EntitySchemaQuery](./klass-entityschemaquery-dannye.md) — API ESQ.
- [Класс Entity](./klass-entity.md) — CRUD и события.
- [Класс Filters](../opisanie-klassov-dataservice/klassy-filters-i-baseexpression-c.md) — условия фильтрации.
- [Класс EntitySchemaQueryOptions](./klass-entityschemaqueryoptions.md) — постраничный вывод.
- [Хранилища данных и кэш](../servernaya-razrabotka/keshirovanie.md) — Cache, CacheItemName.
