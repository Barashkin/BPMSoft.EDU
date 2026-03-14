---
title: "OData"
description: "REST API OData в BPMSoft: endpoints, аутентификация, lookup, ограничения."
keywords: [OData, REST, CRUD, OData 3, OData 4]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "OData"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/odata/odata/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **OData***

[↑ К оглавлению](../../INDEX.md)

# OData

> **Назначение:** HTTP-интерфейс для CRUD-операций над сущностями БД по протоколу OData; запросы выполняются от имени аутентифицированного пользователя с учётом прав.

**OData (Open Data Protocol)** — стандарт ISO/IEC (OASIS) для RESTful API. BPMSoft реализует OData как HTTP-интерфейс для CRUD-операций над сущностями базы данных. Запросы выполняются от имени аутентифицированного пользователя с учётом его прав доступа.

## Endpoints

| Версия | Платформа | URL |
|--------|-----------|-----|
| **OData 4** | .NET Framework | `https://{host}/0/odata` |
| **OData 4** | .NET 8 | `https://{host}/odata` |
| **OData 3** | .NET Framework only | `https://{host}/0/ServiceModel/EntityDataService.svc` |

OData 4 — основной протокол. OData 3 (`EntityDataService.svc`) поддерживается для обратной совместимости и WCF-клиентов.

Ключевые отличия OData 4 от OData 3: нативная поддержка JSON, расширенные `$filter` / `$expand` / `$apply`, delta-ответы. См. [What's New in OData 4.0](http://docs.oasis-open.org/odata/new-in-odata/v4.0/cn01/new-in-odata-v4.0-cn01.html).

## Аутентификация

Все запросы к OData требуют аутентификации. Рекомендуемый подход — Forms-аутентификация через `AuthService.svc`:

1. `POST /ServiceModel/AuthService.svc/Login` — получить cookie `.ASPXAUTH` + `BPMCSRF`.
2. В каждом последующем запросе передавать:
   - Cookie: `.ASPXAUTH`, `UserName`, `BPMCSRF`
   - Header: `BPMCSRF: {token}`
3. После первого успешного запроса сервер возвращает cookie `BPMSESSIONID` — его тоже нужно передавать, иначе каждый запрос будет создавать новую серверную сессию.

Подробный пример: [Выполнить запрос в Postman с авторизацией вручную](../instrumenty-testirovaniya-zaprosov/vypolnit-zapros-v-postman-s-avtorizatsiey-vruchnuyu.md)

## Справочные поля (Lookup)

Формат передачи lookup-колонок различается между версиями.

### OData 3 — код колонки без суффикса

```
POST /0/ServiceModel/EntityDataService.svc/ContactCollection
```

```json
{
    "Name": "Воронин Артём Даниилович",
    "Account": "e308b781-3c5b-4ecb-89ef-5c1ed4da488e"
}
```

### OData 4 — код колонки + суффикс `Id`

```
POST /odata/Contact
```

```json
{
    "Name": "Воронин Артём Даниилович",
    "AccountId": "e308b781-3c5b-4ecb-89ef-5c1ed4da488e"
}
```

Альтернативный формат OData 4 — объект с ключом `id`:

```json
{
    "Name": "Воронин Артём Даниилович",
    "Account": {
        "id": "e308b781-3c5b-4ecb-89ef-5c1ed4da488e"
    }
}
```

## Ограничения

| Ограничение | Значение |
|-------------|----------|
| Максимум строк в ответе | 20 000 |
| Максимум подзапросов в `$batch` | 100 |
| Максимальный размер файла | Системная настройка `MaxFileSize` (по умолчанию 10 МБ) |
| Создание системных пользователей | Невозможно через OData |
| Культура (locale) | Определяется культурой аутентифицированного пользователя, не задаётся в запросе |

## Типичные операции (OData 4)

| Операция | HTTP-метод | URL |
|----------|-----------|-----|
| Чтение коллекции | `GET` | `/odata/{Entity}` |
| Чтение записи | `GET` | `/odata/{Entity}({guid})` |
| Фильтрация | `GET` | `/odata/{Entity}?$filter=Name eq 'Test'` |
| Создание | `POST` | `/odata/{Entity}` |
| Обновление (полное) | `PUT` | `/odata/{Entity}({guid})` |
| Обновление (частичное) | `PATCH` | `/odata/{Entity}({guid})` |
| Удаление | `DELETE` | `/odata/{Entity}({guid})` |
| Пакетный запрос | `POST` | `/odata/$batch` |

## Связанные темы

- [Веб-сервис EntityDataService.svc (OData 3)](./veb-servis-entitydataservice-svc-odata-3.md)
- [Веб-сервис OData (OData 4)](./veb-servis-odata-odata-4.md)
- [Примеры пакетных запросов](primery-paketnykh-zaprosov.md)
- [Примеры запросов с типом данных Stream](primery-zaprosov-s-tipom-dannykh-stream.md)
