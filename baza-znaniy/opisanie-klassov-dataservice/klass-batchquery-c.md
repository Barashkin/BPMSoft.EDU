---
title: "Класс BatchQuery (C#)"
description: "Пакетный контракт DataService: несколько Insert/Select/Update/Delete в одном HTTP-запросе."
keywords: [BatchQuery, DataService, пакетный запрос, REST]
related_classes: [BatchQuery, SelectQuery, InsertQuery, UpdateQuery, DeleteQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Описание классов DataService"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/opisanie-klassov-dataservice/klass-batchquery-c/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Описание классов DataService***

[↑ К оглавлению](../../INDEX.md)

# Класс BatchQuery

> **Назначение:** пакетный контракт DataService — объединение нескольких InsertQuery, SelectQuery, UpdateQuery и DeleteQuery в один HTTP-запрос. Сборка: `BPMSoft.Nui.ServiceModel.dll`.

## Endpoint

| Платформа | URL |
|-----------|-----|
| .NET 8 | `POST /DataService/json/reply/BatchQuery` |
| .NET Framework | `POST /0/DataService/json/reply/BatchQuery` |

Поддерживаемые форматы: JSON, XML, HTML, CSV, JSV.

Требует заголовок `BPMCSRF` ([аутентификация](../polzovateli-i-dostup/autentifikatsiya.md)).

## Свойства

| Свойство | Тип | Описание |
|----------|-----|----------|
| `items` | `List<BaseQuery>` | Массив единичных запросов (Insert/Select/Update/Delete) |
| `continueIfError` | `bool` | Продолжать выполнение оставшихся запросов при ошибке одного |
| `includeProcessExecutionData` | `bool` | Включить данные о выполнении процессов в ответ |

Каждый элемент `items` **обязан** содержать поле `__type` с полным именем контракта:

| Операция | `__type` |
|----------|---------|
| Insert | `BPMSoft.Nui.ServiceModel.DataContract.InsertQuery` |
| Select | `BPMSoft.Nui.ServiceModel.DataContract.SelectQuery` |
| Update | `BPMSoft.Nui.ServiceModel.DataContract.UpdateQuery` |
| Delete | `BPMSoft.Nui.ServiceModel.DataContract.DeleteQuery` |

## Пример

Пакет из трёх операций: INSERT → UPDATE → DELETE.

SQL-эквивалент:

```sql
INSERT INTO [Account] ([Name]) VALUES (N'Новая компания');
UPDATE [Account] SET [Name] = N'Новая компания 2' WHERE [Name] = N'Новая компания';
DELETE FROM [Account] WHERE [Name] = N'Новая компания 2';
```

Тело POST-запроса:

```json
{
    "continueIfError": false,
    "includeProcessExecutionData": true,
    "items": [
        {
            "__type": "BPMSoft.Nui.ServiceModel.DataContract.InsertQuery",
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
        },
        {
            "__type": "BPMSoft.Nui.ServiceModel.DataContract.UpdateQuery",
            "RootSchemaName": "Account",
            "QueryType": 1,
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
                                "Value": "Новая компания"
                            }
                        }
                    }
                }
            },
            "ColumnValues": {
                "Items": {
                    "Name": {
                        "ExpressionType": 2,
                        "Parameter": {
                            "DataValueType": 1,
                            "Value": "Новая компания 2"
                        }
                    }
                }
            }
        },
        {
            "__type": "BPMSoft.Nui.ServiceModel.DataContract.DeleteQuery",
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
                                "Value": "Новая компания 2"
                            }
                        }
                    }
                }
            }
        }
    ]
}
```

## Связанные темы

- [Filters и BaseExpression](./klassy-filters-i-baseexpression-c.md)
- [SelectQuery](./klass-selectquery-c.md)
- [InsertQuery](./klass-insertquery-c.md)
- [UpdateQuery](./klass-updatequery-c.md)
- [DeleteQuery](./klass-deletequery-c.md)
