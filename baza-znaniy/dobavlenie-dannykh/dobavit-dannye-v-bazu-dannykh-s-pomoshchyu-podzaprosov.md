---
title: "Добавление данных в базу данных с помощью подзапросов"
description: "Вставка данных классом InsertSelect (INSERT INTO ... SELECT ...) на стороне СУБД без ORM и прав."
keywords: [InsertSelect, подзапрос, массовая вставка, BPMSoft.Core.DB]
related_classes: [InsertSelect, Select, Insert]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Добавление данных"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/dobavlenie-dannykh/dobavit-dannye-v-bazu-dannykh-s-pomoshchyu-podzaprosov/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Добавление данных***

[↑ К оглавлению](../../INDEX.md)

# Добавление данных с помощью подзапросов

> **Назначение:** класс `InsertSelect` (`BPMSoft.Core.DB`) вставляет данные в таблицу на основе результата `SELECT`. Выполняется одним SQL `INSERT INTO ... SELECT ...` на стороне СУБД без загрузки в память. Не вызывает события Entity и не проверяет права.

## Пример: вставка записи со связью по имени

Добавление города с привязкой к стране через подзапрос. Идентификатор страны вычисляется на стороне БД — не нужно предварительно запрашивать его в приложении.

```csharp
public string InsertCityWithCountry(string cityName, string countryName)
{
    cityName = cityName ?? "Неизвестный город";
    countryName = countryName ?? "Неизвестная страна";

    var selectQuery = new Select(UserConnection)
        .Column(Column.Parameter(cityName))
        .Column("Id")
        .From("Country")
        .Where("Name").IsEqual(Column.Parameter(countryName)) as Select;

    var insertSelect = new InsertSelect(UserConnection)
        .Into("City")
        .Set("Name", "CountryId")
        .FromSelect(selectQuery);

    var affectedRows = insertSelect.Execute();
    return $"Добавлен город «{cityName}» (страна: «{countryName}»). Строк: {affectedRows}.";
}
```

Генерируемый SQL:

```sql
INSERT INTO [City] ([Name], [CountryId])
SELECT @P1, [Id]
FROM [Country]
WHERE [Name] = @P2
```

Обратите внимание: `Column.Parameter(cityName)` в `Select` подставляет константу как параметр SQL-запроса, а `Column("Id")` берёт значение из результата выборки. Порядок колонок в `Set("Name", "CountryId")` соответствует порядку колонок в `Select`.

## Пример: массовая вставка по условию

Создание активностей для всех контактов, удовлетворяющих условию. Одним запросом вставляется столько записей, сколько вернёт подзапрос.

```csharp
public string InsertAllContactsActivity(string activityName)
{
    activityName = activityName ?? "Неизвестная активность";

    var insertSelect = new InsertSelect(UserConnection)
        .Into("Activity")
        .Set("Title", "ContactId")
        .FromSelect(
            new Select(UserConnection)
                .Column(Column.Parameter(activityName))
                .Column("Id")
                .From("Contact")
                .Where("UsrOurFirm").IsEqual(Column.Const(true)) as Select);

    var affectedRows = insertSelect.Execute();
    return $"Создано записей Activity: {affectedRows} (название: «{activityName}»).";
}
```

Здесь `Column.Const(true)` генерирует литерал `1` (для `bit`/`boolean`), а не параметризованное значение. Для пользовательского ввода всегда используйте `Column.Parameter()`.

## Column.Parameter vs Column.Const

| Метод | SQL-результат | Применение |
|-------|-------------|-----------|
| `Column.Parameter(value)` | `@P1` (параметризация) | Пользовательские значения, переменные |
| `Column.Const(value)` | Литерал (`1`, `'text'`) | Фиксированные константы, известные на этапе компиляции |

`Column.Parameter()` предотвращает SQL-инъекции и позволяет СУБД кэшировать план выполнения. Предпочитайте его во всех случаях, кроме фиксированных булевых/числовых литералов.

## Рекомендации

- Убедитесь, что порядок и количество колонок в `Set()` совпадают с колонками в `Select`.
- Если подзапрос может вернуть 0 строк — `Execute()` вернёт 0, ошибки не будет.
- Для вставки с явными значениями (без подзапроса) используйте класс [Insert](klass-insert.md).
- При необходимости выполнения в транзакции — передайте `DBExecutor` в `Execute(dbExecutor)`.

## Связанные темы

- [Класс InsertSelect — справочник API](klass-insertselect.md) — методы и параметры.
- [Добавление данных в базу данных](dobavit-dannye-v-bazu-dannykh.md) — класс Insert.
- [Класс Insert](klass-insert.md) — вставка с явными значениями.
- [Прямой доступ к данным](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) — обзор прямого доступа.
