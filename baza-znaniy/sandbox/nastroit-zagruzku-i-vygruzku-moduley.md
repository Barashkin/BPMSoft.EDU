---
title: "Настройка загрузки и выгрузки модулей"
description: "Создание загружаемого (BpmLoadableModule) и загружающего (BpmLoadingModule) модулей с кнопками loadModule/unloadModule."
keywords: [loadModule, unloadModule, BaseModule, render, destroy]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Sandbox"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/sandbox/nastroit-zagruzku-i-vygruzku-moduley/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Sandbox***

[↑ К оглавлению](../../INDEX.md)

# Настройка загрузки и выгрузки модулей

> **Назначение:** создание двух модулей — загружаемого (с кнопкой и сообщением) и загружающего (с кнопками загрузки и выгрузки и контейнерами); классы наследуют BPMSoft.BaseModule и возвращают конструктор.

Для ознакомления с функциональностью загрузки и выгрузки модулей создадим два модуля: загружаемый и загружающий. В загружающий модуль добавим два контейнера и две кнопки, отвечающие за загрузку и выгрузку загружаемого модуля. В загружающем модуле разместим кнопку, при нажатии которой выводится сообщение. 

Для создания класса модуля чаще всего используются один из двух классов: BPMSoft.BaseModule и BPMSoft.BaseSchemaModule. Классы должны возвращать функцию-конструктор, так как в данном случае при загрузке модуля извне можно передать в конструктор параметры. 

## Создание загружаемого модуля

  1. Откройте раздел «Конфигурация».  

  2. Выберите или создайте пакет, в который будет добавлена схема.  

  3. Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Модуль».  


Рисунок 1 — Схема «Модуль» 

![Рисунок 1 — Схема «Модуль»](../../media/upload/x6o47uf64f2vv6aa0i50xcrrrc7y1xqs.bmp)  



  4. Заполните свойства схемы:
     * «Код» — «BpmLoadableModule»;
     * «Заголовок» — «Загружаемый модуль».


Рисунок 2 — Свойства схемы «Модуль» 

![Рисунок 2 — Свойства схемы «Модуль»](../../media/upload/5ifgdplta2gxqkmxrjbnissv0r1m27we.bmp)  



  5. Добавьте локализуемую строку:


Рисунок 3 — Локализуемая строка для заголовка кнопки 

![Рисунок 3 — Локализуемая строка для заголовка кнопки](../../media/upload/anwjo8cbe3pk1ymingryyqcnhmrm12vy.bmp)  



  6. Вставьте исходный код схемы:


      
      1. /* Загружаемый модуль. */
```javascript
define("BpmLoadableModule", ["BpmLoadableModuleResources"], function(resources) {
        Ext.define("BPMSoft.configuration.BpmLoadableModule", {
                /* Псевдоним класса. */
                alternateClassName: "BPMSoft.BpmLoadableModule",
                /* Родительский класс */
                extend: "BPMSoft.BaseModule",
                /* Обязательное свойство. */
                Ext: null,
                /* Обязательное свойство. */
                BPMSoft: null,
                /* Обязательное свойство. */
                sandbox: null,
                /* Представление. */
                view: null,
                /* Модель представления. */
                viewModel: null,
                
                /* При загрузке модуля клиентское ядро автоматически вызывает этот метод первым.
                Как правильно в методе происходит подписка на сообщение, инициализация значений. */
                init: function(){
                    /* Вызов метода init родительского класса. */
                    this.callParent(arguments);
                    /* Вызов метода инициализации модели представления. */
                    this.initViewModel();
                    },
                
                /* Инициализация модели представления. */
                initViewModel: function(){
                    /* Создание модели представления */
                    this.viewModel = Ext.create("BPMSoft.BaseViewModel", {
                            /* Параметры модели представления. */
                            values:{
                                /* Заголовок кнопки. */
                                buttonCaption: resources.localizableStrings.ButtonCaption
                                },
                            /* Методы модели представления. */
                            methods: {
                                /* Обработчик нажатия на кнопку. */
                                onBtnClick: function(){
                                    alert("Сообщение из модуля BpmLoadableModule ");
                                    }
                                }
                            });
                    },
                
                /* Реализует логику визуализации представления.
                При загрузке модуля клиентское ядро автоматически вызывает метод.
                Метод обязателен для визуальных модулей. */
                render: function(renderTo){
                    /* Создание кнопки */
                    this.view = Ext.create("BPMSoft.Button", {
                            /* Контейнер, в который добавляется кнопка. */
                            renderTo: renderTo,
                            /* HTML-атрибут id*/
                            id: "loadBtn-id",
                            /* Класс кнопки. */
                            className: "BPMSoft.Button",
                            /* Заголовок. */
                            caption: { bindTo: "buttonCaption"},
                            /* Метод-обработчик нажатия на кнопку. */
                            click: { bindTo: "onBtnClick" },
                            /* Стиль кнопки. */
                            style: this.BPMSoft.controls.ButtonEnums.style.ORANGE
                            });
                    /* Связывает представление с моделью представления. */
                    this.view.bind(this.viewModel);
                    /* Возвращает представление. */
                    return this.view;
                    },
                
                /* Метод отвечает за удаление представления модуля, удаление модели представления,
                отписку от подписанных сообщений, удаление класса модуля. */
                destroy: function(){
                    /* Удаление представления. */
                    this.view.destroy();
                    /* Удаление модели представления. */
                    this.viewModel.destroy();
                    },
                });
        
        /* Возвращает объект модуля */
        return BPMSoft.BpmLoadableModule;
        });
```

    
    

  7. Сохраните схему.


Созданный визуальный модуль можно посмотреть в системе. Для этого сформируйте следующую адресную строку: 

[Адрес приложения в сети]/0/Nui/ViewModule.aspx#[Название модуля]   


Рисунок 4 — Модуль BpmLoadableModule 

![Рисунок 4 — Модуль BpmLoadableModule](../../media/upload/1vo3ed7082dbcnney7tn9vxkxo24snzu.bmp)  



## Создание загружающего модуля

  1. Откройте раздел «Конфигурация».
  2. Воспользуйтесь пакетом, который был использован в создание загружаемого модуля.
  3. Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Модуль».  


Рисунок 5 — Схема «Модуль» 

![Рисунок 5 — Схема «Модуль»](../../media/upload/x6o47uf64f2vv6aa0i50xcrrrc7y1xqs.bmp)  



  4. Заполните свойства схемы:
     * «Код» — «BpmLoadingModule»;
     * «Заголовок» — «Загружающий модуль».


Рисунок 6 — Свойства схемы «Модуль» 

![Рисунок 6 — Свойства схемы «Модуль»](../../media/upload/9aa4fvt8639amtjv33uocb3jqk83xwho.bmp)  



  5. Добавьте локализуемые строки:


Рисунок 7 — Локализуемая строка для заголовка кнопки 

![Рисунок 7 — Локализуемая строка для заголовка кнопки](../../media/upload/3mz8n49rxayjktzj1x9r5he19k6eh6g7.bmp)  



Рисунок 8 — Локализуемая строка для заголовка кнопки 

![Рисунок 8 — Локализуемая строка для заголовка кнопки](../../media/upload/igqt8jcrvjcmlj3w2jqmfm9oo9qw6ww2.bmp)  



  6. Вставьте исходный код схемы.


      
      1. /*Загружающий модуль*/ 
```javascript
define("BpmLoadingModule", ["BpmLoadingModuleResources"], function(resources) {
        Ext.define("BPMSoft.configuration.BpmLoadingModule", {
                /* Псевдоним класса. */
                alternateClassName: "BPMSoft.BpmLoadingModule",
                /* Родительский класс */ 
                extend: "BPMSoft.BaseModule",
                /* Обязательное свойство. */
                Ext: null,
                /* Обязательное свойство. */
                sandbox: null,
                /* Обязательное свойство. */
                BPMSoft: null,
                /* Представление. */
                view: null,
                /* Модель представления. */
                viewModel: null,
                
                /* При загрузке модуля клиентское ядро автоматически вызывает этот метод первым. 
                Как правильно в методе происходит подписка на сообщение, инициализация значений. */
                init:function(){   
                    /* Вызов метода init родительского класса. */ 
                    this.callParent(arguments);
                    this.initViewModel();
                    },
                
                /*  Инициализация модели представления. */
                initViewModel: function(){
                    /* Сохраняем контекст выполнения. */
                    let self = this;
                    /* Создание модели представления */
                    this.viewModel = Ext.create("BPMSoft.BaseViewModel",{
                            /* Параметры модели представления. */
                            values:{
                                /* Заголовок кнопки. */
                                loadBtnCaption: resources.localizableStrings.LoadButtonCaption,
                                /* Заголовок кнопки. */
                                unloadBtnCaption: resources.localizableStrings.UnloadButtonCaption
                                },
                            /* Методы модели представления. */
                            methods: {
                                /* Обработчик нажатия на кнопку. */
                                onLoadBtnClick: function(){
                                    self.loadModule();
                                    },
                                /* Обработчик нажатия на кнопку. */
                                onUnloadBtnClick: function(){
                                    self.unloadModule();    
                                    },
                                }
                            });
                    },
                
                /* Реализует логику визуализации представления.
                При загружке модуля клиентское ядро автоматически вызывает метод.
                Метод обязателен для визуальных модулей. */
                render: function(renderTo){     
                    /* Массив элементов. */
                    let viewItems = [];
                    /* Создание кнопки "Загрузить модуль"*/
                    let loadButton = Ext.create("BPMSoft.Button", {
                            /* HTML-атрибут id*/
                            id: "loadButton-id",
                            /* Класс кнопки. */
                            className: "BPMSoft.Button",
                            /* Заголовок. */
                            caption: { bindTo: "loadBtnCaption" },
                            /* Метод-обработчик нажатия на кнопку. */
                            click: { bindTo: "onLoadBtnClick"}
                            });
                    /* Добавляем элемент в массив. */
                    viewItems.push(loadButton);
                    /**/
                    let unloadButton = Ext.create("BPMSoft.Button",{
                            /* HTML-атрибут id*/
                            id: "unloadButton-id",
                            /* Класс кнопки. */
                            className:"BPMSoft.Button",
                            /* Заголовок. */
                            caption: { bindTo: "unloadBtnCaption" },
                            /* Метод-обработчик нажатия на кнопку. */
                            click: { bindTo: "onUnloadBtnClick" }
                            });
                    /* Добавляем элемент в массив. */
                    viewItems.push(unloadButton);
                    /* Создание контенера. */
                    let childContainer = Ext.create("BPMSoft.Container", {
                            /* HTML-атрибут id*/
                            id: "child-container",
                            /* Класс контейнера. */
                            className: "BPMSoft.Container"
                            });
                    /* Добавляем элемент в массив. */
                    viewItems.push(childContainer);
                    /* Создание контейнера. */
                    this.view = Ext.create("BPMSoft.Container", {
                            /* Контейнер, в который добавляется кнопка. */
                            renderTo: renderTo,
                            /* HTML-атрибут id*/
                            id: "main-container",
                            /* Класс кнопки. */
                            className: "BPMSoft.Container",
                            /* Элементы контейнера. */
                            items: viewItems
                            });
                    /**/
                    this.view.bind(this.viewModel);
                    /**/
                    return this.view;
                    },
                
                /* Метод отвечает за удаление представления модуля, удаление модели представления, 
                отписку от подписанных сообщений, удаление класса модуля. */
                destroy: function(){
                    /* Удаление представления. */
                    this.view.destroy();
                    /* Удаление модели представления. */
                    this.viewModel.destroy();
                    },
                
                /* Загрузка модуля. */
                loadModule:function(){
                    /* Название схемы. */
                    let schemaName = "BpmLoadingModule";
                    /* Идентификатор модуля. */
                    let moduleId = this.sandbox.id + schemaName;
                    /* Загрузка модуля.*/
                    this.sandbox.loadModule("BpmLoadableModule", {
                            /* Контейнер, в который будет добавлен модуль. */
                            renderTo: "child-container",
                            /* Флаг выгрузки текущего модуля. */
                            keepAlive: true,
                            /* Идентификатор модуля. */
                            id: moduleId
                            });
                    },
                
                /* Выгрузка модуля. */
                unloadModule: function(){
                    /* название схемы. */
                    let schemaName = "BpmLoadingModule";
                    /* Идентификатор модуля. */
                    let moduleId = this.sandbox.id + schemaName;
                    /* Выгрузка модуля.*/
                    this.sandbox.unloadModule(moduleId, "main-container");
                    /* Вызов метода destroy. */
                    this.destroy();
                    }
                
                });
        /* Возвращает объект модуля */
        return BPMSoft.BpmLoadingModule;
        });
```

    
    

  7. Сохраните схему.


При загрузке модуля существует возможность передавать аргументы в конструктор класса загружаемого модуля. Для этого в параметр **config** метода sandbox.loadModule() в свойство **instanceConfig** передайте объект с необходимыми аргументами. Для передачи дополнительных параметров в загружаемый модуль добавьте в конфигурационный объект **config** свойство **parameters**. При этом такое свойство должно быть определено в классе загружаемого модуля. 

Данное свойство определено в классе BPMSoft.BaseModule. 

## Демонстрация работы загрузки и выгрузки модулей

Откройте загружающий модуль, используя следующую адресную строку: 

[Адрес приложения в сети]/0/Nui/ViewModule.aspx#BpmLoadingModule

Рисунок 9 — Модуль BpmLoadingModule 

![Рисунок 9 — Модуль BpmLoadingModule](../../media/upload/l6hejkwkc0smbraeavkgqm2lyr2mzndw.bmp)  



При нажатии на кнопку «Загрузить модуль» будет загружен модуль BpmLoadableModule. На странице появится новая кнопка: 

Рисунок 10 — Модуль BpmLoadingModule после загрузки модуля BpmLoadableModule 

![Рисунок 10 — Модуль BpmLoadingModule после загрузки модуля BpmLoadableModule](../../media/upload/bt4yd86kxszpwms6v5luj8mqf9uavcqn.png)  



При нажатии на эту кнопку будет вызван метод-обработчик, выводящий сообщение: 

Рисунок 11 — Вызван метод-обработчик нажатия кнопки из модуля BpmLoadableModule 

![Рисунок 11 — Вызван метод-обработчик нажатия кнопки из модуля BpmLoadableModule](../../media/upload/3nht51c7t95i8jrtj1vzw7oi2uc9047t.png)  



При нажатии на кнопку «Выгрузить модуль» произойдет выгрузка модуля BpmLoadableModule, а после будет вызван метод **destroy()** модуля BpmLoadingModule. Со схемы будут удалены все элементы: 

Рисунок 12 — Модуль BpmLoadingModule после выгрузки модуля 

![Рисунок 12 — Модуль BpmLoadingModule после выгрузки модуля](../../media/upload/tz4lkc72e8wxpqq5pijwoag75972ytce.png)  



Для того чтобы со схемы не удалялись элементы загружающего модуля, в схеме BpmLoadingModule в методе **unloadModule** закомментируйте строку вызова метода **destroy()**. 

## Связанные темы

- [Sandbox](./sandbox.md)
- [Реализация обмена сообщениями между модулями](./realizovat-obmen-soobshcheniyami-mezhdu-modulyami.md)
- [Объект Sandbox](./obekt-sandbox.md)
