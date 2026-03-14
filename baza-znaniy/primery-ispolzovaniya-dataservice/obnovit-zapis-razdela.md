---
title: "Обновление записи раздела"
description: "Пример обновления записей раздела через UpdateQuery DataService: фильтр по названию и изменение значения."
keywords: [DataService, UpdateQuery, обновление записей]
related_classes: [UpdateQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Примеры использования DataService"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/primery-ispolzovaniya-dataservice/obnovit-zapis-razdela/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Примеры использования DataService***

[↑ К оглавлению](../../INDEX.md)

# Обновление записи раздела

> **Назначение:** обновление записей раздела через UpdateQuery DataService (например, раздел «Контрагенты», фильтр по полю «Название», замена значения).

## Реализация обновления записи через стороннее приложение

### Создать консольное приложение

  1. Запустите Microsoft Visual Studio версии 2019 и выше. Выберите шаблон «Консольное приложение» на языке C#.
  2. Задайте имя проекта.
  3. Выберите либо, фреймворк .NET 8, либо .NET Framework при выборе «Консольное приложение (.NET Framework)». Подробнее о поддерживаемых версиях фреймворков описано в статье [Системные требования BPMSoft](../razvertyvanie-on-site/sistemnye-trebovaniya-bpmsoft.md).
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

/* Строка пути запроса UpdateQuery. */
/* Для портального пользователя updateQueryUri = baseUri + @"/DataService/ssp/json/reply/UpdateQuery"; */
private const string updateQueryUri = baseUri + @"/DataService/json/reply/UpdateQuery";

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

Перед отправкой POST-запроса необходимо создать его тело в JSON-формате. Для сериализации объекта UpdateQuery в JSON используется сторонняя библиотека Newtonsoft. 
      
      1. /* Экземпляр класса запроса. */
```javascript
var updateQuery = new UpdateQuery()
{
    /* Название корневой схемы. */
    RootSchemaName = "Account",
    /* Новые значения колонок. */
    ColumnValues = new ColumnValues()
    {
        /* Коллекция ключ-значение. */
        Items = new Dictionary()
        {
            /* Колонка Name. */
            {
                /* Ключ. */
                "Name",
                /* Значение — экземпляр класса выражения запроса к схеме объекта.
                Конфигурирование колонки "Name" */
                new ColumnExpression()
                {
                    /* Тип выражения запроса к схеме объекта — параметр. */
                    ExpressionType = EntitySchemaQueryExpressionType.Parameter,
                    /* Параметр выражения запроса. */
                    Parameter = new Parameter()
                    {
                        /* Значение параметра. */
                        Value = "Новая компания",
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
        Items = new Dictionary()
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
                            Value = "Тестовая компания"
                            }
                        }
                    }
                }
            }
        }
    };
81. /* Сериализация экземпляра класса запроса на добавление в JSON-строку. */
var json = JsonConvert.SerializeObject(updateQuery);
```

    
    

### Отправка запроса к DataService

В методе Login() был инициализирован объект HttpClient. Добавим к нему хедер с аутентификационной cookie «BPMCSRF», заполним тело запроса с помощью сериализованного объекта в формате JSON и отправим запрос асинхронно, используя метод PostAsync() класса HttpClient. 
      
      1. /* Добавление CSRF-токена для авторизации. */
```javascript
client.DefaultRequestHeaders.Add(authCookie.Name, authCookie.Value);
/* Создание тела POST-запроса. */
var content = new StringContent(json, Encoding.UTF8, "application/json");
/* Отправка запроса и получение кода статуса. */
var response = client.PostAsync(updateQueryUri, content).Result;
```

    
    

Результат выполнения программы – обновление записи таблицы «Account» с названием «Тестовая компания» на название «Новая компания». 

## Реализация обновления записи через IDE BPMSoft

![](../../media/other/Анимация.gif)

Перед началом разработки необходимо создать новый пакет в конфигурации системы и изменитьзначение системной настройки «Текущий пакет» /«CurrentPackageId» на значение нового пакета. 

Для этого перейдите в дизайнере системы ![Дизайнер системы \(1\).svg](../../media/upload/rh15grav8pclxigkqesrgd7hfwkkwl44.svg) в раздел «Конфигурация».  
Нажмите на кнопку ![Создать пакет.svg](../../media/upload/1ajr3m25cj4iw7g58l18v819rhesp0pm.svg) для создания нового пакета (Рисунок 1). 

Рисунок 1 — Создание нового пакета 

_![Рисунок 1 — Создание нового пакета](../../media/upload/tbm7mk8if60fv33mkh2daxixk3mb0xmm.png)  


_

Нажмите на кнопку «Создать и добавить зависимости». В блоке «Зависит от пакетов» добавьте пакеты «Base» и «UIv2». 

Обновите значение системной настройки «Текущий пакет» (Рисунок 2). 

Рисунок 2 — Системная настройка «Текущий пакет» 

_![Рисунок 2 — Системная настройка «Текущий пакет»](../../media/upload/1psb4bu1ktp5lsn2id8incwgp5i30w8y.png)

_  


### Создать замещающий модуль

Из раздела «Конфигурация» создайте схему замещающей модели представления для раздела «Контрагенты». 

Рисунок 3 — Создание замещающей модели представления 

_![Создать замещающий модуль.png](../../media/upload/g6wwcjqlsxa3d07d2d8p5e9h7c774s7y.png)  


_

Родительским объектом выберите «Раздел контрагенты (AccountSectionV2)» (Рисунок 4). 

Рисунок 4 — Настройка замещающей модели представления 

_![Рисунок 4 — Настройка замещающей модели представления](../../media/upload/08kgh5lyamfkibjox4846hcl2isg5h2c.png)  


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

Для хранения строк с мультиязычным текстом в системе используются локализуемые строки. Название кнопки реализуем с помощью локализуемой строки по кнопке ![Создать пакет \(1\).svg](../../media/upload/1ajr3m25cj4iw7g58l18v819rhesp0pm.svg). 

Рисунок 5 — Настройка локализуемой строки для названия кнопки 

_![Рисунок 5 — Настройка локализуемой строки для названия кнопки](../../media/upload/kplbwyd6yi1t59nyjnejhwqvkymv5a5z.png)  


_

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
    "name": "UpdateQueryAccountButton",
    /* Свойства элемента. */
    "values": {
        /* Тип добавляемого элемента — кнопка. */
        "itemType": BPMSoft.ViewItemType.BUTTON,
        /* Привязка заголовка кнопки к локализуемой строке схемы. */
        "caption": { bindTo: "Resources.Strings. UpdateQueryAccountButtonCaption" },
        /* Привязка метода-обработчика нажатия кнопки. */
        "click": { bindTo: "onUpdateQueryAccountClick" },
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
    onUpdateQueryAccountClick: function() {
        /* Создание экземпляра класса BPMSoft.UpdateQuery. */
        let update = Ext.create("BPMSoft.UpdateQuery", {
                /* Название корневой схемы. */
                rootSchemaName: "Account"
                });
        
        /* Создание экземпляра фильтра по названию компании. */
        let firstFilter = update.createColumnFilterWithParameter(BPMSoft.ComparisonType.EQUAL, "Name", "Тестовая компания");
        
        /* Добавление фильтра в запрос. */
        update.filters.add("firstFilter", firstFilter);
        
        /* Изменения, которые необходимо выполнить с записью. */
        update.setParameterValue("Name", "Новая компания", BPMSoft.DataValueType.TEXT);
        
        /* Запрос к серверу на обновление данных. */
        update.execute(function(result) {
                if (!result.success) {
                    /* Обработка/логирование ошибки. */
                    this.showInformationDialog("Ошибка запроса данных");
                    return;
                    }
                /* Обновление сетки записей. */
                this.reloadGridData();
                }, this);
        }
    }
```

    
    

Работа с классом UpdateQuery со стороны Front-end происходит следующим образом: 

  1. Создание объекта класса «UpdateQuery» с помощью Ext.Create().
  2. Установка параметров запроса.
  3. Отправка запроса с помощью метода execute() объекта «UpdateQuery».


Сохраните схему замещающей модели представления. 

После выполнения всех пунктов разработки рекомендуется очистить кэш браузера и обновить страницу. 

После обновления страницы в разделе «Контрагенты» отобразится кнопка для обновления записи. 

## Связанные темы

- [DataService](../integratsii/dataservice.md)
