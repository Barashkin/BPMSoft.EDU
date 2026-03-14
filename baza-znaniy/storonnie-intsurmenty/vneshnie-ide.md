---
title: "Внешние IDE"
description: "Разработка во внешних IDE: режим разработки в файловой системе (РФС), WorkspaceConsole, отладка в Visual Studio, конфигурационный и пользовательский проекты."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Сторонние инструменты"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/storonnie-intsurmenty/vneshnie-ide/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Сторонние инструменты***

[↑ К оглавлению](../../INDEX.md)

# Внешние IDE

> **Назначение:** разработка в BPMSoft возможна не только через встроенную IDE (раздел «Конфигурация»), но и через внешние среды (Visual Studio, VS Code, Rider и др.) — полноценная отладка, автодополнение, рефакторинг и интеграция с системами контроля версий.

## Режим разработки в файловой системе (РФС)

РФС позволяет выгружать пакеты из БД в файловую систему, редактировать код внешними IDE и загружать обратно.

### Включение РФС

Отредактируйте конфигурационный файл:
- **.NET Framework** → `Web.config`
- **.NET 8** → `BPMSoft.WebHost.dll.config`

```xml
<fileDesignMode enabled="true" />
<add key="UseStaticFileContent" value="false" />
```

`UseStaticFileContent=false` обязателен — РФС несовместим с предварительно сгенерированным статическим контентом.

После изменения: Конфигурация → Действия → «Перекомпилировать все».

### Каталоги пакетов

| Runtime | Путь |
|---------|------|
| .NET 8 | `{AppRoot}\BPMSoft.Configuration\Pkg` |
| .NET Framework | `{AppRoot}\BPMSoft.WebApp\BPMSoft.Configuration\Pkg` |

> Предоставьте пользователю пула IIS полный доступ к каталогу `BPMSoft.Configuration`.

### Особенности РФС

| Тип схемы | Поведение при выгрузке/загрузке |
|-----------|-------------------------------|
| **Исходный код**, **Клиентский модуль** | Работают из файловой системы; ресурсы выгружаются вместе со схемой |
| Прочие элементы (EntitySchema, процессы и др.) | При выгрузке: БД → ФС (замена). При загрузке: ФС → БД (замена) |

> Отключайте РФС перед установкой пакетов через «Установка и удаление приложений».

При включённом РФС доступны действия:
- «Выгрузить пакеты в файловую систему»
- «Обновить пакеты из файловой системы»

Включённый РФС также открывает возможность использования [Git](../obshchie-printsipy-razrabotki/kontrol-versiy-v-git.md).

## Рабочий процесс

### Серверный код (C#)

1. Создайте схему «Исходный код» во встроенной IDE.
2. Выгрузите пакеты в ФС.
3. Откройте solution `BPMSoft.Configuration.sln` в Visual Studio.
4. Отредактируйте код.
5. Скомпилируйте через WorkspaceConsole (Build/Rebuild Workspace).

> Обновление пакетов из ФС для C#-схем не требуется — достаточно перекомпиляции.

### Клиентский код (JavaScript)

1. Создайте клиентскую схему во встроенной IDE.
2. Выгрузите пакеты в ФС.
3. Откройте файл в VS Code / WebStorm / любом редакторе.
4. Отредактируйте и сохраните.
5. Очистите кэш браузера (Ctrl+Shift+R) — изменения применятся без загрузки из ФС.

## WorkspaceConsole

Утилита командной строки для компиляции конфигурации без использования встроенной IDE. Расположение:

```
{AppRoot}\BPMSoft.WebApp\DesktopBin\WorkspaceConsole\
```

### Настройка

1. В `BPMSoft.Tools.WorkspaceConsole.exe.config`:

```xml
<fileDesignMode enabled="true" />
<add key="CompileByManagerDependencies" value="true" />
```

2. Ту же настройку `CompileByManagerDependencies` установите и в `Web.config` — это включает инкрементальную компиляцию по зависимостям пакетов.

3. Скорректируйте строку подключения к БД — значение `name` в `ConnectionString.config` должно совпадать с `connectionStringName` в конфиге WorkspaceConsole.

4. Включите `loadFromRemoteSources`:

```xml
<loadFromRemoteSources enabled="true" />
```

5. Запустите `PrepareWorkspaceConsole.x64.bat` (или x86) для копирования необходимых файлов.

### Интеграция с Visual Studio

Tools → External Tools → добавьте команды:

| Команда | Операция | Назначение |
|---------|----------|-----------|
| **Build Workspace** | `--operation=BuildWorkspace` | Инкрементальная компиляция (только изменённые модули) |
| **Rebuild Workspace** | `--operation=RebuildWorkspace` | Полная перекомпиляция |
| **Update Workspace** | `--operation=UpdateWorkspaceSolution` | Загрузка изменений из БД в solution |

Общий формат аргументов:

```
--operation={Op} --workspaceName=Default
--webApplicationPath="{AppRoot}\BPMSoft.WebApp"
--confRuntimeParentDirectory="{AppRoot}\BPMSoft.WebApp"
```

Установите флаг **«Use Output window»** для каждой команды.

### Преимущества WorkspaceConsole vs встроенный компилятор

- **Инкрементальная компиляция** — только изменённые модули (при `CompileByManagerDependencies=true`)
- **Не требует отключения от IIS** и выхода из режима отладки
- **Интеграция в CI/CD** через командную строку

### Компиляция при горизонтальном масштабировании

При кластерном развёртывании перекомпиляцию необходимо выполнять на **каждом экземпляре**. Рекомендуется отключать ноду от балансировщика на время компиляции.

Подробнее: [Горизонтальное масштабирование](../nastroyka-dopolnitelnykh-parametrov-i-integratsiy/gorizontalnoe-masshtabirovanie.md).

## Настройка отладки в Visual Studio

Откройте Debug → Options и настройте:

| Опция | Значение | Причина |
|-------|---------|---------|
| **Enable Just My Code** | Вкл. | Отладчик не заходит в код ядра |
| **Suppress JIT optimization on module load** | Вкл. | Корректная работа breakpoint'ов |
| **Enable Edit and Continue / Hot Reload** | Выкл. | После компиляции приложение перезапускается автоматически |

> Запускайте Visual Studio **от имени администратора** для подключения к процессу IIS.

См. [Отладка back-end](../servernaya-razrabotka/otladka-back-end.md).

## Два подхода к серверной разработке

| Критерий | Конфигурационный проект | Пользовательский проект |
|----------|------------------------|------------------------|
| **Solution** | `BPMSoft.Configuration.sln` (поставляется с платформой) | Собственная библиотека классов |
| **Среда** | Только on-site | On-site и cloud (через WorkspaceConsole) |
| **Скорость компиляции** | Медленнее (вся `BPMSoft.Configuration.dll`) | Быстрее (только ваша DLL) |
| **Отладка** | Attach to IIS process | Запуск через WorkspaceConsole (`-operation=ExecuteScript`) |
| **Ограничения** | Один solution на всю конфигурацию | Ручное подключение зависимостей ядра |
| **CI/CD** | Ограничено | Полноценная интеграция |

См. [C# в конфигурационном проекте](./razrabotka-c-koda-v-konfiguratsionnom-proekt.md), [C# в пользовательском проекте](./razrabotka-c-koda-v-polzovatelskom-proekte.md), [Клиентский код](./razrabotka-klientskogo-koda.md).

## Связанные темы

- [Контроль версий в Git](../obshchie-printsipy-razrabotki/kontrol-versiy-v-git.md)
- [Принципы разработки в IDE системы](../vstroennye-instrumenty/printsipy-razrabotki-v-ide-sistemy.md)
- [Управление поставками в WorkspaceConsole](../workspaceconsole/upravlenie-postavkami-v-workspaceconsole.md)
