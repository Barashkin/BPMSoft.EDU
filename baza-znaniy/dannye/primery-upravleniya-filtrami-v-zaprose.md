---
title: "Примеры управления фильтрами в запросе"
description: "OR/AND-фильтрация, IS NULL, BETWEEN, вложенные группы фильтров в EntitySchemaQuery."
keywords: [EntitySchemaQuery, фильтры, OR, BETWEEN, IS NULL, FilterGroup]
related_classes: [EntitySchemaQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Данные (клиент)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/dannye/primery-upravleniya-filtrami-v-zaprose/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Данные***

[↑ К оглавлению](../../INDEX.md)

# Примеры управления фильтрами в запросе

> **Назначение:** иллюстрация построения сложных условий в ESQ — логика OR/AND, отключение фильтра, вложенные группы.

## OR-фильтрация с отключением фильтра

Контакты из России или Беларуси. Второй фильтр затем отключается через `isEnabled`:

```javascript
// Контекст: выборка контактов по стране (OR), затем отключение одного фильтра.
// Предусловия: схема Contact с колонкой Country.Name.
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Contact"
});
esq.addColumn("Name");
esq.addColumn("Country.Name", "CountryName");

var filterRussia = esq.createColumnFilterWithParameter(
    BPMSoft.ComparisonType.EQUAL, "Country.Name", "Россия"
);
var filterBelarus = esq.createColumnFilterWithParameter(
    BPMSoft.ComparisonType.EQUAL, "Country.Name", "Беларусь"
);

// OR вместо AND
esq.filters.logicalOperation = BPMSoft.LogicalOperatorType.OR;
esq.filters.addItem(filterRussia);
esq.filters.addItem(filterBelarus);

// Первый запрос: WHERE Country = 'Россия' OR Country = 'Беларусь'
esq.getEntityCollection(function(result) {
    if (result.success) {
        result.collection.each(function(item) { /* ... */ });
    }
}, this);

// Отключение второго фильтра без удаления из коллекции
filterBelarus.isEnabled = false;

// Повторный запрос: WHERE Country = 'Россия'
esq.getEntityCollection(function(result) {
    if (result.success) {
        result.collection.each(function(item) { /* ... */ });
    }
}, this);

// Результат: первый запрос — Россия или Беларусь; второй — только Россия.
```

## IS NULL + BETWEEN

Контакты без указанной страны, рождённые в 1970–1980:

```javascript
// Контекст: комбинация IS NULL по Country и BETWEEN по BirthDate.
// Предусловия: схема Contact с колонками Country, BirthDate.
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Contact"
});
esq.addColumn("Name");
esq.addColumn("Country.Name", "CountryName");

var nullFilter = esq.createColumnIsNullFilter("Country");

var dateFrom = new Date(1970, 0, 1);
var dateTo = new Date(1980, 0, 1);
var dateFilter = esq.createColumnBetweenFilterWithParameters(
    "BirthDate", dateFrom, dateTo
);

// AND (по умолчанию)
esq.filters.addItem(nullFilter);
esq.filters.addItem(dateFilter);

esq.getEntityCollection(function(result) {
    if (result.success) {
        result.collection.each(function(item) { /* ... */ });
    }
}, this);

// Результат: коллекция контактов без страны, с датой рождения в указанном диапазоне.
```

Генерируемый SQL (упрощённо):

```sql
-- Результат: выборка по двум условиям в AND.
SELECT [Name], country.[Name]
FROM [Contact]
LEFT JOIN [Country] country ON ...
WHERE [CountryId] IS NULL
  AND [BirthDate] BETWEEN '1970-01-01' AND '1980-01-01'
```

## Вложенные группы фильтров

Для сложных условий используется `createFilterGroup()`:

```javascript
// Контекст: условие Age >= 18 AND (City = Москва OR City = Санкт-Петербург).
// Предусловия: схема Contact с колонками Age, City.Name.
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Contact"
});
esq.addColumn("Name");

// Группа 1: City = 'Москва' OR City = 'Санкт-Петербург'
var cityGroup = esq.createFilterGroup();
cityGroup.logicalOperation = BPMSoft.LogicalOperatorType.OR;
cityGroup.addItem(esq.createColumnFilterWithParameter(
    BPMSoft.ComparisonType.EQUAL, "City.Name", "Москва"
));
cityGroup.addItem(esq.createColumnFilterWithParameter(
    BPMSoft.ComparisonType.EQUAL, "City.Name", "Санкт-Петербург"
));

// Основной фильтр: Age >= 18 AND (City = 'Москва' OR City = 'СПб')
esq.filters.addItem(esq.createColumnFilterWithParameter(
    BPMSoft.ComparisonType.GREATER_OR_EQUAL, "Age", 18
));
esq.filters.addItem(cityGroup);

esq.getEntityCollection(function(result) { /* ... */ }, this);

// Результат: коллекция контактов, удовлетворяющих составному условию.
```

## Связанные темы

- [Операции с данными (front-end)](./operatsii-s-dannymi-front-end.md)
- [Примеры формирования путей к колонкам](./primery-formirovaniya-putey-k-kolonkam.md)
- [Примеры добавления колонок в запрос](./primery-dobavleniya-kolonok-v-zapros.md)
- [Примеры получения результатов запроса](./primery-polucheniya-rezultatov-zaprosa.md)
- [Класс EntitySchemaQuery](./klass-entityschemaquery.md)
- [Класс DataManager](./klass-datamanager.md)
