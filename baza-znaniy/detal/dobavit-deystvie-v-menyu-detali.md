---
title: "Добавление действия в меню детали"
description: "Добавление пункта в меню детали через переопределение addDetailWizardMenuItems в замещающей схеме."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Деталь"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/detal/dobavit-deystvie-v-menyu-detali/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Деталь***

[↑ К оглавлению](../../INDEX.md)

# Добавление действия в меню детали

> **Назначение:** новое действие в меню детали добавляется переопределением метода addDetailWizardMenuItems и getButtonMenuItem в замещающей схеме детали.

_**Пример.** Добавить новое действие в меню существующей детали «Карьера» на странице редактирования раздела «Сотрудник».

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

  4. Добавьте локализуемую строку «CustomAction» для подписи кнопки.
  5. Для добавления нового действие реализуйте следующий код в схеме замещающей модели представления **ContactCareerDetailV2** :


ContactCareerDetailV2.js 
      
```javascript
define("ContactCareerDetailV2", [], function() {
        return {
            entitySchemaName: "ContactCareer",
            methods: {
                // Метод для добавления пунктов меню
                addDetailWizardMenuItems: function(toolsButtonMenu) {
                    // Вызов родительского метода для сохранения базового поведения
                    // arguments содержит все переданные аргументы
                    this.callParent(arguments);
                    
                    // Добавление нового пункта меню в toolsButtonMenu
                    toolsButtonMenu.add("CustomActionItem", this.getButtonMenuItem({
                                // Заголовок пункта меню
                                // Берётся из ресурсов (локализованная строка)
                                Caption: {"bindTo": "Resources.Strings.CustomAction"},
                                
                                // Обработчик клика по пункту меню
                                // Связывается с методом executeAction данного компонента
                                Click: {"bindTo": "executeAction"}
                                }));
                    },
                
                // Метод-обработчик клика по пункту меню "CustomActionItem"
                executeAction: function() {
                    // Показывает диалоговое окно с информационным сообщением
                    this.showInformationDialog("Действие выполнено");
                    }
                },
            diff: /**SCHEMA_DIFF*/[]/**SCHEMA_DIFF*/
            };
        });
```

    
    

  6. Примените внесенные изменения кнопкой «Сохранить».


## Результат выполнения примера

В результате выполнения примера в меню детали «Карьера» появится новое действие: 

Рисунок 3 – Результат выполнения примера 

_![Рисунок 3 – Результат выполнения примера](../../media/upload/xk70fikbflzskss8jioswzsp7djbcd8a.png)  


_

## Связанные темы

- [Деталь](detal.md)
- [Реализация детали с выбором из справочника](./realizovat-detal-s-vyborom-iz-spravochnika.md)
- [Реализация детали со страницей добавления](./realizovat-detal-so-stranitsey-dobavleniya.md)
- [Добавление редактируемого реестра в деталь](./dobavit-redaktiruemyy-reestr-v-detal.md)
- [Скрытие пунктов меню детали с реестром](./skryt-punkty-menyu-detali-s-reestrom.md)
- [Реализация детали типа «Файлы и ссылки»](./realizovat-detal-tipa-fayly-i-ssylki.md)
