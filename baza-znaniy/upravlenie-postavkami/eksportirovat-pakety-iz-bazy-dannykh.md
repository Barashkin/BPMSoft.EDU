---
title: "Экспортирование пакетов из базы данных"
description: "Экспорт пакетов из БД в *.gz через WorkspaceConsole: операция SaveDBContent, параметры, CI/CD."
keywords: [WorkspaceConsole, экспорт, SaveDBContent, пакеты, CI/CD]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Управление поставками"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/upravlenie-postavkami/eksportirovat-pakety-iz-bazy-dannykh/?version=1.9"
---

# Экспорт пакетов через WorkspaceConsole

> **Назначение:** выгрузка пакетов из БД в файловую систему в формате *.gz для резервного копирования или переноса; описание операции SaveDBContent и интеграции в CI/CD.

Предварительная настройка: [Начало работы с WorkspaceConsole](../workspaceconsole/nachalo-raboty-s-workspaceconsole.md).

> **Примечание.** С версии 1.4 рекомендуется **UBS**. См. [Начало работы с UBS](../konsolnaya-utilita-dlya-raboty-s-paketami/nachalo-raboty-s-ubs.md).

## Операция SaveDBContent

Команда для экспорта всех пакетов из рабочего пространства:

```bat
// Контекст: экспорт всех пакетов workspace в каталог в виде *.gz.
// Предусловия: WorkspaceConsole настроен, пути к приложению и configurationPath указаны.
BPMSoft.Tools.WorkspaceConsole.exe ^
  -operation=SaveDBContent ^
  -contentTypes=Repository ^
  -workspaceName=Default ^
  -destinationPath=C:\SavedPackages ^
  -webApplicationPath=C:\Apps\SalesMarketingService_1.2 ^
  -configurationPath=C:\Apps\SalesMarketingService_1.2\BPMSoft.WebApp\BPMSoft.Configuration
// Результат: *.gz-архивы пакетов в destinationPath.
```

### Параметры

| Параметр | Значение | Описание |
|----------|---------|---------|
| `operation` | `SaveDBContent` | Операция экспорта данных из БД в файловую систему |
| `contentTypes` | `Repository` | Экспортируемый контент — рабочее пространство (все пакеты) |
| `workspaceName` | `Default` | Имя рабочего пространства. По умолчанию все пользователи работают в `Default` |
| `destinationPath` | путь к каталогу | Каталог для сохранения *.gz-архивов пакетов |
| `webApplicationPath` | путь к приложению | Путь к корневой папке BPMSoft. Используется для чтения `ConnectionString.config`. Если не указан — утилита использует собственный конфигурационный файл |
| `configurationPath` | путь к каталогу | Путь к `..\BPMSoft.WebApp\BPMSoft.Configuration`. Каталог экспорта исходных кодов и ресурсов схем в режиме RFS |

### Результат

После завершения операции *.gz-архивы всех пакетов указанного рабочего пространства сохраняются в каталог `destinationPath`. Процесс может занять несколько минут.

## CI/CD интеграция

Для автоматизации рекомендуется оформить команду в `.bat` / `.cmd` файл и включить в pipeline:

```bat
// Контекст: скрипт для CI/CD — экспорт пакетов в переменную каталога.
@echo off
BPMSoft.Tools.WorkspaceConsole.exe ^
  -operation=SaveDBContent ^
  -contentTypes=Repository ^
  -workspaceName=Default ^
  -destinationPath=%EXPORT_DIR% ^
  -webApplicationPath=%APP_DIR% ^
  -configurationPath=%APP_DIR%\BPMSoft.WebApp\BPMSoft.Configuration
```

## Связанные темы

- [WorkspaceConsole для управления поставками](../workspaceconsole/upravlenie-postavkami-v-workspaceconsole.md) — обзор операций.
- [Импорт пакета в БД](./importirovat-paket-v-bazu-dannykh.md) — операция InstallFromRepository.
- [UBS](../konsolnaya-utilita-dlya-raboty-s-paketami/nachalo-raboty-s-ubs.md) — рекомендуемая альтернатива.
