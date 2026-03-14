---
title: "Реализация обмена сообщениями между модулями"
description: "Замещение ContactPageV2 и ContactAddressDetailV2: кнопки отправки broadcast и PTP сообщений, подписка и обработчики."
keywords: [sandbox, сообщения, publish, subscribe, BROADCAST, PTP, ContactPageV2, ContactAddressDetailV2]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Sandbox"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/sandbox/realizovat-obmen-soobshcheniyami-mezhdu-modulyami/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Sandbox***

[↑ К оглавлению](../../INDEX.md)

# Реализация обмена сообщениями между модулями

> **Назначение:** пошаговая реализация обмена сообщениями: замещение схемы детали с кнопками отправки широковещательного и адресного сообщений и замещение страницы контакта с подпиской и обработчиками.

Для демонстрации обмена сообщениями между модулями заместим две схемы: страницу контакта **ContactPageV2** и схему детали **ContactAddressDetailV2**. На деталь добавим две дополнительные кнопки действий, отвечающие за отправку широковещательного и адресного сообщений. На странице контакта подпишемся на получение сообщений. 

## Замещение схемы детали

  1. Откройте раздел «Конфигурация».
  2. Выберите или создайте пакет, в который будет добавлена схема.
  3. Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Замещающая модель представления».  


Рисунок 1 — Создание замещающей модели представления 

![Рисунок 1 — Создание замещающей модели представления](../../media/upload/bqxme5uwp4e0acuo9lhchojm9b8bc82r.bmp)

  4. В свойстве «Родительский объект» схемы укажите **ContactAddressDetailV2**.


Рисунок 2 — Свойства замещающей модели представления 

![Рисунок 2 — Свойства замещающей модели представления](../../media/upload/ro6vl4g0tvlgr4q4mdt1zdg8e822dt84.bmp)

  5. Добавьте сообщения на схему. Для этого в блоке **messages** добавьте конфигурационные объекты сообщений:


      
      1. ...
        2. /* Сообщения. */
        3. messages: {
        4. 	/* Широковещательное сообщение. */
        5. 	"BpmBroadcastMessage": {
        6. 		/* Режим работы. */
        7. 		mode: BPMSoft.MessageMode.BROADCAST,
        8. 		/* Направление сообщения. */
        9. 		direction: BPMSoft.MessageDirectionType.PUBLISH
```javascript
},
/* Адресное сообщение. */
"BpmPTPMessage": {
    /* Режим работы. */
    mode: BPMSoft.MessageMode.PTP,
    /* Направление сообщения. */
    direction: BPMSoft.MessageDirectionType.PUBLISH
    }
},
```

    
    

  6. В методе **init** зарегистрируйте сообщений, используя метод **sandbox.registerMessages()** :  


_**_Примечание._** Для схем моделей представления регистрировать сообщение с помощью метода **sandbox.registerMessages()** не требуется. Метод вызывается автоматически, достаточно создать конфигурационный объект сообщений в блоке messages. Для пользовательских модулей регистрация сообщений через метод **sandbox.registerMessages()** обязательна._
      
      1. ...
        2. /* Вызывается автоматически. */
        3. init: function () {
        4. 	 /* Вызов родительского метода init. */
```javascript
this.callParent(arguments);

/* Регистрация сообщений.
В данном случае вызывать метод необязательно, поскольку он вызывается автоматически для схем моделей представлений. */
// this.sandbox.registerMessages(this.messages);
},
...
```

    
    

  7. Добавьте следующие локализуемые строки:


Рисунок 3 — Локализуемая строка заголовка кнопки «Отправить адресное сообщение»  


![Рисунок 3 — Локализуемая строка заголовка кнопки «Отравить адресное сообщение»](../../media/upload/4gzyzp5gn1g7rsnw7b1cj2f1acnfvrjr.bmp)  


Рисунок 4 — Локализуемая строка заголовка кнопки «Отправить широковещательное сообщение» 

![Рисунок 4 — Локализуемая строка заголовка кнопки «Отправить широковещательное сообщение»](../../media/upload/havlaa9g3xrw57bmxtfmlxv7pqxpvb40.bmp)  


Рисунок 5 — Локализуемая строка для аргумента адресного сообщения 

![Рисунок 5 — Локализуемая строка для аргумента адресного сообщения](../../media/upload/85dr3x5ckycdshsjzos3ejz3p20bygve.bmp)  


Рисунок 6 — Локализуемая строка для аргумента широковещательного сообщения 

![Рисунок 6 — Локализуемая строка для аргумента широковещательного сообщения](../../media/upload/u80ck1bv9mvvv7gov1i6p9dgv95ac5yp.bmp)  


  8. В блок **diff** добавьте дополнительные кнопки действий:


      
      1. /* Массив элементов. */
        2. diff: [
        3. 	/* Добавляем дополнительные кнопки на деталь. */
```javascript
{
    /* Операция merge.
    Значения родительских, замещаемых и замещающих схем сливаются вместе.
    Значение параметра values последнего наследника имеют высокий приоритет. */
    "operation": "merge",
    /* Название контейнера. */
    "name": "DataGrid",
    /* Значения. */
    "values": {
        /* Привязка кнопок к методу. */
        "activeRowAction": { "bindTo": "onActiveRowAction" },
        /* Элементы списка действий. */
        "activeRowActions": [
            {
                /* Имя класса элемента. */
                "className": "BPMSoft.Button",
                /* Маркер. */
                "markerValue": "myButtonAction",
                /* Тег. */
                "tag": "broadcastMessage",
                /* Заголовок кнопки. */
                "caption": resources.localizableStrings.SendBroadcastMessageButtonCaption
                },
            {
                /* Имя класса элемента. */
                "className": "BPMSoft.Button",
                /* Маркер. */
                "markerValue": "myButtonAction",
                /* Тег. */
                "tag": "ptpMessage",
                /* Заголовок кнопки. */
                "caption": resources.localizableStrings.SendPtpMessageButtonCaption
                }
            ]
        }
    }
],
```

    
    

  9. Реализуйте метод-обработчик кнопок действий:


      
      1. ...
        2. /* Обработчки нажатия на кнопки. */
        3. onActiveRowAction: function (buttonTag) {
```javascript
switch (buttonTag) {
    case "broadcastMessage":
    this.publishBroadcastMessage();
    break;
    case "ptpMessage":
    this.publishPTPMessage();
    break;
    }
},
...
```

    
    

  10. Реализуйте методы-обработчики публикации сообщений:


      
      1. ...
        2. /* Публикация широковещательного сообщения. */
        3. publishBroadcastMessage: function () {
        4. 	/* Конфигурационный объект. */
```javascript
let arg = {
    message: resources.localizableStrings.BroadcastMessageArg
    };
/* Публикация сообщения. */
this.sandbox.publish("BpmBroadcastMessage", arg, ["Message1"]);
/* Результат отправки. */
this.console.log("Результат отправки широковещательного сообщения\n" + arg.result);
},

/* Публикация адресного сообщения. */
publishPTPMessage: function () {
    /* Конфигурационный объект. */
    let arg = {
        message: resources.localizableStrings.PTPMessageArg
        };
    /* Публикация сообщения. */
    let result = this.sandbox.publish("BpmPTPMessage", arg, ["Message1"]);
    /* Результат отправки. */
    this.console.log("Результат отправки адресного сообщения\n" + result);
    }
...
```

    
    

  11. Сохраните схему.


Полный код схемы представлен ниже: 
      
```javascript
define("ContactAddressDetailV2", ["ContactAddressDetailV2Resources"], function (resources) {
        return {
            /* Название объекта детали. */
            entitySchemaName: "ContactAddress",
            /* Массив элементов. */
            diff: [
                /* Добавляем дополнительные кнопки на деталь. */
                {
                    /* Операция merge.
                    Значения родительских, замещаемых и замещающих схем сливаются вместе.
                    Значение параметра values последнего наследника имеют высокий приоритет. */
                    "operation": "merge",
                    /* Название контейнера. */
                    "name": "DataGrid",
                    /* Значения. */
                    "values": {
                        /* Привязка кнопок к методу. */
                        "activeRowAction": { "bindTo": "onActiveRowAction" },
                        /* Элементы списка действий. */
                        "activeRowActions": [
                            {
                                /* Имя класса элемента. */
                                "className": "BPMSoft.Button",
                                /* Маркер. */
                                "markerValue": "myButtonAction",
                                /* Тег. */
                                "tag": "broadcastMessage",
                                /* Заголовок кнопки. */
                                "caption": resources.localizableStrings.SendBroadcastMessageButtonCaption
                                },
                            {
                                /* Имя класса элемента. */
                                "className": "BPMSoft.Button",
                                /* Маркер. */
                                "markerValue": "myButtonAction",
                                /* Тег. */
                                "tag": "ptpMessage",
                                /* Заголовок кнопки. */
                                "caption": resources.localizableStrings.SendPtpMessageButtonCaption
                                }
                            ]
                        }
                    }
                ],
            /* Сообщения. */
            messages: {
                /* Широковещательное сообщение. */
                "BpmBroadcastMessage": {
                    /* Режим работы. */
                    mode: BPMSoft.MessageMode.BROADCAST,
                    /* Направление сообщения. */
                    direction: BPMSoft.MessageDirectionType.PUBLISH
                    },
                /* Адресное сообщение. */
                "BpmPTPMessage": {
                    /* Режим работы. */
                    mode: BPMSoft.MessageMode.PTP,
                    /* Направление сообщения. */
                    direction: BPMSoft.MessageDirectionType.PUBLISH
                    }
                },
            /* Блок методов детали. */
            methods: {
                /* Вызывается автоматически. */
                init: function () {
                    /* Вызов родительского метода init. */
                    this.callParent(arguments);
                    /* Регистрация сообщений.
                    В данном случае вызывать метод необязательно, поскольку он вызывается автоматически для схем моделей представлений. */
                    // this.sandbox.registerMessages(this.messages);
                    },
                
                /* Обработчки нажатия на кнопки. */
                onActiveRowAction: function (buttonTag) {
                    switch (buttonTag) {
                        case "broadcastMessage":
                        this.publishBroadcastMessage();
                        break;
                        case "ptpMessage":
                        this.publishPTPMessage();
                        break;
                        }
                    },
                
                /* Публикация широковещательного сообщения. */
                publishBroadcastMessage: function () {
                    /* Конфигурационный объект. */
                    let arg = {
                        message: resources.localizableStrings.BroadcastMessageArg
                        };
                    /* Публикация сообщения. */
                    this.sandbox.publish("BpmBroadcastMessage", arg, ["Message1"]);
                    /* Результат отправки. */
                    this.console.log("Результат отправки широковещательного сообщения\n" + arg.result);
                    },
                
                /* Публикация адресного сообщения. */
                publishPTPMessage: function () {
                    /* Конфигурационный объект. */
                    let arg = {
                        message: resources.localizableStrings.PTPMessageArg
                        };
                    /* Публикация сообщения. */
                    let result = this.sandbox.publish("BpmPTPMessage", arg, ["Message1"]);
                    /* Результат отправки. */
                    this.console.log("Результат отправки адресного сообщения\n" + result);
                    }
                }
            };
        });
```

    
    

Результат замещения схемы можно посмотреть на странице контакта. 

Рисунок 7 — Результат замещения схемы детали  


![Рисунок 7 — Результат замещения схемы детали.png](../../media/upload/guhei4t1y155q3zuz3y7i38gwrmn59jt.png)

## Замещение схемы контакта

  1. Откройте раздел «Конфигурация».
  2. Воспользуйтесь пакетом, который был использован в замещение схемы детали.
  3. Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Замещающая модель преставления».


Рисунок 8 — Создание замещающий модели представления 

![Рисунок 8 — Создание замещающий модели представления](../../media/upload/bqxme5uwp4e0acuo9lhchojm9b8bc82r.bmp)  


  4. В свойстве «Родительский объект» схемы укажите **ContactPageV2**.


Рисунок 9 — Свойства замещающей модели представления 

![Рисунок 9 — Свойства замещающей модели представления](../../media/upload/bi6lhb5eabibtpnf3tfro56e9esyq4jc.bmp)  


  5. В блок **messages** добавьте конфигурационные объекты сообщений:


      
      1. …
        2. /* Блок сообщений. */
        3. messages: {
        4. 	/* Широковещательное сообщение. */
        5. 	"BpmBroadcastMessage": {
        6. 		/* Режим работы. */
        7. 		mode: BPMSoft.MessageMode.BROADCAST,
        8. 		/* Направление сообщения. */
        9. 		direction: BPMSoft.MessageDirectionType.SUBSCRIBE
```javascript
},
/* Адресное сообщение. */
"BpmPTPMessage": {
    /* Режим работы. */
    mode: BPMSoft.MessageMode.PTP,
    /* Направление сообщения. */
    direction: BPMSoft.MessageDirectionType.SUBSCRIBE
    }
},
…
```

    
    

  6. Переопределите базовый метод **subscribeSandboxEvents** :


      
      1. …
        2. /* Вызывается автоматически. В данном случае можно не переопределять. */
        3. init: function(){
        4. 	/* Вызов родительского метода init. */
```javascript
this.callParent(arguments);
},

/* Подписка на сообщение. Базовый метод схемы BasePageV2.
Вызывается автоматически.
*/
subscribeSandboxEvents: function(){
    /* Вызов родительского метода subscribeSandboxEvents. */
    this.callParent(arguments);
    /* Подписка на широковещательное сообщение. */
    this.sandbox.subscribe("BpmBroadcastMessage", this.processBroadcastMessage, this, ["Message1"]);
    /* Подписка на адресное сообщение. */
    this.sandbox.subscribe("BpmPTPMessage", this.processPTPMessage, this, ["Message1"]);
    },
…
```

    
    

  7. Реализуйте методы-обработчики получения сообщения:


      
      1. …
        2. /* Метод-обработчик получения широковещательного сообщения. */
        3. processBroadcastMessage: function(args){
```javascript
let info = "Получено широковещательное сообщение.";
info += "\nСообщение: " + args.message;

/* Показываем сообщение. */
this.BPMSoft.showInformation(info);

/* Показываем сообщение. */
args.result = "Широковещательное сообщение обработано";
},

/* Метод-обработчик получения адресного сообщения. */
processPTPMessage: function(args){
    let info = "Получено адресное сообщение.";
    info += "\nСообщение: " + args.message;
    
    /* Показываем сообщение. */
    this.BPMSoft.showInformation(info);
    
    /* Показываем сообщение. */
    return "Адресное сообщение обработано";
    }
…
```

    
    

  8. Сохраните схему.


Полный код схемы представлен ниже: 
      
```javascript
define("ContactPageV2", [], function(){
        return {
            /* Название объекта страницы. */
            entitySchemaName: "Contact",
            /* Блок сообщений. */
            messages: {
                /* Широковещательное сообщение. */
                "BpmBroadcastMessage": {
                    /* Режим работы. */
                    mode: BPMSoft.MessageMode.BROADCAST,
                    /* Направление сообщения. */
                    direction: BPMSoft.MessageDirectionType.SUBSCRIBE
                    },
                /* Адресное сообщение. */
                "BpmPTPMessage": {
                    /* Режим работы. */
                    mode: BPMSoft.MessageMode.PTP,
                    /* Направление сообщения. */
                    direction: BPMSoft.MessageDirectionType.SUBSCRIBE
                    }
                },
            /* Блок методов схемы. */
            methods:{
                /* Вызывается автоматически. */
                init: function(){
                    /* Вызов родительского метода init. */
                    this.callParent(arguments);
                    /* Вызов метода подписки на сообщения. */
                    this.subscribeToMessage();
                    },
                
                /* Подписка на сообщения. */
                subscribeToMessage: function(){
                    /* Подписка на широковещательное сообщение. */
                    this.sandbox.subscribe("BpmBroadcastMessage", this.processBroadcastMessage, this, ["Message1"]);
                    /* Подписка на адресное сообщение. */
                    this.sandbox.subscribe("BpmPTPMessage", this.processPTPMessage, this, ["Message1"]);
                    },
                
                /* Метод-обработчик получения широковещательного сообщения. */
                processBroadcastMessage: function(args){
                    let info = "Получено широковещательное сообщение.";
                    info += "\nСообщение: " + args.message;
                    /* Показываем сообщение. */
                    this.BPMSoft.showInformation(info);
                    /* Показываем сообщение. */
                    args.result = "Широковещательное сообщение обработано";
                    },
                
                /* Метод-обработчик получения адресного сообщения. */
                processPTPMessage: function(args){
                    let info = "Получено адресное сообщение.";
                    info += "\nСообщение: " + args.message;
                    /* Показываем сообщение. */
                    this.BPMSoft.showInformation(info);
                    /* Показываем сообщение. */
                    return "Адресное сообщение обработано";
                    }
                }
            };
        });
```

    
    

## Демонстрация обмена сообщениями

В результате нажатия на добавленные кнопки действий, на странице контакта будет появляться всплывающее окно, информирующее о получении сообщения. 

Рисунок 10 — Всплывающее окно, информирующее о получении адресного сообщения 

![Рисунок 10 — Всплывающее окно, информирующее о получении адресного сообщения](../../media/upload/wfcxnbb5ulljlbl4vn42o2vt08nfxlyf.bmp)

Рисунок 11 — Всплывающее окно, информирующее о получение широковещательного сообщения 

![Рисунок 11 — Всплывающее окно, информирующее о получение широковещательного сообщения](../../media/upload/c7p73ss0jziqgskgmohcreoprjgbkmjz.bmp)

В консоли разработчика можно увидеть сообщение об успешной обработке. 

Рисунок 12 — Консоль разработчика на странице контакта 

![Рисунок 12 — Консоль разработчика на странице контакта](../../media/upload/hx7bjikv994zr2l073yh9h16a8rczyfk.bmp)  


Рисунок 13 — Страница контакта 

![Рисунок 13 — Страница контакта.png](../../media/upload/ud7gmjbpfcs2yj309633fp2mq62tc09g.png)

## Ресурсы

[Пакет с реализованным примером](https://educloud.omnichannel.ru/s/gtpb4Ezb1Ocwhah/download)

## Связанные темы

- [Sandbox](./sandbox.md)
- [Пример использования двунаправленных сообщений](./primer-ispolzovaniya-dvunapravlennykh-soobshcheniy.md)
- [Объект Sandbox](./obekt-sandbox.md)
- [Пример асинхронного обмена сообщениями](./primer-asinkhronnogo-obmena-soobshcheniyami.md)
