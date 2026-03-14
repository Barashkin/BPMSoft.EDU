---
title: "Веб-сервис EntityDataService.svc (OData 3)"
description: "Структура запроса и ответа OData 3: URL, параметры, заголовки, тело, коды ответа."
keywords: [OData 3, EntityDataService.svc, REST]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "OData"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/odata/veb-servis-entitydataservice-svc-odata-3/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **OData***

[↑ К оглавлению](../../INDEX.md)

# Веб-сервис EntityDataService.svc (OData 3)

> **Назначение:** описание веб-сервиса OData 3 в BPMSoft (.NET Framework) — URL, формат запроса и ответа, параметры и права доступа.

Сервис OData 3 в BPMSoft доступен по URL: http(s)://<адрес приложения>/0/ServiceModel/EntityServiceData.svc. — только для .NET Framework. 

Для работы с сервисом OData 3 через базовую аутентификацию (Basic Auth) необходимо в конфигурационном файле Web.config, который расположен в корневой директории приложения BPMSoft, указать значение параметра AllowBasicAuthForEntityDataService, равное true.  


Ниже приведены структура запроса и ответа: 

Структура запроса: 
      
      1. // Строка запроса.
        2. method http(s)://<адрес приложения>/0/ServiceModel/EntityServiceData.svc /objects_collectionCollection(guid 'object_id ')/object_field?$parameters
        3. // Заголовки запроса.
        4. Accept: application/atom+xml;type=entry
        5. Content-Type: application/json;odata=verbose
        6. ForceUseSession: true
        7. BPMCSRF: <значение аутентификационного cookie>
        8. // Тело запроса (используется в POST и PATCH запросах).
```json
{
    "field1": "value1",
    "field2": "value2",
    ...
    }
```

    
    

Структура ответа: 
      
      1. // Код состояния.
        2. Status: code
        3.  
        4. // Тело ответа (присутствует для GET и POST запросов).
        5. <?xml version="1.0" encoding="utf-8"?>
        6. <feed xml:base="http://test.bpmsoft.ru/0/ServiceModel/EntityDataService.svc/" xmlns="http://www.w3.org/2005/Atom" xmlns:d="http://schemas.microsoft.com/ado/2007/08/dataservices" xmlns:m="http://schemas.microsoft.com/ado/2007/08/dataservices/metadata">
        7.     <id>http://test.bpmsoft.ru/0/ServiceModel/EntityDataService.svc/data_resource</id>
        8.     <title type="text">data_resource</title>
        9.     <updated>date and time of request</updated>
        10.     <link rel="self" title="data_resource" href="data_resource" />
        11.     <entry>
        12.         metadata_data
        13.         <content type="application/xml">
        14.             <m:properties>
        15.                 <d:object1 field1>object1 field_value1</d:object1 field1>
        16.                 <d:object1 field2>object1 field_value2</d:object1 field2>
        17.                 ...
        18.             </m:properties>
        19.         </content>
        20.     </entry>
        21.     <entry>
        22.         metadata_data
        23.         <content type="application/xml">
        24.             <m:properties>
        25.                 <d:object2 field1>object2 field_value1</d:object2 field1>
        26.                 <d:object2 field2>object2 field_value2</d:object2 field2>
        27.                 ...
        28.             </m:properties>
        29.         </content>
        30.     </entry>
        31.     ...
        32. </feed>
    
    

## Строка запроса

  * **method** : Метод запроса: 
    * GET — получение данных;
    * POST — добавление данных;
    * PATCH — изменение данных;
    * DELETE — удаление данных.


  * **objects_collectionCollection** : Имя таблицы базы данных или коллекции объектов. В OData 3 необходимо добавлять ключевое слово «Collection» в конце названия. Для получения списка всех таблиц базы данных приложения используйте один из трех способов ниже:


Простое обращение к сервису: 
      
      1. // Результат будет получен в формате XML(Accept: application/atomsvc+xml) либо JSON(Accept: application/json;odata=verbose).
        2. GET http(s)://<адрес приложения>/0/ServiceModel/EntityDataService.svc
    
    

Список таблицы из метаданных: 
      
      1. // Результат будет получен из метаданных.
        2. GET http(s)://<адрес приложения>/0/ServiceModel/EntityDataService.svc/$metadata
    
    

Список таблиц из «SysSchema»: 
      
      1. // Результат будет получен из таблицы [SysSchema] базы данных в формате XML.
        2. GET http(s)://<адрес приложения>/0/ServiceModel/EntityDataService.svc/SysSchemaCollection?$filter=ManagerName eq 'EntitySchemaManager'
    
    

  * **object_id** : Идентификатор записи таблицы базы данных;
  * **object_field** : Колонка записи таблицы базы данных;
  * **parameters** : Необязательные параметры OData 3, которые разрешены к использованию в строке GET-запроса к системе. Для указания параметров необходимо использовать оператор «?». Имя параметра должно записываться после оператора «$». Чтобы использовать два и более параметров, необходимо воспользоваться оператором «&».  


Таблица 1 — Возможные параметры 

$value  |  Формат заполнения  |  Значение поля   
---|---|---  
$count  |  $count=true  |  Количество элементов, которые попали в выборку   
$skip  |  $skip=n  |  n первых элементов, которые не должны попасть в выборку   
$top  |  $top=n  |  n первых элементов, которые должны попасть в выборку   
$select  |  $select=field1,field2,…  |  Набор полей, которые должны попасть в выборку   
$orderby  |  $orderby=field asc(desc)  |  Сортировка значений поля, которые попали в выборку   
$expand  |  $expand=field1,field2,…  |  Расширение связанных полей   
$filter  |  $filter=field template ‘field value’  |  Фильтрация полей, которые должны попасть в выборку.   
  
Максимальная длина строки запроса составляет 4000 символов. 

## Заголовки запроса

  * **Accept** : Указание типа данных, который ожидается в ответе от сервиса. Сервис возвращает ответ в формате XML. Необязательный заголовок для GET-запросов;
  * **Content-Type** : Тип данных и кодировка, которые используются в теле запроса. Необязательный заголовок для GET-запросов;
  * **ForceUseSession** : Принудительное использование существующей сессии;
  * **BPMCSRF** : Значение аутентификационного cookie. См. [Аутентификация](../polzovateli-i-dostup/autentifikatsiya.md).


## Тело запроса

  * **field** : Название колонки таблицы базы данных;
  * **value** : Значение колонки таблицы базы данных.


## Код состояния ответа

  * **code** : Код состояния ответа на запрос.  


Таблица 2 — Коды состояния ответа 

Код  |  Описание   
---|---  
200 OK  |  Успешное завершение запроса. Информация, возвращаемая с ответом, зависит от метода, используемого в запросе. Например, для запроса GET, в теле ответа возвращается информация о запрашиваемом ресурсе   
201 Created  |  Успешное создание ресурса. Используется для POST-запросов, которые создают новый ресурс, например, запись объекта. В теле ответа будет возвращена запись   
202 Accepted  |  Успешная передача запроса на работу с данными в асинхронном режиме. Возвращается в случае, если начат долгий процесс обработки и клиенту не обязательно дожидаться окончательного ответа. Ответ в данном случае должен содержать заголовок «Location», а текст ответа будет пустым. После успешной обработки запроса, служба должна передать конечный URL-адрес для получения результата операции с помощью заголовка «Location» с кодом 303   
204 No content  |  Успешное выполнение запроса, но тело ответа содержит нулевое значение или ничего   
3xx Redirection  |  Перенаправление указывает, что клиент должен предпринимать дальнейшие действия для выполнения запроса. Ответ должен включать заголовок Location c URL-адресом, по которому можно получить результат. Также ответ может включать заголовок Retry-After, который отображает время (в секундах). Это время характеризует период, в течение которого клиент может подождать, прежде чем повторить запрос к ресурсу, который был возвращен в заголовке Location   
403 Forbidden  |  Ошибка аутентификации на сервере. Причиной может быть некорректное значение cookie BPMCSRF   
404 Not Found  |  Сервер не может найти ресурс, указанный в URL-адресе. Дополнительная информация может содержаться в теле ответа   
405 Method Not Allowed  |  Ресурс, указанный в URL-адресе, не поддерживает указанный метод запроса. В ответе должен быть получен заголовок Allow, который должен содержать список доступных методов запроса для ресурса   
406 Not Acceptable  |  Ресурс, указанный в URL-адресе запроса, не имеет текущего представления, которое было бы приемлемым для клиента в соответствии с Accept, Accept-Charset и Accept-Language заголовками запроса. Служба не желает предоставлять представление по умолчанию.   
  
## Тело ответа

  * **entry** : Экземпляр объекта коллекции;
  * **metadata_data** : Метаданные экземпляра объекта коллекции;
  * **object_field** : Имена полей field1, field2, ... экземпляров объектов object1, object2, ... коллекции;
  * **object field_value** : Значения полей field1, field2, ... экземпляров объектов object1, object2, ... коллекции.


## Настройка прав доступа на операции

Для управления правами доступа к OData предусмотрены следующие системные операции: 

```javascript
CanUseODataService (Доступ к OData) — предоставляет полный доступ ко всем операциям с OData. Пользователи с этим правом могут выполнять любые действия с данными.
CanReadODataService (Доступ к OData на чтение) — позволяет выполнять только операции чтения данных. Пользователи могут получать информацию из OData, но не могут вносить изменения.
CanWriteODataService (Доступ к OData на запись) — позволяет выполнять операции создания, обновления и удаления данных. Пользователи могут добавлять новые записи, изменять существующие и удалять информацию из OData.
```



Системные операции доступа к OData можно комбинировать между собой для создания гибкой и детальной настройки прав пользователей. В таблице 3 представлен результирующий набор прав доступа, который формируется после применения выбранных настроек. 

Условные обозначения: 

  * ✔ — есть доступ;
  * ✖ — нет доступа.


Таблица 3 — Права доступа на операции с OData 

Право на CanUseODataService  |  Право на CanReadODataService  |  Право на CanWriteODataService  |  Доступ на чтение  |  Доступ на запись (создание, изменение, удаление)   
---|---|---|---|---  
✖ |  ✖ |  ✖ |  ✖ |  ✖  
✖ |  ✖ |  ✔ |  ✖ |  ✔  
✖ |  ✔ |  ✖ |  ✔ |  ✖  
✖ |  ✔ |  ✔ |  ✔ |  ✔  
✔ |  ✖ |  ✖ |  ✔ |  ✔  
✔ |  ✖ |  ✔ |  ✔ |  ✔  
✔ |  ✔ |  ✖ |  ✔ |  ✔  
✔ |  ✔ |  ✔ |  ✔ |  ✔  
  
## Документация OData 3 API BPMSoft

Ссылка для скачивания: [Коллекция Postman по OData 3](https://educloud.omnichannel.ru/s/5NIkTImhaAXdCng/download).

Документация веб-сервиса представлена в виде коллекции для Postman. Импорт: в Postman выберите **File → Import** и укажите файл коллекции. Подробнее: [импорт данных в Postman](https://learning.postman.com/docs/getting-started/importing-and-exporting/importing-data/).

## Связанные темы

- [OData](./odata.md)
- [Веб-сервис OData (OData 4)](./veb-servis-odata-odata-4.md)
- [Описание заголовков запроса OData 3](http://www.odata.org/documentation/odata-version-3-0/odata-version-3-0-core-protocol/#headerfields)
- [Описание параметров запроса OData 3](http://www.odata.org/documentation/odata-version-3-0/odata-version-3-0-core-protocol/#requestingdata)
