---
title: "Конфигурационные веб-сервисы"
description: "Веб-сервисы пользователя и системы: виды, аутентификация (cookies, анонимная), разработка для .NET Framework и .NET 8, вызов с клиента и из браузера."
keywords: [веб-сервис, BaseService, WCF, ASP.NET, ServiceContract, WebInvoke, SystemUserConnection]
related_classes: [BaseService]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Серверная разработка"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/veb-servisy-servernaya-razrabotka/veb-servisy/?version=1.9"
---

*[База знаний](../../INDEX.md) \| [Серверная разработка](../servernaya-razrabotka.md) \| [Веб-сервисы](README.md)*

[↑ К оглавлению](../../INDEX.md)

# Конфигурационные веб-сервисы

> **Назначение:** веб-сервис — модуль с отдельным URL для обмена данными между приложениями; конфигурационные веб-сервисы пользователя реализуют специфичную бизнес-логику и поддерживают аутентификацию через cookies или анонимный доступ.

Веб-сервис на основе пользовательской бизнес-логики принимает запросы, обрабатывает их и возвращает данные; эти данные можно использовать для операций над записями и в бизнес-процессах.

## Виды веб-сервисов

| Название | Назначение |
|----------|------------|
| Веб-сервисы пользователя | Специфичные задачи интеграции (конфигурационные классы) |
| Веб-сервисы системы | Базовые системные сервисы |
| REST | Low-code интеграции |
| SOAP | Low-code интеграции |

Для веб-сервисов пользователя доступны режимы аутентификации: **посредством cookies** и **анонимная**. Реализация базируется на ASP.NET (.NET 8) или WCF (.NET Framework).

## Разработка веб-сервиса пользователя

### Аутентификация посредством cookies

Шаги:

1. В конфигураторе выбрать (или создать) пакет.
2. Кнопка «Добавить» → «Исходный код».
3. Создать класс веб-сервиса:
   - пространство имён «BPMSoft.Configuration»;
   - для кроссплатформенности добавить `BPMSoft.Web.Http.Abstractions`;
   - имя класса совпадает с кодом схемы;
   - атрибуты класса: `AspNetCompatibilityRequirements`, `ServiceContract`.
4. Сохранить схему и выполнить компиляцию (публикация).

Конечные точки — методы класса с атрибутами `WebInvoke` и `OperationContract`. Для комплексных данных — классы с `DataContract` и полями `DataMember`.

### Анонимный веб-сервис

Вместо `UserConnection` используется `SystemUserConnection`. В методах сервиса перед работой с Entity вызывать идентификацию пользователя: `SessionHelper.SpecifyWebOperationIdentity(HttpContextAccessor.GetInstance(), SystemUserConnection.CurrentUser)`.

Для .NET Framework: создать .svc в `..\BPMSoft.WebApp\ServiceModel`, зарегистрировать сервис в `ServiceModel\http\services.config` (или https), в `Web.config` добавить `<location path="ServiceModel/[ИмяСервиса].svc">` с `<allow users="*" />` и запись в `AllowedLocations`. Перезапустить IIS.

Для .NET 8: в `appsettings.json` добавить маршрут в блок `AnonymousRoutes` для данного сервиса.

### Использование CancellationToken

`CancellationToken` позволяет отменять длительные операции при отмене запроса клиентом. Токен можно получить из `HttpContextAccessor.GetInstance().Response.ClientDisconnectedToken` и проверять `IsCancellationRequested` в цикле или асинхронной операции.

## Вызов веб-сервиса

- **Из клиентской части:** в схему добавить зависимый модуль «ServiceHelper», вызвать `ServiceHelper.callService({ serviceName, methodName, callback, data, scope })`. Поддерживаются только POST-запросы.
- **Из браузера (cookies):** сначала вызов AuthService.svc, затем `[Адрес]/0/rest/[ИмяСервиса]/[КонечнаяТочка]` (.NET 8 — без `/0`).
- **Анонимный:** `[Адрес]/0/ServiceModel/[ИмяСервиса]/[КонечнаяТочка]` (.NET 8 — без `/0`).

## Адаптация для .NET 8

Класс наследуется от `BaseService`; для доступа к контексту использовать `HttpContextAccessor.GetInstance()`, `UserConnection`, `AppConnection.SdkHelpUrl`. При отказе от наследования от BaseService — использовать `BPMSoft.Web.Http.Abstractions` вместо `System.Web`.

## Связанные темы

- [Вызов пользовательского веб-сервиса с помощью Postman](vyzvat-polzovatelskiy-veb-servis-s-pomoshchyu-postman.md)
- [Вызов пользовательского веб-сервиса из front-end](vyzvat-polzovatelskiy-veb-servis-iz-front-end-chasti.md)
- [Разработка веб-сервиса с аутентификацией](razrabotat-polzovatelskiy-veb-servis-s-autentifikatsiey-na-osnove-cookies.md)
- [Разработка анонимного веб-сервиса](razrabotat-polzovatelskiy-veb-servis-s-anonimnoy-autentifikatsiey.md)
- [Back-end (C#)](../servernaya-razrabotka/back-end-c-.md)
- [Шаг 6. Создание веб-сервиса](../razrabotka-prilozheniya/shag-6-sozdanie-veb-servisa.md)
