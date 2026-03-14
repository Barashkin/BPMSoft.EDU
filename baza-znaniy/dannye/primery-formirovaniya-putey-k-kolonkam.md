---
title: "Примеры формирования путей к колонкам"
description: "Прямые и обратные связи в путях колонок ESQ: корневая схема, forward/reverse lookup."
keywords: [EntitySchemaQuery, колонки, путь, связь, forward lookup, reverse lookup]
related_classes: [EntitySchemaQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Данные (клиент)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/dannye/primery-formirovaniya-putey-k-kolonkam/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Данные***

[↑ К оглавлению](../../INDEX.md)

# Примеры формирования путей к колонкам

> **Назначение:** построение путей к колонкам ESQ — корневая схема, прямые и обратные связи для корректной выборки и JOIN.

## Колонки корневой схемы

Корневая схема задаётся в `rootSchemaName`. Колонки добавляются по их коду (совпадает с именем колонки в БД).

```javascript
// Контекст: колонки корневой схемы Account и справочная Type.
// Предусловия: схема Account с колонками Name, Phone, Type.
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Account"
});
esq.addColumn("Name");
esq.addColumn("Phone");
esq.addColumn("Type", "AccountType");

// Результат: колонки Name, Phone, AccountType (value/displayValue для Type).
```

Для справочной колонки (`Type`) по умолчанию возвращаются `value` (Id) и `displayValue` (Name) без дополнительного JOIN. Псевдоним опционален для колонок корневой схемы — без него используется путь как псевдоним.

## Прямые связи (forward lookup)

Шаблон: `СправочнаяКолонка.КолонкаСвязаннойСхемы`

Каждая точка — LEFT JOIN к связанной таблице. Глубина вложенности не ограничена.

```javascript
// Контекст: колонки по прямым связям Account → Contact → City.
// Предусловия: схемы Account, Contact, City и связи PrimaryContact, City.
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Account"
});
esq.addColumn("PrimaryContact.Name", "PrimaryContactName");
esq.addColumn("PrimaryContact.City.Name", "PrimaryContactCityName");

// Результат: псевдонимы PrimaryContactName, PrimaryContactCityName в выборке.
```

Псевдоним **обязателен** для колонок по связям — без него данные не вернутся в результат.

## Обратные связи (reverse lookup)

Шаблон: `[Схема:КолонкаСвязиСхемы:КолонкаКорневой].Колонка`

Используется, когда внешняя таблица ссылается на корневую, а не наоборот.

```javascript
// Контекст: обратные связи [Contact:Id:PrimaryContact], затем City.
// Предусловия: Account.PrimaryContact → Contact, Contact.City → City.
var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
    rootSchemaName: "Account"
});
esq.addColumn("[Contact:Id:PrimaryContact].Name", "PrimaryContactName");
esq.addColumn("[Contact:Id:PrimaryContact].[City:Id:City].Name", "PrimaryContactCityName");

// Результат: те же данные, что и при прямых связях; синтаксис для reverse lookup.
```

Генерируемый SQL (упрощённо):

```sql
SELECT c.[Name], city.[Name]
FROM [Account] a
LEFT JOIN [Contact] c ON c.[Id] = a.[PrimaryContactId]
LEFT JOIN [City] city ON city.[Id] = c.[CityId]
```

## Связанные темы

- [Операции с данными (front-end)](./operatsii-s-dannymi-front-end.md)
- [Примеры добавления колонок в запрос](./primery-dobavleniya-kolonok-v-zapros.md)
- [Примеры получения результатов запроса](./primery-polucheniya-rezultatov-zaprosa.md)
- [Примеры управления фильтрами в запросе](./primery-upravleniya-filtrami-v-zaprose.md)
- [Класс EntitySchemaQuery](./klass-entityschemaquery.md)
- [Класс DataManager](./klass-datamanager.md)
