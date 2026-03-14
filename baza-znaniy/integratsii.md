---
title: "Интеграции"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/integratsii/"
indexed_for_agents: true
section: "Интеграции"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Интеграции

Архитектура интеграций BPMSoft с внешними системами. Обзор — [Возможности интеграции](integratsii/vozmozhnosti-integratsii.md).

| Канал | Протокол | Endpoint |
| --- | --- | --- |
| **DataService** | REST/JSON | `/0/DataService/json/reply/{Operation}` |
| **OData 3** | OData | `/0/EntityDataService.svc` |
| **OData 4** | OData | `/0/odata` |
| **WCF-сервисы** | REST | `/0/rest/{Service}/{Method}` |

**DataService** — основной REST-сервис для CRUD-операций (`SelectQuery`, `InsertQuery`, `UpdateQuery`, `DeleteQuery`, `BatchQuery`). Клиентский вызов — `ServiceHelper.callService()`. Классы описаны в [Описании классов DataService](opisanie-klassov-dataservice.md), примеры — в [Примерах использования DataService](primery-ispolzovaniya-dataservice.md). Тестирование — [Инструменты тестирования запросов](instrumenty-testirovaniya-zaprosov.md).

**OData** — [протокол доступа к данным](odata/odata.md) (EntityDataService.svc для OData 3, `/0/odata` для OData 4).

**Аутентификация** — [программная авторизация](autentifikatsiya.md) для внешних приложений (`AuthService.svc`).

**Дополнительно:** [Сервис запуска бизнес-процессов](servis-zapuska-biznes-protsessov/servis-zapuska-biznes-protsessov.md), [Сервисы обогащения данных](servisy-obogashcheniya-dannykh.md).
