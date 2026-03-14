---
title: "Сопоставление данных"
description: "Маппинг данных между сущностями через EntityMapper (MapConfig): копирование колонок и деталей."
keywords: [EntityMapper, MapConfig, маппинг, EntityResult]
related_classes: [EntityMapper, MapConfig, Entity]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Операции с данными (back-end)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/operatsii-s-dannymi-back-end/sopostavlenie-dannykh/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Операции с данными (back-end)***

[↑ К оглавлению](../../INDEX.md)

# Сопоставление данных (EntityMapper)

> **Назначение:** класс `EntityMapper` (пакет `FinAppLending`, `BPMSoft.Configuration`) выполняет маппинг между сущностями — копирование значений колонок из одной Entity в другую по правилам `MapConfig`. Типичный сценарий: автозаполнение полей анкеты из данных контакта.

## Классы API

| Класс | Назначение |
|-------|-----------|
| `EntityMapper` | Выполняет маппинг по правилам из `MapConfig` |
| `EntityResult` | DTO результата: колонки основной сущности + детали |
| `MapConfig` | Конфигурация маппинга: источник, колонки, детали, связи |
| `DetailMapConfig` | Правила маппинга для деталей |
| `RelationEntityMapConfig` | Правила маппинга для связанных сущностей (FK → дочерние записи) |
| `EntityFilterMap` | Фильтр для уточнения выборки из БД |

## EntityMapper

### Методы

| Метод | Описание |
|-------|----------|
| `GetMappedEntity(Guid recId, MapConfig config)` | Возвращает `EntityResult` — сопоставленные данные основной сущности и деталей |
| `GetColumnsValues(Guid recordId, MapConfig config, Dictionary<string, object> result)` | Загружает основную сущность из БД и маппит колонки по правилам `config` |
| `GetRelationEntityColumnsValues(List<RelationEntityMapConfig> relations, ...)` | Загружает связанные сущности и маппит их на основные записи |

## EntityResult

```csharp
public class EntityResult
{
    // Колонки основной сущности: { "ColumnName": value }
    public Dictionary<string, object> Columns { get; set; }

    // Детали: { "DetailName": [ { "Col1": val, "Col2": val }, ... ] }
    public Dictionary<string, List<Dictionary<string, object>>> Details { get; set; }
}
```

## MapConfig

| Свойство | Тип | Описание |
|----------|-----|----------|
| `SourceEntityName` | `string` | Имя схемы источника (например, `"Contact"`) |
| `Columns` | `Dictionary<string, object>` | Правила маппинга колонок: `{ "TargetColumn": "SourceColumn" }` |
| `DetailsConfig` | `List<DetailMapConfig>` | Правила маппинга деталей |
| `CleanDetails` | `List<string>` | Имена деталей, данные которых нужно очистить |
| `RelationEntities` | `List<RelationEntityMapConfig>` | Правила для связанных сущностей |

## DetailMapConfig

| Свойство | Тип | Описание |
|----------|-----|----------|
| `DetailName` | `string` | Уникальное имя детали в результате |
| `SourceEntityName` | `string` | Имя схемы источника (таблица детали) |
| `Columns` | `Dictionary<string, object>` | Маппинг колонок: `{ "TargetCol": "SourceCol" }` |
| `Filters` | `List<EntityFilterMap>` | Фильтры для выборки записей детали |
| `RelationEntities` | `List<RelationEntityMapConfig>` | Связанные сущности для записей детали |

## RelationEntityMapConfig

| Свойство | Тип | Описание |
|----------|-----|----------|
| `ParentColumnName` | `string` | Имя FK-колонки, при нахождении которой срабатывает маппинг связанной сущности |
| `SourceEntityName` | `string` | Имя схемы связанной сущности |
| `Columns` | `Dictionary<string, object>` | Маппинг колонок |
| `Filters` | `List<EntityFilterMap>` | Фильтры выборки |

## EntityFilterMap

| Свойство | Тип | Описание |
|----------|-----|----------|
| `ColumnName` | `string` | Колонка для фильтрации |
| `Value` | `object` | Значение для сравнения (equality) |

## Пример: вызов маппинга с клиента

При изменении поля «Физ. лицо» на странице «Анкеты» вызывается `EntityMappingService`:

```javascript
requestContactData: function(contactId) {
    this.showBodyMask();
    this.callService({
        serviceName: "EntityMappingService",
        methodName: "GetMappedEntity",
        data: { id: contactId }
    }, this.parseMappedEntityResponse, this);
}
```

Сервис на стороне back-end использует `EntityMapper` с конфигурацией `MapConfig`, чтобы загрузить данные контакта и вернуть их в формате `EntityResult`. Клиент разбирает ответ в `parseMappedEntityResponse` и заполняет поля страницы.

## Связанные темы

- [Копирование иерархических данных](kopirovanie-ierarkhicheskikh-dannykh.md)
- [Класс Entity](klass-entity.md)
- [Доступ к данным через ORM](dostup-k-dannym-cherez-orm.md)
