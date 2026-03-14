---
title: "Реализация модального окна"
description: "Пошаговая реализация модального окна по кнопке со страницы активности: заголовок, кнопка с датой, закрытие."
keywords: [модальное окно, ModalBox, UsrModalPage, BaseSchemaModule]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Модальное окно"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/modalnoe-okno/realizatsiya-modalnogo-okna/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Модальное окно***

[↑ К оглавлению](../../INDEX.md)

# Реализация модального окна

> **Назначение:** реализация модального окна, вызываемого по кнопке со страницы редактирования активности: заголовок, кнопка вывода текущей даты в информационном окне и кнопка закрытия.

Пример: модальное окно по кнопке со страницы активности с заголовком, кнопкой «Показать текущую дату» и кнопкой закрытия.

## Реализовать стиль отображения кнопок в модальном окне

Так как модальное окно в данном примере будут отображены только заголовок и кнопки для настройки их расположения на странице модального окна необходимо реализовать кастомный стиль отображения элементов на модели. 

  1. В разделе «Управление конфигурацией» выбрать или создать пользовательский пакет. См. [Создать пользовательский пакет](../rabota-s-paketami/sozdat-polzovatelskiy-paket.md).
  2. Добавьте элемент «Модуль» при помощи кнопки «+ Добавить».


Рисунок 1 — Добавить «Модуль» 

![Рисунок 1 — Добавить «Модуль»](../../media/upload/bl21dci0jsizumynjtikgmxgs1d318pa.png)  


  3. Заполните обязательные поля на странице свойств созданного модуля:
     * «Код» — «UsrModalPageCss»;
     * «Заголовок» — «Стили модального окна».


Рисунок 2 — Свойства модуля стилей отображения 

![Рисунок 2 — Свойства модуля стилей отображения](../../media/upload/wkk1u16r2wsyrzd3do80e83h9r5ihpl0.png)

  4. В созданном модуле перейдите на узел «LESS» предназначенный для реализации стилей отображения.


Рисунок 3 — Открыть узел «LESS» 

![Рисунок 3 — Открыть узел «LESS»](../../media/upload/39rvd97b97toh48d15p7emlgmdkawtgz.png)  


  5. В редакторе кода реализуйте код класса стиля отображения:


UsrModalPageCss.less:

// Контекст: стили контейнера контента страницы модального окна (flex, позиционирование).

```less
.modal-box-page-content-container {
	display: flex;
	width: 95%;
	position: absolute;
	bottom: 10px;
	left: 10px;
	flex-direction: column;
}
```

    
    

  6. Сохраните изменения внесенные в редакторе при помощи кнопки «Сохранить».


## Реализовать страницу модального окна

Модальное окно в данном примере будет модулем, реализующим модель представления страницы в контейнере модуля «ModalBox». Страница будет содержать: 

  * Заголовок модального окна;
  * Кнопку вызова информационно окна с текущей датой;
  * Кнопку закрытия модального окна.


В схеме страницы модального окна будут реализованы следующие методы: 

  * **init(callback, scope)** — метод инициализации модуля. Необходим для корректной работы страницы без родительского объекта.
  * **onCloseButtonClick()** — метод-обработчик нажатия на кнопку «Закрыть». Инициирует вызов функции «close()» модуля контейнера модального окна — «ModalBox».
  * **onShowDateButtonClick()** — метод-обработчик нажатия на кнопку «Показать текущую дату». Получает значение текущей даты в формате день-месяц-год при помощи функций фреймворка «ExtJS» и выводит его на экран при помощи стандартного информационного окна BPMSoft посредством вызова метода **this.showInformationDialog(text)**.


Для реализации страницы модального окна выполните следующие шаги: 

  1. В разделе «Управление конфигурацией» выберите пользовательский пакет, в котором велась разработка на прошлых этапах;
  2. Добавьте элемент «Модель представления страницы» при помощи кнопки «+Добавить».


Рисунок 4 — Добавить «Модель представления страницы» 

![Рисунок 4 — Добавить «Модель представления страницы»](../../media/upload/jlznsit077h54yvfvrnwxkt3hl42sltt.png)  


  3. В свойствах создаваемого элемента заполнить обязательные поля:
     * «Код» — «UsrModalPage»;
     * «Заголовок» — «Страница модального окна».


Рисунок 5 — Свойства «Модели представления страницы» модального окна 

![Рисунок 5 — Свойства «Модели представления страницы» модального окна](../../media/upload/iorvm8btnytlhbj3jhcfkpi78vdgqunu.png)

  4. Добавьте в узел «Локализуемые строки» отображаемые значение для подписей на элементах модального окна: 
     * Заголовок: 
       * «Код» — «UsrHeaderCaption»;
       * «Значение» — «Модальное окно».
     * Кнопка вызова окна с текущей датой: 
       * «Код» — «UsrShowDateButtonCaption»;
       * «Значение» — «Показать текущую дату».
     * Кнопка «Закрыть»: 
       * «Код» — «UsrCloseButtonCaption»;
       * «Значение» — «Закрыть».
  5. В редакторе кода реализуйте страницу модального окна:


UsrModalPage.js:

// Контекст: страница модального окна с заголовком, кнопкой даты и кнопкой закрытия.
// Предусловия: модуль UsrModalPageCss, локализуемые строки UsrHeaderCaption, UsrShowDateButtonCaption, UsrCloseButtonCaption.

```javascript
define("UsrModalPage", ["ModalBox","css!UsrModalPageCss"], function(ModalBox) {
        return {
            methods: {
                /** Метод инициализации модуля. */
                init: function (callback, scope) {
                    this.callParent( arguments );
                    },
                /** Метод-обработчик нажатия на кнопку "Закрыть". */
                onCloseButtonClick: function() {
                    ModalBox.close();
                    },
                /** Метод-обработчик нажатия на кнопку "Показать текущую дату". */
                onShowDateButtonClick: function() {
                    // Получение текущей даты.
                    const date = this.Ext.Date.format(new Date(), "d-m-Y");
                    // Вывод информационного модального окна.
                    this.showInformationDialog("Текущая дата: " + date);
                    }
                },
            diff: [
                // Контейнер заголовка.
                {
                    "operation": "insert",
                    "name": "HeaderContainer",
                    "index": 0,
                    "values": {
                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                        "wrapClass": ["header", "modal-box-page-header-container"],
                        "items": []
                        }
                    },
                // Контейнер лейбла заголовка.
                {
                    "operation": "insert",
                    "parentName": "HeaderContainer",
                    "propertyName": "items",
                    "name": "HeaderCaptionContainer",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                        "wrapClass": ["header-name-container"],
                        "items": []
                        }
                    },
                // Лэйбл заголовка.
                {
                    "operation": "insert",
                    "parentName": "HeaderCaptionContainer",
                    "propertyName": "items",
                    "name": "HeaderCaption",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.LABEL,
                        "caption": {"bindTo": "Resources.Strings.UsrHeaderCaption"},
                        }
                    },
                // Обертка контейнера контента.
                {
                    "operation": "insert",
                    "index": 1,
                    "name": "CardContentWrapper",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                        "wrapClass": ["modal-box-card-content-wrap"],
                        "items": []
                        }
                    },
                // Контейнер контента.
                {
                    "operation": "insert",
                    "parentName": "CardContentWrapper",
                    "propertyName": "items",
                    "name": "CardContentContainer",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                        /* Использование кастомного класса-обертки стилей 
                        из модуля "UsrModalPageCss" стилей для содержимого контейнера контента. */
                        "wrapClass": ["modal-box-page-content-container"],
                        "items": []
                        }
                    },
                // Кнопка для вызова информационного окна с датой.
                {
                    "operation": "insert",
                    "parentName": "CardContentContainer",
                    "name": "ShowDateButton",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.BUTTON,
                        "style": BPMSoft.controls.ButtonEnums.style.TRANSPARENT,
                        "click": {
                            bindTo: "onShowDateButtonClick"
                            },
                        "markerValue": "ShowDateButton",
                        "caption": {"bindTo": "Resources.Strings.UsrShowDateButtonCaption"},
                        "enabled": true,
                        },
                    "index": 0
                    },
                // Кнопка закрытия модального окна.
                {
                    "operation": "insert",
                    "name": "CloseButton",
                    "parentName": "CardContentContainer",
                    "propertyName": "items",
                    "values": {
                        "click": {
                            "bindTo": "onCloseButtonClick"
                            },
                        "itemType": BPMSoft.ViewItemType.BUTTON,
                        "style": BPMSoft.controls.ButtonEnums.style.TRANSPARENT,
                        "markerValue": "CloseButton",
                        "caption": {"bindTo": "Resources.Strings.UsrCloseButtonCaption"},
                        "classes": {
                            "wrapperClass": ["close-btn"]
                            }
                        }
                    }
                ]
            };
        });
```

    
    

  6. Сохраните изменения внесенные в редакторе при помощи кнопки «Сохранить».


## Реализовать модуль загрузки модального окна

Для корректной работы модального окна с использованием в качестве контейнера модуль «ModalBox» необходимо создать модуль, реализующий наследование с переопределением методов из модуля **BaseSchemaModule**. 

  1. В разделе «Управление конфигурацией» выберите пользовательский пакет, в котором велась разработка на прошлых этапах;
  2. Добавьте элемент «Модуль» при помощи кнопки «+ Добавить».


Рисунок 6 — Добавить «Модуль» загрузки модального окна 

![Рисунок 6 — Добавить «Модуль» загрузки модального окна](../../media/upload/bl21dci0jsizumynjtikgmxgs1d318pa.png)  


  3. Заполните обязательные поля на странице свойств созданного модуля:
     * «Код» — «UsrModalModule»;
     * «Заголовок» — «Модуль модального окна».


Рисунок 7 — Свойства модуля модального окна 

![Рисунок 7 — Свойства модуля модального окна](../../media/upload/jkng4xm8g3tsuthe70g4jzbvok964ijy.png)

  4. В редакторе кода реализуйте логику модуля модального окна:


UsrModalModule.js:

// Контекст: модуль-контейнер модального окна на базе BaseSchemaModule, рендер в ModalBox.
// Результат: при вызове открывается модальное окно со схемой UsrModalPage.

```javascript
define("UsrModalModule", ["ModalBox", "BaseSchemaModuleV2"],
    function(ModalBox) {
        Ext.define("BPMSoft.configuration.UsrModalModule", {
                extend: "BPMSoft.BaseSchemaModule",
                alternateClassName: "BPMSoft.UsrModalModule",
                /**
                * @inheritDoc BPMSoft.BaseSchemaModule#generateViewContainerId
                * @overridden
                */
                generateViewContainerId: false,
                /**
                * @inheritDoc BPMSoft.BaseSchemaModule#initSchemaName
                * @overridden
                */
                initSchemaName: function() {
                    this.schemaName = "UsrModalPage";
                    },
                /**
                * @inheritDoc BPMSoft.BaseSchemaModule#initHistoryState
                * @overridden
                */
                initHistoryState: BPMSoft.emptyFn,
                });
        return BPMSoft.UsrModalModule;
        });
```

    
    

  5. Сохраните изменения в редакторе кода при помощи кнопки «Сохранить».


## Реализовать замещающую модель представления активности

Для вызова модального окна для данного примера используется кнопка на панели инструментов карточки редактирования активности, которая инициирует загрузку модуля модального окна. 

Для корректного отображения кнопки в совмещённом режиме создать кнопку. См. [Добавить кнопку на панель инструментов раздела](../knopka/dobavit-knopku-na-panel-instrumentov-razdela.md).

Реализуйте замещающую модель представления страницы редактирования активности при помощи следующей инструкции: 

  1. В разделе «Управление конфигурацией» выберите пользовательский пакет, в котором велась разработка на прошлых этапах;
  2. Добавьте элемент «Замещающая модель представления» при помощи кнопки «+Добавить».


Рисунок 8 — Добавить «Замещающую модель представления» 

![Рисунок 8 — Добавить «Замещающую модель представления»](../../media/upload/s8te4kxpr2adizwyvk90w8frr8pf4jxz.png)  


  3. В свойствах создаваемого элемента заполнить обязательное поле: 
     * «Родительский объект» — «ActivityPageV2»;
     * Поля «Код» и «Заголовок» заполнятся автоматически после выбора родительского объекта.


Рисунок 9 — Свойства «Замещающей модели представления» активности 

![Рисунок 9 — Свойства «Замещающей модели представления» активности](../../media/upload/y3bxordu1lhlrdwldjmqawuav6bobayy.png)

  4. Добавьте в узел «Локализуемые строки» отображаемые значение для подписи на кнопке вызова модельного окна: 
     * «Код» — «UsrOpenModalButtonCaption»;
     * «Значение» — «».
  5. В редакторе кода реализуйте логику замещающей модели представления активности:


ActivityPageV2.js:

// Контекст: вызов модального окна по кнопке; загрузка UsrModalModule в контейнер ModalBox.
// Предусловия: UsrModalModule, UsrModalPage, локализуемая строка UsrOpenModalButtonCaption.

```javascript
define("ActivityPageV2", ["ModalBox"], function(ModalBox) {
        // Подключение модуля "ModalBox" для использования его функциональности в коде.
        return {
            entitySchemaName: "Activity",
            // Методы модели представления раздела.
            methods: {
                // Метод инициализирующий загрузку модуля модального окна.
                loadModalPage: function() {
                    // Сохранение sandbox для дальнейшего использования в callback функции выгрузки модуля.
                    let sandbox = this.sandbox;
                    // Конфигурация отображения модального окна.
                    let config = {
                        widthPixels: 450,
                        heightPixels: 130
                        };
                    // Название схемы модуля модального окна.
                    const moduleName = "UsrModalModule";
                    // Формирование идентификатора модального окна.
                    const moduleId = this.sandbox.id + "_" + moduleName;
                    // Указание в качестве контейнера для рендера модального окна модуля "ModalBox".
                    const renderTo = ModalBox.show(config, function() {
                            // Callback-функция выгрузки модуля.
                            sandbox.unloadModule(moduleId, renderTo);
                            });
                    // Загрузка модуля модального окна.
                    this.sandbox.loadModule(moduleName, {
                            id: moduleId,
                            renderTo: renderTo
                            });
                    },
                // Метод-обработчик нажатие на кнопку "OpenModalButton"
                onOpenModalButtonClick: function() {
                    this.loadModalPage();
                    },
                },
            diff: /**SCHEMA_DIFF*/ [
                // Добавление кнопки для открытия модального окна в список модификаций (diff) страницы редактирования контакта.
                {
                    // Операция — добавление.
                    "operation": "insert",
                    // Название кнопки для текущей страницы, должно быть уникальным в рамках одного массива модификаций. 
                    "name": "OpenModalButton",
                    // Параметры добавляемого значения. 
                    "values": {
                        // Тип данных — кнопка.
                        "itemType": BPMSoft.ViewItemType.BUTTON,
                        // Надпись на кнопке.
                        "caption": {"bindTo": "Resources.Strings.UsrOpenModalButtonCaption"},
                        // Обработка нажатия на кнопку.
                        "click": {
                            // Вызов метода после нажатия на кнопку.
                            "bindTo": "onOpenModalButtonClick"
                            },
                        // Активна ли кнопка.
                        "enabled": true,
                        // Стиль для корректировки отступа для кнопки. 
                        "classes": { "textClass": ["actions-button-margin-right"] },
                        // Параметры отображения на странице.
                        "layout": {
                            "column": 1,
                            "row": 12,
                            "colSpan": 2,
                            "rowSpan": 1
                            }
                        },
                    // Название контейнера для рендера кнопки. 
                    "parentName": "LeftContainer",
                    // Свойство контейнера, в которое будет добавлена кнопка.
                    "propertyName": "items",
                    // Порядковый номер нового элемента в контейнере.
                    "index": 5
                    },
                ] /**SCHEMA_DIFF*/
            };
        });
```

    
    

  6. Сохраните изменения внесенные в схему при помощи кнопки «Сохранить».


## Результат выполнения примера

Рисунок 10 — Вызов модального окна 

![](../../media/other/Реализация модального окна. Рисунок 10.gif)

## Связанные темы

- [Модальное окно](modalnoe-okno.md) — обзор модальных окон.
