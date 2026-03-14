---
title: "Работа с данными через ORM-модель"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-dannymi-cherez-orm-model/"
indexed_for_agents: true
section: "Работа с данными через ORM"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Работа с данными через ORM-модель

ORM-слой BPMSoft (пространство имён `BPMSoft.Core.Entities`) абстрагирует доступ к СУБД через объектную модель. SQL не требуется — платформа генерирует запросы на основе метаданных схемы объекта.

Общие принципы и критерии выбора между ORM и прямым доступом — [Доступ к данным через ORM](rabota-s-dannymi-cherez-orm-model/dostup-k-dannym-cherez-orm.md).

## Классы

### Entity

Представляет одну запись схемы объекта. Жизненный цикл: создание экземпляра → заполнение колонок (`SetColumnValue`) → `Save()` (INSERT или UPDATE в зависимости от состояния) / `FetchFromDB()` / `Delete()`. Все операции проходят через событийную модель (Before/After-обработчики) и проверку прав.

Справочник: [Класс Entity](rabota-s-dannymi-cherez-orm-model/klass-entity.md).

### EntitySchemaQuery (ESQ)

Построитель выборок: произвольный набор колонок, фильтры (`Filters`), сортировка (`OrderByItems`). Поддерживает:

- **Проверку прав** — результат автоматически ограничивается записями, доступными текущему пользователю.
- **Кэширование** — свойство `Cache` / `CacheItemName` позволяет кэшировать результат на уровне приложения.

Справочник: [Класс EntitySchemaQuery](rabota-s-dannymi-cherez-orm-model/klass-entityschemaquery-dannye.md).

### EntitySchemaQueryFunction / QueryFunction

Агрегатные и вычисляемые функции внутри ESQ: `SUM`, `COUNT`, `MAX`, `MIN`, `AVG`, а также функции даты, строковые операции.

Справочник: [EntitySchemaQueryFunction](rabota-s-dannymi-cherez-orm-model/klass-entityschemaqueryfunction.md), [QueryFunction](rabota-s-dannymi-cherez-orm-model/klass-queryfunction.md).

### EntitySchemaQueryOptions

Параметры постраничности: `PageableDirection`, `PageableConditionValues`, `PageableRowCount`. Используются для реализации пагинации в гридах и API.

Справочник: [EntitySchemaQueryOptions](rabota-s-dannymi-cherez-orm-model/klass-entityschemaqueryoptions.md).

## Практические сценарии

- [Управление сущностями базы данных](rabota-s-dannymi-cherez-orm-model/upravlyat-sushchnostyami-bazy-dannykh.md) — создание, изменение, удаление записей через Entity.
- [Получение данных с учётом прав пользователя](rabota-s-dannymi-cherez-orm-model/poluchit-dannye-iz-bazy-dannykh-s-uchetom-prav-polzovatelya.md) — выборки через ESQ с правами.
