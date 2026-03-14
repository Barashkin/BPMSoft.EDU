---
title: "Возможности интеграции"
description: "Обзор входящих и исходящих механизмов интеграции BPMSoft с внешними системами."
keywords: [интеграция, OData, DataService, WCF, вебхуки, ProcessEngineService]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Интеграции"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/integratsii/vozmozhnosti-integratsii/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Интеграции***

[↑ К оглавлению](../../INDEX.md)

# Возможности интеграции

> **Назначение:** набор API и механизмов для двустороннего обмена данными с внешними системами; выбор способа по направлению потока, формату и сложности реализации.

BPMSoft предоставляет набор API и механизмов для двустороннего обмена данными с внешними системами. Интеграционные сценарии делятся на два направления:

- **Входящие** — внешние системы обращаются к API BPMSoft (OData, DataService, пользовательские WCF-сервисы, вебхуки).
- **Исходящие** — BPMSoft инициирует запросы к внешним сервисам (low-code интеграция, программный вызов из C#-кода).

Выбор механизма определяется направлением потока данных, требованиями к формату (REST/SOAP), необходимостью real-time обработки и допустимой сложностью реализации.

## Входящая интеграция: внешние приложения → BPMSoft

Рисунок 1 — Возможные способы интеграции внешних приложений с системой 

![Рисунок 1 — Возможные способы интеграции внешних приложений с системой](../../media/upload/5eyyked3v0v98mn64w21xoo708dzbwo0.png)  

### ProcessEngineService.svc

Системный веб-сервис для запуска бизнес-процессов по HTTP-запросу из внешнего приложения.

**URL:** `/0/ServiceModel/ProcessEngineService.svc/{ProcessSchemaName}/Execute?{параметры}`

Подробнее: [Сервис запуска бизнес-процессов](../servis-zapuska-biznes-protsessov/servis-zapuska-biznes-protsessov.md). 

### Сервисы работы с данными (CRUD)

Для операций создания, чтения, обновления и удаления записей доступны два механизма:

#### Протокол OData

Стандартизированный протокол доступа к данным через HTTP. BPMSoft поддерживает OData версий 3 и 4. Для новых интеграций рекомендуется **OData 4** — он предоставляет более полную модель запросов и стандартный формат ответов.

| Характеристика | OData 3 | OData 4 |
|----------------|---------|---------|
| Формат ответа | Atom/JSON | JSON |
| `$expand` (вложенные сущности) | Ограниченная поддержка | Полная |
| `$count`, `$search` | Нет | Да |

Доступ к данным осуществляется стандартными HTTP-методами:
- **GET** — чтение записей
- **POST** — создание записей
- **PATCH** — обновление записей

Подробнее: [Сервис OData](../odata/odata.md). Спецификация: [odata.org](https://www.odata.org/getting-started/).

#### Сервис DataService

Проприетарный JSON-сервис BPMSoft для CRUD-операций. Все запросы отправляются методом POST; структура тела определяется контрактами данных классов `SelectQuery`, `InsertQuery`, `UpdateQuery`, `DeleteQuery`, `BatchQuery`. Поддерживает встроенные макросы и фильтры, а также пакетное выполнение.

DataService используется платформой для внутреннего обмена между клиентом и сервером. Для внешних интеграций предпочтителен OData 4, если нет необходимости в макросах или `BatchQuery`.

Подробнее: [Сервис DataService](./dataservice.md). 

### Пользовательские WCF-сервисы

BPMSoft позволяет создавать собственные REST-сервисы на базе WCF (`[ServiceContract]`) для задач, выходящих за рамки стандартных CRUD-операций. Сервис регистрируется в конфигурации и становится доступен по URL `/0/rest/{ServiceName}/{MethodName}` (POST, JSON).

```csharp
[ServiceContract]
[AspNetCompatibilityRequirements(RequirementsMode = AspNetCompatibilityRequirementsMode.Required)]
public class MyIntegrationService
{
    private UserConnection UserConnection =>
        (UserConnection)HttpContext.Current.Session["UserConnection"];

    [OperationContract]
    [WebInvoke(Method = "POST", UriTemplate = "ProcessData",
        BodyStyle = WebMessageBodyStyle.Wrapped,
        RequestFormat = WebMessageFormat.Json,
        ResponseFormat = WebMessageFormat.Json)]
    public ConfigurationServiceResponse ProcessData(string payload)
    {
        var response = new ConfigurationServiceResponse();
        // бизнес-логика
        return response;
    }
}
```

Настройка через UI: раздел «Веб-сервисы» в рабочем месте «Конструктор» → «Добавить веб-сервис». Подробнее: [пользовательские веб-сервисы на edu.bpmsoft.ru](https://edu.bpmsoft.ru/baza-znaniy/veb-servisy/?version=1.9). 

### Вебхуки

Low-code механизм входящей интеграции: внешняя система отправляет HTTP-запрос на URL вебхука, BPMSoft обрабатывает его и выполняет заданную логику (например, создание записи или запуск процесса). Не требует написания кода. 

Подробнее: [настройка интеграции вебхуков на edu.bpmsoft.ru](https://edu.bpmsoft.ru/baza-znaniy/veb-servisy/nastroyka-integratsii-vebkhukov/?version=1.9). 

### Аутентификация входящих запросов

Все запросы к API BPMSoft должны быть аутентифицированы. Поддерживаемые механизмы:

| Механизм | Описание |
|----------|----------|
| **Forms-аутентификация** | Предварительный POST на `/ServiceModel/AuthService.svc/Login`, дальнейшая работа через cookies. Подробнее: [Forms-аутентификация](../autentifikatsiya-prilozheniy/forms-autentifikatsiya.md). |
| **OIDC (Identity-провайдеры)** | OAuth 2.0 / OpenID Connect токен в заголовке `Authorization: Bearer`. Подробнее: [Аутентификация через Identity-провайдеры](../autentifikatsiya-prilozheniy/autentifikatsiya-prilozheniy-v-bpmsoft-cherez-identity-provaydery.md). |

Подробнее: [Аутентификация](../polzovateli-i-dostup/autentifikatsiya.md). 

## Исходящая интеграция: BPMSoft → внешние приложения

Рисунок 2 — Возможные способы интеграции системы с внешними приложениями 

![Рисунок 2 — Возможные способы интеграции системы с внешними приложениями](../../media/upload/unkyqbd7vtqwcvmem3d2nd5bzzhgx31k.png)

### Low-code интеграция с внешними веб-сервисами

Платформа предоставляет визуальные инструменты для вызова REST и SOAP сервисов без написания кода:

- **Раздел «Веб-сервисы»** (рабочее место «Конструктор») — настройка подключения к внешнему сервису: URL, методы, параметры, маппинг ответа. Подробнее: [начало работы с интеграцией веб-сервисов на edu.bpmsoft.ru](https://edu.bpmsoft.ru/baza-znaniy/veb-servisy/nachalo-raboty-s-integraciej-veb-servisov/?version=1.9).
- **Элемент бизнес-процесса «Вызвать веб-сервис»** — вызов настроенного сервиса из бизнес-процесса с передачей/получением параметров.

Аутентификация исходящих запросов: поддерживается **HTTP Basic Auth** (логин/пароль передаются в рамках вызова).

**Ограничения low-code подхода:**
- Неудобен при большом количестве свойств объекта обмена — каждое свойство требует отдельного параметра бизнес-процесса.
- Не поддерживает вызов внешнего сервиса из клиентского кода (JavaScript).

Для этих случаев используется **программный вызов** из серверного C#-кода:

```csharp
// Через HttpClient / RestSharp
var client = new RestClient("https://api.example.com");
var request = new RestRequest("/endpoint", Method.POST);
request.AddJsonBody(data);
var response = client.Execute(request);

// Через встроенный IWebServiceClient
var client = ClassFactory.Get<IWebServiceClient>();
var response = client.GetResponseJson(url, postData);
```

Подробнее: [веб-сервисы и интеграции No-code на edu.bpmsoft.ru](https://edu.bpmsoft.ru/baza-znaniy/veb-servisy/?version=1.9). 

### Готовые интеграционные решения

Рисунок 3 — Готовые интеграции BPMSoft с внешними приложениями 

![Рисунок 3 — Готовые интеграции BPMSoft с внешними приложениями](../../media/upload/uxpffensp9be0h2uq62pc1kmhjqjr4sk.png)  

BPMSoft включает готовые интеграции:

| Система / Протокол | Назначение |
|--------------------|-----------|
| **OneLogin** | SSO — единая точка входа |
| **[ADFS](../polzovateli-i-dostup/nastroyka-sso-cherez-adfs.md)** | SSO через Active Directory Federation Services |
| **JIT User Provisioning** | Автоматическое создание/обновление учётных записей при первом входе через SSO |
| **[LDAP](../autentifikatsiya-po-protokolu-ldap.md)** | Синхронизация пользователей и групп из каталога Active Directory |
| **[IMAP/SMTP](../integratsiya-s-pochtovym-serverom-po-protokolu-imap-smtp.md)** | Интеграция с почтовым сервером |
| **Asterisk, Infinity, UIS, WebRTC** | Интеграция с сервисами телефонии (CTI) |
| **[MS Exchange / Microsoft 365](../mekhanizm-sinkhronizatsii-sync-engine/sinkhronizatsiya-s-ms-exchange.md)** | Синхронизация почты, контактов, календаря |

## Связанные темы

- [Аутентификация](../autentifikatsiya.md) — механизмы входящей аутентификации.
- [DataService](./dataservice.md) — CRUD через JSON-сервис.
- [OData](../odata/odata.md) — стандартный протокол доступа к данным.
- [Сервис запуска бизнес-процессов](../servis-zapuska-biznes-protsessov/servis-zapuska-biznes-protsessov.md) — запуск процессов по HTTP.
- [Добавить почтовый провайдер IMAP/SMTP](../integratsiiBPMSoft/dobavit-pochtovyy-provayder-imap-smtp.md) — интеграция с почтой.
- [Интеграция с телефонией](../integratsiya-s-telefoniey.md) — коннекторы телефонии.
