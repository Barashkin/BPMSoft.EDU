---
title: "Фильтрация записей раздела с использованием макроса"
description: "Пример фильтрации записей SelectQuery DataService по дате создания с макросом (например, за последние 2 часа)."
keywords: [DataService, SelectQuery, макрос, фильтрация]
related_classes: [SelectQuery, Filters]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Примеры использования DataService"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/primery-ispolzovaniya-dataservice/otfiltrovat-zapisi-razdela-s-ispolzovaniem-makrosa/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Примеры использования DataService***

[↑ К оглавлению](../../INDEX.md)

# Фильтрация записей раздела с использованием макроса

> **Назначение:** фильтрация записей раздела через SelectQuery с использованием макроса (например, дата создания за последние 2 часа).

## Реализация фильтрации выборки с использованием макроса через стороннее приложение

### Создать консольное приложение

  1. Запустите Microsoft Visual Studio версии 2019 и выше. Выберите шаблон «Консольное приложение» на языке C#.
  2. Задайте имя проекта.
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
    Items = new Dictionary<string, Filter>
    {
        /* Фильтрация по году рождения. */
        {
            /* Ключ. */
            "FilterToday",
            /* Значение. */
            new Filter
            {
                /* Тип фильтра — фильтр сравнения. */
                FilterType = BPMSoft.Nui.ServiceModel.DataContract.FilterType.CompareFilter,
                /* Тип сравнения — равенство. */
                ComparisonType = FilterComparisonType.Equal,
                /* Выражение, подлежащее проверке. */
                LeftExpression = new BaseExpression()
                {
                    /* Тип выражения — колонка схемы. */
                    ExpressionType = EntitySchemaQueryExpressionType.SchemaColumn,
                    /* Путь к схеме. */
                    ColumnPath = "CreatedOn"
                    },
                /* Выражение, с которым сравнивается проверяемое значение. */
                RightExpression = new BaseExpression
                {
                    /* Тип выражения — функция. */
                    ExpressionType = EntitySchemaQueryExpressionType.Function,
                    /* Тип функции — макрос. */
                    FunctionType = FunctionType.Macros,
                    /* Тип макроса — год. */
                    MacrosType = EntitySchemaQueryMacrosType.PreviousNHours,
                    /* Аргумент функции. */
                    FunctionArgument = new BaseExpression
                    {
                        /* Тип выражения, определяющего аргумент — параметр. */
                        ExpressionType = EntitySchemaQueryExpressionType.Parameter,
                        /* Инициализация параметра. */
                        Parameter = new Parameter
                        {
                            /* Тип параметра — целое число. */
                            DataValueType = DataValueType.Integer,
                            /* Значение параметра. */
                            Value = "2"
                            }
                        }
                    }
                }
            }
        }
    };
82. /* Заполнить фильтры в объекте запроса. */
selectQuery.Filters = selectFilters;
85. /* Сериализация экземпляра класса запроса на добавление в JSON-строку. */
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

    
    

Результат выполнения программы — выборка по таблице «Account» c фильтрацией по времени создания. 

## Связанные темы

- [DataService](../integratsii/dataservice.md)
