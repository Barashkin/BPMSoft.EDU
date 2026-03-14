---
title: "Класс InsertQuery (C#)"
description: "Контракт DataService для создания записей: POST /DataService/json/reply/InsertQuery."
keywords: [InsertQuery, DataService, создание, REST]
related_classes: [InsertQuery, BaseQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Описание классов DataService"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/opisanie-klassov-dataservice/klass-insertquery-c/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Описание классов DataService***

[↑ К оглавлению](../../INDEX.md)

# Класс InsertQuery

> **Назначение:** контракт DataService для создания записей. Отправляется POST-запросом. Сборка: `BPMSoft.Nui.ServiceModel.dll`, наследование: `BaseQuery` → `InsertQuery`.

## Endpoint

| Платформа | URL |
|-----------|-----|
| .NET 8 | `POST /DataService/json/reply/InsertQuery` |
| .NET Framework | `POST /0/DataService/json/reply/InsertQuery` |

Поддерживаемые форматы: JSON, XML, HTML, CSV, JSV.

Требует заголовок `BPMCSRF` ([аутентификация](../polzovateli-i-dostup/autentifikatsiya.md)).

## Свойства

| Свойство | Тип | Обяз. | Описание |
|----------|-----|-------|----------|
| `RootSchemaName` | `string` | Да | Имя схемы сущности |
| `ColumnValues` | `ColumnValues` | Да | Значения колонок: `{ "Items": { "ColName": ColumnExpression } }` |
| `QueryId` | `string` | — | Идентификатор запроса |
| `QueryKind` | `QueryKind` | — | `General` (по умолчанию) или `Limited` (отдельный пул) |
| `IncludeProcessExecutionData` | `bool` | — | Включить данные о выполнении процессов в ответ |

## Пример

SQL-эквивалент:

```sql
INSERT INTO [Account] ([Name]) VALUES (N'Новая компания')
```

Тело POST-запроса:

```json
{
    "RootSchemaName": "Account",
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
    }
}
```

`ExpressionType: 2` — параметр (`EntitySchemaQueryExpressionType.Parameter`). `DataValueType: 1` — текстовое значение.

## Связанные темы

- [Filters и BaseExpression](./klassy-filters-i-baseexpression-c.md)
- [SelectQuery](./klass-selectquery-c.md)
- [UpdateQuery](./klass-updatequery-c.md)
- [DeleteQuery](./klass-deletequery-c.md)
- [BatchQuery](./klass-batchquery-c.md)
