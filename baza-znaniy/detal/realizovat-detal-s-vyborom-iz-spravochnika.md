---
title: "Реализация детали с выбором из справочника"
description: "Создание детали с добавлением записей через выбор из справочника (модальное окно), в т.ч. с LookupMultiAddMixin."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Деталь"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/detal/realizovat-detal-s-vyborom-iz-spravochnika/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Деталь***

[↑ К оглавлению](../../INDEX.md)

# Реализация детали с выбором из справочника

> **Назначение:** деталь с выбором из справочника позволяет добавлять записи в деталь через модальное окно выбора записей из другого раздела (без ввода в реестре).

Для реализации детали с выбором из справочника необходимо внесение изменений при помощи системы IDE; первые этапы можно выполнить при помощи мастера деталей. 

## Первый способ

Для реализации при помощи **мастера деталей** : 

  1. Создайте деталь по инструкции: [Настройка детали](../detali/sozdanie-i-nastroyka-detaley.md).
  2. Добавьте справочное поле, выбрав для свойства «Вид справочника» тип — «Всплывающее окно».
  3. Выполните шаги, начиная со второго, из [общего алгоритма создания детали при помощи мастера деталей](../detali/sozdanie-i-nastroyka-detaley.md).
  4. Внесите изменения в схему детали в соответствии с примером, приведенным во втором шаге следующей инструкции о создании детали с выбором из справочника при помощи системы IDE, а также выполните остальные шаги данной инструкции.


Для реализации детали с выбором из справочника при помощи **системы****IDE** выполните следующие шаги: 

**_Примечание._**_Демонстрация инструкции приведена на примере создания демонстрационной детали —_ «UsrLookupChoiceDetail» _, основанной на объекте —_ «UsrLookupChoiceObject» _, размещенной на странице активности (__Activity). В справочной колонке_ «UsrContact» _в качестве источника данных используется объект раздела контакт «_ _Contact». В данном примере рассмотрен алгоритм создания детали без использования мастера деталей._

  1. Создайте новую деталь в системе IDE:
     * Создайте схему объекта детали — «UsrLookupChoiceObject», из которого будут использоваться колонки для отображения в детали:
       * Обязательно выберите «BaseEntity» как родительский объект для детали, чтобы наследовать его свойства и методы;  

       * Добавьте необходимые колонки для хранения информации в детали, а также справочную колонку с источником данных, выбранным в зависимости от того, с каким объектом будет связана деталь. Для данного примера добавлены следующие колонки:  

         * **«UsrContact»** — «Контакт», тип: справочник, источник данных: объект «Contact»;
         * **«UsrActivity»** — «Активность», тип: справочник, источник данных: объект «Activity».
     * Создайте схему модели представления детали с редактируемым из раздела управления конфигурацией (в данном примере рассмотрен алгоритм без использования мастера деталей) — «UsrLookupChoiceDetail»:
       * Выберите «BaseGridDetailV2» как родительский объект для вашей детали, чтобы наследовать его функциональность и стиль;  

       * Задайте название детали в локализуемой строке «Заголовок» (Caption) — «Деталь с выбором из справочника»;  

       * Добавьте в зависимости следующие схемы модулей: «ConfigurationEnums»;  

       * В свойство «methods» добавьте следующие методы:  

         * «getGridDataColumns» — возвращающий колонки, которые выбираются запросом;
         * «openContactLookup» — конфигурирующий и отображающий модальное окно справочника;
         * «onCardSaved» — обработчик события сохранения страницы записи;
         * «addRecord» — открывающий справочник контактов в случае, если страница заказа была ранее сохранена;
         * «addCallBack» — осуществляющий добавление выбранных контактов;
         * «getContactInsertQuery» — возвращающий запрос на добавление выбранного контакта;
         * «onContactInsert» — вызываемый при добавлении записей в реестр деталей;
         * «deleteRecords» — вызываемый при удалении записи из реестра;
         * «getCopyRecordMenuItem» — для скрытия пункта «Копировать»;
         * «getEditRecordMenuItem» — для скрытия пункта «Изменить»;
         * «getFilterDefaultColumnName» — выводящий имя колонки по умолчанию для фильтра.
       * В массив модификаций «diff» добавьте конфигурационные объекты слияния с элементами «DataGrid» и «AddRecordButton». 

  


UsrLookupChoiceDetail.js 
      
      1. /* Определение схемы и установка ее зависимостей от других модулей. */
```javascript
define("UsrLookupChoiceDetail", ["ConfigurationEnums"], function(СonfigurationEnums) {
        return {
            /**
            * Название схемы объекта детали.
            */ 
            entitySchemaName: "UsrLookupChoiceObject",
            /**
            * Методы схемы детали.
            */
            attributes: {
                "IsEditable": {
                    dataValueType: BPMSoft.DataValueType.BOOLEAN,
                    type: BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN,
                    value: true
                    }
                },
            /**
            * Используемые миксины.
            */
            mixins: {
                ConfigurationGridUtilities: "BPMSoft.ConfigurationGridUtilities"
                },
            /**
            * Методы схемы детали.
            */
            methods: {
                /**
                * Конфигурирует и отображает модальное окно справочника. 
                */
                openContactLookup: function() {
                    /* Конфигурационный объект справочника, используемого в детали. */
                    let config = {
                        /* Название схемы объекта, записи которого будут отображены в справочнике. */
                        entitySchemaName: "Contact",
                        /* Возможность множественного выбора. */
                        multiSelect: true,
                        /* Колонки, которые будут использованы в справочнике, например, для сортировки. */
                        columns: ["Name", "Phone", "City"]
                        };
                    let activityId = this.get("MasterRecordId");
                    if (this.Ext.isEmpty(activityId)) {
                        return;
                        }
                    /* Экземпляр класса EntitySchemaQuery. */
                    let esq = this.Ext.create("BPMSoft.EntitySchemaQuery", {
                            /* Установка корневой схемы. */
                            rootSchemaName: this.entitySchemaName
                            });
                    /* Добавление колонки Id. */
                    esq.addColumn("Id");
                    /* Добавление колонки Id из схемы Contact. */
                    esq.addColumn("UsrContact.Id", "ContactId");
                    /* Создание и добавление фильтра в коллекцию запроса, необходимого для получения записей контактов, принадлежащих текущей активности. */
                    esq.filters.add("filterActivity", this.BPMSoft.createColumnFilterWithParameter(
                            this.BPMSoft.ComparisonType.EQUAL, "UsrActivity", activityId));
                    /* Получение всей коллекции записей и отображение ее в модальном окне справочника. */
                    esq.getEntityCollection(function(result) {
                            let existsContactsCollection = [];
                            if (result.success) {
                                result.collection.each(function(item) {
                                        existsContactsCollection.push(item.get("ContactId"));
                                        });
                                }
                            /* Добавление фильтра в конфигурационный объект модального окна для отображения необходимых контактов. */
                            if (existsContactsCollection.length > 0) {
                                let existsFilter = this.BPMSoft.createColumnInFilterWithParameters("Id",
                                    existsContactsCollection);
                                existsFilter.comparisonType = this.BPMSoft.ComparisonType.NOT_EQUAL;
                                existsFilter.Name = "existsFilter";
                                config.filters = existsFilter;
                                }
                            /* Вызов модального окна справочника. */
                            this.openLookup(config, this.addCallBack, this);
                            }, this);
                    },
                
                /**
                * Обработчик события после сохранения страницы записи.
                */
                onCardSaved: function() {
                    this.openContactLookup();
                    },
                
                /**
                * Проверка на то создается ли новая карточка.
                */
                checkIsNewRecord: function(masterCardState) {
                    return masterCardState.state === СonfigurationEnums.CardStateV2.ADD ||
                    masterCardState.state === СonfigurationEnums.CardStateV2.COPY
                    },
                
                /**
                * В случае если запись активности новая и еще не была сохранена, сохраняет ее, для корректного создания новых записей в справочник контактов. 
                */
                addRecord: function() {
                    let masterCardState = this.sandbox.publish("GetCardState", null, [this.sandbox.id]);
                    let isNewRecord = (this.checkIsNewRecord(masterCardState));
                    if (isNewRecord) {
                        let args = {
                            isSilent: true,
                            messageTags: [this.sandbox.id]
                            };
                        this.sandbox.publish("SaveRecord", args, [this.sandbox.id]);
                        return;
                        }
                    this.openContactLookup();
                    },	
                
                /**
                * Добавление выбранных контактов. 
                */
                addCallBack: function(args) {
                    /* Экземпляр класса пакетного запроса BatchQuery, используемого для оптимизации. */
                    let bq = this.Ext.create("BPMSoft.BatchQuery");
                    let activityId = this.get("MasterRecordId");
                    /* Коллекция выбранных в справочнике документов. */
                    this.selectedRows = args.selectedRows.getItems();
                    /* Коллекция, передаваемая в запрос. */
                    this.selectedItems = [];
                    /* Копирование необходимых данных. */
                    this.selectedRows.forEach(function(item) {
                            item.ActivityId = activityId;
                            item.ContactId = item.value;
                            bq.add(this.getContactInsertQuery(item));
                            this.selectedItems.push(item.value);
                            }, this);
                    /* Выполнение пакетного запроса, если он не пустой. */
                    if (bq.queries.length) {
                        this.showBodyMask();
                        bq.execute(this.onContactInsert, this);
                        }
                    },
                
                /**
                * Возвращает запрос на добавление выбранного контакта.
                */
                getContactInsertQuery: function(item) {
                    let insert = Ext.create("BPMSoft.InsertQuery", {
                            rootSchemaName: this.entitySchemaName
                            });
                    insert.setParameterValue("UsrActivity", item.ActivityId, this.BPMSoft.DataValueType.GUID);
                    insert.setParameterValue("UsrContact", item.ContactId, this.BPMSoft.DataValueType.GUID);
                    return insert;
                    },
                
                /**
                * Метод, вызываемый при добавлении записей в реестр детали. 
                */
                onContactInsert: function(response) {
                    this.hideBodyMask();
                    this.beforeLoadGridData();
                    let filterCollection = [];
                    response.queryResults.forEach(function(item) {
                            filterCollection.push(item.id);
                            });
                    let esq = Ext.create("BPMSoft.EntitySchemaQuery", {
                            rootSchemaName: this.entitySchemaName
                            });
                    this.initQueryColumns(esq);
                    esq.filters.add("recordId", BPMSoft.createColumnInFilterWithParameters("Id", filterCollection));
                    /* Создание модели представления. */
                    esq.on("createviewmodel", this.createViewModel, this);
                    esq.getEntityCollection(function(response) {
                            this.afterLoadGridData();
                            if (response.success) {
                                let responseCollection = response.collection;
                                this.prepareResponseCollection(responseCollection);
                                this.getGridData().loadAll(responseCollection);
                                }
                            }, this);
                    },
                /* Скрыть пункт меню «Копировать» и «Изменить», так как в данном примере эта функциональность реализована не будет. */
                getCopyRecordMenuItem: BPMSoft.emptyFn,
                getEditRecordMenuItem: BPMSoft.emptyFn
                },
            diff: [
                {
                    "operation": "merge",
                    "name": "DataGrid",
                    "values": {
                        "className": "BPMSoft.ConfigurationGrid",
                        "generator": "ConfigurationGridGenerator.generatePartial",
                        "generateControlsConfig": { "bindTo": "generateActiveRowControlsConfig"},
                        "changeRow": { "bindTo": "changeRow"},
                        "unSelectRow": { "bindTo": "unSelectRow"},
                        "onGridClick": { "bindTo": "onGridClick"},
                        "activeRowActions": 
                        [
                            {
                                "className": "BPMSoft.Button",
                                "style": this.BPMSoft.controls.ButtonEnums.style.TRANSPARENT,
                                "tag": "save",
                                "markerValue": "save",
                                "imageConfig": { "bindTo": "Resources.Images.SaveIcon"}
                                },
                            {
                                "className": "BPMSoft.Button",
                                "style": this.BPMSoft.controls.ButtonEnums.style.TRANSPARENT,
                                "tag": "cancel",
                                "markerValue": "cancel",
                                "imageConfig": { "bindTo": "Resources.Images.CancelIcon"}
                                },
                            {
                                "className": "BPMSoft.Button",
                                "style": this.BPMSoft.controls.ButtonEnums.style.TRANSPARENT,
                                "tag": "remove",
                                "markerValue": "remove",
                                "imageConfig": { "bindTo": "Resources.Images.RemoveIcon"}
                                }
                            ],
                        "initActiveRowKeyMap": { "bindTo": "initActiveRowKeyMap"},
                        "activeRowAction": { "bindTo": "onActiveRowAction"},
                        "multiSelect": { "bindTo": "MultiSelect"},
                        }
                    }
                ]
            };
        });
```

    
    

     * Для использования написанного модуля в качестве детали необходимо зарегистрировать его в базе данных. Регистрация сделает деталь видимой в мастере разделов и мастере деталей. Подробности в статье: [ _Деталь_](detal.md);
     * Для отображения детали на странице редактирования активности необходимо выполнить следующие шаги:
       * Создать замещающую схему представления страницы редактирования, указав в качестве родительского модуля страницу, которую необходимо заместить — «ActivityPageV2»;
       * Добавить упоминание созданной детали в свойство «details» схемы представления страницы;
       * Добавить конфигурационный объект модели представления детали в массив модификаций «diff».


Далее приведен пример кода из замещающей схемы представления активности «ActivityPageV2» с добавленной на страницу редактирования на вкладку «Основная информация» деталью «UsrLookupChoiceDetail». 

**Замещающая схема представления активности**
      
```javascript
define("ActivityPageV2", [], function() {
        return {
            entitySchemaName: "Activity",
            attributes: {},
            modules: /**SCHEMA_MODULES*/{}/**SCHEMA_MODULES*/,
            details: /**SCHEMA_DETAILS*/{
                /* Регистрация детали на странице активности. */
                "UsrLookupChoiceDetail": {
                    "schemaName": "UsrLookupChoiceDetail",
                    "entitySchemaName": "UsrLookupChoiceObject",
                    "filter": {
                        "detailColumn": "UsrActivity",
                        "masterColumn": "Id"
                        }
                    }
                }/**SCHEMA_DETAILS*/,
            businessRules: /**SCHEMA_BUSINESS_RULES*/{}/**SCHEMA_BUSINESS_RULES*/,
            methods: {},
            dataModels: /**SCHEMA_DATA_MODELS*/{}/**SCHEMA_DATA_MODELS*/,
            diff: /**SCHEMA_DIFF*/[
                /* Параметры отображения детали на странице активности. */
                {
                    "operation": "insert",
                    "name": "UsrLookupChoiceDetail",
                    "values": {
                        "itemType": 2,
                        "markerValue": "added-detail"
                        },
                    "parentName": "GeneralInfoTab",
                    "propertyName": "items",
                    "index": 0
                    }
                ]/**SCHEMA_DIFF*/
            };
        });
```

    
    

  2. Выполните настройку отображения колонок детали [_по третьему шагу общего алгоритма создания деталей_](../detali/sozdanie-i-nastroyka-detaley.md) для корректного отображения полей детали на странице редактирования активности, по принципу детали «ActivityParticipantDetailV2» из пакета «UIv2».


Рисунок 1 — Деталь с выбором из справочника 

_![Рисунок 1 — Деталь с выбором из справочника](../../media/other/Деталь с выбором из справочника.gif)  


_

Подробнее: [Класс BatchQuery](../opisanie-klassov-dataservice/klass-batchquery-c.md). 

## Второй способ

**Пример.** Реализовать массовое добавление контактов на странице записи раздела «Продажи». 

  1. Перейдите на вкладку «Дизайнер системы», затем «Управление конфигурацией» и откройте пакет, в котором необходимо вносить изменения.
  2. Создайте замещающий объект для модели представления раздела «Добавить» → «Замещающая модель представления».
  3. В новом окне заполните поля для настройки замещающего объекта. В текущем примере в поле «Родительский объект» выберите OpportunityContactDetailV2. При выборе родительского объекта в поле «Родительский объект», поля «Код» и «Заголовок» будут автоматически заполнены из родительского объекта:
     * «Код» — «OpportunityContactDetailV2»;
     * «Заголовок» — «OpportunityContactDetailV2»;
     * «Родительский объект» — «OpportunityContactDetailV2 (OpportunityContactDetailV2)».
  4. Добавьте миксин **LookupMultiAddMixin** в свойство **mixins** схемы детали.
  5. Инициализируйте миксин **LookupMultiAddMixin** в переопределенном методе **init()** схемы детали.
  6. Переопределите метод **getAddRecordButtonVisible()** , чтобы он отвечал за отображение кнопки добавления.
  7. Переопределите метод **onCardSaved()** , чтобы он сохранял страницу детали. Используйте метод **openLookupWithMultiSelect()** для вызова справочного окна с множественным выбором.
  8. Создайте метод **getMultiSelectLookupConfig()** , который настраивает справочное окно для работы с множественным выбором. Этот метод связан с **openLookupWithMultiSelect()** и возвращает объект конфигурации для окна.
  9. Объект конфигурации включает следующие свойства:
     * rootEntitySchemaName — корневая схема объекта;
     * rootColumnName — колонка корневой схемы;
     * relatedEntitySchemaName — схема, связанная с корневой;
     * relatedColumnName — колонка, указывающая на запись в связанной схеме.
  10. Переопределите метод **addRecord()** , отвечающий за добавление записи в деталь. Аналогично **onCardSaved()** используйте **openLookupWithMultiSelect()**. Значение **true** подтверждает необходимость проверки является ли запись новой.


Исходный код схемы детали: 

OpportunityContactDetailV2 
      
```javascript
define("OpportunityContactDetailV2", ["LookupMultiAddMixin"], function() {
        return {
            mixins: {
                /* Подключение миксина к схеме. */
                LookupMultiAddMixin: "BPMSoft.LookupMultiAddMixin"
                },
            methods: {
                /* Переопределение базового метода инициализации схемы. */
                init: function() {
                    this.callParent(arguments);
                    /* Инициализация миксина. */
                    this.mixins.LookupMultiAddMixin.init.call(this);
                    },
                /* Переопределение базового метода отображения кнопки добавления. */
                getAddRecordButtonVisible: function() {
                    /* Отображать кнопку добавления если деталь развернута, даже если для детали не реализована страница записи. */
                    return this.getToolsVisible();
                    },
                /* Переопределение базового метода.
                Обработчик события сохранения страницы записи детали. */
                onCardSaved: function() {
                    /* Открывает справочное окно с множественным выбором записей. */
                    this.openLookupWithMultiSelect();
                    },
                /* Переопределение базового метода добавления записи на деталь. */
                addRecord: function() {
                    /* Открывает справочное окно с множественным выбором записей. */
                    this.openLookupWithMultiSelect(true);
                    },
                /* Метод, который возвращает конфигурационный объект для справочного окна. */
                getMultiSelectLookupConfig: function() {
                    return {
                        /* Корневая схема. */
                        rootEntitySchemaName: "Opportunity",
                        /* Колонка корневой схемы. */
                        rootColumnName: "Opportunity",
                        /* Связанная схема. */
                        relatedEntitySchemaName: "Contact",
                        /* Колонка связанной схемы. */
                        relatedColumnName: "Contact"
                        };
                    }
                }
            };
        });
```

    
    

  11. Сохраните изменения.


Рисунок 2 — Деталь с выбором из справочника 

_![Рисунок 2 — Деталь с выбором из справочника](../../media/upload/v9s6rkcbmgnh1xcs7y0qyql4csl0g1j3.png)  


_

## Связанные темы

- [Деталь](detal.md)
- [Реализация детали с редактируемым реестром](./realizovat-detal-s-redaktiruemym-reestrom.md)
- [Реализация детали со страницей добавления](./realizovat-detal-so-stranitsey-dobavleniya.md)
- [Добавление редактируемого реестра в деталь](./dobavit-redaktiruemyy-reestr-v-detal.md)
- [Скрытие пунктов меню детали с реестром](./skryt-punkty-menyu-detali-s-reestrom.md)
- [Реализация детали типа «Файлы и ссылки»](./realizovat-detal-tipa-fayly-i-ssylki.md)
