---
title: "Forms-аутентификация"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/autentifikatsiya-prilozheniy/forms-autentifikatsiya/"
indexed_for_agents: true
section: "Аутентификация приложений"
---
*[База знаний](../../INDEX.md)*

[↑ К оглавлению](../../INDEX.md)

# Forms-аутентификация

## Общие сведения

Forms-аутентификация — стандартный механизм авторизации внешних приложений в BPMSoft. Основан на HTTP-запросе к эндпоинту `AuthService.svc/Login` с передачей учётных данных (логин/пароль) в JSON-формате. При успешной аутентификации сервер возвращает cookie `.ASPXAUTH`, которая используется для идентификации сессии во всех последующих запросах.

Этот способ применим для:

- консольных и десктопных приложений на C#;
- серверных интеграций (backend-to-backend);
- автоматизированных скриптов (Postman, curl и т. д.).

## Механизм работы

```
[Клиент]                                    [BPMSoft]
   │                                            │
   │  POST /ServiceModel/AuthService.svc/Login  │
   │  { "UserName": "...", "UserPassword": "..."} │
   ├───────────────────────────────────────────→│
   │                                            │
   │  200 OK + Set-Cookie: .ASPXAUTH=...        │
   │  { "Code": 0, "Message": "" }             │
   │←───────────────────────────────────────────┤
   │                                            │
   │  GET /0/odata/Contact                      │
   │  Cookie: .ASPXAUTH=...; BPMCSRF=...        │
   │  Header: BPMCSRF: <значение из cookie>     │
   ├───────────────────────────────────────────→│
   │                                            │
```

### Эндпоинт

| Параметр | Значение |
|----------|----------|
| URL | `https://<host>/ServiceModel/AuthService.svc/Login` |
| Метод | `POST` |
| Content-Type | `application/json` |

### Тело запроса

```json
{
    "UserName": "<логин>",
    "UserPassword": "<пароль>"
}
```

### Ответ сервера

| Поле | Тип | Описание |
|------|-----|----------|
| `Code` | `int` | `0` — успех, `1` — ошибка аутентификации |
| `Message` | `string` | Описание ошибки (пустая строка при успехе) |
| `RedirectUrl` | `string?` | URL редиректа (обычно `null`) |
| `Exception` | `object?` | Объект исключения (обычно `null`) |

Пример успешного ответа:

```json
{"RedirectUrl":null,"PasswordChangeUrl":null,"Exception":null,"Code":0,"Message":""}
```

## Cookie и CSRF-защита

После успешной аутентификации сервер устанавливает cookie:

| Cookie | Назначение |
|--------|-----------|
| `.ASPXAUTH` | Идентификатор сессии. Обязателен для всех запросов к API. |
| `BPMCSRF` | Токен защиты от CSRF-атак. Должен дублироваться в HTTP-заголовке `BPMCSRF`. |

Для любого запроса к BPMSoft API (OData, DataService, WCF-сервисы) необходимо:

1. Передать cookie `.ASPXAUTH` и `BPMCSRF`.
2. Продублировать значение `BPMCSRF` в HTTP-заголовке с тем же именем.

Без заголовка `BPMCSRF` сервер вернёт HTTP 403.

## Пример реализации на C#

### Вспомогательный метод для HTTP-запросов

```csharp
private static HttpWebRequest CreateRequest(string url, string requestMethod, string requestData = null)
{
    HttpWebRequest request = (HttpWebRequest)WebRequest.Create(url);
    request.ContentType = "application/json";
    request.Method = requestMethod;
    request.KeepAlive = true;
    if (!string.IsNullOrEmpty(requestData))
    {
        using (var requestStream = request.GetRequestStream())
        using (var writer = new StreamWriter(requestStream))
        {
            writer.Write(requestData);
        }
    }
    return request;
}
```

### Аутентификация

```csharp
const string _userName = "<логин>";
const string _userPassword = "<пароль>";
const string _appUrl = "https://<host>/0/odata/Contact";
const string _authServiceUrl = "https://<host>/ServiceModel/AuthService.svc/Login";

private static CookieContainer _authCookie;

public static void TryLogin()
{
    var authData = @"{""UserName"":""" + _userName + @""",""UserPassword"":""" + _userPassword + @"""}";
    var request = CreateRequest(_authServiceUrl, "POST", authData);
    _authCookie = new CookieContainer();
    request.CookieContainer = _authCookie;

    using (var response = (HttpWebResponse)request.GetResponse())
    {
        if (response.StatusCode != HttpStatusCode.OK) return;

        using (var reader = new StreamReader(response.GetResponseStream()))
        {
            var responseMessage = reader.ReadToEnd();
            if (responseMessage.Contains("\"Code\":1"))
            {
                throw new UnauthorizedAccessException($"Unauthorized {_userName} for {_appUrl}");
            }
            string authCookieValue = response.Cookies[".ASPXAUTH"].Value;
            _authCookie.Add(new Uri(_appUrl), new Cookie(".ASPXAUTH", authCookieValue));
        }
    }
}
```

### Установка CSRF-токена

```csharp
private static void AddCsrfToken(HttpWebRequest request)
{
    var cookieCsrf = request.CookieContainer.GetCookies(new Uri(_appUrl))["BPMCSRF"];
    if (cookieCsrf != null)
    {
        request.Headers.Add("BPMCSRF", cookieCsrf.Value);
    }
}
```

## Различия .NET Framework и .NET 8

| Параметр | .NET Framework | .NET 8 |
|----------|---------------|--------|
| URL основного приложения | `https://<host>/0/` | `https://<host>/` |
| URL AuthService | `https://<host>/ServiceModel/AuthService.svc/Login` | `https://<host>/ServiceModel/AuthService.svc/Login` |
| URL REST API (WCF-сервисы) | `https://<host>/0/rest/{Service}/{Method}` | `https://<host>/rest/{Service}/{Method}` |

## Двухфакторная аутентификация

Начиная с BPMSoft 1.4, поддерживается двухфакторная аутентификация (2FA). Если для учётной записи включена 2FA, Forms-аутентификация через `AuthService.svc/Login` **вернёт ошибку**, поскольку 2FA предполагает интерактивное подтверждение в пользовательском интерфейсе.

Для программного доступа (интеграции, скрипты) необходимо отключить 2FA для соответствующей сервисной учётной записи — признак «Не использовать двухфакторную аутентификацию» в карточке пользователя.

Подробнее: [Двухфакторная аутентификация](../polzovateli-i-prava-dostupa/dvukhfaktornaya-autentifikatsiya.md).

## Типичные ошибки

| Симптом | Причина | Решение |
|---------|---------|---------|
| `Code: 1` в ответе | Неверный логин/пароль | Проверить учётные данные |
| HTTP 403 | Отсутствует заголовок BPMCSRF | Добавить `BPMCSRF` из cookie в заголовок |
| HTTP 401 | Истекла сессия | Повторить аутентификацию |
| Ошибка 2FA | У пользователя включена двухфакторная аутентификация | Отключить 2FA для сервисной учётной записи |

## Связанные разделы

- [Реализация аутентификации на C#](../autentifikatsiya/realizovat-autentifikatsiyu-na-c.md)
- [Аутентификация через Identity Provider](autentifikatsiya-prilozheniy-v-bpmsoft-cherez-identity-provaydery.md)
- [WCF-сервисы конфигурации](../../../../Base/docs/server/services.md) — структура сервисов и `UserConnection`
- [Оглавление документации](../../INDEX.md)
