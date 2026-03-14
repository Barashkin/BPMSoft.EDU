---
title: "Класс DataManager"
description: "Кэшируемое CRUD-хранилище на клиенте: dataStore, select, createItem, save."
keywords: [DataManager, dataStore, CRUD, DataManagerItem]
related_classes: [DataManager, DataManagerItem]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Данные (клиент)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/dannye/klass-datamanager/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Данные***

[↑ К оглавлению](../../INDEX.md)

# Класс DataManager

> **Назначение:** синглтон для кэшируемого хранилища данных на клиенте — чтение, создание, обновление, удаление и пакетное сохранение в БД.

**`BPMSoft.DataManager`** — синглтон, доступный через глобальный объект `BPMSoft`. Предоставляет кэшируемое хранилище `dataStore` для CRUD-операций на клиенте. В отличие от `EntitySchemaQuery`, который выполняет read-only запросы, `DataManager` поддерживает полный цикл: чтение, создание, обновление, удаление и пакетное сохранение.

## Архитектура

```
BPMSoft.DataManager (синглтон)
    └── dataStore: {
            SysModule: BPMSoft.Collection<DataManagerItem>,
            SysModuleEntity: BPMSoft.Collection<DataManagerItem>,
            Account: BPMSoft.Collection<DataManagerItem>,
            ...
        }
```

Каждая коллекция в `dataStore` соответствует загруженной схеме сущности. Записи представлены экземплярами `BPMSoft.DataManagerItem`.

## Свойства

| Свойство | Тип | Описание |
|----------|-----|----------|
| `dataStore` | `Object` | Хранилище коллекций данных, ключ — имя схемы |
| `itemClassName` | `String` | Класс записи: `"BPMSoft.DataManagerItem"` |

## Методы DataManager

### select(config, callback, scope)

Возвращает коллекцию из `dataStore` по имени схемы и фильтрам. Если данные не загружены — выполняет запрос к БД.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `config.entitySchemaName` | `String` | Имя схемы |
| `config.filters` | `BPMSoft.FilterGroup` | Фильтры (опционально) |
| `callback` | `Function` | `callback(collection)` |
| `scope` | `Object` | Контекст вызова |

### createItem(config, callback, scope)

Создаёт новый `DataManagerItem` по схеме и значениям колонок.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `config.entitySchemaName` | `String` | Имя схемы |
| `config.columnValues` | `Object` | `{ ColumnName: value, ... }` |
| `callback` | `Function` | `callback(item)` |
| `scope` | `Object` | Контекст вызова |

### addItem(item)

Добавляет `DataManagerItem` в коллекцию схемы в `dataStore`.

### findItem(entitySchemaName, id)

Возвращает `DataManagerItem` по имени схемы и `Id`. Возвращает `null`, если не найден.

### remove(item)

Помечает запись как `isDeleted`. Фактическое удаление из БД — при вызове `save()`.

### removeItem(item)

Немедленно удаляет запись из коллекции `dataStore` (без обращения к БД).

### update(config, callback, scope)

Обновляет запись по значению первичной колонки.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `config.entitySchemaName` | `String` | Имя схемы |
| `config.primaryColumnValue` | `String` | Id обновляемой записи |
| `config.columnValues` | `Object` | Новые значения колонок |
| `callback` | `Function` | Обратный вызов |
| `scope` | `Object` | Контекст |

### discardItem(item)

Откатывает все изменения записи, выполненные в текущей сессии `DataManager`.

### save(config, callback, scope)

Сохраняет в БД все изменения (создание, обновление, удаление) для указанных схем.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `config.entitySchemaNames` | `String[]` | Имена схем для сохранения. Если пусто — сохраняются все |
| `callback` | `Function` | `callback(response)`, `response.success: Boolean` |
| `scope` | `Object` | Контекст |

## Класс DataManagerItem

Элемент коллекции `dataStore`. Обёртка над записью БД.

### Свойства

| Свойство | Тип | Описание |
|----------|-----|----------|
| `viewModel` | `BPMSoft.BaseViewModel` | Объектная проекция записи |

### Методы

| Метод | Возврат | Описание |
|-------|---------|----------|
| `getColumnValue(name)` | `Mixed` | Значение колонки |
| `setColumnValue(name, value)` | — | Установка значения |
| `getValues()` | `Object` | Все значения колонок |
| `remove()` | — | Пометить `isDeleted` |
| `discard()` | — | Откатить изменения |
| `save(callback, scope)` | — | Сохранить запись в БД |
| `getIsNew()` | `Boolean` | Запись новая? |
| `getIsChanged()` | `Boolean` | Запись изменена? |

## Примеры

### Чтение записей

```javascript
// Контекст: выборка коллекции Account из dataStore или загрузка из БД.
// Предусловия: схема Account.
BPMSoft.DataManager.select({
    entitySchemaName: "Account",
    isDistinct: true
}, function(collection) {
    collection.each(function(item) {
        BPMSoft.DataManager.addItem(item);
    });
}, this);

// Результат: callback получает collection — BPMSoft.Collection записей.
```

### Создание записи

```javascript
// Контекст: создание нового DataManagerItem для Account.
BPMSoft.DataManager.createItem({
    entitySchemaName: "Account",
    columnValues: {
        Id: "00000000-0000-0000-0000-000000000001",
        Name: "New name"
    }
}, function(item) {
    BPMSoft.DataManager.addItem(item);
}, this);

// Результат: callback получает item — новый DataManagerItem, его можно добавить через addItem.
```

### Обновление колонки

```javascript
// Контекст: изменение значения колонки у найденной записи (без сохранения в БД до save).
var item = BPMSoft.DataManager.findItem("Account",
    "00000000-0000-0000-0000-000000000001");
item.setColumnValue("Name", "Updated name");
```

### Пометка на удаление

```javascript
BPMSoft.DataManager.remove({
    entitySchemaName: "Account",
    primaryColumnValue: "00000000-0000-0000-0000-000000000001"
}, function() {}, this);
```

### Откат изменений

```javascript
var item = BPMSoft.DataManager.findItem("Account",
    "00000000-0000-0000-0000-000000000001");
BPMSoft.DataManager.discardItem(item);
```

### Сохранение в БД

```javascript
BPMSoft.DataManager.save({
    entitySchemaNames: ["Account"]
}, function() {}, this);
```

### Создание + сохранение (полный цикл)

```javascript
BPMSoft.DataManager.createItem({
    entitySchemaName: "Account",
    columnValues: {
        Id: BPMSoft.generateGUID(),
        Name: "New account"
    }
}, function(item) {
    BPMSoft.DataManager.addItem(item);
    BPMSoft.DataManager.save({
        entitySchemaNames: ["Account"]
    }, function(response) {
        if (response.success) {
            BPMSoft.showInformation("Сохранено");
        } else {
            BPMSoft.showErrorMessage("Ошибка:", response.errorInfo);
        }
    }, this);
}, this);
```

## Связанные темы

- [Операции с данными (front-end)](./operatsii-s-dannymi-front-end.md)
- [Класс EntitySchemaQuery](./klass-entityschemaquery.md)
- [Примеры формирования путей к колонкам](./primery-formirovaniya-putey-k-kolonkam.md)
- [Примеры добавления колонок в запрос](./primery-dobavleniya-kolonok-v-zapros.md)
- [Примеры получения результатов запроса](./primery-polucheniya-rezultatov-zaprosa.md)
- [Примеры управления фильтрами в запросе](./primery-upravleniya-filtrami-v-zaprose.md)
