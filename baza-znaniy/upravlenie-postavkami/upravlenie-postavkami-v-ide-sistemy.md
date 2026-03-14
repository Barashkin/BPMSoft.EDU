---
title: "Управление поставками в IDE системы"
description: "Перенос пакетов и схем конфигурационных элементов через раздел «Управление конфигурацией» без CLI."
keywords: [IDE, управление конфигурацией, экспорт, импорт, пакеты, схемы]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Управление поставками"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/upravlenie-postavkami/upravlenie-postavkami-v-ide-sistemy/?version=1.9"
---

# Управление поставками через IDE

> **Назначение:** перенос пакетов и схем конфигурационных элементов между средами через встроенную IDE без использования CLI-утилит.

## Инструменты переноса

| Инструмент | Формат | Автоматизация (CI/CD) |
|-----------|--------|----------------------|
| IDE системы | *.zip (содержит *.gz) | Нет |
| WorkspaceConsole | *.gz | Да |
| UBS | *.gz | Да |

Подробнее: [WorkspaceConsole](../workspaceconsole/upravlenie-postavkami-v-workspaceconsole.md), [UBS](../konsolnaya-utilita-dlya-raboty-s-paketami/stsenarii-ispolzovaniya-ubs.md).

## Возможности IDE

- Экспорт / импорт пакетов в формате *.zip (*.gz внутри)
- Экспорт / импорт отдельных схем конфигурационных элементов в формате *.md

## Экспорт пакета

1. Откройте раздел **Управление конфигурацией**.
2. Выберите пакет → контекстное меню → **Экспортировать**.
3. Браузер сохранит *.zip-архив с вложенным *.gz.

![Экспорт пакета](../../media/upload/6eo0haw33juqy9p07dmv0d1b0wf04k45.png)

> **Важно.** Пакет «Custom» не переносится между приложениями.

Подробнее: [Экспорт и импорт пакетов](./perenesti-pakety.md).

## Импорт пакета

1. Откройте **Дизайнер системы** → **Установка и удаление приложений**.
2. Нажмите **Добавить приложение** → **Установить из файла** → укажите *.zip-архив.
3. Дождитесь завершения установки (система автоматически создаёт резервную копию).

Подробнее: [Перенос приложения](../razrabotka-prilozheniya/perenos-prilozheniya.md), [Экспорт и импорт пакетов](./perenesti-pakety.md).

## Перенос схемы конфигурационного элемента

Схема — метаданные конфигурационного элемента (объект, модуль, страница и т.д.). Перенос отдельных схем полезен для:

- Передачи незавершённой работы другому разработчику без VCS
- Сохранения промежуточных результатов при проблемах с Git
- Быстрого переноса между dev-средами

Подробнее: [Перенос схем](./perenesti-skhemy-konfiguratsionnykh-elementov.md).

## Рекомендуемый порядок переноса

Для промышленной поставки следуйте конвейеру **Development → Pre-production → Production**. Недопустимо создавать пакеты на Production и переносить их обратно на Development — это приводит к конфликтам версий и зависимостей.

Подробнее: [Процесс управления поставками](./protsess-upravleniya-postavkami.md).

## Связанные темы

- [WorkspaceConsole](../workspaceconsole/upravlenie-postavkami-v-workspaceconsole.md) — CLI для поставок и CI/CD.
- [UBS](../konsolnaya-utilita-dlya-raboty-s-paketami/stsenarii-ispolzovaniya-ubs.md) — сценарии использования UBS.
- [Экспорт и импорт пакетов](./perenesti-pakety.md) — пошаговый экспорт/импорт через IDE.
- [Перенос схем](./perenesti-skhemy-konfiguratsionnykh-elementov.md) — экспорт/импорт отдельных схем (*.md).
