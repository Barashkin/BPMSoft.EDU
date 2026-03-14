---
title: "Примеры запросов с типом данных Stream"
description: "Чтение, добавление, изменение и удаление изображений и файлов через OData (Stream)."
keywords: [OData, Stream, изображения, файлы, SysImage, AccountFile, PUT]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "OData"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/odata/primery-zaprosov-s-tipom-dannykh-stream/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **OData***

[↑ К оглавлению](../../INDEX.md)

# Примеры запросов с типом данных Stream

> **Назначение:** работа с изображениями и двоичными данными через OData — тип Stream для чтения, добавления, изменения и удаления (GET/POST/PUT/PATCH/DELETE).

Для загрузки изображений, файлов или двоичных данных с помощью сервиса OData используется тип данных «Stream». 

## Изображения

Все изображения приложения хранятся в таблице «SysImage». Связь с таблицей объекта устанавливается через внешний ключ. Например, колонка «PhotoId» в таблице «Contact» или «AccountLogoId» в таблице «Account».f 

## Файлы и двоичные данные

Бизнес-объекты BPMSoft, наследуемые от BaseEntity, реализуют хранение файлов и двоичных данных. При создании раздела на основе такого объекта по умолчанию создаётся таблица &lt;имя объекта&gt;File для хранения файлов и двоичных данных. Например, в разделе «Контрагенты» файлы хранятся в таблице «AccountFile». 

Каждый тип запроса отвечает за определенную операцию над данными: 

  * GET — Чтение;
  * POST — Добавление;
  * PATCH — Изменение;
  * DELETE — Удаление;
  * PUT — Добавление файла или изображения.  


## Чтение изображения

**_Пример._**_Получить логотип контрагента «Наша компания»._

  1. Получите идентификатор изображения из таблицы «SysImage» с помощью SQL-скрипта.


MS SQL 
      
```sql
SELECT Id
FROM SysImage
WHERE Id = (
    SELECT TOP(1) AccountLogoId
    FROM Account
    WHERE Name = 'Наша компания'
    )
```

    
    

PosgtreSQL 
      
```sql
SELECT "Id"
FROM "SysImage"
WHERE "Id" = (
    SELECT "AccountLogoId"
    FROM "Account"
    WHERE "Name" = 'Наша компания'
    LIMIT 1
    )
```

    
    

Результат запроса: C4BD9B0B-B0EF-4F56-B690-4E2D0F5B468A

  2. Выполните GET-запрос к сервису OData с указанием таблицы и идентификатора изображения.


GET-запрос 
      
      1. Content-Type: application/json;odata=verbose
        2. GET: https://<адрес приложения>/odata/SysImage(C4BD9B0B-B0EF-4F56-B690-4E2D0F5B468A)/Data
    
    

Результат запроса: файл с изображением (Рисунок 1). 

Рисунок 1 — Логотип контрагента «Наша компания» __

![Рисунок 1 — Логотип контрагента «Наша компания»<em> </em>](../../media/upload/qkicaxkl1pyj22n195a0s9xx1lulmv9k.png)
## Чтение файла

**_Пример._**_Получить файл «_ _Example.__txt», загруженный в деталь «Файлы и примечания» контрагента «_ _Наша компания»._

  1. Получите идентификатор файла из таблицы «AccountFile» с помощью SQL-скрипта:


MSSQL 
      
```sql
SELECT Id
FROM AccountFile
WHERE Name = 'Example.txt'
```

    
    

PostgreSQL 
      
```sql
SELECT "Id"
FROM "AccountFile"
WHERE "Name" = 'Example.txt'
```

    
    

Результат запроса: B8A2207C-DF37-4FFD-95E4-FED87852BEAB

  2. Выполните GET-запрос к сервису OData с указанием таблицы и идентификатора изображения:


GET-запрос 
      
      1. Content-Type: application/json;odata=verbose
        2. GET: https://<адрес приложения>/odata/AccountFile(B8A2207C-DF37-4FFD-95E4-FED87852BEAB)/Data
    
    

Результат запроса: файл с данными. 

## Добавить изображение

**_Пример._**_Добавить контрагент с названием «Пример добавления контрагента» и затем добавить логотип._

  1. Добавьте запись контрагента с названием « _Пример добавления контрагента_ » с помощью POST-запроса:


POST-запрос 
      
      1. POST: https://<адрес приложения>/odata/Account
```json
{
    "Name": "Пример добавления контрагента"
    }
```

    
    

Результат запроса 
      
```json
{
    "@odata.context": "https://<адрес приложения>/odata/$metadata#Account/$entity",
    "Id": "9b6514f8-c2d7-4f98-a1e2-4c6df720ebde",
    "Name": "Пример добавления контрагента",
    "OwnerId": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
    "CreatedOn": "2023-08-03T11:37:50.8254344Z",
    "CreatedById": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
    "ModifiedOn": "2023-08-03T11:37:50.8254398Z",
    "ModifiedById": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
    "ProcessListeners": 0,
    "OwnershipId": "00000000-0000-0000-0000-000000000000",
    "PrimaryContactId": "00000000-0000-0000-0000-000000000000",
    "ParentId": "00000000-0000-0000-0000-000000000000",
    "IndustryId": "00000000-0000-0000-0000-000000000000",
    "Code": "",
    "TypeId": "00000000-0000-0000-0000-000000000000",
    "Phone": "",
    "AdditionalPhone": "",
    "Fax": "",
    "Web": "",
    "AddressTypeId": "00000000-0000-0000-0000-000000000000",
    "Address": "",
    "CityId": "00000000-0000-0000-0000-000000000000",
    "RegionId": "00000000-0000-0000-0000-000000000000",
    "Zip": "",
    "CountryId": "00000000-0000-0000-0000-000000000000",
    "AccountCategoryId": "00000000-0000-0000-0000-000000000000",
    "EmployeesNumberId": "00000000-0000-0000-0000-000000000000",
    "AnnualRevenueId": "00000000-0000-0000-0000-000000000000",
    "Notes": "",
    "Logo@odata.mediaEditLink": "Account(9b6514f8-c2d7-4f98-a1e2-4c6df720ebde)/Logo",
    "Logo@odata.mediaReadLink": "Account(9b6514f8-c2d7-4f98-a1e2-4c6df720ebde)/Logo",
    "Logo@odata.mediaContentType": "application/octet-stream",
    "AlternativeName": "",
    "GPSN": "",
    "GPSE": "",
    "Completeness": 0,
    "AccountLogoId": "00000000-0000-0000-0000-000000000000",
    "AUM": ""
    }
```

    
    

Рисунок 2 — Новый контрагент в BPMSoft 

_

![Рисунок 2 — Новый контрагент в BPMSoft](../../media/upload/6vw43xgiedsp0ak4594f2sn6ny4r0b6v.png)
_

  2. Добавьте данные об изображении в таблицу «SysImage» с помощью POST-запроса:


POST-запрос 
      
      1. Content-Type: application/json;odata=verbose
        2. POST: https://<адрес приложения>/odata/SysImage
```json
{
    "Id": "E108B281-3C5B-8ECB-89EF-5C5ED4DA488E",
    "Name": "noncopyrightable.png",
    "MimeType": "image/png"
    }
```

    
    

Результат запроса 
      
```json
{
    "@odata.context": "https://<адрес приложения>/odata/$metadata#SysImage/$entit",
    "Id": "e108b281-3c5b-8ecb-89ef-5c5ed4da488e",
    "CreatedOn": "2023-08-03T11:43:03.7944964Z",
    "CreatedById": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
    "ModifiedOn": "2023-08-03T11:43:03.7945289Z",
    "ModifiedById": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
    "ProcessListeners": 0,
    "UploadedOn": "0001-01-01T00:00:00Z",
    "Name": "noncopyrightable.png",
    "Data@odata.mediaEditLink": "SysImage(e108b281-3c5b-8ecb-89ef-5c5ed4da488e)/Data",
    "Data@odata.mediaReadLink": "SysImage(e108b281-3c5b-8ecb-89ef-5c5ed4da488e)/Data",
    "Data@odata.mediaContentType": "application/octet-stream",
    "MimeType": "image/png",
    "HasRef": false,
    "PreviewData@odata.mediaEditLink": "SysImage(e108b281-3c5b-8ecb-89ef-5c5ed4da488e)/PreviewData",
    "PreviewData@odata.mediaReadLink": "SysImage(e108b281-3c5b-8ecb-89ef-5c5ed4da488e)/PreviewData",
    "PreviewData@odata.mediaContentType": "application/octet-stream"
    }
```

    
    

**_Примечание._**_При использовании в теле запроса двоичных данных необходимо использовать заголовок_ _Content-__Type:__application/__octet-__stream._

  3. Выполните PUT-запрос для заполнения колонки «Data» таблицы «SysImage» изображением:


PUT-запрос 
      
      1. Content-Type: application/octet-stream
        2. PUT: https://<адрес приложения>/odata/SysImage(e108b281-3c5b-8ecb-89ef-5c5ed4da488e)/Data
    
    

Тело запроса: файл с изображением   
  


  4. Выполните PATCH-запрос для связывания таблицы «Account» и «SysImage» через колонку «AccountLogoId»:


PATCH-запрос 
      
      1. Content-Type: application/json;odata=verbose
        2. PATCH: https://<адрес приложения>/odata/Account(9b6514f8-c2d7-4f98-a1e2-4c6df720ebde)
```json
{
    "AccountLogoId": "e108b281-3c5b-8ecb-89ef-5c5ed4da488e"
    }
```

    
    

Результат в BPMSoft: новый контрагент с логотипом (Рисунок 3). 

Рисунок 3 — Новый контрагент с логотипом 

![Рисунок 3 — Новый контрагент с логотипом](../../media/upload/xahf6ex4rh45b2n6w1gf0fi3z0rewxcv.png)
## Изменить изображение

**_Пример._**_Изменить изображение контрагента «Наша компания_ _» на другое._

  1. Получите идентификатор изображения из таблицы «SysImage» с помощью SQL-скрипта.


MS SQL 
      
```sql
SELECT Id
FROM SysImage
WHERE Id = (
    SELECT TOP(1) AccountLogoId
    FROM Account
    WHERE Name = 'Наша компания'
    )
```

    
    

PosgtreSQL 
      
```sql
SELECT "Id"
FROM "SysImage"
WHERE "Id" = (
    SELECT "AccountLogoId"
    FROM "Account"
    WHERE "Name" = 'Наша компания'
    LIMIT 1
    )
```

    
    

Результат запроса: C4BD9B0B-B0EF-4F56-B690-4E2D0F5B468A

**_Примечание._**_Изменение названия файла с изображением является опциональным шагом, который рассмотрен в примере с изменением файла, так как выгрузка изображения не предусмотрена штатными инструментами._

  2. Для изменения значения колонки «Data» в таблице «SysImage» выполните PUT-запрос:


PUT-запрос 
      
      1. Content-Type: application/octet-stream
        2. PUT: https://<адрес приложения>/odata/SysImage(C4BD9B0B-B0EF-4F56-B690-4E2D0F5B468A)/Data
    
    

Результат запроса: новый логотип у контрагента (Рисунок 4). 

Рисунок 4 — Новый логотип у контрагента «Наша компания» 

_![Рисунок 4 — Новый логотип у контрагента «Наша компания».png](../../media/upload/y86nwbckv3w1vn9aednvigpyhmoiedsp.png)  
_

## Изменить файл

**_Пример._**_Изменить файл контрагента «Наша компания_ _» с «_ _Example.__txt» на «_ _Example 2.__txt»._

  1. Получите идентификатор файла из таблицы «AccountFile» с помощью SQL-скрипта.


MSSQL 
      
```sql
SELECT Id
FROM AccountFile
WHERE Name = 'Example 2.txt'
```

    
    

PostgreSQL 
      
```sql
SELECT "Id"
FROM "AccountFile"
WHERE "Name" = 'Example 2.txt'
```

    
    

Результат запроса: B8A2207C-DF37-4FFD-95E4-FED87852BEAB

  2. Измените название файла в колонке «Name» в таблице «AccountFile» с помощью PATCH-запроса:


PATCH-запрос 
      
      1. Content-Type: application/json;odata=verbose
        2. PATCH: https://<адрес приложения>/odata/AccountFile(B8A2207C-DF37-4FFD-95E4-FED87852BEAB)
```json
{
    "Name": "Insert example 2.txt"
    }
```

    
    

  3. Для изменения значения колонки «Data» в таблице «AccountFile» выполните PUT-запрос:


PUT-запрос 
      
      1. Content-Type: application/octet-stream
        2. PUT: https://<адрес приложения>/odata/AccountFile(B8A2207C-DF37-4FFD-95E4-FED87852BEAB)/Data
    
    

Результат запроса: новый файл у контрагента (Рисунок 5). 

Рисунок 5 — Новый файл у контрагента «Наша компания» 

_![Рисунок 5 — Новый файл у контрагента «Наша компания».png](../../media/upload/l26dpr43zbgkdp47ejdaajl24269e99t.png)
_  


## Удаление изображения

**_Пример._**_Удалить изображение контрагента «Наша компания_ _»._

  1. Получите идентификатор изображения из таблицы «SysImage» с помощью SQL-скрипта.


MS SQL 
      
```sql
SELECT Id
FROM SysImage
WHERE Id = (
    SELECT TOP(1) AccountLogoId
    FROM Account
    WHERE Name = 'Наша компания'
    )
```

    
    

PosgtreSQL 
      
```sql
SELECT "Id"
FROM "SysImage"
WHERE "Id" = (
    SELECT "AccountLogoId"
    FROM "Account"
    WHERE "Name" = 'Наша компания'
    LIMIT 1
    )
```

    
    

Результат запроса:  C4BD9B0B-B0EF-4F56-B690-4E2D0F5B468A

  2. Выполните DELETE-запрос для удаления значения колонки «Data» из таблицы «SysImage»:


DELETE-запрос 
      
      1. Content-Type: application/json
        2. DELETE: https://<адрес приложения>/odata/SysImage(C4BD9B0B-B0EF-4F56-B690-4E2D0F5B468A)/Data
    
    

Результат запроса: удаление логотипа у контрагента (Рисунок 6). 

Рисунок 6 — Удаление логотипа у контрагента «Наша компания» 

_![Рисунок 6 — Удаление логотипа у контрагента «Наша компания».png](../../media/upload/de73so213udcufnru7e708wluq70zhsw.png)  
_

## Удаление файла

**_Пример._**_Удалить файл контрагента «Наша компания_ _»._

  1. Получите идентификатор изображения из таблицы «SysImage» с помощью SQL-скрипта.


MSSQL 
      
```sql
SELECT Id
FROM AccountFile
WHERE Name = 'Example 2.txt'
```

    
    

PostgreSQL 
      
```sql
SELECT "Id"
FROM "AccountFile"
WHERE "Name" = 'Example 2.txt'
```

    
    

Результат запроса: B8A2207C-DF37-4FFD-95E4-FED87852BEAB

  2. Выполните DELETE-запрос для удаления записи из таблицы «AccountFile»:


DELETE-запрос>
      
      1. Content-Type: application/json
        2. DELETE: https://<адрес приложения>/odata/AccountFile(B8A2207C-DF37-4FFD-95E4-FED87852BEAB)
    
    

Результат запроса: удаление файла у контрагента (Рисунок 7). 

Рисунок 7 — Удаление файла у контрагента «Наша компания» 

_![Рисунок 7 — Удаление файла у контрагента «Наша компания».png](../../media/upload/7aeulgluj0eg5xgpjihl6y15jene2vou.png)
_  


## Связанные темы

- [Веб-сервис OData (OData 4)](./veb-servis-odata-odata-4.md)
- [OData](./odata.md)
- [Аутентификация](../polzovateli-i-dostup/autentifikatsiya.md)
