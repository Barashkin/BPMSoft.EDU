---
title: "Добавление и изменение записи раздела"
description: "Пример пакетного запроса BatchQuery: добавление записи раздела и последующее обновление поля."
keywords: [DataService, BatchQuery, InsertQuery, UpdateQuery]
related_classes: [BatchQuery, InsertQuery, UpdateQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Примеры использования DataService"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/primery-ispolzovaniya-dataservice/dobavit-i-izmenit-zapis-razdela/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Примеры использования DataService***

[↑ К оглавлению](../../INDEX.md)

# Добавление и изменение записи раздела

> **Назначение:** пакетный запрос через BatchQuery — добавление записи в раздел (например, «Контрагенты») и последующее изменение поля в одном HTTP-запросе.

## Реализация пакетного запроса через стороннее приложение

### Создать консольное приложение

  1. Запустите Microsoft Visual Studio версии 2019 и выше. Выберите шаблон «Консольное приложение» на языке C#.
  2. Задайте имя проекта, например, «BatchQueryAccount».
  3. Выберите фреймворк .NET 8 или .NET Framework при выборе «Консольное приложение (.NET Framework)». Подробнее о поддерживаемых версиях фреймворков описано в статье [Системные требования BPMSoft](../razvertyvanie-on-site/sistemnye-trebovaniya-bpmsoft.md).
  4. Установите [BPMSoft SDK](https://www.nuget.org/packages/BPMSoftSDK) с помощью пакетного менеджера NuGet или добавьте в зависимости сторонние сборки из папки ..\BPMSoft.WebApp\bin\: 
     * BPMSoft.Core.dll;
     * Common.dll;
     * BPMSoft.Nui.ServiceModel.dll.
  5. Установите Nuget-пакет для сериализации текста в JSON-формат, например, Newtonsoft.


### Подключение библиотек

В основной исходный файл добавьте строки подключения пространств имен и библиотек ядра приложения: 
      
```csharp
using System.Text;
using System.Net;
using BPMSoft.Nui.ServiceModel.DataContract;
using BPMSoft.Core.Entities;
using Newtonsoft.Json;
```

    
    

### Объявление полей и переменных

Определите в основном классе статическое поле HttpClient:  
static HttpClient? client;

Также добавьте следующие переменные с адресами сервисов авторизации и работы с данными системы: 
      
```csharp
private const string baseUri = @"https://test.bpmsoft.ru";
/* Строка запроса к методу Login сервиса AuthService.svc. */
private const string authServiceUri = baseUri + @"/ServiceModel/AuthService.svc/Login";
/* Строка пути запроса BatchQuery. */
/* Для портального пользователя batchQueryUri = baseUri + @"/DataService/ssp/json/reply/BatchQuery"; */
private const string batchQueryUri = baseUri + @"/DataService/json/reply/BatchQuery";
/* Логин для авторизации. */
private const string UserName = "Supervisor";
/* Пароль для авторизации. */
private const string UserPassword = "Supervisor";
```

    
    

### Аутентификация в BPMSoft

Ниже приведён метод получения аутентификационных CSRF-cookie для выполнения последующего запроса к сервису.  
Аутентификация происходит с помощью данных учетной записи пользователя и POST-запроса к сервису аутентификации AuthService. 
      
```csharp
/// <summary>
/// Метод аутентификации в системе, возвращает csrfCookie.
/// </summary>
/// <returns>CSRF-Cookie для работы с системой.</returns>
public static async Task<Cookie> Login()
{
    var csrfCookie = new Cookie();
    var allCookies = new List<Cookie>();
    try
    {
        /* Создаем контейнер cookie, который заполнится после аутентификации 
        * в системе. */
        var cookieContainer = new CookieContainer();
        /* Обработчик класса HttpClientHandler. */
        var handler = new HttpClientHandler();
        handler.CookieContainer = cookieContainer;
        client = new HttpClient(handler);
        /* Создаем объект с данными для аутентификации и сериализуем в JSON-вид. */
        var body = JsonConvert.SerializeObject(new
            {
                UserName,
                UserPassword
                });
        /* Заполняем тело запроса. */
        var content = new StringContent(body, Encoding.UTF8, "application/json");
        /* Отправка POST-запроса к сервису аутентификации. */
        var response = await client.PostAsync(authServiceUri, content);
        var uri = new Uri(authServiceUri);
        /* Создаём список cookie из контейнера. */
        allCookies = cookieContainer.GetCookies(uri).Cast<Cookie>().ToList();
        /* Используя LINQ выбираем аутентификационную cookie BPMCSRF. */
        csrfCookie = allCookies.Where(x => x.Name == "BPMCSRF").First();
        }
    catch (HttpRequestException e)
    {
        Console.WriteLine($"\nException Caught!\nMessage: {e.Message}");
        }
    return csrfCookie;
    }
```

    
    

Затем в основном методе класса осуществите вызов метода Login() для получения аутентификационных Cookie:
      
      1. /* Cookie аутентификации системы. */
```javascript
var authCookie = Login().Result;
```

    
    

### Конфигурация подзапросов

Перед отправкой запроса службе BatchQuery необходимо сконфигурировать объекты подзапросов: InsertQuery и UpdateQuery. 
      
      1. /* Экземпляр класса запроса . */
```javascript
var insertQuery = new InsertQuery()
{
    /* Название корневой схемы. */
    RootSchemaName = "Account",
    /* Коллекция добавляемых значений колонок. */
    ColumnValues = new ColumnValues()
    {
        /* Коллекция ключ-значение. */
        Items = new Dictionary<string, ColumnExpression>
        {
            /* Колонка Name. */
            {
                /* Ключ */
                "Name",
                /* Значение — экземпляр класса выражения запроса к схеме объекта. Конфигурирование колонки "Name" */
                new ColumnExpression
                {
                    /* Тип выражения запроса к схеме объекта — параметр. */
                    ExpressionType = EntitySchemaQueryExpressionType.Parameter,
                    /* Параметр выражения запроса. */
                    Parameter = new Parameter
                    {
                        /* Значение параметра. */
                        Value = "Новая компания",
                        /* Тип данных параметра — строка. */
                        DataValueType = DataValueType.Text
                        }
                    }
                }
            }
        }
    };

/* Экземпляр класса запроса.  */
var updateQuery = new UpdateQuery()
{
    /* Название корневой схемы. */
    RootSchemaName = "Account",
    /* Новые значения колонок. */
    ColumnValues = new ColumnValues()
    {
        /* Коллекция ключ-значение. */
        Items = new Dictionary<string, ColumnExpression>()
        {
            /* Колонка AlternativeName. */
            {
                /* Ключ. */
                "AlternativeName",
                /* Значение — экземпляр класса выражения запроса к схеме объекта. Конфигурирование колонки AlternativeName. */
                new ColumnExpression()
                {
                    /* Тип выражения запроса к схеме объекта — параметр. */
                    ExpressionType = EntitySchemaQueryExpressionType.Parameter,
                    /* Параметр выражения запроса. */
                    Parameter = new Parameter()
                    {
                        /* Значение параметра. */
                        Value = "Контрагент по умолчанию.",
                        /* Тип данных параметра — строка. */
                        DataValueType = DataValueType.Text
                        }
                    }
                }
            }
        },
    /* Фильтры запроса. */
    Filters = new Filters()
    {
        /* Тип фильтра — группа. */
        FilterType = BPMSoft.Nui.ServiceModel.DataContract.FilterType.FilterGroup,
        /* Коллекция фильтров. */
        Items = new Dictionary<string, Filter>()
        {
            /* Фильтрация по имени. */
            {
                /* Ключ. */
                "FilterByName",
                /* Значение. */
                new Filter
                {
                    /* Тип фильтра — фильтр сравнения. */
                    FilterType = BPMSoft.Nui.ServiceModel.DataContract.FilterType.CompareFilter,
                    /* Тип сравнения — начинается выражением. */
                    ComparisonType = FilterComparisonType.Equal,
                    /* Выражение, подлежащее проверке. */
                    LeftExpression = new BaseExpression()
                    {
                        /* Тип выражения — колонка схемы. */
                        ExpressionType = EntitySchemaQueryExpressionType.SchemaColumn,
                        /* Путь к колонке. */
                        ColumnPath = "Name"
                        },
                    /* Выражение фильтрации. */
                    RightExpression = new BaseExpression()
                    {
                        /* Тип выражения — параметр. */
                        ExpressionType = EntitySchemaQueryExpressionType.Parameter,
                        /* Параметр выражения. */
                        Parameter = new Parameter()
                        {
                            /* Тип данных параметра — текст. */
                            DataValueType = DataValueType.Text,
                            /* Значение параметра. */
                            Value = "Новая компания"
                            }
                        }
                    }
                }
            }
        }
    }
```

    
    

### Формирование JSON

Служба BatchQuery обрабатывает коллекцию «items», состоящую из подзапросов с обозначенными типами. Формат должен быть следующим: 
      
```json
{
    "items": [
        {
            "__type": "BPMSoft.Nui.ServiceModel.DataContract.<**тип запроса** >",
            <остальные параметры запроса>… 
            },
        {
            "__type": "BPMSoft.Nui.ServiceModel.DataContract.<тип запроса>",
            <остальные параметры запроса>… 
            }, 
        …
        ]
    }
```

    
    

После создания экземпляров подзапросов необходимо сформировать тело запроса BatchQuery: 
      
      1. /* Сериализация экземпляра класса запроса на добавление в JSON-строку. */
```javascript
var jsonInsert = JsonConvert.SerializeObject(insertQuery);
/* Добавление поля __type в JSON-тело запроса. */
jsonInsert = jsonInsert.Insert(1, @"""__type"": ""BPMSoft.Nui.ServiceModel.DataContract.InsertQuery"",");

/* Сериализация экземпляра класса запроса на добавление в JSON-строку. */
var jsonUpdate = JsonConvert.SerializeObject(updateQuery);
/* Добавление поля __type в JSON-тело запроса. */
jsonUpdate = jsonUpdate.Insert(1, @"""__type"": ""BPMSoft.Nui.ServiceModel.DataContract.UpdateQuery"",");

/* Объединение запросов в коллекцию items. */
var json = @"{""items"": [" + jsonInsert + "," + jsonUpdate + "]}";
```

    
    

### Отправка запроса к DataService

В методе Login() был инициализирован объект HttpClient. Добавим к нему заголовок с аутентификационной cookie «BPMCSRF», заполним тело запроса с помощью сериализованного объекта в формате JSON и отправим запрос асинхронно, используя метод PostAsync() класса HttpClient. 
      
      1. /* Добавление CSRF-токена для авторизации. */
```javascript
client.DefaultRequestHeaders.Add(authCookie.Name, authCookie.Value);
/* Создание тела POST-запроса. */
var content = new StringContent(json, Encoding.UTF8, "application/json");
/* Отправка запроса и получение кода статуса. */
var response = client.PostAsync(batchQueryUri, content).Result;
```

    
    

Результат выполнения программы – добавление записи в таблицу «Account» с названием «Новая компания» и изменение колонки «AlternativeName» на «Контрагент по умолчанию». 

### Реализация пакетного запроса через IDE BPMSoft

Перед началом разработки необходимо создать новый пакет в конфигурации системы и изменить системную настройку «Текущий пакет»/«CurrentPackageId» на значение нового пакета. 

Для этого перейдите в дизайнере системы ![](../../media/upload/dmeclxufdbsc48a7s3x0ocyk6oxj4q0v.png) в раздел «Конфигурация». 

Нажмите на кнопку ![](../../media/upload/q92pb3paivzjp9cm2973u37nv4oc6gkb.png) для создания нового пакета (Рисунок 1). 

Рисунок 1 — Создание нового пакета 

![](../../media/upload/im2gchfw9zcqzqw6mmdwork6rwmzrd91.png)  


Нажмите на кнопку «Создать и добавить зависимости». В блоке «Зависит от пакетов» добавьте пакеты «Base» и «UIv2». 

Обновите значение системной настройки «Текущий пакет» (Рисунок 2). 

Рисунок 2 — Системная настройка «Текущий пакет»  


![](../../media/upload/br3y8v8fditj0ccwtchn54pl39z4vosh.png)

### Создать замещающий модуль 

Из раздела «Конфигурация» создайте схему замещающей модели представления для раздела «Контрагенты». 

Рисунок 3 — Создание замещающей модели представления  


![](../../media/upload/cfwm43dl88os5jkdeom608318elwq8fb.png)

Родительским объектом выберите «Раздел контрагенты (AccountSectionV2)» (Рисунок 4). 

Рисунок 4 — Настройка замещающей модели представления  


![](../../media/upload/asenj34nv77qhkgqjtn3rnot5aidy19t.png)  


### Расширение класса раздела

В BPMSoft используется [ExtJS](https://www.sencha.com/products/extjs/) для работы с классами. Для расширения класса раздела «Контрагенты» добавьте следующий код в схему раздела: 
      
```javascript
define("AccountSectionV2", [], function() {		
        return {
            };
        });
```

    
    

### Размещение кнопки

Для хранения строк с мультиязычным текстом в системе используются локализуемые строки. Название кнопки реализуем с помощью локализуемой строки по кнопке ![](../../media/upload/q92pb3paivzjp9cm2973u37nv4oc6gkb.png). 

Рисунок 5 — Настройка локализуемой строки для названия кнопки 

![](../../media/upload/9yfvmozk4jmpp16es7yvd7plxz4douue.png)  


Добавьте в блок «return» свойство «diff» для размещения кнопки: 
      
      1. diff: /**SCHEMA_DIFF*/[
        2.        /* Метаданные для добавления в раздел пользовательской кнопки. */
```javascript
{
    /* Выполняется операция добавления элемента на страницу. */
    "operation": "insert",
    /* Название родительского элемента управления, в который добавляется кнопка. */
    "parentName": "SeparateModeActionButtonsLeftContainer",
    /* Кнопка добавляется в коллекцию элементов управления родительского элемента (мета-имя которого указано в parentName). */
    "propertyName": "items",
    /* Мета-имя добавляемой кнопки. */
    "name": "UpdateQueryAccountButton",
    /* Свойства элемента. */
    "values": {
        /* Тип добавляемого элемента — кнопка. */
        "itemType": BPMSoft.ViewItemType.BUTTON,
        /* Привязка заголовка кнопки к локализуемой строке схемы. */
        "caption": { bindTo: "Resources.Strings.BatchQueryAccountButtonCaption" },
        /* Привязка метода-обработчика нажатия кнопки. */
        "click": { bindTo: "onBatchQueryAccountClick" },
        "layout": {
            "column": 12,
            "row": 0,
            "colSpan": 1
            }
        }
    }
]/**SCHEMA_DIFF*/
```

    
    

### Добавить метод-обработчик

В блок «return» добавьте свойство «methods» для реализации метода-обработчика события нажатия кнопки: 
      
```javascript
methods: {
    /* Метод-обработчик нажатия кнопки. */
    onBatchQueryAccountClick: function() {
        /* Создание экземпляра класса BPMSoft.InsertQuery. */
        let insertQuery = Ext.create("BPMSoft.InsertQuery", {
                /* Название корневой схемы. */
                rootSchemaName: "Account"
                });
        
        /* Конфигурация колонки "Name". */
        insertQuery.setParameterValue("Name", "Новая компания", BPMSoft.DataValueType.TEXT);
        
        /* Создание экземпляра класса BPMSoft.UpdateQuery. */
        let updateQuery = Ext.create("BPMSoft.UpdateQuery", {
                /* Название корневой схемы. */
                rootSchemaName: "Account"
                });
        
        /* Создание экземпляра фильтра по названию компании. */
        let firstFilter = updateQuery.createColumnFilterWithParameter(BPMSoft.ComparisonType.EQUAL, "Name", "Новая компания");
        
        /* Добавление фильтра в запрос. */
        updateQuery.filters.add("firstFilter", firstFilter);
        /* Конфигурация изменения в колонке. */
        updateQuery.setParameterValue("AlternativeName", "Контрагент по умолчанию.", BPMSoft.DataValueType.TEXT);
        
        /* Создание экземпляра класса BPMSoft.BatchQuery. */
        let batchQuery = Ext.create("BPMSoft.BatchQuery");
        
        /* Добавление InsertQuery в запрос. */
        batchQuery.add(insertQuery);
        /* Добавление UpdateQuery в запрос. */
        batchQuery.add(updateQuery);
        
        /* Запрос к серверу на обновление данных. */
        batchQuery.execute(function(result) {
                if (!result.success) {
                    /* Обработка ошибки. */
                    this.showInformationDialog("Ошибка запроса данных");
                    return;
                    }
                /* Обновление сетки записей. */
                this.reloadGridData();
                }, this);
        }
    }
```

    
    

Работа с классом BatchQuery со стороны Front-end происходит следующим образом: 

  1. Создание объектов подзапросов службы «DataService» с помощью Ext.Create().
  2. Создание объекта класса «BatchQuery» с помощью Ext.Create().
  3. Добавление подзапросов с помощью метода add() объекта «BatchQuery».
  4. Отправка запроса с помощью метода execute() объекта «BatchQuery»


Сохраните схему замещающей модели представления. 

После выполнения всех пунктов разработки рекомендуется очистить кэш браузера и обновить страницу. 

После обновления страницы в разделе «Контрагенты» отобразится кнопка для обновления записи. 

## Связанные темы

- [DataService](../integratsii/dataservice.md)
