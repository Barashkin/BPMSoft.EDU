---
title: "Свойство attributes"
description: "Атрибуты клиентской схемы: dataValueType, type, value, caption, isRequired, dependencies, lookupListConfig."
keywords: [attributes, dataValueType, ViewModelColumnType, lookupListConfig, dependencies]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Схемы"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/skhemy/svoystvo-attributes/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Схемы***

[↑ К оглавлению](../../INDEX.md)

# Свойство attributes

> **Назначение:** свойство attributes задаёт атрибуты (реактивные свойства) модели представления; тип данных определяет генерацию представления (BPMSoft.DataValueType). См. Base/docs/client/modules.md.

## Основные свойства

### dataValueType

Тип данных атрибута — одно из значений **BPMSoft.DataValueType** (GUID, TEXT, INTEGER, FLOAT, MONEY, DATE_TIME, DATE, TIME, LOOKUP, ENUM, BOOLEAN, BLOB, IMAGE, CUSTOM_OBJECT, IMAGELOOKUP, COLLECTION, COLOR, LOCALIZABLE_STRING, ENTITY, ENTITY_COLLECTION и др.).

### type

Тип колонки в BaseViewModel — **BPMSoft.ViewModelColumnType**: ENTITY_COLUMN (0), CALCULATED_COLUMN (1), VIRTUAL_COLUMN (2), RESOURCE_COLUMN (3). Необязателен.

### value

Значение при инициализации; может быть числом, строкой, логическим. Для ссылочных типов — инициализация соответствующими методами.

```javascript
attributes: {
    "NameAttribute": {
        "dataValueType": this.BPMSoft.DataValueType.TEXT,
        "type": this.BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN,
        "value": "NameValue"
    }
}
```

## Дополнительные свойства

- **caption** — заголовок.
- **isRequired** — обязательность заполнения.
- **dependencies** — зависимость атрибута от других (вычисляемые поля). Подробнее: [«Поле»](../pole/pole.md).
- **lookupListConfig** — конфигурация справочного поля (опционально). См. [«Поле»](../pole/pole.md).

**lookupListConfig:** columns, orders, filter (метод, возвращающий BPMSoft.BaseFilter; нельзя использовать вместе с filters), filters (массив методов, возвращающих BPMSoft.FilterGroup).

Пример с caption, isRequired, lookupListConfig, dependencies:

```javascript
attributes: {
    "Contact": {
        "caption": { "bindTo": "Resources.Strings.Contact" },
        "isRequired": true
    },
    "Language": {
        lookupListConfig: {
            columns: ["CreatedAt"],
            orders: [{ columnPath: "CreatedAt" }],
            filter: function() {
                return BPMSoft.createColumnFilterWithParameter(BPMSoft.ComparisonType.EQUAL, "IsUsed", 1);
            }
        }
    },
    "Result": {
        lookupListConfig: {
            filters: [
                function() {
                    var type = this.get("ActivityCategory");
                    var filterGroup = Ext.create("BPMSoft.FilterGroup");
                    filterGroup.add("ActivityCategory",
                        BPMSoft.createColumnFilterWithParameter(
                            BPMSoft.ComparisonType.EQUAL,
                            "[ActivityCategoryResultEntry:ActivityResult].ActivityCategory",
                            type.value));
                    return filterGroup;
                }
            ]
        }
    },
    "Status": {
        "isRequired": true,
        lookupListConfig: { columns: ["Finish"] },
        dependencies: [{
            columns: ["Status"],
            methodName: "onStatusChanged"
        }]
    }
},
methods: {
    onStatusChanged: function() {
        let status = this.get("Status");
        if (status && !status.Finish) {
            this.set("Result", null);
        }
    }
}
```

## Связанные темы

- [Клиентская схема](./klientskaya-skhema.md)
- [Массив модификаций diff](./massiv-modifikatsiy-diff.md)
- [Пример использования свойства diff](./primer-ispolzovaniya-svoystva-diff.md)
- [Переопределить метод миксина](./pereopredelit-metod-miksina.md)
- [Пример использования механизма alias при многократном замещении схемы](./primer-ispolzovaniya-mekhanizma-alias-pri-mnogokratnom-zameshchenii-skhemy.md)
- [Примеры объявления методов](./primery-obyavleniya-metodov.md)
- [Бизнес-правила в клиентской схеме](./svoystva-rules-i-businessrules-.md)
- [Свойство messages](./svoystvo-messages.md)
