---
title: "Класс Entity"
description: "Серверное представление записи БД: CRUD с учётом прав, событий и валидации (аналог ActiveRecord)."
keywords: [Entity, CRUD, Save, FetchFromDB, Delete, BPMSoft.Core.Entities]
related_classes: [Entity, EntitySchema, EntitySchemaQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Работа с данными через ORM"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-dannymi-cherez-orm-model/klass-entity/?version=1.9"
---

# Класс Entity

> **Назначение:** серверное представление одной записи БД (`BPMSoft.Core.Entities`). Обеспечивает создание, чтение, обновление и удаление с учётом прав доступа, событий жизненного цикла и валидации. Наследование: `object` → `Entity`. Подробнее: [Библиотека .NET классов](../biblioteka-net-klassov.md).

## Конструкторы

Конструктор  |  Описание
---|---
Entity(UserConnection userConnection)  |  Создает новый экземпляр класса Entity для заданного пользовательского подключения UserConnection
Entity(UserConnection userConnection, Guid schemaUId)  |  Создает новый экземпляр класса Entity для заданного пользовательского подключения UserConnection и схемы заданной идентификатором schemaUId
Entity(Entity source)  |  Создает экземпляр класса, являющийся клоном экземпляра, переданного в качестве аргумента

## Свойства

Свойство  |  Тип данных  |  Описание
---|---|---
ChangeType  |  EntityChangeType  |  Тип изменения состояния объекта (добавлен, изменен, удален, без изменений)
EntitySchemaManager  |  EntitySchemaManager  |  Экземпляр менеджера схемы объекта
EntitySchemaManagerName  |  string  |  Имя менеджера схемы объекта
HasColumnValues  |  bool  |  Определяет, имеет ли объект хотя бы одну колонку
HierarchyColumnValue  |  Guid  |  Значение колонки связи с родительской записью для иерархических объектов
InstanceUId  |  Guid  |  Идентификатор экземпляра объекта
IsDeletedFromDB  |  bool  |  Определяет, удален ли объект из базы данных
IsInColumnValueChanged  |  bool  |  Определяет, выполняется ли обработка события ColumnValueChanged
IsInColumnValueChanging  |  bool  |  Определяет, выполняется ли обработка события ColumnValueChanging
IsInDefColumnValuesSet  |  bool  |  Определяет, выполняется ли обработка события DefColumnValuesSet
IsInDeleted  |  bool  |  Определяет, выполняется ли обработка события Deleted
IsInDeleting  |  bool  |  Определяет, выполняется ли обработка события Deleting
IsInInserted  |  bool  |  Определяет, выполняется ли обработка события Inserted
IsInInserting  |  bool  |  Определяет, выполняется ли обработка события Inserting
IsInLoaded  |  bool  |  Определяет, выполняется ли обработка события Loaded
IsInLoading  |  bool  |  Определяет, выполняется ли обработка события Loading
IsInSaved  |  bool  |  Определяет, выполняется ли обработка события Saved
IsInSaveError  |  bool  |  Определяет, выполняется ли обработка события SaveError
IsInSaving  |  bool  |  Определяет, выполняется ли обработка события Saving
IsInUpdated  |  bool  |  Определяет, выполняется ли обработка события Updated
IsInUpdating  |  bool  |  Определяет, выполняется ли обработка события Updating
IsInValidating  |  bool  |  Определяет, выполняется ли обработка события Validating
IsSchemaInitialized  |  bool  |  Определяет, является ли схема объекта проинициализированной
LicOperationPrefix  |  string  |  Префикс лицензируемой операции
LoadState  |  EntityLoadState  |  Состояние загрузки объекта
PrimaryColumnValue  |  Guid  |  Идентификатор первичной колонки
PrimaryDisplayColumnValue  |  string  |  Значение для отображения первичной колонки
Process  |  Process  |  Встроенный процесс объекта
Schema  |  EntitySchema  |  Экземпляр схемы объекта
SchemaName  |  string  |  Имя схемы объекта
StoringState  |  StoringObjectState  |  Состояние объекта (изменен, добавлен, удален, без изменений)
UseAdminRights  |  bool  |  Определяет, будут ли учитываться права при вставке, обновлении, удалении и получении данных
UseDefRights  |  bool  |  Определяет, использовать ли права по умолчанию на объект
UseLazyLoad  |  bool  |  Определяет, использовать ли ленивую первоначальную загрузку данных объекта
UserConnection  |  UserConnection  |  Пользовательское подключение
ValidationMessageCollection  |  EntityValidationMessageCollection  |  Коллекция сообщений, выводимых при проверке объекта
ValueListSchemaManager  |  ValueListSchemaManager  |  Экземпляр менеджера перечислений объекта
ValueListSchemaManagerName  |  string  |  Имя менеджера перечислений объекта
EntityQueryOptimizer  |  ConfigureEntitySelectQueryOptimizer  |  Инициализирует и возвращает экземпляр оптимизатора запросов класса Entity

Свойства класса EntityQueryOptimizer:

  * **IsOptimizeFieldsWithUseModeNever** — свойство логического типа, которое определяет, следует ли оптимизировать поля с использованием режима «Никогда». По умолчанию оптимизация выключена.

## Методы

  * **void AddDefRights()**
Для данного объекта устанавливает права по умолчанию.
  * **void AddDefRights(Guid primaryColumnValue)**
Для данного объекта устанавливает права по умолчанию.

Параметр  |  Описание
---|---
primaryColumnValue  |  Идентификатор значения права доступа

  * **void AddDefRights(IEnumerable &lt;Guid&gt; primaryColumnValues)**
Для данного объекта устанавливает права по умолчанию.

Параметр  |  Описание
---|---
primaryColumnValues  |  Массив идентификаторов значений прав доступа

  * **virtual object Clone()**
Создает клон текущего экземпляра Entity.
  * **Insert CreateInsert(bool skipLookupColumnValues)**
Создает запрос на добавление данных в базу.

Параметр  |  Описание
---|---
skipLookupColumnValues  |  Признак добавления данных с учетом справочных колонок. По умолчанию установлено значение false.

  * **Update CreateUpdate(bool skipLookupColumnValues)**
Создает запрос на обновление данных в базе.

Параметр  |  Описание
---|---
skipLookupColumnValues  |  Параметр, определяющий необходимость добавления в базу данных колонок типа справочник. Если параметр равен true, то колонки типа справочник не будут добавлены в базу. Значение по умолчанию — false

  * **virtual bool Delete()**
Удаляет из базы данных запись объекта.
  * **virtual bool Delete(object keyValue)**
Удаляет из базы данных запись объекта.

Параметр  |  Описание
---|---
keyValue  |  Значение ключевого поля

  * **bool DeleteWithCancelProcess()**
Удаляет из базы данных запись объекта и отменяет запущенный процесс.
  * **static Entity DeserializeFromJson(UserConnection userConnection, string jsonValue)**
Создает объект типа Entity, используя пользовательское подключение userConnection, и заполняет значения его полей из указанной строки формата JSON jsonValue.

Параметр  |  Описание
---|---
userConnection  | Пользовательское подключение
jsonValue  |  Строка формата JSON

  * **bool ExistInDB(EntitySchemaColumn conditionColumn, object conditionValue)**
Определяет, существует ли в базе данных запись, отвечающая заданному условию запроса **conditionValue** к заданной колонке схемы объекта **conditionColumn**.

Параметр  |  Описание
---|---
conditionColumn  |  Колонка, для которой задается условие выборки
conditionValue  |  Значение колонки условия для выбираемых данных

  * **bool ExistInDB(string conditionColumnName, object conditionValue)**
Определяет, существует ли в базе данных запись, отвечающая заданному условию запроса **conditionValue** к заданной колонке схемы объекта **conditionColumnName**.

Параметр  |  Описание
---|---
conditionColumnName  |  Название колонки, для которой задается условие выборки
conditionValue  |  Значение колонки условия для выбираемых данных

  * **bool ExistInDB(object keyValue)**
Определяет, существует ли в базе данных запись с заданным первичным ключом **keyValue**.

Параметр  |  Описание
---|---
keyValue  |  Значение ключевого поля

  * **bool ExistInDB(Dictionary &lt;string, object&gt; conditions)**
Определяет, существует ли в базе данных запись, отвечающая заданным условиям из словаря **conditions**.

Параметр  |  Описание
---|---
conditions  |  Набор условий фильтрации выборки записей объекта

  * **bool FetchFromDB(EntitySchemaColumn conditionColumn, object conditionValue, bool useDisplayValues)**
По заданному условию загружает объект из базы данных.

Параметр  |  Описание
---|---
conditionColumn  |  Колонка, для которой задается условие выборки
conditionValue  |  Значение колонки условия для выбираемых данных
useDisplayValues  |  Признак получения в запросе первичных отображаемых значений. Если параметр равен true, в запросе будут возвращены первичные отображаемые значения

  * **bool FetchFromDB(string conditionColumnName, object conditionValue, bool useDisplayValues)**
По заданному условию загружает объект из базы данных.

Параметр  |  Описание
---|---
conditionColumnName  |  Название колонки, для которой задается условие выборки
conditionValue  |  Значение колонки условия для выбираемых данных
useDisplayValues  |  Признак получения в запросе первичных отображаемых значений. Если параметр равен true, в запросе будут возвращены первичные отображаемые значения

  * **bool FetchFromDB(object keyValue, bool useDisplayValues)**
По заданному условию загружает объект из базы данных.

Параметр  |  Описание
---|---
keyValue  |  Значение ключевого поля
useDisplayValues  |  Признак получения в запросе первичных отображаемых значений. Если параметр равен true, в запросе будут возвращены первичные отображаемые значения

  * **bool FetchFromDB(Dictionary &lt;string, object&gt; conditions, bool useDisplayValues)**
По заданному условию загружает объект из базы данных.

Параметр  |  Описание
---|---
conditions  |  Набор условий фильтрации выборки записей объекта
useDisplayValues  |  Признак получения в запросе первичных отображаемых значений. Если параметр равен true, в запросе будут возвращены первичные отображаемые значения

  * **bool FetchFromDB(EntitySchemaColumn conditionColumn, object conditionValue, IEnumerable &lt;EntitySchemaColumn&gt; columnsToFetch, bool useDisplayValues)**
По заданному условию загружает объект из базы данных.

Параметр  |  Описание
---|---
conditionColumn  |  Колонка, для которой задается условие выборки
conditionValue  |  Значение колонки условия для выбираемых данных
columnsToFetch  |  Список названий колонок, которые будут выбраны
useDisplayValues  |  Признак получения в запросе первичных отображаемых значений. Если параметр равен true, в запросе будут возвращены первичные отображаемые значения

  * **bool FetchFromDB(string conditionColumnName, object conditionValue, IEnumerable &lt;string&gt; columnNamesToFetch, bool useDisplayValues)**
По заданному условию загружает объект из базы данных.

Параметр  |  Описание
---|---
conditionColumnName  |  Название колонки, для которой задается условие выборки
conditionValue  |  Значение колонки условия для выбираемых данных
columnNamesToFetch  |  Список названий колонок, которые будут выбраны
useDisplayValues  |  Признак получения в запросе первичных отображаемых значений. Если параметр равен true, в запросе будут возвращены первичные отображаемые значения

  * **bool FetchPrimaryColumnFromDB(object keyValue)**
По заданному условию keyValue загружает из базы данных объект с первичной колонкой.

Параметр  |  Описание
---|---
keyValue  |  Значение ключевого поля

  * **bool FetchPrimaryInfoFromDB(EntitySchemaColumn conditionColumn, object conditionValue)**
По заданному условию загружает из базы данных объект с первичными колонками, включая колонку, первичную для отображения.

Параметр  |  Описание
---|---
conditionColumn  |  Колонка, для которой задается условие выборки
conditionValue  |  Значение колонки условия для выбираемых данных

  * **bool FetchPrimaryInfoFromDB(string conditionColumnName, object conditionValue)**
По заданному условию загружает из базы данных объект с первичными колонками, включая колонку, первичную для отображения.

Параметр  |  Описание
---|---
conditionColumnName  |  Название колонки, для которой задается условие выборки
conditionValue  |  Значение колонки условия для выбираемых данных

  * **byte[] GetBytesValue(string valueName)**
Возвращает значение заданной колонки объекта в виде массива байт.

Параметр  |  Описание
---|---
valueName  |  Имя колонки объекта

  * **IEnumerable &lt;EntityColumnValue&gt; GetChangedColumnValues()**
Возвращает коллекцию имен колонок объекта, которые были изменены.

  * **string GetColumnDisplayValue(EntitySchemaColumn column)**
Возвращает значение для отображения свойства объекта, соответствующее заданной колонке схемы объекта.

Параметр  |  Описание
---|---
column  |  Определенная колонка схемы объекта

  * **object GetColumnOldValue(string valueName)**
Возвращает предыдущее значение заданного свойства объекта.

Параметр  |  Описание
---|---
valueName  |  Имя колонки объекта

  * **object GetColumnOldValue(EntitySchemaColumn column)**
Возвращает предыдущее значение заданного свойства объекта.

Параметр  |  Описание
---|---
column  |  Определенная колонка схемы объекта

  * **virtual object GetColumnValue(string valueName)**
Возвращает значение колонки объекта с заданным именем, соответствующее переданной колонке схемы объекта.

Параметр  |  Описание
---|---
valueName  |  Имя колонки объекта

  * **virtual object GetColumnValue(EntitySchemaColumn column)**
Возвращает значение колонки объекта с заданным именем, соответствующее переданной колонке схемы объекта.

Параметр  |  Описание
---|---
column  |  Определенная колонка схемы объекта

  * **IEnumerable &lt;string&gt; GetColumnValueNames()**
Возвращает коллекцию имен колонок объекта.
  * **virtual bool GetIsColumnValueLoaded(string valueName)**
Определяет, загружено ли заданное свойство объекта.

Параметр  |  Описание
---|---
valueName  |  Имя колонки объекта

  * **bool GetIsColumnValueLoaded(EntitySchemaColumn column)**
Возвращает признак, определяющий, загружено ли заданное свойство объекта.

Параметр  |  Описание
---|---
column  |  Определенная колонка схемы объекта

  * **virtual MemoryStream GetStreamValue(string valueName)**
Возвращает преобразованное в экземпляр типа System.IO.MemoryStream значение переданной колонки схемы объекта.

Параметр  |  Описание
---|---
valueName  |  Имя колонки объекта

  * **TResult GetTypedColumnValue &lt;TResult&gt;(EntitySchemaColumn column)**
Возвращает типизированное значение свойства объекта, соответствующее заданной колонке схемы объекта.

Параметр  |  Описание
---|---
column  |  Определенная колонка схемы объекта

  * **TResult GetTypedOldColumnValue &lt;TResult&gt;(string valueName)**
Возвращает типизированное предыдущее значение свойства объекта, соответствующее заданной колонке схемы объекта.

Параметр  |  Описание
---|---
valueName  |  Имя колонки объекта

  * **TResult GetTypedOldColumnValue &lt;TResult&gt;(EntitySchemaColumn column)**
Возвращает типизированное предыдущее значение свойства объекта, соответствующее заданной колонке схемы объекта.

Параметр  |  Описание
---|---
column  |  Определенная колонка схемы объекта

  * **virtual bool InsertToDB(bool skipLookupColumnValues, bool validateRequired)**
Добавляет запись текущего объекта в базу данных.

Параметр  |  Описание
---|---
skipLookupColumnValues  |  Параметр, определяющий необходимость добавления в базу данных колонок типа справочник. Если параметр равен true, то колонки типа справочник не будут добавлены в базу. Значение по умолчанию — false
validateRequired  |  Параметр, определяющий необходимость проверки заполнения обязательных значений. Значение по умолчанию — true

  * **bool IsColumnValueLoaded(string valueName)**
Определяет, загружено ли значение свойства объекта с заданным именем.

Параметр  |  Описание
---|---
valueName  |  Имя колонки объекта

  * **bool IsColumnValueLoaded(EntitySchemaColumn column)**
Определяет, загружено ли значение свойства объекта с заданным именем.

Параметр  |  Описание
---|---
column  |  Определенная колонка схемы объекта

  * **virtual bool Load(DataRow dataRow)**
Заполняет объект переданными данными.

Параметр  |  Описание
---|---
dataRow  |  Экземпляр System.Data.DataRow, из которого загружаются данные в объект

  * **virtual bool Load(DataRow dataRow, Dictionary &lt;string, string&gt; columnMap)**
Заполняет объект переданными данными.

Параметр  |  Описание
---|---
dataRow  |  Экземпляр System.Data.DataRow, из которого загружаются данные в объект
columnMap  |  Свойства объекта, заполняемые данными

  * **virtual bool Load(IDataReader dataReader)**
Заполняет объект переданными данными.

Параметр  |  Описание
---|---
dataReader  |  Экземпляр System.Data.IDataReader, из которого загружаются данные

  * **virtual bool Load(IDataReader dataReader, IDictionary &lt;string, string&gt; columnMap)**
Заполняет объект переданными данными.

Параметр  |  Описание
---|---
dataReader  |  Экземпляр System.Data.IDataReader, из которого загружаются данные
columnMap  |  Свойства объекта, заполняемые данными

  * **virtual bool Load(object dataSource)**
Заполняет объект переданными данными.

Параметр  |  Описание
---|---
dataSource  |  Экземпляр System.Object, из которого загружаются данные

  * **virtual bool Load(object dataSource, IDictionary &lt;string, string&gt; columnMap)**
Заполняет объект переданными данными.

Параметр  |  Описание
---|---
dataSource  |  Экземпляр System.Object, из которого загружаются данные
columnMap  |  Свойства объекта, заполняемые данными

  * **void LoadColumnValue(string columnValueName, IDataReader dataReader, int fieldIndex, int binaryPackageSize)**
Для свойства с заданным именем загружает его значение из переданного экземпляра.

Параметр  |  Описание
---|---
columnValueName  |  Имя свойства объекта
dataReader  |  Экземпляр System.Data.IDataReader, из которого загружается значение свойства
fieldIndex  |  Индекс загружаемого из System.Data.IDataReader поля
binaryPackageSize  |  Размер загружаемого значения

  * **void LoadColumnValue(string columnValueName, IDataReader dataReader, int fieldIndex)**
Для свойства с заданным именем загружает его значение из переданного экземпляра.

Параметр  |  Описание
---|---
columnValueName  |  Имя свойства объекта
dataReader  | Экземпляр System.Data.IDataReader, из которого загружается значение свойства
fieldIndex  |  Индекс загружаемого из System.Data.IDataReader поля

  * **void LoadColumnValue(string columnValueName, object value)**
Для свойства с заданным именем загружает его значение из переданного экземпляра.

Параметр  |  Описание
---|---
columnValueName  |  Имя свойства объекта
value  |  Загружаемое значение свойства

  * **void LoadColumnValue(EntitySchemaColumn column, object value)**
Для свойства с заданным именем загружает его значение из переданного экземпляра.

Параметр  |  Описание
---|---
column  |  Колонка схемы объекта
value  |  Загружаемое значение свойства

  * **static Entity Read(UserConnection userConnection, DataReader dataReader)**
Возвращает значение текущего свойства типа Entity из потока ввода.

Параметр |  Описание
---|---
userConnection  |  Пользовательское подключение
dataReader  |  Экземпляр System.Data.IDataReader, из которого загружается значение свойства

  * **void ReadData(DataReader reader)**
Считывает данные из схемы объекта в заданный объект типа System.Data.IDataReader.

Параметр |  Описание
---|---
reader  |  Экземпляр System.Data.IDataReader, в который загружаются данные схемы объекта

  * **void ReadData(DataReader reader, EntitySchema schema)**
Считывает данные из схемы объекта в заданный объект типа System.Data.IDataReader.

Параметр  |  Описание
---|---
reader  |  Экземпляр System.Data.IDataReader, в который загружаются данные схемы объекта
schema  |  Схема объекта

  * **void ResetColumnValues()**
Для всех свойств объекта отменяет изменения.
  * **void ResetOldColumnValues()**
Для всех свойств объекта отменяет изменения, устанавливая предыдущее значение.
  * **bool Save(bool validateRequired)**
Сохраняет объект в базе данных.

Параметр  |  Описание
---|---
validateRequired  |  Определяет необходимость проверки заполнения обязательных значений. Значение по умолчанию — true

  * **static string SerializeToJson(Entity entity)**
Преобразует объект entity в строку формата JSON.

Параметр  |  Описание
---|---
entity  |  Экземпляр Entity

  * **virtual void SetBytesValue(string valueName, byte[] streamBytes)**
Устанавливает для заданного свойства объекта переданное значение типа System.Byte.

Параметр  |  Описание
---|---
valueName  |  Имя колонки объекта
streamBytes  |  Значение типа System.Byte, которое устанавливается в заданную колонку объекта

  * **bool SetColumnBothValues(EntitySchemaColumn column, object value, string displayValue)**
Устанавливает свойству объекта, соответствующему заданной колонке схемы, переданные значение value и значение для отображения displayValue.

Параметр  |  Описание
---|---
column  |  Колонка схемы
value  |  Загружаемое значение колонки
displayValue  |  Загружаемое значение для отображения

  * **bool SetColumnBothValues(string columnValueName, object value, string displayColumnValueName, string displayValue)**
Устанавливает свойству объекта, соответствующему заданной колонке схемы, переданные значение value и значение для отображения displayValue.

Параметр  |  Описание
---|---
columnValueName  |  Имя колонки объекта
value  |  Загружаемое значение колонки
displayColumnValueName  |  Имя колонки, содержащей значение для отображения
displayValue  |  Загружаемое значение для отображения

  * **bool SetColumnValue(string valueName, object value)**
Устанавливает заданной колонке схемы переданное значение value.

Параметр  |  Описание
---|---
valueName  |  Имя колонки объекта
value  |  Загружаемое значение колонки

  * **bool SetColumnValue(EntitySchemaColumn column, object value)**
Устанавливает заданной колонке схемы переданное значение value.

Параметр  |  Описание
---|---
column  |  Колонка схемы объекта
value  |  Загружаемое значение колонки

  * **void SeddefColumnValue(string columnValueName, object defValue)**
Устанавливает значение по умолчанию свойству с заданным именем.

Параметр  |  Описание
---|---
columnValueName  |  Имя колонки объекта
defValue  |  Значение по умолчанию

  * **void SeddefColumnValue(string columnValueName)**
Устанавливает значение по умолчанию свойству с заданным именем.

Параметр  |  Описание
---|---
columnValueName  |  Имя колонки объекта

  * **void SeddefColumnValues()**
Для всех свойств объекта устанавливает значения по умолчанию.
  * **bool SetStreamValue(string valueName, Stream value)**
Устанавливает для заданного свойства объекта переданное значение типа System.IO.Stream.

Параметр  |  Описание
---|---
valueName  |  Имя колонки объекта
value  |  Загружаемое значение колонки

  * **virtual bool UpdateInDB(bool validateRequired)**
Обновляет запись объекта в базе данных.

Параметр  |  Описание
---|---
validateRequired  |  Определяет необходимость проверки заполнения обязательных значений. Значение по умолчанию — true

  * **bool Validate()**
Проверяет заполнение обязательных полей.
  * **static void Write(DataWriter dataWriter, Entity entity, string propertyName)**
Осуществляет запись значения типа Entity в поток вывода с заданным именем.

Параметр  |  Описание
---|---
dataWriter  |  Экземпляр класса BPMSoft.Common.DataWriter, предоставляющий методы последовательной записи значений в поток вывода
entity  |  Значение для записи типа Entity
propertyName  |  Имя объекта

  * **static void Write(DataWriter dataWriter, Entity entity, string propertyName, bool couldConvertForXml)**
Осуществляет запись значения типа Entity в поток вывода с заданным именем.

Параметр  |  Описание
---|---
dataWriter  |  Экземпляр класса BPMSoft.Common.DataWriter, предоставляющий методы последовательной записи значений в поток вывода
entity  |  Значение для записи типа Entity
propertyName  |  Имя свойства
couldConvertForXml  |  Разрешить преобразование для xml-сериализации

  * **void Write(DataWriter dataWriter, string propertyName)**
Осуществляет запись данных в поток вывода с заданным именем.

Параметр  |  Описание
---|---
dataWriter  |  Экземпляр класса BPMSoft.Common.DataWriter, предоставляющий методы последовательной записи значений в поток вывода
propertyName  |  Имя свойства

  * **void WriteData(DataWriter writer)**
Осуществляет запись в поток вывода для указанной либо текущей схемы объекта.

Параметр  |  Описание
---|---
writer  |  Экземпляр класса BPMSoft.Common.DataWriter, предоставляющий методы последовательной записи значений в поток вывода

  * **void WriteData(DataWriter writer, EntitySchema schema)**
Осуществляет запись в поток вывода для указанной либо текущей схемы объекта.

Параметр  |  Описание
---|---
writer  |  Экземпляр класса BPMSoft.Common.DataWriter, предоставляющий методы последовательной записи значений в поток вывода
schema  |  Схема объекта

## События

### Жизненный цикл Entity

Операция | Before-событие | After-событие
---|---|---
Save (Insert/Update) | Saving, Inserting/Updating | Saved, Inserted/Updated
Delete | Deleting | Deleted
Load | Loading | Loaded
Validate | Validating | —
ColumnValueChange | ColumnValueChanging | ColumnValueChanged

### Описание событий

  * **event EventHandler &lt;EntityColumnAfterEventArgs&gt; ColumnValueChanged**
Обработчик события, возникающего после изменения значения колонки объекта.

Обработчик события получает аргумент типа EntityColumnAfterEventArgs.

Свойства **EntityColumnAfterEventArgs** предоставляющие сведения, относящиеся к событию:

    * ColumnValueName;
    * DisplayColumnValueName.

  * **event EventHandler &lt;EntityColumnBeforeEventArgs&gt; ColumnValueChanging**
Обработчик события, возникающего перед изменением значения колонки объекта.

Обработчик события получает аргумент типа **EntityColumnBeforeEventArgs**.

Свойства **EntityColumnBeforeEventArgs** предоставляющие сведения, относящиеся к событию:

    * ColumnStreamValue;
    * ColumnValue;
    * ColumnValueName;
    * DisplayColumnValue;
    * DisplayColumnValueName.

  * **event EventHandler &lt;EventArgs&gt; DefColumnValuesSet**
Обработчик события, возникающего после установки значений по умолчанию полей объекта.
  * **event EventHandler &lt;EntityAfterEventArgs&gt; Deleted**

Обработчик события, возникающего после удаления объекта.

Обработчик события получает аргумент типа **EntityAfterEventArgs**.

Свойства **EntityAfterEventArgs** предоставляющие сведения, относящиеся к событию:
    * ModifiedColumnValues;
    * PrimaryColumnValue.

  * **event EventHandler &lt;EntityBeforeEventArgs&gt; Deleting**

Обработчик события, возникающего перед удалением объекта.

Обработчик события получает аргумент типа **EntityBeforeEventArgs**.

Свойства **EntityBeforeEventArgs** предоставляющие сведения, относящиеся к событию:
    * AdditionalCondition;
    * IsCanceled;
    * KeyValue.

  * **event EventHandler &lt;EntityAfterEventArgs&gt; Inserted**

Обработчик события, возникающего после вставки объекта.

Обработчик события получает аргумент типа **EntityAfterEventArgs**.

Свойства **EntityAfterEventArgs** предоставляющие сведения, относящиеся к событию:
    * ModifiedColumnValues;
    * PrimaryColumnValue.

  * **event EventHandler &lt;EntityBeforeEventArgs&gt; Inserting**

Обработчик события, возникающего перед вставкой объекта.

Обработчик события получает аргумент типа **EntityBeforeEventArgs**.

Свойства **EntityBeforeEventArgs** предоставляющие сведения, относящиеся к событию:
    * AdditionalCondition;
    * IsCanceled;
    * KeyValue.

  * **event EventHandler &lt;EntityAfterLoadEventArgs&gt; Loaded**

Обработчик события, возникающего после загрузки объекта.

Обработчик события получает аргумент типа **EntityAfterLoadEventArgs**.

Свойства **EntityAfterLoadEventArgs** предоставляющие сведения, относящиеся к событию:
    * ColumnMap;
    * DataSource.

  * **event EventHandler &lt;EntityBeforeLoadEventArgs&gt; Loading**

Обработчик события, возникающего перед загрузкой объекта.

Обработчик события получает аргумент типа **EntityBeforeLoadEventArgs**.

Свойства **EntityBeforeLoadEventArgs** предоставляющие сведения, относящиеся к событию:
    * ColumnMap;
    * DataSource;
    * IsCanceled.

  * **event EventHandler &lt;EntityAfterEventArgs&gt; Saved**

Обработчик события, возникающего после сохранения объекта.

Обработчик события получает аргумент типа **EntityAfterEventArgs**.
    * ModifiedColumnValues;
    * PrimaryColumnValue.

  * **event EventHandler &lt;EntitySaveErrorEventArgs&gt; SaveError**

Обработчик события, возникающего при ошибке сохранения объекта.

Обработчик события получает аргумент типа **EntitySaveErrorEventArgs**.

Свойства **EntitySaveErrorEventArgs** предоставляющие сведения, относящиеся к событию:
    * Exception.
    * IsHandled.

  * **event EventHandler &lt;EntityBeforeEventArgs&gt; Saving**

Обработчик события, возникающего перед сохранением объекта.

Обработчик события получает аргумент типа **EntityBeforeEventArgs**.

Свойства **EntityBeforeEventArgs** предоставляющие сведения, относящиеся к событию:
    * AdditionalCondition;
    * IsCanceled;
    * KeyValue.

  * **event EventHandler &lt;EntityAfterEventArgs&gt; Updated**

Обработчик события, возникающего после обновления объекта.

Обработчик события получает аргумент типа **EntityAfterEventArgs**.

Свойства **EntityAfterEventArgs** предоставляющие сведения, относящиеся к событию:
    * ModifiedColumnValues;
    * PrimaryColumnValue.

  * **event EventHandler &lt;EntityBeforeEventArgs&gt; Updating**

Обработчик события, возникающего перед обновлением объекта.

Обработчик события получает аргумент типа **EntityBeforeEventArgs**.

Свойства **EntityBeforeEventArgs** предоставляющие сведения, относящиеся к событию:
    * AdditionalCondition;
    * IsCanceled;
    * KeyValue.

  * **event EventHandler &lt;EntityValidationEventArgs&gt; Validating**

Обработчик события, возникающего при проверке объекта.

Обработчик события получает аргумент типа **EntityValidationEventArgs**.

Свойства **EntityValidationEventArgs** предоставляющие сведения, относящиеся к событию:
    * Messages.

## Связанные темы

- [Доступ к данным через ORM](./dostup-k-dannym-cherez-orm.md) — архитектура ORM и управление сущностями.
- [CRUD-операции через Entity](./upravlyat-sushchnostyami-bazy-dannykh.md) — примеры Save, FetchFromDB, Delete.
- [Схемы сущностей (Base/docs)](../../../../Base/docs/server/entity-schemas.md) — работа с Entity и события.
