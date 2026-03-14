---
title: "Отладка клиентской части"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/klientskaya-razrabotka/otladka-front-end/?version=1.9"
level: medium
indexed_for_agents: true
section: "Клиентская разработка"
---
*[База знаний](../../INDEX.md) \| **Клиентская разработка***


[↑ К оглавлению](../../INDEX.md)

# Отладка клиентской части

Средний 

Клиентский код BPMSoft — AMD-модули на JavaScript (RequireJS), выполняемые в браузере. Отладка ведётся через DevTools браузера (`F12` / `Ctrl+Shift+I`).

## Режим isDebug

В production-режиме BPMSoft минифицирует и конкатенирует клиентские скрипты в файл `all-combined.js`. Отладка минифицированного кода малоэффективна — имена переменных сокращены, форматирование отсутствует. Режим `isDebug` отключает минификацию и загружает модули как отдельные файлы, что позволяет:

- видеть исходный код модулей с оригинальными именами;
- получать детальные стеки ошибок в консоли;
- устанавливать точки останова в конкретных модулях.

### Включение isDebug

Через консоль браузера:

```javascript
BPMSoft.SysSettings.postPersonalSysSettingsValue("IsDebug", true);
```

Или через интерфейс: системная настройка «Режим отладки» (код `IsDebug`). После изменения обновите страницу (`F5`).

При включённом режиме рядом с версией приложения отображается метка «Debug».

![Отображение режима отладки](../../media/upload/i63nex0lmtr20lve3tdbju3xcl7z2rid.png)

> Режим `isDebug` существенно замедляет загрузку страниц — используйте его только на dev/test-средах.

### Сравнение вывода ошибок

Без `isDebug` — минимальное сообщение без контекста:

![Ошибка без isDebug](../../media/upload/7y22qx50td063eudo42l3h5ag1vvxqj3.png)

С `isDebug` — полный стек вызовов с указанием модуля и строки:

![Ошибка с isDebug](../../media/upload/qra0vhr1qmp5gjh6vhqfqk0qua8tajii.png)

## Точки останова

### Через DevTools

1. `Ctrl+O` / `Ctrl+P` во вкладке Sources — поиск файла модуля по имени.
2. Клик по номеру строки — установка breakpoint.
3. ПКМ по номеру строки → «Add conditional breakpoint» — срабатывание по условию (например, `id === "..."` или `collection.getCount() > 0`).

### Через debugger в коде

Ключевое слово `debugger` останавливает выполнение, когда DevTools открыты:

```javascript
getAccounts: function() {
    var esq = Ext.create("BPMSoft.EntitySchemaQuery", {
        rootSchemaName: "Contact"
    });
    esq.addAggregationSchemaColumn(
        "MobilePhone", BPMSoft.AggregationType.COUNT, "MobilePhoneCount"
    );
    esq.filters.addItem(esq.createColumnFilterWithParameter(
        BPMSoft.ComparisonType.IS_NOT_NULL, "MobilePhone"
    ));
    esq.getEntityCollection(function(result) {
        debugger;
        if (result.success) {
            var item = result.collection.getByIndex(0);
            console.log("Контакты с телефоном:", item.get("MobilePhoneCount"));
        }
    });
},
```

![Отладка с debugger](../../media/upload/ob51cizuz4haw695c4jf2vadht0h2d22.png)

> Удаляйте `debugger` из кода после отладки — в production он вызовет паузу выполнения у всех пользователей с открытыми DevTools.

## Управление выполнением

Панель навигации в отладчике (Chrome / Edge):

![Панель навигации](../../media/upload/ncrn4ev48v5jqsdmwbhv2b08jzvzfypc.jpg)

| Кнопка | Hotkey | Действие |
|--------|--------|----------|
| Resume | `F8` | Продолжить выполнение |
| Step Over | `F10` | Следующая строка (не заходя в функции) |
| Step Into | `F11` | Зайти внутрь функции |
| Step Out | `Shift+F11` | Выйти из текущей функции |
| Step | `F9` | Следующая инструкция |
| Deactivate breakpoints | — | Отключить все точки останова |

## Отладка через консоль

### Инспекция объектов BPMSoft

Глобальный объект `BPMSoft` доступен в консоли и предоставляет доступ ко всему клиентскому API:

```javascript
// Типы данных
BPMSoft.DataValueType

// Системные настройки
BPMSoft.SysSettings.cachedSettings

// Текущий пользователь
BPMSoft.SysValue.CURRENT_USER_CONTACT_NAME

// Проверить feature flag
BPMSoft.Features.getIsEnabled("MyFeature")
```

### Отладка ESQ из консоли

Можно выполнять EntitySchemaQuery прямо в консоли:

```javascript
var esq = Ext.create("BPMSoft.EntitySchemaQuery", { rootSchemaName: "Contact" });
esq.addColumn("Name");
esq.addColumn("Account.Name", "AccountName");
esq.rowCount = 5;
esq.getEntityCollection(function(r) {
    r.collection.each(function(item) {
        console.log(item.get("Name"), "→", item.get("AccountName"));
    });
});
```

### Отладка вызовов сервисов

Вкладка Network в DevTools позволяет отслеживать запросы к серверу. Фильтруйте по паттерну `/rest/` для WCF-сервисов или `/odata/` для OData. Запросы к сервисам выполняются через `BPMSoft.ServiceHelper` — метод POST, формат JSON, URL: `/0/rest/{ServiceName}/{MethodName}`.

### Отладка Sandbox-сообщений

Для диагностики обмена сообщениями между модулями используйте перехват:

```javascript
var originalPublish = BPMSoft.core.Sandbox.prototype.publish;
BPMSoft.core.Sandbox.prototype.publish = function(messageName, messageBody, tags) {
    console.log("[Sandbox]", messageName, messageBody, tags);
    return originalPublish.apply(this, arguments);
};
```

Это выведет в консоль все публикуемые сообщения с их именами, телом и тегами.

## Отладка модулей Angular

Angular-модули, встроенные в страницы BPMSoft, компилируются в JavaScript. Для отладки:

1. Добавьте `console.log()` в TypeScript-код модуля.

![Добавление console.log](../../media/upload/exc85ovvaercv4lv9q9py2m4modkv18c.png)

2. Откройте DevTools → Console, найдите вывод.

![Вывод в Console](../../media/upload/854vlii9329cfuanbo50wp7f0fjvbiwn.png)

3. Нажмите на ссылку справа от сообщения (например, `VM2931:1`) — откроется JS-представление модуля, где можно установить breakpoint.

![Breakpoint в Angular-модуле](../../media/upload/rjv70pexogfs3bfdzkd0btjfxknrb58b.png)

## Частые проблемы

| Проблема | Диагностика |
|----------|-------------|
| Модуль не загружается | Console → ошибки 404 или RequireJS timeout. Проверьте имя модуля и зависимости в `define()` |
| Метод не вызывается | Проверьте привязку в `diff` (`"click": {"bindTo": "methodName"}`) и наличие метода в `methods` |
| Sandbox-сообщение не доставляется | Проверьте `direction` (PUBLISH/SUBSCRIBE) и теги (`sandbox.id`). Используйте перехват выше |
| Данные не отображаются | Network → проверьте ответ ESQ/OData. Console → `result.success` и `result.collection` |
| Атрибут не обновляется | `this.get("AttrName")` / `this.set("AttrName", value)`. Проверьте `dependencies` в `attributes` |

## Ссылки

- [Chrome DevTools — отладка JavaScript](https://developer.chrome.com/docs/devtools/javascript/)
- [Edge DevTools](https://learn.microsoft.com/ru-ru/microsoft-edge/devtools-guide-chromium/)
- [Firefox DevTools](https://firefox-source-docs.mozilla.org/devtools-user/)
