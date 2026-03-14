---
title: "Добавление решения DaData для пользовательского раздела"
description: "Использование встроенных полей, добавление полей из API DaData, обогащение данных на странице редактирования."
keywords: [DaData, подсказки, DaDataSuggestionsMixin, EnrichmentDataModuleMixin, Lead, ContactsPassportDetails]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Подключение к сервису DaData"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/podklyuchenie-k-servisu-dadata/dobavlenie-resheniya-dadata-dlya-polzovatelskogo-razdela/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Подключение к сервису DaData***

[↑ К оглавлению](../../INDEX.md)

# Добавление решения DaData для пользовательского раздела

> **Назначение:** настройка подсказок DaData для пользовательских разделов: встроенные поля, добавление полей из DaData, обогащение данных (кнопка «Обогатить данные»).

Решение DaData уже интегрировано в BPMSoft и предусматривает отображение подсказок для таких разделов, как «Контрагенты», а также для страниц «Адреса контрагента» и «Адреса контакта». Однако BPMSoft позволяет настроить работу подсказок и для других разделов, в том числе и пользовательских. 

Для работы с обогащением данных из DaData пользователь должен обладать правом доступа на операцию «Возможность обогащения данных» (код CanEnrichData). 

Для этого предусмотрены три варианта настройки: 

```javascript
[Использование встроенных полей из DaData, которые доступны в справочнике «Поля из DaData»](./dobavlenie-resheniya-dadata-dlya-polzovatelskogo-razdela.md).
[Добавление новых полей из DaData в справочник «Поля из DaData»](./dobavlenie-resheniya-dadata-dlya-polzovatelskogo-razdela.md).
[Обогащение данных для пользовательских разделов](./dobavlenie-resheniya-dadata-dlya-polzovatelskogo-razdela.md).
```



Для корректной работы подсказок выполняют первичную настройку: см. [Настройка решения DaData](./nastroyka-resheniya-dadata.md). 

## Использование встроенных полей из DaData

Рассмотрим пример использования решения DaData с отображением подсказок для раздела «Лиды». 

### Предварительные действия

  1. Перейдите в раздел «Справочники».
  2. Найдите и откройте справочник «Объекты с подсказками DaData», добавьте запись со следующими параметрами: 
     * «Заголовок» — значение «Лид»; 
     * «Имя схемы объекта» — значение «Lead»; 
     * «Используется» — логическое значение «Да». 
  3. Настройте дополнительные поля для синхронизации с DaData. См. [Добавление пользовательского поля для синхронизации с DaData](./dobavlenie-polzovatelskogo-polya-dlya-sinkhronizatsii-s-dadata.md). Для текущего примера добавлена синхронизация поля «Страна» («Country»).


Рисунок 1 — Синхронизация поля «Страна» для раздела «Лиды» 

![Рисунок 1 — Синхронизация поля «Страна» для раздела «Лиды»](../../media/upload/zqcbws4v085lg7svdoaxcfcbkz6bi3us.png)  
### Реализация примера

  1. Перейдите в раздел «Дизайнер системы» → «Управление конфигурацией» и выберите нужный пакет для реализации функциональности;
  2. Создайте замещающую модель представления для страницы. Для этого нажмите на кнопку «Добавить» → «Замещающая модель представления».


Рисунок 2 — Создание замещающей модели представления для страницы редактирования 

![Рисунок 2 — Создание замещающей модели представления для страницы редактирования](../../media/upload/6n31c96y0qgg2koq8sjhyc5g8eylibam.png)  
  3. В новом окне заполните все необходимые поля для настройки замещающего объекта. В нашем случае в поле «Родительский объект» необходимо выбрать «Страница редактирования лида (LeadPageV2)». При выборе родительского объекта в поле «Родительский объект», поля «Код» и «Заголовок» будут автоматически заполнены из родительского объекта. 
     * «Код» — значение «LeadPageV2»;
     * «Заголовок» — значение «Страница редактирования лида»;
     * «Родительский объект» — значение «Страница редактирования лида (LeadPageV2)».


Рисунок 3 — Параметры для настройки замещающей модели представления 

![Рисунок 3 — Параметры для настройки замещающей модели представления](../../media/upload/4eejrtk5pzdpm3l2tvse3iaxab95ci7j.png)  
  4. Создайте константу для вкладки и заголовка поля подсказки. Для корректного отображения значений заголовков рекомендуется использовать локализуемые строки. В таком случае значение заголовка будет зависеть от выбранного в профиле пользователя языка. Для создания константы выполните следующие действия: 
     * В контекстном меню «Локализуемые строки» выберите добавление новой строки, нажав на кнопку ![Иконка Добавить](../../media/upload/zts0ciekut4emm3k07kgvq2oksjtoo7g.svg);
     * Заполните параметры для локализуемой строки заголовка поля: 
       * «Код» — значение «DaDataSearchLineCaption»;
       * «Значение» — значение «Поиск по организации или ИП».


Чтобы задать значения локализуемой строки на других языках, нажмите кнопку ![Иконка Язык](../../media/upload/7gewbztz5814bulvsu7t4bz4032bl2pp.png). 

Рисунок 4 — Параметры для настройки локализуемой строки «Поиск по организации или ИП» 

![Рисунок 4 — Параметры для настройки локализуемой строки «Поиск по организации или ИП»](../../media/upload/jzf9syzlnsdrnm3x66iez4jr2r85igo3.png)  
  * Заполните параметры для локализуемой строки заголовка поля: 
    * «Код» – значение «DaDataGeneralTabContainerGroupCaption»;
    * «Значение» — значение «Подсказки DaData».


Рисунок 5 — Параметры для настройки локализуемой строки «Подсказки DaData» 

![Рисунок 5 — Параметры для настройки локализуемой строки «Подсказки DaData»](../../media/upload/35y54j43zn0olmby0jmmgcc7nrdanv8m.png)  
  5. Добавьте следующий исходный код для схемы страницы редактирования. 

Схема LeadPageV2 
         
```javascript
define("LeadPageV2", ["DaDataSuggestionsMixin"], function() {
        return {
            /**
            * Наименование схемы.
            */
            entitySchemaName: "Lead",
            mixins: {
                /* Миксин для работы с сервисом DaData. */
                DaDataSuggestionsMixin: "BPMSoft.DaDataSuggestionsMixin"
                },
            attributes: {
                /**
                * Строка поиска организации или ИП.
                */
                "DaDataSearchLine": {
                    "contentType": this.BPMSoft.ContentType.SEARCHABLE_TEXT,
                    "caption": { "bindTo": "Resources.Strings.DaDataSearchLineCaption"},
                    "dataValueType": this.BPMSoft.DataValueType.TEXT,
                    "searchableTextConfig": {
                        "listAttribute": "DaDataSuggestions",
                        "prepareListMethod": "prepareSuggestionsExpandableList",
                        "listViewItemRenderMethod": "onSuggestionsListViewItemRender",
                        "itemSelectedMethod": "onSuggestionItemSelected"
                        }
                    },
                /**
                * Массив подсказок, полученных из DaData по последнему запросу.
                */
                "DaDataSuggestions": {
                    dataValueType: this.BPMSoft.DataValueType.CUSTOM_OBJECT,
                    value: []
                    },
                /**
                * Сопоставление полей DaData с полями на карточке.
                */
                "DaDataSuggestionsSettings": {
                    dataValueType: this.BPMSoft.DataValueType.CUSTOM_OBJECT,
                    value: []
                    },
                /**
                * Имя поля, в которое будет сохраняться отображаемое значение подсказки.
                */
                "DaDataDisplayColumnName": {
                    dataValueType: this.BPMSoft.DataValueType.TEXT,
                    value: "Account"
                    },
                /**
                * Признак отображения блока подсказок на странице.
                */
                "DaDataIsActive": {
                    "type": BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN,
                    "dataValueType": BPMSoft.DataValueType.BOOLEAN,
                    "value": false
                    }
                },
            details: /**SCHEMA_DETAILS*/ {} /**SCHEMA_DETAILS*/,
            methods: {
                /**
                * Инициализация карточки.
                * @overridden
                */
                init: function(callback, scope) {
                    let parentInit = this.getParentMethod(this, arguments);
                    /* Инициализация решения DaData на карточке. */
                    this.initDaDataSuggestionsEntity(this.entitySchemaName, function(result) {
                            this.set("DaDataIsActive", result);
                            parentInit();
                            }, this);
                    },
                /**
                * @inheritdoc BPMSoft.BasePageV2#onEntityInitialized
                * @overridden
                */
                onEntityInitialized: function() {
                    /* Инициализация настроек для решения DaData. */
                    this.initDaDataSuggestionsSettings(this.entitySchemaName);
                    /* Вызов базовой реализации. */
                    this.callParent(arguments);
                    /* Обновление поля с поиском контрагента. */
                    this.updateSearchLines();
                    },
                /**
                * Получение списка контрагентов.
                */
                enrichData: function(entity, callback){
                    this.callGetAccountSuggestionsFullList(entity, callback)
                    },
                /**
                * Вызов сервиса DaData.
                */
                callDaDataService: function(partialName){
                    this.callDaDataAccountSuggestionsService(partialName, "DaDataSearchLine")
                    },
                },
            modules: {},
            /**
            * Конфигурация визуального отображения элементов.
            */
            diff: /**SCHEMA_DIFF*/[
                /* Добавление контейнера. */
                {
                    "operation": "insert",
                    "name": "DaDataHeaderContainer",
                    "parentName": "CardContentContainer",
                    "propertyName": "items",
                    "values": {
                        "itemType": this.BPMSoft.ViewItemType.CONTAINER,
                        "items": [],
                        "markerValue": {"bindTo": "DaDataHeaderContainerMarkerValue"},
                        "visible": {"bindTo": "DaDataIsActive"}
                        },
                    "index": 4
                    },
                /* Добавление подсказки для контейнера. */
                {
                    "operation": "insert",
                    "name": "DaDataGeneralTabContainerGroup",
                    "values": {
                        "caption": {
                            "bindTo": "Resources.Strings.DaDataGeneralTabContainerGroupCaption"
                            },
                        "itemType": 15,
                        "markerValue": "added-group",
                        "items": []
                        },
                    "parentName": "DaDataHeaderContainer",
                    "propertyName": "items",
                    "index": 0
                    },
                {
                    "operation": "insert",
                    "name": "DaDataGeneralTabContainerGridLayout",
                    "values": {
                        "itemType": 0,
                        "items": []
                        },
                    "parentName": "DaDataGeneralTabContainerGroup",
                    "propertyName": "items",
                    "index": 0
                    },
                /* Добавление поля с поиском контрагента. */
                {
                    "operation": "insert",
                    "name": "DaDataSearchLine",
                    "values": {
                        "layout": {
                            "colSpan": 24,
                            "rowSpan": 1,
                            "column": 0,
                            "row": 0
                            },
                        "bindTo": "DaDataSearchLine"
                        },
                    "parentName": "DaDataGeneralTabContainerGridLayout",
                    "propertyName": "items",
                    "index": 0
                    }
                ]/**SCHEMA_DIFF*/
            };
        });
```



После выполнения указанных шагов рекомендуется очистить кэш браузера и обновить страницу. 

### Результат реализации функциональности

В результате на страницу редактирования раздела «Лиды» добавлена вкладка с полем для поиска контрагентов. При выборе контрагента поле «Страна» автоматически синхронизируется с данными DaData. 

Рисунок 6 — Пример отображения поля с выбранным контрагентом 

![Рисунок 6 — Пример отображения поля с выбранным контрагентом](../../media/upload/4kthyzlosehfa3ny1bf8ijksqytzilwi.png)  
## Добавление новых полей из DaData

Рассмотрим пример использования сервиса DaData для пользовательских полей в разделе. В качестве примера будем использовать [API для получения мест выдачи паспортов](https://dadata.ru/api/suggest/fms_unit/). Это позволит интегрировать функцию автозаполнения для полей, связанных с местами выдачи документов. Поля будут созданы в новом пользовательском разделе, однако аналогично можно настроить автозаполнение и для других разделов, в том числе базовых. 

### Предварительные действия

#### Выбор API

Из [каталога DaData](https://dadata.ru/api/) выбираем API, которое подходит для решения задачи обогащения данных. Для получения данных места выдачи паспорта будем использовать [API: кем выдан паспорт](https://dadata.ru/api/suggest/fms_unit/). 

Из каталога DaData поддерживаются API с базовым адресом https://suggestions.dadata.ru/. 

#### Сопоставление справочных значений

Используемый API предоставляет справочную информацию о типе подразделения в формате: 

  * 0 — подразделение ФМС;
  * 1 — ГУВД или МВД региона;
  * 2 — УВД или ОВД района или города;
  * 3 — отделение полиции.


Для обеспечения корректного сопоставления справочных значений, полученных из DaData и BPMSoft, создадим объект «Тип подразделения». 

Таблица 1 — Атрибуты объекта «Тип подразделения» 

**Атрибут** |  **Значение**  
---|---  
Код объекта  |  DepartmentType   
Заголовок объекта  |  Тип подразделения   
Родительский объект  |  BaseLookup   
  
Таблица 2 — Колонки объекта «Тип подразделения» 

**Заголовок** |  **Код** |  **Тип данных**  
---|---|---  
Код  |  DaDataSuggestionsCode  |  Строка (50 символов)   
  
При создании объекта для справочника необходимо обязательное наличие колонки с кодом «DaDataSuggestionsCode». Эта колонка предназначена для хранения цифрового обозначения элементов справочника, полученных из DaData, и используется для их корректного сопоставления. 

После того как объект был успешно опубликован, требуется выполнить его регистрацию в разделе «Справочники» под названием «Типы подразделений (Паспортные данные)». После регистрации необходимо заполнить данный справочник следующими значениями: 

Таблица 3 — Заполнение справочника «Типы подразделений (Паспортные данные)» 

**Название** |  **Код**  
---|---  
Подразделение ФМС  |  0   
ГУВД или МВД региона  |  1   
УВД или ОВД района или города  |  2   
Отделение полиции  |  3   
  
#### Создание объекта для сопоставления из DaData

Создадим объект «Паспортные данные контакта» (код «ContactsPassportDetails») со следующим набором полей и атрибутов: 

Таблица 4 — Атрибуты объекта «Паспортные данные контакта» 

**Атрибут** |  **Значение**  
---|---  
Код объекта  |  ContactsPassportDetails   
Заголовок объекта  |  Паспортные данные контакта   
Родительский объект  |  BaseEntity   
Отображаемое значение  |  Номер   
  
Таблица 5 — Колонки объекта «Паспортные данные контакта» 

**Заголовок** |  **Код** |  **Тип данных**  
---|---|---  
Серия  |  Series  |  Строка (50 символов)   
Номер  |  Number  |  Строка (50 символов)   
Код подразделения  |  DepartmentCode  |  Строка (50 символов)   
Наименование подразделения  |  DepartmentName  |  Строка (500 символов)   
Тип подразделения  |  DepartmentType  |  Справочник (Источник данных: DepartmentType)   
Контакт  |  Contact  |  Contact   
Код региона  |  RegionCode  |  Строка (50 символов)   
  
После успешной публикации объекта необходимо создать новый раздел «Паспортные данные контактов» и разместить его в одном из доступных рабочих мест, например, «Приложения». См. [Создание нового раздела](../upravlenie-razdelami/sozdanie-novogo-razdela.md). 

#### Дополнение справочника «Объекты с подсказками DaData»

В справочник «Объекты с подсказками DaData» требуется внести запись об объекте, для которого планируется выполнять обогащение данных: 

Таблица 6 — Новая запись в справочнике «Объекты с подсказками DaData» 

**Заголовок** |  **Имя схемы объекта** |  **Используется**  
---|---|---  
Паспортные данные контакта  |  ContactsPassportDetails  |  Да   
  
В поле «Имя схемы объекта» необходимо указать код объекта, для которого планируется выполнять обогащение. 

#### Дополнение справочника «Поля из DaData»

В справочник «Поля из DaData» необходимо добавить записи о полях на стороне DaData, с которыми планируется сопоставление на странице редактирования объекта в BPMSoft: 

Таблица 7 — Новые записи в справочнике «Поля из DaData» 

**Название** |  **Код** |  **Тип**  
---|---|---  
Наименование подразделения  |  value  |  Организация   
Код подразделения  |  code  |  Организация   
Вид подразделения (1 цифра)  |  type  |  Организация   
Код региона (2 цифры)  |  region_code  |  Организация   
  
В поле «Код» необходимо указать код соответствующего поля из ответа, предоставляемого сервисом DaData. При работе с вложенными объектами в ответе, такими как поля data.code, data.name, data.region_code и data.type, рекомендуется исключить префикс «data.» при создании записей в справочнике. 

#### Дополнение справочника «Настройки подсказок DaData»

В справочник «Настройки подсказок DaData» необходимо добавить записи о подсказках, интеграции с которыми мы добавляем для страницы редактирования объекта. 

Для объекта «Паспортные данные контакта» добавляем следующие записи: 

Таблица 8 — Новые записи в справочнике «Настройки подсказок DaData» 

**Объект** |  **Поля из****DaData** |  **Имя колонки объекта** |  **Используется**  
---|---|---|---  
Паспортные данные контакта  |  Наименование подразделения  |  DepartmentName  |  Да   
Паспортные данные контакта  |  Код подразделения  |  DepartmentCode  |  Да   
Паспортные данные контакта  |  Вид подразделения (1 цифра)  |  DepartmentType  |  Да   
Паспортные данные контакта  |  Код региона (2 цифры)  |  RegionCode  |  Да   
  
В поле «Имя колонки объекта» необходимо указать код колонки объекта на стороне BPMSoft, сопоставление с которым будет происходить при обогащении данных. 

### Добавление поля с подсказами на странице редактирования

#### Реализация примера

  1. Перейдите в раздел «Дизайнер системы» → «Управление конфигурацией» и выберите нужную клиентскую схему для реализации функциональности.
  2. Добавьте следующий исходный код для схемы страницы редактирования:


Страница редактирования: «Паспортные данные контакта» (Код «ContactsPassportDetailsPage») 
      
```javascript
define("ContactsPassportDetailsPage", ["DaDataSuggestionsMixin"], function() {
        return {
            entitySchemaName: "ContactsPassportDetails",
            attributes: {
                /**
                * Сопоставление полей DaData с полями на карточке.
                */
                "DaDataSuggestionsSettings": {
                    dataValueType: this.BPMSoft.DataValueType.CUSTOM_OBJECT,
                    value: []
                    },
                
                /**
                * URL для запроса к DaData.
                */
                "DaDataRequestUrl": {
                    dataValueType: this.BPMSoft.DataValueType.TEXT,
                    value: "suggestions/api/4_1/rs/suggest/fms_unit" // ← Необходимо указать адрес API DaData, из которого выполняется обогащение
                    },
                
                /**
                * Сопоставление полей DaData с полями на карточке.
                */
                "DaDataDisplayColumnName": {
                    dataValueType: this.BPMSoft.DataValueType.TEXT,
                    value: "DepartmentName" // ← Необходимо указать код колонки объекта, который будет использоваться для сопоставления
                    },
                
                /**
                * Поле, по которому проводится поиск по DaData.
                */
                "DepartmentName": { // ← Необходимо указать код колонки объекта, который будет использоваться в качестве поля для автозаполнения
                    "contentType": this.BPMSoft.ContentType.SEARCHABLE_TEXT,
                    "searchableTextConfig": {
                        "listAttribute": "DaDataSuggestions",
                        "prepareListMethod": "prepareSuggestionsExpandableList",
                        "listViewItemRenderMethod": "onSuggestionsListViewItemRender",
                        "itemSelectedMethod": "onSuggestionItemSelected"
                        }
                    },
                
                /**
                * Признак отображения блока подсказок на странице.
                */
                "DaDataIsActive": {
                    "type": BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN,
                    "dataValueType": BPMSoft.DataValueType.BOOLEAN,
                    "value": false
                    },
                },
            mixins: {
                DaDataSuggestionsMixin: "BPMSoft.DaDataSuggestionsMixin"
                },
            modules: /**SCHEMA_MODULES*/{}/**SCHEMA_MODULES*/,
            details: /**SCHEMA_DETAILS*/{}/**SCHEMA_DETAILS*/,
            businessRules: /**SCHEMA_BUSINESS_RULES*/{}/**SCHEMA_BUSINESS_RULES*/,
            businessRulesMultiplyActions: /**SCHEMA_ANGULAR_BUSINESS_RULES*/{}/**SCHEMA_ANGULAR_BUSINESS_RULES*/,
            methods: {
                init: function(callback, scope) {
                    let parentInit = this.getParentMethod(this, arguments);
                    this.initDaDataSuggestionsEntity(this.entitySchemaName, function(result) {
                            this.set("DaDataIsActive", result);
                            parentInit();
                            }, this);
                    },
                
                onEntityInitialized: function() {
                    this.initDaDataSuggestionsSettings(this.entitySchemaName);
                    this.callParent(arguments);
                    },
                
                callDaDataService: function(partialName){
                    this.callDaDataSuggestionsService(partialName, this.$DaDataRequestUrl, "DaDataSearchLine");
                    },
                
                enrichData: function(entity, callback){
                    this.callGetDaDataObjectResponse(entity.name, this.$DaDataRequestUrl, callback)
                    },
                },
            dataModels: /**SCHEMA_DATA_MODELS*/{}/**SCHEMA_DATA_MODELS*/,
            diff: /**SCHEMA_DIFF*/[
                /**
                * Остальные элементы страницы редактирования.
                */
                ]/**SCHEMA_DIFF*/
            };
        });
```

    
    

Обратите внимание: 

  1. В массиве зависимостей должна быть указана зависимость от миксина **DaDataSuggestionsMixin**.
  2. В атрибуте **DaDataRequestUrl** в качестве значения передается путь к API, которое используется для обогащения. Для API с полным адресом https://suggestions.dadata.ru в качестве значения атрибута указывается suggestions/api/4_1/rs/suggest/fms_unit.
  3. В атрибуте **DepartmentName** указан код колонки, которая будет настроена как поле с подсказками. В данном примере поле «Наименование подразделение» (с кодом «DepartmentName») станет полем с подсказками.


После выполнения указанных шагов рекомендуется очистить кэш браузера и обновить страницу. 

#### Результат реализации функциональности

В результате на странице редактирования паспортных данных контакта поле «Наименование подразделения» будет реализовано как поле с подсказками. 

При вводе кода или наименования подразделения будет осуществляться поиск совпадений, и подходящие варианты подсказок будут отображаться в выпадающем списке. 

После выбора значения из списка система автоматически сопоставит остальные поля с данными, указанными в справочнике «Настройки подсказок DaData». В результате значения, полученные из сервиса DaData, будут отображаться в соответствующих полях. 

Рисунок 7 — Пример отображения подсказок в поле «Наименование подразделения» 

![Рисунок 7 — Пример отображения подсказок в поле «Наименование подразделения»](../../media/other/Рисунок 7 — Пример отображения подсказок в поле «Наименование подразделения».gif)  
### Обогащение данных для пользовательских разделов

На страницу редактирования можно добавить элемент управления, который будет запускать процесс обогащения данных. В качестве такого элемента могут выступать как новое пользовательское действие, так и кнопка, добавляемая непосредственно на страницу редактирования. 

Рассмотрим пример добавления нового пользовательского действия «Обогатить данные» на страницу редактирования объекта «Паспортные данные контакта». 

Перед добавлением функциональности обогащения данных должны быть выполнены [Предварительные действия](./dobavlenie-resheniya-dadata-dlya-polzovatelskogo-razdela.md) для пользовательского раздела. 

#### Реализация примера

  1. Перейдите в раздел «Дизайнер системы» → «Управление конфигурацией» и выберите нужную клиентскую схему для реализации функциональности.
  2. Добавьте следующий исходный код для схемы страницы редактирования:


Страница редактирования: «Паспортные данные контакта» (Код «ContactsPassportDetailsPage») 
      
```javascript
define("ContactsPassportDetailsPage", ["DaDataSuggestionsMixin", "EnrichmentDataModuleMixin"], function() {
        return {
            entitySchemaName: "ContactsPassportDetails",
            attributes: {
                /**
                * Сопоставление полей DaData с полями на карточке.
                */
                "DaDataSuggestionsSettings": {
                    dataValueType: this.BPMSoft.DataValueType.CUSTOM_OBJECT,
                    value: []
                    },
                
                /**
                * URL для запроса к DaData.
                */
                "DaDataRequestUrl": {
                    dataValueType: this.BPMSoft.DataValueType.TEXT,
                    value: "suggestions/api/4_1/rs/suggest/fms_unit" // ← Необходимо указать адрес API DaData, из которого выполняется обогащение
                    },
                
                /**
                * Сопоставление полей DaData с полями на карточке.
                */
                "DaDataDisplayColumnName": {
                    dataValueType: this.BPMSoft.DataValueType.TEXT,
                    value: "DepartmentName" // ← Необходимо указать код колонки объекта, который будет использоваться для сопоставления
                    },
                
                /**
                * Поле, по которому проводится поиск по DaData.
                */
                "DepartmentName": { // ← Необходимо указать код колонки объекта, который будет использоваться в качестве поля для автозаполнения
                    "contentType": this.BPMSoft.ContentType.SEARCHABLE_TEXT,
                    "searchableTextConfig": {
                        "listAttribute": "DaDataSuggestions",
                        "prepareListMethod": "prepareSuggestionsExpandableList",
                        "listViewItemRenderMethod": "onSuggestionsListViewItemRender",
                        "itemSelectedMethod": "onSuggestionItemSelected"
                        }
                    },
                
                /**
                * Признак отображения блока подсказок на странице.
                */
                "DaDataIsActive": {
                    "type": BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN,
                    "dataValueType": BPMSoft.DataValueType.BOOLEAN,
                    "value": false
                    },
                
                "EnrichmentOperationCode": {
                    dataValueType: this.BPMSoft.DataValueType.TEXT,
                    value: "CanEnrichData" // ← Доступ к операции для обогащения данных
                    },
                },
            mixins: {
                DaDataSuggestionsMixin: "BPMSoft.DaDataSuggestionsMixin",
                EnrichmentDataModuleMixin: "BPMSoft.EnrichmentDataModuleMixin" // ← Подключение нового миксина
                },
            modules: /**SCHEMA_MODULES*/{
                "EnrichmentModule": { // ← Добавление модуля модального окна с обогащением данных
                    "config": {
                        "schemaName": "GlobalEnrichmentSchema",
                        "isSchemaConfigInitialized": true,
                        "useHistoryState": false,
                        "parameters": {
                            "viewModelConfig": {
                                "AlignToElId": "EnrichmentButtonContainer",
                                "PrimaryColumnName": "Id"
                                }
                            }
                        }
                    }
                }/**SCHEMA_MODULES*/,
            details: /**SCHEMA_DETAILS*/{}/**SCHEMA_DETAILS*/,
            messages: {
                "GetEntityScope" : {
                    mode: this.BPMSoft.MessageMode.PTP,
                    direction: this.BPMSoft.MessageDirectionType.SUBSCRIBE
                    },
                "HideEnrichmentDataModule": {
                    mode: this.BPMSoft.MessageMode.PTP,
                    direction: this.BPMSoft.MessageDirectionType.SUBSCRIBE
                    },
                "GetDaDataSuggestionsSettings": {
                    mode: this.BPMSoft.MessageMode.PTP,
                    direction: this.BPMSoft.MessageDirectionType.SUBSCRIBE
                    },
                "SetAccountData": {
                    mode: this.BPMSoft.MessageMode.PTP,
                    direction: this.BPMSoft.MessageDirectionType.SUBSCRIBE
                    },
                "ShowEnrichmentDataModule": {
                    mode: this.BPMSoft.MessageMode.PTP,
                    direction: this.BPMSoft.MessageDirectionType.PUBLISH
                    },
                "GetDetailId": {
                    mode: this.BPMSoft.MessageMode.PTP,
                    direction: this.BPMSoft.MessageDirectionType.SUBSCRIBE
                    },
                },
            businessRules: /**SCHEMA_BUSINESS_RULES*/{}/**SCHEMA_BUSINESS_RULES*/,
            businessRulesMultiplyActions: /**SCHEMA_ANGULAR_BUSINESS_RULES*/{}/**SCHEMA_ANGULAR_BUSINESS_RULES*/,
            methods: {
                init: function(callback, scope) {
                    this.mixins.EnrichmentDataModuleMixin.init.call(this); // Вызов миксина EnrichmentDataModuleMixin
                    let parentInit = this.getParentMethod(this, arguments);
                    this.initDaDataSuggestionsEntity(this.entitySchemaName, function(result) {
                            this.set("DaDataIsActive", result);
                            parentInit();
                            }, this);
                    },
                
                onEntityInitialized: function() {
                    this.initDaDataSuggestionsSettings(this.entitySchemaName);
                    this.callParent(arguments);
                    },
                
                subscribeSandboxEvents: function() {
                    this.callParent(arguments);
                    this.sandbox.subscribe("GetEntityScope", function() {
                            return this;
                            }, this);
                    },
                
                callDaDataService: function(partialName){
                    this.callDaDataSuggestionsService(partialName, this.$DaDataRequestUrl, "DaDataSearchLine");
                    },
                
                enrichData: function(entity, callback){
                    this.callGetDaDataObjectResponse(entity.name, this.$DaDataRequestUrl, callback)
                    },
                
                /**
                * Добавление нового пользовательского действия "Обогатить данные".
                */
                getActions: function() {
                    let actions = this.callParent(arguments);
                    
                    actions.addItem(this.getButtonMenuItem({
                                Type: "BPMSoft.MenuSeparator",
                                Caption: ""
                                }));
                    
                    actions.addItem(this.getButtonMenuItem({
                                "Caption": "Обогатить данные",
                                "Tag": "loadEnrichmentModule",
                                "Enabled": true
                                }));
                    
                    return actions;
                    }
                },
            dataModels: /**SCHEMA_DATA_MODELS*/{}/**SCHEMA_DATA_MODELS*/,
            diff: /**SCHEMA_DIFF*/[
                /**
                * Остальные элементы страницы редактирования.
                */
                {
                    "operation": "insert",
                    "name": "EnrichmentModuleContainer",
                    "parentName": "CardContentWrapper",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                        "visible": {
                            "bindTo": "IsEnrichmentModuleVisible"
                            },
                        "items": []
                        }
                    },
                {
                    "operation": "insert",
                    "name": "EnrichmentModule",
                    "parentName": "EnrichmentModuleContainer",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.MODULE
                        }
                    },
                ]/**SCHEMA_DIFF*/
            };
        });
```

    
    

Обратите внимание: 

  1. В массиве зависимостей должна быть указана зависимость от миксина **EnrichmentDataModuleMixin**.
  2. В блоке **modules** необходимо добавить модуль модального окна.
  3. В массиве модификаций diff должен быть добавлен контейнер, в который будет размещен модуль модального окна обогащения.
  4. Для реализации нового пользовательского действия «Обогатить данные» добавляется метод **getActions**.


После выполнения указанных шагов рекомендуется очистить кэш браузера и обновить страницу. 

#### Результат реализации функциональности

В результате на странице редактирования появится новое действие «Обогатить данные». 

Рисунок 8 — Новое действие «Обогатить данные» 

![Рисунок 8 — Новое действие «Обогатить данные»](../../media/upload/dwlk8vb3uyn3wmglc1sre6eu2rvbiuk3.png)  
При нажатии на «Обогатить данные» открывается модальное окно, где пользователь может выбрать поля для обновления на странице редактирования объекта. После того как все необходимые поля для обновления будут отмечены, необходимо нажать кнопку «Сохранить» для применения изменений на странице редактирования. 

Рисунок 9 — Модальное окно обогащения данных 

![Рисунок 9 — Модальное окно обогащения данных](../../media/upload/r7i6oydr935cdpiz28eniluo7qcp0ta2.png)  
## Ресурсы

[Пакет с реализацией примера (использование встроенных полей из DaData)](https://educloud.omnichannel.ru/s/X6gzxjeFZyxVbOO/download)  
[Пакет с реализацией примера (добавление поля с подсказами на странице редактирования)](https://educloud.omnichannel.ru/s/1gYmtNWBhZCHprn/download)

## Связанные темы

- [Настройка решения DaData](./nastroyka-resheniya-dadata.md) — первичная настройка.
- [Добавление пользовательского поля для синхронизации с DaData](./dobavlenie-polzovatelskogo-polya-dlya-sinkhronizatsii-s-dadata.md) — новое поле и справочники.
