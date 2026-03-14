---
title: "Примеры добавления колонок в запрос"
description: "addColumn, агрегации, addParameterColumn, функции, макросы в EntitySchemaQuery."
keywords: [EntitySchemaQuery, addColumn, агрегация, addFunctionColumn, addMacrosColumn, DataValueType]
related_classes: [EntitySchemaQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Данные (клиент)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/dannye/primery-dobavleniya-kolonok-v-zapros/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Данные***

[↑ К оглавлению](../../INDEX.md)

# Примеры добавления колонок в запрос

> **Назначение:** способы добавления колонок в ESQ — схема, агрегации, константы, функции, макросы (см. Base/docs/reference/enums-constants.md — DataValueType).

Все колонки запроса — экземпляры `BPMSoft.EntityQueryColumn`. Способ добавления зависит от типа колонки.

## addColumn — колонка схемы

Корневая схема `Account`, колонка `PrimaryContact`.

```javascript
// Контекст: добавление колонки схемы и справочной связи.
// Предусловия: схема Account с колонкой PrimaryContact.
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Account"
});
esq.addColumn("PrimaryContact", "AccountContact");

// Результат: колонка с value/displayValue для PrimaryContact.
```

## addAggregationSchemaColumn — агрегация

Корневая схема `Activity`. Сумма длительности всех активностей:

```javascript
// Контекст: агрегация SUM по DurationInMinutes (см. enums-constants — AggregationType).
// Предусловия: схема Activity с колонкой DurationInMinutes.
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Activity"
});
esq.addAggregationSchemaColumn(
    "DurationInMinutes",
    BPMSoft.AggregationType.SUM,
    "ActivitiesDuration",
    BPMSoft.AggregationEvalType.ALL
);

// Результат: колонка ActivitiesDuration — сумма минут.
```

Количество уникальных записей:

```javascript
// Контекст: COUNT с DISTINCT по колонке.
esq.addAggregationSchemaColumn(
    "DurationInMinutes",
    BPMSoft.AggregationType.COUNT,
    "UniqueActivitiesCount",
    BPMSoft.AggregationEvalType.DISTINCT
);

// Результат: колонка UniqueActivitiesCount.
```

## addParameterColumn — константа

Добавляет фиксированное значение как колонку результата.

```javascript
// Контекст: колонка-константа с типом INTEGER (см. Base/docs/reference/enums-constants.md).
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Activity"
});
esq.addParameterColumn(
    "DurationInMinutes",
    BPMSoft.DataValueType.INTEGER,
    "DurationColumnName"
);

// Результат: в каждой строке результат — указанное значение.
```

## addFunctionColumn — функция

### LENGTH — размер бинарных данных

```javascript
// Контекст: размер бинарного поля Photo.Data (FunctionType.LENGTH).
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Contact"
});
esq.addFunctionColumn("Photo.Data", BPMSoft.FunctionType.LENGTH, "PhotoLength");

// Результат: колонка PhotoLength — размер в байтах.
```

### addDatePartFunctionColumn — часть даты

Извлечение месяца из даты создания:

```javascript
// Контекст: часть даты CreatedOn — месяц (DatePartType.MONTH).
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Contact"
});
esq.addDatePartFunctionColumn("CreatedOn", BPMSoft.DatePartType.MONTH, "CreatedMonth");

// Результат: колонка CreatedMonth (1–12).
```

### addMacrosColumn — макрос без параметров

Первичная отображаемая колонка схемы:

```javascript
// Контекст: макрос PRIMARY_DISPLAY_COLUMN схемы Contact.
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Contact"
});
esq.addMacrosColumn(BPMSoft.QueryMacrosType.PRIMARY_DISPLAY_COLUMN, "DisplayValue");

// Результат: колонка DisplayValue — значение первичной отображаемой колонки.
```

## Сводка методов

| Метод | Тип колонки | Пример использования |
|-------|-------------|---------------------|
| `addColumn` | Колонка схемы / связь | Имя, телефон, справочные поля |
| `addAggregationSchemaColumn` | Агрегация | COUNT, SUM, AVG, MIN, MAX |
| `addParameterColumn` | Константа | Фиксированное значение |
| `addFunctionColumn` | Функция | LENGTH, DATE_PART |
| `addDatePartFunctionColumn` | Часть даты | DAY, MONTH, YEAR |
| `addMacrosColumn` | Макрос | TODAY, CURRENT_USER |
| `addDatePeriodMacrosColumn` | Макрос + параметр | NEXT_N_DAYS, PREVIOUS_N_HOURS |

## Связанные темы

- [Операции с данными (front-end)](./operatsii-s-dannymi-front-end.md)
- [Примеры формирования путей к колонкам](./primery-formirovaniya-putey-k-kolonkam.md)
- [Примеры получения результатов запроса](./primery-polucheniya-rezultatov-zaprosa.md)
- [Примеры управления фильтрами в запросе](./primery-upravleniya-filtrami-v-zaprose.md)
- [Класс EntitySchemaQuery](./klass-entityschemaquery.md)
- [Класс DataManager](./klass-datamanager.md)
