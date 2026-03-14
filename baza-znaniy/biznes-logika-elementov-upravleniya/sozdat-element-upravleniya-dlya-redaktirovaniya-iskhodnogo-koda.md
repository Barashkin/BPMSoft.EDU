---
title: "Создание элемента управления для редактирования исходного кода"
description: "Подключение SourceCodeEditMixin и RightIcon, реализация loadSourceCodeValue/saveSourceCodeValue, открытие редактора по клику на иконку."
keywords: [SourceCodeEditMixin, RightIcon, loadSourceCodeValue, saveSourceCodeValue, openSourceCodeEditModalBox]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Бизнес-логика элементов управления"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/biznes-logika-elementov-upravleniya/sozdat-element-upravleniya-dlya-redaktirovaniya-iskhodnogo-koda/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Бизнес-логика элементов управления***

[↑ К оглавлению](../../INDEX.md)

# Создание элемента управления для редактирования исходного кода

> **Назначение:** реализовать элемент управления с редактированием строкового значения в виде кода с помощью миксина SourceCodeEditMixin и отображением иконки (RightIcon) для открытия модального редактора.

При создании и дополнении функциональности компонентов может потребоваться редактирование строкового значения с применением frontend-кода. Для этого используется класс-миксин **SourceCodeEditMixin**. См. [Клиентская схема](../skhemy/klientskaya-skhema.md) о миксинах и [Класс SourceCodeEditMixin](./klass-sourcecodeeditmixin.md) о свойствах и методах миксина.

В примере используется вспомогательный миксин **RightIcon** для вывода интерактивной иконки в интерфейс элемента управления. 

## 1\. Создать элемент управления

Создать схему модуля. См. [Создать элемент управления](./sozdat-element-upravleniya.md). В текущем примере класс компонента называется **UsrSomeControl** и наследуется от класса **BPMSoft.BaseEdit**. 

## 2\. Подключить миксины

В схеме модуля, где находится класс компонента, добавьте свойство **mixins** и подключите туда два класса-миксина: 

  * Основной **SourceCodeEditMixin** для реализации методов редактора кода;
  * Вспомогательный **RightIcon** для реализации отображения и работы иконки в правой части элемента управления.


Фрагмент кода класса элемента управления с заполненным свойством **mixins** : 
      
      1. // Подключение миксинов.
        2. mixins:
```javascript
{
    // Миксин для использования редактора исходного кода.
    SourceCodeEditMixin: "BPMSoft.SourceCodeEditMixin",
    // Миксин для показа интерактивной иконки в правой стороне элемента управления.
    rightIcon: "BPMSoft.RightIcon"
    },
```

    
    

## 3\. Реализовать абстрактные методы миксина SourceCodeEditMixin

В **SourceCodeEditMixin** имеются два абстрактных метода, которые нуждаются в реализации конкретной функциональности при задействовании миксина в клиентском коде: 

  1. С помощью функции **loadSourceCodeValue()** миксин получает строковое значение и должен возвратить строку для редактирования.
  2. С помощью функции **saveSourceCodeValue()** миксин после окончания редактирования должен сохранить результат в элемент управления.


Реализуйте логику для этих методов. 
      
      1. /** Реализация абстрактного метода миксина SourceCodeEditMixin для получения строкового значения.*/
        2. loadSourceCodeValue: function() {
        3. 	// Метод getValue() реализован в базовом классе BPMSoft.BaseEdit.
```javascript
return this.getValue();
},
/** Реализация абстрактного метода миксина SourceCodeEditMixin для установки результирующей строки.*/
saveSourceCodeValue: function(value) {
    // Метод setValue() реализован в базовом классе BPMSoft.BaseEdit.
    this.setValue(value);
    },
```

    
    

## 4\. Реализовать функциональность для открытия редактора исходного кода

В классе элемента управления объявите функцию, предназначенную для открытия модального окна с редактором кода, например **onSourceButtonClick()**. В теле функции вызовите метод **openSourceCodeEditModalBox()**. Данный метод принадлежит миксину **SourceCodeEditMixin** и инициирует открытие модального окна с редактором кода. 

Для того чтобы созданный метод отрабатывал в интерфейсе, задайте значения двум свойствам миксина **BPMSoft.RightIcon** : **enableRightIcon** и **rightIconClasses**. После этого переопределите метод **initDomEvents()** , добавив туда подписку на событие нажатия на иконку. В качестве второго аргумента функции **this.on** используйте название созданного метода вызова редактора **onSourceButtonClick()**. 
      
      1. // Отображать правую иконку.
        2. enableRightIcon: true,
        3. // Классы для правой иконки.
        4. rightIconClasses: ["lookup-edit-right-icon"],
        5. /** Реализация подписки на событие нажатия на правую иконку.*/
        6. initDomEvents: function() {
```javascript
this.callParent(arguments);
// Подписка на событие нажатия на правую иконку.
// При наступлении события выполнить метод
// открытия окна редактора исходного кода.
this.on("rightIconClick", this.onSourceButtonClick, this);
},
/** Реализация вызова метода открытия окна редактора исходного кода.*/
onSourceButtonClick: function () {
    this.mixins.SourceCodeEditMixin.openSourceCodeEditModalBox.call(this);
    },
```

    
    

## 5\. Вызвать метод удаления для миксина SourceCodeEditMixin

После того, как приложению BPMSoft перестает быть нужным экземпляр класса (в нашем случае — класса компонента), экземпляр удаляется из памяти. Целесообразно освободить и ресурсы приложения, занимаемые миксином **SourceCodeEditMixin**. 

В рамках класса компонента используйте вызов функции миксина **destroySourceCodeEdit()**. Для этого подойдет метод **onDestroy(),** принадлежащий базовому классу **BPMSoft.BaseEdit**. После указания функции удаления миксина в данном методе не забудьте вызвать базовую реализацию **onDestroy()** с помощью функции **this.callParent(arguments)**. 
      
      1. /** Реализация вызова очистки ресурсов миксина. Метод onDestroy() реализован в базовом классе BPMSoft.BaseEdit.*/
        2. onDestroy: function () {
```javascript
this.mixins.SourceCodeEditMixin.destroySourceCodeEdit.apply(this, arguments);
this.callParent(arguments);
}
```

    
    

## 6\. Разместить элемент управления в интерфейсе

Для демонстрации работы созданного элемента управления добавьте получившийся компонент на клиентскую схему, например, **ContactPageV2**. Для этого выполните следующие шаги: 

  1. Создать замещающую модель представления. См. [Создание элемента управления](./sozdat-element-upravleniya.md). Далее работайте с кодом схемы.
  2. В массиве **attributes** добавьте новый атрибут — текстовую колонку, значение которой будет связано с размещаемым элементом управления (**HTMLTextAttribute**). Задайте атрибуту значение по умолчанию. Укажите в качестве типа атрибута виртуальную колонку.
  3. В массиве **diff** клиентской схемы поместите компонент для подписи к полю в нужный родительский контейнер.
  4. В массиве **diff** клиентской схемы поместите в нужный родительский контейнер созданный элемент управления. Заполните свойство привязки к атрибуту **HTMLTextAttribute**. Заполняя массив **values** , обратите внимание на корректность следующих свойств: 
     * тип элемента — компонент (**ViewItemType.COMPONENT**);
     * название класса — созданный класс компонента (**UsrSomeControl**);
     * значение — привязка к недавно созданному атрибуту (**HTMLTextAttribute**);
     * параметры расположения компонента — на ваше усмотрение.


_**_Примечание._** В данном примере привязка компонента осуществляется к виртуальной колонке. В качестве привязки в элементе управления может использоваться реальная колонка объекта._

Сохраните схему с клиентским кодом и переходите к проверке результата. 

## 7\. Проверить результат выполнения примера

Очистите кэш браузера и перейдите на страницу, куда был размещен элемент управления, в нашем случае — на страницу контакта. Появилось поле указанное на рисунке ниже. 

Рисунок 1 — Элемент управления на странице записи контакта 

![Рисунок 1 — Элемент управления на странице записи контакта](../../media/upload/em4z36z9ire1tq49ckvhf0okcrp6f980.png)

При нажатии на иконку ![Иконка Лупа](../../media/upload/3reyct73bsdjb70hq0gqys0ixd07nouf.svg) в правой части поля откроется редактор кода. 

Рисунок 2 — Открытие редактора кода при нажатии на иконку элемента управления 

![Рисунок 2 — Открытие редактора кода при нажатии на иконку элемента управления](../../media/upload/96bzdknb78waueixl8xane2hpbmpylxw.PNG)

Если отредактировать текстовое содержимое в окне редактора кода и нажать на кнопку «Сохранить», все изменения отобразятся в элементе управления. 

## Полный исходный код класса элемента управления с подключенным миксином

UsrSomeContol
      
      1. /** Добавление модуля миксина в зависимости.*/
```javascript
define("UsrSomeControl", ["SourceCodeEditMixin",],
    function () {
        Ext.define("BPMSoft.controls.UsrSomeControl", {
                extend: "BPMSoft.BaseEdit",
                alternateClassName: "BPMSoft.UsrSomeControl",
                // Подключение миксинов.
                mixins: {
                    // Миксин для использования редактора исходного кода.
                    SourceCodeEditMixin: "BPMSoft.SourceCodeEditMixin",
                    // Миксин для показа интерактивной иконки в правой стороне элемента управления.
                    rightIcon: "BPMSoft.RightIcon"
                    },
                /** Реализация абстрактного метода миксина SourceCodeEditMixin для получения строкового значения.*/
                loadSourceCodeValue: function() {
                    // Метод getValue() реализован в базовом классе BPMSoft.BaseEdit.
                    return this.getValue();
                    },
                /** Реализация абстрактного метода миксина SourceCodeEditMixin для установки результирующей строки.*/
                saveSourceCodeValue: function(value) {
                    // Метод setValue() реализован в базовом классе BPMSoft.BaseEdit.
                    this.setValue(value);
                    },
                // Отображать правую иконку.
                enableRightIcon: true,
                // Классы для правой иконки.
                rightIconClasses: ["lookup-edit-right-icon"],
                /** Реализация подписки на событие нажатия на правую иконку.*/
                initDomEvents: function() {
                    this.callParent(arguments);
                    // Подписка на событие нажатия на правую иконку.
                    // При наступлении события выполнить метод
                    // открытия окна редактора исходного кода.
                    this.on("rightIconClick", this.onSourceButtonClick, this);
                    },
                /** Реализация вызова метода открытия окна редактора исходного кода.*/
                onSourceButtonClick: function() {
                    this.mixins.SourceCodeEditMixin.openSourceCodeEditModalBox.call(this);
                    },
                /** Реализация вызова очистки ресурсов миксина. Метод onDestroy() реализован */ в базовом классе BPMSoft.BaseEdit.
                onDestroy: function() {
                    this.mixins.SourceCodeEditMixin.destroySourceCodeEdit.apply(this, arguments);
                    this.callParent(arguments);
                    }
                });
        });
```

    
    

## Полный исходный код замещающей модели представления страницы контакта

ContactPageV2
      
      1. /** Объявление модуля. Обязательно следует указать как зависимость модуль, в котором объявлен класс элемента управления. */
```javascript
define("ContactPageV2", ["UsrLimitedIntegerEdit", "UsrSomeControl"],
    function() {
        return {
            entitySchemaName: "Contact",
            modules: /**SCHEMA_MODULES*/{ }/**SCHEMA_MODULES*/,
            details: /**SCHEMA_DETAILS*/{ }/**SCHEMA_DETAILS*/,
            businessRules: /**SCHEMA_BUSINESS_RULES*/{ }/**SCHEMA_BUSINESS_RULES*/,
            dataModels: /**SCHEMA_DATA_MODELS*/{ }/**SCHEMA_DATA_MODELS*/,
            attributes: {
                // Атрибут, связываемый со значением в элементе управления.
                "HTMLTextAttribute": {
                    // Тип данных атрибута — текст.
                    "dataValueType": this.BPMSoft.DataValueType.TEXT,
                    // Тип атрибута — виртуальная колонка.
                    "type": this.BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN,
                    // Значение по умолчанию.
                    "value": "<html>\n<header>\n</header>\n<body>\n</body>\n</html>"
                    }
                },
            diff: /**SCHEMA_DIFF*/
            [
                {
                    // Операция добавления подписи к компоненту на страницу.
                    "operation": "insert",
                    // Мета-имя родительского контейнера, в который добавляется надпись.
                    "parentName": "ContactGeneralInfoBlock",
                    // Надпись добавляется в коллекцию компонентов
                    // родительского элемента.
                    "propertyName": "items",
                    "name": "HTMLTextLabel",
                    "values": {
                        // Тип элемента — надпись.
                        "contentType": BPMSoft.ContentType.LABEL,
                        // Локализуемая строка с названием для поля элемента управления.
                        "caption": { "bindTo": "Resources.Strings.HTMLTextFieldCaption"},
                        // Свойства расположения надписи в контейнере.
                        "layout": {
                            "colSpan": 3,
                            "rowSpan": 1,
                            "column": 0,
                            "row": 3
                            }
                        }
                    },
                {
                    // Операция добавления компонента на страницу.
                    "operation": "insert",
                    // Мета-имя родительского контейнера, в который добавляется поле.
                    "parentName": "ContactGeneralInfoBlock",
                    // Поле добавляется в коллекцию компонентов
                    // родительского элемента.
                    "propertyName": "items",
                    // Имя колонки схемы, к которой привязан компонент.
                    "name": "HTMLTextAttribute",
                    "values": {
                        // Тип элемента — компонент.
                        "itemType": BPMSoft.ViewItemType.COMPONENT,
                        // Название класса.
                        "className": "BPMSoft.UsrSomeControl",
                        // Свойство value компонента связано с атрибутом HTMLTextAttribute.
                        "value": { "bindTo": "HTMLTextAttribute" },
                        // Свойства расположения компонента в контейнере.
                        "layout": {
                            "colSpan": 4,
                            "rowSpan": 1,
                            "column": 3,
                            "row": 3
                            },
                        },
                    }
                ]/**SCHEMA_DIFF*/
            };
        });
```

    
    

## Связанные темы

- [Класс SourceCodeEditMixin](./klass-sourcecodeeditmixin.md)
- [Создание элемента управления](./sozdat-element-upravleniya.md)
- [Клиентская схема](../skhemy/klientskaya-skhema.md)
