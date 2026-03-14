---
title: "Копирование иерархических данных"
description: "Копирование записи со связанными деталями через HierarchyDataCopyingService и контроллеры."
keywords: [копирование, иерархия, HierarchyDataCopyingService, HierarchyDataStructure]
related_classes: [HierarchyDataCopyingService, IHierarchyDataStructureObtainer]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Операции с данными (back-end)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/operatsii-s-dannymi-back-end/kopirovanie-ierarkhicheskikh-dannykh/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Операции с данными (back-end)***

[↑ К оглавлению](../../INDEX.md)

# Копирование иерархических данных

> **Назначение:** создание полной копии записи вместе со связанными записями (деталями). Реализовано по паттерну Service → Controller → Obtainer → DataStructure → MappingHandler. Права доступа проверяются.

> Для пользовательского раздела механизм копирования необходимо реализовать явно — «из коробки» он работает только для разделов с готовой реализацией (например, «Продукты»).

## Архитектура

| Компонент | Класс / Интерфейс | Назначение |
|-----------|-------------------|-----------|
| **Service** | `HierarchyDataCopyingService` | WCF-сервис для вызова копирования с клиента |
| **Obtainer** | `IHierarchyDataStructureObtainer`, `BaseHierarchyDataStructureObtainer` | Описание структуры записи и связанных таблиц |
| **Controller** | `IHierarchyDataCopyingController`, `HierarchyDataCopyingController` | Оркестрация: получение структуры → копирование записей |
| **DataStructure** | `HierarchyDataStructure` | Унифицированное представление иерархической структуры |
| **MappingHandler** | `IEntityCollectionMappingHandler`, `EntityCollectionMappingHandler` | Маппинг и трансформация данных при копировании |

![Диаграмма классов](../../media/upload/hw9g1ho5spaj99c75ej2qg4eyjgh8efi.svg)

## HierarchyDataStructure

```csharp
public class HierarchyDataStructure
{
    public string SchemaName;
    public List<string> Columns;
    public string ParentColumnName;              // FK на родительскую таблицу (null для корневой)
    public List<HierarchyDataStructure> Structures; // дочерние структуры
    public HierarchyDataStructureFilterGroup Filters;
}
```

Рекурсивная структура: каждый узел описывает таблицу и её колонки, `Structures` содержит дочерние таблицы (детали), `ParentColumnName` указывает имя колонки внешнего ключа в дочерней таблице.

## Алгоритм

1. Сервис вызывает `Controller.CopyRecord(schemaName, recordId)`.
2. Контроллер запрашивает у Obtainer структуру (`HierarchyDataStructure`) для указанной схемы.
3. Контроллер рекурсивно обходит дерево структур — копирует корневую запись, затем дочерние записи с подстановкой нового `Id` родителя.

Унифицированное представление `HierarchyDataStructure` позволяет добавлять новые связанные таблицы без изменения кода контроллера.

## Реализация для пользовательского раздела

### 1. Obtainer — описание структуры

Создайте класс `{EntityName}HierarchyDataStructureObtainer`, унаследованный от `BaseHierarchyDataStructureObtainer` или `IHierarchyDataStructureObtainer`:

```csharp
public class MyEntityHierarchyDataStructureObtainer : BaseHierarchyDataStructureObtainer
{
    public override HierarchyDataStructure ObtainStructure(string schemaName)
    {
        return new HierarchyDataStructure {
            SchemaName = "MyEntity",
            Columns = new List<string> { "Name", "StatusId", "TypeId" },
            Structures = new List<HierarchyDataStructure> {
                new HierarchyDataStructure {
                    SchemaName = "MyEntityDetail",
                    Columns = new List<string> { "Name", "Amount", "MyEntityId" },
                    ParentColumnName = "MyEntityId"
                }
            }
        };
    }
}
```

### 2. Controller (опционально)

Если стандартная логика `HierarchyDataCopyingController` не подходит, реализуйте `IHierarchyDataCopyingController`:

```csharp
public class MyEntityHierarchyDataController : IHierarchyDataCopyingController
{
    public Guid CopyRecord(string schemaName, Guid recordId)
    {
        // Кастомная логика копирования
    }
}
```

### 3. MappingHandler (опционально)

Для трансформации данных при копировании реализуйте `IEntityCollectionMappingHandler`.

> При создании объектов через `ClassFactory.Get<IInterface>()` пользовательская реализация автоматически замещает базовую. См. [Замещение конфигурационных элементов](../zameshchenie-konfiguratsionnykh-elementov/zameshchenie-konfiguratsionnykh-elementov.md).

## Вызов копирования

### С клиента

```javascript
callCopyRecordService: function() {
    this.showBodyMask();
    var config = this.getCopyRecordConfig();
    this.callService(config, this.copyRecordServiceCallback, this);
}
```

### С сервера

```csharp
var copyController = ClassFactory.Get<IHierarchyDataCopyingController>(
    new ConstructorArgument("userConnection", UserConnection));
Guid newRecordId = copyController.CopyRecord(schemaName, recordId);
```

### Через MappingHandler

```csharp
var mappingHandler = ClassFactory.Get<IEntityCollectionMappingHandler>(
    new ConstructorArgument("userConnection", UserConnection));
// Вызов CopyItems с необходимыми аргументами
```

### Получение структуры

```csharp
var obtainer = ClassFactory.Get<HierarchyDataStructureObtainerContext>(
    new ConstructorArgument("userConnection", UserConnection));
HierarchyDataStructure structure = obtainer.ObtainStructure(schemaName);
```

## Связанные темы

- [Сопоставление данных](sopostavlenie-dannykh.md)
- [Замещение конфигурационных элементов](../zameshchenie-konfiguratsionnykh-elementov/zameshchenie-konfiguratsionnykh-elementov.md)
