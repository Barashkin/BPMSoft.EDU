---
title: "Данные"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/dannye/"
indexed_for_agents: true
section: "Данные (клиент)"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Данные (клиент)

Клиентский доступ к данным реализуется через JavaScript-класс **EntitySchemaQuery** — аналог серверного ESQ с проверкой прав и кэшированием. Вспомогательный класс **DataManager** предоставляет упрощённый интерфейс для типовых операций чтения.

## Ключевые методы EntitySchemaQuery

| Метод | Назначение |
|---|---|
| `addColumn(columnPath)` | Добавление колонки (прямой или по пути через lookup) |
| `addAggregationSchemaColumn(columnPath, aggregationType, alias)` | Агрегатная колонка (SUM, COUNT, AVG, MAX, MIN) |
| `getEntityCollection(callback, scope)` | Асинхронное выполнение запроса; результат — `BPMSoft.Collection` |
| `filters` | Коллекция фильтров (`BPMSoft.FilterGroup`); поддерживает CompareFilter, InFilter, ExistsFilter и др. |

## Справочник API

- [Операции с данными (front-end)](dannye/operatsii-s-dannymi-front-end.md) — общий порядок работы.
- [Класс EntitySchemaQuery](dannye/klass-entityschemaquery.md) — полное описание API.
- [Класс DataManager](dannye/klass-datamanager.md) — упрощённый интерфейс.

## Примеры

- [Формирование путей к колонкам](dannye/primery-formirovaniya-putey-k-kolonkam.md) — пути для прямых и связанных колонок.
- [Добавление колонок в запрос](dannye/primery-dobavleniya-kolonok-v-zapros.md) — `addColumn`, `addAggregationSchemaColumn`.
- [Получение результатов запроса](dannye/primery-polucheniya-rezultatov-zaprosa.md) — `getEntityCollection`, итерация по коллекции.
- [Управление фильтрами в запросе](dannye/primery-upravleniya-filtrami-v-zaprose.md) — фильтры по значению, диапазону и связям.
