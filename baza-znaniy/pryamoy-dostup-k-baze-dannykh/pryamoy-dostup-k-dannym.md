---
title: "Прямой доступ к данным"
description: "Обзор прямого доступа к БД: два подхода (ORM и прямой SQL), классы Select, Insert, Update, Delete, DBExecutor."
keywords: [прямой доступ, Select, Insert, Update, Delete, DBExecutor, BPMSoft.Core.DB]
related_classes: [Select, Insert, Update, Delete, EntitySchemaQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Прямой доступ к базе данных"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Прямой доступ к базе данных***

[↑ К оглавлению](../../INDEX.md)

# Прямой доступ к данным

> **Назначение:** сравнение двух способов доступа к БД — ORM-модель (объектный доступ с правами и кэшем) и прямой доступ (формирование и выполнение SQL напрямую). Описание классов ядра для прямого доступа.

Два способа доступа к базе данных:

- **ORM-модель** — слой для работы с данными как с объектами; учитывает права и кэш. См. [Доступ к данным через ORM](../rabota-s-dannymi-cherez-orm-model/dostup-k-dannym-cherez-orm.md).
- **Прямой доступ** — формирование и выполнение SQL-запросов напрямую.

Рекомендуется использовать ORM для бизнес-логики. Для прямого доступа применяются классы ядра: 

  * **BPMSoft.Core.DB.Select** — для получения записей из таблиц базы данных;
  * **BPMSoft.Core.DB.Insert** — для добавления записей в таблицы базы данных;
  * **BPMSoft.Core.DB.InsertSelect** — для добавления записей в таблицу базы данных на основе других записей из таблицы базы данных;
  * **BPMSoft.Core.DB.Update** — для изменения записей в таблице базы данных;
  * **BPMSoft.Core.DB.UpdateSelect** — для изменения записей в таблице базы данных на основе других записей из таблицы базы данных;
  * **BPMSoft.Core.DB.Delete** — для удаления записей из таблицы базы данных;
  * **BPMSoft.Core.DB.DBExecutor** — для построения и выполнения сложных запросов к базе данных с разными условиями и соединениями.


## Получение данных из базы данных

Два класса для чтения данных:

- **BPMSoft.Core.DB.Select** — прямой доступ: построение SELECT с колонками, фильтрами и ограничениями.
- **BPMSoft.Core.Entities.EntitySchemaQuery** — доступ через ORM с учётом прав и кэша. См. [Доступ к данным через ORM](../rabota-s-dannymi-cherez-orm-model/dostup-k-dannym-cherez-orm.md).

Особенности **Select**: не проверяет права доступа; не использует кэш; возвращает `IDataReader` или скалярное значение. Для учёта прав и кэша используется **EntitySchemaQuery**. 

## Добавление данных в базу данных

Для того чтобы добавить новые данные в базу данных, нужно использовать специальные классы, которые предоставляет библиотека «BPMSoft.Core.DB». Эти классы помогают создавать и выполнять запросы к базе данных, которые называются INSERT-запросами. 

**INSERT-запрос** — это команда, которая указывает, какие данные и в какую таблицу нужно добавить. **Таблица** — это часть базы данных, которая состоит из строк и столбцов. **Строка** — это набор данных, который относится к одному объекту или событию. **Столбец** — это свойство или характеристика объекта или события. 

Для создания и выполнения INSERT-запросов можно использовать два класса: 

  * **BPMSoft.Core.DB.Insert**. Этот класс позволяет добавлять одну или несколько строк в таблицу за один раз. Для этого в методе Set нужно указать название колонки и значения для каждого столбца. Класс имеет метод «Values()», который создает новый набор данных для вставки. Если вызвать этот метод несколько раз, то можно добавить несколько строк в одном запросе;
  * **BPMSoft.Core.DB.InsertSelect**. Этот класс позволяет добавлять данные в таблицу из другой таблицы или из результата другого запроса. Для этого следует указать название таблицы, в которую нужно добавить данные, а также название таблицы или запроса, из которого нужно взять данные. Класс имеет метод «Select()», который определяет какие столбцы и из какой таблицы или запроса нужно выбрать для вставки.


После того как класс настроен, можно выполнить запрос с помощью метода **Execute()**. Этот метод вернет число, которое показывает сколько строк было добавлено в базу данных. 

Пример использования 
      
      1. // Пример использования класса Insert
```javascript
Insert insertRelationshipQuery = new Insert(UserConnection);
insertRelationshipQuery.Into("Relationship");
insertRelationshipQuery.Set("Active", Column.Parameter(true));
insertRelationshipQuery.Set("AccountBId", Column.Parameter(accountId));
insertRelationshipQuery.Set("RelationTypeId", Column.Parameter(relationTypeId));
insertRelationshipQuery.Set("AccountAId", Column.Parameter(parentId));
insertRelationshipQuery.Set("ReverseRelationTypeId", Column.Parameter(reverseRelationTypeId));
insertRelationshipQuery.Execute();
```

    
    

Класс умеет вставлять несколько строк за один запрос. Для этого нужно использовать метод **Values()**. Каждый раз, когда метод вызывается, он создает новый набор данных для вставки и принимает значения для столбцов с помощью метода **Set()**. Если в коллекции **ColumnsValuesCollection** есть больше одного набора данных, то запрос будет состоять из нескольких частей **Values()**. 

Пример многострочной вставки 
      
      1. new Insert(UserConnection)
        2. .Into("TableName")
        3. .Values()
        4. 	.Set("ColumnName1", Column.Parameter(1))
        5. 	.Set("ColumnName2", Column.Parameter(1))
        6. 	.Set("ColumnName3", Column.Parameter(1))
        7. .Values()
        8. 	.Set("ColumnName1", Column.Parameter(2))
        9. 	.Set("ColumnName2", Column.Parameter(2))
        10. 	.Set("ColumnName3", Column.Parameter(2))
        11. .Values()
        12. 	.Set("ColumnName1", Column.Parameter(3))
        13. 	.Set("ColumnName2", Column.Parameter(3))
        14. 	.Set("ColumnName3", Column.Parameter(3))
        15. 	.Execute();
    
    

Результат преобразования кода в SQL 
      
```sql
INSERT INTO [dbo].[TableName] (ColumnName1, ColumnName2, ColumnName3)
VALUES (1, 1, 1),
(2, 2, 2),
(3, 3, 3)
```

    
    

Для использования многострочного добавления данных нужно учитывать следующие особенности: 

  * Количество параметров в MS SQL не должно превышать 2100 при использовании «Column.Parameter» в выражении **Set()**. Это ограничение СУБД, которое нельзя обойти с помощью класса **BPMSoft.Core.DB.Insert**. Если параметров больше, то нужно разбить запрос на несколько подзапросов, как показано в примере выше;
  * Количество колонок и количество условий **Set()** должны совпадать. Это необходимо для корректного формирования запроса. Класс **BPMSoft.Core.DB.Insert** не проверяет это соответствие, поэтому разработчик должен самостоятельно контролировать это условие. Если колонок и условий **Set()** разное количество, то СУБД выдаст ошибку при выполнении запроса.


Пример кода, осуществляющего разбиение на подзапросы 
      
      1. // Пример разбиения Insert - запроса на части в базовой схеме ImportEntitiesDataProvider.
```csharp
/// <summary>
/// Возвращает коллекцию сущностей, разделенную по частям.
/// </summary>
private IEnumerable<IEnumerable<ImportEntity>> GetImportEntitiesChunks(IEnumerable<ImportEntity> entities,
    IEnumerable<ImportColumn> keyColumns)
{
    var entitiesList = entities.ToList();
    var columnsList = keyColumns.ToList();
    var maxParamsPerChunk = Math.Abs(MaxParametersCountPerQueryChunk / (columnsList.Count + 2));
    maxParamsPerChunk = Math.Min(MaxRowForInsertPerQueryChunk, maxParamsPerChunk);
    var chunksCount = (int)Math.Ceiling(entitiesList.Count / (double)maxParamsPerChunk);
    return entitiesList.SplitOnParts(chunksCount);
    }

/// <summary>
/// Сохраняет импортированные сущности в базу данных.
/// </summary>
private void InnerSaveImportEntitiesToDB(IEnumerable<ImportEntity> entities,
    IEnumerable<ImportColumn> keyColumns,
    Guid importSessionId)
{
    var importColumns = keyColumns.ToList();
    if (importColumns.IsEmpty())
    {
        return;
        }
    // Разделяем коллекцию сущностей на части.
    var entitiesList = GetImportEntitiesChunks(entities, importColumns);
    foreach (var entitiesBatch in entitiesList)
    {
        InsertBatchToDb(importSessionId, importColumns, entitiesBatch);
        }
    }

/// <summary>
/// Добавляем данные в базу данных.
/// </summary>
private void InsertBatchToDb(Guid importSessionId, List<ImportColumn> importColumns, IEnumerable<ImportEntity> entitiesBatch)
{
    try
    {
        // Вовзращает экземпляр класса Insert.
        var insertQuery = GetBufferedImportEntityInsertQuery();
        foreach (var importEntity in entitiesBatch)
        {
            insertQuery.Values();
            // Сопоставялет колонку со значением
            SetBufferedImportEntityInsertColumnValues(importEntity, insertQuery, importColumns);
            insertQuery.Set("ImportSessionId", Column.Parameter(importSessionId));
            insertQuery.Set(_importExcelRowIndex, Column.Parameter((int)importEntity.RowIndex));
            }
        insertQuery.Execute();
        }
    catch (Exception e)
    {
        OnBufferedImportEntitySaveDBError(new ErrorMessageEventArgs
            {
                ImportSessionId = importSessionId,
                Exception = e,
                Message = e.Message
                });
        }
    }
```

    
    

## Добавление данных в базу данных из выборки

Если вы хотите добавить в таблицу базы данных новые записи, основанные на данных из другой таблицы, вы можете использовать класс **BPMSoft.Core.DB.InsertSelect**. Этот класс позволяет создавать запросы, которые копируют данные из одной таблицы в другую с помощью INSERT INTO SELECT-команды. 

Класс **BPMSoft.Core.DB.InsertSelect** имеет одну важную особенность: он не проверяет права доступа текущего пользователя к таблицам базы данных. Это значит, что вы можете добавлять записи в любую таблицу, к которой у вас есть соединение. Однако, вы должны быть осторожны и не нарушать целостность данных. 

Пример использования класса InsertSelect в базовой схеме SysEntityRightsHelper.case.cs 
      
```javascript
public static int CopyEntityAdministrateByRecordsRights(UserConnection userConnection, CopyEntityRightsParams copyParams)
{
    // ..
    var sourceRightsSelect = new Select(userConnection)
    .Column(Column.Parameter(DateTime.UtcNow)).As("CreatedOn")
    .Column(Column.Parameter(userConnection.CurrentUser.ContactId)).As("CreatedById")
    .Column(Column.Parameter(DateTime.UtcNow)).As("ModifiedOn")
    .Column(Column.Parameter(userConnection.CurrentUser.ContactId)).As("ModifiedById")
    .Column(Column.Parameter(copyParams.TargetEntityId)).As("RecordId")
    .Column("srt", "SysAdminUnitId")
    .Column("srt", "Operation")
    .Column("srt", "RightLevel")
    .Column("srt", "Position")
    .Column(Column.Parameter(ManualRightSourceId)).As("SourceId")
    .From(sourceRightTableName).As("srt")
    .LeftOuterJoin(targetRightsSelect).As("trt")
    .On("srt", "SysAdminUnitId").IsEqual("trt", "SysAdminUnitId")
    .And("srt", "Operation").IsEqual("trt", "Operation")
    .Where("srt", "RecordId").IsEqual(Column.Parameter(copyParams.SourceEntityId))
    .And("trt", "Id").IsNull();
    var insertTargetRights = new InsertSelect(userConnection)
    .Into(targetRightTableName)
    .Set("CreatedOn", "CreatedById", "ModifiedOn", "ModifiedById", "RecordId", "SysAdminUnitId", "Operation", "RightLevel", "Position", "SourceId")
    .FromSelect(sourceRightsSelect);
    return insertTargetRights.Execute();
    }
```

    
    

## Изменение данных в базе данных

В BPMSoft существуют два класса, которые позволяют изменять данные в таблицах базы данных приложения. Это классы **BPMSoft.Core.DB.Update** и **BPMSoft.Core.DB.UpdateSelect**. 

  * **BPMSoft.Core.DB.Update** — класс для изменения данных. С помощью этого класса вы можете создавать и настраивать запросы, которые изменяют записи в одной или нескольких таблицах базы данных. Эти запросы называются UPDATE-запросами;
  * **BPMSoft.Core.DB.UpdateSelect** — класс для изменения данных на основании выборки. С помощью этого класса вы можете создавать и настраивать запросы, которые изменяют записи в одной или нескольких таблицах базы данных, используя данные из других таблиц. Эти запросы называются UPDATE FROM-запросами. Они позволяют использовать в качестве источника данных экземпляр класса **BPMSoft.Core.DB.Select** , который создает запросы на получение записей из таблиц базы данных. Таким образом, вы можете изменять данные в одной таблице на основе данных из другой таблицы.


После того как вы создадите и настроите экземпляр одного из этих классов, вы можете выполнить запрос к базе данных приложения и изменить нужные записи в таблицах. 

Пример использования класса Update 
      
```javascript
var update = new Update(UserConnection, "Contact")
.Set("Name", Column.Parameter(newName))
.Where ("Name").IsEqual(Column.Parameter(oldName));
var count  = update.Execute();
```

    
    

Пример использования класса UpdateSelect в схеме CampaignBaseFragmentSyncManager.CampaignElements.cs 
      
      1. // Данная схема доступна для версии BPMSoft Управление маркетингом.
        2.  
```javascript
protected virtual UpdateSelect GetUpdateInProgressParticipantsQuery(UserConnection userConnection)
{
    var update = new UpdateSelect(userConnection, CampaignParticipantTableName, "cp")
    .Set("CampaignItemId", Column.SourceColumn(CampaignParticipantOpTableName, "CampaignItemId"))
    .Set("StatusId", Column.SourceColumn(CampaignParticipantOpTableName, "StatusId"))
    .Set("StepCompleted", Column.SourceColumn(CampaignParticipantOpTableName, "StepCompleted"))
    .Set("StepModifiedOn", Column.SourceColumn(CampaignParticipantOpTableName, "StepModifiedOn"))
    .Set("StepCompletedOn", Column.SourceColumn(CampaignParticipantOpTableName, "StepCompletedOn"))
    .From(CampaignParticipantOpTableName, null)
    .Where(ParticipantsToSyncSelect.Condition)
    .And("cp", "Id").IsEqual(CampaignParticipantOpTableName, "CampaignParticipantId")
    .And("cp", "CampaignItemId").IsEqual(CampaignParticipantOpTableName, "InitialCampaignItemId")
    .And("cp", "StatusId").IsEqual(
        Column.Parameter(CoreCampaignConsts.CampaignParticipantInProgressStatusId)) as UpdateSelect;
    return update;
    }
```

    
    

## Удаление данных из базы данных

Класс **BPMSoft.Core.DB.Delete** позволяет удалять данные из таблиц базы данных приложения. 

**BPMSoft.Core.DB.Delete** — класс для создания запросов на удаление данных. С помощью этого класса вы можете создавать и настраивать запросы, которые удаляют записи из одной или нескольких таблиц базы данных. Эти запросы называются DELETE-запросами. Они позволяют задавать условия, по которым выбираются записи для удаления. 

После того как вы создадите и настроите экземпляр этого класса, вы можете выполнить запрос к базе данных приложения и удалить нужные записи из таблиц. 

Пример использования класса Delete 
      
```javascript
var delete = new Delete(UserConnection)
.From("Contact")
.Where("Name").IsEqual(Column.Parameter(name));
var count = delete.Execute();
```

    
    

## Многопоточная работа с базой данных

Класс **BPMSoft.Core.DB.DBExecutor** позволяет отправлять несколько запросов к базе данных одновременно через **UserConnection**. Это называется многопоточностью. Многопоточность может ускорить работу приложения, но также может вызвать проблемы с синхронизацией транзакций. **Транзакция** — это группа запросов, которые выполняются как единое целое. 

**BPMSoft.Core.DB.DBExecutor** — класс для создания и выполнения нескольких запросов в одной транзакции. С помощью этого класса вы можете создавать и настраивать запросы, которые будут отправлены к базе данных в одной транзакции. Вы можете использовать этот класс напрямую или через другие классы, например, через **EntitySchemaQuery**. 

Особенности работы с «DBExecutor»: 

  * Класс доступен только для одного пользователя. Вы не можете создавать новые экземпляры этого класса;
  * Класс работает с неуправляемыми ресурсами. Это значит, что вы должны освобождать эти ресурсы после использования. Для этого вы можете использовать оператор «using» или метод **Dispose()**. Оператор «using» автоматически освобождает ресурсы при выходе из блока кода. Метод **Dispose()** вы должны вызывать вручную. Кратко: предпочтительно оборачивать вызов в `using (var dbExecutor = UserConnection.EnsureDBConnection()) { ... }`. Подробнее: [оператор using (Microsoft)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using).


Для управления транзакциями используются следующие методы: 

  * **dbExecutor.StartTransaction** — старт транзакции;
  * **dbExecutor.CommitTransaction** — успешное завершение транзакции;  
Если вы не вызвали метод «dbExecutor.CommitTransaction» до выхода из блока «using», транзакция будет отменена автоматически. 
  * **dbExecutor.RollbackTransaction** — отмена транзакции.


При выполнении нескольких запросов в одной транзакции вы должны передавать «dbExecutor» в методы «Execute», «ExecuteReader», «ExecuteScalar». 

Ниже вы можете увидеть примеры кода с использованием **DBExecutor**. Вы не должны вызывать методы экземпляра «DBExecutor» в разных потоках одновременно. 

Пример правильного использования класса DBExecutor 
      
      1. // Первое использование экземпляра DBExecutor в основном потоке.
```javascript
using (DBExecutor dbExecutor = UserConnection.EnsureDBConnection()) {
    dbExecutor.StartTransaction();
    //...
    dbExecutor.CommitTransaction();
    }
//...
var select = (Select)new Select(UserConnection)
.Column("ColumnName")
.From("TableName")
.Where("Parameter")
.IsEqual(Column.Parameter("ParameterValue"));
// Повторное использование экземпляра DBExecutor в основном потоке.
using (DBExecutor dbExecutor = UserConnection.EnsureDBConnection()) {
    using (IDataReader dataReader = select.ExecuteReader(dbExecutor)) {
        while (dataReader.Read()) {
            //...
            }
        }
    }
```

    
    

Пример неправильного использования класса DBExecutor 
      
      1. // Создание параллельного потока.
```javascript
var task = new Task(() => {
        
        // Использование экземпляра DBExecutor в параллельном потоке.
        using (DBExecutor dbExecutor = UserConnection.EnsureDBConnection()) {
            dbExecutor.StartTransaction();
            //...
            dbExecutor.CommitTransaction();
            }
        });

// Запуск асинхронной задачи в параллельном потоке. Выполнение программы в основном потоке продолжается дальше.
task.Start();
//...
var select = (Select)new Select(UserConnection)
.Column("ColumnName")
.From("TableName")
.Where("Parameter")
.IsEqual(Column.Parameter("ParameterValue"));

// Использование экземпляра DBExecutor в основном потоке приведет к возникновению ошибки, поскольку экземпляр DBExecutor уже используется в параллельном потоке.
using (DBExecutor dbExecutor = UserConnection.EnsureDBConnection()) {
    using (IDataReader dataReader = select.ExecuteReader(dbExecutor)) {
        while (dataReader.Read()) {
            //...
            }
        }
    }
```

    
    

## Рекомендуем изучить

- [Доступ к данным через ORM](../rabota-s-dannymi-cherez-orm-model/dostup-k-dannym-cherez-orm.md)
- [Кэширование](../servernaya-razrabotka/keshirovanie.md)

## Связанные темы

- [Доступ к данным через ORM](../rabota-s-dannymi-cherez-orm-model/dostup-k-dannym-cherez-orm.md) — EntitySchemaQuery и Entity.
- [Операции с данными (back-end)](../operatsii-s-dannymi-back-end/pryamoy-dostup-k-dannym.md) — краткий обзор прямого доступа.
- [Чтение данных](../chtenie-dannykh/klass-select.md) — класс Select.
- [Добавление данных](../dobavlenie-dannykh/dobavit-dannye-v-bazu-dannykh.md) — классы Insert, InsertSelect.
- [Изменение данных](../izmenenie-dannykh/izmenit-dannye-v-baze-dannykh.md) — класс Update.
- [Удаление данных](../udalenie-dannykh/udalit-dannye-iz-bazy-dannykh.md) — класс Delete.
- [Конструктор запросов в базу данных](../magazin-prilozheniy/konstruktor-zaprosov.md) — приложение для запросов с учётом ORM.
- [Документация Microsoft — using](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using)
