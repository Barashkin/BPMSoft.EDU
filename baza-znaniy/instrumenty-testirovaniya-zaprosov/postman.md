---
title: "Postman"
description: "Платформа для тестирования API BPMSoft: авторизация, CSRF-токен, OData."
keywords: [Postman, API, OData, авторизация, CSRF, коллекции]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Инструменты тестирования запросов"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/instrumenty-testirovaniya-zaprosov/postman/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Инструменты тестирования запросов***

[↑ К оглавлению](../../INDEX.md)

# Postman

> **Назначение:** обзор использования Postman для проверки обмена данными с сервером BPMSoft через API (OData, авторизация, коллекции).

Postman — платформа для тестирования API; позволяет проверить обмен данными клиента с сервером через API. 

Особенно хорошо Postman подходит для работы с системой по протоколу [OData 4](../odata/veb-servis-odata-odata-4.md) и [OData 3](../odata/veb-servis-entitydataservice-svc-odata-3.md). 

Чтобы отправить запрос к API BPMSoft в Postman: создать авторизационный запрос, выполнить его, сохранить CSRF-токен из cookie, создать запрос к веб-сервису или OData, указать параметры и заголовок с токеном, выполнить запрос.


Чтобы автоматизировать тестирование API, вы можете использовать коллекции запросов. 

Коллекция — это набор сгруппированных запросов, которые можно выполнять последовательно. Коллекции упрощают и ускоряют процесс тестирования API. 

*Коллекция запросов к BPMSoft должна содержать POST-запрос к сервису аутентификации «AuthService.svc». См. [Аутентификация](../polzovateli-i-dostup/autentifikatsiya.md).*

Чтобы создать и запустить коллекцию запросов в Postman, необходимо: 

  * Создать коллекцию запросов;
  * Установить переменные для коллекции запросов;
  * Добавить в коллекцию авторизационный запрос;
  * Настроить запись CSRF-токена в переменную;
  * Добавить в коллекцию запрос к BPMSoft;
  * Выполнить коллекцию запросов.


Подробнее: [обзор Postman](https://learning.postman.com/docs/introduction/overview/), [импорт коллекций](https://learning.postman.com/docs/getting-started/importing-and-exporting/importing-data/).

## Другие инструменты тестирования API

Для работы с запросами к REST API BPMSoft могут быть использованы другие инструменты, способные отправлять RESTful HTTP запросы, например: [SoapUI](http://www.soapui.org/downloads/soapui/), [Katalon Studio](http://katalon.com/katalon-studio), [Fiddler Everywhere](http://www.telerik.com/download/fiddler) и другие. 

## Связанные темы

- [OData 3](../odata/veb-servis-entitydataservice-svc-odata-3.md)
- [OData 4](../odata/veb-servis-odata-odata-4.md)
- [Аутентификация](../polzovateli-i-dostup/autentifikatsiya.md)
- [Выполнить запрос в Postman с авторизацией вручную](vypolnit-zapros-v-postman-s-avtorizatsiey-vruchnuyu.md)
- [Выполнить коллекцию запросов к системе в Postman](vypolnit-kollektsiyu-zaprosov-k-sisteme-v-postman.md)
