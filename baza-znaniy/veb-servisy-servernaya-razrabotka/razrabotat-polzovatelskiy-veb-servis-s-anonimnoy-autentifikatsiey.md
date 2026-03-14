---
title: "Разработка анонимного веб-сервиса"
description: "Веб-сервис без входа пользователя: SystemUserConnection, регистрация в ServiceModel и Web.config / appsettings.json."
keywords: [веб-сервис, анонимная аутентификация, SystemUserConnection, SessionHelper.SpecifyWebOperationIdentity]
related_classes: [BaseService]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Серверная разработка"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/veb-servisy-servernaya-razrabotka/razrabotat-polzovatelskiy-veb-servis-s-anonimnoy-autentifikatsiey/?version=1.9"
---

*[База знаний](../../INDEX.md) \| [Серверная разработка](../servernaya-razrabotka.md) \| [Веб-сервисы](README.md)*

[↑ К оглавлению](../../INDEX.md)

# Разработка анонимного веб-сервиса

> **Назначение:** веб-сервис, доступный без авторизации; используется системный контекст (SystemUserConnection) и при необходимости явная идентификация для операций с Entity.

## Отличие от сервиса с cookies

Вместо `UserConnection` в сервисе используется `SystemUserConnection` (получить из `AppConnection.SystemUserConnection`). В каждом методе, где выполняются операции с Entity, перед логикой вызвать:

`BPMSoft.Web.Common.SessionHelper.SpecifyWebOperationIdentity(HttpContextAccessor.GetInstance(), SystemUserConnection.CurrentUser);`

## Регистрация

- **.NET Framework:** создать .svc в `BPMSoft.WebApp\ServiceModel`, добавить запись в `ServiceModel\http\services.config` (или https), в `Web.config` — `<location path="ServiceModel/[ИмяСервиса].svc">` с `<allow users="*" />` и значение в `AllowedLocations`. Перезапуск IIS.
- **.NET 8:** в `appsettings.json` указать маршрут сервиса в блоке `AnonymousRoutes`.

## Связанные темы

- [Конфигурационные веб-сервисы](veb-servisy.md)
- [Разработка веб-сервиса с аутентификацией](razrabotat-polzovatelskiy-veb-servis-s-autentifikatsiey-na-osnove-cookies.md)
- [Вызов с помощью Postman](vyzvat-polzovatelskiy-veb-servis-s-pomoshchyu-postman.md)
