---
title: "Фильтрация записей раздела по вхождению пользователя в роль"
description: "Пример фильтрации записей SelectQuery по источнику вхождения пользователя в роль (исключение унаследованных прав)."
keywords: [DataService, SelectQuery, роль, фильтрация по правам]
related_classes: [SelectQuery, Filters]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Примеры использования DataService"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/primery-ispolzovaniya-dataservice/otfiltrovat-zapisi-razdela-po-istochniku-vkhozhdeniya-polzovatelya-v-rol/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Примеры использования DataService***

[↑ К оглавлению](../../INDEX.md)

# Фильтрация записей раздела по вхождению пользователя в роль

> **Назначение:** фильтрация записей раздела по роли так, чтобы в выборке не было записей, права на которые унаследованы от родительской роли (SelectQuery DataService).

## Реализация фильтрации выборки по роли через стороннее приложение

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

В основной исходный файл добавьте строки подключения пространств имен и библиотек ядра приложения: 
      
      1. using.System.Text;
```csharp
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
/* Для портального пользователя selectQueryUri = baseUri + @"/DataService/ssp/json/SyncReply/SelectQuery"; */
private const string selectQueryUri = baseUri + @"/DataService/json/SyncReply/SelectQuery";
/* Логин для авторизации. */
private const string UserName = "Supervisor";
/* Пароль для авторизации. */
private const string UserPassword = "Supervisor";
```

    
    

## Аутентификация в BPMSoft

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
        14. 		/* Обработчик класса HttpClientHandler. */
        var handler = new HttpClientHandler();
        handler.CookieContainer = cookieContainer;
        18. 		client = new HttpClient(handler);
        20. 		/* Создаем объект с данными для аутентификации и сериализуем в JSON-вид. */
        var body = JsonConvert.SerializeObject(new
            {
                UserName,
                UserPassword
                });
        27. 		/* Заполняем тело запроса. */
        var content = new StringContent(body, Encoding.UTF8, "application/json");
        /* Отправка POST-запроса к сервису аутентификации. */
        var response = await client.PostAsync(authServiceUri, content);
        32. 		var uri = new Uri(authServiceUri);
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
var selectQuery = new SelectQuery() 
{ 
    /* Название корневой схемы. */ 
    RootSchemaName = "Account", 
    /* Коллекция добавляемых значений колонок. */ 
    Columns = new SelectQueryColumns() 
    { 
        /* Словарь колонок для выборки. */ 
        Items = new Dictionary<string, SelectQueryColumn>() 
        { 
            { 
                /* Добавляем Account.Name в выборку. */ 
                "Name", 
                new SelectQueryColumn() 
                { 
                    Expression = new ColumnExpression() 
                    { 
                        ExpressionType = EntitySchemaQueryExpressionType.SchemaColumn, 
                        ColumnPath = "Name" 
                        } 
                    } 
                } 
            } 
        } 
    }; 

/* Фильтр по источникам вхождения в роль. */
selectQuery.AdminUnitRoleSources = BPMSoft.Common.AdminUnitRoleSources.ExplicitEntry
| BPMSoft.Common.AdminUnitRoleSources.Delegated
| BPMSoft.Common.AdminUnitRoleSources.FuncRoleFromOrgRole
| BPMSoft.Common.AdminUnitRoleSources.UpHierarchy;

/* Сериализация экземпляра класса запроса на добавление в JSON-строку. */
var json = JsonConvert.SerializeObject(selectQuery);
```

    
    

Все значения перечисления «AdminUnitRoleSources» можно посмотреть в статье «[Класс SelectQuery](../opisanie-klassov-dataservice/klass-selectquery-c.md)». 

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

    
    

Результат выполнения программы — выборка по таблице «Account» с фильтрацией по роли пользователя. 

## Связанные темы

- [DataService](../integratsii/dataservice.md)
