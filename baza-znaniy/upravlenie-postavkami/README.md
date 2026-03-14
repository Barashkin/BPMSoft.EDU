---
title: "Управление поставками"
description: "Конвейер переноса функциональности BPMSoft между средами: Development → Pre-production → Production."
keywords: [поставки, пакеты, конвейер, среда разработки]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Управление поставками"
indexed_for_agents: true
---

# Управление поставками

> **Назначение:** обзор способов и документов по переносу функциональности между средами (IDE, WorkspaceConsole, UBS) и типовому конвейеру поставки.

## Концепции

| Документ | Описание |
|----------|---------|
| [Рабочие среды BPMSoft](ponyatie-rabochey-sredy.md) | Типы сред, рекомендации, ограничения Cloud |
| [Процесс управления поставками](protsess-upravleniya-postavkami.md) | Конвейер поставки, этапы, резервное копирование |

## Поставка через IDE

| Документ | Описание |
|----------|---------|
| [Поставки через IDE](upravlenie-postavkami-v-ide-sistemy.md) | Экспорт/импорт пакетов и схем через UI |
| [Экспорт и импорт пакетов](perenesti-pakety.md) | Пошаговый экспорт/импорт *.zip через IDE |
| [Перенос схем конфигурационных элементов](perenesti-skhemy-konfiguratsionnykh-elementov.md) | Экспорт/импорт отдельных схем (*.md) |

## Поставка через CLI

| Документ | Описание |
|----------|---------|
| [Импорт пакета через WorkspaceConsole](importirovat-paket-v-bazu-dannykh.md) | Операция `InstallFromRepository`, параметры, CI/CD |
| [Экспорт пакетов через WorkspaceConsole](eksportirovat-pakety-iz-bazy-dannykh.md) | Операция `SaveDBContent`, параметры, CI/CD |

## FAQ

- [Поставка на многонодовую среду](voprosy-i-otvety-ob-upravlenii-postavkami.md) — .NET 8 и .NET Framework

## Связанные темы

- [Рабочие среды BPMSoft](ponyatie-rabochey-sredy.md) — типы сред и ограничения.
- [Процесс управления поставками](protsess-upravleniya-postavkami.md) — конвейер и этапы.
- [WorkspaceConsole](../workspaceconsole/nachalo-raboty-s-workspaceconsole.md) — начало работы с CLI.
