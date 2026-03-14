---
title: "Реализация детали с редактируемым реестром"
description: "Создание детали с редактируемым реестром через мастер деталей или IDE (BaseGridDetailV2, ConfigurationGrid, IsEditable)."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Деталь"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/detal/realizovat-detal-s-redaktiruemym-reestrom/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Деталь***

[↑ К оглавлению](../../INDEX.md)

# Реализация детали с редактируемым реестром

> **Назначение:** деталь с редактируемым реестром позволяет добавлять и изменять данные прямо в списке записей (без обязательной страницы добавления).

Для создания детали с редактируемым реестром с помощью **мастера деталей** необходимо выполнить следующие шаги: 

  1. Создайте новую деталь в мастере деталей. Следуйте инструкции из статьи: [Настройка детали](../detali/sozdanie-i-nastroyka-detaley.md).
  2. Сделайте реестр редактируемым. Для этого установите отметку «Сделать реестр редактируемым» (Make the list editable). Если отметка не будет установлена, то будет создана деталь со страницей добавления, где можно добавлять новые записи на отдельной странице.   
При необходимости укажите, что нужно использовать многострочный текст. Для этого установите отметку «Многострочный текст» (Multi-line text). Это позволит отображать данные в несколько строк для колонок типа «Строка» (String).
  3. Добавьте новую деталь на нужную страницу записи. Следуйте инструкции из статьи: [Создание детали по существующему объекту](../detali/sozdanie-i-nastroyka-detaley.md).


Для создания детали с редактируемым реестром с помощью **системы IDE** , выполните следующие шаги: 

_**_Примечание._** Демонстрация инструкции приведена на примере создания демонстрационной детали — «UsrEditableListDetail», основанной на объекте — «UsrEditableList», размещенной на странице активности (Activity). В колонке описания «UsrDescription» используется многострочный текст._

  1. Создайте новую деталь в системе IDE.
     * Создайте схему объекта детали — «UsrEditableList», из которого будут браться колонки для отображения в детали:
       * Обязательно выберите «BaseEntity» как родительский объект для вашей детали, чтобы наследовать его свойства и методы;
       * Добавьте необходимые колонки для хранения информации в детали, а также обязательно справочную колонку с источником данных, выбранным в зависимости от того, с каким объектом будет связана ваша деталь. Для данного примера добавлены следующие колонки:
         * «UsrName» — «Название», тип — строка;
         * «UsrDescription» — «Описание», тип — строка;
         * «UsrActivity» — «Активность», тип — справочник.
     * Создайте схему модели представления детали с редактируемым реестром — «UsrEditableListDetail»:
       * Обязательно выберите «BaseGridDetailV2» как родительский объект для детали, чтобы наследовать его функциональность и стиль;
       * Задайте название детали в локализуемой строке «Заголовок» (Caption) — «Деталь с редактируемым реестром»;
       * Добавьте в зависимости следующие схемы модулей: «СonfigurationGrid», «ConfigurationGridGenerator», «ConfigurationGridUtilitiesV2»;
       * В свойство «mixins» — миксин «ConfigurationGridUtilitiesV2»;
       * В свойство «attributes» — атрибут «IsEditable», со значением «value» равным «true».
     * Для реализации многострочного текста (опционально) добавьте в свойство «attributes» колонку «UsrDescription» со свойством «contentType» равным «BPMSoft. ContentType.LONG_TEXT».


UsrEditableListDetail.js
      
      1. // Определение схемы для детали с редактируемым реестром и установка ее зависимостей от других модулей.
```javascript
define("UsrEditableListDetail", ["ConfigurationGrid", "ConfigurationGridGenerator",
        "ConfigurationGridUtilities"], function() {
        return {
            // Название схемы объекта детали.
            entitySchemaName: "UsrEditableList",
            // Перечень атрибутов схемы.
            attributes: {
                // Колонка описания.
                "UsrDescription": {
                    // Тип отображения - длинный текст.
                    "contentType": BPMSoft.ContentType.LONG_TEXT
                    },
                // Признак возможности редактирования.
                "IsEditable": {
                    // Тип данных — логический.
                    dataValueType: BPMSoft.DataValueType.BOOLEAN,
                    // Тип атрибута — виртуальная колонка модели представления.
                    type: BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN,
                    // Устанавливаемое значение.
                    value: true
                    }
                },
            // Используемые миксины.
            mixins: {
                ConfigurationGridUtilities: "BPMSoft.ConfigurationGridUtilities"
                },
            // Массив модификаций модели представления.
            diff: /**SCHEMA_DIFF*/
            [
                {
                    // Тип операции — слияние.
                    "operation": "merge",
                    // Название элемента схемы, над которым производится действие.
                    "name": "DataGrid",
                    // Объект, свойства которого будут объединены со свойствами элемента схемы.
                    "values": {
                        // Имя класса.
                        "className": "BPMSoft.ConfigurationGrid",
                        // Генератор представления должен генерировать только часть представления.
                        "generator": "ConfigurationGridGenerator.generatePartial",
                        // Привязка события получения конфигурации элементов редактирования активной строки к методу-обработчику.
                        "generateControlsConfig": { "bindTo": "generateActiveRowControlsConfig"},
                        // Привязка события смены активной записи к методу-обработчику.
                        "changeRow": { "bindTo": "changeRow"},
                        // Привязка события отмены выбора записи к методу-обработчику.
                        "unSelectRow": { "bindTo": "unSelectRow"},
                        // Привязка события клика на реестре к методу-обработчику.
                        "onGridClick": { "bindTo": "onGridClick"},
                        // Действия, производимые с активной записью.
                        "activeRowActions": 
                        [
                            // Настройка действия Сохранить.
                            {
                                // Имя класса элемента управления, с которым связано действие.
                                "className": "BPMSoft.Button",
                                // Стиль отображения — прозрачная кнопка.
                                "style": this.BPMSoft.controls.ButtonEnums.style.TRANSPARENT,
                                // Тег.
                                "tag": "save",
                                // Значение маркера.
                                "markerValue": "save",
                                // Привязка к изображению кнопки.
                                "imageConfig": { "bindTo": "Resources.Images.SaveIcon"}
                                },
                            // Настройка действия Отменить.
                            {
                                "className": "BPMSoft.Button",
                                "style": this.BPMSoft.controls.ButtonEnums.style.TRANSPARENT,
                                "tag": "cancel",
                                "markerValue": "cancel",
                                "imageConfig": { "bindTo": "Resources.Images.CancelIcon"}
                                },
                            // Настройка действия Удалить.
                            {
                                "className": "BPMSoft.Button",
                                "style": this.BPMSoft.controls.ButtonEnums.style.TRANSPARENT,
                                "tag": "remove",
                                "markerValue": "remove",
                                "imageConfig": { "bindTo": "Resources.Images.RemoveIcon"}
                                }
                            ],
                        // Привязка к методу, который инициализирует подписку на события нажатия кнопок в активной строке.
                        "initActiveRowKeyMap": { "bindTo": "initActiveRowKeyMap"},
                        // Привязка события выполнения действия активной записи к методу-обработчику.
                        "activeRowAction": { "bindTo": "onActiveRowAction"},
                        // Признак возможности выбора нескольких записей.
                        "multiSelect": { "bindTo": "MultiSelect"},
                        }
                    }
                ]/**SCHEMA_DIFF*/
            };
        });
```

    
    

  2. Для использования написанного модуля в качестве детали необходимо зарегистрировать его в базе данных. Регистрация сделает деталь видимой в мастере разделов и мастере деталей. См. [Реализовать деталь](detal.md).
  3. Для отображения детали на странице редактирования активности необходимо выполнить следующие шаги:
     * Создать замещающую схему представления страницы редактирования, указав в качестве родительского модуля страницу, которую необходимо заместить — «ActivityPageV2»;
     * Добавить упоминание созданной детали в свойство «details» схемы представления страницы;
     * Добавить конфигурационный объект модели представления детали в массив модификаций «diff».


Далее приведен пример кода из замещающей схемы представления активности «Activity» с добавленной на страницу редактирования деталью «UsrEditableListDetail». 

Замещающая схема представления активности
      
```javascript
define("ActivityPageV2", [], function() {
        return {
            entitySchemaName: "Activity",
            details: /**SCHEMA_DETAILS*/
            {
                // Добавление детали с редактируемым реестром.
                "UsrEditableListDetail": {
                    // Название клиентской схемы детали.
                    "schemaName": "UsrEditableListDetail",
                    // Фильтрация записей детали текущей активности.
                    "filter": {
                        // Колонка объекта детали.
                        "detailColumn": "UsrActivity",
                        // Колонка идентификатора активности.
                        "masterColumn": "Id"
                        }
                    }
                } /**SCHEMA_DETAILS*/ ,
            diff: /**SCHEMA_DIFF*/
            [
                {
                    // Добавление нового элемента.
                    "operation": "insert",
                    // Название элемента.
                    "name": "UsrEditableListDetail",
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
                    }
                ] /**SCHEMA_DIFF*/
            };
        });
```

    
    

Рисунок 1 – Деталь с редактируемым реестром 

![Рисунок 1 – Деталь с редактируемым реестром](../../media/upload/wtic700i33l6lfg3nk19kdae9rbzywf4.png)  


## Связанные темы

- [Деталь](detal.md)
- [Реализация детали с выбором из справочника](./realizovat-detal-s-vyborom-iz-spravochnika.md)
- [Реализация детали со страницей добавления](./realizovat-detal-so-stranitsey-dobavleniya.md)
- [Добавление редактируемого реестра в деталь](./dobavit-redaktiruemyy-reestr-v-detal.md)
- [Скрытие пунктов меню детали с реестром](./skryt-punkty-menyu-detali-s-reestrom.md)
- [Реализация детали типа «Файлы и ссылки»](./realizovat-detal-tipa-fayly-i-ssylki.md)
