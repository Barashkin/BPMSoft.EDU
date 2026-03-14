---
title: "Файловый контент пакетов"
description: "Механизм включения произвольных файлов в состав пакета: каталог Files/, descriptor.json, bootstrap.js, режим разработки в ФС."
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Работа с пакетами"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-paketami/faylovyy-kontent-paketov/"
---
*[База знаний](../../INDEX.md) \| **Работа с пакетами***

[↑ К оглавлению](../../INDEX.md)

# Файловый контент пакетов

> **Назначение:** файловый контент — механизм включения произвольных файлов (JavaScript-модули, CSS/LESS, статические ресурсы, скомпилированные библиотеки) в состав пакета; файлы размещаются в каталоге `Files/` и доступны по URL через `BPMSoft.getFileContentUrl()`.

Файловый контент — механизм включения произвольных файлов (JavaScript-модули, CSS/LESS, статические ресурсы, скомпилированные библиотеки) в состав пакета BPMSoft. Файлы размещаются в каталоге `Files/` пакета и доступны по URL через метод `BPMSoft.getFileContentUrl()`.

## Каталог Files/

Каталог `Files/` входит в стандартную структуру пакета в файловой системе:

```
[ИмяПакета]/
├── Assemblies/
├── Data/
├── Files/                    ← файловый контент
│   ├── descriptor.json       ← регистрация bootstrap
│   ├── src/
│   │   └── js/
│   │       ├── bootstrap.js  ← точка входа (require.config)
│   │       ├── *.js          ← клиентские модули
│   │       └── *.ts          ← TypeScript-исходники
│   └── Bin/
│       └── [ИмяПакета].dll   ← для пакета-проекта
├── Resources/
├── Schemas/
├── SqlScripts/
└── descriptor.json           ← метаданные пакета
```

## descriptor.json файлового контента

Файл `Files/descriptor.json` (не путать с корневым `descriptor.json` пакета) регистрирует точку входа — скрипт `bootstrap.js`, который выполняется при загрузке приложения:

```json
{
    "bootstraps": [
        "src/js/bootstrap.js"
    ]
}
```

## bootstrap.js — регистрация AMD-модулей

Файл `bootstrap.js` вызывает `require.config()` для регистрации путей к клиентским модулям пакета. Метод `BPMSoft.getFileContentUrl(packageName, relativePath)` возвращает URL файла из файлового контента:

```javascript
(function() {
    require.config({
        paths: {
            "MyModule": BPMSoft.getFileContentUrl("MyPackage", "src/js/MyModule.js")
        }
    });
})();
```

После регистрации модуль `MyModule` доступен как AMD-зависимость в любой клиентской схеме:

```javascript
define("SomePageV2", ["MyModule"], function(MyModule) {
    return { /* ... */ };
});
```

## Режим разработки в файловой системе

Для работы с файловым контентом необходимо активировать режим разработки в ФС. В этом режиме изменения в `Files/` автоматически подхватываются при перезагрузке страницы (для JS) или при компиляции (для серверных файлов).

Синхронизация файлового контента с конфигурацией:
1. Разместить файлы в `Files/` каталога пакета.
2. «Управление конфигурацией» → **«Обновить пакеты из файловой системы»**.
3. При необходимости — **«Перекомпилировать все»**.

См. [Внешние IDE](../storonnie-intsurmenty/vneshnie-ide.md).

## Типичные сценарии использования

| Сценарий | Размещение | Подключение |
|----------|------------|-------------|
| TypeScript-модуль | `Files/src/js/*.ts` → `*.js` (после `tsc`) | `bootstrap.js` + AMD `define` |
| JavaScript-утилита | `Files/src/js/*.js` | `bootstrap.js` + AMD `define` |
| CSS/LESS-стили | `Files/src/css/*.css` | Ссылка через `getFileContentUrl` |
| Статические ресурсы (изображения, шрифты) | `Files/` | URL через `getFileContentUrl` |
| Скомпилированная DLL (пакет-проект) | `Files/Bin/[Имя].dll` | Автоматически при запуске приложения |

## Связанные темы

- [Общие принципы работы с пакетами](./obshchie-printsipy-raboty-s-paketami.md)
- [Использовать TypeScript при разработке клиентской функциональности](./ispolzovat-typescript-pri-razrabotke-klientskoy-funktsionalnosti.md)
- [Локализовать файловый контент с помощью конфигурационных ресурсов](./lokalizovat-faylovyy-kontent-s-pomoshchyu-konfiguratsionnykh-resursov.md)
- [Пакет-проект](./paket-proekt.md)
