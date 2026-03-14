---
title: "Начало работы с WorkspaceConsole"
description: "Настройка и основные операции CLI WorkspaceConsole: компиляция, экспорт/импорт пакетов."
keywords: [WorkspaceConsole, CLI, пакеты, компиляция, connectionString]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "WorkspaceConsole"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/workspaceconsole/nachalo-raboty-s-workspaceconsole/"
---

*[База знаний](../../INDEX.md)*

[↑ К оглавлению](../../INDEX.md)

# Начало работы с WorkspaceConsole

> **Назначение:** настройка и использование CLI-утилиты для операций с пакетами, компиляцией конфигурации и рабочими пространствами; работа напрямую с БД без веб-интерфейса.

## Расположение

| Runtime | Путь | Исполняемый файл |
|---------|------|-----------------|
| .NET Framework | `{AppRoot}\BPMSoft.WebApp\DesktopBin\WorkspaceConsole\` | `BPMSoft.Tools.WorkspaceConsole.exe` |
| .NET 8 | `{AppRoot}\WorkspaceConsole\` | `dotnet BPMSoft.Tools.WorkspaceConsole.dll` |

> Для облачного развёртывания WorkspaceConsole недоступна напрямую — обратитесь в поддержку.

## Настройка

### 1. Строка подключения к БД

Конфигурационный файл утилиты (`*.exe.config` или `*.dll.config`) содержит блок подключения:

```xml
<BPMSoft>
  <db>
    <general connectionStringName="db" securityEngineType="..." ... />
  </db>
  <connectionStrings>
    <add name="db" connectionString="Data Source={Server};
      Initial Catalog={DBName};
      Persist Security Info=True;
      MultipleActiveResultSets=True;
      Integrated Security=true;
      Pooling=true;
      Max Pool Size=100" />
  </connectionStrings>
</BPMSoft>
```

Значение `connectionStringName` в `<general>` должно совпадать с `name` в `<connectionStrings>`. Строка подключения должна указывать на ту же БД, что и `ConnectionStrings.config` приложения.

### 2. Загрузка из удалённых источников

```xml
<loadFromRemoteSources enabled="true" />
```

### 3. Режим файловой системы (опционально)

Для работы с РФС (см. [Внешние IDE](../storonnie-intsurmenty/vneshnie-ide.md)):

```xml
<fileDesignMode enabled="true" />
```

### 4. Инкрементальная компиляция (опционально)

Для разделения конфигурации на независимые сборки (ускорение компиляции):

```xml
<add key="CompileByManagerDependencies" value="true" />
```

> Эта настройка должна быть включена **и** в конфиге WorkspaceConsole, **и** в `Web.config` приложения.

## Основные операции

| Операция | Назначение |
|----------|-----------|
| `BuildWorkspace` | Инкрементальная компиляция (только изменённые модули) |
| `RebuildWorkspace` | Полная перекомпиляция конфигурации |
| `UpdateWorkspaceSolution` | Обновление solution из БД |
| `SaveDbContent` | Экспорт пакетов из БД в файловую систему (.gz) |
| `InstallFromRepository` | Импорт пакетов из файловой системы в БД |
| `ExecuteScript` | Запуск пользовательского C#-кода (`IExecutor`) |

### Формат вызова

**.NET Framework:**

```bat
// Контекст: типовой вызов операции. Подставить -operation и пути.
BPMSoft.Tools.WorkspaceConsole.exe
  -operation={Operation}
  -workspaceName=Default
  -webApplicationPath="{AppRoot}\BPMSoft.WebApp"
  -confRuntimeParentDirectory="{AppRoot}\BPMSoft.WebApp"
```

**.NET 8:**

```bash
dotnet BPMSoft.Tools.WorkspaceConsole.dll
  -operation={Operation}
  -workspaceName=Default
  -webApplicationPath="{AppRoot}"
  -confRuntimeParentDirectory="{AppRoot}"
```

> Команды удобно оформлять в `.bat` / `.cmd` / `.sh` файлы для повторного использования и интеграции в CI/CD.

## Общие параметры

| Параметр | Описание |
|----------|---------|
| `-operation` | Выполняемая операция (обязательный) |
| `-workspaceName` | Название рабочего пространства (обычно `Default`) |
| `-webApplicationPath` | Путь к каталогу приложения |
| `-configurationPath` | Путь к каталогу конфигурации (`..\BPMSoft.Configuration`) |
| `-confRuntimeParentDirectory` | Путь к каталогу WebApp (для .NET Framework — `BPMSoft.WebApp`) |
| `-confRuntimePath` | Путь к каталогу `conf` (runtime-конфигурация) |
| `-destinationPath` | Путь для сохранения экспортированных пакетов |
| `-filename` | Путь к DLL (для `ExecuteScript`) |
| `-typeName` | Полное имя класса `IExecutor` (для `ExecuteScript`) |
| `-autoExit` | Автозавершение после выполнения (`true`/`false`) |
| `-logPath` | Каталог для логов |

## Локализация

В конфиге WorkspaceConsole, блок `generalSettings`:

```xml
<resources>
  <generalSettings resourceDirectory="" primaryCulture="ru-RU" />
</resources>
```

Допустимые значения: `ru-RU`, `en-US`. Значение должно совпадать с системной настройкой `PrimaryCulture` в приложении — иначе интерфейс будет частично на разных языках.

## Связанные темы

- [Управление поставками](upravlenie-postavkami-v-workspaceconsole.md) — экспорт/импорт пакетов.
- [Внешние IDE](../storonnie-intsurmenty/vneshnie-ide.md) — режим файловой системы (РФС).
- [C# в пользовательском проекте](../storonnie-intsurmenty/razrabotka-c-koda-v-polzovatelskom-proekte.md) — ExecuteScript.
