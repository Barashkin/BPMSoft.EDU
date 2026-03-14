---
title: "Серверная разработка"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/servernaya-razrabotka/"
indexed_for_agents: true
section: "Серверная разработка"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Серверная разработка

Серверный слой BPMSoft реализован на C# и опирается на два ключевых пространства имён: `BPMSoft.Core` (ядро платформы — доступ к данным, процессы, сессия) и `BPMSoft.Configuration` (конфигурационная логика — пользовательские сервисы, обработчики, скрипты). Детальный обзор архитектуры — в статье [Back-end (C#)](servernaya-razrabotka/back-end-c-.md).

## Основные серверные компоненты

| Компонент | Пространство имён | Назначение |
|---|---|---|
| **Entity / EntitySchema** | `BPMSoft.Core.Entities` | ORM-объект записи и её метаданные. Иерархия: `EntitySchema` → `BaseEntitySchema` → `BaseLookupSchema` / `BaseFileSchema` / `BaseItemInFolderSchema`. Стандартные колонки: `Id`, `CreatedOn`, `CreatedBy`, `ModifiedOn`, `ModifiedBy`, `ProcessListeners`. |
| **EntitySchemaQuery (ESQ)** | `BPMSoft.Core.Entities` | Типизированный построитель запросов к Entity-слою (SELECT, агрегация, фильтрация). |
| **EntityEventListener** | `BPMSoft.Core.Entities.Events` | Событийная модель сущности. Жизненный цикл: `OnInserting` → `OnInserted`, `OnSaving` → `OnSaved`, `OnUpdating` → `OnUpdated`, `OnDeleting` → `OnDeleted`. Регистрация — атрибут `[EntityEventListener(SchemaName = "...")]`. |
| **WCF-сервис** | `BPMSoft.Configuration` | REST-эндпоинт по шаблону `/0/rest/{ServiceName}/{MethodName}`. Подробнее: [Веб-сервисы (серверная разработка)](veb-servisy-servernaya-razrabotka/README.md). |
| **Process / UserTask** | `BPMSoft.Core.Process` | Серверные бизнес-процессы и пользовательские задачи процессов. |
| **UserConnection** | `BPMSoft.Core` | Контекст текущей сессии пользователя; точка входа к `EntitySchemaManager`, `SystemSettings`, `DBSecurityEngine` и пр. |

Событийная модель приложения реализуется через `IAppEventListener` (методы `OnAppStart`, `OnAppEnd`, `OnSessionStart`, `OnSessionEnd`). Обработка событий сущностей (добавление, изменение, сохранение, удаление) и вызов бизнес-процессов из C# описаны в разделе [Событийный слой](sobytiynyy-sloy/README.md).

## Данные

Операции с БД — прямой SQL-доступ через `Select`/`Insert`/`Update`/`Delete` и ORM-модель через ESQ — описаны в разделе [Данные (серверная разработка)](dannye-servernaya-razrabotka.md).

## Служебная информация

При обновлении платформы пространства имён могут меняться — актуальные сведения см. в [Истории изменений пространств имён](servernaya-razrabotka/istoriya-izmeneniy-prostranstv-imen.md). Для повышения производительности используется механизм [кэширования](servernaya-razrabotka/keshirovanie.md), а для диагностики серверного кода — инструменты [отладки back-end](servernaya-razrabotka/otladka-back-end.md).
