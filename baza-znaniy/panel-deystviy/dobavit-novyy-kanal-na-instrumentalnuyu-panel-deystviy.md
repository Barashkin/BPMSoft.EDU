---
title: "Добавление нового канала на инструментальную панель действий"
description: "Добавление пользовательского канала на панель действий с логикой фиксации результатов звонка."
keywords: [панель действий, канал, SectionActionsDashboard, BpmCallMessagePublisher]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Панель действий"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/panel-deystviy/dobavit-novyy-kanal-na-instrumentalnuyu-panel-deystviy/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Панель действий***

[↑ К оглавлению](../../INDEX.md)

# Добавление нового канала на инструментальную панель действий

> **Назначение:** добавление на панель действий нового пользовательского канала с функциональностью фиксации результатов звонка; в качестве контакта по умолчанию используется значение поля «Ответственный».

Задача: на панель действий добавить новый пользовательский канал. Канал должен повторять функциональность базовой логики фиксации результатов звонка (канал **CallMessagePublisher**). В качестве контакта по умолчанию использовать значение поля «Ответственный». 

## Создание схемы модели представления «SectionActionsDashboard» (Панель действий)

  1. Перейдите на вкладку «Дизайнер системы» ![Дизайнер системы](../../media/upload/clzdw8vgejg39c4cdqzdydjc0ijv604r.svg), затем «Управление конфигурацией» и выберите нужный пакет для реализации функциональности.
  2. Создайте замещающую модель для модели представления панели действий. Для этого выберите вкладку «Добавить» → «Замещающая модель представления».


Рисунок 1 — Создание замещающей модели представления 

![Рисунок 1 — Создание замещающей модели представления](../../media/upload/f7ma30hsni5dqas268b4dz1rch2045xm.bmp)

  3. В новом окне заполните все необходимые поля для настройки замещающей модели представления. См. [Замещение конфигурационных элементов](../zameshchenie-konfiguratsionnykh-elementov/zameshchenie-konfiguratsionnykh-elementov.md):
     * «Код» — «SectionActionsDashboard»;
     * «Заголовок» — «SectionActionsDashboard»;
     * «Родительский объект» — «SectionActionsDashboard (SectionActionsDashboard)».


Рисунок 2 — Заполнение полей замещающей схемы 

![Рисунок 2 — Заполнение полей замещающей схемы](../../media/upload/7l8b1bem1gkn3cp8ue3udtw58bfetpkd.bmp)

  4. Для визуального добавления нового канала на панель действий добавьте в свойстве **diff** модели представления добавьте новую вкладку **BpmCallMessageTab** и контейнер **BpmCallMessageTabContainer** , а также укажите модуль, который будет отрисовываться в данном канале.
  5. Для реализации добавления нового канала добавьте необходимые методы в свойство модели представления **methods** : 
     * **getExtendedConfig** — базовый метод, который определяет конфигурацию вкладок панели действий. Для вкладки **BpmCallMessageTab** необходимо указать конфигурационный объект с настройками новой вкладки;
     * **onGetRecordInfoForPublisher** — базовый метод, который определяет объект для публикации. В методе с помощью свойства дополнительных параметров **additionalInfo** передайте значение ответственного текущей записи;
     * **getSectionPublishers** — базовый метод, который определяет список издателей сообщений.


Исходный код схемы:

// Контекст: замещающая модель панели действий с новым каналом BpmCall.
// Предусловия: пакет с ресурсами SectionActionsDashboardResources, модуль BpmCallMessagePublisherModule.

```javascript
define("SectionActionsDashboard", ["SectionActionsDashboardResources", "BpmCallMessagePublisherModule"], function(resources) {
        return {
            /** 
            * Методы модели представления. 
            */
            methods: {
                /** 
                * Переопределение базового метода для добавления нового канала. 
                */
                getExtendedConfig: function() {
                    /* Вызов родительского метода. */
                    let config = this.callParent(arguments);
                    /* Получение изображений из ресурсов панели действий. */
                    const resourcesImages = resources.localizableImages;
                    /* Конфигурационный вкладки канала. */
                    config.BpmCallMessageTab = {
                        /* Изображение вкладки. */
                        "ImageSrc": this.BPMSoft.ImageUrlBuilder.getUrl(resourcesImages.CallMessageTabImage),
                        /* Значение маркера. */
                        "MarkerValue": "bpm-call-message-tab",
                        /* Выравнивание. */
                        "Align": this.BPMSoft.Align.RIGHT,
                        /* Тег. */
                        "Tag": "BpmCall"
                        };
                    return config;
                    },
                
                /** 
                * Переопределение базового метода получения информации записи страницы редактирования. 
                */
                onGetRecordInfoForPublisher: function() {
                    /* Вызов родительского метода. */
                    let info = this.callParent(arguments);
                    /* передача значения поля "Ответственный" в качестве дополнительного параметра. */
                    info.additionalInfo.owner = this.getMasterEntityParameterValue("Owner");
                    return info;
                    },
                
                /** 
                * Переопределение базового метода для добавления канала в список издателей сообщений. 
                */
                getSectionPublishers: function() {
                    var publishers = this.callParent(arguments);
                    publishers.push("BpmCall");
                    return publishers;
                    }
                },
            /**
            * Конфигурация визуального отображения элементов модели представления.
            */
            diff: /**SCHEMA_DIFF*/[
                /* Добавление новой вкладки BpmCallMessageTab. */
                {
                    /* Добавление нового элемента на страницу. */
                    "operation": "insert",
                    /* Наименование элемента. */
                    "name": "BpmCallMessageTab",
                    /* Наименование родительского контейнера, в который добавляется элемент. */
                    "parentName": "Tabs",
                    /* Название свойства. */
                    "propertyName": "tabs",
                    "values": {
                        "items": []
                        }
                    },
                /* Добавление контейнера сообщений. */
                {
                    "operation": "insert",
                    "name": "BpmCallMessageTabContainer",
                    "parentName": "BpmCallMessageTab",
                    "propertyName": "items",
                    "values": {
                        /* Тип элемента — контейнер. */
                        "itemType": this.BPMSoft.ViewItemType.CONTAINER,
                        /* CSS-класс для контейнера. */
                        "classes": {
                            "wrapClassName": ["call-message-content"]
                            }
                        }
                    },
                /* Добавление модуля BpmCallMessageModule. */
                {
                    "operation": "insert",
                    "name": "BpmCallMessageModule",
                    "parentName": "BpmCallMessageTab",
                    "propertyName": "items",
                    "values": {
                        "classes": {
                            "wrapClassName": ["call-message-module", "message-module"]
                            },
                        /* Тип элемента — модуль. */
                        "itemType": this.BPMSoft.ViewItemType.MODULE,
                        /* Название модуля. */
                        "moduleName": "BpmCallMessagePublisherModule",
                        /* Привязка метода, выполняемого после отрисовки элемента. */
                        "afterrender": {
                            "bindTo": "onMessageModuleRendered"
                            },
                        /* Привязка метода, выполняемого после перерисовки элемента. */
                        "afterrerender": {
                            "bindTo": "onMessageModuleRendered"
                            }
                        }
                    }
                ]/**SCHEMA_DIFF*/
            };
        });
```

    
    

## Создание модели представления страницы BpmCallMessagePublisherPage

  1. Для отрисовки блока фиксации результатов звонка существует базовая модель представления **CallMessagePublisherPage**. Необходимо переопределить получение информации о контакте для установки значения по умолчанию поля «Контакт» пользовательского канала. Чтобы не изменять текущую логику страницы для основного канала панели уведомления создайте новую модель представления страницы. Для этого выберите вкладку «Добавить» → «Модель представления страницы».


Рисунок 3 — Создание модели представления страницы 

![Рисунок 3 — Создание модели представления страницы](../../media/upload/gge3ae4cy5wsdnu21ro3t82cq6xddcjn.bmp)

  2. В новом окне заполните все необходимые поля для настройки модели представления страницы. В нашем случае в поле «Родительский объект» выбираем схему «SectionActionsDashboard».
     * «Код» — «BpmCallMessagePublisherPage»;
     * «Заголовок» — «BpmCallMessagePublisherPage»;
     * «Родительский объект» — «CallMessagePublisherPage».


Рисунок 4 — Заполнение полей модели представления страницы 

![Рисунок 4 — Заполнение полей модели представления страницы](../../media/upload/znass672nesfu0pk7v9ctu2zixoyiy95.bmp)

  3. Для смены значения контакта по умолчанию для канала переопределите базовый метод **«setDefaultContact»** схемы **«CallMessagePublisherPage»**. 


Исходный код схемы:

// Контекст: установка контакта по умолчанию из additionalInfo.owner.
// Предусловия: страница вызывается из панели действий, в config передаётся additionalInfo.

```javascript
define("BpmCallMessagePublisherPage", [], function() {
        return {
            /** 
            * Наименование схемы объекта. 
            */
            entitySchemaName: "Activity",
            /** 
            * Методы модели представления. 
            */
            methods: {
                /** 
                * Установка контакта по умолчанию. 
                */
                setDefaultContact: function() {
                    /* Получение конфигурации записи объекта страницы редактирования. */
                    const config = this.getListenerRecordData();			
                    if (!config) {
                        return;
                        }
                    /* Получение дополнительной информации. */
                    const additionalInfo = config.additionalInfo;
                    /* Получение контакта. */
                    const contact = this.getContactLookupValue(additionalInfo && additionalInfo.owner);
                    /* Установка значения по умолчанию. */
                    this.set("Contact", contact);
                    }
                }
            };
        });
```

    
    

## Создание модуля BpmCallMessagePublisherModule

Модуль **BpmCallMessagePublisherModule** служит контейнером для прорисовки в схеме панели действий **SectionActionsDashboard** страницы канала **BpmCallMessagePublisherPage**. 

  1. Создайте новый модуль системы. Для этого выберите вкладку «Добавить» → «Модуль».


Рисунок 5 — Создание модуля 

![Рисунок 5 — Создание модуля](../../media/upload/v5e3ch0h6xf1c9h3xxog9afccnqx1iyk.bmp)

  2. В новом окне заполните все необходимые поля для настройки модуля. 
     * «Код» — «BpmCallMessagePublisherModule»;
     * «Заголовок» — «BpmCallMessagePublisherModule».


Исходный код схемы:

// Контекст: модуль-контейнер для страницы BpmCallMessagePublisherPage на панели действий.
// Результат: в канале отображается блок фиксации результатов звонка.

```javascript
define("BpmCallMessagePublisherModule", ["BaseMessagePublisherModule"], function() {
        /**
        * Определение нового класса. 
        */
        Ext.define("BPMSoft.configuration.BpmCallMessagePublisherModule", {
                /* Базовый класс. */
                extend: "BPMSoft.BaseMessagePublisherModule",
                /* Сокращенное имя класса. */
                alternateClassName: "BPMSoft.BpmCallMessagePublisherModule",
                /* Инициализация страницы, которая будет отрисовываться в данном модуле. */
                initSchemaName: function() {
                    this.schemaName = "BpmCallMessagePublisherPage";
                    }
                });
        /* Возвращает объект класса, определенного в модуле. */
        return BPMSoft.BpmCallMessagePublisherModule;
        });
```

    
    

## Результат реализации функциональности

После выполнения всех пунктов разработки рекомендуется очистить кэш браузера и обновить страницу. 

В результате на панель уведомления был добавлен новый пользовательский канал. Значением по умолчанию для контакта канала устанавливается значение из поля «Ответственный». 

Рисунок 6 — Отображение нового канала панели действий 

![Рисунок 6 — Отображение нового канала панели действий](../../media/upload/e0kz1uy98u942r3c804261i5alpchh49.png)

## Ресурсы

[Пакет с реализацией примера](https://educloud.omnichannel.ru/s/LjnmPMkefqfZHNG/download)

## Связанные темы

- [Замещение конфигурационных элементов](../zameshchenie-konfiguratsionnykh-elementov/zameshchenie-konfiguratsionnykh-elementov.md) — создание замещающих схем.
- [Панель действий](panel-deystviy.md) — обзор панели действий.
- [Добавление инструментальной панели действий](dobavit-instrumentalnuyu-panel-deystviy.md) — добавление панели на страницу.
- [Настройка подбора мультиязычных шаблонов email-сообщений](nastroit-podbor-multiyazychnykh-shablonov-email-soobshcheniy.md) — подбор шаблона по языку.
