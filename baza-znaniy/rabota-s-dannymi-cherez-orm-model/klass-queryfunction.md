---
title: "Класс QueryFunction"
description: "Иерархия функций выражений для прямых SQL-запросов (Select, Insert, Update, Delete) без учёта прав."
keywords: [QueryFunction, BPMSoft.Core.DB, агрегация, ISNULL, CAST, DATEADD]
related_classes: [QueryFunction, EntitySchemaQueryFunction, Select, Insert, Update, Delete]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Работа с данными через ORM"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-dannymi-cherez-orm-model/klass-queryfunction/?version=1.9"
---

# Класс QueryFunction

> **Назначение:** иерархия функций выражений для прямых SQL-запросов (`Select`, `Insert`, `Update`, `Delete`) в пространстве имён `BPMSoft.Core.DB`. В отличие от `EntitySchemaQueryFunction`, не учитывает права доступа — используется для массовых и служебных операций.

## Иерархия классов

Класс | Описание
---|---
QueryFunction | Базовый класс функции выражения. От него наследуются все остальные классы
AggregationQueryFunction | Агрегирующая функция (SUM, COUNT, AVG, MIN, MAX и т. д.)
IsNullQueryFunction | Замена значений `null` замещающим выражением (`ISNULL`)
CreateGuidQueryFunction | Генерация нового идентификатора `GUID`
CurrentDateTimeQueryFunction | Текущая дата и время (`GETDATE` / `NOW`)
CoalesceQueryFunction | Первое не-`null` выражение из списка аргументов (`COALESCE`)
DatePartQueryFunction | Извлечение части значения даты/времени (`DATEPART`)
DateAddQueryFunction | Прибавление промежутка времени к дате (`DATEADD`)
DateDiffQueryFunction | Разница между двумя датами (`DATEDIFF`)
CastQueryFunction | Приведение выражения к заданному типу данных (`CAST`)
UpperQueryFunction | Преобразование строки в верхний регистр (`UPPER`)
CustomQueryFunction | Пользовательская SQL-функция с произвольным именем
DataLengthQueryFunction | Количество байтов, занимаемых выражением (`DATALENGTH`)
TrimQueryFunction | Удаление начальных и конечных пробелов (`TRIM`)
LengthQueryFunction | Длина строки в символах (`LEN`)
SubstringQueryFunction | Извлечение подстроки (`SUBSTRING`)
ConcatQueryFunction | Конкатенация строковых значений (`CONCAT`)
WindowQueryFunction | Оконная SQL-функция (`OVER`)

Подробнее: [Библиотека .NET классов](../biblioteka-net-klassov.md).

---

## API-справочник

### QueryFunction

Базовый абстрактный класс функции выражения.

### Методы

* **static QueryColumnExpression Negate(QueryFunction operand)**
  Возвращает выражение отрицания значения переданной функции.

Параметр | Описание
---|---
operand | Функция выражения

* **static QueryColumnExpression operator -(QueryFunction operand)**
  Перегрузка оператора отрицания.

Параметр | Описание
---|---
operand | Функция выражения

* **static QueryColumnExpression Add(QueryFunction leftOperand, QueryFunction rightOperand)**
  Арифметическое сложение двух функций выражения.

Параметр | Описание
---|---
leftOperand | Левый операнд
rightOperand | Правый операнд

* **static QueryColumnExpression operator +(QueryFunction leftOperand, QueryFunction rightOperand)**
  Перегрузка оператора сложения.

Параметр | Описание
---|---
leftOperand | Левый операнд
rightOperand | Правый операнд

* **static QueryColumnExpression Subtract(QueryFunction leftOperand, QueryFunction rightOperand)**
  Вычитание правой функции из левой.

Параметр | Описание
---|---
leftOperand | Левый операнд
rightOperand | Правый операнд

* **static QueryColumnExpression operator -(QueryFunction leftOperand, QueryFunction rightOperand)**
  Перегрузка оператора вычитания.

Параметр | Описание
---|---
leftOperand | Левый операнд
rightOperand | Правый операнд

* **static QueryColumnExpression Multiply(QueryFunction leftOperand, QueryFunction rightOperand)**
  Умножение двух функций выражения.

Параметр | Описание
---|---
leftOperand | Левый операнд
rightOperand | Правый операнд

* **static QueryColumnExpression operator \*(QueryFunction leftOperand, QueryFunction rightOperand)**
  Перегрузка оператора умножения.

Параметр | Описание
---|---
leftOperand | Левый операнд
rightOperand | Правый операнд

* **static QueryColumnExpression Divide(QueryFunction leftOperand, QueryFunction rightOperand)**
  Деление левой функции на правую.

Параметр | Описание
---|---
leftOperand | Левый операнд
rightOperand | Правый операнд

* **static QueryColumnExpression operator /(QueryFunction leftOperand, QueryFunction rightOperand)**
  Перегрузка оператора деления.

Параметр | Описание
---|---
leftOperand | Левый операнд
rightOperand | Правый операнд

* **abstract object Clone()**
  Создаёт копию текущего экземпляра.

* **abstract void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | Экземпляр `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **virtual void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет коллекцию параметров в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **QueryColumnExpressionCollection GetQueryColumnExpressions()**
  Возвращает коллекцию выражений колонки для текущей функции.

* **QueryColumnExpression GetQueryColumnExpression()**
  Возвращает выражение колонки для текущей функции.

---

## AggregationQueryFunction

Агрегирующая функция выражения (SUM, COUNT, AVG, MIN, MAX).

### Конструкторы

Конструктор | Описание
---|---
AggregationQueryFunction() | Экземпляр по умолчанию
AggregationQueryFunction(AggregationTypeStrict aggregationType, QueryColumnExpression expression) | С указанием типа агрегации и выражения колонки
AggregationQueryFunction(AggregationTypeStrict aggregationType, IQueryColumnExpressionConvertible expression) | С указанием типа агрегации и конвертируемого выражения
AggregationQueryFunction(AggregationQueryFunction source) | Клон переданного экземпляра

### Свойства

Свойство | Тип | Описание
---|---|---
AggregationType | AggregationTypeStrict | Тип агрегирующей функции
AggregationEvalType | AggregationEvalType | Область применения (All / Distinct)
Expression | QueryColumnExpression | Выражение аргумента

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

* **AggregationQueryFunction All()**
  Устанавливает область применения — ко всем значениям.

* **AggregationQueryFunction Distinct()**
  Устанавливает область применения — к уникальным значениям.

---

## IsNullQueryFunction

Замена значений `null` замещающим выражением. SQL-аналог: `ISNULL(expr, replacement)`.

### Конструкторы

Конструктор | Описание
---|---
IsNullQueryFunction() | Экземпляр по умолчанию
IsNullQueryFunction(QueryColumnExpression checkExpression, QueryColumnExpression replacementExpression) | С проверяемым и замещающим выражениями
IsNullQueryFunction(IQueryColumnExpressionConvertible checkExpression, IQueryColumnExpressionConvertible replacementExpression) | С конвертируемыми выражениями
IsNullQueryFunction(IsNullQueryFunction source) | Клон переданного экземпляра

### Свойства

Свойство | Тип | Описание
---|---|---
CheckExpression | QueryColumnExpression | Проверяемое на `null` выражение
ReplacementExpression | QueryColumnExpression | Замещающее выражение

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## CreateGuidQueryFunction

Генерация нового уникального идентификатора `GUID`. SQL-аналог: `NEWID()`.

### Конструкторы

Конструктор | Описание
---|---
CreateGuidQueryFunction() | Экземпляр по умолчанию
CreateGuidQueryFunction(CreateGuidQueryFunction source) | Клон переданного экземпляра

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## CurrentDateTimeQueryFunction

Текущая дата и время. SQL-аналог: `GETDATE()` / `NOW()`.

### Конструкторы

Конструктор | Описание
---|---
CurrentDateTimeQueryFunction() | Экземпляр по умолчанию
CurrentDateTimeQueryFunction(CurrentDateTimeQueryFunction source) | Клон переданного экземпляра

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## CoalesceQueryFunction

Возвращает первое не-`null` выражение из списка. SQL-аналог: `COALESCE(expr1, expr2, ...)`.

### Конструкторы

Конструктор | Описание
---|---
CoalesceQueryFunction() | Экземпляр по умолчанию
CoalesceQueryFunction(CoalesceQueryFunction source) | Клон переданного экземпляра
CoalesceQueryFunction(QueryColumnExpressionCollection expressions) | С коллекцией выражений
CoalesceQueryFunction(QueryColumnExpression[] expressions) | С массивом выражений
CoalesceQueryFunction(IQueryColumnExpressionConvertible[] expressions) | С массивом конвертируемых выражений

### Свойства

Свойство | Тип | Описание
---|---|---
Expressions | QueryColumnExpressionCollection | Коллекция выражений аргументов

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override object Clone()**
  Создаёт клон текущего экземпляра.

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

---

## DatePartQueryFunction

Извлечение части даты/времени. SQL-аналог: `DATEPART(interval, expr)`.

### Конструкторы

Конструктор | Описание
---|---
DatePartQueryFunction() | Экземпляр по умолчанию
DatePartQueryFunction(DatePartQueryFunctionInterval interval, QueryColumnExpression expression) | С указанием интервала и выражения
DatePartQueryFunction(DatePartQueryFunctionInterval interval, IQueryColumnExpressionConvertible expression) | С указанием интервала и конвертируемого выражения

### Свойства

Свойство | Тип | Описание
---|---|---
Expression | QueryColumnExpression | Выражение аргумента
Interval | DatePartQueryFunctionInterval | Извлекаемая часть даты
UseUtcOffset | bool | Использование смещения UTC
UtcOffset | int? | Значение смещения UTC

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## DateAddQueryFunction

Прибавление промежутка времени к дате. SQL-аналог: `DATEADD(interval, number, expr)`.

### Конструкторы

Конструктор | Описание
---|---
DateAddQueryFunction() | Экземпляр по умолчанию
DateAddQueryFunction(DatePartQueryFunctionInterval interval, int number, QueryColumnExpression expression) | С интервалом, числовым значением и выражением даты
DateAddQueryFunction(DatePartQueryFunctionInterval interval, IQueryColumnExpressionConvertible numberExpression, IQueryColumnExpressionConvertible expression) | С интервалом, выражением числа и выражением даты
DateAddQueryFunction(DatePartQueryFunctionInterval interval, int number, IQueryColumnExpressionConvertible expression) | С интервалом, числовым значением и конвертируемым выражением
DateAddQueryFunction(DateAddQueryFunction source) | Клон переданного экземпляра

### Свойства

Свойство | Тип | Описание
---|---|---
Expression | QueryColumnExpression | Выражение колонки с исходной датой
Interval | DatePartQueryFunctionInterval | Часть даты, к которой добавляется промежуток
Number | int | Добавляемый промежуток (целое число)
NumberExpression | QueryColumnExpression | Выражение, содержащее добавляемый промежуток

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## DateDiffQueryFunction

Разница между двумя датами. SQL-аналог: `DATEDIFF(interval, startDate, endDate)`.

### Конструкторы

Конструктор | Описание
---|---
DateDiffQueryFunction(DateDiffQueryFunctionInterval interval, QueryColumnExpression startDateExpression, QueryColumnExpression endDateExpression) | С интервалом, выражением начальной и конечной дат
DateDiffQueryFunction(DateDiffQueryFunctionInterval interval, IQueryColumnExpressionConvertible startDateExpression, IQueryColumnExpressionConvertible endDateExpression) | С конвертируемыми выражениями дат
DateDiffQueryFunction(DateDiffQueryFunction source) | Клон переданного экземпляра

### Свойства

Свойство | Тип | Описание
---|---|---
StartDateExpression | QueryColumnExpression | Выражение начальной даты
EndDateExpression | QueryColumnExpression | Выражение конечной даты
Interval | DateDiffQueryFunctionInterval | Единица измерения разницы

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## CastQueryFunction

Приведение выражения к заданному типу данных. SQL-аналог: `CAST(expr AS type)`.

### Конструкторы

Конструктор | Описание
---|---
CastQueryFunction(QueryColumnExpression expression, DBDataValueType castType) | С выражением и целевым типом
CastQueryFunction(IQueryColumnExpressionConvertible expression, DBDataValueType castType) | С конвертируемым выражением и целевым типом
CastQueryFunction(CastQueryFunction source) | Клон переданного экземпляра

### Свойства

Свойство | Тип | Описание
---|---|---
Expression | QueryColumnExpression | Выражение аргумента
CastType | DBDataValueType | Целевой тип данных

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## UpperQueryFunction

Преобразование строки в верхний регистр. SQL-аналог: `UPPER(expr)`.

### Конструкторы

Конструктор | Описание
---|---
UpperQueryFunction() | Экземпляр по умолчанию
UpperQueryFunction(QueryColumnExpression expression) | С выражением колонки
UpperQueryFunction(IQueryColumnExpressionConvertible expression) | С конвертируемым выражением
UpperQueryFunction(UpperQueryFunction source) | Клон переданного экземпляра

### Свойства

Свойство | Тип | Описание
---|---|---
Expression | QueryColumnExpression | Выражение аргумента

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## CustomQueryFunction

Пользовательская SQL-функция с произвольным именем и набором аргументов.

### Конструкторы

Конструктор | Описание
---|---
CustomQueryFunction() | Экземпляр по умолчанию
CustomQueryFunction(string functionName, QueryColumnExpressionCollection expressions) | С именем функции и коллекцией выражений
CustomQueryFunction(string functionName, QueryColumnExpression[] expressions) | С именем функции и массивом выражений
CustomQueryFunction(string functionName, IQueryColumnExpressionConvertible[] expressions) | С именем функции и массивом конвертируемых выражений
CustomQueryFunction(CustomQueryFunction source) | Клон переданного экземпляра

### Свойства

Свойство | Тип | Описание
---|---|---
Expressions | QueryColumnExpressionCollection | Коллекция выражений аргументов
FunctionName | string | Имя SQL-функции

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## DataLengthQueryFunction

Количество байтов, занимаемых выражением. SQL-аналог: `DATALENGTH(expr)`.

### Конструкторы

Конструктор | Описание
---|---
DataLengthQueryFunction() | Экземпляр по умолчанию
DataLengthQueryFunction(QueryColumnExpression expression) | С выражением колонки
DataLengthQueryFunction(IQueryColumnExpressionConvertible columnNameExpression) | С конвертируемым выражением
DataLengthQueryFunction(DataLengthQueryFunction source) | Клон переданного экземпляра

### Свойства

Свойство | Тип | Описание
---|---|---
Expression | QueryColumnExpression | Выражение аргумента

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## TrimQueryFunction

Удаление начальных и конечных пробелов. SQL-аналог: `LTRIM(RTRIM(expr))` / `TRIM(expr)`.

### Конструкторы

Конструктор | Описание
---|---
TrimQueryFunction(QueryColumnExpression expression) | С выражением колонки
TrimQueryFunction(IQueryColumnExpressionConvertible expression) | С конвертируемым выражением
TrimQueryFunction(TrimQueryFunction source) | Клон переданного экземпляра

### Свойства

Свойство | Тип | Описание
---|---|---
Expression | QueryColumnExpression | Выражение аргумента

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## LengthQueryFunction

Длина строки в символах. SQL-аналог: `LEN(expr)`.

### Конструкторы

Конструктор | Описание
---|---
LengthQueryFunction() | Экземпляр по умолчанию
LengthQueryFunction(QueryColumnExpression expression) | С выражением колонки
LengthQueryFunction(IQueryColumnExpressionConvertible expression) | С конвертируемым выражением
LengthQueryFunction(LengthQueryFunction source) | Клон переданного экземпляра

### Свойства

Свойство | Тип | Описание
---|---|---
Expression | QueryColumnExpression | Выражение аргумента

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## SubstringQueryFunction

Извлечение подстроки. SQL-аналог: `SUBSTRING(expr, start, length)`.

### Конструкторы

Конструктор | Описание
---|---
SubstringQueryFunction(QueryColumnExpression expression, int start, int length) | С выражением, начальной позицией и длиной
SubstringQueryFunction(IQueryColumnExpressionConvertible expression, int start, int length) | С конвертируемым выражением, начальной позицией и длиной
SubstringQueryFunction(SubstringQueryFunction source) | Клон переданного экземпляра

### Свойства

Свойство | Тип | Описание
---|---|---
Expression | QueryColumnExpression | Выражение аргумента
StartExpression | QueryColumnExpression | Начальная позиция подстроки
LengthExpression | QueryColumnExpression | Длина подстроки

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## ConcatQueryFunction

Конкатенация строковых значений. SQL-аналог: `CONCAT(expr1, expr2, ...)`.

### Конструкторы

Конструктор | Описание
---|---
ConcatQueryFunction(QueryColumnExpressionCollection expressions) | С коллекцией выражений
ConcatQueryFunction(ConcatQueryFunction source) | Клон переданного экземпляра

### Свойства

Свойство | Тип | Описание
---|---|---
Expressions | QueryColumnExpressionCollection | Коллекция выражений аргументов

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## WindowQueryFunction

Оконная SQL-функция. SQL-аналог: `func() OVER (PARTITION BY ... ORDER BY ...)`.

### Конструкторы

Конструктор | Описание
---|---
WindowQueryFunction(QueryFunction innerFunction) | С вложенной функцией
WindowQueryFunction(QueryFunction innerFunction, QueryColumnExpression partitionByExpression = null, QueryColumnExpression orderByExpression = null) | С вложенной функцией, выражениями PARTITION BY и ORDER BY
WindowQueryFunction(WindowQueryFunction source) | Клон переданного экземпляра

### Свойства

Свойство | Тип | Описание
---|---|---
InnerFunction | QueryFunction | Вложенная функция
PartitionByExpression | QueryColumnExpression | Выражение PARTITION BY
OrderByExpression | QueryColumnExpression | Выражение ORDER BY

### Методы

* **override void BuildSqlText(StringBuilder sb, DBEngine dbEngine)**
  Формирует текст SQL-запроса.

Параметр | Описание
---|---
sb | `StringBuilder` для формирования текста
dbEngine | Построитель запросов к БД

* **override void AddUsingParameters(QueryParameterCollection resultParameters)**
  Добавляет параметры в аргументы функции.

Параметр | Описание
---|---
resultParameters | Коллекция параметров запроса

* **override object Clone()**
  Создаёт клон текущего экземпляра.

---

## Связанные темы

- [Доступ к данным через ORM](./dostup-k-dannym-cherez-orm.md) — сравнение ORM и прямого доступа.
- [Класс EntitySchemaQueryFunction](./klass-entityschemaqueryfunction.md) — функции для ESQ с учётом прав.
- [Прямой доступ к данным](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) — использование Select/Insert/Update/Delete.
