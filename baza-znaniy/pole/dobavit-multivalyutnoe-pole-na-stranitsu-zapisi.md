---
title: "Мультивалютное поле на странице записи"
description: "Добавление мультивалютного поля с конвертацией по курсу (MultiCurrencyEditUtilities, MoneyModule)."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Поле"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/pole/dobavit-multivalyutnoe-pole-na-stranitsu-zapisi/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Поле***

[↑ К оглавлению](../../INDEX.md)

# Мультивалютное поле на странице записи

> **Назначение:** мультивалютное поле позволяет вводить и отображать суммы в разных валютах с автоматической конвертацией по курсу.

Мультивалютное поле — элемент модуля, позволяющий вводить и отображать денежные значения в различных валютах с автоматической конвертацией на основе текущего курса валют. 

Для добавления мультивалютного поля на страницу записи используется следующие модули BPMSoft:

  1. Миксин BPMSoft.MultiCurrencyEditUtilities — обеспечивает инициализацию и взаимодействие с элементами управления, связанными с мультивалютными данными.
  2. MoneyModule — выполняет загрузку курса валют на основе выбранной валюты.
  3. MultiCurrencyEdit — используется для создания интерфейса редактирования денежного значения с поддержкой нескольких валют.


## Добавление и настройка мультивалютного поля

**_Пример._**_На страницу создания и редактирования записи раздела «Контрагенты» добавить мультивалютное поле «Годовая прибыль»._

### Модификация схемы объекта «Контрагент»

  1. Перейдите на вкладку «Дизайнер системы» ![Дизайнер системы](../../media/upload/ib2wjyw1jlaezpxjb7j7xzi4k0u7p1gp.svg), затем «Управление конфигурацией» и выберите нужный пакет для реализации функциональности.
  2. Добавьте замещающий объект «Добавить» → «Замещающий объект».
  3. Заполните необходимые параметры объекта: 
     * «Код» — « Account»;
     * «Заголовок» — «Контрагент»;
     * «Родительский объект» — «Account».
  4. Добавьте новое поле «Валюта». Для этого в контекстном меню «Колонки» выберите добавление нового поля ![Добавление нового поля](../../media/upload/bvc54urswtig5bcw3jqiv8xf8csc7yyw.svg), затем в списке выберите «Справочник». 
  5. Заполните необходимые параметры для нового поля: 
     * «Код» — «BpmCurrency»;
     * «Заголовок» — «Валюта»;
     * «Значение по умолчанию» — системная настройка «Базовая валюта» (PrimaryCurrency).  

  6. Создайте поля, которые содержат значения годовой прибыли, годовой прибыли в базовой валюте и курс валют. Список полей приведен ниже в таблице.


Таблица 1 — Описание полей 

Код  |  Заголовок  |  Тип данных   
---|---|---  
BpmAnnualProfit  |  Годовая прибыль  |  Деньги   
BpmPrimaryAnnualProfit  |  Годовая прибыль, в б.в.  |  Деньги   
BpmCurrencyRate  |  Курс  |  Дробное число (0,0001)   
  
  7. На панели действий дизайнера объектов выберите «Сохранить», а затем «Опубликовать».


В схеме объекта может быть определена только одна колонка — для хранения общей суммы в выбранной валюте. Остальные колонки могут являться виртуальными, если бизнес–задача не предполагает хранения в базе данных их значений. Они могут быть определены как атрибуты в схеме модели представления. 

### Создание замещающей схемы страницы «Контрагент»

  1. Перейдите на вкладку «Дизайнер системы» ![Дизайнер системы](../../media/upload/ib2wjyw1jlaezpxjb7j7xzi4k0u7p1gp.svg), затем «Управление конфигурацией» и выберите нужный пакет для реализации функциональности.
  2. Создайте замещающую модель для страницы. Для этого нажмите на кнопку «Добавить» → «Замещающая модель представления».
  3. В новом окне заполните все необходимые поля для настройки замещающего объекта. Для реализации примера в поле «Родительский объект» выберите «Страница редактирования контрагента (AccountPageV2)». При выборе родительского объекта в поле «Родительский объект» поля «Код» и «Заголовок» будут автоматически заполнены из родительского объекта. 
     * «Код» — «AccountPageV2»;
     * «Заголовок» — «Страница редактирования контрагента»;
     * «Родительский объект» — «Страница редактирования контрагента (AccountPageV2)».
  4. В объявлении класса модели представления в качестве зависимостей добавьте модули «MoneyModule», «MultiCurrencyEdit» и «MultiCurrencyEditUtilities». В данных модулях реализована логика подсчета валюты.
  5. Для добавления поля на страницу необходимо на замещенной схеме добавить описание поля «Годовая прибыль» в свойстве «diff».
  6. Добавьте необходимые атрибуты в свойстве «attributes»: 
     * BpmCurrency — валюта. Соответствует полю «BpmCurrency»;
     * BpmCurrencyRate — курс выбранной валюты. Соответствует полю «BpmCurrencyRate»;
     * BpmAnnualProfit — годовая прибыль. Соответствует полю «BpmAnnualProfit»;
     * BpmPrimaryAnnualProfit — годовая прибыль в базовой валюте. Соответствует полю «BpmPrimaryAnnualProfit»;
     * Currency — валюта. Атрибут создается для взаимодействия с мультивалютным модулем. Атрибут является виртуальной колонкой, которую с помощью метода–обработчика свяжете с колонкой «BpmCurrency»;
     * CurrencyRateList — коллекция курсов валют справочника «Курс валюты». Необходим для правильной работы модуля конвертирования валюты;
     * CurrencyButtonMenuList — коллекция кнопок выпадающего списка для выбора валюты. Необходима для правильной работы модуля конвертирования валюты.
  7. В свойство «mixins» добавьте миксин «MultiCurrencyEditUtilities».
  8. Реализуйте методы в свойстве «methods»: 
     * onEntityInitialized — переопределенный базовый метод, который срабатывает после загрузки страницы. Добавьте заполнение атрибута «Currency» (Валюта) значением из поля «BpmCurrency» и вызовите инициализацию миксина this.mixins.MultiCurrencyEditUtilities.init.call(this);
     * setCurrencyRate — установка курса валюты;
     * recalculateAnnualProfit — пересчет годовой прибыли в зависимости от валюты;
     * recalculatePrimaryAnnualProfit — пересчет годовой прибыли в базовой валюте в зависимости от валюты;
     * onVirtualCurrencyChange — метод–обработчик изменения виртуальной колонки валюты.

Исходный код схемы: 
         
         1. /* Для реализации мультивалютного поля добавьте зависимость к модулям MoneyModule, MultiCurrencyEdit и MultiCurrencyEditUtilities. */
```javascript
define("AccountPageV2", ["MoneyModule", "MultiCurrencyEdit", "MultiCurrencyEditUtilities"],
    function(MoneyModule, MultiCurrencyEdit, MultiCurrencyEditUtilities) {
        return {
            /**
            * Наименование объекта. 
            */
            entitySchemaName: "Account",
            /**
            * Атрибуты модели представления. 
            */
            attributes: {
                /* Валюта. */
                "BpmCurrency": {
                    /* Тип данных поля – Справочник. */
                    "dataValueType": this.BPMSoft.DataValueType.LOOKUP,
                    /* Конфигурация справочника валют. */
                    "lookupListConfig": {
                        "columns": [
                            "Division", 
                            "Symbol"
                            ]
                        }
                    },
                /* Курс. */
                "BpmCurrencyRate": {
                    /* Тип данных поля – Число с плавающей запятой. */
                    "dataValueType": this.BPMSoft.DataValueType.FLOAT,
                    /* Зависимости поля. */
                    "dependencies": [
                        {
                            /* Значение колонки "BpmCurrencyRate" зависит от значения колонки "BpmCurrency". */
                            "columns": ["BpmCurrency"],
                            /* Метод–обработчик события изменения поля "BpmCurrency". */
                            "methodName": "setCurrencyRate"
                            }
                        ]
                    },
                /* Годовая прибыль. */
                "BpmAnnualProfit": {
                    /* Тип данных поля – Число с плавающей запятой. */
                    "dataValueType": this.BPMSoft.DataValueType.FLOAT,
                    /* Зависимости поля. */
                    "dependencies": [
                        {
                            "columns": ["BpmCurrencyRate", "BpmCurrency"],
                            "methodName": "recalculateAnnualProfit"
                            }
                        ]
                    },
                /* Годовая прибыль в базовой валюте. */
                "BpmPrimaryAnnualProfit": {
                    /* Зависимости поля. */
                    "dependencies": [
                        {
                            "columns": ["BpmAnnualProfit"],
                            "methodName": "recalculatePrimaryAnnualProfit"
                            }
                        ]
                    },
                /* Валюта — виртуальная колонка для совместимости с модулем MultiCurrencyEditUtilities. */
                "Currency": {
                    /* Тип атрибута – Виртуальная колонка. */
                    "type": this.BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN,
                    /* Тип данных поля – Справочник. */
                    "dataValueType": this.BPMSoft.DataValueType.LOOKUP,
                    "lookupListConfig": {
                        "columns": ["Division"]
                        },
                    "dependencies": [
                        {
                            "columns": ["Currency"],
                            "methodName": "onVirtualCurrencyChange"
                            }
                        ]
                    },
                /* Коллекция курсов валют. */
                "CurrencyRateList": {
                    /* Тип данных поля – Коллекция. */
                    dataValueType: this.BPMSoft.DataValueType.COLLECTION,
                    value: this.Ext.create("BPMSoft.Collection")
                    },
                /* Коллекция для кнопки выбора валюты. */
                "CurrencyButtonMenuList": {
                    /* Тип данных поля – Коллекция. */
                    dataValueType: this.BPMSoft.DataValueType.COLLECTION,
                    value: this.Ext.create("BPMSoft.BaseViewModelCollection")
                    }
                },
            /**
            * Миксины модели представления. 
            */
            mixins: {
                /* Миксин управления мультивалютностью на странице записи. */
                MultiCurrencyEditUtilities: "BPMSoft.MultiCurrencyEditUtilities"
                },
            /**
            * Методы модели представления. 
            */
            methods: {
                /** 
                * Переопределение базового метода, который срабатывает после загрузки страницы. 
                */
                onEntityInitialized: function() {
                    /* Вызывается родительская реализация метода. */
                    this.callParent(arguments);
                    /* Установка значения валюты для атрибута. */
                    this.set("Currency", this.get("BpmCurrency"));
                    /* Инициализация миксина управления мультивалютностью. */
                    this.mixins.MultiCurrencyEditUtilities.init.call(this);
                    },
                
                /** 
                * Устанавливает курс валюты. 
                */
                setCurrencyRate: function() {
                    /* Загружает курс валют. */
                    MoneyModule.LoadCurrencyRate.call(this, "BpmCurrency", "BpmCurrencyRate");
                    },
                
                /** 
                * Пересчитывает годовую прибыль в зависимости от выбранной валюты. 
                */
                recalculateAnnualProfit: function() {
                    const currency = this.get("BpmCurrency");
                    const division = currency ? currency.Division : null;
                    MoneyModule.RecalcCurrencyValue.call(this, "BpmCurrencyRate", "BpmAnnualProfit", "BpmPrimaryAnnualProfit", division);
                    },
                
                /**
                * Пересчитывает годовую прибыль в базовой валюте в зависимости от выбранной валюты. 
                */
                recalculatePrimaryAnnualProfit: function() {
                    const currency = this.get("BpmCurrency");
                    const division = currency ? currency.Division : null;
                    MoneyModule.RecalcBaseValue.call(this, "BpmCurrencyRate", "BpmAnnualProfit", "BpmPrimaryAnnualProfit", division);
                    },
                
                /** 
                * Обработчик изменения виртуальной колонки валюты. 
                */
                onVirtualCurrencyChange: function() {
                    const currency = this.get("Currency");
                    this.set("BpmCurrency", currency);
                    }
                },
            /**
            * Конфигурация визуального отображения элементов интерфейса. 
            */
            diff: /**SCHEMA_DIFF*/[
                /* Метаданные для добавления на страницу мультивалютного поля. */
                {
                    /* Добавление элемента на страницу. */
                    "operation": "insert",
                    /* Наименование родительского контейнера. */
                    "parentName": "CategoriesControlGroupContainer",
                    /* Элемент добавляется в коллекцию элементов родительского элемента. */
                    "propertyName": "items",
                    /* Наименование элемента модели представления. */
                    "name": "BpmAnnualProfit",
                    /* Свойства, передаваемые в конструктор элемента. */
                    "values": {
                        /* Привязка значения элемента управления к колонке модели представления. */
                        "bindTo": "BpmAnnualProfit",
                        /* Настройка расположения поля. */
                        "layout": { 
                            /* Номер столбца. */
                            "column": 13,
                            /* Номер колонки. */
                            "row": 1,
                            /* Диапазон занимаемых столбцов. */
                            "colSpan": 11
                            },
                        /* Наименование колонки, которая содержит сумму в базовой валюте. */
                        "primaryAmount": "BpmPrimaryAnnualProfit",
                        /* Наименование колонки, которая содержит валюту суммы. */
                        "currency": "BpmCurrency",
                        /* Наименование колонки, которая содержит курс валюты. */
                        "rate": "BpmCurrencyRate",
                        /* Свойство, которое определяет доступность для редактирования поля суммы в базовой валюте. */
                        "primaryAmountEnabled": false,
                        /* Генератор представления элемента управления. */
                        "generator": "MultiCurrencyEditViewGenerator.generate"
                        }
                    }
                ]/**SCHEMA_DIFF*/
            };
        });
```



После выполнения всех пунктов разработки рекомендуется очистить кэш браузера и обновить страницу. 

## Результат реализации функциональности

В результате на страницу было добавлено поле «Годовая прибыль». Первоначально валюта для поля выставляется в зависимости от заполнения системной настройки «Базовая валюта» (PrimaryCurrency). 

Рисунок 1 — Пример отображения списка выбора валют 

![Рисунок 1 — Пример отображения списка выбора валют](../../media/upload/ccdm4pnp3r6b06dj8yvr1189vrmqemru.png)
При выборе валюты в выпадающем списке произойдет автоматическая конвертация значения. 

Рисунок 2 — Пример конвертации значения в другую валюту 

![Рисунок 2 — Пример конвертации значения в другую валюту](../../media/upload/ksxk5ojj2bohcvx4h3k6f871fdwf348z.png)
## Ресурсы

[Пакет с реализацией примера](https://educloud.omnichannel.ru/s/KeSDDfJngHOC4cN/download)  
  


## Связанные темы

- [Поле](./pole.md)
- [Свойство attributes](../skhemy/svoystvo-attributes.md)
- [Клиентская схема](../skhemy/klientskaya-skhema.md)
