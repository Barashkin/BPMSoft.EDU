---
title: "Класс EntitySchemaQuery"
description: "Серверный query-builder для SELECT с учётом прав, фильтрами и кэшированием; генерирует SQL через GetSelectQuery()."
keywords: [EntitySchemaQuery, ESQ, AddColumn, Filters, GetEntityCollection]
related_classes: [EntitySchemaQuery, Entity, EntitySchemaQueryOptions, EntitySchemaQueryFunction]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Работа с данными через ORM"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-dannymi-cherez-orm-model/klass-entityschemaquery-dannye/?version=1.9"
---

# Класс EntitySchemaQuery

> **Назначение:** получение данных из таблиц с учётом прав текущего пользователя. Декларативное описание SELECT: колонки, фильтры, агрегации, пагинация. Пространство имён: `BPMSoft.Core.Entities`. Подробнее: [Библиотека .NET классов](../biblioteka-net-klassov.md).

## Конструкторы

Конструктор | Описание
---|---
EntitySchemaQuery(EntitySchema rootSchema) | Создаёт экземпляр класса с указанной корневой схемой. В качестве менеджера схем устанавливается менеджер переданного экземпляра корневой схемы
EntitySchemaQuery(EntitySchemaManager entitySchemaManager, string sourceSchemaName) | Создаёт экземпляр класса с указанным EntitySchemaManager и корневой схемой по имени sourceSchemaName
EntitySchemaQuery(EntitySchemaQuery source) | Создаёт клон переданного экземпляра

## Свойства

Свойство | Тип данных | Описание
---|---|---
Cache | BPMSoft.Core.Store.ICacheStore | Кэш запроса
CacheItemName | string | Имя элемента кэша
CanReadUncommitedData | bool | Определяет, попадут ли в результаты данные с незавершённой транзакцией
Caption | BPMSoft.Common.LocalizableString | Заголовок
ChunkSize | int | Количество строк в одном чанке
Columns | EntitySchemaQueryColumnCollection | Коллекция колонок текущего запроса
DataValueTypeManager | DataValueTypeManager | Менеджер типов данных
EntitySchemaManager | EntitySchemaManager | Менеджер схем объектов
Filters | EntitySchemaQueryFilterCollection | Коллекция фильтров текущего запроса
HideSecurityValue | bool | Определяет, будут ли скрыты значения зашифрованных колонок
IgnoreDisplayValues | bool | Определяет, будут ли использоваться отображаемые значения колонок
IsDistinct | bool | Убирать ли дубли в результирующем наборе данных
IsInherited | bool | Является ли запрос унаследованным
JoinRightState | QueryJoinRightLevel | Условие наложения прав при использовании связанных таблиц для администрируемых по записям схем
Manager | BPMSoft.Core.IManager | Менеджер схем
ManagerItem | BPMSoft.Core.IManagerItem | Элемент менеджера
Name | string | Имя представления
ParentCollection | EntitySchemaQueryCollection | Коллекция запросов, которой принадлежит текущий запрос
ParentEntitySchema | EntitySchema | Родительская схема запроса
PrimaryQueryColumn | EntitySchemaQueryColumn | Колонка, созданная по первичной колонке корневой схемы (заполняется при первом обращении)
QueryOptimize | bool | Разрешает оптимизацию запроса
RootSchema | EntitySchema | Корневая схема
RowCount | int | Количество возвращаемых строк
SchemaAliasPrefix | string | Префикс для создания псевдонимов схем
SkipRowCount | int | Количество строк, пропускаемых при возврате результата
UseAdminRights | bool | Определяет, будут ли учитываться права при построении запроса
UseLocalization | bool | Определяет, будут ли использоваться локализованные данные
UseOffsetFetchPaging | bool | Определяет возможность постраничного возврата результата
UseRecordDeactivation | bool | Определяет, будут ли данные исключены из фильтрации
AdminUnitRoleSources | int | Критерии фильтрации записей по источнику вхождения пользователя в роли. Значение по умолчанию: 0

Чтобы сформировать `AdminUnitRoleSources`, необходимо с помощью побитового ИЛИ `|` перечислить следующие константы из серверного класса `AdminUnitRoleSources`:

- ExplicitEntry
- Delegated
- FuncRoleFromOrgRole
- UpHierarchy
- AsManager
- All
- None

Правило работы: запись возвращается, только если у пользователя есть хотя бы одна роль с доступом к записи, и пользователь входит в эту роль в соответствии с указанными источниками.

## Методы

### AddAllSchemaColumns

* `void AddAllSchemaColumns(bool skipSystemColumns)`

Добавляет все колонки корневой схемы в коллекцию колонок текущего запроса.

Параметр | Описание
---|---
skipSystemColumns | Признак добавления системных колонок схемы

### AddColumn

* `EntitySchemaQueryColumn AddColumn(string columnPath, AggregationTypeStrict aggregationType, out EntitySchemaQuery subQuery)`

Создаёт и добавляет колонку в текущий запрос.

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы
aggregationType | Тип агрегирующей функции (`BPMSoft.Common.AggregationTypeStrict`)
subQuery | Ссылка на созданный подзапрос, помещённый в колонку

* `void AddColumn(EntitySchemaQueryColumn queryColumn)`

Добавляет готовый экземпляр колонки в коллекцию колонок текущего запроса.

Параметр | Описание
---|---
queryColumn | Экземпляр `EntitySchemaQueryColumn`

* `EntitySchemaQueryColumn AddColumn(string columnPath)`

Создаёт и добавляет колонку по пути относительно корневой схемы.

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы

* `EntitySchemaQueryColumn AddColumn(EntitySchemaQueryFunction function)`

Создаёт и добавляет колонку на основе функции.

Параметр | Описание
---|---
function | Экземпляр `EntitySchemaQueryFunction`

* `EntitySchemaQueryColumn AddColumn(object parameterValue, DataValueType parameterDataValueType)`

Создаёт и добавляет колонку-параметр.

Параметр | Описание
---|---
parameterValue | Значение параметра
parameterDataValueType | Тип значения параметра

* `EntitySchemaQueryColumn AddColumn(EntitySchemaQuery subQuery)`

Создаёт и добавляет колонку с подзапросом.

Параметр | Описание
---|---
subQuery | Ссылка на подзапрос, помещённый в колонку

### ClearCache

* `void ClearCache()`

Очищает кэш текущего запроса.

* `static void ClearDefCache(string cacheItemName)`

Удаляет из кэша элемент с заданным именем.

Параметр | Описание
---|---
cacheItemName | Имя удаляемого элемента

### Clone

* `object Clone()`

Создаёт клон текущего экземпляра `EntitySchemaQuery`.

### CreateAggregationEntitySchemaExpression

* `EntitySchemaQueryExpression CreateAggregationEntitySchemaExpression(string leftExprColumnPath, AggregationTypeStrict leftExprAggregationType)`

Возвращает выражение агрегирующей функции для колонки по заданному пути.

Параметр | Описание
---|---
leftExprColumnPath | Путь к колонке
leftExprAggregationType | Тип агрегации (`AggregationTypeStrict`)

### CreateParameterExpression

* `static EntitySchemaQueryExpression CreateParameterExpression(object parameterValue)`

Создаёт выражение для параметра запроса.

Параметр | Описание
---|---
parameterValue | Значение параметра

* `static EntitySchemaQueryExpression CreateParameterExpression(object parameterValue, DataValueType valueType)`

Создаёт выражение для параметра запроса с указанным типом данных.

Параметр | Описание
---|---
parameterValue | Значение параметра
valueType | Тип значения параметра

* `static EntitySchemaQueryExpression CreateParameterExpression(object parameterValue, string displayValue, DataValueType valueType)`

Создаёт выражение для параметра запроса с типом данных и отображаемым значением.

Параметр | Описание
---|---
parameterValue | Значение параметра
displayValue | Отображаемое значение параметра
valueType | Тип значения параметра

* `static IEnumerable CreateParameterExpressions(DataValueType valueType, params object[] parameterValues)`

Создаёт коллекцию выражений для параметров запроса с определённым типом данных.

Параметр | Описание
---|---
valueType | Тип значения параметров
parameterValues | Массив значений параметров

* `static IEnumerable CreateParameterExpressions(DataValueType valueType, IEnumerable<object> parameterValues)`

Создаёт коллекцию выражений для параметров запроса с определённым типом данных.

Параметр | Описание
---|---
valueType | Тип значения параметров
parameterValues | Коллекция значений параметров

### CreateSchemaColumnExpression

* `static EntitySchemaQueryExpression CreateSchemaColumnExpression(EntitySchemaQuery parentQuery, EntitySchema rootSchema, string columnPath, bool useCoalesceFunctionForMultiLookup, bool useDisplayValue)`

Возвращает выражение колонки схемы объекта.

Параметр | Описание
---|---
parentQuery | Запрос, для которого создаётся выражение колонки
rootSchema | Корневая схема
columnPath | Путь к колонке относительно корневой схемы
useCoalesceFunctionForMultiLookup | Использовать ли COALESCE для множественного справочника (по умолчанию true)
useDisplayValue | Использовать ли значение для отображения (по умолчанию false)

* `static EntitySchemaQueryExpression CreateSchemaColumnExpression(EntitySchema rootSchema, string columnPath, bool useCoalesceFunctionForMultiLookup)`

Возвращает выражение колонки схемы объекта.

Параметр | Описание
---|---
rootSchema | Корневая схема
columnPath | Путь к колонке относительно корневой схемы
useCoalesceFunctionForMultiLookup | Использовать ли COALESCE для множественного справочника (по умолчанию true)

* `EntitySchemaQueryExpression CreateSchemaColumnExpression(string columnPath, bool useCoalesceFunctionForMultiLookup)`

Возвращает выражение колонки схемы объекта.

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы
useCoalesceFunctionForMultiLookup | Использовать ли COALESCE для множественного справочника (по умолчанию true)

* `Enumerable CreateSchemaColumnExpressions(params string[] columnPaths)`

Возвращает коллекцию выражений колонок по массиву путей.

Параметр | Описание
---|---
columnPaths | Массив путей к колонкам относительно корневой схемы

* `IEnumerable CreateSchemaColumnExpressions(IEnumerable columnPaths, bool useCoalesceFunctionForMultiLookup)`

Возвращает коллекцию выражений колонок по заданной коллекции путей.

Параметр | Описание
---|---
columnPaths | Коллекция путей к колонкам относительно корневой схемы
useCoalesceFunctionForMultiLookup | Использовать ли COALESCE для множественного справочника (по умолчанию true)

### CreateSchemaColumnExpressionsWithoutCoalesce

* `IEnumerable CreateSchemaColumnExpressionsWithoutCoalesce(params string[] columnPaths)`

Возвращает коллекцию выражений колонок без применения COALESCE для колонок типа множественный справочник.

Параметр | Описание
---|---
columnPaths | Массив путей к колонкам относительно корневой схемы

### CreateSchemaColumnQueryExpression

* `static EntitySchemaQueryExpression CreateSchemaColumnQueryExpression(string columnPath, EntitySchema rootSchema, EntitySchemaColumn schemaColumn, bool useDisplayValue)`

Возвращает выражение запроса к схеме объекта по заданному пути к колонке, корневой схеме и экземпляру колонки. Позволяет выбрать между хранимым значением и значением для отображения.

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы
rootSchema | Корневая схема
schemaColumn | Экземпляр колонки схемы
useDisplayValue | Использовать ли значение для отображения (по умолчанию false)

* `static EntitySchemaQueryExpression CreateSchemaColumnQueryExpression(string columnPath, EntitySchema rootSchema, bool useDisplayValue)`

Возвращает выражение запроса к схеме объекта по заданному пути к колонке и корневой схеме.

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы
rootSchema | Корневая схема
useDisplayValue | Использовать ли значение для отображения (по умолчанию false)

### CreateSubEntitySchemaExpression

* `EntitySchemaQueryExpression CreateSubEntitySchemaExpression(string leftExprColumnPath)`

Возвращает выражение подзапроса к схеме объекта для колонки по заданному пути.

Параметр | Описание
---|---
leftExprColumnPath | Путь к колонке

### CreateAggregationFunction

* `EntitySchemaAggregationQueryFunction CreateAggregationFunction(AggregationTypeStrict aggregationType, string columnPath)`

Возвращает экземпляр агрегирующей функции с заданным типом агрегации для колонки.

Параметр | Описание
---|---
aggregationType | Тип агрегации (`AggregationTypeStrict`)
columnPath | Путь к колонке относительно корневой схемы

### CreateCaseNotNullFunction

* `EntitySchemaCaseNotNullQueryFunction CreateCaseNotNullFunction(params EntitySchemaCaseNotNullQueryFunctionWhenItem[] whenItems)`

Возвращает экземпляр CASE-функции для заданного массива выражений условий.

Параметр | Описание
---|---
whenItems | Массив выражений условий

### CreateCaseNotNullQueryFunctionWhenItem

* `EntitySchemaCaseNotNullQueryFunctionWhenItem CreateCaseNotNullQueryFunctionWhenItem(string whenColumnPath, object thenParameterValue)`

Возвращает экземпляр выражения для SQL-конструкции вида `WHEN <expr1> IS NOT NULL THEN <expr2>`.

Параметр | Описание
---|---
whenColumnPath | Путь к колонке выражения WHEN
thenParameterValue | Значение выражения THEN

### CreateCastFunction

* `EntitySchemaCastQueryFunction CreateCastFunction(string columnPath, DBDataValueType castType)`

Возвращает экземпляр CAST-функции для выражения колонки с указанным целевым типом данных.

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы
castType | Целевой тип данных (`DBDataValueType`)

### CreateCoalesceFunction

* `EntitySchemaCoalesceQueryFunction CreateCoalesceFunction(params string[] columnPaths)`

Возвращает экземпляр функции COALESCE — первое не равное NULL выражение из списка аргументов.

Параметр | Описание
---|---
columnPaths | Массив путей к колонкам относительно корневой схемы

* `static EntitySchemaCoalesceQueryFunction CreateCoalesceFunction(EntitySchemaQuery parentQuery, EntitySchema rootSchema, params string[] columnPaths)`

Возвращает экземпляр функции COALESCE для указанного родительского запроса.

Параметр | Описание
---|---
parentQuery | Запрос, для которого создаётся экземпляр функции
rootSchema | Корневая схема
columnPaths | Массив путей к колонкам относительно корневой схемы

* `static EntitySchemaCoalesceQueryFunction CreateCoalesceFunction(EntitySchema rootSchema, params string[] columnPaths)`

Возвращает экземпляр функции COALESCE для указанной корневой схемы.

Параметр | Описание
---|---
rootSchema | Корневая схема
columnPaths | Массив путей к колонкам относительно корневой схемы

### CreateConcatFunction

* `EntitySchemaConcatQueryFunction CreateConcatFunction(params EntitySchemaQueryExpression[] expressions)`

Возвращает экземпляр функции конкатенации строковых значений аргументов.

Параметр | Описание
---|---
expressions | Массив выражений `EntitySchemaQueryExpression`

### CreateDatePartFunction

* `EntitySchemaDatePartQueryFunction CreateDatePartFunction(EntitySchemaDatePartQueryFunctionInterval interval, string columnPath)`

Возвращает экземпляр DATEPART-функции для извлечения части даты (месяц, день, час, год, день недели и т.д.) из значения колонки.

Параметр | Описание
---|---
interval | Интервал даты (`EntitySchemaDatePartQueryFunctionInterval`)
columnPath | Путь к колонке относительно корневой схемы

### CreateDayFunction

* `EntitySchemaDatePartQueryFunction CreateDayFunction(string columnPath)`

Возвращает DATEPART-функцию для извлечения части даты [День].

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы

### CreateHourFunction

* `EntitySchemaDatePartQueryFunction CreateHourFunction(string columnPath)`

Возвращает DATEPART-функцию для извлечения части даты [Час].

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы

### CreateHourMinuteFunction

* `EntitySchemaDatePartQueryFunction CreateHourMinuteFunction(string columnPath)`

Возвращает DATEPART-функцию для извлечения части даты [Минута].

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы

### CreateMonthFunction

* `EntitySchemaDatePartQueryFunction CreateMonthFunction(string columnPath)`

Возвращает DATEPART-функцию для извлечения части даты [Месяц].

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы

### CreateWeekdayFunction

* `EntitySchemaDatePartQueryFunction CreateWeekdayFunction(string columnPath)`

Возвращает DATEPART-функцию для извлечения части даты [День недели].

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы

### CreateWeekFunction

* `EntitySchemaDatePartQueryFunction CreateWeekFunction(string columnPath)`

Возвращает DATEPART-функцию для извлечения части даты [Неделя].

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы

### CreateYearFunction

* `EntitySchemaDatePartQueryFunction CreateYearFunction(string columnPath)`

Возвращает DATEPART-функцию для извлечения части даты [Год].

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы

### CreateIsNullFunction

* `EntitySchemaIsNullQueryFunction CreateIsNullFunction(string checkColumnPath, string replacementColumnPath)`

Возвращает экземпляр функции ISNULL для колонок с проверяемым и замещающим значениями.

Параметр | Описание
---|---
checkColumnPath | Путь к проверяемой колонке
replacementColumnPath | Путь к колонке с замещающим значением

### CreateLengthFunction

* `EntitySchemaLengthQueryFunction CreateLengthFunction(string columnPath)`

Возвращает экземпляр функции LEN для колонки по заданному пути.

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы

* `EntitySchemaLengthQueryFunction CreateLengthFunction(params EntitySchemaQueryExpression[] expressions)`

Возвращает экземпляр функции LEN для заданного массива выражений.

Параметр | Описание
---|---
expressions | Массив выражений `EntitySchemaQueryExpression`

### CreateTrimFunction

* `EntitySchemaTrimQueryFunction CreateTrimFunction(string columnPath)`

Возвращает экземпляр функции TRIM для удаления начальных и конечных пробелов из выражения колонки.

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы

* `EntitySchemaTrimQueryFunction CreateTrimFunction(params EntitySchemaQueryExpression[] expressions)`

Возвращает экземпляр функции TRIM для заданного массива выражений.

Параметр | Описание
---|---
expressions | Массив выражений `EntitySchemaQueryExpression`

### CreateUpperFunction

* `EntitySchemaUpperQueryFunction CreateUpperFunction(string columnPath)`

Возвращает экземпляр функции UPPER для преобразования символов к верхнему регистру.

Параметр | Описание
---|---
columnPath | Путь к колонке относительно корневой схемы

### CreateCurrentDateFunction

* `EntitySchemaCurrentDateQueryFunction CreateCurrentDateFunction()`

Возвращает экземпляр функции, определяющей текущую дату.

### CreateCurrentDateTimeFunction

* `EntitySchemaCurrentDateTimeQueryFunction CreateCurrentDateTimeFunction()`

Возвращает экземпляр функции, определяющей текущие дату и время.

### CreateCurrentTimeFunction

* `EntitySchemaCurrentTimeQueryFunction CreateCurrentTimeFunction()`

Возвращает экземпляр функции, определяющей текущее время.

### CreateCurrentUserAccountFunction

* `EntitySchemaCurrentUserAccountQueryFunction CreateCurrentUserAccountFunction()`

Возвращает экземпляр функции, определяющей идентификатор контрагента текущего пользователя.

### CreateCurrentUserContactFunction

* `EntitySchemaCurrentUserContactQueryFunction CreateCurrentUserContactFunction()`

Возвращает экземпляр функции, определяющей идентификатор контакта текущего пользователя.

### CreateCurrentUserFunction

* `EntitySchemaCurrentUserQueryFunction CreateCurrentUserFunction()`

Возвращает экземпляр функции, определяющей текущего пользователя.

### CreateExistsFilter

* `EntitySchemaQueryFilter CreateExistsFilter(string rightExpressionColumnPath)`

Создаёт фильтр типа EXISTS для проверки наличия записей по заданному условию.

Параметр | Описание
---|---
rightExpressionColumnPath | Путь к колонке

### CreateFilter

* `IEntitySchemaQueryFilterItem CreateFilter(FilterComparisonType comparisonType, string leftExpressionColumnPath, params string[] rightExpressionColumnPaths)`

Создаёт фильтр запроса.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExpressionColumnPath | Путь к колонке левой части фильтра
rightExpressionColumnPaths | Массив путей к колонкам правой части фильтра

* `IEntitySchemaQueryFilterItem CreateFilter(FilterComparisonType comparisonType, string leftExpressionColumnPath, EntitySchemaQueryExpression rightExpression)`

Создаёт фильтр запроса с выражением в правой части.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExpressionColumnPath | Путь к колонке левой части фильтра
rightExpression | Выражение правой части фильтра

* `IEntitySchemaQueryFilterItem CreateFilter(FilterComparisonType comparisonType, string leftExpressionColumnPath, EntitySchemaQueryFunction rightExpressionValue)`

Создаёт фильтр запроса с функцией в правой части.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExpressionColumnPath | Путь к колонке левой части фильтра
rightExpressionValue | Экземпляр функции или подзапрос в правой части фильтра

* `IEntitySchemaQueryFilterItem CreateFilter(FilterComparisonType comparisonType, EntitySchemaQueryExpression leftExpression, EntitySchemaQueryMacrosType macrosType, int rightValue)`

Создаёт фильтр запроса с макросом и целочисленным значением.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExpression | Выражение левой части фильтра
macrosType | Тип макроса (`EntitySchemaQueryMacrosType`)
rightValue | Значение, обрабатываемое макросом

* `IEntitySchemaQueryFilterItem CreateFilter(FilterComparisonType comparisonType, EntitySchemaQueryExpression leftExpression, EntitySchemaQueryMacrosType macrosType, DateTime rightValue)`

Создаёт фильтр запроса с макросом и значением DateTime.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExpression | Выражение левой части фильтра
macrosType | Тип макроса (`EntitySchemaQueryMacrosType`)
rightValue | Значение, обрабатываемое макросом

* `IEntitySchemaQueryFilterItem CreateFilter(FilterComparisonType comparisonType, EntitySchemaQueryExpression leftExpression, EntitySchemaQueryMacrosType macrosType, DayOfWeek rightValue)`

Создаёт фильтр запроса с макросом и значением DayOfWeek.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExpression | Выражение левой части фильтра
macrosType | Тип макроса (`EntitySchemaQueryMacrosType`)
rightValue | Значение, обрабатываемое макросом

* `IEntitySchemaQueryFilterItem CreateFilter(FilterComparisonType comparisonType, string leftExpressionColumnPath, EntitySchemaQueryMacrosType macrosType, int rightValue)`

Создаёт фильтр запроса по пути к колонке с макросом и целочисленным значением.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExpressionColumnPath | Путь к колонке левой части фильтра
macrosType | Тип макроса (`EntitySchemaQueryMacrosType`)
rightValue | Значение, обрабатываемое макросом

* `IEntitySchemaQueryFilterItem CreateFilter(FilterComparisonType comparisonType, string leftExpressionColumnPath, EntitySchemaQueryMacrosType macrosType, DateTime rightValue)`

Создаёт фильтр запроса по пути к колонке с макросом и значением DateTime.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExpressionColumnPath | Путь к колонке левой части фильтра
macrosType | Тип макроса (`EntitySchemaQueryMacrosType`)
rightValue | Значение, обрабатываемое макросом

* `IEntitySchemaQueryFilterItem CreateFilter(FilterComparisonType comparisonType, string leftExpressionColumnPath, EntitySchemaQueryMacrosType macrosType, DayOfWeek rightValue)`

Создаёт фильтр запроса по пути к колонке с макросом и значением DayOfWeek.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExpressionColumnPath | Путь к колонке левой части фильтра
macrosType | Тип макроса (`EntitySchemaQueryMacrosType`)
rightValue | Значение, обрабатываемое макросом

* `IEntitySchemaQueryFilterItem CreateFilter(FilterComparisonType comparisonType, string leftExpressionColumnPath, EntitySchemaQuery rightExpressionValue)`

Создаёт фильтр запроса с подзапросом в правой части.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExpressionColumnPath | Путь к колонке левой части фильтра
rightExpressionValue | Подзапрос в правой части фильтра

* `EntitySchemaQueryFilter CreateFilter(FilterComparisonType comparisonType, string leftExprColumnPath, AggregationTypeStrict leftExprAggregationType, int rightExprParameterValue)`

Создаёт фильтр с агрегирующей функцией и целочисленным параметром.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExprColumnPath | Путь к колонке левой части фильтра
leftExprAggregationType | Тип агрегирующей функции
rightExprParameterValue | Значение параметра правой части фильтра

* `EntitySchemaQueryFilter CreateFilter(FilterComparisonType comparisonType, string leftExprColumnPath, AggregationTypeStrict leftExprAggregationType, double rightExprParameterValue)`

Создаёт фильтр с агрегирующей функцией и параметром типа double.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExprColumnPath | Путь к колонке левой части фильтра
leftExprAggregationType | Тип агрегирующей функции
rightExprParameterValue | Значение параметра правой части фильтра

* `EntitySchemaQueryFilter CreateFilter(FilterComparisonType comparisonType, string leftExprColumnPath, AggregationTypeStrict leftExprAggregationType, DateTime rightExprParameterValue)`

Создаёт фильтр с агрегирующей функцией и параметром типа DateTime.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExprColumnPath | Путь к колонке левой части фильтра
leftExprAggregationType | Тип агрегирующей функции
rightExprParameterValue | Значение параметра правой части фильтра

* `EntitySchemaQueryFilter CreateFilter(FilterComparisonType comparisonType, string leftExprColumnPath, AggregationTypeStrict leftExprAggregationType, string rightExprParameterValue)`

Создаёт фильтр с агрегирующей функцией и строковым параметром.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExprColumnPath | Путь к колонке левой части фильтра
leftExprAggregationType | Тип агрегирующей функции
rightExprParameterValue | Значение параметра правой части фильтра

* `EntitySchemaQueryFilter CreateFilter(FilterComparisonType comparisonType, string leftExprColumnPath, AggregationTypeStrict leftExprAggregationType, object rightExprParameterValue, out EntitySchemaQuery leftExprSubQuery)`

Создаёт фильтр с агрегирующей функцией и возвращает подзапрос.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExprColumnPath | Путь к колонке левой части фильтра
leftExprAggregationType | Тип агрегирующей функции
rightExprParameterValue | Значение параметра правой части фильтра
leftExprSubQuery | Возвращаемый подзапрос левой части (или первый подзапрос правой части, если левое выражение null)

* `IEntitySchemaQueryFilterItem CreateFilter(FilterComparisonType comparisonType, string leftExprColumnPath, AggregationTypeStrict leftExprAggregationType, EntitySchemaQueryMacrosType macrosType, int daysCount)`

Создаёт фильтр с агрегирующей функцией и макросом.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExprColumnPath | Путь к колонке левой части фильтра
leftExprAggregationType | Тип агрегирующей функции
macrosType | Тип макроса (`EntitySchemaQueryMacrosType`)
daysCount | Значение для макроса (по умолчанию 0)

* `IEntitySchemaQueryFilterItem CreateFilter(FilterComparisonType comparisonType, string leftExprColumnPath, AggregationTypeStrict leftExprAggregationType, EntitySchemaQueryMacrosType macrosType, out EntitySchemaQuery leftExprSubQuery, int daysCount)`

Создаёт фильтр с агрегирующей функцией, макросом и возвращает подзапрос.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExpressionColumnPath | Путь к колонке левой части фильтра
leftExprAggregationType | Тип агрегирующей функции
macrosType | Тип макроса (`EntitySchemaQueryMacrosType`)
leftExprSubQuery | Возвращаемый подзапрос левой части (или первый подзапрос правой части, если левое выражение null)
daysCount | Значение для макроса (по умолчанию 0)

### CreateFilterWithParameters

* `IEntitySchemaQueryFilterItem CreateFilterWithParameters(FilterComparisonType comparisonType, bool useDisplayValue, string leftExpressionColumnPath, params object[] rightExpressionParameterValues)`

Создаёт параметризированный фильтр с указанием типа значения колонки.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
useDisplayValue | true — значение для отображения; false — хранимое значение
leftExpressionColumnPath | Путь к колонке левой части фильтра
rightExpressionParameterValues | Коллекция значений параметров правой части фильтра

* `IEntitySchemaQueryFilterItem CreateFilterWithParameters(FilterComparisonType comparisonType, string leftExpressionColumnPath, params object[] rightExpressionParameterValues)`

Создаёт параметризированный фильтр.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExpressionColumnPath | Путь к колонке левой части фильтра
rightExpressionParameterValues | Коллекция значений параметров правой части фильтра

* `IEntitySchemaQueryFilterItem CreateFilterWithParameters(FilterComparisonType comparisonType, string leftExpressionColumnPath, IEnumerable<object> rightExpressionParameterValues, bool useDisplayValue)`

Создаёт параметризированный фильтр с коллекцией параметров и указанием типа значения.

Параметр | Описание
---|---
comparisonType | Тип сравнения (`FilterComparisonType`)
leftExpressionColumnPath | Путь к колонке левой части фильтра
rightExpressionParameterValues | Коллекция значений параметров правой части фильтра
useDisplayValue | true — значение для отображения; false — хранимое значение

* `static IEntitySchemaQueryFilterItem CreateFilterWithParameters(EntitySchemaQuery parentQuery, EntitySchema rootSchema, FilterComparisonType comparisonType, bool useDisplayValue, string leftExpressionColumnPath, params object[] rightExpressionParameterValues)`

Создаёт параметризированный фильтр для указанного родительского запроса и корневой схемы.

Параметр | Описание
---|---
parentQuery | Родительский запрос
rootSchema | Корневая схема
comparisonType | Тип сравнения (`FilterComparisonType`)
useDisplayValue | true — значение для отображения; false — хранимое значение
leftExpressionColumnPath | Путь к колонке левой части фильтра
rightExpressionParameterValues | Коллекция значений параметров правой части фильтра

* `static IEntitySchemaQueryFilterItem CreateFilterWithParameters(EntitySchema rootSchema, FilterComparisonType comparisonType, bool useDisplayValue, string leftExpressionColumnPath, params object[] rightExpressionParameterValues)`

Создаёт параметризированный фильтр для указанной корневой схемы.

Параметр | Описание
---|---
rootSchema | Корневая схема
comparisonType | Тип сравнения (`FilterComparisonType`)
useDisplayValue | true — значение для отображения; false — хранимое значение
leftExpressionColumnPath | Путь к колонке левой части фильтра
rightExpressionParameterValues | Коллекция значений параметров правой части фильтра

### CreateIsNotNullFilter

* `IEntitySchemaQueryFilterItem CreateIsNotNullFilter(string leftExpressionColumnPath)`

Создаёт фильтр IS NOT NULL для колонки по указанному пути.

Параметр | Описание
---|---
leftExpressionColumnPath | Путь к колонке левой части фильтра

### CreateIsNullFilter

* `IEntitySchemaQueryFilterItem CreateIsNullFilter(string leftExpressionColumnPath)`

Создаёт фильтр IS NULL для колонки по указанному пути.

Параметр | Описание
---|---
leftExpressionColumnPath | Путь к колонке левой части фильтра

### CreateNotExistsFilter

* `EntitySchemaQueryFilter CreateNotExistsFilter(string rightExpressionColumnPath)`

Создаёт фильтр типа NOT EXISTS для проверки отсутствия записей по заданному условию.

Параметр | Описание
---|---
rightExpressionColumnPath | Путь к колонке

### GetDataTable

* `DataTable GetDataTable(UserConnection userConnection)`

Возвращает результат выполнения запроса в виде `System.Data.DataTable`.

Параметр | Описание
---|---
userConnection | Пользовательское подключение

### GetDayOfWeekNumber

* `static int GetDayOfWeekNumber(UserConnection userConnection, DayOfWeek dayOfWeek)`

Возвращает порядковый номер дня недели с учётом региональных настроек.

Параметр | Описание
---|---
userConnection | Пользовательское подключение
dayOfWeek | День недели (`System.DayOfWeek`)

### GetEntity

* `Entity GetEntity(UserConnection userConnection, object primaryColumnValue)`

Возвращает экземпляр `Entity` по первичному ключу.

Параметр | Описание
---|---
userConnection | Пользовательское подключение
primaryColumnValue | Значение первичного ключа

### GetEntityCollection

* `EntityCollection GetEntityCollection(UserConnection userConnection, EntitySchemaQueryOptions options)`

Возвращает коллекцию `Entity` — результат выполнения запроса с дополнительными настройками.

Параметр | Описание
---|---
userConnection | Пользовательское подключение
options | Дополнительные настройки запроса (`EntitySchemaQueryOptions`)

* `EntityCollection GetEntityCollection(UserConnection userConnection)`

Возвращает коллекцию `Entity` — результат выполнения запроса.

Параметр | Описание
---|---
userConnection | Пользовательское подключение

### GetSchema

* `EntitySchema GetSchema()`

Возвращает экземпляр `EntitySchema` текущего запроса.

### GetSelectQuery

* `Select GetSelectQuery(UserConnection userConnection)`

Возвращает экземпляр `Select` — SQL-запрос на выборку данных.

Параметр | Описание
---|---
userConnection | Пользовательское подключение

* `Select GetSelectQuery(UserConnection userConnection, EntitySchemaQueryOptions options)`

Возвращает экземпляр `Select` с дополнительными настройками.

Параметр | Описание
---|---
userConnection | Пользовательское подключение
options | Дополнительные настройки запроса (`EntitySchemaQueryOptions`)

### GetSummaryColumns

* `EntitySchemaQueryColumnCollection GetSummaryColumns()`

Возвращает коллекцию колонок запроса, для которых вычисляются итоговые значения.

* `EntitySchemaQueryColumnCollection GetSummaryColumns(IEnumerable columnNames)`

Возвращает коллекцию колонок запроса для вычисления итоговых значений по заданным именам.

Параметр | Описание
---|---
columnNames | Коллекция имён колонок

### GetSummaryEntity

* `Entity GetSummaryEntity(UserConnection userConnection, EntitySchemaQueryColumnCollection summaryColumns)`

Возвращает `Entity` с итоговыми значениями для заданных колонок.

Параметр | Описание
---|---
userConnection | Пользовательское подключение
summaryColumns | Коллекция колонок для итоговых значений

* `Entity GetSummaryEntity(UserConnection userConnection)`

Возвращает `Entity` с итоговыми значениями.

Параметр | Описание
---|---
userConnection | Пользовательское подключение

* `Entity GetSummaryEntity(UserConnection userConnection, IEnumerable columnNames)`

Возвращает `Entity` с итоговыми значениями для указанных имён колонок.

Параметр | Описание
---|---
userConnection | Пользовательское подключение
columnNames | Коллекция имён колонок

* `Entity GetSummaryEntity(UserConnection userConnection, params string[] columnNames)`

Возвращает `Entity` с итоговыми значениями для указанного массива имён колонок.

Параметр | Описание
---|---
userConnection | Пользовательское подключение
columnNames | Массив имён колонок

### GetSummarySelectQuery

* `Select GetSummarySelectQuery(UserConnection userConnection, EntitySchemaQueryColumnCollection summaryColumns)`

Строит SQL-запрос на выборку итоговых значений для заданных колонок.

Параметр | Описание
---|---
userConnection | Пользовательское подключение
summaryColumns | Коллекция колонок для итоговых значений

* `Select GetSummarySelectQuery(UserConnection userConnection)`

Строит SQL-запрос на выборку итоговых значений.

Параметр | Описание
---|---
userConnection | Пользовательское подключение

* `Select GetSummarySelectQuery(UserConnection userConnection, IEnumerable columnNames)`

Строит SQL-запрос на выборку итоговых значений по коллекции имён колонок.

Параметр | Описание
---|---
userConnection | Пользовательское подключение
columnNames | Коллекция имён колонок

* `Select GetSummarySelectQuery(UserConnection userConnection, params string[] columnNames)`

Строит SQL-запрос на выборку итоговых значений по массиву имён колонок.

Параметр | Описание
---|---
userConnection | Пользовательское подключение
columnNames | Массив имён колонок

### GetTypedColumnValue

* `T GetTypedColumnValue<T>(Entity entity, string columnName)`

Возвращает типизированное значение колонки из переданного экземпляра `Entity`.

Параметр | Описание
---|---
entity | Экземпляр `Entity`
columnName | Имя колонки

### LoadDataTableData

* `void LoadDataTableData(UserConnection userConnection, DataTable dataTable)`

Загружает результат запроса в объект `System.Data.DataTable`.

Параметр | Описание
---|---
userConnection | Пользовательское подключение
dataTable | Объект `System.Data.DataTable`

* `void LoadDataTableData(UserConnection userConnection, DataTable dataTable, EntitySchemaQueryOptions options)`

Загружает результат запроса в `DataTable` с дополнительными настройками.

Параметр | Описание
---|---
userConnection | Пользовательское подключение
dataTable | Объект `System.Data.DataTable`
options | Дополнительные настройки запроса (`EntitySchemaQueryOptions`)

### RemoveColumn

* `void RemoveColumn(string columnName)`

Удаляет колонку из коллекции колонок текущего запроса.

Параметр | Описание
---|---
columnName | Имя колонки

### ResetSchema

* `void ResetSchema()`

Очищает схему текущего экземпляра `EntitySchemaQuery`.

### ResetSelectQuery

* `void ResetSelectQuery()`

Очищает запрос на выборку для текущего запроса.

### SetLocalizationCultureId

* `void SetLocalizationCultureId(System.Guid cultureId)`

Устанавливает идентификатор локальной культуры.

Параметр | Описание
---|---
cultureId | Идентификатор культуры

## Связанные темы

- [Доступ к данным через ORM](./dostup-k-dannym-cherez-orm.md) — пути колонок, фильтры, кэш.
- [Класс Entity](./klass-entity.md) — работа с результатом GetEntity/GetEntityCollection.
- [Класс EntitySchemaQueryOptions](./klass-entityschemaqueryoptions.md) — постраничный вывод.
- [Класс EntitySchemaQueryFunction](./klass-entityschemaqueryfunction.md) — функции в колонках и фильтрах.
- [Примеры EntitySchemaQuery](./poluchit-dannye-iz-bazy-dannykh-s-uchetom-prav-polzovatelya.md) — типовые сценарии.
