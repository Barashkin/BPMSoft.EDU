---
title: "Разработка конфигурационного веб-сервиса с аутентификацией"
description: "Пошаговая настройка веб-сервиса с аутентификацией на основе cookies: пакет, схема исходного кода, атрибуты, компиляция."
keywords: [веб-сервис, BaseService, cookies, аутентификация, ServiceContract, WebInvoke]
related_classes: [BaseService]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Серверная разработка"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/veb-servisy-servernaya-razrabotka/razrabotat-polzovatelskiy-veb-servis-s-autentifikatsiey-na-osnove-cookies/?version=1.9"
---

*[База знаний](../../INDEX.md) \| [Серверная разработка](../servernaya-razrabotka.md) \| [Веб-сервисы](README.md)*

[↑ К оглавлению](../../INDEX.md)

# Разработка конфигурационного веб-сервиса с аутентификацией

> **Назначение:** создать конфигурационный веб-сервис, доступный после аутентификации пользователя (cookies); запросы к такому сервису выполняются в контексте текущего пользователя.

## Шаги

1. Открыть конфигуратор, выбрать или создать пакет.
2. «Добавить» → «Исходный код».
3. Создать класс: пространство имён `BPMSoft.Configuration`, имя класса — по коду схемы; атрибуты `AspNetCompatibilityRequirements`, `ServiceContract`.
4. Методы-конечные точки пометить атрибутами `OperationContract` и `WebInvoke` (Method, RequestFormat, ResponseFormat, BodyStyle).
5. Сохранить схему и выполнить компиляцию (публикация).

Для работы с обеими платформами .NET добавить `using BPMSoft.Web.Http.Abstractions`. Для сложных типов — классы с `DataContract` и `DataMember`.

## Связанные темы

- [Конфигурационные веб-сервисы](veb-servisy.md)
- [Разработка анонимного веб-сервиса](razrabotat-polzovatelskiy-veb-servis-s-anonimnoy-autentifikatsiey.md)
- [Вызов из клиентской схемы](vyzvat-polzovatelskiy-veb-servis-iz-front-end-chasti.md)
- [Шаг 6. Создание веб-сервиса](../razrabotka-prilozheniya/shag-6-sozdanie-veb-servisa.md)
