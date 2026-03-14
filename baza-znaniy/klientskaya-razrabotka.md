---
title: "Клиентская разработка"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/klientskaya-razrabotka/"
indexed_for_agents: true
section: "Клиентская разработка"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Клиентская разработка

Клиентский слой BPMSoft построен на AMD-модулях (RequireJS). Весь пользовательский код оформляется вызовом `define()` / `require()` и загружается асинхронно. Конфигурация страниц и объектов описывается через [схемы](skhemy.md), модульная архитектура — через [модули](moduli.md).

## Базовые классы

| Класс | Назначение |
|---|---|
| `BasePageV2` | Страница записи (карточка). |
| `BaseSectionV2` | Раздел (реестр + фильтры + аналитика). |
| `BaseDetailV2` | Деталь — вложенный реестр на странице записи. |
| `Mixin` | Переиспользуемый набор методов, подключаемый через свойство `mixins` схемы. |

## Жизненный цикл модуля страницы

```
init() → onEntityInitialized() → onPageInitialized() → [save() | destroy()]
```

- `init()` — инициализация ViewModel, подписка на sandbox-сообщения.
- `onEntityInitialized()` — вызывается после загрузки данных Entity; здесь задаются начальные значения атрибутов.
- `onPageInitialized()` — страница готова к отображению.
- `save()` — сохранение записи.
- `destroy()` — очистка ресурсов и отписка от сообщений.

## Diff-массив

Визуальная структура страницы описывается массивом `diff` — набором операций `insert`, `remove`, `merge`, `move` над элементами интерфейса. Подробнее — [Массив модификаций diff](skhemy/massiv-modifikatsiy-diff.md).

## Sandbox

Межмодульное взаимодействие идёт через sandbox-сообщения двух режимов:

- **PTP** (Point-to-Point) — сообщение адресовано конкретному модулю.
- **BROADCAST** — сообщение рассылается всем подписчикам.

Подробности — [Передача сообщений](peredacha-soobshcheniy.md).

## Данные на клиенте

`EntitySchemaQuery` и `DataManager` — инструменты чтения/записи данных. См. [Данные (клиент)](dannye.md).

## UI

Визуальная часть строится из готовых [элементов интерфейса](elementy-interfeysa.md). Для сложных сценариев доступны [компоненты продвинутого дизайнера интерфейсов](komponenty-prodvinutogo-dizaynera-interfeysov.md) и встраивание через [HTML-элемент iframe](html-element-iframe/html-element-iframe-client-development.md). Валидация и обработчики событий — [бизнес-логика элементов управления](biznes-logika-elementov-upravleniya.md).

## Angular и отладка

Интеграция с Angular-компонентами — [Работа с Angular модулями](rabota-s-angular-modulyami.md). Диагностика клиентского кода — [Отладка клиентской части](klientskaya-razrabotka/otladka-front-end.md).
