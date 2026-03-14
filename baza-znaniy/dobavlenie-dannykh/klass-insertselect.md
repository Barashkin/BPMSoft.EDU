---
title: "Класс InsertSelect"
description: "Построитель SQL INSERT INTO ... SELECT (BPMSoft.Core.DB) для массового копирования без ORM."
keywords: [InsertSelect, BPMSoft.Core.DB, INSERT SELECT, массовое копирование]
related_classes: [InsertSelect, Select, Insert]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Добавление данных"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/dobavlenie-dannykh/klass-insertselect/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Добавление данных***

[↑ К оглавлению](../../INDEX.md)

# Класс InsertSelect

> **Назначение:** построение и выполнение SQL `INSERT INTO ... SELECT ...` в пространстве имён `BPMSoft.Core.DB`. Копирование данных на стороне СУБД одним запросом без загрузки в память. Права не проверяются, события Entity не вызываются. Подробнее: [Библиотека .NET классов](../biblioteka-net-klassov.md).

### Insert vs InsertSelect

| Критерий | `Insert` | `InsertSelect` |
|----------|----------|----------------|
| Источник данных | Явные значения / параметры | Результат `Select` |
| SQL | `INSERT INTO ... VALUES (...)` | `INSERT INTO ... SELECT ... FROM ...` |
| Применение | Вставка единичных записей | Массовое копирование между таблицами |

## Конструкторы

| Конструктор | Описание |
|-------------|----------|
| `InsertSelect(UserConnection userConnection)` | Создаёт экземпляр для заданного подключения |
| `InsertSelect(InsertSelect source)` | Клонирует существующий экземпляр |

## Свойства

| Свойство | Тип | Описание |
|----------|-----|----------|
| `UserConnection` | `UserConnection` | Контекст подключения |
| `Source` | `ModifyQuerySource` | Целевая таблица |
| `Parameters` | `QueryParameterCollection` | Параметры запроса |
| `HasParameters` | `bool` | Наличие параметров |
| `BuildParametersAsValue` | `bool` | Встраивать значения параметров в текст SQL |
| `Columns` | `ModifyQueryColumnValueCollection` | Целевые колонки |
| `Select` | `Select` | Подзапрос-источник данных |

## Методы

### Построение запроса

| Метод | Возвращает | Описание |
|-------|-----------|----------|
| `Into(string schemaName)` | `InsertSelect` | Задаёт целевую таблицу по имени схемы |
| `Into(ModifyQuerySource source)` | `InsertSelect` | Задаёт целевую таблицу через объект источника |
| `Set(params string[] columnAliases)` | `InsertSelect` | Задаёт целевые колонки по именам |
| `Set(IEnumerable<string> columnAliases)` | `InsertSelect` | Задаёт целевые колонки из коллекции |
| `Set(params ModifyQueryColumn[] columns)` | `InsertSelect` | Задаёт целевые колонки через объекты |
| `Set(IEnumerable<ModifyQueryColumn> columns)` | `InsertSelect` | Задаёт целевые колонки из коллекции объектов |
| `FromSelect(Select subSelect)` | `InsertSelect` | Задаёт подзапрос-источник данных |
| `FromSelect(Query subQuery)` | `InsertSelect` | Задаёт подзапрос-источник (обобщённый тип) |

Порядок колонок в `Set` должен соответствовать порядку колонок в `Select`-подзапросе.

### Выполнение и управление

| Метод | Возвращает | Описание |
|-------|-----------|----------|
| `Execute()` | `int` | Выполняет запрос, возвращает количество вставленных строк |
| `Execute(DBExecutor dbExecutor)` | `int` | Выполняет через указанный `DBExecutor` (для транзакций) |
| `ResetCachedSqlText()` | `void` | Сбрасывает кэшированный SQL |
| `GetUsingParameters()` | `QueryParameterCollection` | Возвращает используемые параметры |
| `ResetParameters()` | `void` | Очищает параметры |
| `SetParameterValue(string name, object value)` | `void` | Устанавливает значение параметра по имени |
| `InitializeParameters()` | `void` | Инициализирует коллекцию параметров |

## Примеры

### Копирование с фильтрацией

Скопировать города из одной страны в пользовательскую таблицу:

```csharp
var selectQuery = new Select(UserConnection)
    .Column("Name")
    .Column("CountryId")
    .From("City")
    .Where("CountryId").IsEqual(Column.Parameter(russiaId)) as Select;

var insertSelect = new InsertSelect(UserConnection)
    .Into("UsrCityBackup")
    .Set("Name", "CountryId")
    .FromSelect(selectQuery);

int rows = insertSelect.Execute();
```

Генерируемый SQL:

```sql
INSERT INTO [UsrCityBackup] ([Name], [CountryId])
SELECT [Name], [CountryId]
FROM [City]
WHERE [CountryId] = @P1
```

### Вставка с вычисляемыми значениями

Параметры (`Column.Parameter()`) можно использовать в `Select` для подстановки констант:

```csharp
var selectQuery = new Select(UserConnection)
    .Column(Column.Parameter("Активность для"))
    .Column("Id")
    .From("Contact")
    .Where("AccountId").IsEqual(Column.Parameter(accountId)) as Select;

new InsertSelect(UserConnection)
    .Into("Activity")
    .Set("Title", "ContactId")
    .FromSelect(selectQuery)
    .Execute();
```

### Выполнение в транзакции

```csharp
using (var dbExecutor = UserConnection.EnsureDBConnection())
{
    new InsertSelect(UserConnection)
        .Into("UsrArchive")
        .Set("Name", "AccountId")
        .FromSelect(
            new Select(UserConnection)
                .Column("Name").Column("AccountId")
                .From("Contact")
                .Where("ModifiedOn").IsLess(Column.Parameter(cutoffDate)) as Select)
        .Execute(dbExecutor);
}
```

## Связанные темы

- [Добавление данных с помощью подзапросов](dobavit-dannye-v-bazu-dannykh-s-pomoshchyu-podzaprosov.md) — практические примеры
- [Класс Insert](klass-insert.md) — вставка с явными значениями
- [Добавление данных в базу данных](dobavit-dannye-v-bazu-dannykh.md)
- [Прямой доступ к данным](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md)
