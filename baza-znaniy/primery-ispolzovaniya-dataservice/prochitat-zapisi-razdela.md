---
title: "Чтение записей раздела"
description: "Пример чтения записей раздела «Контрагенты» через SelectQuery сервиса DataService."
keywords: [DataService, SelectQuery, чтение записей]
related_classes: [SelectQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Примеры использования DataService"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/primery-ispolzovaniya-dataservice/prochitat-zapisi-razdela/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Примеры использования DataService***

[↑ К оглавлению](../../INDEX.md)

# Чтение записей раздела

> **Назначение:** чтение записей раздела через класс SelectQuery сервиса DataService (например, раздел «Контрагенты»).

## Реализация чтения записей раздела через стороннее приложение

### Создать консольное приложение

  1. Запустите Microsoft Visual Studio версии 2019 и выше. Выберите шаблон «Консольное приложение» на языке C#.
  2. Задайте имя проекта
  3. Выберите фреймворк .NET 8 или .NET Framework при выборе «Консольное приложение (.NET Framework)». Подробнее о поддерживаемых версиях фреймворков описано в статье [Системные требования BPMSoft](../razvertyvanie-on-site/sistemnye-trebovaniya-bpmsoft.md).
  4. Установите [BPMSoft SDK](https://www.nuget.org/packages/BPMSoftSDK) с помощью пакетного менеджера NuGet или добавьте в зависимости сторонние сборки из папки ..\BPMSoft.WebApp\bin\: 
     * BPMSoft.Core.dll;
     * BPMSoft.Common.dll;
     * BPMSoft.Nui.ServiceModel.dll.
  5. Установите Nuget-пакет для сериализации текста в JSON-формат, например, Newtonsoft.


### Подключение библиотек

В основной исходный файл проекта добавьте пространства имен для работы с текстом, http-запросами, JSON-форматом и библиотеки ядра BPMSoft: 
      
```csharp
using System.Text;
using System.Net;
using BPMSoft.Nui.ServiceModel.DataContract;
using BPMSoft.Core.Entities;
using Newtonsoft.Json;
```

    
    

### Объявление полей и переменных

Определите в основном классе статическое поле HttpClient: 
      
      1. static HttpClient? client;
    
    

Также добавьте следующие переменные с адресами сервисов авторизации и работы с данными системы: 
      
```csharp
private const string baseUri = @"https://test.bpmsoft.ru"; 

/* Строка запроса к методу Login сервиса AuthService.svc. */
private const string authServiceUri = baseUri + @"/ServiceModel/AuthService.svc/Login";

/* Строка пути запроса SelectQuery. */
/* Для портального пользователя selectQueryUri = baseUri + @"/DataService/ssp/json/reply/SelectQuery"; */
private const string selectQueryUri = baseUri + @"/DataService/json/reply/SelectQuery";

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
        allCookies = cookieContainer.GetCookies(uri).Cast<Cookie>().ToList();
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
    };

/* Экземпляр класса выражения запроса к схеме объекта.
Предназначен для конфигурирования колонки [Название]. */
var columnExpressionName = new ColumnExpression
{
    /* Тип выражения запроса к схеме объекта — параметр. */
    ExpressionType = EntitySchemaQueryExpressionType.SchemaColumn,
    /* Параметр выражения запроса. */
    ColumnPath = "Name"
    };

var selectQueryColumnName = new SelectQueryColumn()
{
    Caption = "Название компании",
    OrderDirection = OrderDirection.Ascending,
    OrderPosition = 0,
    Expression = columnExpressionName
    };

/* Инициализация коллекции колонок запроса. */
selectQuery.Columns.Items = new Dictionary()
{
    { 
        "Name",
        selectQueryColumnName
        }
    };
37. /* Сериализация экземпляра класса запроса на добавление в JSON-строку. */
var json = JsonConvert.SerializeObject(selectQuery);
```

    
    

### Отправка запроса к DataService

В методе Login() был инициализирован объект HttpClient. Добавим к нему хедер с аутентификационной cookie «BPMCSRF», заполним тело запроса с помощью сериализованного объекта в формате JSON и отправим запрос асинхронно, используя метод PostAsync() класса HttpClient. 
      
      1. /* Добавление CSRF-токена для авторизации. */
```javascript
client.DefaultRequestHeaders.Add(authCookie.Name, authCookie.Value);
/* Создание тела POST-запроса. */
var content = new StringContent(json, Encoding.UTF8, "application/json");
/* Отправка запроса и получение кода статуса. */
var response = client.PostAsync(selectQueryUri, content).Result;
```

    
    

Результат выполнения программы — выборка по таблице «Account». 

## Реализация чтения записей через IDE BPMSoft

Рисунок 1 — Пример реализации чтения записи через IDE BPMSoft 

![Рисунок 1 — Пример реализации чтения записи через IDE BPMSoft](../../media/other/Анимация SelectQuery.gif)  


Перед началом разработки необходимо создать новый пакет в конфигурации системы и изменить значение системной настройки «Текущий пакет» /«CurrentPackageId» на значение нового пакета. 

Для этого перейдите в Дизайнере системы ![Дизайнер системы.svg](../../media/upload/rh15grav8pclxigkqesrgd7hfwkkwl44.svg) в раздел «Конфигурация».  
Нажмите на кнопку ![Создать пакет.svg](../../media/upload/1ajr3m25cj4iw7g58l18v819rhesp0pm.svg) для создания нового пакета (Рисунок 2). 

Рисунок 2 — Создание нового пакета 

_![Рисунок 2 — Создание нового пакета](../../media/upload/0ge9xmp66upegp0jqtkm86y3anpwgbd3.png)  


_

Нажмите на кнопку «Создать и добавить зависимости». В блоке «Зависит от пакетов» добавьте пакеты «Base» и «UIv2». 

Обновите значение системной настройки «Текущий пакет» (Рисунок 3). 

Рисунок 3 — Системная настройка «Текущий пакет» 

_![Рисунок 3 — Системная настройка «Текущий пакет»](../../media/upload/d7ktkanu5h5ra4ddua8fvwtfvswfi2d8.png)

_  


### Создать замещающий модуль

Из раздела «Конфигурация» создайте схему замещающей модели представления для раздела «Контрагенты». 

Рисунок 4 — Создание замещающей модели представления 

_![Рисунок 4 — Создание замещающей модели представления](../../media/upload/c188mys08einl4od5jgjoqogqrwnwwqg.png)  


_

Родительским объектом выберите «Раздел контрагенты (AccountSectionV2)» (Рисунок 5). 

Рисунок 5 — Настройка замещающей модели представления 

_![Рисунок 5 — Настройка замещающей модели представления](../../media/upload/ai1hsthv9wp77ym9y4451gew3r8xo31f.png)  


_

### Расширение класса раздела

В BPMSoft используется [ExtJS](https://www.sencha.com/products/extjs/) для работы с классами. Для расширения класса раздела «Контрагенты» добавьте следующий код в схему раздела: 
      
```javascript
define("AccountSectionV2", [], function() {
        return {
            
            };
        });
```

    
    

### Размещение кнопки

Для хранения строк с мультиязычным текстом в системе используются локализуемые строки. Название кнопки реализуем с помощью локализуемой строки по кнопке ![Создать пакет.svg](../../media/upload/1ajr3m25cj4iw7g58l18v819rhesp0pm.svg). 

Рисунок 6 — Настройка локализуемой строки для названия кнопки 

_![Рисунок 6 — Настройка локализуемой строки для названия кнопки](../../media/upload/l569ktrw55axplset1qxhe55lxy1n3a3.png)  


_

Добавьте в блок «return» свойство «diff» для размещения кнопки: 
      
      1. diff: /**SCHEMA_DIFF*/ [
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
    "name": "SelectQueryAccountButton",
    /* Свойства элемента. */
    "values": {
        /* Тип добавляемого элемента — кнопка. */
        "itemType": BPMSoft.ViewItemType.BUTTON,
        /* Привязка заголовка кнопки к локализуемой строке схемы. */
        "caption": { bindTo: "Resources.Strings.SelectQueryAccountButtonCaption" },
        /* Привязка метода-обработчика нажатия кнопки. */
        "click": { bindTo: "onSelectQueryAccountClick" },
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
    onSelectQueryAccountClick: function() {
        /* Создание экземпляра класса BPMSoft.EntitySchemaQuery. */
        let select = Ext.create("BPMSoft.EntitySchemaQuery", {
                /* Название корневой схемы. */
                rootSchemaName: "Account"
                });
        /* Добавление в запрос колонки "Название". */
        select.addColumn("Name");
        /* Запрос к серверу на обновление данных.
        Получение всей коллекции записей и ее отображение в консоли браузера. */
        select.getEntityCollection(function(result) {
                if (!result.success) {
                    /* Обработка/логирование ошибки. */
                    this.showInformationDialog("Ошибка запроса данных");
                    return;
                    }
                /* Выводимое сообщение. */
                let message = "";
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
