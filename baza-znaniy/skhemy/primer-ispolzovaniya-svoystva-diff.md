---
title: "Пример использования свойства diff"
description: "Операции merge, insert, remove, move и set в массиве diff для изменения UI схемы."
keywords: [diff, merge, insert, remove, move, set, SCHEMA_DIFF]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Схемы"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/skhemy/primer-ispolzovaniya-svoystva-diff/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Схемы***

[↑ К оглавлению](../../INDEX.md)

# Пример использования свойства diff

> **Назначение:** показать операции над элементами свойства diff — изменение объекта (merge), добавление (insert), удаление (remove), перемещение (move) и изменение видимости (set).

## Пример 1. Изменение объекта (merge)

В **operation** задаётся «merge», в **name** — имя изменяемого объекта.

```javascript
diff: /**SCHEMA_DIFF*/[{
    "operation": "merge",
    "name": "Detail",
    "values": {
        "classes": {"wrapClass": ["detail", "grid-detail"]}
    }
}]/**SCHEMA_DIFF*/
```

## Пример 2. Добавление объектов (insert)

**operation**: «insert»; указываются **name**, **parentName**, **propertyName** (например, базовый контейнер страницы).

```javascript
diff: /**SCHEMA_DIFF*/[
    {
        "operation": "insert",
        "name": "CardContentContainer",
        "parentName": "CardContentWrapper",
        "propertyName": "items",
        "values": {
            "itemType": BPMSoft.ViewItemType.CONTAINER,
            "items": []
        }
    },
    {
        "operation": "insert",
        "name": "HeaderContainer",
        "parentName": "CardContentContainer",
        "propertyName": "items",
        "values": {
            "itemType": BPMSoft.ViewItemType.CONTAINER,
            "wrapClass": ["header-container-margin-bottom"],
            "items": []
        }
    }
]/**SCHEMA_DIFF*/
```

## Пример 3. Удаление объекта (remove)

**operation**: «remove», **name** — имя удаляемого объекта.

```javascript
diff: /**SCHEMA_DIFF*/[{
    "operation": "remove",
    "name": "Recepient"
}]/**SCHEMA_DIFF*/
```

## Пример 4. Перемещение объектов (move)

**operation**: «move»; **name**, **parentName**, **propertyName**, **index** — порядок отображения.

```javascript
diff: /**SCHEMA_DIFF*/[
    {
        "operation": "move",
        "name": "DashboardTab",
        "parentName": "Tabs",
        "propertyName": "tabs",
        "index": 0
    },
    {
        "operation": "move",
        "name": "CallMessageTab",
        "parentName": "Tabs",
        "propertyName": "tabs",
        "index": 1
    }
]/**SCHEMA_DIFF*/
```

## Пример 5. Изменение видимости (set)

**operation**: «set»; в **values.visible** — логическое значение или привязка к атрибуту. Подробнее: [Массив модификаций diff](./massiv-modifikatsiy-diff.md).

```javascript
diff: /**SCHEMA_DIFF*/[
    {
        "operation": "set",
        "name": "DashboardTab",
        "values": {
            "visible": false
        }
    },
    {
        "operation": "set",
        "name": "NotesAndFilesTab",
        "values": {
            "visible": false
        }
    }
]/**SCHEMA_DIFF*/
```

## Связанные темы

- [Клиентская схема](./klientskaya-skhema.md)
- [Массив модификаций diff](./massiv-modifikatsiy-diff.md)
- [Переопределить метод миксина](./pereopredelit-metod-miksina.md)
- [Пример использования механизма alias при многократном замещении схемы](./primer-ispolzovaniya-mekhanizma-alias-pri-mnogokratnom-zameshchenii-skhemy.md)
- [Примеры объявления методов](./primery-obyavleniya-metodov.md)
- [Бизнес-правила в клиентской схеме](./svoystva-rules-i-businessrules-.md)
- [Свойство attributes](./svoystvo-attributes.md)
- [Свойство messages](./svoystvo-messages.md)
