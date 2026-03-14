---
title: "Импортирование пакета в базу данных"
description: "Импорт пакета в БД через WorkspaceConsole: операция InstallFromRepository, параметры, CI/CD."
keywords: [WorkspaceConsole, импорт, InstallFromRepository, пакет, CI/CD]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Управление поставками"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/upravlenie-postavkami/importirovat-paket-v-bazu-dannykh/?version=1.9"
---

# Импорт пакета через WorkspaceConsole

> **Назначение:** установка пакета из *.gz в базу данных через CLI WorkspaceConsole для On-site и CI/CD; описание операции InstallFromRepository и BuildConfiguration.

Предварительная настройка: [Начало работы с WorkspaceConsole](../workspaceconsole/nachalo-raboty-s-workspaceconsole.md).

> **Примечание.** Начиная с версии 1.4 рекомендуется утилита **UBS**. См. [Начало работы с UBS](../konsolnaya-utilita-dlya-raboty-s-paketami/nachalo-raboty-s-ubs.md).

## Операция InstallFromRepository

Команда для импорта пакета (пример для пакета **BpmDataManager** в workspace **Default**):

```bat
// Контекст: импорт пакета BpmDataManager из каталога в БД.
// Предусловия: WorkspaceConsole настроен, *.gz в sourcePath, пути к приложению указаны.
BPMSoft.Tools.WorkspaceConsole.exe ^
  -operation=InstallFromRepository ^
  -packageName=BpmDataManager ^
  -workspaceName=Default ^
  -sourcePath=C:\SavedPackages ^
  -destinationPath=C:\TempPackages ^
  -skipConstraints=false ^
  -skipValidateActions=true ^
  -regenerateSchemaSources=true ^
  -updateDBStructure=true ^
  -updateSystemDBStructure=true ^
  -installPackageSqlScript=true ^
  -installPackageData=true ^
  -continueIfError=true ^
  -webApplicationPath=C:\Apps\SalesMarketingService_1.2 ^
  -confRuntimeParentDirectory=C:\Apps\SalesMarketingService_1.2\BPMSoft.WebApp ^
  -logPath=C:\Logs
// Результат: пакет установлен в workspace; при необходимости выполнить BuildConfiguration.
```

### Параметры

| Параметр | Описание |
|----------|---------|
| `operation` | Тип операции (`InstallFromRepository`) |
| `packageName` | Имя пакета для установки |
| `workspaceName` | Рабочее пространство (по умолчанию `Default`) |
| `sourcePath` | Каталог с *.gz-архивом пакета |
| `destinationPath` | Каталог для распаковки |
| `skipConstraints` | Пропустить создание FK. `false` — создать внешние ключи |
| `skipValidateActions` | Пропустить валидацию индексов при обновлении структуры БД |
| `regenerateSchemaSources` | Перегенерировать исходный код схем после импорта |
| `updateDBStructure` | Обновить структуру БД после импорта |
| `updateSystemDBStructure` | Обновить системные таблицы БД перед импортом |
| `installPackageSqlScript` | Выполнить SQL-скрипты пакета |
| `installPackageData` | Установить привязанные данные (Data) |
| `continueIfError` | Продолжить при ошибке (`true` — не прерывать) |
| `webApplicationPath` | Путь к корневой папке приложения (для `ConnectionString.config`) |
| `confRuntimeParentDirectory` | Путь к каталогу с папкой `conf` (`..\BPMSoft.WebApp`) |
| `logPath` | Каталог для лог-файла операции |

![Выполнение операции импорта](../../media/upload/cxt2l54dx5nf8wbbvtue0db1bqz2arls.png)

После завершения проверьте наличие пакета в разделе «Управление конфигурацией»:

![Импортированный пакет](../../media/upload/hpm4h0p0r6aiph8rdh1dsre9xagbyzhb.png)

## Генерация статического контента

После импорта выполните `BuildConfiguration` для генерации статического контента в файловую систему:

```bat
// Контекст: генерация статического контента после импорта пакета.
// Предусловия: пакет уже установлен (InstallFromRepository).
BPMSoft.Tools.WorkspaceConsole.exe ^
  -operation=BuildConfiguration ^
  -workspaceName=Default ^
  -destinationPath=C:\Apps\SalesMarketingService_1.2\BPMSoft.WebApp ^
  -webApplicationPath=C:\Apps\SalesMarketingService_1.2 ^
  -confRuntimeParentDirectory=C:\Apps\SalesMarketingService_1.2\BPMSoft.WebApp ^
  -logPath=C:\Logs
// Результат: контент сгенерирован в destinationPath.
```

![Генерация статического контента](../../media/upload/2xjs9699qodm2rybxiwgntlzctooxghx.png)

## CI/CD интеграция

Для автоматизации поставок через CI/CD рекомендуется оформить команды в `.bat` / `.cmd` файлы и включить их в pipeline. Типичный сценарий:

1. `InstallFromRepository` — установка пакета
2. `BuildConfiguration` — генерация контента
3. Перезапуск IIS / Kestrel

## Связанные темы

- [WorkspaceConsole для управления поставками](../workspaceconsole/upravlenie-postavkami-v-workspaceconsole.md) — обзор операций.
- [Экспорт пакетов из БД](./eksportirovat-pakety-iz-bazy-dannykh.md) — операция SaveDBContent.
- [UBS](../konsolnaya-utilita-dlya-raboty-s-paketami/nachalo-raboty-s-ubs.md) — рекомендуемая альтернатива.
