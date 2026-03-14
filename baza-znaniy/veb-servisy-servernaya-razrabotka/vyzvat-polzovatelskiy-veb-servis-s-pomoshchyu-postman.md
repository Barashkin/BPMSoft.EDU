---
title: "Вызов конфигурационного веб-сервиса с помощью Postman"
description: "Тестирование пользовательского веб-сервиса в Postman: аутентификация (cookies / анонимный), URL, тело запроса."
keywords: [Postman, веб-сервис, тестирование, REST]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Серверная разработка"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/veb-servisy-servernaya-razrabotka/vyzvat-polzovatelskiy-veb-servis-s-pomoshchyu-postman/?version=1.9"
---

*[База знаний](../../INDEX.md) \| [Серверная разработка](../servernaya-razrabotka.md) \| [Веб-сервисы](README.md)*

[↑ К оглавлению](../../INDEX.md)

# Вызов конфигурационного веб-сервиса с помощью Postman

> **Назначение:** проверить работу конфигурационного веб-сервиса из Postman: отправить запрос, передать параметры, просмотреть ответ.

## Сервис с аутентификацией (cookies)

1. Выполнить вход в систему (например, запрос к AuthService.svc или логин через браузер и копирование cookies в Postman).
2. URL: `[Адрес системы]/0/rest/[Название веб-сервиса]/[Конечная точка]` (.NET 8 — без `/0`).
3. Метод POST, тело — JSON в формате, ожидаемом сервисом.

## Анонимный веб-сервис

Вызов без предварительной авторизации. URL: `[Адрес системы]/0/ServiceModel/[Название веб-сервиса]/[Конечная точка]` (.NET 8 — без `/0`). Метод и тело — по контракту сервиса.

## Связанные темы

- [Конфигурационные веб-сервисы](veb-servisy.md)
- [Postman — выполнение запроса с авторизацией](../instrumenty-testirovaniya-zaprosov/vypolnit-zapros-v-postman-s-avtorizatsiey-vruchnuyu.md)
- [Вызов из клиентской схемы](vyzvat-polzovatelskiy-veb-servis-iz-front-end-chasti.md)
