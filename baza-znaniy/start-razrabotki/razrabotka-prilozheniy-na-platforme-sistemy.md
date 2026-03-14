---
title: "Разработка приложений на платформе системы"
description: "Архитектура BPMSoft как LCDP: уровни (конфигурация, ядро, БД), серверные и клиентские компоненты, точки расширения, пакетная архитектура."
keywords: [архитектура, EntitySchema, ESQ, EventListener, BaseService, пакет]
related_classes: [EntitySchema, Entity, EntitySchemaQuery, BaseService, BasePageV2, BaseSectionV2]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Старт разработки"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/start-razrabotki/razrabotka-prilozheniy-na-platforme-sistemy/?version=1.9"
---

*[База знаний](../../INDEX.md) \| [Старт разработки](../start-razrabotki.md)*

[↑ К оглавлению](../../INDEX.md)

# Разработка приложений на платформе системы

> **Назначение:** обзор платформы BPMSoft как LCDP: уровни архитектуры (конфигурация, ядро, БД), ключевые серверные и клиентские компоненты, три точки расширения (EventListener, сервисы, клиентские модули) и пакетная архитектура.

BPMSoft — LCDP (Low-Code Developer Platform), сочетающая визуальные инструменты с возможностью разработки на C# и JavaScript. (см. Base/docs/architecture/platform-overview.md)

## Уровни архитектуры

```
┌─────────────────────────────────────────────┐
│              Клиент (Browser)               │
│   Pages / Sections / Details                │
│   AMD Modules (RequireJS) + BPMSoft.js SDK  │
├─────────────── REST/WCF JSON ───────────────┤
│              Сервер (.NET)                  │
│   WCF Services │ EventListeners             │
│   ESQ / ORM → Entity Schemas → Database     │
└─────────────────────────────────────────────┘
```

| Уровень | Описание | Модифицируется |
|---------|----------|----------------|
| **Конфигурация** | Серверная логика (C#), клиентские модули (JS), бизнес-процессы, автогенерируемые классы | Да — через пакеты |
| **Ядро** | Библиотеки базовой функциональности (.NET Framework / .NET 8), front-end фреймворки, системные сервисы | Нет — только использование API |
| **База данных** | Хранение данных, системных настроек, прав доступа; поддержка представлений и хранимых процедур | Да — через ORM, SQL-скрипты, прямой доступ |

### Ядро: серверные компоненты

| Компонент | Пространство имён | Назначение |
|-----------|-------------------|-----------|
| `EntitySchema` | `BPMSoft.Configuration` | Метаописание сущностей (таблица в БД, колонки, индексы) |
| `Entity` / `EntitySchemaQuery` | `BPMSoft.Core.Entities` | ORM: CRUD-операции и запросы с учётом прав |
| `EventListener` | `BPMSoft.Core.Entities.Events` | Обработчики жизненного цикла сущностей |
| `BaseService` | `BPMSoft.Web.Common` | Базовый класс WCF-сервисов |
| `ProcessEngineService.svc` | — | Движок бизнес-процессов |
| `UserConnection` | `BPMSoft.Core` | Контекст текущего пользователя (права, сессия, системные значения) |

Подробнее: [Доступ к данным через ORM](../operatsii-s-dannymi-back-end/dostup-k-dannym-cherez-orm.md), [Библиотеки .NET классов](../biblioteka-net-klassov.md).

### Ядро: клиентские компоненты

| Компонент | Назначение |
|-----------|-----------|
| `AMD Module` (RequireJS) | Единица кода: `define()` / `require()` |
| `BasePageV2` | Базовый класс страниц карточек |
| `BaseSectionV2` | Базовый класс разделов (реестр + карточка) |
| `BaseDetailV2` | Базовый класс деталей |
| `Sandbox` | Шина сообщений между модулями (`PTP`, `BROADCAST`) |
| `diff` | Декларативное описание UI-модификаций |
| `BPMSoft` (глобальный объект) | `DataValueType`, `MessageMode`, `AjaxProvider`, `utils` |

Подробнее: [Sandbox](../sandbox/sandbox.md), [Модули](../moduli.md).

## Точки расширения

Платформа предоставляет три основных слоя для доработки — без изменения ядра.

### 1. Событийный слой (EventListener)

Серверные обработчики, подключаемые к жизненному циклу сущностей (`Inserting`, `Saving`, `Updating`, `Deleting` и их `*ed`-аналоги). Получают контекст операции (целевую `Entity`, `UserConnection`) и могут модифицировать данные, выполнять проверки, вызывать внешнюю логику.

```csharp
// Контекст: обработка сохранения контакта.
// Предусловия: пакет с ContactEventListener, схема Contact.

[EntityEventListener(SchemaName = "Contact")]
public class ContactEventListener : BaseEntityEventListener
{
    public override void OnSaving(object sender, EntityAfterEventArgs e) {
        var entity = (Entity)sender;
        // бизнес-логика при сохранении контакта
    }
}

// Результат: логика выполняется при каждом сохранении Contact.
```

### 2. Сервисный слой (WCF / Executor)

Пользовательские веб-сервисы (наследники `BaseService`) и обработчики сообщений (Executor) для взаимодействия клиента с сервером. Эндпоинт: `/0/rest/{ServiceName}/{MethodName}`.

### 3. Клиентские модули

Расширение UI и поведения в браузере: доработка страниц, реестров, деталей через механизм замещения и `diff`. Обмен данными — через `Sandbox`, вызов сервера — через `ServiceHelper.callService()`.

## Технологический стек

| Сторона | Технологии |
|---------|-----------|
| **Front-end** | JavaScript, TypeScript, ExtJS, Angular, RequireJS |
| **Back-end** | C#, .NET 8 / .NET Framework, WCF, Python (ограниченно) |
| **СУБД** | PostgreSQL, MS SQL Server (ORM абстрагирует различия) |

### Среды разработки

| Среда | Сценарий |
|-------|---------|
| **Встроенная IDE** (раздел «Конфигурация») | Быстрые правки C#/JS, low-code задачи |
| **Visual Studio / VS Code** | Полноценная разработка, отладка, рефакторинг (при работе через файловую систему) |

## Пакетная архитектура

**Пакет** — единица поставки и версионирования. Все кастомизации инкапсулированы в пакетах, которые устанавливаются поверх ядра. (см. Base/docs/architecture/platform-overview.md)

Структура пакета в файловой системе:

```
{PackageName}/
├── descriptor.json       # метаданные, зависимости
├── Schemas/              # EntitySchema, клиентские модули, исходный код
├── Assemblies/           # скомпилированные сборки
├── Data/                 # привязанные данные (Data Binding)
├── SqlScripts/           # SQL-скрипты миграций
├── Resources/            # локализуемые ресурсы
└── Files/                # статические файлы
```

Зависимости (`DependsOn`) образуют иерархию: функциональность нижележащего пакета переиспользуется через механизм замещения (Overriding), а не копируется.

Подробнее: [Работа с пакетами](../rabota-s-paketami.md), [Конвенции именования](../../../../Base/docs/architecture/naming-conventions.md).

## Системные веб-сервисы

| Сервис | Назначение |
|--------|-----------|
| `/0/odata/` | OData 4 — CRUD-операции для внешних приложений |
| `/0/rest/` | Пользовательские WCF-сервисы |
| `/0/ServiceModel/ProcessEngineService.svc` | Запуск и управление бизнес-процессами |
| `/0/ServiceModel/EntityDataService.svc` | Legacy DataService (CRUD) |

Подробнее: [OData](../odata/odata.md), [ProcessEngineService](../servis-zapuska-biznes-protsessov/servis-zapuska-biznes-protsessov.md).

## Связанные темы

- [Архитектура](../arkhitektura.md) — обзор архитектуры продукта.
- [Low-code и no-code инструменты](./low-code-i-no-code-instrumenty-v-bpmsoft.md) — визуальные инструменты.
- [Рекомендации для разработчика](./rekomendatsii-dlya-razrabotchika.md) — правила и именование.
