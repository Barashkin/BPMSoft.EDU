---
title: "Автоматическая привязка данных"
description: "Привязка записей и связанных сущностей к пакету через Schema Data Binding (SchemaDataBindingService)."
keywords: [привязка данных, SchemaDataBindingService, SchemaDataBindingStructure]
related_classes: [SchemaDataBindingService, IDataBindingController]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Операции с данными (back-end)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/operatsii-s-dannymi-back-end/avtomaticheskaya-privyazka-dannykh/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Операции с данными (back-end)***

[↑ К оглавлению](../../INDEX.md)

# Автоматическая привязка данных

> **Назначение:** механизм Schema Data Binding привязывает записи со сложной моделью к пакету — формируются конфигурационные элементы с данными записи и связанных по FK записей (справочников, деталей).

## Архитектура

Механизм состоит из четырёх компонентов:

| Компонент | Класс / Интерфейс | Назначение |
|-----------|-------------------|-----------|
| **Service** | `SchemaDataBindingService` | WCF-сервис для вызова привязки с клиента |
| **Obtainer** | `ISchemaDataBindingStructureObtainer`, `SchemaDataBindingStructureObtainerContext` | Получение структуры сущности и её связей |
| **Controller** | `IDataBindingController`, `SchemaDataBindingController` | Оркестрация процесса привязки |
| **Manufacturer** | `IDataBindingManufacturer`, `DataBindingManufacturer` | CRUD привязок данных (обёртка над `PackageElementUtilities`) |

## Структура SchemaDataBindingStructure

Запись таблицы и её связи представляются в виде `SchemaDataBindingStructure`:

| Свойство | Тип | Описание |
|----------|-----|----------|
| `EntitySchemaName` | `string` | Имя схемы сущности |
| `Columns` | `string[]` | Колонки, включаемые в привязку |
| `InnerStructures` | `List<SchemaDataBindingStructure>` | Вложенные сущности (детали), ссылающиеся на текущую |
| `DependsStructures` | `List<SchemaDataBindingStructure>` | Зависимости текущей сущности (справочники, на которые ссылаются колонки) |
| `FilterColumnPathes` | `string[]` | Пути к колонке первичного ключа основной сущности для фильтрации (объединяются через OR) |

## Алгоритм привязки

![Схема алгоритма](../../media/upload/qeyegi3hyu51s2zdxgtrwj9hcwpvx4qj.png)

1. **DependsStructures** — рекурсивно привязываются зависимости (справочники), чтобы на момент привязки основной сущности все ссылочные записи уже были в пакете.
2. **Основная сущность** — создаётся привязка по фильтру из `FilterColumnPathes`.
3. **InnerStructures** — рекурсивно привязываются вложенные сущности (детали), которые ссылаются на основную.

### Именование привязок

| `IsBundle` | Формат имени | Пример |
|------------|-------------|--------|
| `true` | `agb_{EntitySchemaName}` | `agb_Contact` |
| `false` | `agb_{EntitySchemaName}_{PrimaryEntityId}` | `agb_Contact_a1b2c3d4...` |

> Не переименовывайте автоматически созданные привязки — механизм обновления ищет их по шаблону имени.

## Пользовательская реализация Obtainer

Для кастомизации структуры привязки создайте класс-наследник `BaseSchemaDataBindingStructureObtainer`:

```csharp
public class MyEntitySchemaDataBindingStructureObtainer : BaseSchemaDataBindingStructureObtainer
{
    public override SchemaDataBindingStructure ObtainStructure(UserConnection userConnection)
    {
        return new SchemaDataBindingStructure {
            EntitySchemaName = "MyEntity",
            Columns = new[] { "Name", "StatusId", "TypeId" },
            DependsStructures = new List<SchemaDataBindingStructure> {
                new SchemaDataBindingStructure {
                    EntitySchemaName = "MyEntityStatus",
                    Columns = new[] { "Name" }
                }
            },
            InnerStructures = new List<SchemaDataBindingStructure> {
                new SchemaDataBindingStructure {
                    EntitySchemaName = "MyEntityDetail",
                    Columns = new[] { "Name", "MyEntityId" },
                    FilterColumnPathes = new[] { "MyEntityId" }
                }
            },
            FilterColumnPathes = new[] { "Id" }
        };
    }
}
```

Если структура находится в защищённом пакете, используйте атрибут [`[Override]`](../zameshchenie-konfiguratsionnykh-elementov/zameshchenie-konfiguratsionnykh-elementov.md) для замещения.

## Вызов привязки

### С клиента (front-end)

Через `ServiceHelper.callService` к `SchemaDataBindingService`:

```javascript
ServiceHelper.callService("SchemaDataBindingService", "GenerateBindings", callback, {
    schemaName: this.entitySchemaName,
    sysPackageUId: sysPackageUId,
    recordIds: ["guid1", "guid2"]
}, this);
```

Для привязки с фильтрацией вместо `recordIds` передаётся `filterConfig`:

```javascript
ServiceHelper.callService("SchemaDataBindingService", "GenerateBindings", callback, {
    schemaName: this.entitySchemaName,
    sysPackageUId: sysPackageUId,
    filterConfig: filterConfigObject
}, this);
```

Вызов асинхронный — о завершении сообщит уведомление на коммуникационной панели.

### С сервера (back-end)

Через `ClassFactory` и интерфейс `IDataBindingController`:

```csharp
var controller = ClassFactory.Get<IDataBindingController>(
    new ConstructorArgument("userConnection", UserConnection));
var result = controller.GenerateBindings(schemaName, recordIds, sysPackageUId);
```

## Связанные темы

- [Замещение конфигурационных элементов](../zameshchenie-konfiguratsionnykh-elementov/zameshchenie-konfiguratsionnykh-elementov.md)
- [Разработка конфигурационных элементов](../vstroennye-instrumenty/razrabotka-konfiguratsionnykh-elementov.md)
- [Привязка данных к пакету](../rabota-s-paketami/privyazat-dannye-k-paketu.md)
