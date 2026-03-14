---
title: "Класс DeleteQuery (C#)"
description: "Контракт DataService для удаления записей: POST /DataService/json/reply/DeleteQuery."
keywords: [DeleteQuery, DataService, удаление, REST]
related_classes: [DeleteQuery, BaseQuery, Filters]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Описание классов DataService"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/opisanie-klassov-dataservice/klass-deletequery-c/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Описание классов DataService***

[↑ К оглавлению](../../INDEX.md)

# Класс DeleteQuery

> **Назначение:** контракт DataService для удаления записей. Отправляется POST-запросом. Сборка: `BPMSoft.Nui.ServiceModel.dll`, наследование: `BaseQuery` → `DeleteQuery`.

## Endpoint

| Платформа | URL |
|-----------|-----|
| .NET 8 | `POST /DataService/json/reply/DeleteQuery` |
| .NET Framework | `POST /0/DataService/json/reply/DeleteQuery` |

Поддерживаемые форматы: JSON, XML, HTML, CSV, JSV.

Требует заголовок `BPMCSRF` ([аутентификация](../polzovateli-i-dostup/autentifikatsiya.md)).

## Свойства

| Свойство | Тип | Обяз. | Описание |
|----------|-----|-------|----------|
| `RootSchemaName` | `string` | Да | Имя схемы сущности |
| `Filters` | `Filters` | — | Фильтры (WHERE). Без фильтра удаляются **все** записи. См. [Filters и BaseExpression](./klassy-filters-i-baseexpression-c.md) |
| `QueryId` | `string` | — | Идентификатор запроса |
| `QueryKind` | `QueryKind` | — | `General` (по умолчанию) или `Limited` |
| `QueryType` | `QueryType` | — | `Select` / `Update` / `Delete` |
| `IncludeProcessExecutionData` | `bool` | — | Включить данные о выполнении процессов в ответ |

## Пример

SQL-эквивалент:

```sql
DELETE FROM [Account]
WHERE [Name] = N'Тестовая компания'
```

Тело POST-запроса:

```json
{
    "RootSchemaName": "Account",
    "QueryType": 2,
    "Filters": {
        "FilterType": 6,
        "IsEnabled": true,
        "Items": {
            "FilterByName": {
                "FilterType": 1,
                "ComparisonType": 3,
                "IsEnabled": true,
                "LeftExpression": {
                    "ExpressionType": 0,
                    "ColumnPath": "Name"
                },
                "RightExpression": {
                    "ExpressionType": 2,
                    "Parameter": {
                        "DataValueType": 1,
                        "Value": "Тестовая компания"
                    }
                }
            }
        }
    }
}
```

## Связанные темы

- [Filters и BaseExpression](./klassy-filters-i-baseexpression-c.md)
- [SelectQuery](./klass-selectquery-c.md)
- [InsertQuery](./klass-insertquery-c.md)
- [UpdateQuery](./klass-updatequery-c.md)
- [BatchQuery](./klass-batchquery-c.md)
