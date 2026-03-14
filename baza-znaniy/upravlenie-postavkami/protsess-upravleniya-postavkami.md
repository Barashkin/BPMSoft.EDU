---
title: "Процесс управления поставками"
description: "Конвейер поставки: Development → Pre-production → Production, этапы и способы переноса пакетов."
keywords: [конвейер, поставка, пакеты, среды, Pre-production, Production]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Управление поставками"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/upravlenie-postavkami/protsess-upravleniya-postavkami/?version=1.9"
---

# Процесс управления поставками

> **Назначение:** описание конвейера поставки функциональности BPMSoft между тремя средами и способов переноса пакетов (*.gz / *.zip).

Подробнее о средах: [Рабочие среды BPMSoft](./ponyatie-rabochey-sredy.md).

## Схема конвейера

```text
 ┌──────────────┐     zip/gz      ┌────────────────┐     zip/gz      ┌──────────────┐
 │  Development │ ──────────────► │ Pre-production  │ ──────────────► │  Production   │
 │  (Git + RFS) │                 │   (UAT / QA)    │                 │  (эксплуат.)  │
 └──────────────┘                 └────────────────┘                 └──────────────┘
        │                                                                    ▲
        │              Git (только между dev-средами)                         │
        └────────────────────────────────────────────────────────────────────┘
                             НЕ через Git!
```
<!-- Контекст: схема направлений переноса между средами. Результат: наглядное представление конвейера. -->

![Схема поставок функциональности](../../media/upload/019m9639rpx0amh55zwdrkjpwuthhvby.png)

> **Важно.** Git используется **только** для обмена между средами разработки. Поставка на Pre-production и Production выполняется **исключительно** через архивы пакетов.

## Этапы поставки

### 1. Разработка

Каждому разработчику — отдельный экземпляр с персональной БД. Обмен изменениями между dev-средами — через Git. Подробнее: [Контроль версий в Git](../obshchie-printsipy-razrabotki/kontrol-versiy-v-git.md).

### 2. Выгрузка пакета в архив

| Способ | Когда применять | Ссылка |
|--------|----------------|--------|
| IDE (раздел «Управление конфигурацией») | Ручная поставка, единичные пакеты | [Поставки через IDE](./upravlenie-postavkami-v-ide-sistemy.md) |
| WorkspaceConsole | CI/CD, On-site среды, массовый экспорт | [WorkspaceConsole](../workspaceconsole/upravlenie-postavkami-v-workspaceconsole.md) |
| UBS | CI/CD, .NET 8, современный CLI | [UBS](../konsolnaya-utilita-dlya-raboty-s-paketami/stsenarii-ispolzovaniya-ubs.md) |

### 3. Установка на Pre-production

| Способ | Когда применять | Ссылка |
|--------|----------------|--------|
| UI приложения | Cloud-среда, ручная установка | [Перенос приложения](../razrabotka-prilozheniya/perenos-prilozheniya.md) |
| WorkspaceConsole | On-site, CI/CD | [WorkspaceConsole](../workspaceconsole/upravlenie-postavkami-v-workspaceconsole.md) |
| UBS | On-site, CI/CD | [UBS](../konsolnaya-utilita-dlya-raboty-s-paketami/stsenarii-ispolzovaniya-ubs.md) |

> **Примечание.** Для Cloud-приложений CLI-утилиты недоступны — нет прямого доступа к БД и файловой системе.

После установки — полное регрессионное тестирование. При обнаружении дефектов — исправление на dev-среде и повторный цикл поставки.

### 4. Резервное копирование Production

Перед поставкой на Production **обязательно** создайте резервную копию БД:

| СУБД | Документация |
|------|-------------|
| PostgreSQL | [pg_dump / pg_basebackup](https://www.postgresql.org/docs/current/backup.html) |
| MS SQL Server | [BACKUP DATABASE](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases) |

Для Cloud — резервное копирование через службу поддержки.

### 5. Установка на Production

Способы установки аналогичны Pre-production (см. п.3). Выбор зависит от типа развёртывания (On-site / Cloud).

## Связанные темы

- [Поставки через IDE](./upravlenie-postavkami-v-ide-sistemy.md) — экспорт/импорт через UI.
- [WorkspaceConsole](../workspaceconsole/upravlenie-postavkami-v-workspaceconsole.md) — CLI и CI/CD.
- [UBS](../konsolnaya-utilita-dlya-raboty-s-paketami/stsenarii-ispolzovaniya-ubs.md) — сценарии UBS.
