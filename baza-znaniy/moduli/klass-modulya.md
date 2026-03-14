---
title: "Класс модуля"
description: "Объявление класса модуля через Ext.define, наследование от BaseModule/BaseSchemaModule, мониторинг переопределений."
keywords: [модуль, Ext.define, BaseModule, BaseSchemaModule, наследование, PrivateMemberWatcher]
related_classes: [BPMSoft.BaseModule, BPMSoft.BaseSchemaModule, BPMSoft.PrivateMemberWatcher]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Модули"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/moduli/klass-modulya/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Модули***

[↑ К оглавлению](../../INDEX.md)

# Класс модуля

> **Назначение:** объявление класса модуля через Ext.define(), наследование от базовых классов для использования init(), render(), destroy() и интеграция такого модуля в страницу через diff; мониторинг переопределения приватных членов.

## Объявление класса модуля

Класс объявляется методом **Ext.define()**. См. [Функция define()](./funktsiya-define.md).

```javascript
// Контекст: объявление класса с пространством имён, псевдонимом, наследованием и статикой.
// Предусловия: Ext загружен, базовый класс BPMSoft.BaseClass существует.

Ext.define("BPMSoft.configuration.MyClass", {
    alternateClassName: "BPMSoft.MyClass",
    extend: "BPMSoft.BaseClass",
    static: {
        myStaticProperty: true,
        getMyStaticProperty: function () {
            return BPMSoft.MyClass.myStaticProperty;
        }
    },
    myDynamicProperty: "Значение динамического свойства.",
    getmyDynamicProperty: function () {
        return this.myDynamicProperty;
    }
});

// Результат: класс зарегистрирован; для использования создаётся экземпляр через Ext.create.
```

Инициализация экземпляров:

```javascript
var fullNameObject = Ext.create("BPMSoft.configuration.MyClass");
var shortNameObject = Ext.create("BPMSoft.MyClass");
```

## Наследование класса модуля

Для использования базовых методов **init()**, **render(renderTo)** и **destroy()** используется наследование от **BPMSoft.configuration.BaseModule** или **BPMSoft.configuration.BaseSchemaModule**.

- **init()** — начальные значения свойств (имя модуля, параметры, модель представления), подписки на сообщения.
- **render(renderTo)** — отображение модуля в контейнере renderTo, создание DOM, возврат созданного элемента.
- **destroy()** — удаление представления, очистка модели, отписка от сообщений, освобождение ресурсов.

### Пример модуля с кнопкой (UsrModuleExample)

```javascript
// Контекст: модуль наследует BPMSoft.BaseModule, создаёт кнопку, по нажатию показывает сообщение и вызывает destroy().
// Предусловия: модуль UsrModuleExample в конфигурации; для проверки подключается в diff страницы Activity (см. ниже).

define("UsrModuleExample", [], function () {
    Ext.define("BPMSoft.configuration.UsrModuleExample", {
        alternateClassName: "BPMSoft.UsrModuleExample",
        extend: "BPMSoft.BaseModule",
        Ext: null,
        sandbox: null,
        BPMSoft: null,
        viewModel: null,
        view: null,

        init: function () {
            this.callParent(arguments);
            this.initViewModel();
        },
        initViewModel: function () {
            var self = this;
            this.viewModel = Ext.create("BPMSoft.BaseViewModel", {
                values: { captionBtn: "Нажми на меня" },
                methods: {
                    onClickBtn: function () {
                        alert(this.get("captionBtn") + " – кнопка нажата.");
                        self.destroy();
                    }
                }
            });
        },
        render: function (renderTo) {
            this.view = this.Ext.create("BPMSoft.Button", {
                renderTo: renderTo,
                id: "example-btn",
                className: "BPMSoft.Button",
                caption: { bindTo: "captionBtn" },
                click: { bindTo: "onClickBtn" },
                style: this.BPMSoft.controls.ButtonEnums.style.TRANSPARENT
            });
            this.view.bind(this.viewModel);
            return this.view;
        },
        destroy: function () {
            this.view.destroy();
            this.viewModel.destroy();
        }
    });
    return BPMSoft.UsrModuleExample;
});
```

Подключение к странице активности (ActivityPageV2) через diff:

```javascript
// Контекст: добавление UsrModuleExample в панель кнопок страницы Activity.
// Предусловия: замещающая модель представления для ActivityPageV2, UsrModuleExample в конфигурации.

define("ActivityPageV2", [], function() {
    return {
        entitySchemaName: "Activity",
        details: /**SCHEMA_DETAILS*/{}/**SCHEMA_DETAILS*/,
        diff: /**SCHEMA_DIFF*/[
            {
                "operation": "insert",
                "parentName": "ActionButtonsContainer",
                "propertyName": "items",
                "name": "ModuleExample",
                "values": {
                    "itemType": BPMSoft.ViewItemType.MODULE,
                    "moduleName": "UsrModuleExample",
                    "visible": true
                }
            }
        ]/**SCHEMA_DIFF*/,
        methods: {}
    };
});
```

Результат: в панели инструментов страницы карточки «Активности» появляется кнопка «Нажми на меня»; после нажатия — сообщение и кнопка исчезает. См. [Массив модификаций (diff)](../skhemy/massiv-modifikatsiy-diff.md).

## Мониторинг переопределений

Переопределение членов класса — изменение поведения свойства или метода родителя в наследнике. **Приватные члены** (имена с нижнего подчёркивания, например **_privateMemberName**) переопределять не рекомендуется: это может нарушить логику и стабильность; они не входят в официальный интерфейс и могут измениться в новых версиях.

Класс **BPMSoft.PrivateMemberWatcher** в режиме отладки выводит в консоль браузера предупреждение при переопределении приватных свойств или методов в пользовательском классе.

Пример вывода предупреждений (модуль UsrOverrideExample с переопределением _a, _c, _b):

```javascript
define("UsrPrivateMemberWatcher", [], function() {
    Ext.define("BPMSoft.A", {_a: 1});
    Ext.define("BPMSoft.B", {extend: "BPMSoft.A"});
    Ext.define("BPMSoft.MC", {_b: 1});
    Ext.define("BPMSoft.C", {extend: "BPMSoft.B", mixins: {ma: "BPMSoft.MC"}});
    Ext.define("BPMSoft.MD", {_c: 1});
    Ext.define("BPMSoft.D", {extend: "BPMSoft.C", _a: 3, mixins: {mb: "BPMSoft.MD"}});
    Ext.define("BPMSoft.E", {extend: "BPMSoft.D", _c: 3});
    Ext.define("BPMSoft.F", {extend: "BPMSoft.E", _b: 3, _a: 0});
});
```

При вызове модуля через адресную строку (см. [Создать стандартный и утилитный модуль](./sozdat-standartnyy-i-utilitnyy-moduli.md)) в консоли отображаются предупреждения о переопределении. Рекомендуется расширять функциональность только через публичные члены.

![Оповещения о переопределении](../../media/upload/cox9aqx0t7tx2trt0r7an5u0besbl7eh.png)

## Связанные темы

- [Функция define()](./funktsiya-define.md)
- [Массив модификаций diff](../skhemy/massiv-modifikatsiy-diff.md)
- [Создать стандартный и утилитный модули](./sozdat-standartnyy-i-utilitnyy-moduli.md)
