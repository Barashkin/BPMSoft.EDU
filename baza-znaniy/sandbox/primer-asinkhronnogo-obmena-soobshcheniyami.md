---
title: "Пример асинхронного обмена сообщениями"
description: "Передача callback и scope при публикации сообщения; замещение ContactAddressDetailV2 и ContactPageV2."
keywords: [асинхронный, callback, scope, AsyncMessageResult, PTP]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Sandbox"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/sandbox/primer-asinkhronnogo-obmena-soobshcheniyami/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Sandbox***

[↑ К оглавлению](../../INDEX.md)

# Пример асинхронного обмена сообщениями

> **Назначение:** при публикации сообщения в конфигурационный объект передаются callback-функция и контекст выполнения; подписчик вызывает callback с результатом. Пример — деталь отправляет сообщение при инициализации, страница контакта подписывается и вызывает переданный callback.

Суть асинхронного обмена сообщениями заключается в том, что при публикации сообщения передается callback-функция и контекст выполнения. 

Для демонстрации асинхронного обмена сообщениями заместим страницу контактов **ContactPageV2** и схему детали «Адреса» **ContactAddressDetailV2**. 

При инициализации схема детали будет отправлять сообщение, передавая в конфигурационном объекте callback-функцию и контекст выполнения. 

## Замещение схемы детали

  1. Откройте раздел «Конфигурация».
  2. Выберите или создайте пакет, в который будет добавлена схема.
  3. Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Замещающая модель представления».


Рисунок 1 — Создание замещающей модели представления 

![Рисунок 1 — Создание замещающей модели представления](../../media/upload/bqxme5uwp4e0acuo9lhchojm9b8bc82r.bmp)


  4. В свойстве «Родительский объект» схемы укажите **ContactAddressDetailV2**.


Рисунок 2 — Свойства замещающей модели представления 

![Рисунок 2 — Свойства замещающей модели представления](../../media/upload/g7s713ogflodgyrgvf3bumwxijdv3svs.bmp)


  5. Добавьте сообщение на схему. Для этого в блоке messages добавьте конфигурационный объект сообщения:


      
      1. …
        2. /* Сообщения. */
        3. messages: {
        4. 	/* Сообщения. */
        5. 	"AsyncMessageResult": {
        6. 		/* Режим работы. */
        7. 		mode: BPMSoft.MessageMode.PTP,
        8. 		/* Направление сообщения.*/
        9. 		direction: BPMSoft.MessageDirectionType.PUBLISH
```javascript
}
},
…
```

    
    

  6. Переопределите метод init:


      
      1. /* Вызывается автоматически. */
        2. init: function(){
        3. 	/* Вызов родительской функции init. */
```javascript
this.callParent(arguments);

/* Регистрация сообщения.
Для схем моделей представления регистрировать сообщение с помощью метода sandbox.registerMessages() не нужно.
Метод вызывается автоматически, достаточно создать конфигурационный объект сообщений в блоке messages.
Для пользовательских модулей регистрация сообщений через метод sandbox.registerMessages обязательна. /*

/* В данном случае вызывать метод необязательно. */
//this.sandbox.registerMessages(this.messages);

/* Публикуем сообщение в sandbox. */
this.sandbox.publish("AsyncMessageResult", {
        /* Call-back функция. */
        callback: function(message){
            this.BPMSoft.showInformation(message);
            },
        /* Контекст выполнения. */
        scope: this
        });
}
```

    
    

  7. Сохраните схему.


Полный код схемы детали представлен ниже: 
      
```javascript
define("ContactAddressDetailV2", [], function() {
        return {
            /* Имя объекта. */
            entitySchemaName: "ContactAddress",
            /* Сообщения. */
            messages: {
                /* Сообщения. */
                "AsyncMessageResult": {
                    /* Режим работы. */
                    mode: BPMSoft.MessageMode.PTP,
                    /* Направление сообщения.*/
                    direction: BPMSoft.MessageDirectionType.PUBLISH
                    }
                },
            /* Блок методов. */
            methods: {
                /* Вызывается автоматически. */
                init: function(){
                    /* Вызов родительской функции init. */
                    this.callParent(arguments);
                    
                    /* Регистрация сообщения.
                    Для схем моделей представления регистрировать сообщение с помощью метода sandbox.registerMessages() не нужно.
                    Метод вызывается автоматически, достаточно создать конфигурационный объект сообщений в блоке messages.
                    Для пользовательских модулей регистрация сообщений через метод sandbox.registerMessages обязательна. /*
                    
                    /* В данном случае вызывать метод необязательно. */
                    //this.sandbox.registerMessages(this.messages);
                    
                    /* Публикуем сообщение в sandbox. */
                    this.sandbox.publish("AsyncMessageResult", {
                            /* Call-back функция. */
                            callback: function(message){
                                this.BPMSoft.showInformation(message);
                                },
                            /* Контекст выполнения. */
                            scope: this
                            });
                    }
                }
            };
        });
```

    
    

## Замещение схемы контакта

  * Откройте раздел «Конфигурация»;
  * Перейдите в пакет, который был использован в замещение схемы детали;
  * Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Замещающая модель представления».


Рисунок 3 — Создание замещающей модели представления 

![Рисунок 3 — Создание замещающей модели представления](../../media/upload/bqxme5uwp4e0acuo9lhchojm9b8bc82r.bmp)


  4. В свойстве «Родительский объект» схемы укажите **ContactPageV2**.


Рисунок 4 — Свойства замещающей модели представления 

![Рисунок 4 — Свойства замещающей модели представления](../../media/upload/pta0ltzmw41s21laplcj3u8aetf6xodv.bmp)


  5. В блок messages добавьте конфигурационный объект сообщения.


      
      1. …
        2. /* Блок сообщений. */
        3. messages: {
        4.  
        5. 	 /* Название сообщения. */
        6. 	 "AsyncMessageResult": {
        7. 		 /* Режим сообщения. */
        8. 		 mode: BPMSoft.MessageMode.PTP,
        9. 		 
        10. 		 /* Направление сообщения. */
        11. 		 direction: BPMSoft.MessageDirectionType.SUBSCRIBE
```javascript
}
},
…
```

    
    

  6. Добавьте локализуемую строку:


Рисунок 5 — Локализуемая строка для сообщения 

![Рисунок 5 — Локализуемая строка для сообщения](../../media/upload/rmunvyatyi3g2xx0bg9hv16dl8mv8o96.bmp)


  7. Переопределите метод init:


      
      1. …
        2. /* Вызывается автоматически. */
        3. init: function(){
        4. 	/* Вызов родительского метода init. */
```javascript
this.callParent(arguments);

/* Регистрация сообщения.
Для схем моделей представления регистрировать сообщение с помощью метода sandbox.registerMessages() не требуется.
Метод вызывается автоматически, достаточно создать конфигурационный объект сообщений в блоке messages.
Для пользовательских модулей регистрация сообщений через метод sandbox.registerMessages обязательна. /*

/* В данном случае вызывать метод необязательно. */
//this.sandbox.registerMessages(this.messages);

/* Подписка на событие. */
this.sandbox.subscribe("AsyncMessageResult", function(config){
        /* Конфигурационный объект. */
        config = config || {};
        /* Callback-функция. */
        let callback = config.callback;
        /* Контекст выполнения. */
        let scope = config.scope || this;
        /* Передаваемое сообщение. */
        let message = this.get("Resources.Strings.CallbackMessage");
        
        if (callback){
            /* Вызов callback-функции. */
            callback.call(scope, message);
            }
        },
    this);
}
…
```

    
    

  8. Сохраните схему.


Полный код схемы контакта представлен ниже: 
      
```javascript
define("ContactPageV2", [], function(){
        return {
            /* Название объекта. */
            entitySchemaName: "Contact",
            /* Блок сообщений. */
            messages: {
                /* Название сообщения. */
                "AsyncMessageResult": {
                    /* Режим сообщения. */
                    mode: BPMSoft.MessageMode.PTP,
                    /* Направление сообщения. */
                    direction: BPMSoft.MessageDirectionType.SUBSCRIBE
                    }
                },
            /* Блок методов*/
            methods: {
                /* Вызывается автоматически. */
                init: function(){
                    /* Вызов родительского метода init. */
                    this.callParent(arguments);
                    
                    /* Регистрация сообщения.
                    Для схем моделей представления регистрировать сообщение с помощью метода sandbox.registerMessages() не нужно.
                    Метод вызывается автоматически, достаточно создать конфигурационный объект сообщений в блоке messages.
                    Для пользовательских модулей регистрация сообщений через метод sandbox.registerMessages обязательна. /*
                    
                    /* В данном случае вызывать метод необязательно. */
                    //this.sandbox.registerMessages(this.messages);
                    
                    /* Подписка на событие. */
                    this.sandbox.subscribe("AsyncMessageResult", function(config){
                            /* Конфигурационный объект. */
                            config = config || {};
                            /* Callback-функция. */
                            let callback = config.callback;
                            /* Контекст выполнения. */
                            let scope = config.scope || this;
                            /* Передаваемое сообщение. */
                            let message = this.get("Resources.Strings.CallbackMessage");
                            
                            if (callback){
                                /* Вызов callback-функции. */
                                callback.call(scope, message);
                                }
                            },
                        this);
                    }
                }
            }
        });
```

    
    

## Демонстрация работы примера 

При открытии страницы контакта вы увидите следующее сообщение: 

Рисунок 6 — Вывод callback-функции на странице контакта 

![Рисунок 6 — Вывод callback-функции на страницы контакта](../../media/upload/sae61jt7w8998w5jtno9stf3o1nsnozv.bmp)  



## Ресурсы

[Пакет с реализованным примером](https://educloud.omnichannel.ru/s/yXZvzxecWbYgV7x/download)

## Связанные темы

- [Sandbox](./sandbox.md)
- [Реализация обмена сообщениями между модулями](./realizovat-obmen-soobshcheniyami-mezhdu-modulyami.md)
- [Пример использования двунаправленных сообщений](./primer-ispolzovaniya-dvunapravlennykh-soobshcheniy.md)
