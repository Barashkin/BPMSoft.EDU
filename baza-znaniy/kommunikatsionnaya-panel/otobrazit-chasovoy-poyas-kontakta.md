---
title: "Отображение часового пояса контакта"
description: "Добавление отображения часового пояса и времени контакта на вкладку «Звонки» коммуникационной панели."
keywords: [коммуникационная панель, TimezoneMixin, TimezoneGenerator, CTI]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Коммуникационная панель"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/kommunikatsionnaya-panel/otobrazit-chasovoy-poyas-kontakta/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Коммуникационная панель***

[↑ К оглавлению](../../INDEX.md)

# Отображение часового пояса контакта

> **Назначение:** отображение часового пояса и текущего времени контакта на коммуникационной панели (вкладка «Звонки») для быстрого доступа при работе с контактами в разных временных зонах.

Для быстрого доступа к информации отображение времени контакта можно добавить непосредственно на коммуникационную панель. Используются миксин **TimezoneMixin** и модуль **TimezoneGenerator**. Для отображения данной информации используется миксин**«TimezoneMixin»** и модуль **«TimezoneGenerator»**. 

Рисунок 1 — Пример выполнения задачи 

![Рисунок 1 — Пример выполнения задачи](../../media/upload/ox8s1a5xvhrdz1dcvneja3stbwtczfnt.png)  


Доработку возможно осуществить только для продуктов, содержащих пакет «CTIBase». 

## Описание примера

Добавляется контейнер с отображением часового пояса и текущего времени для удобства совершения звонков контактам из разных часовых поясов. Контейнер с отображением часового пояса будет добавлен на вкладку «Звонки» (CTI Panel) в контейнеры элементов истории звонков и поиска номера телефона, чтобы убрать необходимость проверять эту информацию в разделе Контакты. 

## Выполнение примера

### 1\. Создать схемы замещающих моделей представления

Создать две схемы замещающей модели представления с родительскими объектами «CommunicationHistoryItem» и «SubscriberSearchResultItem». Указать свойства схем по рисункам ниже. См. [Разработка конфигурационных элементов](../vstroennye-instrumenty/razrabotka-konfiguratsionnykh-elementov.md). 

Рисунок 2 — Свойства замещающей схемы «CommunicationHistoryItem» 

![Рисунок 2 — Свойства замещающей схемы «CommunicationHistoryItem»](../../media/upload/0xinkaxwro30uohb32zlsrl18au7dzks.png)

Рисунок 3 — Свойства замещающей схемы «SubscriberSearchResultItem» 

![Рисунок 3 — Свойства замещающей схемы «SubscriberSearchResultItem»](../../media/upload/rgx9lg5u4k376c35othicok57bh6xgw1.png)

### 2\. Добавить зависимости созданным схемам

Для выполнения поставленной задачи необходимо добавить зависимости созданным схемам: 

  * Модуль **«TimezoneGenerator»** — генерирует компонент «Часовой пояс» на странице;
  * Миксин **«TimezoneMixin»** — осуществляет поиск часового пояса переданного в него пользователя.


### 3\. Реализовать логику поиска часового пояса для контактов

Для осуществления поиска нужной информации для каждого контакта: 

  * Добавьте на схему новый атрибут **«IsShowTimeZone»** , отвечающий за необходимость отображения часового пояса и времени.
  * Создайте метод **«isContactType()»** для проверки, что абонентом является контакт.
  * Переопределите базовый метод **«constructor()»** в обеих схемах. Реализуйте в нем вызов: 
    * его базового метода;
    * метода **«isContactType()»** с заполнением атрибута **«IsShowTimeZone»** его возвращаемым значением;
    * метода **«init(contactId)»** с аргументом **«contactId»** , являющимся уникальным идентификатором контакта.


В ходе выполнения методы проверят контакт на необходимость отображения часового пояса и вызовут метод миксина, который заполнит два его атрибута: 

  * **«TimeZoneCaption»** — хранит в себе название временной зоны и текущее время переданного контакта;
  * **«TimeZoneCity»** — хранит в себе название города, по которому определена временная зона переданного контакта.


Пример схемы CommunicationHistoryItem:

// Контекст: отображение часового пояса контакта в элементе истории звонков.
// Предусловия: замещающие схемы CommunicationHistoryItem и SubscriberSearchResultItem, модуль TimezoneGenerator, миксин TimezoneMixin.

```javascript
define("CommunicationHistoryItem", ["TimezoneGenerator", "TimezoneMixin"], function () {
        return {
            // Блок для создания атрибутов.
            attributes: {
                // Название атрибута, который отвечает за состояние отображения элемента часового пояса.
                "IsShowTimeZone": {
                    // Тип данных атрибута.
                    "dataValueType": BPMSoft.DataValueType.BOOLEAN,
                    // Тип атрибута в модели.
                    "type": BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN,
                    // Значение по умолчанию.
                    "value": true
                    }
                },
            // Блок для подключения миксинов.
            mixins: {
                // Подключение миксина.
                TimezoneMixin: "BPMSoft.TimezoneMixin"
                },
            // Блок для определения методов.
            methods: {
                /**
                * Конструктор класса.
                */
                constructor: function () {
                    // Вызов базового конструктора.
                    this.callParent(arguments);
                    // Признак того, что абонент является контактом.
                    let isContact = this.isContactType();
                    // Если абонент — контакт, то элемент отображается.
                    this.set("IsShowTimeZone", isContact);
                    // Если абонент — контакт.
                    if (isContact) {
                        // Идентификатор контакта.
                        let contactId = this.get("Contact").value;
                        // Поиск часового пояса контакта.
                        this.mixins.TimezoneMixin.init.call(this, contactId);
                        }
                    },
                /**
                * Возвращает признак того, что абонент — контакт.
                */
                isContactType: function () {
                    // Тип текущего абонента.
                    let type = this.get("Type");
                    // Тип абонента - Контакт 
                    const typeContact = "Contact";
                    // Возвращает результат сравнения.
                    return type === typeContact;
                    }
                },
            };
        });
```

    
    

Пример схемы SubscriberSearchResultItem:

```javascript
define("SubscriberSearchResultItem", ["TimezoneGenerator", "TimezoneMixin",], function () {
        return {
            // Блок для создания атрибутов.
            attributes: {
                // Название атрибута, который отвечает за состояние отображения элемента часового пояса.
                "IsShowTimeZone": {
                    // Тип данных атрибута.
                    "dataValueType": BPMSoft.DataValueType.BOOLEAN,
                    // Тип атрибута в модели.
                    "type": BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN,
                    // Значение по умолчанию.
                    "value": true
                    }
                },
            // Блок для подключения миксинов.
            mixins: {
                // Подключение миксина.
                TimezoneMixin: "BPMSoft.TimezoneMixin"
                },
            // Блок для определения методов.
            methods: {
                /**
                * Конструктор класса.
                */
                constructor: function () {
                    // Вызов базового конструктора.
                    this.callParent(arguments);
                    // Признак того, что абонент является контактом.
                    let isContact = this.isContactType();
                    // Если абонент — контакт, то элемент отображается.
                    this.set("IsShowTimeZone", isContact);
                    // Если абонент — контакт.
                    if (isContact) {
                        // Идентификатор контакта.
                        let contactId = this.get("Contact").value;
                        // Поиск часового пояса контакта.
                        this.mixins.TimezoneMixin.init.call(this, contactId);
                        }
                    },
                /**                           
                * Возвращает признак того, что абонент — контакт.
                */
                isContactType: function () {
                    // Тип текущего абонента.
                    let type = this.get("Type");
                    // Тип абонента - Контакт 
                    const typeContact = "Contact";
                    // Возвращает результат сравнения.
                    return type === typeContact;
                    }
                },
            };
        });
```

    
    

### 4\. Добавить контейнер для конфигурационного объекта часового пояса контакта

Добавьте в массив модификаций **«diff»** новый контейнер для объекта, отображающего необходимую информацию. Привяжите его параметр **«visible»** к атрибуту **«IsShowTimeZone»** , чтобы контейнер генерировался на странице только по необходимости, а также заполните параметр **«wrapClass»** для последующего редактирования стилей. Параметру **«index»** установите значение = 2, чтобы контейнер отображался между данными о контакте и его телефонами. 

Пример массива модификаций для обеих схем:

// Контекст: добавление контейнера с часовым поясом в diff; visible привязан к IsShowTimeZone.

```javascript
diff: [{
	"operation": "insert",
	"parentName": "CommunicationHistoryItemContainer",
	"propertyName": "items",
	"name": "TimezoneContact",
	"values": {
		"itemType": BPMSoft.ViewItemType.CONTAINER,
		"generator": "TimezoneGenerator.generateTimeZone",
		"visible": {
			"bindTo": "IsShowTimeZone"
		},
		"wrapClass": ["subscriber-data", "timezone"],
		"timeZoneCaption": {
			"bindTo": "TimeZoneCaption"
		},
		"timeZoneCity": {
			"bindTo": "TimeZoneCity"
		}
	},
	"index": 2
}]
```

    
    

После реализации этих шагов, на вкладке «Звонки» коммуникационной панели отобразится часовой пояс и время. 

Рисунок 4 — Пример отображения часового пояса и времени 

![Рисунок 4 — Пример отображения часового пояса и времени.png](../../media/upload/oqgfjm8f1do2c05jk8fbdvl6g61nl754.png)

### 5\. Добавить стили отображения

В ранее добавленном контейнере, в его параметре «wrapClass» есть два CSS класса: **«subscriber-data»** и **«timezone»**. Их можно использовать, чтобы изменить свойства отображения созданного контейнера так, как это требуется. 

Для этого создайте два новых модуля, каждый из которых будет соответствовать своей схеме. Укажите их свойства, как указанно на рисунках ниже (Рисунок 5 и Рисунок 6). 

Рисунок 5 — Свойства модуля «UsrCommunicationHistoryItemCSS» для схемы «CommunicationHistoryItem» 

![Рисунок 5 — Свойства модуля «UsrCommunicationHistoryItemCSS» для схемы «CommunicationHistoryItem»](../../media/upload/sr9lvsuwymwm85ayhw5uz6jeeviturrg.png)

Рисунок 6 — Свойства модуля «UsrSubscriberSearchResultItemCSS» для схемы «SubscriberSearchResultItem» 

![Рисунок 6 — Свойства модуля «UsrSubscriberSearchResultItemCSS» для схемы «SubscriberSearchResultItem»](../../media/upload/fpy68dx0a299jdiet1pyvgkrw1hbogpp.png)

На вкладке **«LESS»** созданных модулей добавить CSS-селекторы классов. Например:

```css
.ctiPanelMain .communication-history-items-list-container .timezone {
	padding-top: 13px;
	margin-left: -30px;
	display: inline-flex;
	flex-direction: row;
	align-items: center;
}
/* Настройка стилей для отображения времени контакта.*/
.ctiPanelMain .communication-history-items-list-container .timezone-caption {
    /* Отступ слева.*/
    padding-left: 10px;
    /* Цвет текста.*/
    color: #ffae00;
    /* Шрифт текста — жирный.*/
    font-weight: bold;
    }
/* Настройка стилей для отображения города контакта.*/
.ctiPanelMain .communication-history-items-list-container .timezone-city {
    /* Отступ слева.*/
    padding-left: 10px;
    }

/* Настройка стилей для отображения добавляемого элемента.*/
.ctiPanelMain .search-result-items-list-container .timezone {
    /* Отступ сверху.*/
    padding-top: 13px;
    /* Отрицательный отступ слева */
    margin-left: -30px;
    /* Отображение блока в виде inline-flex */
    display: inline-flex;
    /* Позиционирование элементов в строку в flex */
    flex-direction: row;
    /* Вертикальное центрирование элементов */
    align-items: center;
    }
/* Настройка стилей для отображения времени контакта.*/
.ctiPanelMain .search-result-items-list-container .timezone-caption {
    /* Отступ слева.*/
    padding-left: 10px;
    /* Цвет текста.*/
    color: #ffae00;
    /* Шрифт текста — жирный.*/
    font-weight: bold;
    }
/* Настройка стилей для отображения города контакта.*/
.ctiPanelMain .search-result-items-list-container .timezone-city {
    /* Отступ слева.*/
    padding-left: 10px;
    }
```

    
    

Также для загрузки этих модулей необходимо добавить код на их вкладке **«JS»** : 
      
```javascript
define("UsrCommunicationHistoryItemCSS", [], function () {
        return {};
        });

define("UsrSubscriberSearchResultItemCSS", [], function () {
        return {};
        });
```

    
    

После добавления стилей часовой пояс и время в истории звонков и при поиске будут выглядеть следующим образом: 

Рисунок 7 — Пример отображения часового пояса и времени с добавлением стилей 

![Рисунок 7 — Пример отображения часового пояса и времени с добавлением стилей.png](../../media/upload/067v7sf2z08nqdo3vq5n8322k3qzj8o8.png)

## Ресурсы

[ Пакет с выполненным примером](https://educloud.omnichannel.ru/s/8s0s5S5MOXbiymS/download)

## Связанные темы

- [Коммуникационная панель](kommunikatsionnaya-panel-elementy-interfeysa.md) — обзор панели.
