---
title: "Примеры получения результатов запроса"
description: "getEntity, getEntityCollection, агрегация COUNT и работа с результатом ESQ."
keywords: [EntitySchemaQuery, getEntity, getEntityCollection, агрегация, callback]
related_classes: [EntitySchemaQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Данные (клиент)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/dannye/primery-polucheniya-rezultatov-zaprosa/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Данные***

[↑ К оглавлению](../../INDEX.md)

# Примеры получения результатов запроса

> **Назначение:** получение одной записи по Id, коллекции по фильтрам и агрегированных значений через ESQ; все методы асинхронные.

Все методы выполнения асинхронные. Результат передаётся в `callback(result)`:
- `result.success` — флаг успешности
- `result.entity` — одна запись (для `getEntity`)
- `result.collection` — `BPMSoft.Collection` (для `getEntityCollection` / `execute`)

## getEntity — одна запись по Id

Получение имени основного контакта контрагента по первичному ключу:

```javascript
// Контекст: одна запись Account по Id, колонка PrimaryContact.Name.
// Предусловия: recordId — Id контрагента, схема Account с PrimaryContact.
var recordId = this.get("Id");
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Account"
});
esq.addColumn("PrimaryContact.Name", "PrimaryContactName");

esq.getEntity(recordId, function(result) {
    if (!result.success) {
        BPMSoft.showErrorMessage("Ошибка запроса данных");
        return;
    }
    var contactName = result.entity.get("PrimaryContactName");
    BPMSoft.showInformation(contactName);
}, this);

// Результат: result.entity с полем PrimaryContactName; при ошибке — result.success === false.
```

![Рисунок 1 — Пример получения результата запроса](../../media/upload/bx9so725ognpv6hzajth0z4cw3lw6v6a.png)

Справочные значения через `get()` возвращают объект:

```javascript
var type = entity.get("Type");
// type.value       — Guid (Id записи справочника)
// type.displayValue — отображаемое название
```

## getEntityCollection — коллекция записей

Получение всех контрагентов и подсчёт количества:

```javascript
// Контекст: все записи Account без фильтров, подсчёт через getCount().
// Предусловия: схема Account.
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Account"
});

esq.getEntityCollection(function(result) {
    if (!result.success) {
        BPMSoft.showErrorMessage("Ошибка запроса данных");
        return;
    }
    BPMSoft.showInformation("Количество: " + result.collection.getCount());
}, this);

// Результат: result.collection — BPMSoft.Collection записей Account.
```

![](../../media/upload/bhj2368bqpqicxa66dbdha254jmpllrb.png)

Итерация по коллекции:

```javascript
result.collection.each(function(item) {
    var name = item.get("Name");
    var phone = item.get("Phone");
});
```

Доступ по индексу:

```javascript
var first = result.collection.getByIndex(0);
```

## Агрегация — COUNT через getEntityCollection

Подсчёт записей через агрегирующую колонку (возвращает коллекцию из одной записи):

```javascript
// Контекст: подсчёт количества записей Account через агрегацию COUNT.
// Предусловия: схема Account.
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Account"
});
esq.addAggregationSchemaColumn("Id", BPMSoft.AggregationType.COUNT, "Count");

esq.getEntityCollection(function(response) {
    if (!response.success) return;
    var count = response.collection.getByIndex(0).get("Count");
    BPMSoft.showInformation("Контрагентов: " + count);
}, this);

// Результат: коллекция из одной записи с полем Count (см. Base/docs/reference/enums-constants.md — AggregationType).
```

![Рисунок 3 — Пример получения количества записей через агрегирующую колонку](../../media/upload/tysga9i2ibataqvdnkfxuan48wywhwdb.png)

## Связанные темы

- [Операции с данными (front-end)](./operatsii-s-dannymi-front-end.md)
- [Примеры формирования путей к колонкам](./primery-formirovaniya-putey-k-kolonkam.md)
- [Примеры добавления колонок в запрос](./primery-dobavleniya-kolonok-v-zapros.md)
- [Примеры управления фильтрами в запросе](./primery-upravleniya-filtrami-v-zaprose.md)
- [Класс EntitySchemaQuery](./klass-entityschemaquery.md)
- [Класс DataManager](./klass-datamanager.md)
