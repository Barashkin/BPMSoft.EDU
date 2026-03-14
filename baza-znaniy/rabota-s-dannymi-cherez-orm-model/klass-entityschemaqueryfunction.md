---
title: "Класс EntitySchemaQueryFunction"
description: "Иерархия функций выражений для ESQ: агрегация, CASE, CAST, DATEPART, COALESCE и др.; используются в AddColumn и CreateFilter."
keywords: [EntitySchemaQueryFunction, ESQ, агрегация, CASE, CAST, DATEPART]
related_classes: [EntitySchemaQueryFunction, EntitySchemaQuery, QueryFunction]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Работа с данными через ORM"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-dannymi-cherez-orm-model/klass-entityschemaqueryfunction/?version=1.9"
---

# Класс EntitySchemaQueryFunction

> **Назначение:** функции выражений для запросов EntitySchemaQuery (`BPMSoft.Core.Entities`). Экземпляры передаются в `AddColumn()` и `CreateFilter()` для агрегации, ветвления, приведения типов и работы с датой/временем.

Класс | Описание
---|---
EntitySchemaQueryFunction | Базовый класс функции выражения запроса к схеме объекта
EntitySchemaAggregationQueryFunction | Агрегирующие операции (SUM, AVG, MIN, MAX)
EntitySchemaIsNullQueryFunction | Замена значений NULL замещающим выражением (`ISNULL`)
EntitySchemaCoalesceQueryFunction | Первое ненулевое значение из списка аргументов (`COALESCE`)
EntitySchemaCaseNotNullQueryFunction | Ветвление по условиям (`CASE WHEN ... THEN ... ELSE ... END`)
EntitySchemaCaseNotNullQueryFunctionWhenItem | Выражение условия CASE (пара WHEN/THEN)
EntitySchemaCaseNotNullQueryFunctionWhenItems | Коллекция выражений условий CASE
EntitySchemaSystemValueQueryFunction | Получение значений системных настроек
EntitySchemaCurrentDateTimeQueryFunction | Текущая дата и время (`GETDATE()`)
EntitySchemaBaseCurrentDateQueryFunction | Базовый класс функций даты с offset в днях
EntitySchemaCurrentDateQueryFunction | Текущая дата
EntitySchemaDateToCurrentYearQueryFunction | Конвертация даты в такую же дату текущего года
EntitySchemaStartOfCurrentWeekQueryFunction | Начало текущей недели
EntitySchemaStartOfCurrentMonthQueryFunction | Начало текущего месяца
EntitySchemaStartOfCurrentQuarterQueryFunction | Начало текущего квартала
EntitySchemaStartOfCurrentHalfYearQueryFunction | Начало текущего полугодия
EntitySchemaStartOfCurrentYearQueryFunction | Начало текущего года
EntitySchemaBaseCurrentDateTimeQueryFunction | Базовый класс функций даты/времени с offset
EntitySchemaStartOfCurrentHourQueryFunction | Начало текущего часа
EntitySchemaCurrentTimeQueryFunction | Текущее время
EntitySchemaCurrentUserQueryFunction | Текущий пользователь
EntitySchemaCurrentUserContactQueryFunction | Контакт текущего пользователя
EntitySchemaCurrentUserAccountQueryFunction | Контрагент текущего пользователя
EntitySchemaDatePartQueryFunction | Извлечение части даты (год, месяц, день, час)
EntitySchemaUpperQueryFunction | Преобразование к верхнему регистру (`UPPER`)
EntitySchemaCastQueryFunction | Приведение типа (`CAST`)
EntitySchemaTrimQueryFunction | Удаление начальных и конечных пробелов (`TRIM`)
EntitySchemaLengthQueryFunction | Длина выражения (`LEN`)
EntitySchemaConcatQueryFunction | Конкатенация строк (`CONCAT`)
EntitySchemaWindowQueryFunction | Оконная функция SQL (`OVER (PARTITION BY ... ORDER BY ...)`)

Подробнее: [Библиотека .NET классов](../biblioteka-net-klassov.md).

---

## API-справочник

### Класс EntitySchemaQueryFunction

Базовый абстрактный класс. Все функции выражений наследуются от него.

### Методы

* **abstract QueryColumnExpression CreateQueryColumnExpression(DBSecurityEngine dbSecurityEngine)**
Возвращает выражение колонки запроса с учётом прав доступа.

Параметр | Описание
---|---
dbSecurityEngine | Объект `BPMSoft.Core.DB.DBSecurityEngine`, определяющий права доступа

* **abstract DataValueType GetResultDataValueType(DataValueTypeManager dataValueTypeManager)**
Возвращает тип данных результата функции.

Параметр | Описание
---|---
dataValueTypeManager | Менеджер типов данных

* **abstract bool GetIsSupportepataValueType(DataValueType dataValueType)**
Определяет, имеет ли результат функции указанный тип данных.

Параметр | Описание
---|---
dataValueType | Тип данных

* **abstract string GetCaption()**
Возвращает заголовок функции выражения.

* **virtual EntitySchemaQueryExpressionCollection GetArguments()**
Возвращает коллекцию выражений аргументов функции.

* **void CheckIsSupportepataValueType(DataValueType dataValueType)**
Проверяет соответствие типа данных результата. При несоответствии — генерирует исключение.

Параметр | Описание
---|---
dataValueType | Тип данных

---

## Класс EntitySchemaAggregationQueryFunction

Агрегирующая функция выражения. SQL-аналог: `SUM`, `AVG`, `MIN`, `MAX`, `COUNT`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaAggregationQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaAggregationQueryFunction(AggregationTypeStrict aggregationType, EntitySchemaQuery parentQuery) | Создаёт экземпляр с указанным типом агрегации. Параметры: **aggregationType** — тип агрегирующей функции; **parentQuery** — запрос к схеме объекта
EntitySchemaAggregationQueryFunction(AggregationTypeStrict aggregationType, EntitySchemaQueryExpression expression, EntitySchemaQuery parentQuery) | Создаёт экземпляр с типом агрегации, выражением и ESQ. Параметры: **aggregationType** — тип агрегирующей функции; **expression** — выражение запроса; **parentQuery** — запрос к схеме объекта
EntitySchemaAggregationQueryFunction(EntitySchemaAggregationQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
QueryAlias | string | Псевдоним функции в SQL-запросе
AggregationType | AggregationTypeStrict | Тип агрегирующей функции
AggregationEvalType | AggregationEvalType | Область применения (ALL / DISTINCT)
Expression | EntitySchemaQueryExpression | Выражение аргумента

### Методы

* **override void WriteMetaData(DataWriter writer)**
Сериализация функции.

Параметр | Описание
---|---
writer | Экземпляр `BPMSoft.Common.DataWriter`

* **override QueryColumnExpression CreateQueryColumnExpression(DBSecurityEngine dbSecurityEngine)**
Возвращает выражение колонки запроса с учётом прав доступа.

Параметр | Описание
---|---
dbSecurityEngine | Объект `BPMSoft.Core.DB.DBSecurityEngine`

* **override EntitySchemaQueryExpressionCollection GetArguments()**
Возвращает коллекцию выражений аргументов.

* **override DataValueType GetResultDataValueType(DataValueTypeManager dataValueTypeManager)**
Возвращает тип данных результата.

Параметр | Описание
---|---
dataValueTypeManager | Менеджер типов данных

* **override bool GetIsSupportepataValueType(DataValueType dataValueType)**
Проверяет тип данных результата.

Параметр | Описание
---|---
dataValueType | Тип данных

* **override string GetCaption()**
Возвращает заголовок функции.

* **override object Clone()**
Создаёт клон экземпляра.

* **EntitySchemaAggregationQueryFunction All()**
Устанавливает область применения «ко всем значениям».

* **EntitySchemaAggregationQueryFunction Distinct()**
Устанавливает область применения «к уникальным значениям».

---

## Класс EntitySchemaIsNullQueryFunction

Замена значений NULL замещающим выражением. SQL-аналог: `ISNULL(checkExpression, replacementExpression)`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaIsNullQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaIsNullQueryFunction(EntitySchemaQuery parentQuery, EntitySchemaQueryExpression checkExpression, EntitySchemaQueryExpression replacementExpression) | Создаёт экземпляр с проверяемым и замещающим выражениями. Параметры: **parentQuery** — запрос; **checkExpression** — выражение, проверяемое на NULL; **replacementExpression** — замещающее выражение
EntitySchemaIsNullQueryFunction(EntitySchemaIsNullQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
QueryAlias | string | Псевдоним функции в SQL-запросе
CheckExpression | EntitySchemaQueryExpression | Выражение, проверяемое на NULL
ReplacementExpression | EntitySchemaQueryExpression | Замещающее выражение

### Методы

* **override void WriteMetaData(DataWriter writer)**
Сериализация функции.

Параметр | Описание
---|---
writer | Экземпляр `DataWriter`

* **override QueryColumnExpression CreateQueryColumnExpression(DBSecurityEngine dbSecurityEngine)**
Возвращает выражение колонки запроса с учётом прав доступа.

Параметр | Описание
---|---
dbSecurityEngine | Объект `BPMSoft.Core.DB.DBSecurityEngine`

* **override EntitySchemaQueryExpressionCollection GetArguments()**
Возвращает коллекцию выражений аргументов.

* **override DataValueType GetResultDataValueType(DataValueTypeManager dataValueTypeManager)**
Возвращает тип данных результата.

Параметр | Описание
---|---
dataValueTypeManager | Менеджер типов данных

---

## Класс EntitySchemaCoalesceQueryFunction

Первое ненулевое значение из списка аргументов. SQL-аналог: `COALESCE(expr1, expr2, ...)`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaCoalesceQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaCoalesceQueryFunction(EntitySchemaCoalesceQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
QueryAlias | string | Псевдоним функции в SQL-запросе
Expressions | EntitySchemaQueryExpressionCollection | Коллекция выражений аргументов
HasExpressions | bool | Признак наличия хотя бы одного аргумента

### Методы

* **override bool GetIsSupportepataValueType(DataValueType dataValueType)**
Проверяет тип данных результата.

Параметр | Описание
---|---
dataValueType | Тип данных

---

## Класс EntitySchemaCaseNotNullQueryFunctionWhenItem

Выражение условия SQL-оператора CASE — пара WHEN/THEN.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaCaseNotNullQueryFunctionWhenItem() | Создаёт пустой экземпляр
EntitySchemaCaseNotNullQueryFunctionWhenItem(EntitySchemaQueryExpression whenExpression, EntitySchemaQueryExpression thenExpression) | Создаёт экземпляр с выражениями WHEN и THEN. Параметры: **whenExpression** — выражение WHEN; **thenExpression** — выражение THEN
EntitySchemaCaseNotNullQueryFunctionWhenItem(EntitySchemaCaseNotNullQueryFunctionWhenItem source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
WhenExpression | EntitySchemaQueryExpression | Выражение предложения WHEN
ThenExpression | EntitySchemaQueryExpression | Выражение предложения THEN

### Методы

* **override object Clone()**
Создаёт клон экземпляра.

---

## Класс EntitySchemaCaseNotNullQueryFunctionWhenItems

Коллекция выражений условий SQL-оператора CASE.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaCaseNotNullQueryFunctionWhenItems() | Создаёт пустую коллекцию
EntitySchemaCaseNotNullQueryFunctionWhenItems(EntitySchemaCaseNotNullQueryFunctionWhenItems source) | Клон переданной коллекции. Параметры: **source** — исходная коллекция

### Методы

* **override object Clone()**
Создаёт клон коллекции.

---

## Класс EntitySchemaCaseNotNullQueryFunction

Ветвление по условиям. SQL-аналог: `CASE WHEN ... THEN ... ELSE ... END`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaCaseNotNullQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaCaseNotNullQueryFunction(EntitySchemaCaseNotNullQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
QueryAlias | string | Псевдоним функции в SQL-запросе
WhenItems | EntitySchemaCaseNotNullQueryFunctionWhenItems | Коллекция условий
HasWhenItems | bool | Признак наличия хотя бы одного условия
ElseExpression | EntitySchemaQueryExpression | Выражение предложения ELSE

### Методы

* **void SpecifyQueryAlias(string queryAlias)**
Задаёт псевдоним функции в результирующем SQL-запросе.

Параметр | Описание
---|---
queryAlias | Псевдоним

---

## Класс EntitySchemaSystemValueQueryFunction

Возвращает выражение системного значения.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaSystemValueQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaSystemValueQueryFunction(EntitySchemaSystemValueQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
QueryAlias | string | Псевдоним функции в SQL-запросе
SystemValueName | string | Имя системного значения

### Методы

* **override QueryColumnExpression CreateQueryColumnExpression(DBSecurityEngine dbSecurityEngine)**
Возвращает выражение колонки запроса с учётом прав доступа.

Параметр | Описание
---|---
dbSecurityEngine | Экземпляр `BPMSoft.Core.DB.DBSecurityEngine`

---

## Класс EntitySchemaCurrentDateTimeQueryFunction

Текущая дата и время. SQL-аналог: `GETDATE()`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaCurrentDateTimeQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaCurrentDateTimeQueryFunction(EntitySchemaCurrentDateTimeQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
SystemValueName | string | Имя системного значения

### Методы

* **override string GetCaption()** — заголовок функции.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaBaseCurrentDateQueryFunction

Базовый класс функций даты с поддержкой смещения (offset) в днях. Наследники: `EntitySchemaCurrentDateQueryFunction`, функции начала периода.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaBaseCurrentDateQueryFunction(EntitySchemaQuery parentQuery, int offset = 0) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос; **offset** — смещение в днях (по умолчанию 0)
EntitySchemaBaseCurrentDateQueryFunction(EntitySchemaQuery parentQuery, EntitySchemaQueryExpression expression, int offset = 0) | Создаёт экземпляр с выражением. Параметры: **parentQuery** — запрос; **expression** — выражение запроса; **offset** — смещение в днях
protected EntitySchemaBaseCurrentDateQueryFunction(EntitySchemaBaseCurrentDateQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
SystemValueName | string | Имя системного значения
Offset | int | Смещение в днях

### Методы

* **override string GetCaption()** — заголовок функции.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaCurrentDateQueryFunction

Текущая дата (без времени). Наследуется от `EntitySchemaBaseCurrentDateQueryFunction`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaCurrentDateQueryFunction(EntitySchemaQuery parentQuery, int offset = 0) | Создаёт экземпляр с указанным смещением. Параметры: **parentQuery** — запрос; **offset** — смещение в днях (по умолчанию 0)
EntitySchemaCurrentDateQueryFunction(EntitySchemaQuery parentQuery, EntitySchemaQueryExpression expression, int offset = 0) | Создаёт экземпляр с выражением и смещением. Параметры: **parentQuery** — запрос; **expression** — выражение запроса; **offset** — смещение в днях
EntitySchemaCurrentDateQueryFunction(EntitySchemaCurrentDateQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Методы

* **override string GetCaption()** — заголовок функции.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaDateToCurrentYearQueryFunction

Конвертирует выражение даты в такую же дату текущего года.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaDateToCurrentYearQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaDateToCurrentYearQueryFunction(EntitySchemaQuery parentQuery, EntitySchemaQueryExpression expression) | Создаёт экземпляр с выражением даты. Параметры: **parentQuery** — запрос; **expression** — выражение запроса
EntitySchemaDateToCurrentYearQueryFunction(EntitySchemaDateToCurrentYearQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
QueryAlias | string | Псевдоним функции в SQL-запросе
Expression | EntitySchemaQueryExpression | Выражение аргумента

### Методы

* **override string GetCaption()** — заголовок функции.
* **override object Clone()** — клон экземпляра.

---

## Функции начала периода

Группа классов-наследников `EntitySchemaBaseCurrentDateQueryFunction` (для дат) и `EntitySchemaBaseCurrentDateTimeQueryFunction` (для времени), вычисляющих начало определённого календарного периода. Все имеют идентичную структуру: три конструктора, методы `GetCaption()` и `Clone()`.

### Сводная таблица

Класс | Базовый класс | Описание | Единица offset
---|---|---|---
EntitySchemaStartOfCurrentWeekQueryFunction | EntitySchemaBaseCurrentDateQueryFunction | Начало текущей недели | дни
EntitySchemaStartOfCurrentMonthQueryFunction | EntitySchemaBaseCurrentDateQueryFunction | Начало текущего месяца | дни
EntitySchemaStartOfCurrentQuarterQueryFunction | EntitySchemaBaseCurrentDateQueryFunction | Начало текущего квартала | дни
EntitySchemaStartOfCurrentHalfYearQueryFunction | EntitySchemaBaseCurrentDateQueryFunction | Начало текущего полугодия | дни
EntitySchemaStartOfCurrentYearQueryFunction | EntitySchemaBaseCurrentDateQueryFunction | Начало текущего года | дни
EntitySchemaStartOfCurrentHourQueryFunction | EntitySchemaBaseCurrentDateTimeQueryFunction | Начало текущего часа | часы

### Общие конструкторы

У каждого класса `EntitySchemaStartOfCurrent<Period>QueryFunction` — три конструктора:

1. **(EntitySchemaQuery parentQuery, int offset = 0)** — создаёт экземпляр с указанным смещением относительно базовой даты.
   - **parentQuery** — запрос к схеме объекта;
   - **offset** — смещение (по умолчанию 0).

2. **(EntitySchemaQuery parentQuery, EntitySchemaQueryExpression expression, int offset = 0)** — создаёт экземпляр с выражением и смещением.
   - **parentQuery** — запрос к схеме объекта;
   - **expression** — выражение запроса;
   - **offset** — смещение (по умолчанию 0).

3. **(EntitySchemaStartOfCurrent\<Period\>QueryFunction source)** — клон переданного экземпляра.
   - **source** — исходный экземпляр.

### Общие методы

* **override string GetCaption()** — заголовок функции.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaBaseCurrentDateTimeQueryFunction

Базовый класс функций даты/времени с поддержкой смещения (offset). Наследник: `EntitySchemaStartOfCurrentHourQueryFunction`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaBaseCurrentDateTimeQueryFunction(EntitySchemaQuery parentQuery, int offset = 0) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос; **offset** — смещение (по умолчанию 0)
EntitySchemaBaseCurrentDateTimeQueryFunction(EntitySchemaBaseCurrentDateTimeQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
SystemValueName | string | Имя системного значения

---

## Класс EntitySchemaCurrentTimeQueryFunction

Текущее время.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaCurrentTimeQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaCurrentTimeQueryFunction(EntitySchemaCurrentTimeQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
SystemValueName | string | Имя системного значения

### Методы

* **override string GetCaption()** — заголовок функции.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaCurrentUserQueryFunction

Текущий пользователь (SysAdminUnit).

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaCurrentUserQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaCurrentUserQueryFunction(EntitySchemaCurrentUserQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
SystemValueName | string | Имя системного значения

### Методы

* **override string GetCaption()** — заголовок функции.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaCurrentUserContactQueryFunction

Контакт текущего пользователя.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaCurrentUserContactQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaCurrentUserContactQueryFunction(EntitySchemaCurrentUserContactQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
SystemValueName | string | Имя системного значения

### Методы

* **override string GetCaption()** — заголовок функции.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaCurrentUserAccountQueryFunction

Контрагент текущего пользователя.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaCurrentUserAccountQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaCurrentUserAccountQueryFunction(EntitySchemaCurrentUserAccountQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
SystemValueName | string | Имя системного значения

### Методы

* **override string GetCaption()** — заголовок функции.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaDatePartQueryFunction

Извлечение части даты. SQL-аналог: `DATEPART(interval, expression)`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaDatePartQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — экземпляр `EntitySchemaQuery`
EntitySchemaDatePartQueryFunction(EntitySchemaQuery parentQuery, EntitySchemaDatePartQueryFunctionInterval interval, EntitySchemaQueryExpression expression) | Создаёт экземпляр с указанной частью даты и выражением. Параметры: **parentQuery** — экземпляр `EntitySchemaQuery`; **interval** — часть даты; **expression** — выражение запроса
EntitySchemaDatePartQueryFunction(EntitySchemaDatePartQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
QueryAlias | string | Псевдоним функции в SQL-запросе
Interval | EntitySchemaDatePartQueryFunctionInterval | Часть даты, возвращаемая функцией
Expression | EntitySchemaQueryExpression | Выражение аргумента

### Методы

* **override void WriteMetaData(DataWriter writer)**
Сериализация функции.

Параметр | Описание
---|---
writer | Экземпляр `BPMSoft.Common.DataWriter`

* **override QueryColumnExpression CreateQueryColumnExpression(DBSecurityEngine dbSecurityEngine)**
Возвращает выражение колонки запроса с учётом прав доступа.

Параметр | Описание
---|---
dbSecurityEngine | Объект `BPMSoft.Core.DB.DBSecurityEngine`

* **override DataValueType GetResultDataValueType(DataValueTypeManager dataValueTypeManager)**
Возвращает тип данных результата.

Параметр | Описание
---|---
dataValueTypeManager | Менеджер типов данных

* **override bool GetIsSupportedDataValueType(DataValueType dataValueType)**
Проверяет тип данных результата.

Параметр | Описание
---|---
dataValueType | Тип данных

* **override string GetCaption()** — заголовок функции.
* **override EntitySchemaQueryExpressionCollection GetArguments()** — коллекция аргументов.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaUpperQueryFunction

Преобразование к верхнему регистру. SQL-аналог: `UPPER(expression)`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaUpperQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaUpperQueryFunction(EntitySchemaQuery parentQuery, EntitySchemaQueryExpression expression) | Создаёт экземпляр с выражением. Параметры: **parentQuery** — запрос; **expression** — выражение запроса
EntitySchemaUpperQueryFunction(EntitySchemaUpperQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
QueryAlias | string | Псевдоним функции в SQL-запросе
Expression | EntitySchemaQueryExpression | Выражение аргумента

### Методы

* **override string GetCaption()** — заголовок функции.
* **override EntitySchemaQueryExpressionCollection GetArguments()** — коллекция аргументов.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaCastQueryFunction

Приведение типа. SQL-аналог: `CAST(expression AS castType)`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaCastQueryFunction(EntitySchemaQuery parentQuery, DBDataValueType castType) | Создаёт экземпляр с целевым типом данных. Параметры: **parentQuery** — запрос; **castType** — целевой тип
EntitySchemaCastQueryFunction(EntitySchemaQuery parentQuery, EntitySchemaQueryExpression expression, DBDataValueType castType) | Создаёт экземпляр с выражением и целевым типом. Параметры: **parentQuery** — запрос; **expression** — выражение запроса; **castType** — целевой тип
EntitySchemaCastQueryFunction(EntitySchemaCastQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
QueryAlias | string | Псевдоним функции в SQL-запросе
Expression | EntitySchemaQueryExpression | Выражение аргумента
CastType | DBDataValueType | Целевой тип данных

### Методы

* **override string GetCaption()** — заголовок функции.
* **override EntitySchemaQueryExpressionCollection GetArguments()** — коллекция аргументов.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaTrimQueryFunction

Удаление начальных и конечных пробелов. SQL-аналог: `TRIM(expression)`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaTrimQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaTrimQueryFunction(EntitySchemaQuery parentQuery, EntitySchemaQueryExpression expression) | Создаёт экземпляр с выражением. Параметры: **parentQuery** — запрос; **expression** — выражение запроса
EntitySchemaTrimQueryFunction(EntitySchemaTrimQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
QueryAlias | string | Псевдоним функции в SQL-запросе
Expression | EntitySchemaQueryExpression | Выражение аргумента

### Методы

* **override string GetCaption()** — заголовок функции.
* **override EntitySchemaQueryExpressionCollection GetArguments()** — коллекция аргументов.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaLengthQueryFunction

Длина строкового выражения. SQL-аналог: `LEN(expression)`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaLengthQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaLengthQueryFunction(EntitySchemaQuery parentQuery, EntitySchemaQueryExpression expression) | Создаёт экземпляр с выражением. Параметры: **parentQuery** — запрос; **expression** — выражение запроса
EntitySchemaLengthQueryFunction(EntitySchemaLengthQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
QueryAlias | string | Псевдоним функции в SQL-запросе
Expression | EntitySchemaQueryExpression | Выражение аргумента

### Методы

* **override string GetCaption()** — заголовок функции.
* **override EntitySchemaQueryExpressionCollection GetArguments()** — коллекция аргументов.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaConcatQueryFunction

Конкатенация строк. SQL-аналог: `CONCAT(expr1, expr2, ...)`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaConcatQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaConcatQueryFunction(EntitySchemaQuery parentQuery, EntitySchemaQueryExpression[] expressions) | Создаёт экземпляр с массивом выражений. Параметры: **parentQuery** — запрос; **expressions** — массив выражений
EntitySchemaConcatQueryFunction(EntitySchemaConcatQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
QueryAlias | string | Псевдоним функции в SQL-запросе
Expressions | EntitySchemaQueryExpressionCollection | Коллекция выражений аргументов
HasExpressions | bool | Признак наличия хотя бы одного аргумента

### Методы

* **override string GetCaption()** — заголовок функции.
* **override EntitySchemaQueryExpressionCollection GetArguments()** — коллекция аргументов.
* **override object Clone()** — клон экземпляра.

---

## Класс EntitySchemaWindowQueryFunction

Оконная функция SQL. SQL-аналог: `<function> OVER (PARTITION BY ... ORDER BY ...)`.

### Конструкторы

Конструктор | Описание
---|---
EntitySchemaWindowQueryFunction(EntitySchemaQuery parentQuery) | Создаёт экземпляр для заданного ESQ. Параметры: **parentQuery** — запрос к схеме объекта
EntitySchemaWindowQueryFunction(EntitySchemaQueryExpression function, EntitySchemaQuery esq) | Создаёт экземпляр с вложенной функцией. Параметры: **function** — вложенная функция; **esq** — запрос к схеме объекта
EntitySchemaWindowQueryFunction(EntitySchemaQueryExpression function, EntitySchemaQuery esq, EntitySchemaQueryExpression partitionBy = null, EntitySchemaQueryExpression orderBy = null) | Создаёт экземпляр с вложенной функцией, секциями PARTITION BY и ORDER BY. Параметры: **function** — вложенная функция; **esq** — запрос; **partitionBy** — выражение PARTITION BY; **orderBy** — выражение ORDER BY
EntitySchemaWindowQueryFunction(EntitySchemaQueryFunction source) | Клон из базового типа. Параметры: **source** — исходная функция
EntitySchemaWindowQueryFunction(EntitySchemaWindowQueryFunction source) | Клон переданного экземпляра. Параметры: **source** — исходный экземпляр

### Свойства

Свойство | Тип | Описание
---|---|---
QueryAlias | string | Псевдоним функции в SQL-запросе
InnerFunction | EntitySchemaQueryExpression | Вложенная функция
PartitionByExpression | EntitySchemaQueryExpression | Выражение PARTITION BY
OrderByExpression | EntitySchemaQueryExpression | Выражение ORDER BY

### Методы

* **override string GetCaption()** — заголовок функции.
* **override EntitySchemaQueryExpressionCollection GetArguments()** — коллекция аргументов.
* **override object Clone()** — клон экземпляра.

---

## Связанные темы

- [Доступ к данным через ORM](./dostup-k-dannym-cherez-orm.md) — использование ESQ и агрегация.
- [Класс EntitySchemaQuery](./klass-entityschemaquery-dannye.md) — AddColumn(function), CreateFilter.
- [Класс QueryFunction](./klass-queryfunction.md) — функции для прямого SQL (BPMSoft.Core.DB).
