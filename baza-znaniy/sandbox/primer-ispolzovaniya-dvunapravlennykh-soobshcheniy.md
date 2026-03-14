---
title: "Пример использования двунаправленных сообщений"
description: "Подписка на EntityInitialized в ContactPageV2 и расчёт возраста по дате рождения."
keywords: [BIDIRECTIONAL, EntityInitialized, subscribe, ContactPageV2]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Sandbox"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/sandbox/primer-ispolzovaniya-dvunapravlennykh-soobshcheniy/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Sandbox***

[↑ К оглавлению](../../INDEX.md)

# Пример использования двунаправленных сообщений

> **Назначение:** двунаправленные сообщения позволяют одному модулю и публиковать, и подписываться на одно сообщение в рамках иерархии наследования; пример — подписка на EntityInitialized в ContactPageV2 для автозаполнения поля «Возраст» по дате рождения.

Двунаправленные сообщения используются в случаях, когда от модуля требуется публикация и подписка на одно и то же сообщение в разных схемах в рамках одной иерархии наследования. 

## Использование двунаправленных сообщений

Для примера рассмотрим сообщение **EntityInitialized**. Данное сообщение регистрируется в схеме **BaseEntityPage** , которая является базовой для всех схем модели представления страницы записи. 
      
```javascript
define("BaseEntityPage", [...], function(...) {
        return {
            messages: {
                ...
                "EntityInitialized": {
                    "mode": this.BPMSoft.MessageMode.BROADCAST,
                    "direction": this.BPMSoft.MessageDirectionType.BIDIRECTIONAL
                    },
                ...
                },
            ...
            };
        });
```

    
    

Данное сообщение публикуется после завершения инициализации записи в схеме **BasePageV2**. 
      
```javascript
define("BasePageV2", [...], function(...) {
        return {
            ...
            methods: {
                ...
                onEntityInitialized: function() {
                    ...
                    this.sandbox.publish("EntityInitialized", entityInfo, eventTags);
                    ...
                    },
                ...
                },
            ...
            };
        });
```

    
    

Схема **BasePageV2** является наследником схемы **BaseEntityPage**. Это означает, что в схеме **BasePageV2** будет доступна вся функциональность схемы-родителя **BaseEntityPage**. 

Теперь реализуем подписку на сообщение **EntityInitialized** в схеме раздела «Контакт». 

Шаги выполнения: 

  1. Перейти на вкладку «Дизайнер системы»![Дизайнер системы](../../media/upload/1haqb9j88c8h9vuvr1gucqx3pk02q0u5.png), затем «Управление конфигурацией» и открыть пакет, в котором необходимо вносить изменения.
  2. Добавить замещающую модель представления: «Добавить» -> «Замещающая модель представления».


Рисунок 1 — Создание замещающей модели представления 

![Рисунок 1 — Создание замещающей модели представления](../../media/upload/g18sp8unk0no51g4fzcjw5xn9oazwhg6.png)


  3. Откроется новое окно с формой создания модуля. В качестве родительского объекта выбрать **ContactPageV2**. Поля «Код» и «Заголовок» заполняются автоматически. 
     * «Код» — «ContactPageV2»;
     * «Заголовок» — «Схема отображения карточки контакта»;
     * «Родительский объект» — «Схема отображения карточки контакта (ContactPageV2)».


Рисунок 2 — Заполнение полей для создания замещающей модели представления 

![Рисунок 2 — Заполнение полей для создания замещающей модели представления](../../media/upload/ki5fbbg36triyw6psh1cxymeq6udnvew.png)


  4. Объявить класс модели в редакторе исходного кода, добавить подписку на сообщение и обработчик сообщения.


      
      1. /* Объявление класса замещающей модели прдеставления. */
```javascript
define("ContactPageV2", [], function() {
        return {
            methods: {
                /* Метод в котором указываются подписки на сообщения. */
                subscribeSandboxEvents: function() {
                    this.callParent(arguments);
                    // Подписка на сообщение.
                    this.sandbox.subscribe("EntityInitialized", this.processEntityInitializedMessage, this, [this.sandbox.id]);
                    },
                
                /* Обработчик сообщения "EntityInitialized". */
                processEntityInitializedMessage: function(args) {
                    let age = this.get("Age");
                    
                    if(Ext.isEmpty(age) || age === 0) {
                        let birthDate = this.get("BirthDate");
                        
                        if(!Ext.isEmpty(birthDate)) {
                            let calculatedAge = this.calculateAge(birthDate);
                            
                            if(calculatedAge > 0) {
                                this.set("Age", calculatedAge);
                                }
                            }
                        }
                    },
                
                /* Расчитывает возраст контакта  . */
                calculateAge: function(birthDate) {
                    birthDate = new Date(birthDate);
                    todayDate = new Date();
                    let years = (todayDate.getFullYear() - birthDate.getFullYear());
                    
                    if (todayDate.getMonth() < birthDate.getMonth() ||
                        todayDate.getMonth() == birthDate.getMonth() && todayDate.getDate() < birthDate.getDate()) {
                        years--;
                        }
                    return years;
                    },
                },
            diff: /**SCHEMA_DIFF*/[
                ]/**SCHEMA_DIFF*/
            };
        });
```

    
    

Последовательность работы двунаправленного сообщения можно рассмотреть на примере открытия записи контакта, у которого заполнено поле «Дата рождения». 

  1. Выберите запись контакта, у которого заполнено поле «Дата рождения», а поле «Возраст» не заполнено. После чего нажмите кнопку «Открыть».


Рисунок 3 — Раздел Контакты 

![Рисунок 3 — Раздел Контакты.png](../../media/upload/4fmufucamzh6l9u3w1pkmjafk0y8lczh.png)


  2. При инициализации записи, происходит подписка на сообщение **EntityInitialized** в схеме **ContactPageV2**.
  3. При окончании инициализации записи в схеме **BasePageV2** , которая является родительской для схемы **ContactPageV2** , публикуется сообщение **EntityInitialized**.
  4. После публикации сообщения, отрабатывает метод расчета возраста в схеме **ContactPageV2**.
  5. После того как карточка загрузится и закончится процесс отрисовки, поле «Возраст» будет заполнено значением, рассчитанным согласно дате рождения.


Рисунок 4 — Поле «Возраст» на странице контакта 

![Рисунок 4 — Поле «Возраст» на странице контакта](../../media/upload/blbadkmbtiam04947pfhk4czmvd9b2cw.png)  



Главным отличием двунаправленных сообщений от обычных является возможность осуществлять одновременно и подписку на эти сообщения, и их публикацию. Это может быть полезным, если вам нужен простой сигнал для обмена информацией между карточками, чтобы не создавать для этого два сообщения. Или в ситуациях, когда вы хотите обеспечить гибкость использования вашего сообщения в схемах-наследниках. 

## Ресурсы

[Пакет с реализованным примером](https://educloud.omnichannel.ru/s/EAUeht7of0Lzjrw/download)

## Связанные темы

- [Sandbox](./sandbox.md)
- [Реализация обмена сообщениями между модулями](./realizovat-obmen-soobshcheniyami-mezhdu-modulyami.md)
