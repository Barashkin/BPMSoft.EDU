---
title: "Аутентификация приложений в BPMSoft через Identity Provider"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/autentifikatsiya-prilozheniy/autentifikatsiya-prilozheniy-v-bpmsoft-cherez-identity-provaydery/"
indexed_for_agents: true
section: "Аутентификация приложений"
---
*[База знаний](../../INDEX.md)*

[↑ К оглавлению](../../INDEX.md)

# Аутентификация приложений в BPMSoft через Identity Provider

## Общие сведения

BPMSoft поддерживает аутентификацию внешних приложений через сторонние Identity Provider (IdP) по протоколу OAuth 2.0 / OpenID Connect. В отличие от [Forms-аутентификации](forms-autentifikatsiya.md), при работе через IdP клиент получает JWT access token, который передаётся в заголовке `Authorization: Bearer <token>` при каждом запросе к API.

Этот подход предпочтителен для:

- микросервисных интеграций, где Forms-аутентификация со stateful-сессиями неэффективна;
- приложений с единой точкой входа (SSO);
- сценариев, где управление учётными данными централизовано в IdP (Keycloak, ADFS, Azure AD и др.).

## Механизм работы

```
[Клиент]                        [Identity Provider]            [BPMSoft]
   │                                     │                        │
   │  POST /token                        │                        │
   │  grant_type=password                │                        │
   │  client_id=...                      │                        │
   │  client_secret=...                  │                        │
   │  username=...                       │                        │
   │  password=...                       │                        │
   ├────────────────────────────────────→│                        │
   │                                     │                        │
   │  200 OK                             │                        │
   │  { "access_token": "eyJ..." }       │                        │
   │←────────────────────────────────────┤                        │
   │                                                              │
   │  GET /0/odata/Contact                                        │
   │  Authorization: Bearer eyJ...                                │
   ├─────────────────────────────────────────────────────────────→│
   │                                                              │
   │  200 OK + JSON data                                          │
   │←─────────────────────────────────────────────────────────────┤
```

## Предварительная настройка

Перед использованием OAuth-аутентификации необходимо зарегистрировать клиентское приложение в Identity Provider и настроить BPMSoft:

1. **Зарегистрировать клиента в IdP** — получить `client_id` и `client_secret`.
2. **Указать `redirect_uri`** — callback URL BPMSoft:
   ```
   https://<host>/ServiceModel/AuthService.svc/OpenIdCallback
   ```
3. **Настроить IdP в BPMSoft** — указать URL эндпоинтов IdP в системных настройках.
4. **Создать учётную запись** в IdP, соответствующую пользователю BPMSoft.

## Получение access token

### Эндпоинт IdP

| Параметр | Значение |
|----------|----------|
| URL | `https://<idp-host>/realms/<realm>/protocol/openid-connect/token` |
| Метод | `POST` |
| Content-Type | `application/x-www-form-urlencoded` |

### Параметры запроса

| Параметр | Описание |
|----------|----------|
| `grant_type` | Тип гранта. Для аутентификации по логину/паролю — `password` |
| `client_id` | Идентификатор клиента, зарегистрированного в IdP |
| `client_secret` | Секрет клиента |
| `redirect_uri` | `https://<host>/ServiceModel/AuthService.svc/OpenIdCallback` |
| `username` | Логин пользователя |
| `password` | Пароль пользователя |

### Пример ответа

```json
{
    "access_token": "eyJhbGciOiJSUzI1NiIs...",
    "expires_in": 300,
    "refresh_expires_in": 1800,
    "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    "token_type": "Bearer",
    "scope": "openid profile email"
}
```

## Вызов API BPMSoft с токеном

Полученный `access_token` передаётся в заголовке `Authorization` при каждом запросе к BPMSoft API:

```
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

Этот заголовок работает для всех точек доступа:

- OData: `/0/odata/<EntityName>`
- DataService: `/0/DataService/json/SyncReply/<QueryType>`
- WCF-сервисы: `/0/rest/<ServiceName>/<MethodName>`

При OAuth-аутентификации **CSRF-токен не требуется** — защита от CSRF актуальна только для cookie-based сессий.

## Пример реализации на C#

### Получение токена

```csharp
private const string GrantType = "password";
private const string ClientId = "<идентификатор клиента>";
private const string ClientSecret = "<секрет клиента>";
private const string RedirectUri = "https://<host>/ServiceModel/AuthService.svc/OpenIdCallback";
private const string UserName = "<логин>";
private const string UserPassword = "<пароль>";
private const string TokenUrl = "https://<idp-host>/realms/master/protocol/openid-connect/token";

public async Task<string> GetAccessToken()
{
    var client = new HttpClient();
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
        var response = await client.PostAsync(TokenUrl, content);
        response.EnsureSuccessStatusCode();
        var responseBody = await response.Content.ReadAsStringAsync();
        var tokenResponse = JsonConvert.DeserializeObject<TokenResponse>(responseBody);
        return tokenResponse?.AccessToken!;
    }
    catch (Exception ex)
    {
        throw new UnauthorizedAccessException("Ошибка получения токена.", ex);
    }
}

public class TokenResponse
{
    [JsonProperty("access_token")]
    public string AccessToken { get; set; }
}
```

### Отправка запроса к BPMSoft

```csharp
private const string TokenName = "Authorization";

protected async Task<HttpResponseMessage> SendRequestAsync(
    string url, string requestMethod, HttpContent? content = null)
{
    var tokenValue = $"Bearer {await GetAccessToken()}";
    var request = new HttpRequestMessage(new HttpMethod(requestMethod), url);
    request.Headers.Add(TokenName, tokenValue);
    if (content != null)
    {
        request.Content = content;
    }
    using var httpClient = new HttpClient();
    var response = await httpClient.SendAsync(request);
    response.EnsureSuccessStatusCode();
    return response;
}
```

Метод `SendRequestAsync` универсален для обращения к любым API BPMSoft — OData, DataService, конфигурационные WCF-сервисы.

## Сравнение с Forms-аутентификацией

| Критерий | Forms-аутентификация | Identity Provider (OAuth 2.0) |
|----------|---------------------|------------------------------|
| Механизм | Cookie `.ASPXAUTH` | JWT Bearer token |
| Состояние | Stateful (серверная сессия) | Stateless |
| CSRF-защита | Требуется заголовок `BPMCSRF` | Не требуется |
| Время жизни | До таймаута сессии | `expires_in` токена (обычно 5 мин) |
| Обновление | Повторный Login | `refresh_token` |
| SSO | Нет | Да, через IdP |
| Двухфакторная аут. | Блокирует программный доступ | Зависит от настройки IdP |

## Работа с refresh token

Access token имеет короткое время жизни (по умолчанию 300 секунд в Keycloak). Для длительных интеграций используйте `refresh_token`:

```csharp
public async Task<string> RefreshAccessToken(string refreshToken)
{
    var client = new HttpClient();
    var content = new FormUrlEncodedContent(new[]
    {
        new KeyValuePair<string, string>("grant_type", "refresh_token"),
        new KeyValuePair<string, string>("client_id", ClientId),
        new KeyValuePair<string, string>("client_secret", ClientSecret),
        new KeyValuePair<string, string>("refresh_token", refreshToken)
    });
    var response = await client.PostAsync(TokenUrl, content);
    response.EnsureSuccessStatusCode();
    var body = await response.Content.ReadAsStringAsync();
    var tokenResponse = JsonConvert.DeserializeObject<TokenResponse>(body);
    return tokenResponse?.AccessToken!;
}
```

## Типичные ошибки

| Симптом | Причина | Решение |
|---------|---------|---------|
| `401 Unauthorized` при запросе к BPMSoft | Невалидный или истёкший токен | Проверить `expires_in`, обновить через `refresh_token` |
| `invalid_client` от IdP | Неверные `client_id` / `client_secret` | Проверить реквизиты клиента в IdP |
| `invalid_grant` от IdP | Неверный логин/пароль или `redirect_uri` | Проверить учётные данные и URI |
| `403 Forbidden` | Пользователь существует в IdP, но не в BPMSoft | Создать соответствующую учётную запись в BPMSoft |

## Связанные разделы

- [Forms-аутентификация](forms-autentifikatsiya.md) — альтернативный способ аутентификации
- [Реализация аутентификации на C#](../autentifikatsiya/realizovat-autentifikatsiyu-na-c.md) — пошаговые примеры обоих подходов
- [WCF-сервисы конфигурации](../../../../Base/docs/server/services.md) — вызов серверных сервисов
- [Архитектура платформы](../../../../Base/docs/architecture/platform-overview.md) — взаимодействие клиент-сервер
- [Оглавление документации](../../INDEX.md)
