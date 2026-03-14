---
title: "Примеры запросов на выборку данных для модели машинного обучения"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/servis-mashinnogo-obucheniya/primery-zaprosov-na-vyborku-dannykh-dlya-modeli-mashinnogo-obucheniya/?version=1.9"
level: advanced
indexed_for_agents: true
section: "Сервис машинного обучения"
---
*[База знаний](../../INDEX.md) \| **Сервис машинного обучения***


[↑ К оглавлению](../../INDEX.md)

# Примеры запросов на выборку данных для модели машинного обучения

> **Назначение:** описание утилитного класса QueryExtensions и методов расширения для построения компактных запросов выборки данных для обучения и прогнозирования ML-моделей.

## Утилитный класс BPMSoft.Configuration.QueryExtensions

Класс **QueryExtensions** из утилитного компонента **BPMSoft.Configuration** содержит несколько методов расширения для объекта класса **BPMSoft.Core.DB.Select** , что позволяет создавать более компактные запросы. 

При использовании этих методов в качестве аргумента object sourceColumn могут быть переданы различные типы данных, которые будут преобразованы в объект класса **BPMSoft.Core.DB.QueryColumnExpression**. 

В числе допустимых типов находятся: 

  * Строка **System.String** , обозначающая название колонки в формате **TableAlias.ColumnName as ColumnAlias**(где TableAlias и ColumnAlias являются необязательными), символ «*» для выбора всех колонок;
  * Объект класса **BPMSoft.Core.DB.QueryColumnExpression** ;
  * Интерфейс **BPMSoft.Core.DB.IQueryColumnExpressionConvertible** , который будет сконвертирован;
  * Объект класса **BPMSoft.Core.DB.Select** как подзапрос.


Обратите внимание, если тип не поддерживается, то будет сгенерировано исключение. 

### public static Select Cols(this Select select, params object[] sourceColumns)

Добавляет в запрос указанные колонки или подвыражения. 

Используя расширяющий **метод Cols()** , вместо выражения: 
      
      1. new Select(userConnection)
        2. 	.Column("L", "Id")
        3. 	.Column("L", "QualifyStatusId")
        4. 	.Column("L", "LeadTypeId")
        5. 	.Column("L", "LeadSourceId") 
        6. 	.Column("L", "LeadMediumId").As("LeadChannel")
        7. 	.Column("L", "BusinesPhone").As("KnownBusinessPhone")
        8. 	.From("Lead").As("L");
    
    

можно записать: 
      
      1. new Select(userConnection).Cols(
        2. 	"L.Id",
        3. 	"L.QualifyStatusId",
        4. 	"L.LeadTypeId",
        5. 	"L.LeadSourceId",
        6. 	"L.LeadMediumId AS LeadChannel",
        7. 	"L.BusinesPhone AS KnownBusinessPhone")
        8. .From("Lead").As("L");
    
    

### public static Select Count(this Select select, object sourceColumn)

Добавляет в запрос агрегирующую колонку для вычисления количества непустых значений. 

Например, вместо: 
      
```javascript
var activitiesCount = new Select(userConnection)
.Column(Func.Count(Column.Asterisk()))
.From("Activity")
```

    
    

можно записать: 
      
```javascript
var activitiesCount = new Select(userConnection)
.Count("*") // Здесь можно указать и название колонки.
.From("Activity")
```

    
    

### public static Select Coalesce(this Select select, params object[] sourceColumns) 

Добавляет в запрос колонку с функцией определения первого значения, не равного NULL. 

Например, вместо: 
      
      1. new Select(userConnection)
        2. 	.Cols("L.Id")
        3. 	.Column(Func.Coalesce(
```javascript
Column.SourceColumn("L", "CountryId"),
Column.SourceColumn("L", "CountryId"),
Column.SourceColumn("L", "CountryId")))
.As("CountryId")
.From("Lead").As("L")
.LeftOuterJoin("Contact").As("C").On("L", "QualifiedContactId").IsEqual("C", "Id")
.LeftOuterJoin("Account").As("A").On("L", "QualifiedAccountId").IsEqual("A", "Id");
```

    
    

можно записать: 
      
      1. new Select(userConnection)
        2. 	.Cols("L.Id")
        3. 	.Coalesce("L.CountryId", "C.CountryId", "A.CountryId").As("CountryId")
        4. 	.From("Lead").As("L")
        5. 	.LeftOuterJoin("Contact").As("C").On("L", "QualifiedContactId").IsEqual("C", "Id")
        6. 	.LeftOuterJoin("Account").As("A").On("L", "QualifiedAccountId").IsEqual("A", "Id");
    
    

### public static Select DateDiff(this Select select, DateDiffQueryFunctionInterval interval, object startDateExpression, object endDateExpression)

Добавляет в запрос колонку с определением разницы дат. 

Например, вместо: 
      
      1. new Select(_userConnection)
        2. 	.Cols("Id")
        3. 	.Column(Func.DateDiff(DateDiffQueryFunctionInterval.Day,
```javascript
Column.SourceColumn("L", "CreatedOn"), Func.CurrentDateTime())).As("LeadAge")
.From("Lead").As("L");
```

    
    

можно записать: 
      
```javascript
var day = DateDiffQueryFunctionInterval.Day;
new Select(userConnection)
.Cols("L.Id")
.DateDiff(day, "L.CreatedOn", Func.CurrentDateTime()).As("LeadAge")
.From("Lead").As("L");
```

    
    

### public static Select IsNull(this Select select, object checkExpression, object replacementValue)

Добавляет в запрос колонку с функцией замены значения NULL замещающим выражением. 

Например, вместо: 
      
      1. new Select(userConnection).Cols("Id")
        2. 	.Column(Func.IsNull(
```javascript
Column.SourceColumn("L", "CreatedOn"),
Column.SourceColumn("L", "ModifiedOn")))
.From("Lead").As("L");
```

    
    

можно записать: 
      
      1. new Select(userConnection).Cols("L.Id")
        2. 	.IsNull("L.CreatedOn", "L.ModifiedOn")
        3. 	.From("Lead").As("L");
    
    

## Связанные темы

- [Сервис машинного обучения](./servis-mashinnogo-obucheniya.md) — обзор сервиса и настроек.
- [Справочник MLModel](./spravochnik-mlmodel.md) — поля справочника и TrainingSetQuery.
