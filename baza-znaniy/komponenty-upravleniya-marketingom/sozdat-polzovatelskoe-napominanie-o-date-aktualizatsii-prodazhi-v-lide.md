---
title: "Создание пользовательского напоминания о дате актуализации продажи в лиде"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/komponenty-upravleniya-marketingom/sozdat-polzovatelskoe-napominanie-o-date-aktualizatsii-prodazhi-v-lide/?version=1.9"
level: advanced
indexed_for_agents: true
section: "Компоненты Управления маркетингом"
---
*[База знаний](../../INDEX.md) \| **Компоненты Управления маркетингом***


[↑ К оглавлению](../../INDEX.md)

# Создание пользовательского напоминания о дате актуализации продажи в лиде

> **Назначение:** реализация пользовательского напоминания об актуализации продажи в лиде: класс формирования текста (IRemindingTextFormer), замещающий объект Lead с отправкой напоминания, замещающая модель представления уведомления.

Создаётся пользовательское напоминание о необходимости актуализации продажи в лиде. Для реализации подобного уведомления нам понадобится: 

  1. Создать класс, формирующий текст и заголовок напоминания.  
Для реализации данного класса нам необходимо создать схему типа «Исходный код», а создаваемый в ней класс должен реализовывать интерфейс IRemindingTextFormer.
  2. Реализовать логику отправки напоминания.  
Для реализации логики отправки напоминания необходимо заместить объект, по которому мы хотим получать напоминания. В событиях замещенного объекта реализовать логику отправки напоминания.
  3. Создать схему отображения нового напоминания.  
Для создания схемы отображения напоминания создадим схему «Замещающая модель представления», указав в свойстве «Родительский объект» схему ReminderNotificationsSchema.


## Создание класса, формирующего текст и заголовок напоминания

  1. Откройте раздел «Конфигурация».
  2. Выберите или создайте пакет, в котором будет происходить разработка.


В свойстве «Зависит от пакетов» нового пакета добавьте пакет «MarketingCampaign». 

  3. Из списка «Добавить» панели инструментов рабочей области выберите «Исходный код» (Рисунок 1).


Рисунок 1 ― Схема «Исходный код» из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» 

![1.bmp](../../media/upload/eqxbeai2j9ixsvdkse92h57aehhe2zgm.bmp)  


  4. Заполните свойства схемы (Рисунок 2):


  * «Код» = «BpmLeadRemindingText»;
  * «Заголовок» = «Текст напоминания для лида».


Рисунок 2 ― Свойства схемы «BpmLeadRemindingText» 

![2.bmp](../../media/upload/c4e2ow71926rpe0r81funpafn5q7hrrm.bmp)  


  5. Добавьте константы для напоминаний из таблицы 1. Для корректного отображения строк в разных локализациях стендов рекомендуется использовать локализуемые строки, так как в таком случае значение заголовка будет зависеть от выбранного в профиле пользователя языка. Для создания нажмите на ![](../../media/upload/vb77ixzc2u6yqgjas5oxfrhpe2smgixh.png)в блоке «Локализуемые строки» в дизайнере исходного кода (Рисунок 3) и заполните необходимые свойства:


Рисунок 3 ― Блок «Локализуемые строки» дизайнера исходного кода 

![3.bmp](../../media/upload/rx995ku973xd9nj6083d3a79wegu115h.bmp)  


Таблица 1 ― Параметры локализуемых строк 

Код |  Значение   
---|---  
BpmRemindingBodyTemplate  |  "Лид {0} требует актуализации информации по продаже"   
BpmRemindingTitleTamplate  |  Необходимо актуализировать продажу   
  
  6. Реализуйте класс, формирующий текст и заголовок напоминания.


Исходный код класса представлен ниже: 
      
```csharp
namespace BPMSoft.Configuration
{
    using System.Collections.Generic;
    using BPMSoft.Common;
    using BPMSoft.Core;
    
    /// <summary>
    /// Класс, формирующий заголовок и текст уведомления.
    /// </summary>
    public class BpmLeadRemindingText : IRemindingTextFormer
    {
        /// <summary>
        /// Названия схемы.
        /// </summary>
        private const string _remindingClassName = nameof(BpmLeadRemindingText);
        
        /// <summary>
        /// Контекст подключения пользователя. 
        /// </summary>
        protected readonly UserConnection UserConnection;
        
        /// <summary>
        /// Конструктор класса.
        /// </summary>
        public BpmLeadRemindingText(UserConnection userConnection)
        {
            UserConnection = userConnection;
            }
        
        /// <summary>
        /// Возвращает сроку с текстом напоминания.
        /// </summary>
        public string GetBody(IDictionary<string, object> formParameters)
        {
            formParameters.CheckArgumentNull("formParameters");
            var bodyTemplate = UserConnection.GetLocalizableString(_remindingClassName, "BpmRemindingBodyTemplate");
            var leadName = (string)formParameters["LeadName"];
            var body = string.Format(bodyTemplate, leadName);
            return body;
            }
        
        /// <summary>
        /// Возвращает строку с текстом заголовка напоминания.
        /// </summary>
        public string GetTitle(IDictionary<string, object> formParameters)
        {
            return UserConnection.GetLocalizableString(_remindingClassName, "BpmRemindingTitleTemplate");
            }
        }
    }
```

    
    

  7. Сохраните и опубликуйте схему.


## Реализация логики отправки напоминания

  1. В ранее выбранном пакете из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Замещающий объект» (Рисунок 4).


Рисунок 4 ― Схема «Замещающий объект» из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» 

![4.bmp](../../media/upload/1qhi04xgcdyfcgnpfvnopeqqsx80fjvg.bmp)  


  2. В свойстве «Родительский объект» укажите объект «Lead».


Рисунок 5 ― Свойства замещающего объекта 

![5.bmp](../../media/upload/afzo27upxc3sv6xkvy7rt5ym1q70r8k7.bmp)  


  3. Откройте блок «События». Установите признак «После добавления записи»


Рисунок 6 ― Добавление событий на замещенном объекте «Лид» 

![6.bmp](../../media/upload/gor2f4n93aq18zbd3j8a2xgfyxfxftlp.bmp)  


  4. Нажмите «Сохранить».
  5. Откройте дизайнер процессов. Для этого на панели инструментов дизайнера объекта нажмите «Открыть процесс».
  6. Добавьте параметр процесса. Для этого перейдите на вкладку «Параметры», после нажмите «Добавить параметр».
  7. Заполните свойства параметра процесса (Рисунок 7): 
     * «Название» = «Сгенерировать напоминание»;
     * «Код» = «BpmGenerateReminding»;
     * «Тип данных» = «Логическое»;
     * «Направление» = «Двунаправленный».


Рисунок 7 ― Свойства процесса 

![7.bmp](../../media/upload/7l6q46uo36kq6sv88bl2aztorfa058um.bmp)  


  8. Перейдите на кладку «Методы» затем переопределите метод _LeadSaved()_.  
Данный метод вызывается **после сохранения объекта**. Исходный код метода представлен ниже.


      
```javascript
public override void LeadSaved()
{
    base.LeadSaved();
    /* Проверки необходимость генерации напоминания. */
    if (!BpmGenerateReminding)
    {
        return;
        }
    DateTime remindTime = Entity.NextActualizationDate;
    if (Entity.OwnerId.Equals(Guid.Empty) || remindTime.Equals(default(DateTime)))
    {
        return;
        }
    /* Создает экземпляр класса BpmLeadRemindingText. */
    IRemindingTextFormer textFormer = ClassFactory.Get<BpmLeadRemindingText>(new ConstructorArgument("userConnection", UserConnection));
    /* Получает название лида. */
    string leadName = Entity.LeadName;
    /* Получает текст напоминания. */
    string subjectCaption = textFormer.GetBody(new Dictionary<string, object> {
            {"LeadName", leadName}
            });
    /* Получает заголовок напоминания. */
    string popupTitle = textFormer.GetTitle(null);
    /* Конфигурирует напоминание. */
    var remindingConfig = new RemindingConfig(Entity);
    /* Автор сообщения — текущий контакт. */
    remindingConfig.AuthorId = UserConnection.CurrentUser.ContactId;
    /* Целевой получатель — ответственный лида. */
    remindingConfig.ContactId = Entity.OwnerId;
    /* Тип — напоминание. */
    remindingConfig.NotificationTypeId = RemindingConsts.NotificationTypeRemindingId;
    /* Дата отправки напоминания — дата актуализации продажи в лиде. */
    remindingConfig.RemindTime = remindTime;
    /* Текст напоминания. */
    remindingConfig.Description = subjectCaption;
    /* Заголовок напоминания. */
    remindingConfig.PopupTitle = popupTitle;
    /* Создает утилитный класс напоминания. */
    var remindingUtilities = ClassFactory.Get<RemindingUtilities>();
    /* Создает напоминание. */
    remindingUtilities.CreateReminding(UserConnection, remindingConfig);
    }
```

    
    

_**Примечание.** Чтобы напоминание отображалось на вкладке системных уведомлений для свойства **remindingConfig.NotificationTypeId** конфигурации напоминания установите значение **RemindingConsts.NotificationTypeNotificationId**._

  9. Переопределите метод _LeadSavingMethod()_.  
Данный метод вызывается **перед сохранением объекта**. Исходный код метода представлен ниже.


      
```javascript
public override void LeadSavingMethod()
{
    /* Вызов базовой реализации метода. */
    base.LeadSavingMethod();
    /* Получает идентификатор ответственного. */
    var oldOwnerId = Entity.GetTypedOldColumnValue<Guid>("OwnerId");
    /* Получает дату следующей актуализации. */
    DateTime oldRemindDate = Entity.GetTypedOldColumnValue<DateTime>("NextActualizationDate");
    /* Сравнивает старое и новое значения идентификаторов ответственного. */
    bool ownerChanged = !Entity.OwnerId.Equals(oldOwnerId);
    /* Сравнивает старое и новое значения даты актуализации. */
    bool remindDateChanged = !Entity.NextActualizationDate.Equals(oldRemindDate);
    /* Параметру процесса BpmGenerateReminding присваивает true, если были изменены ответственный или дата следующей актуализации. */
    BpmGenerateReminding = ownerChanged || remindDateChanged;
    }
```

    
    

  10. Сохраните, а затем опубликуйте процесс.
  11. Сохраните и опубликуйте замещающий объект.


## Создание схемы отображения уведомления

  1. В ранее выбранном пакете из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Замещающая модель представления».


Рисунок 8 ― Схема «Замещающая модель представления» из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» 

![8.bmp](../../media/upload/e26307jk6y05d5vo9qoehs3d4xjzk78z.bmp)  


  2. Заполните свойства создаваемой схемы:  
В свойстве «Родительский объект» укажите «ReminderNotificationsSchema».


Рисунок 9 ― Свойства схемы «Замещающая модель представления» 

![9.bmp](../../media/upload/ss1s57qs356z27arll6sni37yk66m6u5.bmp)  


  3. В свойство _methods_ добавьте методы: 
     * getIsLeadNotification ― возвращает true, если напоминание относится к схеме Lead;
     * getNotificationSubjectCaption ― возвращает заголовок напоминания.
  4. В свойство diff добавьте следующие конфигурационные объекты: 
     * Иконку напоминания;
     * Дату и текст напоминания;
     * Контейнеры для настройки расположения всех элементов.
  5. Исходный код замещающей схемы с уже реализованными методами и конфигурационными объектами свойства _diff_ представлен ниже:


      
```javascript
define("ReminderNotificationsSchema", ["ReminderNotificationsSchemaResources"], function() {
        return {
            /* Название схемы объекта. */
            entitySchemaName: "Reminding",
            /* Методы модели представления. */
            methods: {
                /* Возвращает true, если напоминание относится к схеме Lead. */
                getIsLeadNotification: function() {
                    return this.get("SchemaName") === "Lead";
                    },
                
                /* Возвращает заголовок напоминания. */
                getNotificationSubjectCaption: function() {
                    return this.get("Description");
                    }
                },
            /* Отображение напоминания. */
            diff: [
                /* Контейнер для напоминания. */
                {
                    "operation": "insert",
                    "name": "NotificationLeadItemContainer",
                    "parentName": "Notification",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                        "wrapClass": [
                            "reminder-notification-item-container",
                            "reminder-notification-activity-item-container"
                            ],
                        /* Отображается только для лидов. */
                        "visible": {"bindTo": "getIsLeadNotification"},
                        "items": []
                        }
                    },
                /* Верхнеуровневый контейнер. */
                {
                    "operation": "insert",
                    "name": "NotificationItemLeadTopContainer",
                    "parentName": "NotificationLeadItemContainer",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                        "wrapClass": ["reminder-notification-item-top-container"],
                        "items": [
                            {
                                /* Контейнер для иконки напоминания и даты. */
                                "name": "NotificationImageAndInfoWrapper",
                                "itemType": BPMSoft.ViewItemType.CONTAINER,
                                "wrapClass": ["reminder-notification-item-image-info-container"],
                                "items": [
                                    {
                                        /* Иконка напоминания. */
                                        "name": "NotificationLeadImage",
                                        "itemType": BPMSoft.ViewItemType.COMPONENT,
                                        "className": "BPMSoft.ImageView",
                                        "imageSrc": {"bindTo": "getNotificationImage"},
                                        "classes": {"wrapClass": ["reminder-notification-icon-class"]}
                                        },
                                    {
                                        /* Контейнер для даты напоминания. */
                                        "name": "NotificationInfoWrapper",
                                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                                        "wrapClass": ["reminder-notification-item-info-container"],
                                        "items": [
                                            {
                                                /* Дата напоминания. */
                                                "name": "NotificationDate",
                                                "itemType": BPMSoft.ViewItemType.LABEL,
                                                "caption": {"bindTo": "getNotificationDate"},
                                                "classes": {"labelClass": ["subject-text-labelClass"]}
                                                }
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    },
                /* Контейнер для текста напоминания. */
                {
                    "operation": "insert", 
                    "name": "NotificationItemBottomContainer",
                    "parentName": "NotificationLeadItemContainer",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.CONTAINER,
                        "wrapClass": ["reminder-notification-item-bottom-container"],
                        "items": []
                        }
                    },
                /* Текст напоминания. */
                {
                    "operation": "insert",
                    "name": "NotificationLeadSubject",
                    "parentName": "NotificationItemBottomContainer",
                    "propertyName": "items",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.LABEL,
                        "caption": {"bindTo": "getNotificationSubjectCaption"},
                        "click": {"bindTo": "onNotificationSubjectClick"},
                        "classes": {"labelClass": ["subject-text-labelClass", "label-link", "label-url"]}
                        }
                    }
                ]
            };
        });
```

    
    

  6. Сохраните схему.


После выполнения всех пунктов разработки рекомендуется очистить кэш и обновить страницу. 

## Демонстрация работы примера

  1. Откройте раздел «Лиды».
  2. Выберите необходимый лид и перейдите его страницу.
  3. Откройте вкладку «Данные о сделке».
  4. В поле «Дата следующей актуализации» внесите необходимую дату (Рисунок 10).
  5. В поле «Ответственный» выберите контакт текущего пользователя (Рисунок 10).


Рисунок 10 ― Заполнение полей записи «Лид» 

![10.bmp](../../media/upload/wajpo8762g4xkqnzsaui1h0nzv7hki10.bmp)  


По достижению установленного времени система отправит напоминание. Его можно увидеть на вкладке напоминания центра уведомлений (Рисунок 11). 

Рисунок 11 ― Напоминание из центра уведомлений 

![11.bmp](../../media/upload/l48h206hykfnsmaycs4rhsiuk46etarc.bmp)  


## Ресурсы

[Пакет с реализованным примером](https://educloud.omnichannel.ru/s/NxjM9xjqnjKq1jo/download)

## Связанные темы

- [Общие принципы работы с маркетинговыми кампаниями](./obshchie-printsipy-raboty-s-marketingovymi-kampaniyami.md) — структура кампаний и классы.
