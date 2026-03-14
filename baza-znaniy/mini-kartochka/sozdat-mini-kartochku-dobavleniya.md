---
title: "Создание мини-карточки добавления"
description: "Мини-карточка для создания записи раздела «Сотрудники» с полями ФИО, Контакт, Начало и Завершение карьеры."
keywords: [мини-карточка, BaseMiniPage, создание записи]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Мини-карточка"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/mini-kartochka/sozdat-mini-kartochku-dobavleniya/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Мини-карточка***

[↑ К оглавлению](../../INDEX.md)

# Создание мини-карточки добавления

> **Назначение:** добавление пользовательской мини-карточки для создания новой записи раздела «Сотрудники» с полями «ФИО», «Контакт», «Начало карьеры», «Завершение карьеры».

Пример: мини-карточка создания сотрудника с указанными полями.

## Создание схемы для мини-карточки

  1. Перейдите на вкладку «Дизайнер системы» ![Дизайнер системы](../../media/upload/rh15grav8pclxigkqesrgd7hfwkkwl44.svg), затем «Управление конфигурацией» и откройте пакет, в который необходимо внести изменения.
  2. Создайте новую модель представления страницы «Добавить» → «Модель представления страницы» (Рисунок 1).


Рисунок 1 — Создание модели представления страницы 

![Рисунок 1 — Создание модели представления страницы](../../media/upload/igmioj8gh4uddod7p51bdilj49wxpmu4.bmp)  


  3. Заполните необходимые поля для настройки модели представления страницы (Рисунок 2). Родительской схемой для мини-карточек является  «BaseMiniPage (BaseMiniPage)» . 
     * **«Код»** — «BpmAddingEmployeeMiniPage»;
     * **«Заголовок»** — «Мини-карточка создания записи раздела "Сотрудники"»;
     * **«Родительский объект»** — «BaseMiniPage (BaseMiniPage)».


Рисунок 2 — Заполнение полей для модели представления 

![Рисунок 2 — Заполнение полей для модели представления](../../media/upload/gq2iq10n4mx3bg4685c7ki73ovh4wau0.bmp)  


  4. Для сохранения настроек модели представления нажмите на кнопку «Применить».


## Добавление полей для заполнения на мини-карточку

Заполните необходимые свойства схемы модели представления. 

  1. В качестве схемы в свойстве  «entitySchemaName»  укажите наименование бизнес-объекта, для которого создается мини-карточка. В нашем случае «Employee».
  2. Добавьте настройки полей в свойство модели «diff».


Элементы базовой мини-карточки: 

  * **«HeaderContainer»** – контейнер для заголовка мини-карточки. Располагается в первом ряду мини-карточки;
  * **«MiniPage»** – основной контейнер мини-карточки.


В массив «diff» необходимо добавить настройки для выводимых полей с объекта «Сотрудники». В нашем случае в контейнер «MiniPage» были выведены поля «ФИО», «Контакт», «Начало карьеры» и «Завершение карьеры». 

Исходный код схемы:
      
```javascript
define("BpmAddingEmployeeMiniPage", [], function() {
        return {
            /**
            * Наименование схемы объекта.
            */
            entitySchemaName: "Employee",
            /**
            * Атрибуты модели представления.
            */
            attributes: {
                /* Тип мини-карточки. */
                "MiniPageModes": {
                    /* Тип мини-карточки - Создание новой записи раздела. */
                    "value": [this.BPMSoft.ConfigurationEnums.CardOperation.ADD]
                    }
                },
            diff: /**SCHEMA_DIFF*/[
                {
                    "operation": "insert",
                    "parentName": "MiniPage",
                    "propertyName": "items",
                    "name": "Name",
                    "values": {
                        "bindTo": "Name",
                        "isMiniPageModelItem": true,
                        "layout": {
                            "column": 0,
                            "row": 1,
                            "colSpan": 24
                            },
                        "controlConfig": {
                            "focused": true
                            }
                        }
                    },
                {
                    "operation": "insert",
                    "parentName": "MiniPage",
                    "propertyName": "items",
                    "name": "Contact",
                    "values": {
                        "bindTo": "Contact",
                        "isMiniPageModelItem": true,
                        "layout": {
                            "column": 0,
                            "row": 2,
                            "colSpan": 24
                            }
                        }
                    },
                {
                    "operation": "insert",
                    "parentName": "MiniPage",
                    "propertyName": "items",
                    "name": "CareerStartDate",
                    "values": {
                        "bindTo": "CareerStartDate",
                        "isMiniPageModelItem": true,
                        "layout": {
                            "column": 0,
                            "row": 3,
                            "colSpan": 24
                            }
                        }
                    },
                {
                    "operation": "insert",
                    "parentName": "MiniPage",
                    "propertyName": "items",
                    "name": "CareerDueDate",
                    "values": {
                        "bindTo": "CareerDueDate",
                        "isMiniPageModelItem": true,
                        "layout": {
                            "column": 0,
                            "row": 4,
                            "colSpan": 24
                            }
                        }
                    }
                ]/**SCHEMA_DIFF*/
            };
        });
```

    
    

## Добавление мини-карточки в базу данных

Для завершения настройки мини-карточки необходимо ее зарегистрировать в базе данных. Для внесения изменений в базу данных выполните следующий код. 

Для СУБД MS SQL:
      
      1. DECLARE 
        2.     -- Наименование схемы мини-карточки.
        3.     @ClientUnitSchemaName NVARCHAR(100) = ' BpmAddingEmployeeMiniPage',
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
        4.     ClientUnitSchemaName VARCHAR := 'BpmAddingEmployeeMiniPage';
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

В разделе «Системные настройки» необходимо убедиться в наличии системной настройки **«HasEmployeeMiniPageAddMode»** (Использовать мини-карточку добавления сотрудника). При отсутствии данной системной настройки необходимо ее создать со следующими параметрами (Рисунок 3): 

  * **«Название»** — «Использовать мини-карточку добавления сотрудника»;
  * **«Тип»** — «Логическое»;
  * **«Код»** — «HasEmployeeMiniPageAddMode»;
  * **«Значение по умолчанию»** — логическое значение «Да».


Рисунок 3 — Добавление системной настройки 

![Рисунок 3 — Добавление системной настройки](../../media/upload/7ql7uuxpuutxqmwjtohafkxy13tq4mlz.png)

## Результат выполнения примера

После выполнения всех пунктов разработки рекомендуется очистить кэш браузера и обновить страницу. 

В результате при нажатии на кнопку «Добавить сотрудника» будет открываться пользовательская мини-карточка с полями для заполнения (Рисунок 4). 

Рисунок 4 — Мини-карточка создания записи 

_![Рисунок 4 — Мини-карточка создания записи](../../media/upload/3zjrsimivhmclf1f4u17itp23ep2qbjf.bmp)  


_

## Ресурсы

[Пакет с реализацией примера](https://educloud.omnichannel.ru/s/mbS3tQdT7X7TcMh/download "BpmAddingEmployeeMiniCard.zip")

## Связанные темы

- [Мини-карточка](mini-kartochka-dev.md) — обзор мини-карточки.
- [Добавление мини-карточки к произвольному модулю](dobavit-mini-kartochku-k-proizvolnomu-modulyu.md) — привязка к модулю.
