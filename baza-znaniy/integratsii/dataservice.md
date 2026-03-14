---
title: "DataService"
description: "RESTful-сервис BPMSoft для CRUD-операций над данными по JSON-контрактам."
keywords: [DataService, CRUD, SelectQuery, InsertQuery, BatchQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Интеграции"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/integratsii/dataservice/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Интеграции***

[↑ К оглавлению](../../INDEX.md)

# DataService

> **Назначение:** встроенный RESTful-сервис для выполнения CRUD-операций над данными системы; работает поверх WCF, принимает и возвращает JSON по контрактам данных.

DataService — встроенный RESTful-сервис платформы BPMSoft для выполнения CRUD-операций над данными системы. Работает поверх WCF, принимает и возвращает JSON. Использует [контракты данных](https://learn.microsoft.com/ru-ru/dotnet/framework/wcf/feature-details/using-data-contracts) для сериализации/десериализации запросов и ответов.

## Базовый URL

```text
POST /0/DataService/json/SyncReply/{ClassName}
```

Где `{ClassName}` — один из классов запросов (см. таблицу ниже). Тело запроса — JSON-объект, соответствующий контракту данных класса.

## Классы запросов

| Класс | Операция | Описание |
|-------|----------|----------|
| `SelectQuery` | READ | Выборка записей с фильтрацией, сортировкой, агрегацией |
| `InsertQuery` | CREATE | Добавление записи |
| `UpdateQuery` | UPDATE | Обновление записи |
| `DeleteQuery` | DELETE | Удаление записи |
| `BatchQuery` | BATCH | Пакетное выполнение нескольких запросов за один HTTP-вызов |
| `Filters` | — | Фильтры (используются внутри `SelectQuery`, `UpdateQuery`, `DeleteQuery`) |

## Лимит записей

Максимальное количество записей на один запрос задаётся параметром `MaxEntityRowCount` (по умолчанию — **20 000**):

| Платформа | Конфигурационный файл |
|-----------|-----------------------|
| .NET Framework | `../BPMSoft.WebApp/Web.Config` |
| .NET 8 | `BPMSoft.WebHost.dll.config` |

> **Внимание.** Увеличение `MaxEntityRowCount` может привести к деградации производительности вплоть до отказа отдельных функций из-за высокого потребления памяти и длительных блокировок БД.

## Аутентификация

Все запросы к DataService требуют аутентификации. Поддерживаемые механизмы:

- **Forms-аутентификация** (cookies) — предварительный POST на `/ServiceModel/AuthService.svc/Login`. Подробнее: [Forms-аутентификация](../autentifikatsiya-prilozheniy/forms-autentifikatsiya.md).
- **OIDC через Identity-провайдеры** — OAuth 2.0 токен в заголовке `Authorization: Bearer`. Подробнее: [Аутентификация через Identity-провайдеры](../autentifikatsiya-prilozheniy/autentifikatsiya-prilozheniy-v-bpmsoft-cherez-identity-provaydery.md).

## Отличие от OData

| Характеристика | DataService | OData 3/4 |
|----------------|-------------|-----------|
| Протокол | Проприетарный JSON-контракт | Стандарт OData |
| HTTP-методы | Только POST | GET, POST, PATCH, DELETE |
| Фильтрация | Собственная модель `Filters` | Стандартная `$filter` |
| Пакетные запросы | `BatchQuery` | `$batch` |
| Макросы | Встроенные (`CurrentUser`, `CurrentDate` и др.) | Не поддерживаются |

DataService используется платформой для внутреннего обмена между клиентской частью (JavaScript) и сервером. Для внешних интеграций рекомендуется предпочитать стандартный протокол OData 4, если нет необходимости в макросах или пакетных запросах DataService.

## Связанные темы

- [Возможности интеграции](./vozmozhnosti-integratsii.md) — обзор механизмов интеграции.
- [Описание классов DataService](../opisanie-klassov-dataservice/README.md) — классы запросов.
- [Примеры использования DataService](../primery-ispolzovaniya-dataservice/README.md) — примеры.
- [Сервис OData](../odata/odata.md) — альтернативный протокол доступа к данным.
