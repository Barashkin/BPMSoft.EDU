---
title: "Клиентская схема"
description: "Модуль для клиентской логики и UI страницы, детали или раздела; свойства, миксины, diff, маркерные комментарии."
keywords: [клиентская схема, модуль, mixins, attributes, messages, diff, businessRules]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Схемы"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/skhemy/klientskaya-skhema/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Схемы***

[↑ К оглавлению](../../INDEX.md)

# Клиентская схема

> **Назначение:** клиентская схема модели представления — модуль BPMSoft для клиентской логики и UI конкретной страницы, детали или раздела. См. [Виды модулей](../moduli/vidy-moduley.md).

## Разработка клиентской схемы

Разработку ведут с помощью:

- **«Конфигурация»** — см. [Схема модели представления](../vstroennye-instrumenty/razrabotka-konfiguratsionnykh-elementov.md);
- **«Мастер разделов»** — см. [Добавить новый раздел](../razdel/razdel.md);
- **«Мастер деталей»** — см. [Создать новую деталь](../detal/detal.md).

**Компоненты** схемы: автоматически сгенерированный код (структура, зависимости, ресурсы, сообщения); стили рендеринга (где применимо); исходный код модуля (JavaScript).

Для свойств в исходном коде необходимо использовать **маркерные комментарии**. Они обеспечивают уникальную идентификацию свойств при открытии мастера. Правила валидации:

**EditViewModelSchema:**  
`details:/**SCHEMA_DETAILS*/{}/**SCHEMA_DETAILS*/`, `modules: /**SCHEMA_MODULES*/{}/**SCHEMA_MODULES*/`, `diff: /**SCHEMA_DIFF*/[]/**SCHEMA_DIFF*/`, `businessRules: /**SCHEMA_BUSINESS_RULES*/{}/**SCHEMA_BUSINESS_RULES*/`, `businessRulesMultiplyActions: /**SCHEMA_ANGULAR_BUSINESS_RULES*/{}/**SCHEMA_ANGULAR_BUSINESS_RULES*/`

**ModuleViewModelSchema, EditControlsDetailViewModelSchema, DetailViewModelSchema, GridDetailViewModelSchema:**  
`modules: /**SCHEMA_MODULES*/{}/**SCHEMA_MODULES*/`, `diff: /**SCHEMA_DIFF*/[]/**SCHEMA_DIFF*/`

## Свойства клиентской схемы

Базовая конструкция (см. Base/docs/client/modules.md):

```javascript
// Контекст: минимальная структура клиентской схемы.
// Предусловия: модуль загружается через define().

define("ExampleSchema", [], function() {
    return {
        entitySchemaName: "ExampleEntity",
        mixins: {},
        attributes: {},
        messages: {},
        methods: {},
        rules: {},
        businessRules: /**SCHEMA_BUSINESS_RULES*/{}/**SCHEMA_BUSINESS_RULES*/,
        businessRulesMultiplyActions: /**SCHEMA_ANGULAR_BUSINESS_RULES*/{}/**SCHEMA_ANGULAR_BUSINESS_RULES*/,
        modules: /**SCHEMA_MODULES*/{}/**SCHEMA_MODULES*/,
        diff: /**SCHEMA_DIFF*/[]/**SCHEMA_DIFF*/
    };
});
```

| Свойство | Описание |
|----------|----------|
| entitySchemaName | Имя схемы объекта |
| mixins | Декларация миксинов |
| attributes | Атрибуты |
| messages | Сообщения |
| methods | Методы |
| rules | Бизнес-правила (код) |
| businessRules | Базовые бизнес-правила из мастеров; маркеры /**SCHEMA_BUSINESS_RULES*/ обязательны |
| businessRulesMultiplyActions | Продвинутые бизнес-правила; маркеры /**SCHEMA_ANGULAR_BUSINESS_RULES*/ обязательны |
| modules | Модули схемы; маркеры /**SCHEMA_MODULES*/ обязательны |
| diff | Массив модификаций представления; маркеры /**SCHEMA_DIFF*/ обязательны |
| properties | Свойства схемы в контексте this |

## Имя клиентской схемы

Задаётся свойством **entitySchemaName**:

```javascript
define("ClientSchemaName", [], function () {
    return {
        entitySchemaName: "EntityName",
        // ...
    };
});
```

## Миксины

Миксин расширяет объект путём объединения свойств и методов (см. Base/docs/client/mixins.md). В схеме миксины подключаются в свойстве **mixins**.

### Алгоритм работы с миксинами

1. Создать миксин в разделе конфигурации (аналогично схеме объекта).
2. Имя завершать суффиксом «-able» или «-Mixin». Пространство имён: BPMSoft.configuration.mixins или BPMSoft.core.mixins.
3. Реализовать функциональность без зависимости от внутренней реализации схемы; миксин получает параметры и возвращает результат при необходимости.
4. Структура схемы миксина:

```javascript
define("ИмяМиксина", [], function() {
    Ext.define("BPMSoft.configuration.mixins.ИмяМиксина", {
        alternateClassName: "BPMSoft.ИмяМиксина",
        // Функциональность миксина.
    });
    return Ext.create(BPMSoft.ИмяМиксина);
});
```

5. Подключить миксин в свойстве **mixins** нужной клиентской схемы.

Пример указания миксина:

```javascript
define("ИмяКлиентскойСхемы", ["ИмяМодуля"], function () {
    return {
        entitySchemaName: "ИмяСхемы",
        mixins: {
            ИмяМиксина: "BPMSoft.ПространствоИмен.ИмяМиксина"
        },
        attributes: {}, messages: {}, methods: {}, rules: {},
        modules: /**SCHEMA_MODULES*/{}/**SCHEMA_MODULES*/,
        diff: /**SCHEMA_DIFF*/[]/**SCHEMA_DIFF*/
    };
});
```

## Атрибуты

Атрибуты задаются в свойстве **attributes**. Подробнее: [Свойство attributes](./svoystvo-attributes.md).

## Сообщения

Сообщения задаются в свойстве **messages**. Подробнее: [Свойство messages](./svoystvo-messages.md).

## Методы

Свойство **methods** — набор методов, определяющих логику схемы и модель представления (область видимости по умолчанию — модель представления). Цели: добавление новых методов; расширение унаследованных методов.

## Бизнес-правила

Задаются в **rules**, **businessRules** и **businessRulesMultiplyActions**. Подробнее: [Бизнес-правила в клиентской схеме](./svoystva-rules-i-businessrules-.md).

## Модули

Свойство **modules** объявляет и настраивает модули и детали на странице. Маркеры /**SCHEMA_MODULES*/ обязательны.

Пример объявления модулей (фрагмент):

```javascript
modules: /**SCHEMA_MODULES*/{
    "TestModule": {
        "moduleId": "myModuleId",
        "moduleName": "MyTestModule",
        "config": {
            "isSchemaConfigInitialized": true,
            "schemaName": "MyTestSchema",
            "useHistoryState": false,
            "parameters": {
                "viewModelConfig": {
                    masterColumnName: "PrimaryContact"
                }
            }
        }
    },
    "Project": {
        "schemaName": "ProjectDetailV2",
        "filter": {
            "masterColumn": "Id",
            "detailColumn": "Opportunity"
        }
    }
}/**SCHEMA_MODULES*/
```

## Массив модификаций

Свойство **diff** задаёт представление схемы. Подробнее: [Массив модификаций diff](./massiv-modifikatsiy-diff.md).

## Свойства (properties)

Свойство **properties** — набор свойств, доступных в контексте через **this**. Пример: parameters (массив), modulesContainer (объект); использование в init(), initContainers() и т.д.

## Связанные темы

- [Массив модификаций diff](./massiv-modifikatsiy-diff.md)
- [Пример использования свойства diff](./primer-ispolzovaniya-svoystva-diff.md)
- [Переопределить метод миксина](./pereopredelit-metod-miksina.md)
- [Пример использования механизма alias при многократном замещении схемы](./primer-ispolzovaniya-mekhanizma-alias-pri-mnogokratnom-zameshchenii-skhemy.md)
- [Примеры объявления методов](./primery-obyavleniya-metodov.md)
- [Бизнес-правила в клиентской схеме](./svoystva-rules-i-businessrules-.md)
- [Свойство attributes](./svoystvo-attributes.md)
- [Свойство messages](./svoystvo-messages.md)
