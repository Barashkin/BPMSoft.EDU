---
title: "Фильтрация записей раздела"
description: "Пример фильтрации записей раздела через SelectQuery DataService (например, по полю «Код»)."
keywords: [DataService, SelectQuery, фильтрация]
related_classes: [SelectQuery, Filters]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Примеры использования DataService"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/primery-ispolzovaniya-dataservice/otfiltrovat-zapisi-razdela/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Примеры использования DataService***

[↑ К оглавлению](../../INDEX.md)

# Фильтрация записей раздела

> **Назначение:** чтение и фильтрация записей раздела через SelectQuery DataService (например, раздел «Контрагенты», фильтр по полю «Код»).

## Реализация фильтрации выборки через стороннее приложение

### Создать консольное приложение

  1. Запустите Microsoft Visual Studio версии 2019 и выше. Выберите шаблон «Консольное приложение» на языке C#.
  2. Задайте имя проекта.
  3. Выберите фреймворк .NET 8 или .NET Framework при выборе «Консольное приложение (.NET Framework)». Подробнее о поддерживаемых версиях фреймворков описано в статье [Системные требования BPMSoft](../razvertyvanie-on-site/sistemnye-trebovaniya-bpmsoft.md).
  4. Установите [BPMSoft SDK](https://www.nuget.org/packages/BPMSoftSDK) с помощью пакетного менеджера NuGet или добавьте в зависимости сторонние сборки из папки ..\BPMSoft.WebApp\bin\: 
     * BPMSoft.Core.dll;
     * Common.dll;
     * BPMSoft.Nui.ServiceModel.dll.
  5. Установите Nuget-пакет для сериализации текста в JSON-формат, например, Newtonsoft.


### Подключение библиотек 

В основной исходный файл проекта добавьте пространства имен для работы с текстом, http-запросами, JSON-форматом и библиотеки ядра BPMSoft: 
      
```csharp
using System.Text;
using System.Net;
using BPMSoft.Nui.ServiceModel.DataContract;
using BPMSoft.Core.Entities;
using Newtonsoft.Json
```

    
    

### Объявление полей и переменных

Определите в основном классе статическое поле HttpClient: 
      
      1. static HttpClient? client;
    
    

В основной метод класса добавьте следующие переменные с адресами сервисов авторизации и работы с данными системы: 
      
```csharp
private const string baseUri = @"https://test.bpmsoft.ru";

/* Строка запроса к методу Login сервиса AuthService.svc. */
private const string authServiceUri = baseUri + @"/ServiceModel/AuthService.svc/Login";

/* Строка пути запроса SelectQuery. */
/* Для портального пользователя selectQueryUri = baseUri + @"/DataService/ssp/json/reply/SelectQuery"; */
private const string selectQueryUri = baseUri + @"/DataService/json/SyncReply/SelectQuery";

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
/// CSRF-Cookie для работы с системой.
public static async Task Login()
{
    var csrfCookie = new Cookie();
    var allCookies = new List();
    try
    {
        /* Создаем контейнер cookie, который заполнится после аутентификации в системе. */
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
        allCookies = cookieContainer.GetCookies(uri).Cast().ToList();
        /* Используя LINQ выбираем авторизационную cookie BPMCSRF. */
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

    
    

### Создать экземпляр запроса

Перед отправкой POST-запроса необходимо создать его тело в JSON-формате. Для сериализации объекта SelectQuery в JSON используется сторонняя библиотека Newtonsoft.
      
      1. /* Экземпляр класса запроса. */
```javascript
var selectQuery = new SelectQuery()
{
    /* Название корневой схемы. */
    RootSchemaName = "Account",
    /* Коллекция добавляемых значений колонок. */
    Columns = new SelectQueryColumns()
    {
        /* Словарь колонок для выборки. */
        Items = new Dictionary()
        {
            {
                /* Добавляем Account.Name в выборку. */
                "Name",
                new SelectQueryColumn()
                {
                    Expression = new ColumnExpression()
                    {
                        ExpressionType = EntitySchemaQueryExpressionType.SchemaColumn,
                        ColumnPath = "Name"
                        }
                    }
                }
            }
        }
    };
28. /* Фильтры запроса. */
var selectFilters = new Filters()
{
    FilterType = BPMSoft.Nui.ServiceModel.DataContract.FilterType.FilterGroup,
    Items = new Dictionary
    {
        {
            /* Ключ. */
            "FilterCode",
            /* Значение. */
            new Filter
            {
                /* Тип фильтра — фильтр диапазона. */
                FilterType = BPMSoft.Nui.ServiceModel.DataContract.FilterType.Between,
                /* Тип сравнения — диапазон. */
                ComparisonType = FilterComparisonType.Between,
                /* Выражение, подлежащее проверке. */
                LeftExpression = new BaseExpression()
                {
                    /* Тип выражения — вложенный запрос. */
                    ExpressionType = EntitySchemaQueryExpressionType.SchemaColumn,
                    /* Путь к колонке относительно корневой схемы. */
                    ColumnPath = "Code"
                    },
                /* Конечное выражение диапазона фильтрации. */
                RightGreaterExpression = new BaseExpression()
                {
                    /* Тип выражения — параметр. */
                    ExpressionType = EntitySchemaQueryExpressionType.Parameter,
                    /* Параметр выражения. */
                    Parameter = new Parameter()
                    {
                        /* Тип данных параметра — целое число. */
                        DataValueType = DataValueType.Integer,
                        /* Значение параметра. */
                        Value = 65
                        }
                    },
                /* Начальное выражение диапазона фильтрации. */
                RightLessExpression = new BaseExpression()
                {
                    ExpressionType = EntitySchemaQueryExpressionType.Parameter,
                    Parameter = new Parameter()
                    {
                        DataValueType = DataValueType.Integer,
                        Value = 50
                        }
                    }
                }
            }
        }
    };
81. /* Заполнить фильтры в объекте запроса. */
selectQuery.Filters = selectFilters;
var json = JsonConvert.SerializeObject(selectQuery);
```

    
    

### Отправка запроса к DataService

В методе Login() был инициализирован объект HttpClient. Добавим к нему заголовок с аутентификационной cookie «BPMCSRF», заполним тело запроса с помощью сериализованного объекта в формате JSON и отправим запрос асинхронно, используя метод PostAsync() класса HttpClient. 
      
      1. /* Добавление CSRF-токена для авторизации. */
```javascript
client.DefaultRequestHeaders.Add(authCookie.Name, authCookie.Value);
/* Создание тела POST-запроса. */
var content = new StringContent(json, Encoding.UTF8, "application/json");
/* Отправка запроса и получение кода статуса. */
var response = client.PostAsync(selectQueryUri, content).Result
```

    
    

Результат выполнения программы — выборка по таблице «Account» с фильтрацией по полю «Код». 

## Реализация фильтрации выборки через IDE BPMSoft

Перед началом разработки необходимо создать новый пакет в конфигурации системы и изменить значение системной настройки «Текущий пакет»/«CurrentPackageId» на значение нового пакета. 

  * Для этого перейдите в дизайнер системы ![](../../media/upload/dmeclxufdbsc48a7s3x0ocyk6oxj4q0v.png), в раздел «Конфигурация»;
  * Нажмите на кнопку ![](../../media/upload/q92pb3paivzjp9cm2973u37nv4oc6gkb.png) для создания нового пакета (Рисунок 1);


Рисунок 1 — Создание нового пакета 

![Рисунок 1 — Создание нового пакета](../../media/upload/po42waru7k0ozlj0b8t6j6xw664et224.png)

  * Нажмите на кнопку «Создать и добавить зависимости». В блоке «Зависит от пакетов» добавьте пакеты «Base» и «UIv2»;
  * Обновите значение системной настройки «Текущий пакет» (Рисунок 2).


Рисунок 2 — Системная настройка «Текущий пакет» 

![Рисунок 2 — Системная настройка «Текущий пакет»](../../media/upload/20xde9k0603l7jg62twa3d6rryno0s2q.png)  


### Создать замещающий модуль

Из раздела «Конфигурация» создайте схему замещающей модели представления для раздела «Контрагенты». 

Рисунок 3 — Создание замещающей модели представления 

![Рисунок 3 — Создание замещающей модели представления](../../media/upload/310w018ex95ao5dmmj9q7wbxqnudqgp7.png)

Родительским объектом выберите «Раздел контрагенты (AccountSectionV2)» (Рисунок 4).

Рисунок 4 — Настройка замещающей модели представления 

![Рисунок 4 — Настройка замещающей модели представления](../../media/upload/6iue3xnc84m6eul9pupe1j5pkxc9cwdl.png)

### Расширение класса раздела

В BPMSoft используется [ExtJS](https://www.sencha.com/products/extjs/) для работы с классами. Для расширения класса раздела «Контрагенты» добавьте следующий код в схему раздела: 
      
```javascript
define("AccountSectionV2", [], function() {
        return {
            
            };
        });
```

    
    

Рисунок 5 — Настройка локализуемой строки для названия кнопки 

![Рисунок 5 — Настройка локализуемой строки для названия кнопки](../../media/upload/wwbq49oz11ree6xvvhr73ziio1nkolyd.png)

Добавьте в блок «return» свойство «diff» для размещения кнопки: 
      
      1. diff: /**SCHEMA_DIFF*/[
        2.     	/* Метаданные для добавления в раздел пользовательской кнопки. */
```javascript
{
    /* Выполняется операция добавления элемента на страницу. */
    "operation": "insert",
    /* Название родительского элемента управления, в который добавляется кнопка. */
    "parentName": "SeparateModeActionButtonsLeftContainer",
    /* Кнопка добавляется в коллекцию элементов управления родительского элемента (мета-имя которого указано в parentName). */
    "propertyName": "items",
    /* Мета-имя добавляемой кнопки. */
    "name": "SelectFilterQueryAccountButton",
    /* Свойства элемента. */
    "values": {
        /* Тип добавляемого элемента — кнопка. */
        "itemType": BPMSoft.ViewItemType.BUTTON,
        /* Привязка заголовка кнопки к локализуемой строке схемы. */
        "caption": { bindTo: "Resources.Strings.SelectFilterQueryAccountButtonCaption" },
        /* Привязка метода-обработчика нажатия кнопки. */
        "click": { bindTo: "onSelectFilterQueryAccountClick" },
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
    onSelectFilterQueryAccountClick: function() {
        /* Создание экземпляра класса BPMSoft.EntitySchemaQuery. */
        var select = Ext.create("BPMSoft.EntitySchemaQuery", {
                /* Название корневой схемы. */
                rootSchemaName: "Account"
                });
        /* Добавление в запрос колонки "Название". */
        select.addColumn("Name");
        
        /* Добавление фильтра по колонке "Код". */
        var firstFilter = select.createColumnBetweenFilterWithParameters("Code", 50, 65);
        
        /* Добавление фильтра в объект EntitySchemaQuery. */
        select.filters.add("firstFilter", firstFilter);
        
        /* Запрос к серверу на обновление данных.
        Получение всей коллекции записей и ее отображение в консоли браузера. */
        select.getEntityCollection(function(result) {
                if (!result.success) {
                    /* Обработка/логирование ошибки. */
                    this.showInformationDialog("Ошибка запроса данных");
                    return;
                    }
                /* Выводимое сообщение. */
                var message = "";
                /* Перебор результирующей коллекции и построение выводимого сообщения. */
                result.collection.each(function(item) {
                        message += "Название: " + item.get("Name") + "\n";
                        });
                /* Вывод сообщения в консоль. */
                window.console.log(message);
                }, this);
        }
    },
```

    
    

Работа с классом SelectQuery со стороны Front-end происходит следующим образом: 

  1. Создание объекта класса «EntitySchemaQuery» с помощью Ext.Create().
  2. Установка параметров запроса.
  3. Отправка запроса с помощью метода getEntityCollection() объекта «EntitySchemaQuery».


Сохраните схему замещающей модели представления. 

После выполнения всех пунктов разработки рекомендуется очистить кэш браузера и обновить страницу. 

После обновления страницы в разделе «Контрагенты» отобразится кнопка для добавления новой записи. 

## Связанные темы

- [DataService](../integratsii/dataservice.md)
