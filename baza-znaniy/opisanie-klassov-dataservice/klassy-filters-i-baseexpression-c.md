---
title: "Классы Filters и BaseExpression (C#)"
description: "Построение условий WHERE в контрактах DataService: FilterType, ComparisonType, LeftExpression, RightExpression."
keywords: [Filters, BaseExpression, DataService, FilterType, ComparisonType]
related_classes: [Filters, BaseExpression, SelectQuery, UpdateQuery, DeleteQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Описание классов DataService"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/opisanie-klassov-dataservice/klassy-filters-i-baseexpression-c/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Описание классов DataService***

[↑ К оглавлению](../../INDEX.md)

# Классы Filters и BaseExpression

> **Назначение:** формирование условий `WHERE` в контрактах DataService (`SelectQuery`, `UpdateQuery`, `DeleteQuery`). Сборка: `BPMSoft.Nui.ServiceModel.dll`, пространство имён: `BPMSoft.Nui.ServiceModel.DataContract`.

## Класс Filters

Описывает один фильтр или группу фильтров. Группы вкладываются друг в друга для построения произвольной глубины условий.

### JSON-структура

```json
{
    "FilterType": 6,
    "LogicalOperation": 0,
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
}
```

### Свойства

| Свойство | Тип | Описание |
|----------|-----|----------|
| `FilterType` | `FilterType` | Тип фильтра (см. enum ниже) |
| `ComparisonType` | `FilterComparisonType` | Тип сравнения (см. enum ниже) |
| `LogicalOperation` | `LogicalOperationStrict` | `And` (0) / `Or` (1). **Обязательное** |
| `IsEnabled` | `bool` | Активность фильтра. `false` — не участвует в запросе |
| `IsNull` | `bool` | Проверка на заполненность |
| `IsNot` | `bool` | Логическое отрицание (`NOT`) |
| `Items` | `Dictionary<string, Filter>` | Коллекция дочерних фильтров (для `FilterGroup`) |
| `LeftExpression` | `BaseExpression` | Левая часть сравнения |
| `RightExpression` | `BaseExpression` | Правая часть сравнения |
| `RightExpressions` | `BaseExpression[]` | Массив выражений для `InFilter` |
| `RightLessExpression` | `BaseExpression` | Начало диапазона для `Between` |
| `RightGreaterExpression` | `BaseExpression` | Конец диапазона для `Between` |
| `SubFilters` | `Filters` | Фильтры подзапроса (одноуровневые) |
| `TrimDateTimeParameterToDate` | `bool` | Отсечь время для параметров DateTime |
| `Key` | `string` | Ключ фильтра в `Items` |
| `IsAggregative` | `bool` | Агрегирующий фильтр |
| `LeftExpressionCaption` | `string` | Заголовок левого выражения |
| `ReferenceSchemaName` | `string` | Имя схемы, если левая колонка — справочник |
| `RootSchemaName` | `string` | Имя корневой схемы (опционально) |

### Enum: FilterType

| Значение | Имя | SQL-аналог |
|----------|-----|-----------|
| 0 | `None` | — |
| 1 | `CompareFilter` | `column OP value` |
| 2 | `IsNullFilter` | `column IS [NOT] NULL` |
| 3 | `Between` | `column BETWEEN a AND b` |
| 4 | `InFilter` | `column IN (...)` |
| 5 | `Exists` | `EXISTS (SELECT ...)` |
| 6 | `FilterGroup` | Группа `(... AND/OR ...)` |

### Enum: FilterComparisonType

Пространство имён: `BPMSoft.Core.Entities`

| Значение | Имя | SQL |
|----------|-----|-----|
| 0 | `Between` | `BETWEEN` |
| 1 | `IsNotNull` | `IS NOT NULL` |
| 2 | `IsNull` | `IS NULL` |
| 3 | `Equal` | `=` |
| 4 | `NotEqual` | `<>` |
| 5 | `Less` | `<` |
| 6 | `LessOrEqual` | `<=` |
| 7 | `Greater` | `>` |
| 8 | `GreaterOrEqual` | `>=` |
| 9 | `StartWith` | `LIKE 'val%'` |
| 10 | `NotStartWith` | `NOT LIKE 'val%'` |
| 11 | `Contain` | `LIKE '%val%'` |
| 12 | `NotContain` | `NOT LIKE '%val%'` |
| 13 | `EndWith` | `LIKE '%val'` |
| 14 | `NotEndWith` | `NOT LIKE '%val'` |
| 15 | `Exists` | `EXISTS` |
| 16 | `NotExists` | `NOT EXISTS` |

### Enum: LogicalOperationStrict

Пространство имён: `BPMSoft.Common`

| Значение | Имя |
|----------|-----|
| 0 | `And` |
| 1 | `Or` |

## Класс BaseExpression

Описывает выражение, участвующее в фильтрации: колонка схемы, параметр, функция, макрос, подзапрос, арифметическая операция.

### Свойства

| Свойство | Тип | Описание |
|----------|-----|----------|
| `ExpressionType` | `EntitySchemaQueryExpressionType` | Тип выражения (см. enum ниже) |
| `ColumnPath` | `string` | Путь к колонке относительно корневой схемы |
| `Parameter` | `Parameter` | Значение параметра (при `ExpressionType = 2`) |
| `FunctionType` | `FunctionType` | Тип функции |
| `FunctionArgument` | `BaseExpression` | Аргумент функции |
| `FunctionArguments` | `BaseExpression[]` | Массив аргументов функции |
| `AggregationType` | `AggregationType` | COUNT / SUM / AVG / MIN / MAX |
| `AggregationEvalType` | `AggregationEvalType` | None / All / Distinct |
| `MacrosType` | `EntitySchemaQueryMacrosType` | Тип макроса (TODAY, CURRENT_USER и т.д.) |
| `DatePartType` | `DatePart` | Часть даты: Day / Week / Month / Year / Weekday / Hour / HourMinute |
| `DateDiffInterval` | `DateDiffQueryFunctionInterval` | Интервал разницы дат |
| `ArithmeticOperation` | `ArithmeticOperation` | Addition / Subtraction / Multiplication / Division |
| `LeftArithmeticOperand` | `BaseExpression` | Левый операнд арифметики |
| `RightArithmeticOperand` | `BaseExpression` | Правый операнд арифметики |
| `SubFilters` | `Filters` | Фильтры вложенного подзапроса |
| `IsBlock` | `bool` | Флаг блокировки |

### Enum: EntitySchemaQueryExpressionType

Пространство имён: `BPMSoft.Core`

| Значение | Имя | Описание |
|----------|-----|----------|
| 0 | `SchemaColumn` | Колонка схемы |
| 1 | `Function` | Функция (макрос, агрегация, DatePart и т.д.) |
| 2 | `Parameter` | Параметр (константное значение) |
| 3 | `SubQuery` | Вложенный запрос |
| 4 | `ArithmeticOperation` | Арифметическая операция |

Для `InsertQuery` всегда используется `ExpressionType = 2` (Parameter).

### Enum: FunctionType

Пространство имён: `BPMSoft.Nui.ServiceModel.DataContract`

| Значение | Имя | Описание |
|----------|-----|----------|
| 0 | `None` | Не задан |
| 1 | `Macros` | Макрос (TODAY, CURRENT_USER и т.д.) |
| 2 | `Aggregation` | Агрегация (COUNT, SUM...) |
| 3 | `DatePart` | Часть даты |
| 4 | `Length` | Размер в байтах |
| 5 | `DateAdd` | Добавление к дате |
| 6 | `DateDiff` | Разница дат |
| 7 | `Window` | Оконная функция |

### Enum: AggregationType

Пространство имён: `BPMSoft.Common`

| Значение | Имя |
|----------|-----|
| 0 | `None` |
| 1 | `Count` |
| 2 | `Sum` |
| 3 | `Avg` |
| 4 | `Min` |
| 5 | `Max` |

### Enum: AggregationEvalType

Пространство имён: `BPMSoft.Core.DB`

| Значение | Имя |
|----------|-----|
| 0 | `None` |
| 1 | `All` |
| 2 | `Distinct` |

## Связанные темы

- [SelectQuery](klass-selectquery-c.md) — чтение с фильтрами.
- [InsertQuery](klass-insertquery-c.md) — создание записей.
- [UpdateQuery](klass-updatequery-c.md) — обновление с условиями.
- [DeleteQuery](klass-deletequery-c.md) — удаление с условиями.
- [BatchQuery](klass-batchquery-c.md) — пакетные запросы.
- [Доступ к данным через ORM](../../rabota-s-dannymi-cherez-orm-model/dostup-k-dannym-cherez-orm.md) — серверные фильтры ESQ.
