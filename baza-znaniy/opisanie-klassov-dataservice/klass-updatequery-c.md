---
title: "Класс UpdateQuery (C#)"
description: "Контракт DataService для обновления записей: POST /DataService/json/reply/UpdateQuery."
keywords: [UpdateQuery, DataService, обновление, REST]
related_classes: [UpdateQuery, BaseQuery, Filters]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Описание классов DataService"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/opisanie-klassov-dataservice/klass-updatequery-c/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Описание классов DataService***

[↑ К оглавлению](../../INDEX.md)

# Класс UpdateQuery

> **Назначение:** контракт DataService для обновления записей. Отправляется POST-запросом. Сборка: `BPMSoft.Nui.ServiceModel.dll`, наследование: `BaseQuery` → `UpdateQuery`.

## Endpoint

| Платформа | URL |
|-----------|-----|
| .NET 8 | `POST /DataService/json/reply/UpdateQuery` |
| .NET Framework | `POST /0/DataService/json/reply/UpdateQuery` |

Поддерживаемые форматы: JSON, XML, HTML, CSV, JSV.

Требует заголовок `BPMCSRF` ([аутентификация](../polzovateli-i-dostup/autentifikatsiya.md)).

## Свойства

| Свойство | Тип | Обяз. | Описание |
|----------|-----|-------|----------|
| `RootSchemaName` | `string` | Да | Имя схемы сущности |
| `ColumnValues` | `ColumnValues` | Да | Новые значения колонок: `{ "Items": { "ColName": ColumnExpression } }` |
| `Filters` | `Filters` | — | Фильтры (WHERE). См. [Filters и BaseExpression](./klassy-filters-i-baseexpression-c.md) |
| `IsForceUpdate` | `bool` | — | Принудительное сохранение, даже если значения не изменились |
| `IsUpsert` | `bool` | — | INSERT при отсутствии записи (upsert-семантика) |
| `QueryId` | `string` | — | Идентификатор запроса |
| `QueryKind` | `QueryKind` | — | `General` (по умолчанию) или `Limited` |
| `QueryType` | `QueryType` | — | `Select` / `Update` / `Delete` |
| `IncludeProcessExecutionData` | `bool` | — | Включить данные о выполнении процессов в ответ |

## Пример

SQL-эквивалент:

```sql
UPDATE [Account]
SET [Name] = N'Новая компания'
WHERE [Name] = N'Тестовая компания'
```

Тело POST-запроса:

```json
{
    "RootSchemaName": "Account",
    "QueryType": 1,
    "ColumnValues": {
        "Items": {
            "Name": {
                "ExpressionType": 2,
                "Parameter": {
                    "DataValueType": 1,
                    "Value": "Новая компания"
                }
            }
        }
    },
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
- [DeleteQuery](./klass-deletequery-c.md)
- [BatchQuery](./klass-batchquery-c.md)
