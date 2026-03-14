---
title: "Класс SelectQuery (C#)"
description: "Контракт DataService для чтения записей: POST /DataService/json/reply/SelectQuery."
keywords: [SelectQuery, DataService, чтение, REST]
related_classes: [SelectQuery, BaseQuery, Filters]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Описание классов DataService"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/opisanie-klassov-dataservice/klass-selectquery-c/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Описание классов DataService***

[↑ К оглавлению](../../INDEX.md)

# Класс SelectQuery

> **Назначение:** контракт данных DataService для чтения записей. Отправляется POST-запросом. Сборка: `BPMSoft.Nui.ServiceModel.dll`, пространство имён: `BPMSoft.Nui.ServiceModel.DataContract`, наследование: `BaseQuery` → `SelectQuery`.

## Endpoint

| Платформа | URL |
|-----------|-----|
| .NET 8 | `POST /DataService/json/reply/SelectQuery` |
| .NET Framework | `POST /0/DataService/json/reply/SelectQuery` |

Поддерживаемые форматы: JSON, XML, HTML, CSV, JSV.

Требует заголовок `BPMCSRF` ([аутентификация](../polzovateli-i-dostup/autentifikatsiya.md)).

## Свойства

| Свойство | Тип | Обяз. | Описание |
|----------|-----|-------|----------|
| `RootSchemaName` | `string` | Да | Имя схемы сущности (таблица БД) |
| `Columns` | `SelectQueryColumns` | — | Коллекция колонок для чтения. Игнорируется при `AllColumns = true` |
| `AllColumns` | `bool` | — | Выбрать все колонки схемы |
| `Filters` | `Filters` | — | Коллекция фильтров. См. [Filters и BaseExpression](./klassy-filters-i-baseexpression-c.md) |
| `IsDistinct` | `bool` | — | Убрать дублирующиеся строки (`DISTINCT`) |
| `IsPageable` | `bool` | — | Постраничная выборка (добавляет сортировку по возрастанию) |
| `RowCount` | `int` | — | Ограничение количества строк. `-1` — без ограничения (по умолчанию) |
| `ChunkSize` | `int` | — | Размер блока при блоковой загрузке. `0` — выключено (по умолчанию) |
| `QueryId` | `string` | — | Идентификатор запроса |
| `QueryKind` | `QueryKind` | — | `General` (по умолчанию) или `Limited` (отдельный пул запросов) |
| `QueryType` | `QueryType` | — | `Select` / `Update` / `Delete` |
| `ColumnValues` | `ColumnValues` | — | Не используется в SelectQuery |
| `IncludeProcessExecutionData` | `bool` | — | Включить данные о выполнении процессов в ответ |
| `AdminUnitRoleSources` | `AdminUnitRoleSources` | — | Фильтр по источнику роли пользователя (библиотека `Common.dll`) |

## Пример: простой запрос

Получение имён контрагентов, созданных за последние 2 часа.

SQL-эквивалент:

```sql
SELECT [Name] FROM [Account]
WHERE [CreatedOn] >= DATEADD(HOUR, -2, GETUTCDATE())
```

Тело POST-запроса:

```json
{
    "RootSchemaName": "Account",
    "OperationType": 0,
    "Columns": {
        "Items": {
            "Name": {
                "Expression": {
                    "ExpressionType": 0,
                    "ColumnPath": "Name"
                }
            }
        }
    },
    "AllColumns": false,
    "IsPageable": false,
    "IsDistinct": false,
    "RowCount": -1,
    "Filters": {
        "FilterType": 6,
        "IsEnabled": true,
        "Items": {
            "FilterLastHours": {
                "FilterType": 1,
                "ComparisonType": 3,
                "IsEnabled": true,
                "LeftExpression": {
                    "ExpressionType": 0,
                    "ColumnPath": "CreatedOn"
                },
                "RightExpression": {
                    "ExpressionType": 1,
                    "MacrosType": 27,
                    "FunctionArgument": {
                        "ExpressionType": 2,
                        "Parameter": {
                            "DataValueType": 4,
                            "Value": "2"
                        }
                    }
                }
            }
        }
    }
}
```

## Пример: постраничный запрос с фильтром по дате

Активности за январь 2025 (без email), с пагинацией по 15 строк. Включает агрегирующую колонку `EntryPointsCount` с подфильтром.

SQL-эквивалент:

```sql
SELECT TOP 15 [Id], [Title], [Account], [StartDate], [DueDate],
       [ShowInScheduler], [Status], [Contact], [Owner], [Type],
       (SELECT COUNT(ep.[Id]) FROM [EntryPoint] ep
        WHERE ep.[EntityId] = a.[Id] AND ep.[IsActive] = 1) AS EntryPointsCount
FROM [Activity] a
WHERE [DueDate] >= '2025-01-01'
  AND [StartDate] <= '2025-01-31T23:59:59.999'
  AND [TypeId] <> 'e2831dec-cfc0-df11-b00f-001d60e938c6'
ORDER BY 1 ASC
```

Формат даты в теле запроса: `YYYY-MM-DDThh:mm:ss.sss` ([ISO 8601](https://learn.microsoft.com/ru-ru/rest/api/storageservices/formatting-datetime-values)).

```json
{
    "rootSchemaName": "Activity",
    "operationType": 0,
    "includeProcessExecutionData": true,
    "isDistinct": false,
    "rowCount": 15,
    "rowsOffset": 0,
    "isPageable": true,
    "allColumns": false,
    "filters": {
        "filterType": 6,
        "logicalOperation": 0,
        "isEnabled": true,
        "items": {
            "DateAndTypeGroup": {
                "filterType": 6,
                "logicalOperation": 0,
                "isEnabled": true,
                "items": {
                    "FixedFilters": {
                        "filterType": 6,
                        "logicalOperation": 0,
                        "isEnabled": true,
                        "items": {
                            "PeriodFilter": {
                                "filterType": 6,
                                "logicalOperation": 0,
                                "isEnabled": true,
                                "items": {
                                    "DueDate": {
                                        "filterType": 1,
                                        "comparisonType": 8,
                                        "isEnabled": true,
                                        "leftExpression": {
                                            "expressionType": 0,
                                            "columnPath": "DueDate"
                                        },
                                        "rightExpression": {
                                            "expressionType": 2,
                                            "parameter": {
                                                "dataValueType": 1,
                                                "value": "\"2025-01-01T00:00:00.000\""
                                            }
                                        }
                                    },
                                    "StartDate": {
                                        "filterType": 1,
                                        "comparisonType": 6,
                                        "isEnabled": true,
                                        "leftExpression": {
                                            "expressionType": 0,
                                            "columnPath": "StartDate"
                                        },
                                        "rightExpression": {
                                            "expressionType": 2,
                                            "parameter": {
                                                "dataValueType": 1,
                                                "value": "\"2025-01-31T23:59:59.999\""
                                            }
                                        }
                                    }
                                }
                            }
                        }
                    },
                    "NotEmailFilter": {
                        "filterType": 1,
                        "comparisonType": 4,
                        "isEnabled": true,
                        "leftExpression": {
                            "expressionType": 0,
                            "columnPath": "Type"
                        },
                        "rightExpression": {
                            "expressionType": 2,
                            "parameter": {
                                "dataValueType": 1,
                                "value": "e2831dec-cfc0-df11-b00f-001d60e938c6"
                            }
                        }
                    }
                }
            }
        }
    },
    "columns": {
        "items": {
            "Id": {
                "expression": { "expressionType": 0, "columnPath": "Id" }
            },
            "Title": {
                "expression": { "expressionType": 0, "columnPath": "Title" }
            },
            "StartDate": {
                "expression": { "expressionType": 0, "columnPath": "StartDate" }
            },
            "DueDate": {
                "expression": { "expressionType": 0, "columnPath": "DueDate" }
            },
            "Status": {
                "expression": { "expressionType": 0, "columnPath": "Status" }
            },
            "Owner": {
                "caption": "Ответственный",
                "expression": { "expressionType": 0, "columnPath": "Owner" }
            },
            "Type": {
                "expression": { "expressionType": 0, "columnPath": "Type" }
            },
            "EntryPointsCount": {
                "expression": {
                    "expressionType": 3,
                    "aggregationType": 1,
                    "columnPath": "[EntryPoint:EntityId].Id",
                    "subFilters": {
                        "filterType": 6,
                        "isEnabled": true,
                        "items": {
                            "ActiveOnly": {
                                "filterType": 1,
                                "comparisonType": 3,
                                "isEnabled": true,
                                "leftExpression": {
                                    "expressionType": 0,
                                    "columnPath": "IsActive"
                                },
                                "rightExpression": {
                                    "expressionType": 2,
                                    "parameter": {
                                        "dataValueType": 1,
                                        "value": true
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
    }
}
```

## Связанные темы

- [Filters и BaseExpression](./klassy-filters-i-baseexpression-c.md)
- [InsertQuery](./klass-insertquery-c.md)
- [UpdateQuery](./klass-updatequery-c.md)
- [DeleteQuery](./klass-deletequery-c.md)
- [BatchQuery](./klass-batchquery-c.md)
