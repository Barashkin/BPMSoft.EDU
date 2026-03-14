---
title: "Схемы"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/skhemy/"
indexed_for_agents: true
section: "Схемы"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Схемы

Клиентская схема модели представления — основная единица UI-логики в BPMSoft. Описание структуры и компонентов — [Клиентская схема](skhemy/klientskaya-skhema.md).

## Анатомия AMD-модуля схемы

```javascript
define("SchemaName", [/* dependencies */], function(/* args */) {
    return {
        entitySchemaName: "EntityName",
        attributes: { /* ... */ },
        messages:   { /* ... */ },
        mixins:     { /* ... */ },
        rules:      { /* ... */ },
        methods:    { /* ... */ },
        diff:       [ /* ... */ ]
    };
});
```

| Секция | Назначение |
|---|---|
| `entitySchemaName` | Имя серверной EntitySchema, к которой привязана страница. |
| `attributes` | Атрибуты ViewModel — типы данных, привязки, зависимости. Подробнее — [свойство attributes](skhemy/svoystvo-attributes.md). |
| `messages` | Декларации sandbox-сообщений (PTP / BROADCAST) для межмодульного обмена. Подробнее — [свойство messages](skhemy/svoystvo-messages.md). |
| `mixins` | Подключаемые миксины — переиспользуемые наборы методов. Можно [обернуть](skhemy/obernut-metod-miksina.md) или [переопределить](skhemy/pereopredelit-metod-miksina.md) метод миксина. |
| `rules` / `businessRules` | Бизнес-правила: валидация, видимость, обязательность полей. См. [Бизнес-правила](skhemy/svoystva-rules-i-businessrules-.md). |
| `methods` | Методы ViewModel (обработчики событий, вычисляемые значения, переопределения базовых методов). [Примеры объявления методов](skhemy/primery-obyavleniya-metodov.md). |
| `diff` | Массив операций над DOM-деревом страницы: `insert`, `remove`, `merge`, `move`. Каждый элемент ссылается на `ViewItemType` (`GRID_LAYOUT`, `DETAIL`, `TAB_PANEL`, `BUTTON`, `LABEL` и др.). [Массив модификаций diff](skhemy/massiv-modifikatsiy-diff.md), [пример использования](skhemy/primer-ispolzovaniya-svoystva-diff.md). |

## Типы sandbox-сообщений

- **PTP** — точка-точка; сообщение обрабатывается единственным подписчиком.
- **BROADCAST** — широковещательное; доставляется всем подписчикам.

Направления: `SUBSCRIBE` (приём), `PUBLISH` (отправка).

## Механизм alias

При многократном замещении схемы используется [механизм alias](skhemy/primer-ispolzovaniya-mekhanizma-alias-pri-mnogokratnom-zameshchenii-skhemy.md) для обратной совместимости элементов `diff`.
