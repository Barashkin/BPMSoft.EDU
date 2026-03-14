---
title: "Получение данных из базы данных"
description: "Примеры прямого чтения данных классом BPMSoft.Core.DB.Select: фильтрация, JOIN, агрегация, HAVING, ExecuteScalar."
keywords: [Select, чтение данных, IDataReader, прямой доступ]
related_classes: [Select]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Чтение данных"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/chtenie-dannykh/poluchit-dannye-iz-bazy-dannykh/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Чтение данных***

[↑ К оглавлению](../../INDEX.md)

# Получение данных из базы данных

> **Назначение:** типовые примеры работы с классом `BPMSoft.Core.DB.Select` — прямые параметризованные SELECT без проверки прав и кэша. Для учёта прав и кэша используется [EntitySchemaQuery](../rabota-s-dannymi-cherez-orm-model/dostup-k-dannym-cherez-orm.md). См. [Прямой доступ к данным](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) для выбора между Select и ORM.

Во всех примерах используется вспомогательный метод **CreateJson()**, преобразующий `IDataReader` в JSON-массив.

```csharp
// Контекст: преобразование IDataReader в JSON-массив для примеров ниже.
// Предусловия: Newtonsoft.Json (JsonConvert).

private string CreateJson(IDataReader dataReader)
{
    var list = new List<dynamic>();
    var fields = new List<string>();
    for (int i = 0; i < dataReader.FieldCount; i++)
    {
        fields.Add(dataReader.GetName(i));
        }
    while (dataReader.Read())
    {
        dynamic exo = new System.Dynamic.ExpandoObject();
        foreach (var field in fields)
        {
            ((IDictionary<String, Object>)exo).Add(field, dataReader.GetColumnValue(field));
            }
        list.Add(exo);
        }
    return JsonConvert.SerializeObject(list);
    }
```

    
    

### Пример 1: выборка с фильтрацией

Выборка записей с фильтрацией по колонке. Параметры: имя таблицы, лимит, опционально колонка и значение фильтра.

```csharp
// Контекст: выборка до top записей из tableName с опциональным LIKE по filterColumn.
// Предусловия: UserConnection.

public string SelectColumns(string tableName, int top, string filterColumn, string filterValue)
{
    if (top <= 0)
    {
        top = 1;
        }
    var result = "{}";
    var select = new Select(UserConnection)
        .Top(top)
        .Column(Column.Asterisk())
        .From(tableName);
    if (!string.IsNullOrEmpty(filterColumn) && !string.IsNullOrEmpty(filterValue))
    {
        // Column.Parameter() обеспечивает параметризацию — защита от SQL-инъекций.
        select.Where(filterColumn).IsLike(Column.Parameter("FilterValue"))
            .WithParameter("FilterValue", filterValue);
        }
    using (DBExecutor dbExecutor = UserConnection.EnsureDBConnection())
    {
        using (IDataReader dataReader = select.ExecuteReader(dbExecutor))
        {
            result = CreateJson(dataReader);
            }
        }
    return result;
    }
```

    
    

### Пример 2: INNER JOIN и псевдонимы

Контакты с контрагентами через INNER JOIN; псевдонимы таблиц `As`.

```csharp
// Контекст: контакты и их контрагенты по PrimaryContactId.
// Предусловия: UserConnection, таблицы Contact и Account.

public string SelectAccountPrimaryContacts()
{
    var result = "{}";
    var select = new Select(UserConnection)
        .Column("C", "Id").As("ContactId")
        .Column("C", "Name").As("ContactName")
        .Column("A", "Id").As("AccountId")
        .Column("A", "Name").As("AccountName")
        .From("Contact").As("C")
        .Join(JoinType.Inner, "Account").As("A")
            .On("C", "Id").IsEqual("A", "PrimaryContactId")
        as Select;
    using (DBExecutor dbExecutor = UserConnection.EnsureDBConnection())
    {
        using (IDataReader dataReader = select.ExecuteReader(dbExecutor))
        {
            result = CreateJson(dataReader);
            }
        }
    return result;
    }
```

    
    

### Пример 3: агрегация, GROUP BY и HAVING

Отделы со средним возрастом сотрудников выше заданного порога, сортировка по убыванию среднего возраста.

```csharp
// Контекст: отделы с AVG(Age) > age, ORDER BY AverageAge DESC.
// Предусловия: UserConnection, таблицы Employee и Department.

public string SelectDepartmentsWithAverageAge(int age)
{
    var result = "{}";
    var select = new Select(UserConnection)
        .Column("Department", "Name").As("DepartmentName")
        .Column(Func.Avg("Employee", "Age")).As("AverageAge")
        .From("Employee")
        .Join(JoinType.Inner, "Department")
            .On("Employee", "DepartmentId").IsEqual("Department", "Id")
        .GroupBy("Department", "Name")
        .Having(Func.Avg("Employee", "Age")).IsGreater(Column.Parameter(age))
        .OrderByDesc("AverageAge")
        as Select;
    using (DBExecutor dbExecutor = UserConnection.EnsureDBConnection())
    {
        using (IDataReader dataReader = select.ExecuteReader(dbExecutor))
        {
            result = CreateJson(dataReader);
            }
        }
    return result;
    }
```

    
    

### Пример 4: скалярное значение (ExecuteScalar)

Первый столбец первой строки результата; `DBExecutor` не требуется.

```csharp
// Контекст: получение CityId по имени страны.
// Предусловия: UserConnection, таблица Country с колонками CityId, Name.

public string SelectCityIdByCountryName(string countryName)
{
    var select = new Select(UserConnection)
        .Column("CityId")
        .From("Country")
        .Where("Name").IsEqual(Column.Parameter(countryName)) as Select;
    // ExecuteScalar не требует явного DBExecutor — соединение создаётся внутри метода.
    return select.ExecuteScalar<Guid>().ToString();
    }
```

    
    

## Рекомендации

- Всегда используйте `Column.Parameter()` для передачи значений в условия — это обеспечивает параметризацию запросов и предотвращает SQL-инъекции.
- Оборачивайте работу с `IDataReader` в `using`-блоки для корректного освобождения ресурсов `DBExecutor`.
- Для запросов с учётом прав доступа и кэша сущностей применяйте `EntitySchemaQuery` вместо `Select`.
- При необходимости выполнить несколько запросов в одной транзакции, передавайте общий `DBExecutor` в каждый из них.

## Связанные темы

- [Класс Select — справочник API](klass-select.md) — методы и свойства.
- [Прямой доступ к данным](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) — выбор между Select и ORM.
- [Добавление данных в базу данных](../dobavlenie-dannykh/dobavit-dannye-v-bazu-dannykh.md) — класс Insert.
- [Доступ к данным через ORM](../rabota-s-dannymi-cherez-orm-model/dostup-k-dannym-cherez-orm.md) — EntitySchemaQuery.
