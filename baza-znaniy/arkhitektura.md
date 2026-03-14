---
title: "Архитектура"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/arkhitektura/"
indexed_for_agents: true
section: "Архитектура"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Архитектура

BPMSoft — кроссплатформенная low-code платформа для CRM/BPM-решений, построенная на **трёхуровневой архитектуре** с разделением на серверную (C#/.NET) и клиентскую (JavaScript/ExtJS) части. Подробнее об инфраструктурных компонентах — [Основное приложение](arkhitektura/osnovnoe-prilozhenie.md).

```
┌────────────────────────────────────────┐
│              Клиент (Browser)          │
│  ┌────────┐ ┌─────────┐ ┌───────────┐  │
│  │ Pages  │ │Sections │ │   Details │  │
│  └───┬────┘ └────┬────┘ └──────┬────┘  │
│      └───────────┼─────────────┘       │
│           ┌──────┴──────┐              │
│           │  AMD Modules│              │
│           │  (RequireJS)│              │
│           └──────┬──────┘              │
│           ┌──────┴──────┐              │
│           │  BPMSoft.js │              │
│           │  (Core SDK) │              │
│           └──────┬──────┘              │
├──────────────────┼─────────────────────┤
│         REST/WCF │ JSON                │
├──────────────────┼─────────────────────┤
│              Сервер (.NET)             │
│  ┌────────────┐ ┌──────────────┐       │
│  │WCF Services│ │EventListeners│       │
│  └─────┬──────┘ └─────┬────────┘       │
│        └──────┬───────┘                │
│        ┌──────┴───────┐                │
│        │  ESQ / ORM   │                │
│        └──────┬───────┘                │
│        ┌──────┴───────┐                │
│        │Entity Schemas│                │
│        └──────┬───────┘                │
├───────────────┼────────────────────────┤
│         Сервер базы данных             │
│        ┌──────┴───────┐                │
│        │  Database    │                │
│        └──────────────┘                │
└────────────────────────────────────────┘
```

## Логические слои

- **Уровень представления** — веб-интерфейс (JavaScript/ExtJS, HTML, CSS) и мобильное приложение (iOS/Android). Клиентский код организован как AMD-модули (RequireJS): страницы (BasePageV2), секции (BaseSectionV2), детали (BaseDetailV2), миксины. UI описывается декларативно через массив `diff`.
- **Уровень приложения** — бизнес-логика на .NET Framework или .NET 8. WCF-сервисы с REST/JSON-интерфейсом (`/0/rest/{ServiceName}/{MethodName}`), EventListener'ы для обработки CRUD-событий сущностей, бизнес-процессы (UserTask). ORM-слой — EntitySchemaQuery (ESQ). Развёртывание на IIS (Windows) или Kestrel (Linux).
- **Уровень данных** — СУБД (MS SQL Server, PostgreSQL, Postgres Pro, Tantor, Pangolin, Arenadata Prosperity) и сервер кэширования (Redis, Dragonfly, KeyDB).

## Серверные компоненты

| Компонент | Назначение | Пространство имён |
|-----------|-----------|-------------------|
| **Entity Schema** | Описание структуры данных (таблица БД): колонки, индексы, связи, события | `BPMSoft.Configuration` |
| **Entity** | Экземпляр записи сущности. Базовые колонки: `Id`, `CreatedOn`, `CreatedBy`, `ModifiedOn`, `ModifiedBy` | `BPMSoft.Core.Entities` |
| **EntitySchemaQuery (ESQ)** | ORM-запросы к данным с фильтрацией, сортировкой, агрегацией | `BPMSoft.Core.Entities` |
| **EntityEventListener** | Обработка CRUD-событий сущностей (OnSaving, OnSaved, OnInserting, OnDeleting и др.) | `BPMSoft.Core.Entities.Events` |
| **WCF Service** | REST API: `[ServiceContract]`, `[OperationContract]`, `[WebInvoke]`. URL: `/0/rest/{Service}/{Method}` | `BPMSoft.Configuration` |
| **Process / UserTask** | Элементы бизнес-процессов (AddData, ReadData, ChangeData и др.) | `BPMSoft.Core.Process` |
| **UserConnection** | Центральный объект контекста пользователя. Доступен в сервисах, EventListener'ах, процессах. Предоставляет `DBSecurityEngine`, `SessionData`, `CurrentUser` | `BPMSoft.Core` |

## Клиентские компоненты

| Компонент | Назначение |
|-----------|-----------|
| **AMD Module** | Единица клиентского кода (`define`/`require` через RequireJS). Содержит `attributes`, `methods`, `messages`, `diff` |
| **Page (BasePageV2)** | Страница карточки записи |
| **Section (BaseSectionV2)** | Раздел: реестр записей + карточка |
| **Detail (BaseDetailV2)** | Деталь — вложенный список на странице записи |
| **Mixin** | Переиспользуемый набор методов, подключаемый в модуль |
| **Sandbox** | Шина сообщений между модулями (PTP, BROADCAST) |
| **diff** | Декларативный массив операций над UI (insert, merge, remove, move) |

Глобальный объект `BPMSoft` на клиенте предоставляет `DataValueType`, `MessageMode`, `MessageDirectionType`, `AjaxProvider`, `utils`.

## Взаимодействие клиент-сервер

```
[Клиент]                         [Сервер]
ServiceHelper.callService() ──→ [ServiceContract] WCF Service
       ↑                              │
   JSON response              UserConnection + ESQ
       └──────────────────────────────┘
```

Паттерн вызова: `POST /0/rest/{ServiceName}/{MethodName}` с JSON-телом. Ответ — `ConfigurationServiceResponse` (JSON).

## Пакетная система

Код организован в **пакеты** — модули функциональности с объявленными зависимостями (`DependsOn` в `descriptor.json`). Подробнее: [Работа с пакетами](rabota-s-paketami.md).

Файлы именуются по конвенции: `{ИмяКласса}.{Пакет}.{расширение}` (например, `AccountSchema.Base.cs`). Один класс может быть определён в нескольких пакетах — более поздний пакет замещает поведение (механизм замещения).

### Иерархия основных пакетов

```
Base                     — ядро: сущности, утилиты, базовые классы
├── NUI                  — основной UI-фреймворк (страницы, секции, детали)
│   ├── UIv2             — расширенный UI
│   ├── SSP              — портал самообслуживания
│   └── CTIBase          — интеграция с телефонией
├── Platform             — дизайнеры реестра, страниц, итогов
├── ProcessDesigner      — дизайнер бизнес-процессов
├── FileImport           — импорт данных из файлов
├── Deduplication        — дедупликация записей
├── OmnichannelMessaging — омниканальные коммуникации
├── ML                   — машинное обучение
├── Calendar             — календарь и рабочее время
├── GlobalSearch         — глобальный поиск
└── ContentBuilder       — конструктор контента
```

## Конвенции именования

| Паттерн | Тип | Пример |
|---------|-----|--------|
| `{Name}Schema.{Pkg}.cs` | Схема сущности | `ContactSchema.Base.cs` |
| `{Name}.{Pkg}.cs` | Класс сущности | `Contact.Base.cs` |
| `{Name}EventListener.{Pkg}.cs` | Обработчик событий | `ContactEventListener.OmnichannelMessaging.cs` |
| `{Name}Service.{Pkg}.cs` | WCF-сервис | `AdministrationService.UIv2.cs` |
| `{Name}UserTask.{Pkg}.cs` | Элемент бизнес-процесса | `AddDataUserTask.ProcessDesigner.cs` |
| `{Entity}PageV2.{Pkg}.js` | Страница карточки | `AccountPageV2.UIv2.js` |
| `{Entity}SectionV2.{Pkg}.js` | Раздел | `AccountSectionV2.NUI.js` |
| `{Name}DetailV2.{Pkg}.js` | Деталь | `AccountContactsDetailV2.UIv2.js` |
| `{Name}Mixin.{Pkg}.js` | Миксин | `LookupQuickAddMixin.NUI.js` |

Суффикс `V2` — текущая версия (Freedom UI / UIv2). Без суффикса — Classic UI. Суффикс `Schema` — метаданные.

## Варианты развёртывания

| Вариант | Характеристика | Для разработчика |
|---------|---------------|------------------|
| **On-site** | Локальное развёртывание на серверах клиента | Доступ к ФС, БД, внешним IDE, VCS. Возможность настройки CI/CD |
| **Cloud** | Облако BPMSoft. Администрирование и обновления — на стороне BPMSoft | Нет прямого доступа к БД и ФС. Для запросов и логов — техподдержка |

Горизонтальное масштабирование через балансировщик нагрузки обеспечивает отказоустойчивость.

## Микросервисы

Помимо основного приложения, платформа включает набор [независимых микросервисов](servisy_ar.md):

- [Сервисы обогащения данных](servisy-obogashcheniya-dannykh.md) — дополнение информации о контактах и контрагентах из внешних источников.
- [Сервис поиска и объединения дублей](servis-poiska-i-obedineniya-dubley.md) — дедупликация записей.
- [Сервис машинного обучения](servis-mashinnogo-obucheniya/servis-mashinnogo-obucheniya.md) — предиктивные модели и ML-пайплайны.
- [Механизм синхронизации Sync Engine](mekhanizm-sinkhronizatsii-sync-engine.md) — синхронизация с внешними системами (MS Exchange и др.).
