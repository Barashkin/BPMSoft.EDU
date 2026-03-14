---
title: "Реализация аутентификации на C#"
description: "Forms-аутентификация и аутентификация через Identity-провайдер из консольного приложения C#."
keywords: [аутентификация, AuthService, Forms, Identity, OIDC, C#]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Аутентификация"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/autentifikatsiya/realizovat-autentifikatsiyu-na-c/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Аутентификация***

[↑ К оглавлению](../../INDEX.md)

# Реализация аутентификации на C#

> **Назначение:** реализация аутентификации в BPMSoft из консольного приложения на C# (Forms или Identity-провайдер) для последующих запросов к API.

**Пример:** реализовать аутентификацию из консольного приложения на C#.

## Реализовать forms-аутентификацию

  1. Создайте консольное приложение C#. Подробнее: [Создание консольного приложения](https://learn.microsoft.com/ru-ru/dotnet/core/tutorials/with-visual-studio?pivots=dotnet-6-0).
  2. Подключите пространство имен System.IO для чтения данных и System.Net для формирования HTTP-запроса к BPMSoft.
  3. Добавьте методы для осуществления аутентификации в BPMSoft: 
     * CreateRequest — вспомогательный метод для генерации HTTP-запроса.


      
```csharp
/// <summary>
/// Создает HTTP-запрос.
/// </summary>
/// <param name="url">URL-адрес.</param>
/// <param name="requestMethod">Метод запроса.</param>
/// <param name="requestData">Тело запроса.</param>
/// <returns>Сгенерированный HTTP-запрос.</returns>
private static HttpWebRequest CreateRequest(string url, string requestMethod, string requestData = null)
{
    HttpWebRequest request = (HttpWebRequest)WebRequest.Create(url);
    request.ContentType = "application/json";
    request.Method = requestMethod;
    request.KeepAlive = true;
    
    if (!string.IsNullOrEmpty(requestData))
    {
        using (var requestStream = request.GetRequestStream())
        {
            using (var writer = new StreamWriter(requestStream))
            {
                writer.Write(requestData);
                }
            }
        }
    return request;
    }
```

    
    

     * TryLogin — метод для аутентификации пользователя в BPMSoft. Для аутентификации используется метод Login сервиса AuthService.svc. В теле запроса к сервису AuthService.svc в формате JSON необходимо передать логин и пароль пользователя с помощью параметров «UserName» и «UserPassword». Также в методе продемонстрировано добавление аутентификационных cookie для дальнейшего использования в системе. В качестве примера URL-адреса, для которого добавлены аутентификационные cookie, используется запрос к Odata для получения всех записей раздела «Контакты». См. [Веб-сервис EntityDataService.svc (OData 3)](../odata/veb-servis-entitydataservice-svc-odata-3.md).


_**_Примечание._** Если BPMSoft развернут на .NET Framework, то для доступа к основному приложению используется шаблон URL-адреса localhost/0/. Для BPMSoft на .NET 8 — localhost/._

Начиная с версии BPMSoft 1.4 добавлена возможность двухфакторной аутентификации пользователя. Если для пользователя, от имени которого производится аутентификация, включена двухфакторная аутентификация, то запрос вернет ошибку. Двухфакторная аутентификация подразумевает работу только в пользовательском интерфейсе, поэтому для корректного выполнения запроса необходимо отключить данную функциональность у пользователя с помощью признака «Не использовать двухфакторную аутентификацию». См. [Двухфакторная аутентификация](../polzovateli-i-prava-dostupa/dvukhfaktornaya-autentifikatsiya.md). 
      
```csharp
/// <summary>
/// Логин пользователя.
/// </summary>
const string _userName = "<Логин пользователя>";

/// <summary>
/// Пароль пользователя.
/// </summary>
const string _userPassword = "<Пароль пользователя>";

/// <summary>
/// URL-адрес приложения для дальнейшего запроса.
/// </summary>
const string _appUrl = "https://<адрес приложения>/0/odata/Contact";

/// <summary>
/// URL-адрес сервиса аутентификации приложения.
/// </summary>
const string _authServiceUrl = "https://<адрес приложения>/ServiceModel/AuthService.svc/Login";

/// <summary>
/// Коллекция сookie.
/// </summary>
private static CookieContainer _authCookie;

/// <summary>
/// Аутентификация пользователя в BPMSoft.
/// </summary>
/// <exception cref="UnauthorizedAccessException">Ошибка аутентификации, например, некорректный логин или пароль.</exception>
public static void TryLogin()
{
    // Данные аутентификации в формате JSON.
    var authData = @"{
        ""UserName"":""" + _userName + @""",
        ""UserPassword"":""" + _userPassword + @"""
        }";
    
    var request = CreateRequest(_authServiceUrl, "POST", authData);
    _authCookie = new CookieContainer();
    request.CookieContainer = _authCookie;
    using (var response = (HttpWebResponse)request.GetResponse())
    {
        if (response.StatusCode == HttpStatusCode.OK)
        {
            using (var reader = new StreamReader(response.GetResponseStream()))
            {
                var responseMessage = reader.ReadToEnd();
                // В случае неудачной аутентификации генерирует ошибку.
                if (responseMessage.Contains("\"Code\":1"))
                {
                    throw new UnauthorizedAccessException($"Unauthorized {_userName} for {_appUrl}");
                    }
                
                Console.WriteLine(responseMessage);
                // При успешной аутентификации сохраняем аутентификационные куки для дальнейшего использования в запросах к системе.
                string authName = ".ASPXAUTH";
                string authCookeValue = response.Cookies[authName].Value;
                _authCookie.Add(new Uri(_appUrl), new Cookie(".ASPXAUTH", authCookeValue));
                }
            }
        }
    }
```

    
    

     * AddCsrfToken — метод для установки заголовка «BPMCSRF», который отвечает за защиту от CSRF-атак.


      
```csharp
/// <summary>
/// Метод реализует защиту от CSRF-атак: копирует cookie, содержащий CSRF-токен, и помещает его в заголовок следующего запроса.
/// </summary>
/// <param name="request">Http запрос.</param>
private static void AddCsrfToken(HttpWebRequest request)
{
    var cookieCsrf = request.CookieContainer.GetCookies(new Uri(_appUrl))["BPMCSRF"];
    
    if (cookieCsrf != null)
    {
        request.Headers.Add("BPMCSRF", cookieCsrf.Value);
        }
    }
```

    
    

### Результат примера

В случае успешного вызова будет выведен следующий текст: 
      
```json
{"RedirectUrl":null,"PasswordChangeUrl":null,"Exception":null,"Code":0,"Message":""}
```

    
    

_**_Примечание._** При некорректной аутентификации пользователя, например, при неправильном логине или пароле, в теле запроса будет возвращен параметр «Code» со значением 1._

## Реализовать аутентификацию через Identity-провайдер

Перед использованием аутентификации через сторонние Identity-провайдеры необходимо выполнить предварительную настройку системы. См. [Аутентификация приложений в BPMSoft через Identity-провайдеры](../autentifikatsiya-prilozheniy/autentifikatsiya-prilozheniy-v-bpmsoft-cherez-identity-provaydery.md). 

  1. Создайте консольное приложение C#. Подробнее: [Создание консольного приложения](https://learn.microsoft.com/ru-ru/dotnet/core/tutorials/with-visual-studio?pivots=dotnet-6-0).
  2. Подключите пространство имен System.IO для чтения данных и System.Net для формирования HTTP-запроса к BPMSoft.
  3. Добавьте методы для осуществления аутентификации через Identity-провайдер: 
     * GetAccessToken — вспомогательный метод для получения токена доступа.


      
      1. // Тип предоставления (grant_type), используемый для аутентификации через пароль
        2. // В данном случае установлен на "password" для получения токена с использованием имени пользователя и пароля
```csharp
private const string GrantType = "password";
// Идентификатор клиента (client_id), зарегистрированного в Identity-провайдере
// Определяет приложение, для которого запрашивается токен
private const string ClientId = "идентификатор клиента";
// Секрет клиента (client_secret), используемый для аутентификации приложения
// Требуется для проверки подлинности клиента вместе с client_id
private const string ClientSecret = "секрет клиента";
// URL перенаправления (redirect_uri), по которому должно быть отправлено успешное завершение аутентификации
// Указывается в настройках клиента в Identity-провайдере
private const string RedirectUri = "https://[адрес приложения]/ServiceModel/AuthService.svc/OpenIdCallback";
// Имя пользователя (username), используемое для аутентификации
// Указывает имя пользователя, от имени которого запрашивается токен
private const string UserName = "логин пользователя";
// Пароль пользователя (password), используемый для аутентификации
// Секретные данные, обеспечивающие доступ к учетной записи пользователя
private const string UserPassword = "пароль пользователя";
// URL-адрес для получения токена (TokenUrl)
// Это конечная точка API Identity-провайдера, куда отправляется запрос на получение токена
private const string TokenUrl = "https://[адрес приложения]/realms/master/protocol/openid-connect/token";
/// <summary>
/// Асинхронный метод для получения access token.
/// </summary>
/// <returns>Access token в виде строки.</returns>
public async Task<string> GetAccessToken()
{
    // Создаем HttpClient для выполнения HTTP-запроса
    var client = new HttpClient();
    // Формируем тело запроса с параметрами в формате application/x-www-form-urlencoded
    var content = new FormUrlEncodedContent(new[]
        {
            new KeyValuePair<string, string>("grant_type", GrantType),
            new KeyValuePair<string, string>("client_id", ClientId),
            new KeyValuePair<string, string>("client_secret", ClientSecret),
            new KeyValuePair<string, string>("redirect_uri", RedirectUri),
            new KeyValuePair<string, string>("username", UserName),
            new KeyValuePair<string, string>("password", UserPassword)
            });
    try
    {
        // Выполняем POST-запрос для получения токена
        var response = await client.PostAsync(TokenUrl, content);
        // Проверяем, что статус ответа успешен
        response.EnsureSuccessStatusCode();
        // Считываем тело ответа как строку JSON
        var responseBody = await response.Content.ReadAsStringAsync();
        // Десериализуем JSON-ответ в объект TokenResponse
        var tokenResponse = JsonConvert.DeserializeObject<TokenResponse>(responseBody);
        // Возвращаем access token, если он успешно получен
        return tokenResponse?.AccessToken!;
        }
    catch (Exception ex)
    {
        // В случае ошибки выбрасываем исключение UnauthorizedAccessException с деталями ошибки
        throw new UnauthorizedAccessException("Ошибка получения токена.", ex);
        }
    }
/// <summary>
/// Класс для десериализации ответа с access token.
/// </summary>
public class TokenResponse
{
    [JsonProperty("access_token")]
    public string AccessToken { get; set; }
    }
```

    
    

  * SendRequestAsync – метод генерации HTTP-запроса:


      
      1. //// Название заголовка для передачи токена авторизации
        2. // Обычно используется "Authorization", но это можно изменить при необходимости private const string TokenName = "Authorization"; 
```csharp
/// <summary> 
/// Асинхронный метод для отправки HTTP-запроса с токеном авторизации. 
/// </summary> 
/// <param name="url">URL-адрес конечной точки API, куда будет отправлен запрос.</param> 
/// <param name="requestMethod">HTTP-метод запроса (например, "GET", "POST").</param> 
/// <param name="content">Тело запроса (опционально), может быть null.</param> 
/// <returns>Ответ от сервера в виде объекта HttpResponseMessage.</returns> 
protected async Task<HttpResponseMessage> SendRequestAsync(string url, string requestMethod, HttpContent? content = null) 
{ 
    // Получаем access token и формируем значение заголовка Authorization 
    var tokenValue = $"Bearer {await GetAccessToken()}"; 
    
    // Создаем HttpRequestMessage с указанным URL и HTTP-методом 
    var request = new HttpRequestMessage(new HttpMethod(requestMethod), url); 
    // Добавляем заголовок авторизации с токеном     request.Headers.Add(TokenName, tokenValue); 
    // Если указано содержимое запроса, добавляем его в тело запроса 
    if (content != null) 
    { 
        request.Content = content; 
        } 
    // Создаем экземпляр HttpClient для отправки запроса 
    using var httpClient = new HttpClient(); 
    // Отправляем запрос и получаем ответ 
    var response = await httpClient.SendAsync(request); 
    // Убеждаемся, что ответ успешен 
    response.EnsureSuccessStatusCode(); 
    // Возвращаем ответ от сервера 
    return response; 
    }

```

    
    

Метод SendRequestAsync можно использовать для отправки запросов к различным сервисам, таким как OData, DataService, а также к конфигурационным веб-сервисам. Благодаря поддержке различных HTTP-методов и возможности добавления тела запроса, метод является универсальным инструментом для взаимодействия с любыми веб-службами, требующими авторизацию по токену. 

## Связанные темы

- [Аутентификация](../polzovateli-i-dostup/autentifikatsiya.md) — обзор механизмов аутентификации.
