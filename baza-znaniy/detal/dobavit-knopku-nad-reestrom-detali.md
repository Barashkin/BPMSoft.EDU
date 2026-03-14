---
title: "Добавление кнопки над реестром детали"
description: "Добавление кнопки в панель инструментов детали (tools) через diff в замещающей схеме."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Деталь"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/detal/dobavit-knopku-nad-reestrom-detali/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Деталь***

[↑ К оглавлению](../../INDEX.md)

# Добавление кнопки над реестром детали

> **Назначение:** кнопка над реестром детали добавляется в контейнер «tools» замещающей схемы детали и может использовать ActiveRow/SelectedRows.

_**Пример.** Добавить в существующую деталь «Карьера» на странице редактирования раздела «Сотрудник» кнопку над реестром.

## Реализовать замещающую схему представления детали

  1. В разделе «Управление конфигурацией» выберите или создайте пользовательский пакет для ведения разработки. См. [Создать пользовательский пакет](../rabota-s-paketami/sozdat-polzovatelskiy-paket.md).
  2. Добавьте элемент «Замещающая модель представления» при помощи кнопки «+ Добавить» с панели инструментов раздела конфигурация.


Рисунок 1 — Добавить «Замещающая модель представления» 

_![Рисунок 1 — Добавить «Замещающая модель представления»](../../media/upload/apil0cdnu3yeugpvgeg3owrqqjasbils.png)  


_

  3. В свойствах создаваемой схемы заполните поле «Родительский объект» — «ContactCareerDetailV2». Поля «Заголовок» и «Код» будут заполнены автоматически.


Рисунок 2 — Заполнить поле «Родительский объект» 

_![Рисунок 2 — Заполнить поле «Родительский объект»](../../media/upload/k9yw30iqfomvpuebexlgedazkqrtl3s4.png)  


_

  4. Добавьте локализуемую строку «CustomButton» для подписи кнопки.
  5. Для добавления кнопки над реестром реализуйте следующий код в схеме замещающей модели представления **ContactCareerDetailV2** :


ContactCareerDetailV2.js 
      
```javascript
define("ContactCareerDetailV2", [], function() {
        return {
            entitySchemaName: "ContactCareer",
            details: /**SCHEMA_DETAILS*/{}/**SCHEMA_DETAILS*/,
            
            diff: /**SCHEMA_DIFF*/[
                // Добавляем кнопку в панель инструментов детали (в область "tools")
                {
                    "operation": "insert",
                    "name": "CustomButton",
                    "parentName": "Detail",        // контейнер, к которому прикрепляется кнопка
                    "propertyName": "tools",       // добавление происходит именно в блок инструментов
                    "values": {
                        "itemType": BPMSoft.ViewItemType.BUTTON,                  // тип элемента — кнопка
                        "caption": { "bindTo": "Resources.Strings.CustomButton" }, // локализованная подпись
                        "click": { "bindTo": "onCustomButtonClick" },              // обработчик нажатия
                        "style": BPMSoft.controls.ButtonEnums.style.DEFAULT        // визуальный стиль кнопки
                        }
                    }
                ]/**SCHEMA_DIFF*/,
            
            methods: {
                /**
                * Обработчик клика по кнопке.
                * Определяет какие строки выбраны или активны в реестре детали
                * и выводит соответствующее сообщение пользователю.
                */
                onCustomButtonClick: function() {
                    const activeRowId = this.get("ActiveRow");     // ID активной строки
                    const selectedRows = this.get("SelectedRows"); // массив выделенных строк
                    
                    // Проверяем выбрано ли несколько строк
                    if (selectedRows && selectedRows.length > 0) {
                        const message = "Выбраны записи с Id:\n" + selectedRows.join("\n");
                        this.showInformationDialog(message);
                        
                        // Если строки не выделены, но есть активная строка
                        } else {
                        if (activeRowId) {
                            this.showInformationDialog("Нажата запись с Id: " + activeRowId);
                            
                            // Ничего не выбрано
                            } else {
                            this.showInformationDialog("Запись не выбрана.");
                            }
                        }
                    }
                }
            };
        });
```

    
    

  6. Примените внесенные изменения кнопкой «Сохранить».


## Результат выполнения примера

В результате выполнения примера над реестром детали «Карьера» кнопка: 

Рисунок 3 – Результат выполнения примера 

_![Рисунок 3 – Результат выполнения примера](../../media/other/Рисунок 3 – Результат выполнения примера.gif)  


_

## Связанные темы

- [Деталь](detal.md)
- [Реализация детали с выбором из справочника](./realizovat-detal-s-vyborom-iz-spravochnika.md)
- [Реализация детали со страницей добавления](./realizovat-detal-so-stranitsey-dobavleniya.md)
- [Добавление редактируемого реестра в деталь](./dobavit-redaktiruemyy-reestr-v-detal.md)
- [Скрытие пунктов меню детали с реестром](./skryt-punkty-menyu-detali-s-reestrom.md)
- [Реализация детали типа «Файлы и ссылки»](./realizovat-detal-tipa-fayly-i-ssylki.md)
