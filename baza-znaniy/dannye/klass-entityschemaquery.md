---
title: "Класс EntitySchemaQuery"
description: "Клиентский ORM для запросов к данным: колонки, фильтры, выполнение, перечисления."
keywords: [EntitySchemaQuery, ESQ, запрос, колонки, фильтры, AggregationType, ComparisonType]
related_classes: [EntitySchemaQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Данные (клиент)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/dannye/klass-entityschemaquery/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Данные***

[↑ К оглавлению](../../INDEX.md)

# Класс EntitySchemaQuery

> **Назначение:** клиентский ORM-класс для построения типобезопасных запросов к данным BPMSoft; аналог серверного EntitySchemaQuery, работает асинхронно через REST API с учётом прав доступа.

Клиентский ORM-класс для построения типобезопасных запросов к данным BPMSoft. Аналог серверного `EntitySchemaQuery` (`BPMSoft.Core.Entities`), но работает асинхронно через REST API с автоматическим учётом прав доступа.

```javascript
// Контекст: создание экземпляра ESQ для схемы Contact.
// Предусловия: доступ к BPMSoft.EntitySchemaQuery, схема Contact.
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Contact"
});

// Результат: экземпляр для добавления колонок, фильтров и выполнения.
```

## Перечисления (enums)

Перечисления используются в параметрах методов колонок и фильтров. Дополнительно: [Base/docs/reference/enums-constants.md](../../../Base/docs/reference/enums-constants.md) — DataValueType и др.

### BPMSoft.AggregationType

| Значение | Описание |
|----------|----------|
| `NONE` | Не указан |
| `COUNT` | Количество |
| `SUM` | Сумма |
| `AVG` | Среднее |
| `MIN` | Минимум |
| `MAX` | Максимум |

### BPMSoft.AggregationEvalType

| Значение | Описание |
|----------|----------|
| `NONE` | Не определена |
| `ALL` | Все элементы |
| `DISTINCT` | Только уникальные |

### BPMSoft.FunctionType

| Значение | Описание |
|----------|----------|
| `NONE` | Не определена |
| `AGGREGATION` | Агрегирующая функция |
| `DATE_ADD` | Сложение дат |
| `DATE_DIFF` | Разница дат |
| `DATE_PART` | Извлечение части даты |
| `LENGTH` | Размер в байтах (бинарные данные) |
| `MACROS` | Макрос |
| `WINDOW` | Оконная функция |

### BPMSoft.DatePartType

| Значение | Описание |
|----------|----------|
| `NONE` | Не указано |
| `DAY` | День |
| `WEEK` | Неделя |
| `MONTH` | Месяц |
| `YEAR` | Год |
| `WEEK_DAY` | День недели |
| `HOUR` | Час |
| `HOUR_MINUTE` | Минута |

### BPMSoft.ComparisonType

| Значение | SQL-аналог |
|----------|-----------|
| `EQUAL` | `=` |
| `NOT_EQUAL` | `<>` |
| `GREATER` | `>` |
| `GREATER_OR_EQUAL` | `>=` |
| `LESS` | `<` |
| `LESS_OR_EQUAL` | `<=` |
| `CONTAIN` | `LIKE '%val%'` |
| `NOT_CONTAIN` | `NOT LIKE '%val%'` |
| `START_WITH` | `LIKE 'val%'` |
| `NOT_START_WITH` | `NOT LIKE 'val%'` |
| `END_WITH` | `LIKE '%val'` |
| `NOT_END_WITH` | `NOT LIKE '%val'` |
| `IS_NULL` | `IS NULL` |
| `IS_NOT_NULL` | `IS NOT NULL` |
| `EXISTS` | `EXISTS` |
| `NOT_EXISTS` | `NOT EXISTS` |

### BPMSoft.QueryMacrosType

**Без параметров** (для `addMacrosColumn`):

| Значение | Описание |
|----------|----------|
| `NONE` | Не определён |
| `TODAY` | Сегодня |
| `YESTERDAY` | Вчера |
| `TOMORROW` | Завтра |
| `CURRENT_HOUR` | Текущий час |
| `CURRENT_WEEK` | Текущая неделя |
| `CURRENT_MONTH` | Текущий месяц |
| `CURRENT_QUARTER` | Текущий квартал |
| `CURRENT_HALF_YEAR` | Текущее полугодие |
| `CURRENT_YEAR` | Текущий год |
| `NEXT_HOUR` | Следующий час |
| `NEXT_WEEK` | Следующая неделя |
| `NEXT_MONTH` | Следующий месяц |
| `NEXT_QUARTER` | Следующий квартал |
| `NEXT_HALF_YEAR` | Следующее полугодие |
| `NEXT_YEAR` | Следующий год |
| `PREVIOUS_HOUR` | Предыдущий час |
| `PREVIOUS_WEEK` | Предыдущая неделя |
| `PREVIOUS_MONTH` | Предыдущий месяц |
| `PREVIOUS_QUARTER` | Предыдущий квартал |
| `PREVIOUS_HALF_YEAR` | Предыдущее полугодие |
| `PREVIOUS_YEAR` | Предыдущий год |
| `DAY_OF_YEAR_TODAY` | Текущий день в году |
| `CURRENT_USER` | Текущий пользователь |
| `CURRENT_USER_CONTACT` | Контакт текущего пользователя |
| `PRIMARY_COLUMN` | Первичная колонка |
| `PRIMARY_DISPLAY_COLUMN` | Первичная колонка для отображения |
| `PRIMARY_IMAGE_COLUMN` | Первичная колонка изображения |

**С параметрами** (для `addDatePeriodMacrosColumn`):

| Значение | Описание |
|----------|----------|
| `NEXT_N_DAYS` | Следующие N дней |
| `NEXT_N_DAYS_OF_YEAR` | Следующие N дней года |
| `NEXT_N_HOURS` | Следующие N часов |
| `PREVIOUS_N_DAYS` | Предыдущие N дней |
| `PREVIOUS_N_DAYS_OF_YEAR` | Предыдущие N дней года |
| `PREVIOUS_N_HOURS` | Предыдущие N часов |
| `DAY_OF_YEAR_TODAY_PLUS_DAYS_OFFSET` | Сегодня + N дней |

## Методы добавления колонок

### addColumn(column, [columnAlias], [config])

Добавляет колонку в запрос. Возвращает `BPMSoft.EntityQueryColumn`.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `column` | `String` / `BPMSoft.BaseQueryColumn` | Путь к колонке или экземпляр колонки |
| `columnAlias` | `String` | Псевдоним (опционально) |
| `config` | `Object` | Конфигурация колонки (опционально) |

### addAggregationSchemaColumn(columnPath, aggregationType, [columnAlias], aggregationEvalType)

Добавляет агрегирующую колонку (`BPMSoft.FunctionQueryColumn` с типом `AGGREGATION`).

| Параметр | Тип | Описание |
|----------|-----|----------|
| `columnPath` | `String` | Путь к колонке |
| `aggregationType` | `BPMSoft.AggregationType` | COUNT, SUM, AVG, MIN, MAX |
| `columnAlias` | `String` | Псевдоним (опционально) |
| `aggregationEvalType` | `BPMSoft.AggregationEvalType` | ALL или DISTINCT |

### addFunctionColumn(columnPath, functionType, [columnAlias])

Добавляет колонку-функцию (`BPMSoft.FunctionQueryColumn`).

| Параметр | Тип | Описание |
|----------|-----|----------|
| `columnPath` | `String` | Путь к колонке |
| `functionType` | `BPMSoft.FunctionType` | Тип функции |
| `columnAlias` | `String` | Псевдоним (опционально) |

### addDatePartFunctionColumn(columnPath, datePartType, [columnAlias])

Добавляет колонку-функцию `DATE_PART` — извлечение части даты.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `columnPath` | `String` | Путь к колонке даты |
| `datePartType` | `BPMSoft.DatePartType` | DAY, MONTH, YEAR, HOUR и т.д. |
| `columnAlias` | `String` | Псевдоним (опционально) |

### addMacrosColumn(macrosType, [columnAlias])

Добавляет колонку-макрос без параметризации (TODAY, CURRENT_USER и т.д.).

| Параметр | Тип | Описание |
|----------|-----|----------|
| `macrosType` | `BPMSoft.QueryMacrosType` | Тип макроса (без параметров) |
| `columnAlias` | `String` | Псевдоним (опционально) |

### addDatePeriodMacrosColumn(macrosType, [macrosValue], [columnAlias])

Добавляет колонку-макрос с параметром (NEXT_N_DAYS и т.д.).

| Параметр | Тип | Описание |
|----------|-----|----------|
| `macrosType` | `BPMSoft.QueryMacrosType` | Тип макроса (с параметром) |
| `macrosValue` | `Number` / `Date` | Значение параметра |
| `columnAlias` | `String` | Псевдоним (опционально) |

### addParameterColumn(paramValue, paramDataType, [columnAlias])

Добавляет колонку-параметр — константное значение в запросе (`BPMSoft.ParameterQueryColumn`).

| Параметр | Тип | Описание |
|----------|-----|----------|
| `paramValue` | `Mixed` | Значение (тип должен соответствовать `paramDataType`) |
| `paramDataType` | `BPMSoft.DataValueType` | Тип данных |
| `columnAlias` | `String` | Псевдоним (опционально) |

## Методы создания фильтров

### createColumnFilterWithParameter(comparisonType, columnPath, paramValue, paramDataType)

Сравнение колонки с параметром. Возвращает `BPMSoft.CompareFilter`.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `comparisonType` | `BPMSoft.ComparisonType` | Тип сравнения |
| `columnPath` | `String` | Путь к колонке |
| `paramValue` | `Mixed` | Значение для сравнения |
| `paramDataType` | `BPMSoft.DataValueType` | Тип данных (опционально) |

### createFilter(comparisonType, leftColumnPath, rightColumnPath)

Сравнение двух колонок. Возвращает `BPMSoft.CompareFilter`.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `comparisonType` | `BPMSoft.ComparisonType` | Тип сравнения |
| `leftColumnPath` | `String` | Путь к проверяемой колонке |
| `rightColumnPath` | `String` | Путь к колонке-эталону |

### createCompareFilter(comparisonType, leftExpression, rightExpression)

Сравнение двух выражений. Возвращает `BPMSoft.CompareFilter`.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `comparisonType` | `BPMSoft.ComparisonType` | Тип сравнения |
| `leftExpression` | `BPMSoft.BaseExpression` | Проверяемое выражение |
| `rightExpression` | `BPMSoft.BaseExpression` | Выражение фильтрации |

### createColumnBetweenFilterWithParameters(columnPath, lessParamValue, greaterParamValue, paramDataType)

Проверка вхождения значения колонки в диапазон. Возвращает `BPMSoft.BetweenFilter`.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `columnPath` | `String` | Путь к колонке |
| `lessParamValue` | `Mixed` | Начало диапазона |
| `greaterParamValue` | `Mixed` | Конец диапазона |
| `paramDataType` | `BPMSoft.DataValueType` | Тип данных |

### createBetweenFilter(leftExpression, rightLessExpression, rightGreaterExpression)

BETWEEN по выражениям. Возвращает `BPMSoft.BetweenFilter`.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `leftExpression` | `BPMSoft.BaseExpression` | Проверяемое выражение |
| `rightLessExpression` | `BPMSoft.BaseExpression` | Начало диапазона |
| `rightGreaterExpression` | `BPMSoft.BaseExpression` | Конец диапазона |

### createColumnInFilterWithParameters(columnPath, paramValues, paramDataType)

Проверка вхождения значения колонки в список. Возвращает `BPMSoft.InFilter`.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `columnPath` | `String` | Путь к колонке |
| `paramValues` | `Array` | Массив допустимых значений |
| `paramDataType` | `BPMSoft.DataValueType` | Тип данных |

### createInFilter(leftExpression, rightExpressions)

IN по выражениям. Возвращает `BPMSoft.InFilter`.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `leftExpression` | `BPMSoft.BaseExpression` | Проверяемое выражение |
| `rightExpressions` | `BPMSoft.BaseExpression[]` | Массив выражений |

### createColumnIsNullFilter(columnPath)

`IS NULL`. Возвращает `BPMSoft.IsNullFilter`.

### createColumnIsNotNullFilter(columnPath)

`IS NOT NULL`. Возвращает `BPMSoft.IsNullFilter`.

### createIsNullFilter(leftExpression)

`IS NULL` по выражению. Возвращает `BPMSoft.IsNullFilter`.

### createIsNotNullFilter(leftExpression)

`IS NOT NULL` по выражению. Возвращает `BPMSoft.IsNullFilter`.

### createExistsFilter(columnPath)

`EXISTS` — проверка существования значения. Возвращает `BPMSoft.ExistsFilter`.

### createNotExistsFilter(columnPath)

`NOT EXISTS` — проверка отсутствия значения. Возвращает `BPMSoft.ExistsFilter`.

### createFilterGroup()

Создаёт группу фильтров (`BPMSoft.FilterGroup`). По умолчанию `logicalOperation = AND`.

### createPrimaryDisplayColumnFilterWithParameter(comparisonType, paramValue, paramDataType)

Фильтр по `PrimaryDisplayColumn` схемы. Возвращает `BPMSoft.CompareFilter`.

## Методы выполнения запроса

### execute(callback, scope)

Выполняет запрос. Результат передаётся в `callback`.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `callback` | `Function` | `callback(result)` |
| `scope` | `Object` | Контекст вызова |

### getEntity(primaryColumnValue, callback, scope)

Выполняет запрос и возвращает одну запись по первичному ключу.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `primaryColumnValue` | `String` / `Number` | Значение первичного ключа |
| `callback` | `Function` | `callback(result)`, `result.entity` — запись |
| `scope` | `Object` | Контекст вызова |

### getEntityCollection(callback, scope)

Выполняет запрос и возвращает коллекцию записей по заданным фильтрам и колонкам.

| Параметр | Тип | Описание |
|----------|-----|----------|
| `callback` | `Function` | `callback(result)`, `result.collection` — `BPMSoft.Collection` |
| `scope` | `Object` | Контекст вызова |

### abortQuery()

Отменяет выполнение текущего запроса.

### enablePrimaryColumnFilter(primaryColumnValue)

Включает фильтрацию по первичному ключу (аналог `WHERE Id = ...`).

| Параметр | Тип | Описание |
|----------|-----|----------|
| `primaryColumnValue` | `String` / `Number` | Значение первичного ключа |

## Вспомогательные методы

| Метод | Описание |
|-------|----------|
| `serialize(serializationInfo)` | Сериализация в JSON. `serializationInfo.serializeFilterManagerInfo: Boolean` |
| `getDefSerializationInfo()` | Дополнительная информация для сериализации |
| `setSerializableProperty(obj, propName)` | Устанавливает свойство сериализуемому объекту |
| `getTypeInfo()` | Информация о типе элемента |
| `destroy()` | Уничтожение экземпляра (вызывает `onDestroy()`) |
| `onDestroy()` | Виртуальный метод — снятие подписок и очистка |
| `log(message, [type])` | Запись в журнал. `type`: `BPMSoft.LogMessageType.ERROR / INFORMATION / WARNING` |
| `error(message)` | Запись ошибки в журнал |
| `warning(message)` | Запись предупреждения в журнал |

## Связанные темы

- [Операции с данными (front-end)](./operatsii-s-dannymi-front-end.md)
- [Примеры формирования путей к колонкам](./primery-formirovaniya-putey-k-kolonkam.md)
- [Примеры добавления колонок в запрос](./primery-dobavleniya-kolonok-v-zapros.md)
- [Примеры получения результатов запроса](./primery-polucheniya-rezultatov-zaprosa.md)
- [Примеры управления фильтрами в запросе](./primery-upravleniya-filtrami-v-zaprose.md)
- [Класс DataManager](./klass-datamanager.md)
