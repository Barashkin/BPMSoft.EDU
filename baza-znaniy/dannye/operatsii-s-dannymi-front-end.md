---
title: "Операции с данными (front-end)"
description: "Обзор EntitySchemaQuery и DataManager: чтение данных и CRUD на клиенте."
keywords: [EntitySchemaQuery, DataManager, ESQ, данные, клиент, CRUD]
related_classes: [EntitySchemaQuery, DataManager]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Данные (клиент)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/dannye/operatsii-s-dannymi-front-end/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Данные***

[↑ К оглавлению](../../INDEX.md)

# Операции с данными (front-end)

> **Назначение:** обзор двух основных механизмов работы с данными на клиенте — ESQ для read-only запросов и DataManager для кэшируемого CRUD.

Клиентская часть BPMSoft использует класс **`BPMSoft.EntitySchemaQuery`** (ESQ) для чтения данных из БД. Это клиентский аналог серверного `EntitySchemaQuery` (`BPMSoft.Core.Entities`), работающий асинхронно через REST API.

Для CRUD-операций через кэшируемое хранилище используется **`BPMSoft.DataManager`** — синглтон, доступный через глобальный объект `BPMSoft`.

## Ключевые особенности ESQ

- **Учёт прав доступа** — результат запроса автоматически фильтруется правами текущего пользователя (администрируемые объекты).
- **Кэширование** — поддержка кэша часто выполняемых запросов для снижения нагрузки на сервер.
- **Типизация** — колонки и фильтры строго типизированы через `BPMSoft.DataValueType`.

## Алгоритм работы с ESQ

```javascript
// Контекст: минимальный цикл — создание ESQ, колонки, фильтр, выполнение.
// Предусловия: схемы Contact, Account с связью Account, City с связью City.
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Contact"
});

// 2. Добавление колонок
esq.addColumn("Name");
esq.addColumn("Phone");
esq.addColumn("Account.Name", "AccountName");    // прямая связь

// 3. Создание и добавление фильтров
var filter = esq.createColumnFilterWithParameter(
    BPMSoft.ComparisonType.EQUAL, "City.Name", "Москва"
);
esq.filters.addItem(filter);

// 4. Выполнение запроса
esq.getEntityCollection(function(result) {
    if (!result.success) return;
    result.collection.each(function(item) {
        console.log(item.get("Name"), item.get("AccountName"));
    });
}, this);

// Результат: result.collection с полями Name, Phone, AccountName.
```

Генерируемый SQL:

```sql
SELECT c.[Name], c.[Phone], a.[Name] AS [AccountName]
FROM [Contact] c
LEFT JOIN [Account] a ON a.[Id] = c.[AccountId]
WHERE city.[Name] = N'Москва'
```

## Формирование путей к колонкам

Корневая схема задаёт таблицу-источник (`FROM`). Пути к колонкам строятся относительно неё.

### Прямые связи (forward lookup)

Шаблон: `СправочнаяКолонка.КолонкаСвязаннойСхемы`

```javascript
esq.addColumn("Type.Name", "TypeName");             // Account → AccountType.Name
esq.addColumn("PrimaryContact.City.Name", "City");  // Account → Contact → City.Name
```

При добавлении справочной колонки без точки (например `"Type"`) результат содержит `value` (Id) и `displayValue` (Name) — дополнительный JOIN не требуется.

### Обратные связи (reverse lookup)

Шаблон: `[Схема:КолонкаСвязи:КолонкаКорневой].Колонка`

```javascript
esq.addColumn("[Contact:Id:PrimaryContact].Name", "ContactName");
esq.addColumn("[Contact:Id:PrimaryContact].[City:Id:City].Name", "ContactCity");
```

Псевдоним (`columnAlias`) **обязателен** для колонок по связям — без него данные в результат не попадут.

![Рисунок 1 — Схема с прямой связью](../../media/upload/bnxtpio2yjaiqp35vfzqmih70h6d9kcz.png)

![Рисунок 2 — Схема с обратной связью](../../media/upload/a8g4yw7o5tm49ddtqdsme0t4fd3piq36.png)

## Колонки запроса

Все колонки представляют экземпляры `BPMSoft.EntityQueryColumn` со свойствами: заголовок, псевдоним, признаки использования, порядок сортировки.

| Метод | Назначение |
|-------|-----------|
| `addColumn(path, alias)` | Колонка схемы или справочной связи |
| `addAggregationSchemaColumn(path, type, alias, evalType)` | Агрегация: COUNT, SUM, AVG, MIN, MAX |
| `addFunctionColumn(path, funcType, alias)` | Функция: LENGTH, DATE_PART, MACROS и др. |
| `addParameterColumn(value, dataType, alias)` | Константное значение как колонка |
| `addMacrosColumn(macrosType, alias)` | Макрос без параметров: TODAY, CURRENT_USER и др. |
| `addDatePartFunctionColumn(path, partType, alias)` | Извлечение части даты: DAY, MONTH, YEAR и т.д. |

См. [Класс EntitySchemaQuery](./klass-entityschemaquery.md).

## Фильтры

Фильтр — предикат SQL-оператора `WHERE`. Коллекция `esq.filters` (`BPMSoft.FilterGroup`) объединяет фильтры логическим оператором (по умолчанию `AND`).

### Основные методы создания фильтров

| Метод | SQL-аналог |
|-------|-----------|
| `createColumnFilterWithParameter(cmp, path, value)` | `column CMP value` |
| `createColumnBetweenFilterWithParameters(path, from, to)` | `column BETWEEN from AND to` |
| `createColumnInFilterWithParameters(path, values)` | `column IN (...)` |
| `createColumnIsNullFilter(path)` | `column IS NULL` |
| `createColumnIsNotNullFilter(path)` | `column IS NOT NULL` |
| `createExistsFilter(path)` | `EXISTS (SELECT ...)` |
| `createFilter(cmp, leftPath, rightPath)` | Сравнение двух колонок |

### Управление фильтрами

```javascript
// Логика ИЛИ (OR) вместо И (AND)
esq.filters.logicalOperation = BPMSoft.LogicalOperatorType.OR;

// Вложенная группа с другой логикой
var subGroup = esq.createFilterGroup();
subGroup.logicalOperation = BPMSoft.LogicalOperatorType.AND;
subGroup.addItem(filter1);
subGroup.addItem(filter2);
esq.filters.addItem(subGroup);

// Временное отключение фильтра без удаления
filter.isEnabled = false;
```

Пути к колонкам в фильтрах строятся по тем же правилам, что и в `addColumn`.

## Выполнение запроса

| Метод | Назначение |
|-------|-----------|
| `getEntity(id, callback, scope)` | Одна запись по первичному ключу |
| `getEntityCollection(callback, scope)` | Коллекция записей по фильтрам |
| `execute(callback, scope)` | Низкоуровневое выполнение |
| `abortQuery()` | Отмена текущего запроса |

Все методы асинхронные — результат передаётся в `callback(result)`:
- `result.success` — флаг успешности
- `result.entity` — объект записи (для `getEntity`)
- `result.collection` — коллекция `BPMSoft.Collection` (для `getEntityCollection`)

### Чтение значений из результата

```javascript
var name = entity.get("Name");                          // строковое значение
var type = entity.get("Type");                          // { value: Guid, displayValue: "..." }
var count = result.collection.getCount();               // количество записей
result.collection.each(function(item) { ... });         // итерация
var first = result.collection.getByIndex(0);            // по индексу
```

## Связанные темы

- [Класс EntitySchemaQuery](./klass-entityschemaquery.md)
- [Класс DataManager](./klass-datamanager.md)
- [Примеры формирования путей к колонкам](./primery-formirovaniya-putey-k-kolonkam.md)
- [Примеры добавления колонок в запрос](./primery-dobavleniya-kolonok-v-zapros.md)
- [Примеры получения результатов запроса](./primery-polucheniya-rezultatov-zaprosa.md)
- [Примеры управления фильтрами в запросе](./primery-upravleniya-filtrami-v-zaprose.md)
