---
title: "Создание пользовательского напоминания"
description: "Реализация пользовательского напоминания об актуализации контакта с отображением на вкладке напоминаний коммуникационной панели."
keywords: [напоминание, Reminding, IRemindingTextFormer, коммуникационная панель]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Коммуникационная панель"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/kommunikatsionnaya-panel/sozdat-polzovatelskoe-napomninanie/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Коммуникационная панель***

[↑ К оглавлению](../../INDEX.md)

# Создание пользовательского напоминания

> **Назначение:** реализация пользовательского напоминания о необходимости актуализации контакта; напоминание отображается на вкладке напоминаний коммуникационной панели. Поле «Требует актуализации» добавляется на страницу Контакта (вкладка «Основная информация», группа «Общая информация»). 

## 1\. Выберите пакет для реализации

  1. В дизайнере системы в категории «Настройка системы» откройте раздел **«Системные настройки»**.
  2. В разделе найдите настройку **«Текущий пакет»** (Код: «CurrentPackageId»).
  3. Заполните свойство «Значение по умолчанию» пользовательским пакетом, в котором ведется разработка.


## 2\. Реализовать формирование текста для окна напоминания

  1. В разделе **«Конфигурация»** (Configuration), в пользовательском пакете создайте новую схему исходного кода.
  2. Заполните свойства схемы следующим образом: 
     * В поле «Код» (Code) — «UsrUpdateContactRemindingTextFormer»;
     * В поле «Заголовок» (Title) — «Текст напоминания об актуализации контакта».


Рисунок 1 – Свойства схемы 

![1.png](../../media/upload/rsyk090fl3gl8hvw6jeirnofch7venv7.png)

  3. Добавьте две локализуемые строки. Для этого в контекстном меню **«Локализуемые строки»** (Localizable strings) нажмите на кнопку ![add-structure-item.svg](../../media/upload/w1lv0y78efxkrqsstiz1mzg389i1o3h9.svg).
  4. После этого заполните свойства строк: 
     * Для первой строки: 
       * В поле «Код» (Code) — «RemindingTitleTemplate»;
       * В поле «Значение» (Value) — «Актуализировать контакт».
     * Для второй строки: 
       * В поле «Код» (Code) — «RemindingBodyTemplate»;
       * В поле «Значение» (Value) — «Контакт: {0} требует актуализации».


Рисунок 2 – Пример добавления локализуемой строки 

![2.png](../../media/upload/1ejj4v3oq7wipe1pu1eoxlmtxgti7m6p.png)

  5. Реализуйте формирование текста для окна напоминания.


Пример исходного кода схемы «UsrUpdateContactRemindingTextFormer»:

// Контекст: формирование заголовка и текста напоминания из локализуемых строк и параметров.
// Предусловия: локализуемые строки RemindingTitleTemplate, RemindingBodyTemplate в схеме.

```csharp
namespace BPMSoft.Configuration
{
    using System.Collections.Generic;
    using BPMSoft.Common;
    using BPMSoft.Core;
    
    // Создаем новый класс, реализующий интерфейс IRemindingTextFormer 
    public class UsrUpdateContactRemindingTextFormer: IRemindingTextFormer
    {
        private const string ClassName = nameof(UsrUpdateContactRemindingTextFormer);
        protected readonly UserConnection UserConnection;
        
        public UsrUpdateContactRemindingTextFormer(UserConnection userConnection)
        {
            UserConnection = userConnection;
            }
        // Формирует текст напоминания из коллекции входящих параметров и локализуемой строки RemindingBodyTemplate. 
        public string GetBody(IDictionary<string, object> formParameters)
        {
            formParameters.CheckArgumentNull("formParameters");
            var remindingBodyTemplate = UserConnection.GetLocalizableString(ClassName, "RemindingBodyTemplate ");
            var contactName = (string)formParameters["ContactName"];
            var notificationBody = string.Format(RemindingBodyTemplate, contactName);
            return notificationBody;
            }
        // Формирует заголовок напоминания из имени класса и локализуемой строки RemindingTitleTemplate. 
        public string GetTitle(IDictionary<string, object> formParameters)
        {
            return UserConnection.GetLocalizableString(ClassName, " RemindingTitleTemplate");
            }
        }
    }
```

    
    

  6. Через панель инструментов сохраните (кнопка «Сохранить» (Save)) и опубликуйте (кнопка «Опубликовать» (Publish)) схему для применения изменений.


## 3\. Создать и вывести на страницу редактирования «Контакта» новое поле

  1. Из раздела «Контакты» (Contacts) откройте **мастер разделов**.


Рисунок 3 – Открытие мастера разделов 

![Рисунок 3 – Открытие мастера разделов.png](../../media/upload/75r0zc5o4vr6l3x5c5xenjplhkq6uphl.png)  


  2. В открывшемся окне, нажмите на **«Редактировать страницу»**.
  3. Чтобы создать новое поле, перетащите колонку «Логическая» из списка новых колонок на вкладку «Основная информация», группу полей «Общая информация».


Рисунок 4 – Добавление нового поля 

![Рисунок 4 – Добавление нового поля.png](../../media/upload/ri3xjr79l6cifdabpw5hmanmcuz4la0m.png)

  4. В открывшемся модальном окне заполните следующие поля: 
     * Поле «Код» (Code) заполните значением **«IsNeedUpdate»;**
     * Поле «Заголовок» (Title) заполните значением «Требует актуализации».


Рисунок 5 – Свойства нового поля 

![5.png](../../media/upload/rngzebic9lxrijlej3428a22te2rvvfb.png)

  5. После заполнения свойств нового поля, сохраните его.
  6. Сохраните схему, нажав на кнопку «Сохранить» (Save) в правом нижнем углу мастера раздела два раза.


В результате, мастер раздела автоматически создаст новый замещающий объект и замещающие схемы для раздела «Контакт» в выбранном ранее пользовательском пакете. 

Для отображения поля на странице «Контакта», может потребоваться перезагрузка страницы с очисткой кэша. 

## 4\. Реализуйте логику создания и отправки напоминания

  1. В разделе «Конфигурация» (Configuration), в пользовательском пакете создайте новую схему исходного кода.
  2. Заполните свойства схемы следующим образом: 
     * В поле «Код» (Code) — «UsrContactEventListener»;
     * В поле «Заголовок» (Title) — «Контакт: Событийный слой».


Рисунок 6 – Свойства новой схемы 

![6.png](../../media/upload/3biyqmxw7kxf9u5obg978wwxpdyogyem.png)

  3. Реализуйте отслеживание события обновления записи контакта.


Пример исходного кода схемы «UsrContactEventListener»:

// Контекст: при сохранении контакта с включённым «Требует актуализации» создаётся напоминание для ответственного.
// Предусловия: поле IsNeedUpdate на Contact, UsrUpdateContactRemindingTextFormer, RemindingConfig.

```csharp
using BPMSoft.Core.Entities;
using BPMSoft.Core.Entities.Events;
using BPMSoft.Core.Factories;
using BPMSoft.Configuration;

using System;
using System.Collections.Generic;

namespace BPMSoft.EntityEventListeners
{
    // Схема для отслеживания событий - Контакт (Contact). 
    [EntityEventListener(SchemaName = "Contact")]
    // Создаем класс наследующийся от базового класса событий. 
    public class ContactEntityEventListener : BaseEntityEventListener
    {
        // Переопределяем базовый метод OnSaved. 
        public override void OnSaved(object sender, EntityAfterEventArgs e)
        {
            // Вызываем базовую реализацию метода OnSaved. 
            base.OnSaved(sender, e);
            // Получаем Entity контакта.
            var contact = (Entity)sender;
            // Получаем UserConnection из Entity контакта.
            var userConnection = contact.UserConnection;
            // Проверки необходимость создания напоминания.
            if (contact.GetTypedColumnValue<bool>("IsNeedUpdate") && contact.GetTypedColumnValue<Guid>("OwnerId") != Guid.Empty)
            {
                // Создает экземпляр класса UsrUpdateContactRemindingTextFormer.
                IRemindingTextFormer textFormer = ClassFactory.Get< UsrUpdateContactRemindingTextFormer>(new ConstructorArgument("userConnection", userConnection));
                // Получает название Контакта. 
                string contactName = contact.GetTypedColumnValue<string>("Name");
                // Получает текст напоминания. 
                string popupBody = textFormer.GetBody(new Dictionary<string, object>
                    {
                        { "ContactName", contactName }
                        });
                // Получает заголовок напоминания. 
                string popupTitle = textFormer.GetTitle(null);
                // Создаем экземпляр конфигурации напоминания.
                var remindingConfig = new RemindingConfig(contact);
                // Автор сообщения — контакт текущего пользователя. 
                remindingConfig.AuthorId = userConnection.CurrentUser.ContactId;
                // Целевой получатель — ответственный контакта.
                remindingConfig.ContactId = contact.GetTypedColumnValue("OwnerId");
                // Тип — напоминание. 
                remindingConfig.NotificationTypeId = RemindingConsts.NotificationTypeRemindingId;
                // Дата отправки напоминания — текущее время. 
                remindingConfig.RemindTime = DateTime.Now;
                // Текст напоминания. 
                remindingConfig.Description = popupBody;
                // Заголовок напоминания. 
                remindingConfig.PopupTitle = popupTitle;
                // Создает экземпляр утилитного класса напоминания. 
                var remindingUtilities = ClassFactory.Get();
                // Создает напоминание. 
                remindingUtilities.CreateReminding(userConnection, remindingConfig);
                }
            }
        }
    }
```

    
    

Если заполнить константу «remindingConfig.NotificationTypeId» конфигурации напоминания значением «RemindingConsts.NotificationTypeRemindingId», то напоминание отобразится на вкладке напоминаний центра уведомлений. Если для константы указать значение «RemindingConsts.NotificationTypeNotificationId», то напоминание будет отображено на вкладке служебных сообщений центра уведомлений. 

  4. Через панель инструментов сохраните (кнопка «Сохранить» (Save)) и опубликуйте (кнопка «Опубликовать» (Publish)) схему для применения изменений.


## 5\. Реализовать отображение напоминания

  1. В разделе «Конфигурация» (Configuration), в пользовательском пакете создайте новую замещающую схему исходного кода.
  2. В качестве родительского объекта выберите **«Модуль уведомлений»**. Остальные свойства схемы заполнятся автоматически.
  3. Добавьте изображение ![contact.svg](../../media/upload/27zxyln6d5posw0ww8crk9x4qhdcvz9m.svg):
     * Для этого в контекстном меню **«Изображения»** (Images) нажмите на кнопку ![add-structure-item.svg](../../media/upload/w1lv0y78efxkrqsstiz1mzg389i1o3h9.svg);
     * После этого заполните свойства изображения:
       * В поле «Код» (Code) – «ContactNotificationImage»;
       * В поле «Изображение» (Image) – нажмите на кнопку ![add-image-icon.svg](../../media/upload/1qu1ixrwze7dqrnxbo3v2ykgte2pxtr8.svg) и выберите необходимое изображение из проводника.


Рисунок 7 – Пример добавления изображения 

![7.png](../../media/upload/ashsph77clq6jeszo9janw2m4mean2ub.png)

  4. Реализуйте отображение напоминания.


Пример исходного кода схемы «ReminderNotificationsSchema»:

// Контекст: отображение напоминания по контакту в центре уведомлений (свой вид контейнера и иконка).
// Предусловия: замещающая схема модуля уведомлений, изображение ContactNotificationImage.

```javascript
define("ReminderNotificationsSchema", ["ReminderNotificationsSchemaResources"], function() {
        return {
            // Название схемы объекта. 
            entitySchemaName: "Reminding",
            // Методы модели представления. 
            methods: {
                // Определяет, относится ли напоминание к контакту. 
                getIsContactNotification: function() {
                    return this.get("SchemaName") === "Contact";
                    },
                // Возвращает заголовок напоминания. 
                getNotificationSubjectCaption: function() {
                    return this.get("Description");
                    },
                // Возвращает изображения для напоминаний контакта.
                getContactNotificationImage: function() {
                    let image = this.get("Resources.Images.ContactNotificationImage");
                    url = this.BPMSoft.ImageUrlBuilder.getUrl(image);
                    return url;
                    },
                },
            // Отображение напоминания. 
            diff: [
                // Метаданные для добавления контейнера. 
                {
                    // Выполняется операция добавления элемента на страницу. 
                    "operation": "insert",
                    // Мета-имя добавляемого контейнера. 
                    "name": "NotificationContactItemContainer",
                    // Мета-имя родительского контейнера, в который добавляется текущий контейнер. 
                    "parentName": "Notification",
                    // Контейнер добавляется в коллекцию элементов родительского элемента. 
                    "propertyName": "items",
                    // Свойства, передаваемые в конструктор элемента. 
                    "values": {
                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                        "wrapClass": [
                            "reminder-notification-item-container"
                            ],
                        // Отображается только для лидов. 
                        "visible": {"bindTo": "getIsContactNotification"},
                        "items": []
                        }
                    },
                // Метаданные для добавления контейнера для заголовка. 
                {
                    "operation": "insert",
                    "name": "NotificationItemContactTopContainer",
                    "parentName": "NotificationContactItemContainer",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                        "wrapClass": ["reminder-notification-item-top-container"],
                        "items": []
                        }
                    },
                {
                    "operation": "insert",
                    "name": "NotificationItemImageAndInfoContainer",
                    "parentName": "NotificationItemContactTopContainer",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                        "wrapClass": ["reminder-notification-item-image-info-container"],
                        "items": []
                        }
                    },
                // Метаданные для добавления изображения. 
                {
                    "operation": "insert",
                    "name": "NotificationContactImage",
                    "parentName": "NotificationItemImageAndInfoContainer",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.BUTTON,
                        "className": "BPMSoft.ImageView",
                        "imageSrc": {"bindTo": "getContactNotificationImage"},
                        "classes": {"wrapClass": ["reminder-notification-icon-class"]}
                        }
                    },
                {
                    "operation": "insert",
                    "name": "NotificationContactInfoWrapper",
                    "parentName": "NotificationItemImageAndInfoContainer",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                        "wrapClass": ["reminder-notification-item-info-container"],
                        "items": []
                        }
                    },
                // Метаданные для даты.
                {
                    "operation": "insert",
                    "name": "NotificationDate",
                    "parentName": "NotificationContactInfoWrapper",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.LABEL,
                        "caption": {"bindTo": "getNotificationDate"},
                        "classes": {"labelClass": ["subject-text-labelClass"]}
                        }
                    },
                // Метаданные для текста напоминания. 
                {
                    "operation": "insert",
                    "name": "NotificationItemContactBottomContainer",
                    "parentName": "NotificationContactItemContainer",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                        "wrapClass": ["reminder-notification-item-bottom-container"],
                        "items": []
                        }
                    },
                {
                    "operation": "insert",
                    "name": "NotificationContactSubject",
                    "parentName": "NotificationItemContactBottomContainer",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.HYPERLINK,
                        "caption": {"bindTo": "getNotificationSubjectCaption"},
                        "click": {"bindTo": "onNotificationSubjectClick"},
                        "linkMouseOver": {"bindTo": "linkMouseOver"},
                        "tag": {
                            "columnName": "SubjectId",
                            "referenceSchemaName": "Contact"
                            },
                        "classes": {"labelClass": ["subject-text-labelClass", "label-link", "label-url"]}
                        }
                    },]
            };
        });
```

    
    

## Результат реализации задачи

Для того чтобы увидеть результат реализованной задачи: 

  1. Зайдите в раздел «Контакты» (Contacts);
  2. Создайте новый или откройте существующий контакт;
  3. Добавленное поле «Требует актуализации» установите в значение «Да»;
  4. Сохраните контакт.


Рисунок 8 – Пример заполнения поля 

![Рисунок 8 – Пример заполнения поля.png](../../media/upload/5j4a3hjc35k2ysq3mmc91uipjvp3c2g2.png)

В результате реализации задачи, на вкладке напоминаний центра уведомлений коммуникационной панели будет отображаться уведомление для контактов, требующих актуализации. 

Рисунок 9 – Результат проведенных работ 

![Рисунок 9 – Результат проведенных работ.png](../../media/upload/2lb97h4r6cavtd8fcgv8v57psu2hno1a.png)

## Связанные темы

- [Коммуникационная панель](kommunikatsionnaya-panel-elementy-interfeysa.md) — обзор панели.
- [Добавить всплывающую кнопку для сообщений](dobavit-vsplyvayushchuyu-knopku-dlya-soobshcheniy.md) — кастомизация панели.
- [Скрытие области ленты в едином окне](skryt-oblast-lenty-v-edinom-okne.md) — единое окно.
- [Отображение часового пояса контакта](otobrazit-chasovoy-poyas-kontakta.md) — вкладка «Звонки».
