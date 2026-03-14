---
title: "Создание пользовательской мини-карточки"
description: "Мини-карточка просмотра записи раздела «Сотрудники» с полями ФИО, должность, начало карьеры и кнопкой создания активности."
keywords: [мини-карточка, BaseMiniPage, BpmEmployeeMiniPage, diff]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Мини-карточка"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/mini-kartochka/sozdat-polzovatelskuyu-mini-kartochku/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Мини-карточка***

[↑ К оглавлению](../../INDEX.md)

# Создание пользовательской мини-карточки

> **Назначение:** реализация мини-карточки просмотра записи раздела «Сотрудники» с полями «ФИО», «Полное название должности», «Начало карьеры» и кнопкой вызова мини-карточки создания активности с предзаполненным полем «Связи».

Пример: мини-карточка сотрудника с указанными полями и кнопкой создания активности.

## Создание схемы для мини-карточки

  1. Перейдите на вкладку «Дизайнер системы» ![Дизайнер системы](../../media/upload/ib2wjyw1jlaezpxjb7j7xzi4k0u7p1gp.svg), затем «Управление конфигурацией» и откройте пакет, в который необходимо внести изменения.
  2. Создайте новую модель представления страницы «Добавить» → «Модель представления страницы» (Рисунок 1).


Рисунок 1 — Создание модели представления страницы 

![Рисунок 1 — Создание модели представления страницы](../../media/upload/ujmdk6nefqc2heoq1epdvraf7vwc0406.png)  


  3. Заполните необходимые поля для настройки модели представления страницы (Рисунок 2): 
     * «Код» — «BpmEmployeeMiniPage»;
     * «Заголовок» — «Мини-карточка раздела "Сотрудники"»;
     * «Родительский объект» — «BaseMiniPage (BaseMiniPage)».


Рисунок 2 — Заполнение полей для модели представления 

_![Рисунок 2 — Заполнение полей для модели представления](../../media/upload/kso8y93426pd9rk9ybqb7014v5fjbpl1.png)  


_

## Добавление полей на мини-карточку

Заполните необходимый исходный код в ранее созданной схеме модели представления. 

  1. Для свойства  «entitySchemaName»  укажите наименование объекта, для которого создается мини-карточка. В нашем случае «Employee».
  2. Добавьте настройки выводимых полей в свойство модели «diff».


Основные контейнеры мини-карточки: 

  * **«MiniPage»** — основной контейнер мини-карточки;
  * **«HeaderContainer»** — контейнер для заголовка мини-карточки.


В качестве реализации примера в массив «diff» добавлены объекты для вывода полей с карточки выбранного сотрудника.  
В контейнер  «HeaderContainer»  выведено поле «ФИО», а в контейнер  «MiniPage»  выведены поля «Начало карьеры» и «Полное название должности». 

Исходный код схемы:
      
```javascript
define("BpmEmployeeMiniPage", [], function() {
        return {
            diff: /**SCHEMA_DIFF*/[
                {
                    "operation": "insert",
                    "name": "Name",
                    "parentName": "HeaderContainer",
                    "propertyName": "items",
                    "index": 0,
                    "values": {
                        "bindTo": "Name",
                        "labelConfig": {
                            "visible": false
                            },
                        "isMiniPageModelItem": true
                        }
                    },
                {
                    "operation": "insert",
                    "parentName": "HeaderContainer",
                    "propertyName": "items",
                    "name": "OpenCurrentContactButton",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.BUTTON,
                        /* Настройка обработчика для кнопки. */
                        "click": {
                            "bindTo": "openAddMiniPageActivity"
                            },
                        /* Настройка изображения кнопки. */
                        "imageConfig": {
                            /* Изображение предварительно необходимо добавить в ресурсы мини-карточки. */
                            "bindTo": "Resources.Images.AddActivity"
                            }
                        },
                    "index": 1
                    },
                {
                    "operation": "insert",
                    "name": "CareerStartDate",
                    "parentName": "MiniPage",
                    "propertyName": "items",
                    "values": {
                        "bindTo": "CareerStartDate",
                        "labelConfig": {
                            "visible": false
                            },
                        "isMiniPageModelItem": true,
                        "layout": {
                            "column": 0,
                            "row": 1,
                            "colSpan": 24
                            }
                        }
                    },
                {
                    "operation": "insert",
                    "name": "FullJobTitle",
                    "parentName": "MiniPage",
                    "propertyName": "items",
                    "values": {
                        "bindTo": "FullJobTitle",
                        "labelConfig": {
                            "visible": false
                            },
                        "isMiniPageModelItem": true,
                        "layout": {
                            "column": 0,
                            "row": 3,
                            "colSpan": 24
                            }
                        }
                    }
                ]/**SCHEMA_DIFF*/
            };
        });
```

    
    

## Создание функциональной кнопки на мини-карточке

Необходимо реализовать открытие мини-карточки на создание записи раздела «Активности». Также необходимо предзаполнить поле «Связи» контактом выбранной записи сотрудника. 

Для создания новой кнопки выполните следующие действия: 

  1. Реализуйте в свойстве diff элемент массива OpenAddMiniPageActivity, который содержит описание кнопки.
  2. Добавьте в ресурсы изображение для кнопки.
  3. Реализуйте в свойстве methods обработчики работы с открытием мини-карточки:
     * **initQueryColumns** — переопределение базового метода, который инициализирует набор колонок для записей реестра;
     * **openAddMiniPageActivity** — вызывает открытие мини-карточки на создание записи раздела «Активности». Также в методе осуществляется автоматическое предзаполнение поля «Связи» на мини-карточке «Активности».


Исходный код с обновленной функциональностью:
      
```javascript
define("BpmEmployeeMiniPage", [], function() {
        return {
            /**
            * Наименование схемы бизнес-объекта. 
            */
            entitySchemaName: "Employee",
            /**
            * Атрибуты модели представления. 
            */
            attributes: {
                "MiniPageModes": {
                    "value": [this.BPMSoft.ConfigurationEnums.CardOperation.VIEW]
                    }
                },
            /**
            * Методы модели представления. 
            */
            methods: {
                /**
                * Добавление колонки «Контакт» к загружаемым колонкам реестра.
                */
                initQueryColumns: function(esq) {
                    /* Вызов базового метода. */
                    this.callParent(arguments);
                    if(!esq.columns.any(c => c.columnPath === "Contact")) {
                        esq.addColumn("Contact");
                        }
                    },
                /**
                * Метод открытия мини-карточки создания записи раздела Активности.
                */
                openAddMiniPageActivity: function(){
                    /* Массив значений для предзаполнения полей мини-карточки. */
                    const valuePairs = [];
                    /* Значение поля «Контакт» текущей записи сотрудника. */
                    const contact = this.get("Contact");
                    /* Предзаполнение поля "Связи" мини-карточки "Активности". */
                    if(!Ext.isEmpty(contact) ) {
                        valuePairs.push({
                                name: "Contact",
                                value: contact
                                });
                        }
                    /* Открытие мини-карточки создания записи раздела Активности. */
                    this.openMiniPage({
                            recordId: BPMSoft.GUID_EMPTY,
                            operation: BPMSoft.ConfigurationEnums.CardOperation.ADD,
                            entitySchemaName: "Activity",
                            valuePairs: valuePairs,
                            isFixed: true,
                            showDelay: 0,
                            miniPageSchemaName: "ActivityMiniPage",
                            });
                    }
                },
            diff: /**SCHEMA_DIFF*/[
                {
                    "operation": "insert",
                    "name": "Name",
                    "parentName": "HeaderContainer",
                    "propertyName": "items",
                    "index": 0,
                    "values": {
                        "bindTo": "Name",
                        "labelConfig": {
                            "visible": false
                            },
                        "isMiniPageModelItem": true
                        }
                    },
                {
                    "operation": "insert",
                    "parentName": "HeaderContainer",
                    "propertyName": "items",
                    "name": "OpenCurrentContactButton",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.BUTTON,
                        /* Настройка обработчика для кнопки. */
                        "click": {
                            "bindTo": "openAddMiniPageActivity"
                            },
                        /* Настройка изображения кнопки. */
                        "imageConfig": {
                            /* Изображение предварительно необходимо добавить в ресурсы мини-карточки. */
                            "bindTo": "Resources.Images.AddActivity"
                            }
                        },
                    "index": 1
                    },
                {
                    "operation": "insert",
                    "name": "CareerStartDate",
                    "parentName": "MiniPage",
                    "propertyName": "items",
                    "values": {
                        "bindTo": "CareerStartDate",
                        "labelConfig": {
                            "visible": false
                            },
                        "isMiniPageModelItem": true,
                        "layout": {
                            "column": 0,
                            "row": 1,
                            "colSpan": 24
                            }
                        }
                    },
                {
                    "operation": "insert",
                    "name": "FullJobTitle",
                    "parentName": "MiniPage",
                    "propertyName": "items",
                    "values": {
                        "bindTo": "FullJobTitle",
                        "labelConfig": {
                            "visible": false
                            },
                        "isMiniPageModelItem": true,
                        "layout": {
                            "column": 0,
                            "row": 3,
                            "colSpan": 24
                            }
                        }
                    }
                ]/**SCHEMA_DIFF*/
            };
        });
```

    
    

## Изменение стилей для мини-карточки

Для изменения стилей создайте новый модуль со стилями и определите в текущей модели представления. 

  1. Перейдите на вкладку «Дизайнер системы» ![Дизайнер системы](../../media/upload/ib2wjyw1jlaezpxjb7j7xzi4k0u7p1gp.svg), затем «Управление конфигурацией» и откройте пакет, в который необходимо внести изменения.
  2. Создайте новый модуль схемы «Добавить» → «Модуль» (Рисунок 3).

__

Рисунок 3 — Создание пользовательского модуля 

__

![Рисунок 3 — Создание пользовательского модуля](../../media/upload/nxb58a80dmex1y4tt5147k6f9l3y2ax6.png)  


  3. Заполните необходимые поля для настройки модуля (Рисунок 4):
     * «Код» — «BpmEmployeeMiniPageStyle»;
     * «Заголовок» — «Стили для мини-карточки раздела "Сотрудники"».


Рисунок 4 — Заполнение полей пользовательского модуля 

![Рисунок 4 — Заполнение полей пользовательского модуля](../../media/upload/emy4w3tdp1gbs8b47gfghupigh969oxn.png)  


  4. Выберите пункт «LESS» и добавьте необходимый исходный код.


      
      1. div[data-item-marker="BpmEmployeeMiniPageStyleContainer"] > div {
        2. 	width: 300px;
```javascript
}
```

    
    

  5. Для применения стилей к мини-карточке добавьте в схеме мини-карточки загрузку созданного модуля. 


Итоговый код схемы мини-карточки:
      
```javascript
define("BpmEmployeeMiniPage", ["css!BpmEmployeeMiniPageStyle"], function() {
        return {
            /**
            * Наименование схемы бизнес-объекта. 
            */
            entitySchemaName: "Employee",
            /**
            * Атрибуты модели представления. 
            */
            attributes: {
                "MiniPageModes": {
                    "value": [this.BPMSoft.ConfigurationEnums.CardOperation.VIEW]
                    }
                },
            /**
            * Методы модели представления. 
            */
            methods: {
                /**
                * Добавление колонки «Контакт» к загружаемым колонкам реестра.
                */
                initQueryColumns: function(esq) {
                    /* Вызов базового метода. */
                    this.callParent(arguments);
                    if(!esq.columns.any(c => c.columnPath === "Contact")) {
                        esq.addColumn("Contact");
                        }
                    },
                /**
                * Метод открытия мини-карточки создания записи раздела Активности.
                */
                openAddMiniPageActivity: function(){
                    /* Массив значений для предзаполнений полей мини-карточки. */
                    const valuePairs = [];
                    /* Значение поля «Контакт» текущей записи сотрудника. */
                    const contact = this.get("Contact");
                    /* Предзаполнение поля "Связи" мини-карточки "Активности". */
                    if(!Ext.isEmpty(contact) ) {
                        valuePairs.push({
                                name: "Contact",
                                value: contact
                                });
                        }
                    /* Открытие мини-карточки создания записи раздела Активности. */
                    this.openMiniPage({
                            recordId: BPMSoft.GUID_EMPTY,
                            operation: BPMSoft.ConfigurationEnums.CardOperation.ADD,
                            entitySchemaName: "Activity",
                            valuePairs: valuePairs,
                            isFixed: true,
                            showDelay: 0,
                            miniPageSchemaName: "ActivityMiniPage",
                            });
                    }
                },
            diff: /**SCHEMA_DIFF*/[
                {
                    "operation": "insert",
                    "name": "Name",
                    "parentName": "HeaderContainer",
                    "propertyName": "items",
                    "index": 0,
                    "values": {
                        "bindTo": "Name",
                        "labelConfig": {
                            "visible": false
                            },
                        "isMiniPageModelItem": true
                        }
                    },
                {
                    "operation": "insert",
                    "parentName": "HeaderContainer",
                    "propertyName": "items",
                    "name": "OpenCurrentContactButton",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.BUTTON,
                        /* Настройка обработчика для кнопки. */
                        "click": {
                            "bindTo": "openAddMiniPageActivity"
                            },
                        /* Настройка изображения кнопки. */
                        "imageConfig": {
                            /* Изображение предварительно необходимо добавить в ресурсы мини-карточки. */
                            "bindTo": "Resources.Images.AddActivity"
                            }
                        },
                    "index": 1
                    },
                {
                    "operation": "insert",
                    "name": "CareerStartDate",
                    "parentName": "MiniPage",
                    "propertyName": "items",
                    "values": {
                        "bindTo": "CareerStartDate",
                        "labelConfig": {
                            "visible": false
                            },
                        "isMiniPageModelItem": true,
                        "layout": {
                            "column": 0,
                            "row": 1,
                            "colSpan": 24
                            }
                        }
                    },
                {
                    "operation": "insert",
                    "name": "FullJobTitle",
                    "parentName": "MiniPage",
                    "propertyName": "items",
                    "values": {
                        "bindTo": "FullJobTitle",
                        "labelConfig": {
                            "visible": false
                            },
                        "isMiniPageModelItem": true,
                        "layout": {
                            "column": 0,
                            "row": 3,
                            "colSpan": 24
                            }
                        }
                    }
                ]/**SCHEMA_DIFF*/
            };
        });
```

    
    

## Добавление мини-карточки в базу данных

Для завершения реализации мини-карточки необходимо ее зарегистрировать в базе данных. Для внесения изменений в базу данных выполните следующий код. 

Для СУБД MS SQL:
      
      1. DECLARE 
        2.     -- Наименование схемы мини-карточки.
        3.     @ClientUnitSchemaName NVARCHAR(100) = 'BpmEmployeeMiniPage',
        4.     -- Название схемы объекта, к которому привязывается мини-карточка.
        5.     @EntitySchemaName NVARCHAR(100) = 'Employee'
        6.  
```sql
UPDATE SysModuleEdit
SET MiniPageSchemaUId = (
    SELECT TOP 1 UId
    FROM SysSchema
    WHERE Name = @ClientUnitSchemaName
    )
WHERE SysModuleEntityId = (
    SELECT TOP 1 Id
    FROM SysModuleEntity
    WHERE SysEntitySchemaUId = (
        SELECT TOP 1 UId
        FROM SysSchema
        WHERE Name = @EntitySchemaName
        AND ExtendParent = 0
        )
    );
```

    
    

Для СУБД PostgreSQL:
      
      1. DO $$
        2. DECLARE 
        3.     -- Наименование схемы мини-карточки.
        4.     ClientUnitSchemaName VARCHAR := 'BpmEmployeeMiniPage';
        5.     -- Название схемы объекта, к которому привязывается мини-карточка.
```sql
EntitySchemaName VARCHAR := 'Employee';
BEGIN
UPDATE "SysModuleEdit"
SET "MiniPageSchemaUId" = (
    SELECT "UId"
    FROM "SysSchema"
    WHERE "Name" = ClientUnitSchemaName
    LIMIT 1
    )
WHERE "SysModuleEntityId" = (
    SELECT "Id"
    FROM "SysModuleEntity"
    WHERE "SysEntitySchemaUId" = (
        SELECT "UId"
        FROM "SysSchema"
        WHERE "Name" = EntitySchemaName
        AND "ExtendParent" = FALSE
        LIMIT 1
        )
    LIMIT 1
    );
END;
$$;
```

    
    

## Добавление системной настройки

В разделе «Системные настройки» необходимо убедиться в наличии системной настройки «HasEmployeeMiniPageAddMode» (Использовать миникарточку добавления сотрудника). При отсутствии данной системной настройки необходимо ее создать со следующими параметрами (Рисунок 5): 

  * «Название» — «Использовать миникарточку добавления сотрудника»;
  * «Тип» — «Логическое»;
  * «Код» — «HasEmployeeMiniPageAddMode»;
  * «Значение по умолчанию» — логическое значение «Да».  


Рисунок 5 – Добавление системной настройки  


_![Рисунок 5 — Добавление системной настройки](../../media/upload/i0x19qb10t68p9tsgb37597gy4wjtknn.png)  


_

## Результат выполнения задачи

После реализации всех пунктов разработки рекомендуется очистить кэш браузера и обновить страницу. 

При наведении курсора на ФИО сотрудника будет отображаться мини-карточка просмотра записи (Рисунок 6). 

Рисунок 6 — Пользовательская мини-карточка  


![Рисунок 6 — Пользовательская мини-карточка](../../media/upload/buv211lo0cm4ymv5c1137aj9h41ga0ph.png)  


Далее при нажатии на кнопку ![Cоздание новой записи раздела «Активности»](../../media/upload/n7qpe6hxzx3ct6a27tgzs8z5iuuuhjas.png) будет открыта мини-карточка создания новой записи раздела «Активности» (Рисунок 7). На мини-карточке поле «Связи» автоматически заполнено значением контакта текущего сотрудника. 

Рисунок 7 — Открытие мини-карточки создания активности с пользовательской мини-карточки  


![Рисунок 7 — Открытие мини-карточки создания активности с пользовательской мини-карточки](../../media/upload/cv95d3uvuwsrhuaa6apqzulul6myh4e6.png)  


## Ресурсы

[Пакет с реализацией примера](https://educloud.omnichannel.ru/s/yaNn3kauVPUtQSm/download)

## Связанные темы

- [Мини-карточка](mini-kartochka-dev.md) — обзор мини-карточки.
