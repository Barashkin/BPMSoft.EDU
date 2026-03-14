---
title: "Вызов конфигурационного веб-сервиса из клиентской схемы"
description: "Вызов пользовательского веб-сервиса с клиента через ServiceHelper: зависимый модуль, callService, POST-запросы."
keywords: [ServiceHelper, callService, веб-сервис, клиентская схема]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Серверная разработка"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/veb-servisy-servernaya-razrabotka/vyzvat-polzovatelskiy-veb-servis-iz-front-end-chasti/?version=1.9"
---

*[База знаний](../../INDEX.md) \| [Серверная разработка](../servernaya-razrabotka.md) \| [Веб-сервисы](README.md)*

[↑ К оглавлению](../../INDEX.md)

# Вызов конфигурационного веб-сервиса из клиентской схемы

> **Назначение:** вызвать метод конфигурационного веб-сервиса из клиентской схемы (модуля) с передачей параметров и обработкой ответа.

## Шаги

1. В клиентскую схему, из которой выполняется вызов, добавить зависимый модуль **ServiceHelper**.
2. Вызвать метод:

```javascript
var config = {
  serviceName: "ClassName",
  methodName: "MethodName",
  callback: callbackFunction,
  data: payloadWithParameters,
  scope: context
};
ServiceHelper.callService(config);
```

С клиентской части поддерживаются только **POST**-запросы к веб-сервисам. Аутентификация передаётся в контексте сессии (cookies).

## Связанные темы

- [Конфигурационные веб-сервисы](veb-servisy.md)
- [Вызов с помощью Postman](vyzvat-polzovatelskiy-veb-servis-s-pomoshchyu-postman.md)
- [Шаг 6. Создание веб-сервиса](../razrabotka-prilozheniya/shag-6-sozdanie-veb-servisa.md)
