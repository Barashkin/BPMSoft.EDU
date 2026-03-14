---
title: "Класс Insert"
description: "Построитель и исполнитель SQL INSERT (BPMSoft.Core.DB) без проверки прав и событий Entity."
keywords: [Insert, BPMSoft.Core.DB, прямой доступ, INSERT]
related_classes: [Insert, Select, InsertSelect]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Добавление данных"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/dobavlenie-dannykh/klass-insert/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Добавление данных***

[↑ К оглавлению](../../INDEX.md)

# Класс Insert

> **Назначение:** построение и выполнение SQL `INSERT` в пространстве имён `BPMSoft.Core.DB`. Прямой доступ к БД без ORM: права не проверяются, события Entity не вызываются, системные колонки не заполняются автоматически. Поддерживаются подзапросы в `Set` и множественная вставка через `Values()`. Подробнее: [Библиотека .NET классов](../biblioteka-net-klassov.md).

## Конструкторы

| Конструктор | Описание |
|-------------|----------|
| `Insert(UserConnection userConnection)` | Создаёт экземпляр для заданного подключения |
| `Insert(Insert source)` | Клонирует существующий экземпляр |

## Свойства

| Свойство | Тип | Описание |
|----------|-----|----------|
| `UserConnection` | `UserConnection` | Контекст подключения |
| `Source` | `ModifyQuerySource` | Целевая таблица |
| `Parameters` | `QueryParameterCollection` | Параметры запроса |
| `HasParameters` | `bool` | Наличие параметров |
| `BuildParametersAsValue` | `bool` | Встраивать значения параметров в текст SQL (по умолчанию `false`) |
| `ColumnValues` | `ModifyQueryColumnValueCollection` | Колонки и значения текущей записи |
| `ColumnValuesCollection` | `List<ModifyQueryColumnValueCollection>` | Коллекция наборов значений при множественной вставке |

## Методы

### Построение запроса

| Метод | Возвращает | Описание |
|-------|-----------|----------|
| `Into(string schemaName)` | `Insert` | Задаёт целевую таблицу по имени схемы |
| `Into(ModifyQuerySource source)` | `Insert` | Задаёт целевую таблицу через объект источника |
| `Set(string columnAlias, QueryColumnExpression expr)` | `Insert` | Присваивает колонке выражение |
| `Set(string columnAlias, QueryParameter param)` | `Insert` | Присваивает колонке параметр (`Column.Parameter(...)`) |
| `Set(string columnAlias, Select subSelect)` | `Insert` | Присваивает колонке результат подзапроса |
| `Set(string columnAlias, Query subQuery)` | `Insert` | Присваивает колонке результат подзапроса (обобщённый тип) |
| `Values()` | `Insert` | Начинает новый набор значений для множественной вставки |

### Выполнение и управление

| Метод | Возвращает | Описание |
|-------|-----------|----------|
| `Execute()` | `int` | Выполняет запрос, возвращает количество затронутых строк |
| `Execute(DBExecutor dbExecutor)` | `int` | Выполняет запрос через указанный `DBExecutor` (для транзакций) |
| `ResetCachedSqlText()` | `void` | Сбрасывает кэшированный SQL |
| `GetUsingParameters()` | `QueryParameterCollection` | Возвращает используемые параметры |
| `ResetParameters()` | `void` | Очищает параметры |
| `SetParameterValue(string name, object value)` | `void` | Устанавливает значение параметра по имени |
| `InitializeParameters()` | `void` | Инициализирует коллекцию параметров |

## Примеры

### Базовая вставка

```csharp
var insert = new Insert(UserConnection)
    .Into("Account")
    .Set("Name", Column.Parameter("Новый контрагент"));
int rows = insert.Execute();
```

### Вставка с подзапросом

```csharp
var insert = new Insert(UserConnection)
    .Into("Contact")
    .Set("Name", Column.Parameter("Иванов"))
    .Set("AccountId",
        new Select(UserConnection)
            .Top(1).Column("Id")
            .From("Account")
            .Where("Name").IsEqual(Column.Parameter("Наша компания")));
insert.Execute();
```

### Множественная вставка

```csharp
var insert = new Insert(UserConnection)
    .Into("City")
    .Set("Name", Column.Parameter("Москва"))
    .Values()
    .Set("Name", Column.Parameter("Казань"));
insert.Execute();
```

### Выполнение в транзакции

```csharp
using (var dbExecutor = UserConnection.EnsureDBConnection())
{
    new Insert(UserConnection)
        .Into("Account")
        .Set("Name", Column.Parameter("Компания A"))
        .Execute(dbExecutor);

    new Insert(UserConnection)
        .Into("Account")
        .Set("Name", Column.Parameter("Компания B"))
        .Execute(dbExecutor);
}
```

## Связанные темы

- [Добавление данных в базу данных](dobavit-dannye-v-bazu-dannykh.md) — примеры использования
- [Класс InsertSelect](klass-insertselect.md) — вставка из подзапроса
- [Прямой доступ к данным](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md)
- [Работа с данными через ORM-модель](../rabota-s-dannymi-cherez-orm-model.md) — альтернативный подход через Entity
