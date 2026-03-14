---
title: "Добавление редактируемого реестра в деталь"
description: "Включение редактируемого реестра в существующую деталь через замещающую схему (IsEditable, merge DataGrid, ConfigurationGrid)."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Деталь"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/detal/dobavit-redaktiruemyy-reestr-v-detal/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Деталь***

[↑ К оглавлению](../../INDEX.md)

# Добавление редактируемого реестра в деталь

> **Назначение:** добавление редактируемого реестра в уже существующую деталь позволяет вводить и изменять данные прямо в списке без обязательной страницы добавления.

_**Пример.** Добавить в существующую деталь «Карьера» на странице редактирования раздела «Сотрудник» редактируемый реестр и пользовательскую колонку «Длительность работы (мес.)».

## Реализовать замещающую схему объекта детали

  1. В разделе «Управление конфигурацией» выберите или создайте пользовательский **пакет** для ведения разработки. См. [Создать пользовательский пакет](../rabota-s-paketami/sozdat-polzovatelskiy-paket.md).
  2. Добавьте элемент «Замещающий объект» при помощи кнопки «+ Добавить» с панели инструментов раздела конфигурация.


Рисунок 1 — Добавить «Замещающий объект» 

![Рисунок 1 — Добавить «Замещающий объект»](../../media/upload/ubjciw3gefjl05kr58mv3b6wg2rsmt7d.png)

  3. Заполните поле «Родительский объект» в группе свойств «Наследование», выбрав объект **ContactCareer**. Поля «Код» и «Заголовок» заполнятся автоматически.


Рисунок 2 — Заполнить поле «Родительский объект» 

![Рисунок 2 — Заполнить поле «Родительский объект»](../../media/upload/5psx7iirzmpbz5y7n8ekj2a1lgt1h269.png)  


  4. Добавьте новую колонку в объект:
     * В меню узла «Колонки» в редакторе объектов нажмите на кнопку ![](../../media/upload/1lp96j5kk06cklqua1di2tunozgeski9.png) для добавления новой колонки;
     * Выберите тип новой колонки — «Число» → «Целое».


Рисунок 3 — Создать новую колонку типа «Целое» 

![Рисунок 3 — Создать новую колонку типа «Целое»](../../media/upload/j9e52yytpqrdc0af5nkzz9240v8a53ch.png)

     * Заполните поля в свойствах новой колонки:
       * «Код» — «UsrWorkDurationMonth»;
       * «Заголовок» — «Длительность работы (мес.)».


Рисунок 4 — Заполнение свойств колонки 

![Рисунок 4 — Заполнение свойств колонки](../../media/upload/otnn81w2tdcck5y8rbpwc2xy6cp7jc39.png)

  5. Сохраните изменения, внесенные в схему кнопкой «Опубликовать».


## Реализовать замещающую схему представления детали

  1. Расширите функциональность детали при помощи реализации замещающей модели представления для детали «Карьера контакта».


Рисунок 5 — Добавить «Замещающую модель представления» 

![Рисунок 5 — Добавить «Замещающую модель представления»](../../media/upload/m6t2d9hwyf5is033ybsy2mdu16qzppgg.png)

  2. В свойствах создаваемой схемы заполните поле «Родительский объект» — «ContactCareerDetailV2». Поля «Заголовок» и «Код» будут заполнены автоматически.


Рисунок 6 — Свойства «Замещающей модели представления» 

![Рисунок 6 — Свойства «Замещающей модели представления»](../../media/upload/mtwszvzzrz6243ica3s15auax9r2q5nl.png)

  3. Для включения функциональности редактируемого реестра в детали реализуйте следующий код в схеме замещающей модели представления **ContactCareerDetailV2** :


ContactCareerDetailV2.js
      
```javascript
define("ContactCareerDetailV2", ["ConfigurationGrid", "ConfigurationGridGenerator", "ConfigurationGridUtilities"],
    function() {
        return {
            entitySchemaName: "ContactCareer",
            attributes: {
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
            mixins:{
                ConfigurationGridUtilities: "BPMSoft.ConfigurationGridUtilities"
                },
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
                        "activeRowActions": [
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
                        "multiSelect": { "bindTo": "MultiSelect"}
                        }
                    }
                ]/**SCHEMA_DIFF*/
            };
        });
```

    
    

  4. Примените внесенные изменения кнопкой «Сохранить».
  5. Сделайте видимыми новую колонку измененной детали на странице редактирования «Сотрудника» при помощи инструкции из статьи: [Настройка отображения детали на странице](../detali/sozdanie-i-nastroyka-detaley.md).


## Результат выполнения примера

В результате выполнения примера деталь «Карьера» на странице записи раздела «Сотрудники» деталь «Карьера» стала иметь редактируемый реестр, а также в нее была добавлена новая колонка «Длительность работы (мес.)». 

Рисунок 7 — Результат выполнения примера 

![](../../media/other/Добавить редактируемый реестр в деталь.gif)  


## Связанные темы

- [Деталь](detal.md)
- [Реализация детали с выбором из справочника](./realizovat-detal-s-vyborom-iz-spravochnika.md)
- [Реализация детали с редактируемым реестром](./realizovat-detal-s-redaktiruemym-reestrom.md)
- [Реализация детали со страницей добавления](./realizovat-detal-so-stranitsey-dobavleniya.md)
- [Скрытие пунктов меню детали с реестром](./skryt-punkty-menyu-detali-s-reestrom.md)
- [Реализация детали типа «Файлы и ссылки»](./realizovat-detal-tipa-fayly-i-ssylki.md)
