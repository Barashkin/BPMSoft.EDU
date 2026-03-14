---
title: "Разработка C# кода в пользовательском проекте"
description: "Отдельная библиотека классов для серверной логики вне конфигурационного solution: IExecutor, WorkspaceConsole, отладка, CI/CD."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Сторонние инструменты"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/storonnie-intsurmenty/razrabotka-c-koda-v-polzovatelskom-proekte/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Сторонние инструменты***

[↑ К оглавлению](../../INDEX.md)

# Разработка C# кода в пользовательском проекте

> **Назначение:** пользовательский проект — отдельная библиотека классов (.NET) для разработки серверной логики вне конфигурационного solution; код выполняется через WorkspaceConsole с интерфейсом IExecutor; подходит для on-site и cloud, быстрой компиляции и CI/CD.

## Сравнение с конфигурационным проектом

| Критерий | Конфигурационный | Пользовательский |
|----------|-----------------|-----------------|
| Среда | Только on-site | On-site + cloud |
| Скорость компиляции | Медленная (вся конфигурация) | Быстрая (только ваша DLL) |
| Автодополнение | Полное (все схемы в solution) | Ограниченное (только подключённые сборки) |
| CI/CD | Ограниченно | Полноценно |

## Предусловия

- Настроен WorkspaceConsole: [Внешние IDE](./vneshnie-ide.md).
- Строка подключения к БД в `BPMSoft.Tools.WorkspaceConsole.exe.config` указывает на нужную базу.

## Создание проекта

1. Visual Studio → «Создание проекта» → **Библиотека классов**:
   - .NET Framework 4.7.2 — для приложения на .NET Framework
   - .NET 8 — для приложения на .NET 8

2. Добавьте ссылки на сборки ядра BPMSoft из каталога WorkspaceConsole:

```
{AppRoot}\BPMSoft.WebApp\DesktopBin\WorkspaceConsole\
```

Минимальный набор: `BPMSoft.Core.dll`, `BPMSoft.Common.dll`, `BPMSoft.Configuration.dll` (при необходимости — дополнительные сборки).

3. Настройте Debug-профиль: вкладка Debug → «Запуск внешней программы» → путь к `BPMSoft.Tools.WorkspaceConsole.exe`.

4. Укажите аргументы командной строки:

```
-filename="{ProjectBinDir}\{YourDll}.dll"
-typeName={Namespace}.{ClassName}
-operation=ExecuteScript
-workspaceName=Default
-configurationPath="{AppRoot}\BPMSoft.WebApp\BPMSoft.Configuration"
-confRuntimeParentDirectory="{AppRoot}\BPMSoft.WebApp"
-autoExit=true
```

| Параметр | Назначение |
|----------|-----------|
| `-filename` | Путь к скомпилированной DLL |
| `-typeName` | Полное имя класса (с namespace), реализующего `IExecutor` |
| `-operation` | `ExecuteScript` — выполнение пользовательского кода |
| `-configurationPath` | Путь к каталогу конфигурации |
| `-confRuntimeParentDirectory` | Путь к каталогу WebApp |
| `-autoExit` | Автозавершение WorkspaceConsole после выполнения |
| `-logPath` | (опционально) Каталог для логов |

Полный список: [Параметры WorkspaceConsole](../workspaceconsole/upravlenie-postavkami-v-workspaceconsole.md).

## Реализация

Класс должен реализовать интерфейс `BPMSoft.Core.IExecutor`. Имя класса (с namespace) должно совпадать с `-typeName`.

```csharp
namespace BpmCustomServerLogic
{
    using System;
    using BPMSoft.Core;
    using BPMSoft.Core.Entities;
    using BPMSoft.Core.Configuration;

    public class BpmContactCreator : IExecutor
    {
        private const int ContactCount = 10;

        public void Execute(UserConnection userConnection)
        {
            var loader = new FileSystemWorkspaceAssemblyLoader();
            userConnection.Workspace.WorkspaceAssembly =
                loader.LoadAssemblyToWorkspace(userConnection.Workspace);

            for (var i = 0; i < ContactCount; i++)
            {
                var contact = new Contact(userConnection);
                contact.SetColumnValue("Name", $"Контакт {i}");
                contact.SetDefColumnValues();
                contact.Save(false);
            }

            Console.WriteLine($"{ContactCount} контактов создано");
        }
    }
}
```

### Ключевые моменты

- `FileSystemWorkspaceAssemblyLoader` — загружает сборку рабочего пространства для доступа к сгенерированным классам (например, `Contact`).
- `SetDefColumnValues()` — заполняет системные колонки значениями по умолчанию (`CreatedBy`, `ModifiedBy` и др.).
- `Save(false)` — `false` означает сохранение без проверки прав (полезно для массовых операций в скриптах).

## Запуск и отладка

- **F5** — запускает WorkspaceConsole с указанными аргументами, выполняет `Execute()`.
- Breakpoint'ы работают — Visual Studio подключается к процессу WorkspaceConsole.
- Результат виден в консоли и в приложении (в данном примере — в разделе «Контакты»).

## Когда использовать

- Прототипирование серверной логики без привязки к конфигурационному solution.
- Массовые операции с данными (миграции, импорт, очистка).
- Отладка изолированных модулей.
- CI/CD pipeline (WorkspaceConsole вызывается из командной строки).

## Связанные темы

- [Внешние IDE](./vneshnie-ide.md)
- [C# в конфигурационном проекте](./razrabotka-c-koda-v-konfiguratsionnom-proekt.md)
- [Параметры WorkspaceConsole](../workspaceconsole/upravlenie-postavkami-v-workspaceconsole.md)
