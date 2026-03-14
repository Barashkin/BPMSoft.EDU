---
title: "Управление поставками в WorkspaceConsole"
description: "Экспорт и импорт пакетов через WorkspaceConsole: SaveDbContent, InstallFromRepository, CI/CD."
keywords: [WorkspaceConsole, поставки, SaveDbContent, InstallFromRepository, пакеты]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "WorkspaceConsole"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/workspaceconsole/upravlenie-postavkami-v-workspaceconsole/"
---

*[База знаний](../../INDEX.md)*

[↑ К оглавлению](../../INDEX.md)

# Управление поставками в WorkspaceConsole

> **Назначение:** перенос пакетов между средами через CLI (экспорт/импорт) как альтернатива ручному экспорту в разделе «Конфигурация»; пригодно для CI/CD.

## Что переносится

| Содержимое | Пример |
|-----------|--------|
| Пакеты (схемы, код, ресурсы) | `EntitySchema`, клиентские модули, исходный код C# |
| Привязанные данные (Data Binding) | Справочники, системные настройки, демо-записи |
| Ресурсы локализации | Локализуемые строки, переводы |
| Бизнес-процессы | `ProcessSchema` |
| SQL-скрипты | Миграции, пред/пост-скрипты установки |
| Рабочие пространства | Конфигурация целиком |

## Порядок переноса

1. **Проверить привязки данных** — убедиться, что справочники, настройки и рабочие места привязаны к пакету. Мастер разделов привязывает автоматически, но рабочее место нужно привязать явно.
2. **Создать резервную копию БД** целевой среды (SQL Server / PostgreSQL).
3. **Экспортировать** пакеты из среды-источника.
4. **Импортировать** пакеты на целевую среду.
5. **Перезапустить приложение** в IIS (или перезапустить хост для .NET 8).

## Экспорт пакетов

Операция `SaveDbContent` с `contentTypes=Repository` выгружает пакеты рабочего пространства в `.gz`-архивы.

### .NET Framework

```bat
// Контекст: экспорт пакетов workspace в каталог. Предусловия: пути к приложению и конфигурации.
BPMSoft.Tools.WorkspaceConsole.exe ^
  -operation=SaveDbContent ^
  -contentTypes=Repository ^
  -workspaceName=Default ^
  -destinationPath="C:\Export\Packages" ^
  -webApplicationPath="{AppRoot}\BPMSoft.WebApp" ^
  -configurationPath="{AppRoot}\BPMSoft.WebApp\BPMSoft.Configuration"
// Результат: .gz-архивы пакетов в destinationPath.
```

### .NET 8

```bash
// Контекст: экспорт пакетов на .NET 8. Предусловия: пути к приложению и конфигурации.
dotnet BPMSoft.Tools.WorkspaceConsole.dll \
  -operation=SaveDbContent \
  -contentTypes=Repository \
  -workspaceName=Default \
  -destinationPath="/export/packages" \
  -webApplicationPath="{AppRoot}" \
  -configurationPath="{AppRoot}/BPMSoft.Configuration"
// Результат: .gz-архивы пакетов в destinationPath.
```

### Параметры экспорта

| Параметр | Обязательный | Описание |
|----------|:----------:|---------|
| `-operation` | Да | `SaveDbContent` |
| `-contentTypes` | Да | `Repository` — экспорт рабочего пространства |
| `-workspaceName` | Да | Название рабочего пространства (`Default`) |
| `-destinationPath` | Да | Каталог для сохранения архивов |
| `-webApplicationPath` | Да | Путь к каталогу приложения |
| `-configurationPath` | Да | Путь к каталогу конфигурации |

## Импорт пакетов

Содержимое и метаданные загружаются из `.zip`-архивов (или `.gz`). При импорте выполняются SQL-скрипты пакетов, перегенерация схем, привязка данных.

### .NET Framework

```bat
// Контекст: импорт пакетов из файловой системы в БД. Предусловия: архивы в ожидаемом расположении.
BPMSoft.Tools.WorkspaceConsole.exe ^
  -operation=InstallFromRepository ^
  -workspaceName=Default ^
  -webApplicationPath="{AppRoot}\BPMSoft.WebApp" ^
  -configurationPath="{AppRoot}\BPMSoft.WebApp\BPMSoft.Configuration" ^
  -confRuntimePath="{AppRoot}\BPMSoft.WebApp\conf"
```

### .NET 8

```bash
// Контекст: импорт пакетов на .NET 8. После импорта — перезапуск приложения.
dotnet BPMSoft.Tools.WorkspaceConsole.dll \
  -operation=InstallFromRepository \
  -workspaceName=Default \
  -webApplicationPath="{AppRoot}" \
  -configurationPath="{AppRoot}/BPMSoft.Configuration" \
  -confRuntimePath="{AppRoot}/conf"
```

### Параметры импорта

| Параметр | Обязательный | Описание |
|----------|:----------:|---------|
| `-operation` | Да | `InstallFromRepository` |
| `-workspaceName` | Нет | Если указан — импорт конкретного пакета и его зависимостей; без него — все пакеты |
| `-webApplicationPath` | Да | Путь к каталогу приложения |
| `-configurationPath` | Да | Путь к каталогу конфигурации |
| `-confRuntimePath` | Да | Путь к каталогу `conf` (runtime) |

> После импорта обязательно перезапустите приложение.

## Использование в CI/CD

WorkspaceConsole хорошо интегрируется в автоматизированные pipeline:

```yaml
# Пример шага в CI/CD
- name: Export packages
  run: |
    dotnet BPMSoft.Tools.WorkspaceConsole.dll \
      -operation=SaveDbContent \
      -contentTypes=Repository \
      -workspaceName=Default \
      -destinationPath=$EXPORT_DIR \
      -webApplicationPath=$APP_ROOT \
      -configurationPath=$APP_ROOT/BPMSoft.Configuration \
      -autoExit=true

- name: Import to target
  run: |
    dotnet BPMSoft.Tools.WorkspaceConsole.dll \
      -operation=InstallFromRepository \
      -workspaceName=Default \
      -webApplicationPath=$TARGET_APP_ROOT \
      -configurationPath=$TARGET_APP_ROOT/BPMSoft.Configuration \
      -confRuntimePath=$TARGET_APP_ROOT/conf \
      -autoExit=true
```

## Типичные ошибки

| Ситуация | Причина | Решение |
|----------|---------|---------|
| `Connection refused` | Неверная строка подключения к БД | Проверить `connectionString` в конфиге WorkspaceConsole |
| Пакет не импортируется | Отсутствует зависимость | Установить зависимый пакет первым |
| Данные справочника не перенеслись | Не привязаны к пакету | Привязать через Data Binding в разделе «Конфигурация» |
| Ошибка компиляции после импорта | Конфликт схем | Перекомпилировать: `-operation=RebuildWorkspace` |

## Связанные темы

- [Начало работы с WorkspaceConsole](nachalo-raboty-s-workspaceconsole.md) — настройка и операции.
- [Внешние IDE](../storonnie-intsurmenty/vneshnie-ide.md) — интеграция с IDE.
- [Перенос приложения](../razrabotka-prilozheniya/perenos-prilozheniya.md) — установка из файла.
- [Управление поставками](../upravlenie-postavkami/README.md) — конвейер поставки.
