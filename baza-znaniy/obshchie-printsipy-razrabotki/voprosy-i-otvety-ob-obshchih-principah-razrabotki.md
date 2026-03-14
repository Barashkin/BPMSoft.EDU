---
title: "Вопросы и ответы об общих принципах разработки"
description: "Типичные проблемы и решения при миграции на .NET 8, различие UID колонки в метаданных и БД."
keywords: [миграция, .NET 8, BinaryFormatter, NuGet, UId]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Общие принципы разработки"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/obshchie-printsipy-razrabotki/voprosy-i-otvety-ob-obshchih-principah-razrabotki/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Общие принципы разработки***

[↑ К оглавлению](../../INDEX.md)

# Вопросы и ответы об общих принципах разработки

> **Назначение:** ответы на типовые вопросы по миграции на .NET 8 и по работе метаданных (UId колонки).

## Миграция на .NET 8: типичные проблемы и решения

### BinaryFormatter отключён

В .NET 8 `BinaryFormatter` [отключён по умолчанию](https://learn.microsoft.com/ru-ru/dotnet/core/compatibility/serialization/8.0/binaryformatter-disabled). Рекомендуемый подход — мигрировать на альтернативный сериализатор ([руководство по выбору](https://learn.microsoft.com/ru-ru/dotnet/standard/serialization/binaryformatter-migration-guide/choose-a-serializer)).

Если миграция невозможна, временный workaround — добавить в `.csproj`:

```xml
<EnableUnsafeBinaryFormatterSerialization>true</EnableUnsafeBinaryFormatterSerialization>
```

> **Внимание.** Это снижает безопасность — `BinaryFormatter` уязвим к атакам десериализации.

### Warnings → Errors

Начиная с .NET 5, ряд предупреждений повышен до ошибок компиляции. Если устранить причину невозможно:

```xml
<TreatWarningsAsErrors>false</TreatWarningsAsErrors>
```

> Предпочтительнее подавлять конкретные предупреждения через `<NoWarn>CS0618;CS0612</NoWarn>`, а не отключать глобально.

### Несовместимость NuGet-пакетов

Часть пакетов может не поддерживать .NET 8 из-за изменений в API. Обновите зависимости до актуальных версий через NuGet Package Manager. Проверяйте совместимость в описании пакета на nuget.org (вкладка «Frameworks»).

### Директивы препроцессора

Замените привязку к конкретному TFM (например, `NETCOREAPP`) на универсальные проверки:

```csharp
#if !NETFRAMEWORK
// Код для .NET (Core) и .NET Standard
#endif
```

`!NETFRAMEWORK` покрывает как .NET 5+, так и .NET Standard.

### Обновление SDK

Для .NET 8 обязательна установка SDK 8.x. Проверка: `dotnet --version`.

### Изменение перечислителя JArray

В .NET 8 тип перечислителя `JArray` изменён на `SZGenericArrayEnumerator<JToken>`, что вызывает ошибки при проверке `null` в `Current`. Решение — явно использовать `List<JToken>.GetEnumerator()`:

```csharp
IEnumerator<JToken> enumerator;
switch (token.Type)
{
    case JTokenType.Object:
        enumerator = ((JObject)container).Properties().GetEnumerator();
        break;
    case JTokenType.Array:
        enumerator = container.ToList().GetEnumerator();
        break;
    default:
        enumerator = container.Children().GetEnumerator();
        break;
    }
```

### Проблемы с GZipStream

В .NET 8 возможны ошибки при работе с `System.IO.Compression.GZipStream`. Альтернатива — `GZipInputStream` из пакета [SharpZipLib](https://icsharpcode.github.io/SharpZipLib/help/api/ICSharpCode.SharpZipLib.GZip.GZipInputStream.html).

### Ошибка CS1705 (System.Collections.Immutable)

Возникает при конфликте версий `System.Collections.Immutable` и `System.Runtime`.

Решение:
1. Скачайте пакет [System.Collections.Immutable 8.0.0](https://www.nuget.org/packages/System.Collections.Immutable/8.0.0) (.nupkg).
2. Переименуйте в `.zip`, распакуйте.
3. Из `lib/netstandard2.0/` скопируйте `System.Collections.Immutable.dll` в папку `ref` в корне приложения, заменив существующую.

### Аналогичные ошибки CS1705 при компиляции пакетов

При любой ошибке CS1705 алгоритм тот же: найдите проблемную сборку на nuget.org, скачайте нужную версию, извлеките DLL из `netstandard2.0` и замените в папке `ref`.

> Если перечисленные решения не помогают — обратитесь в техническую поддержку BPMSoft.

## Различие UID колонки в метаданных и в БД

`UId` колонки в свойствах объекта (метаданные схемы) может не совпадать с `UId` в таблице `SysSchemaColumn` в БД. **Не пытайтесь синхронизировать эти значения вручную** — это приведёт к некорректной работе системы. Расхождение является штатным поведением платформы.

## Связанные темы

- [Работа с базой данных](rabota-s-bazoy-dannykh.md)
- [Контроль версий в Git](kontrol-versiy-v-git.md)
- [Оглавление документации](../../INDEX.md)
