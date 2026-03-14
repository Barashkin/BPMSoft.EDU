---
title: "Примеры пакетных запросов"
description: "Пакетные запросы OData $batch: application/json и multipart/mixed, до 100 подзапросов."
keywords: [OData, $batch, пакетный запрос, application/json, multipart/mixed]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "OData"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/odata/primery-paketnykh-zaprosov/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **OData***

[↑ К оглавлению](../../INDEX.md)

# Примеры пакетных запросов

> **Назначение:** выполнение набора OData-запросов одним вызовом через `$batch` — один запрос, один ответ; повышает производительность.

Пакетный запрос (batch query) — запрос, в теле которого передаётся коллекция запросов, выполняемая последовательно. Работа с пакетным запросом ведётся как с одним: один запрос — один ответ. Использование пакетных запросов позволяет повысить производительность.

Для выполнения такого запроса в BPMSoft необходимо: 

  1. Указать следующий URL-адрес: 
     * Для .NET Framework:  
http(s)://<адрес приложения>/0/odata/$batch


    * Для .NET 8:  
http(s)://<адрес приложения>/odata/$batch  


  2. Использовать метод POST.
  3. Указать заголовки BPMCSRF и Content-Type: 
     * Значение заголовка BPMCSRF задаётся после аутентификации в приложении. См. [Аутентификация](../polzovateli-i-dostup/autentifikatsiya.md);
     * Для заголовка Content-Type возможны следующие значения: 
       * application/json — ответ от сервера будет использовать единый тип для всех подзапросов;
       * multipart/mixed — каждому подзапросу необходимо указать свое значение Content-Type.


  4. (Опционально) Добавить заголовок [Prefer: continue-on-error](http://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html). В случае возникновения ошибки в подзапросе с кодом 4хх или 5хх, его выполнение будет пропущено, если указан этот заголовок. Иначе все последующие запросы не будут выполнены. 


Пакетный запрос может содержать до 100 подзапросов. 

## Пакетный запрос (application/json)

Структура запроса 
      
      1. dataStore: {
        2. 	// Коллекция данных типа DataManagerItem схемы SysModule.
        3. 	SysModule: sysModuleCollection,
        4. 	// Коллекция данных типа DataManagerItem схемы SysModuleEntity.
        5. 	SysModuleEntity: sysModuleEntityCollection
```javascript
}
```

    
    

Структура запроса 
      
      1. POST: http://<адрес приложения>/0/odata/$batch
        2. BPMCSRF: <значение заголовка BPMCSRF, полученное при аутентификации в приложении>
        3. Content-Type: application/json; odata=verbose; IEEE754Compatible=true
        4. Accept: application/json; odata=verbose
        5. ForceUseSession: true
        6.  
        7. // Тело запроса
```json
{
    "requests":[
        // Добавить запись в раздел «Контрагенты»
        {
            "method":"POST",
            "url":"Account",
            "headers":{
                "Content-Type":"application/json;odata=verbose",
                "Accept":"application/json;odata=verbose"
                },
            "body":{
                "Id":"305947D0-2FFB-4DED-8675-0475F19F5A81",
                "Name":"Пример пакетного запроса"
                }
            },
        // Добавить вторую запись в раздел «Контрагенты»
        {
            "method":"POST",
            "url":"Account",
            "headers":{
                "Content-Type":"application/json;odata=verbose",
                "Accept":"application/json;odata=verbose"
                },
            "body":{
                "Id":"305947D0-2FFB-4DED-8675-0475F19F5A82",
                "Name":"Пример пакетного запроса 2"
                }
            }
        ]
    }
```

    
    

Ответ от сервиса: 200 OK. 

Для PostgreSQL 
      
      1. dataStore: {
        2. 	// Коллекция данных типа DataManagerItem схемы SysModule.
        3. 	SysModule: sysModuleCollection,
        4. 	// Коллекция данных типа DataManagerItem схемы SysModuleEntity.
        5. 	SysModuleEntity: sysModuleEntityCollection
```javascript
}
```

    
    
      
```json
{
    "responses": [
        {
            "id": null,
            "status": 201,
            "headers": {
                "location": "http://<адрес приложения>/0/odata/Account(305947d0-2ffb-4ded-8675-0475f19f5a81)",
                "content-type": "application/json; odata.metadata=minimal",
                "odata-version": "4.0"
                },
            "body": {
                "@odata.context": "http://<адрес приложения>/0/odata/$metadata#Account/$entity",
                "Id": "305947d0-2ffb-4ded-8675-0475f19f5a81",
                "Name": "Пример пакетного запроса",
                "OwnerId": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
                "CreatedOn": "2023-08-10T12:38:14.1157561Z",
                "CreatedById": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
                "ModifiedOn": "2023-08-10T12:38:14.1157561Z",
                "ModifiedById": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
                "ProcessListeners": 0,
                "OwnershipId": "00000000-0000-0000-0000-000000000000",
                "PrimaryContactId": "00000000-0000-0000-0000-000000000000",
                "ParentId": "00000000-0000-0000-0000-000000000000",
                "IndustryId": "00000000-0000-0000-0000-000000000000",
                "Code": "",
                "TypeId": "00000000-0000-0000-0000-000000000000",
                "Phone": "",
                "AdditionalPhone": "",
                "Fax": "",
                "Web": "",
                "AddressTypeId": "00000000-0000-0000-0000-000000000000",
                "Address": "",
                "CityId": "00000000-0000-0000-0000-000000000000",
                "RegionId": "00000000-0000-0000-0000-000000000000",
                "Zip": "",
                "CountryId": "00000000-0000-0000-0000-000000000000",
                "AccountCategoryId": "00000000-0000-0000-0000-000000000000",
                "EmployeesNumberId": "00000000-0000-0000-0000-000000000000",
                "AnnualRevenueId": "00000000-0000-0000-0000-000000000000",
                "Notes": "",
                "Logo@odata.mediaEditLink": "Account(305947d0-2ffb-4ded-8675-0475f19f5a81)/Logo",
                "Logo@odata.mediaReadLink": "Account(305947d0-2ffb-4ded-8675-0475f19f5a81)/Logo",
                "Logo@odata.mediaContentType": "application/octet-stream",
                "AlternativeName": "",
                "GPSN": "",
                "GPSE": "",
                "Completeness": 0,
                "PriceListId": "00000000-0000-0000-0000-000000000000",
                "AccountLogoId": "00000000-0000-0000-0000-000000000000",
                "AUM": ""
                }
            },
        {
            "id": null,
            "status": 201,
            "headers": {
                "location": "http://<адрес приложения>/0/odata/Account(305947d0-2ffb-4ded-8675-0475f19f5a82)",
                "content-type": "application/json; odata.metadata=minimal",
                "odata-version": "4.0"
                },
            "body": {
                "@odata.context": "http://<адрес приложения>/0/odata/$metadata#Account/$entity",
                "Id": "305947d0-2ffb-4ded-8675-0475f19f5a82",
                "Name": "Пример пакетного запроса 2",
                "OwnerId": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
                "CreatedOn": "2023-08-10T12:38:14.144749Z",
                "CreatedById": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
                "ModifiedOn": "2023-08-10T12:38:14.144749Z",
                "ModifiedById": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
                "ProcessListeners": 0,
                "OwnershipId": "00000000-0000-0000-0000-000000000000",
                "PrimaryContactId": "00000000-0000-0000-0000-000000000000",
                "ParentId": "00000000-0000-0000-0000-000000000000",
                "IndustryId": "00000000-0000-0000-0000-000000000000",
                "Code": "",
                "TypeId": "00000000-0000-0000-0000-000000000000",
                "Phone": "",
                "AdditionalPhone": "",
                "Fax": "",
                "Web": "",
                "AddressTypeId": "00000000-0000-0000-0000-000000000000",
                "Address": "",
                "CityId": "00000000-0000-0000-0000-000000000000",
                "RegionId": "00000000-0000-0000-0000-000000000000",
                "Zip": "",
                "CountryId": "00000000-0000-0000-0000-000000000000",
                "AccountCategoryId": "00000000-0000-0000-0000-000000000000",
                "EmployeesNumberId": "00000000-0000-0000-0000-000000000000",
                "AnnualRevenueId": "00000000-0000-0000-0000-000000000000",
                "Notes": "",
                "Logo@odata.mediaEditLink": "Account(305947d0-2ffb-4ded-8675-0475f19f5a82)/Logo",
                "Logo@odata.mediaReadLink": "Account(305947d0-2ffb-4ded-8675-0475f19f5a82)/Logo",
                "Logo@odata.mediaContentType": "application/octet-stream",
                "AlternativeName": "",
                "GPSN": "",
                "GPSE": "",
                "Completeness": 0,
                "PriceListId": "00000000-0000-0000-0000-000000000000",
                "AccountLogoId": "00000000-0000-0000-0000-000000000000",
                "AUM": ""
                }
            }
        ]
    }
```

    
    

## Пакетный запрос (multipart/mixed)

Структура запроса 
      
      1. POST:http://<адрес приложения>/0/odata/$batch
        2. BPMCSRF: <значение заголовка BPMCSRF, полученное при аутентификации в приложении>
        3. Content-Type: multipart/mixed; boundary=changeset_06da-d998-8e7e
        4. Accept: application/json; odata=verbose
        5. ForceUseSession: true
        6.  
        7. // Тело запроса
        8. --changeset_06da-d998-8e7e
        9. Content-Type: application/http
        10. Content-Transfer-Encoding: binary
        11.  
        12. // Добавить запись в раздел «Контрагенты»
        13. POST Account HTTP/1.1
        14. Content-ID: 1
        15. Accept: application/atomsvc+xml;q=0.8, application/json;odata=verbose;q=0.5, */*;q=0.1
        16. 	Content-Type: application/json;odata=verbose
```sql
{
    "Id": "305947D0-2FFB-4DED-8675-0475F19F5A81",
    "Name": "Пример пакетного запроса"
    }

--changeset_06da-d998-8e7e
Content-Type: application/http
Content-Transfer-Encoding: binary

// Удалить запись из раздела «Контрагенты»
DELETE Account(305947D0-2FFB-4DED-8675-0475F19F5A81) HTTP/1.1
Content-ID: 2
Accept: application/atomsvc+xml;q=0.8, application/json;odata=verbose;q=0.5, */*;q=0.1
Content-Type: application/json;odata=verbose
```

    
    

Ответ от сервиса: 200 OK. 
      
      1. --batchresponse_19c0c627-9643-4b2d-9c35-6b0df1315e05
        2. Content-Type: application/http
        3. Content-Transfer-Encoding: binary
        4.  
        5. HTTP/1.1 201 Created
        6. Location:http://<адрес приложения>/0/odata/Account(305947d0-2ffb-4ded-8675-0475f19f5a81)
        7. Content-Type: application/json; odata.metadata=minimal
        8. OData-Version: 4.0
        9.  
```javascript
{
    "@odata.context": "http://<адрес приложения>/0/odata/$metadata#Account/$entity",
    "Id": "305947d0-2ffb-4ded-8675-0475f19f5a81",
    "Name": "Пример пакетного запроса",
    "OwnerId": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
    "CreatedOn": "2023-08-10T12:50:13.8071645Z",
    "CreatedById": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
    "ModifiedOn": "2023-08-10T12:50:13.8071645Z",
    "ModifiedById": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
    "ProcessListeners": 0,
    "OwnershipId": "00000000-0000-0000-0000-000000000000",
    "PrimaryContactId": "00000000-0000-0000-0000-000000000000",
    "ParentId": "00000000-0000-0000-0000-000000000000",
    "IndustryId": "00000000-0000-0000-0000-000000000000",
    "Code": "",
    "TypeId": "00000000-0000-0000-0000-000000000000",
    "Phone": "",
    "AdditionalPhone": "",
    "Fax": "",
    "Web": "",
    "AddressTypeId": "00000000-0000-0000-0000-000000000000",
    "Address": "",
    "CityId": "00000000-0000-0000-0000-000000000000",
    "RegionId": "00000000-0000-0000-0000-000000000000",
    "Zip": "",
    "CountryId": "00000000-0000-0000-0000-000000000000",
    "AccountCategoryId": "00000000-0000-0000-0000-000000000000",
    "EmployeesNumberId": "00000000-0000-0000-0000-000000000000",
    "AnnualRevenueId": "00000000-0000-0000-0000-000000000000",
    "Notes": "",
    "Logo@odata.mediaEditLink": "Account(305947d0-2ffb-4ded-8675-0475f19f5a81)/Logo",
    "Logo@odata.mediaReadLink": "Account(305947d0-2ffb-4ded-8675-0475f19f5a81)/Logo",
    "Logo@odata.mediaContentType": "application/octet-stream",
    "AlternativeName": "",
    "GPSN": "",
    "GPSE": "",
    "Completeness": 0,
    "PriceListId": "00000000-0000-0000-0000-000000000000",
    "AccountLogoId": "00000000-0000-0000-0000-000000000000",
    "AUM": ""
    } 
--batchresponse_19c0c627-9643-4b2d-9c35-6b0df1315e05
Content-Type: application/http
Content-Transfer-Encoding: binary

HTTP/1.1 204 No Content

--batchresponse_19c0c627-9643-4b2d-9c35-6b0df1315e05—
```

    
    

## Пакетный запрос (multipart/mixed и разными наборами запросов)

Структура запроса 
      
      1. POST:http://<адрес приложения>/0/odata/$batch
        2. BPMCSRF: <значение заголовка BPMCSRF, полученное при аутентификации в приложении>
        3. Content-Type: multipart/mixed; boundary=boundary_06da-d998-8e7e
        4. Accept: application/json; odata=verbose
        5. ForceUseSession: true
        6.  
        7. // Тело запроса
        8. --boundary_06da-d998-8e7e
        9. Content-Type: multipart/mixed;boundary=changeset_df92-1u29-hgue
        10. Content-Transfer-Encoding: binary
        11.  
        12. --changeset_df92-1u29-hgue
        13. Content-Type: application/http
        14. Content-Transfer-Encoding: binary
        15.  
        16. // Добавить запись в раздел «Контрагенты»
        17. POST Account HTTP/1.1
        18. Content-ID: 1
        19. Accept: application/atomsvc+xml;q=0.8, application/json;odata=verbose;q=0.5, */*;q=0.1
        20. 	Content-Type: application/json;odata=verbose
        21. 	
```sql
{
    "Id": "305947D0-2FFB-4DED-8675-0475F19F5A81",
    "Name": "Пример пакетного запроса"
    }

--boundary_06da-d998-8e7e
Content-Type: multipart/mixed;boundary=changeset_31we-53rt-7234
Content-Transfer-Encoding: binary

--changeset_31we-53rt-7234
Content-Type: application/http
Content-Transfer-Encoding: binary

// Удалить запись из раздела «Контрагенты»
DELETE Account(305947D0-2FFB-4DED-8675-0475F19F5A81) HTTP/1.1
Content-ID: 2
Accept: application/atomsvc+xml;q=0.8, application/json;odata=verbose;q=0.5, */*;q=0.1
Content-Type: application/json;odata=verbose
```

    
    
      
      1. --batchresponse_838ae123-5e05-4f2a-b7ae-435a49a8857f
        2. Content-Type: multipart/mixed; boundary=changesetresponse_07bec2dd-463b-4707-88c9-89add83d21f4
        3.  
        4. --changesetresponse_07bec2dd-463b-4707-88c9-89add83d21f4
        5. Content-Type: application/http
        6. Content-Transfer-Encoding: binary
        7. Content-ID: 1
        8.  
        9. HTTP/1.1 201 Created
        10. Location:http://<адрес приложения>/0/odata/Account(305947d0-2ffb-4ded-8675-0475f19f5a81)
        11. Content-Type: application/json; odata.metadata=minimal
        12. OData-Version: 4.0
        13.  
```javascript
{
    "@odata.context": "http://<адрес приложения>/0/odata/$metadata#Account/$entity",
    "Id": "305947d0-2ffb-4ded-8675-0475f19f5a81",
    "Name": "Пример пакетного запроса",
    "OwnerId": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
    "CreatedOn": "2023-08-10T13:01:55.2697727Z",
    "CreatedById": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
    "ModifiedOn": "2023-08-10T13:01:55.2697727Z",
    "ModifiedById": "410006e1-ca4e-4502-a9ec-e54d922d2c00",
    "ProcessListeners": 0,
    "OwnershipId": "00000000-0000-0000-0000-000000000000",
    "PrimaryContactId": "00000000-0000-0000-0000-000000000000",
    "ParentId": "00000000-0000-0000-0000-000000000000",
    "IndustryId": "00000000-0000-0000-0000-000000000000",
    "Code": "",
    "TypeId": "00000000-0000-0000-0000-000000000000",
    "Phone": "",
    "AdditionalPhone": "",
    "Fax": "",
    "Web": "",
    "AddressTypeId": "00000000-0000-0000-0000-000000000000",
    "Address": "",
    "CityId": "00000000-0000-0000-0000-000000000000",
    "RegionId": "00000000-0000-0000-0000-000000000000",
    "Zip": "",
    "CountryId": "00000000-0000-0000-0000-000000000000",
    "AccountCategoryId": "00000000-0000-0000-0000-000000000000",
    "EmployeesNumberId": "00000000-0000-0000-0000-000000000000",
    "AnnualRevenueId": "00000000-0000-0000-0000-000000000000",
    "Notes": "",
    "Logo@odata.mediaEditLink": "Account(305947d0-2ffb-4ded-8675-0475f19f5a81)/Logo",
    "Logo@odata.mediaReadLink": "Account(305947d0-2ffb-4ded-8675-0475f19f5a81)/Logo",
    "Logo@odata.mediaContentType": "application/octet-stream",
    "AlternativeName": "",
    "GPSN": "",
    "GPSE": "",
    "Completeness": 0,
    "PriceListId": "00000000-0000-0000-0000-000000000000",
    "AccountLogoId": "00000000-0000-0000-0000-000000000000",
    "AUM": ""
    }
--changesetresponse_07bec2dd-463b-4707-88c9-89add83d21f4--
--batchresponse_838ae123-5e05-4f2a-b7ae-435a49a8857f
Content-Type: multipart/mixed; boundary=changesetresponse_e9a59fac-78e2-49be-bbab-1e82c5538116

--changesetresponse_e9a59fac-78e2-49be-bbab-1e82c5538116
Content-Type: application/http
Content-Transfer-Encoding: binary
Content-ID: 2

HTTP/1.1 204 No Content

--changesetresponse_e9a59fac-78e2-49be-bbab-1e82c5538116--
--batchresponse_838ae123-5e05-4f2a-b7ae-435a49a8857f--
```

    
    

## Связанные темы

- [Веб-сервис OData (OData 4)](./veb-servis-odata-odata-4.md)
- [OData](./odata.md)
- [API документация](https://educloud.omnichannel.ru/s/OKkhUaqqtzjd0Kp/download)
- [Приоритеты в заголовке Accept](https://restfulapi.net/q-parameter-in-http-accept-header/)
- [Деление запросов в multipart](https://roytuts.com/boundary-in-multipart-form-data/)
