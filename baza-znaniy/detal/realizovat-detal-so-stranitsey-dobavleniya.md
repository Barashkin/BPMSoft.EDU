---
title: "Реализация детали со страницей добавления"
description: "Создание детали с открытием отдельной страницы при добавлении записи (BaseGridDetailV2, страница, SysModuleEdit)."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Деталь"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/detal/realizovat-detal-so-stranitsey-dobavleniya/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Деталь***

[↑ К оглавлению](../../INDEX.md)

# Реализация детали со страницей добавления

> **Назначение:** деталь со страницей добавления открывает отдельную страницу записи при добавлении/редактировании, что удобно при большом числе полей или дополнительной валидации.

Для создания детали со страницей добавления необходима схема представления страницы добавления записи в деталь. 

Для создания детали со страницей добавления с помощью **системы** **IDE** , необходимо выполнить следующие шаги: 

_**_Примечание._** Демонстрация инструкции приведена на примере создания демонстрационной детали — **UsrWithAddDetail** , основанной на объекте — **UsrWithAddObject** , размещенной на странице активности (Activity). В качестве страницы добавления используется схема «UsrWithAddPage», с выведенным в интерфейс текстовым полем «UsrName» и справочным полем связи «UsrActivity» из объекта детали._

  1. Создайте новую деталь в системе IDE.
     * Создайте схему объекта детали — **UsrWithAddObject** , из которого будут браться колонки для отображения в детали:  

       * Обязательно выберите **BaseEntity** как родительский объект для детали, чтобы наследовать его свойства и методы;
       * Добавьте необходимые колонки для хранения информации в детали, а также обязательно справочную колонку с источником данных, выбранным в зависимости от того, с каким объектом будет связана деталь. Для данного примера добавлены следующие колонки:
         * «UsrName» — «Название», тип — строка;
         * «UsrActivity» — «Активность», тип — справочник. 
     * Создайте схему модели представления детали с реестром — **UsrWithAddDetail** :
       * Обязательно выберите **BaseGridDetailV2** как родительский объект для детали, чтобы наследовать его функциональность и стиль;
       * Задайте название детали в локализуемой строке «Заголовок» (Caption);
       * Для использования написанного модуля в качестве детали необходимо зарегистрировать его в базе данных. Регистрация сделает деталь видимой в мастере разделов и мастере деталей. См. [Реализовать деталь](detal.md).


Схема детали UsrWithAddDetail.js
      
      1. // Определение схемы для детали со страницей добавления.
```javascript
define("UsrWithAddDetail", [], function() {
        return {
            // Объект связанный с деталью.
            entitySchemaName: "UsrWithAddObject",
            details: /**SCHEMA_DETAILS*/{}/**SCHEMA_DETAILS*/,
            diff: /**SCHEMA_DIFF*/[]/**SCHEMA_DIFF*/,
            methods: {}
            };
        });
```

    
    

  2. Создайте модуль представления страницы, который будет открываться при добавлении записи в деталь — **UsrWithAddPage** по инструкции из статьи: [Разработка конфигурационных элементов](../vstroennye-instrumenty/razrabotka-konfiguratsionnykh-elementov.md):
     * В качестве родительской схемы выберите **BasePageV2** ;  

     * В свойстве «entitySchemaName» укажите объект, на котором основана деталь —  «UsrWithAddObject» ;  

     * Для связи с деталью укажите в список модификаций «diff» следующие конфигурационные объекты:  

       * Текстовое поле «UsrName»;  

       * Справочное поле «UsrActivity».


Схема модели представления страницы добавления записи детали
      
```javascript
define("UsrWithAddPage", [], function() {
        return {
            // Название схемы объекта детали.
            entitySchemaName: "UsrWithAddObject",
            details: /**SCHEMA_DETAILS*/{}/**SCHEMA_DETAILS*/,
            // Массив модификаций.
            diff: /**SCHEMA_DIFF*/[
                // Метаданные для добавления поля [Название].
                {
                    "operation": "insert",
                    //Название поля.
                    "name": "UsrName",
                    "values": {
                        // Настройка расположения поля на странице записи.
                        "layout": {
                            "colSpan": 12,
                            "rowSpan": 1,
                            "column": 0,
                            "row": 0,
                            "layoutName": "Header"
                            },
                        // Привязка к колонке [UsrName] схемы объекта.
                        "bindTo": "UsrName"
                        },
                    "parentName": "Header",
                    "propertyName": "items",
                    "index": 0
                    },
                // Метаданные для добавления поля [Активность].
                {
                    "operation": "insert",
                    //Название поля.
                    "name": "Activity",
                    "values": {
                        // Настройка расположения поля на странице записи.
                        "layout": {
                            "colSpan": 12,
                            "rowSpan": 1,
                            "column": 12,
                            "row": 0,
                            "layoutName": "Header"
                            },
                        // Привязка к колонке [UsrActivity] схемы объекта.
                        "bindTo": "UsrActivity"
                        },
                    "parentName": "Header",
                    "propertyName": "items",
                    "index": 1
                    }
                ]/**SCHEMA_DIFF*/,
            methods: {},
            rules: {}
            };
        });
```

    
    

     * Для регистрации созданного модуля в качестве страницы добавления записи в деталь необходимо осуществить связывание модуля страницы добавления и объекта детали его при помощи следующего SQL-запроса:


Привязка страницы добавления к детали
      
      1. DECLARE 
        2. -- Название схемы страницы добавления детали.
        3. @CardSchemaName NCHAR(100) = 'UsrWithAdd',
        4. -- Название схемы объекта детали.
        5. @EntitySchemaName NVARCHAR(100) = 'UsrWithAddObject',
        6. -- Название страницы детали.
        7. @PageCaption NVARCHAR(100) = N'Страница добавления детали',
        8. -- Пустая строка.
        9. @Blank NCHAR(100) = ''
        10.  
```sql
INSERT INTO SysModuleEntity(
    ProcessListeners,
    SysEntitySchemaUId
    )
VALUES (
    0,
    (SELECT TOP 1 UId
        FROM SysSchema
        WHERE Name = @EntitySchemaName
        AND ExtendParent = 0
        )
    )

INSERT INTO SysModuleEdit(
    SysModuleEntityId,
    UseModuleDetails,
    Position,
    HelpContextId,
    ProcessListeners,
    CardSchemaUId,
    ActionKindCaption,
    ActionKindName,
    PageCaption
    )
VALUES (
    (SELECT TOP 1 Id
        FROM SysModuleEntity
        WHERE SysEntitySchemaUId = (
            SELECT TOP 1 UId
            FROM SysSchema
            WHERE Name = @EntitySchemaName
            AND ExtendParent = 0
            )
        ),
    1,
    0,
    @Blank,
    0,
    (SELECT TOP 1 UId
        FROM SysSchema
        WHERE name = @CardSchemaName
        AND ExtendParent = 0
        ),
    @Blank,
    @Blank,
    @PageCaption
    )
```

    
    

     * Для применения изменений перезапустите приложение в IIS.


  3. Для отображения детали на странице редактирования активности необходимо выполнить следующие шаги:
     * Создать замещающую схему представления страницы редактирования, указав в качестве родительского модуля страницу, которую необходимо заместить — **ActivityPageV2** ;
     * Добавить упоминание созданной детали в свойство «details» схемы представления страницы;
     * Добавить конфигурационный объект модели представления детали в массив модификаций «diff».


Далее приведен пример кода из замещающей схемы представления активности «Activity» с добавленной на страницу редактирования деталью **UsrWithAddDetail**. 

Замещающая модель представления активности
      
```javascript
define("ActivityPageV2", [], function() {
        return {
            entitySchemaName: "Activity",
            details: /**SCHEMA_DETAILS */{
                // Добавление детали со страницей добавления. 
                "UsrWithAddDetail": {
                    // Название клиентской схемы детали. 
                    "schemaName": "UsrWithAddDetail",
                    // Фильтрация записей детали текущей активности. 
                    "filter": {
                        // Колонка объекта детали. 
                        "detailColumn": "UsrActivity",
                        // Колонка идентификатора активности. 
                        "masterColumn": "Id"
                        }
                    }
                } /**SCHEMA_DETAILS */,
            diff: /**SCHEMA_DIFF */[{
                    // Добавление нового элемента. 
                    "operation": "insert",
                    // Название элемента. 
                    "name": "UsrWithAddDetail",
                    // Конфигурационный объект значений. 
                    "values": {
                        // Тип элемента. 
                        "itemType": BPMSoft.ViewItemType.DETAIL
                        },
                    // Имя элемента-контейнера. 
                    "parentName": "GeneralInfoTab",
                    // Имя свойства элемента-контейнера, который содержит коллекцию вложенных элементов. 
                    "propertyName": "items",
                    // Индекс добавляемого в коллекцию элемента. 
                    "index": 0
                    }] /**SCHEMA_DIFF */
            };
        });
```

    
    

  4. Выполните настройку отображения колонок детали [по общему алгоритму создания деталей](../razrabotka-prilozheniya/shag-2-sozdanie-detali.md) для корректного отображения полей детали на странице редактирования активности.


Рисунок 1 — Деталь со страницей добавления 

![](../../media/other/Деталь со страницей добавления.gif)

## Связанные темы

- [Деталь](detal.md)
- [Реализация детали с выбором из справочника](./realizovat-detal-s-vyborom-iz-spravochnika.md)
- [Реализация детали с редактируемым реестром](./realizovat-detal-s-redaktiruemym-reestrom.md)
- [Добавление редактируемого реестра в деталь](./dobavit-redaktiruemyy-reestr-v-detal.md)
- [Скрытие пунктов меню детали с реестром](./skryt-punkty-menyu-detali-s-reestrom.md)
- [Реализация детали типа «Файлы и ссылки»](./realizovat-detal-tipa-fayly-i-ssylki.md)
