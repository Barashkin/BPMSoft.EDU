---
title: "WebSocket"
description: "Передача сообщений по WebSocket, MsgChannelUtilities, ClientMessageBridge, подписка и рассылка."
keywords: [WebSocket, ClientMessageBridge, MsgChannelUtilities, PostMessage, sandbox]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Передача сообщений"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/peredacha-soobshcheniy/websocket/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Передача сообщений***

[↑ К оглавлению](../../INDEX.md)

# WebSocket

> **Назначение:** передача данных между серверной и клиентской частями по WebSocket и трансляция сообщений подписчикам через ClientMessageBridge.

## Механизм передачи сообщений по WebSocket

Для передачи данных между серверной и клиентской частями приложения используется **механизм передачи сообщений по WebSocket**. Механизм также позволяет транслировать сообщения внутри системы для подписчиков. 

Для публикации сообщения по WebSocket используются методы класса BPMSoft.Configuration.MsgChannelUtilities: 

  * PostMessage(UserConnection userConnection, string senderName, string messageText) — для отправки сообщения определённому пользователю;
  * PostMessageToAll(string senderName, string messageText) — для отправки сообщения всем пользователям.


Параметры: *userConnection* — пользовательское подключение, *senderName* — имя сообщения, *messageText* — текст сообщения. 

Схема «ClientMessageBridge» используется для передачи сообщений, которые получены по WebSocket, подписчикам. 

Для сообщений, полученных по WebSocket, отправка происходит через «sandbox» широковещательным сообщением «SocketMessageReceived» (если не определена иная логика). Для обработки данных, полученных по WebSocket, нужно подписаться на это сообщение. 

Настройка публикуемого сообщения: 

  1. Создайте замещающую схему, выбрав родительской «ClientMessageBridge».
  2. Добавьте сообщение с нужными настройками в свойство «messages».
  3. В свойстве «methods» осуществите переопределение метода «init» и добавьте в него сконфигурированный объект сообщения, полученного по «WebSocket». Сделать это можно с помощью метода «addMessageConfig».
  4. Переопределить метод «afterPublishMessage», если требуется отследить момент рассылки сообщений.

См. раздел «Реализация отправки и подписки на сообщение, полученное по WebSocket» ниже. 

### История сообщений

Система сохраняет сообщение в истории. До публикации сообщения проверяется, загружен ли обработчик «Listener». Когда он загружен, происходит публикация всех сохраненных в истории сообщений в том порядке, в котором они были получены. Когда публикация сообщений из истории завершается, история очищается. 

В BPMSoft существует механизм, позволяющий отследить необработанные сообщения, в случае если обработчик «Listener» еще не был загружен. 

Чтобы данный механизм работал, требуется в конфигурационном объекте сообщения (который передается в метод «addMessageConfig»), добавить атрибут «isSaveHistory» со значением «true». 

Схема «ClientMessageBridge» содержит абстрактные методы из родительской схемы «BaseMessageBridge». Они обеспечивают работу с историей сообщений и использование «localStorage» браузера. Список методов и их описание: 

  * saveMessageToHistory — сохраняет сообщение в истории;
  * getMessagesFromHistory — получает сообщения из истории по имени;
  * deleteSavedMessages — удаляет сообщения из истории по имени.


Для работы с иным типом хранилища создаётся схема-наследник от «BaseMessageBridge» с реализацией указанных методов. См. раздел «Класс ClientMessageBridge» ниже. 

## Реализация отправки и подписки на сообщение, полученное по WebSocket

_**Пример.** После сохранения записи объекта «Контакт» (Contact) требуется отправить сообщение на страницу контакта. Сообщение должно содержать ФИО и дату рождения Контакта. Реализуйте рассылку опубликованного сообщения внутри системы и обработайте получение сообщения. Также реализуйте подписку на сообщение в схеме страницы Контакта._

### Шаги реализации

Для решения этой задачи отправим сообщение по WebSocket. Далее транслируем его с помощью схемы «ClientMessageBridge» и подпишемся на сообщение в схеме Контакта. 

  1. Создайте замещающий объект, выбрав родителем объект «Контакт» (Contact).


Рисунок 1 — Создание замещающего объекта «Contact» 

![Рисунок 1 — Создание замещающего объекта «Contact»](../../media/upload/s22h70a3rn5zhcs1m12mym1j0y50b1p2.png)
  2. В замещённом объекте на вкладке «События» добавьте событие «После сохранения записи».


Рисунок 2 — Добавление события в объект «Contact» 

![Рисунок 2 — Добавление события в объект «Contact»](../../media/upload/hdjk8psqxexvqhiyw2t66r2karpd7gf7.png)
  3. В процессе объекта (по кнопке «Открыть процесс» в объекте) добавьте элемент «Событийный подпроцесс», запускаемый созданным ранее событием.
  4. Добавьте на схему процесса элемент «Задание-сценарий» и соедините его со стартовым событием.


Рисунок 3 — Добавление элементов в процесс объекта «Contact» 

![Рисунок 3 — Добавление элементов в процесс объекта «Contact»](../../media/upload/tn3nx77w01pa0m0imk5x97sxkj8938yc.png)
  5. В добавленном элементе реализовать публикацию сообщения по WebSocket:

```csharp
// Контекст: после сохранения Contact — публикация сообщения с именем и датой рождения (задание-сценарий процесса).
// Предусловия: процесс объекта Contact, событие «После сохранения записи».
var name = Entity.GetTypedColumnValue<string>("Name");
// Получение даты рождения Контакта.
var birthDate = Entity.GetTypedColumnValue<DateTime>("BirthDate");
// Формирование текста сообщения.
var messageText = "{\"name\": \"" + name + "\", \"birthday\": \"" + birthDate.ToString("dd.MM.yyyy") + "\"}";
// Присвоение сообщению имени.
var sender = "NewMessage";
// Публикация сообщения по WebSocket.
MsgChannelUtilities.PostMessageToAll(sender, messageText);
return true;

// Результат: сообщение «NewMessage» с JSON-телом отправлено всем подписчикам по WebSocket.
```

В сообщении рекомендуется передавать объект в формате JSON. Но также возможно передавать текст в string. 

  6. Сохраните и опубликуйте событийный подпроцесс.
  7. Для реализации рассылки сообщения внутри системы создайте «Замещающую модель представления», выбрав родителем схему «ClientMessageBridge». Нажмите «Применить».


Рисунок 4 — Добавление элементов в процесс объекта «Contact» 

![Рисунок 4 — Добавление элементов в процесс объекта «Contact»](../../media/upload/s4x5julsa63dghf0mk3cu3jkcr5rwjm6.png)  
  8. В созданной схеме реализовать рассылку широковещательного сообщения и обработку после рассылки:

```javascript
// Контекст: замещающая схема ClientMessageBridge — привязка WebSocket-сообщения «NewMessage» к sandbox и логирование после публикации.
// Предусловия: MessageMode.BROADCAST, MessageDirectionType.PUBLISH (см. Base/docs/reference/enums-constants.md).
define("ClientMessageBridge", [], function() {
        return {
            /** 
            * Сообщения схемы. 
            */
            messages: {
                /* Имя сообщения. */
                "NewMessage": {
                    /* Тип сообщения — широковещательное, без указания конкретного подписчика. */
                    "mode": BPMSoft.MessageMode.BROADCAST,
                    /* Направление сообщения — публикация. */
                    "direction": BPMSoft.MessageDirectionType.PUBLISH
                    }
                },
            methods: {
                /**
                * Инициализация схемы. 
                */
                init: function() {
                    /* Вызов родительского метода. */
                    this.callParent(arguments);
                    /* Добавление нового конфигурационного объекта в коллекцию конфигурационных объектов. */
                    this.addMessageConfig({
                            /* Имя сообщения, получаемого по WebSocket. */
                            sender: "NewMessage",
                            /* Имя сообщения, с которым оно будет разослано. */
                            messageName: "NewMessage"
                            });
                    },
                /**
                * Метод, выполняемый после публикации сообщения.
                * @param {sandboxMessageName} Имя сообщения, с которым оно было разослано.
                * @param {webSocketBody} Содержимое сообщения.
                * @param {result} Результат отправки сообщения.
                * @param {publishConfig} Конфигурационный объект рассылки сообщения.
                */
                afterPublishMessage: function(sandboxMessageName, webSocketBody, result, publishConfig) {
                    /* Проверка, что сообщение соответствует добавленному в конфигурационный объект. */
                    if (sandboxMessageName === "NewMessage") {
                        /* Сохранение содержимого в локальные переменные. */
                        var name = webSocketBody.name;
                        var birthday = webSocketBody.birthday;
                        /* Вывод содержимого в консоль браузера. */
                        window.console.info("Опубликовано сообщение: " + sandboxMessageName +
                            ". Данные: ФИО: " + name +
                            "; Дата рождения: " + birthday);
                        }
                    }
                }
            };
        });
```

Результат: при получении по WebSocket сообщения с sender «NewMessage» оно публикуется в sandbox; afterPublishMessage выводит данные в консоль.

  9. Сохранить созданную схему и обновите страницу браузера с интерфейсом системы.


_**_Примечание._** Сообщение с именем «NewMessage» привязывается к схеме в свойстве «messages». Конфигурационный объект сообщения передаётся в метод «addMessageConfig» в перегрузке метода «init» (свойство «methods»). Отслеживание рассылки сообщения выполняется в перегрузке метода «afterPublishMessage»._

  10. Для получения объекта из сообщения, реализуйте подписку на это сообщение. Для этого создайте «Замещающую модель представления», выбрав родителем схему «ContactPageV2». Нажмите «Применить».
  11. В созданной схеме реализовать подписку на сообщение и обработку при получении:

```javascript
// Контекст: замещающая схема ContactPageV2 — подписка на «NewMessage» и вывод в консоль.
// Предусловия: MessageMode.BROADCAST, MessageDirectionType.SUBSCRIBE.
define("ContactPageV2", [], function() {
        return {
            /**
            * Имя схемы объекта.
            */
            entitySchemaName: "Contact",
            messages: {
                /* Имя сообщения. */
                "NewMessage": {
                    /* Тип сообщения — широковещательное, без указания конкретного подписчика. */
                    "mode": BPMSoft.MessageMode.BROADCAST,
                    /* Направление сообщения — подписка. */
                    "direction": BPMSoft.MessageDirectionType.SUBSCRIBE
                    }
                },
            methods: {
                /* Инициализация схемы. */
                init: function() {
                    /* Вызов родительского метода init(). */
                    this.callParent(arguments);
                    /* Подписка на прием сообщения. */
                    this.sandbox.subscribe("NewMessage", this.onNewMessage, this);
                    },
                /* Обработчик события получения сообщения. */
                onNewMessage: function(args) {
                    /* Сохранение содержимого сообщения в локальные переменные. */
                    var name = args.name;
                    var birthday = args.birthday;
                    /* Вывод содержимого в консоль браузера. */
                    window.console.info("Получено сообщение: NewMessage. Данные: ФИО: " +
                        name + "; Дата рождения: " + birthday);
                    }
                }
            };
        });
```

Результат: при публикации «NewMessage» в sandbox вызывается onNewMessage с данными (name, birthday).

  12. Сохранить созданную схему и обновите страницу браузера с интерфейсом системы.


_**_Примечание._** Сообщение с именем «NewMessage» привязывается к схеме в свойстве «messages». Подписка на сообщение с указанием метода обработчика выполняется в перегрузке метода «init» (свойство «methods»). В методе обработчика реализуются действия при получении сообщения._

Если все выполнено верно, после сохранения записи объекта «Контакт» (Contact), в консоли браузера будут отображаться два сообщения. 

Рисунок 5 — Консоль браузера после обработки сообщения 

![Рисунок 5 — Консоль браузера, после обработки сообщения](../../media/upload/bxs0meac9axljlm2gj04c5k7c52uea2y.png)
## Класс ClientMessageBridge

Для получения и рассылки сообщений, полученных по WebSocket, используется схема «ClientMessageBridge». Для расширения логики схемы требуется реализовать замещающую схему, выбрав родительской схемой «ClientMessageBridge». В замещающей схеме расширяется логика, используя доступный API. 

Таблица 1 — Свойства «ClientMessageBridge» 

Свойство  |  Тип  |  Описание   
---|---|---  
WebSocketMessageConfigs  |  Array  |  Коллекция сконфигурированных объектов сообщений   
LocalStoreName  |  String  |  Имя хранилища для хранения истории сообщений   
LocalStore  |  BPMSoft.LocalStore  |  Экземпляр класса, предоставляющий доступ к локальному хранилищу   
  
Таблица 2 — Методы «ClientMessageBridge» 

Параметр метода  |  Тип параметра  |  Описание параметра   
---|---|---  
**init()** – инициализация схемы   
**getSandboxMessageListenerExists(sandboxMessageName)** – проверка наличия обработчика сообщения. Возвращает «Boolean» - результат наличия обработчика сообщения   
sandboxMessageName  |  String  |  Имя сообщения   
**publishMessageResult(sandboxMessageName, webSocketMessage)** – выполнение публикации сообщения. Возвращает результат, полученный от «Listener»   
sandboxMessageName  |  String  |  Имя сообщения   
webSocketMessage  |  Object  |  Объект сообщения полученного по WebSocket   
**beforePublishMessage(sandboxMessageName, webSocketBody, publishConfig)** – обработка сообщения перед публикацией   
sandboxMessageName  |  String  |  Имя сообщения   
webSocketBody  |  Object  |  Объект сообщения полученного по WebSocket   
publishConfig  |  Object  |  Объект конфигурации рассылки   
**afterPublishMessage(sandboxMessageName, webSocketBody, result, publishConfig)** – обработка сообщения после публикации   
sandboxMessageName  |  String  |  Имя сообщения   
webSocketBody  |  Object  |  Объект сообщения полученного по WebSocket   
result  |  *  |  Результат публикации   
publishConfig  |  Object  |  Объект конфигурации рассылки   
**addMessageConfig(config)** – добавление сконфигурированного объекта сообщения в коллекцию   
config  |  Object  |  Конфигурационный объект. Пример:  
{  
"sender": "webSocket sender key",  
"messageName": "sandbox message name",  
"isSaveHistory": true  
}   
sender  |  String  |  Имя сообщения, ожидаемое для получения по WebSocket   
messageName  |  String  |  Имя сообщения для публикации   
isSaveHistory  |  Boolean  |  Признак, сохраняющий сообщение в истории   
**saveMessageToHistory(sandboxMessageName, webSocketBody)** – сохранение сообщения в истории   
sandboxMessageName  |  String  |  Имя сообщения   
webSocketBody  |  Object  |  Объект сообщения полученного по WebSocket   
**getMessagesFromHistory(sandboxMessageName)** – получение коллекции сохраненных в истории сообщений   
sandboxMessageName  |  String  |  Имя сообщения   
**deleteSavedMessages(sandboxMessageName)** – удаление сообщения из истории   
sandboxMessageName  |  String  |  Имя сообщения   
  
## Связанные темы

- [Sandbox](../sandbox/sandbox.md)
- [Base/docs/reference/enums-constants.md](../../../Base/docs/reference/enums-constants.md) — MessageMode, MessageDirectionType
