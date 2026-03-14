---
title: "Создание пользовательского элемента кампании"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/komponenty-upravleniya-marketingom/sozdat-polzovatelskiy-element-kampanii/?version=1.9"
level: advanced
indexed_for_agents: true
section: "Компоненты Управления маркетингом"
---
*[База знаний](../../INDEX.md) \| **Компоненты Управления маркетингом***


[↑ К оглавлению](../../INDEX.md)

# Создание пользовательского элемента кампании

> **Назначение:** пошаговое создание пользовательского элемента кампании (на примере «Отправить СМС»): схема элемента, панель свойств, исполняемый элемент, back-end, обработчик событий.

Для настройки маркетинговых кампаний используются элементы кампаний и переходы между ними. В BPMSoft предусмотрена возможность создания пользовательских элементов и переходов. Создадим пользовательский элемент кампании, реализующий отправку SMS-сообщений участникам кампании. 

## Алгоритм добавления пользовательского элемента кампании 

  1. Создать схему нового элемента маркетинговой кампании.   
Необходимо создать схему типа «Модуль» и определить в нем Ext.js класс, описывающий элемент кампании. 
  2. Создать схему панели свойств нового элемента кампании.   
Необходимо создать схему типа «Модель представления страницы», в свойстве «Родительский объект» установить значение **BaseCampaignSchemaElementPage**.
  3. Добавить новый элемент в область элементов кампании.   
Для добавления необходимо создать схему типа «Замещающая модель представления», в свойстве «Родительский объект» установить значение **CampaignElementSchemaManagerEx**.
  4. Создать исполняемый элемент для кампании.  
Для реализации исполняемого элемента необходимо создать схему типа «Исходный код», в которой определить класс, являющийся наследником класса **CampaignFlowElement** . После необходимо переопределить два метода: **SingleExecute** и **GetAudienceQuery**. 
     * Метод **SingleExecute** отвечает за реализации выполнения элемента.
     * Метод **GetAudienceQuery** возвращает аудиторию элемента, которую необходимо обработать элементу.
  5. Создать back-end часть элемента кампании. Для реализации back-end часть необходимо создать схему типа «Исходный код», в которой определить класс. Данный класс должен быть наследником класса **CampaignSchemaElement** , определить тип элемента и переопределять два метода: **ApplyMetaDataValue** и **WritbetaData** : 
     * Метод **ApplyMetaDataValue** отвечает за присвоение значений созданным свойствам при вычитке.
     * Метод **WritbetaData** отвечает за запись текущий значений свойств.
Для определения типа элемента в конструкторе класса необходимо определить **ElementType**. Возможные значения **ElementType** : 
     * **AddAudience** ― добавление аудитории в кампанию;
     * **FinalizeAudience** ― исключение аудитории;
     * **MoveAudience** ― перемещение аудитории между этапами;
     * **AsyncTask** ― асинхронная задача — запускается и не блокирует поток;
     * **SyncTask** ― синхронная задача — выполняется последовательно, до завершения текущей операции;
     * **Sessioned** ― отметка о том, что элемент может быть запущен триггером и поддерживает сессии. Для некоторых типов элементов требуется обязательное указание типа **Sessioned** ;
     * **StartSignal** ― стартовый сигнал;
     * **Transition** ― переход (flow) — условный или обычный переход между элементами кампании.
  6. Реализовать обработку событий кампании (опционально).  
Для реализации обработки событий кампаний необходимо создать seald-класс. В качестве родительского класса укажите **CampaignEventHandlerBase** , а также в зависимости от необходимого варианта события кампании реализуйте один из перечисленных ниже интерфейсов. 


Таблица 1 ― Интерфейсы обработки событий кампании 

Интерфейс  |  Предоставляемый контракт  |  Описание   
---|---|---  
IOnCampaignBeforeSave  |  void OnBeforeSave()  |  Обрабатывает событие, возникающее перед сохранением схемы кампании   
IOnCampaignAfterSave  |  void OnAfterSave()  |  Обрабатывает событие, возникающее после сохранения схемы кампании   
IOnCampaignDelete  |  void OnDelete()  |  Обрабатывает событие, возникающее при удалении схемы кампании   
IOnCampaignStart  |  void OnStart()  |  Обрабатывает событие, возникающее при запуске кампании   
IOnCampaignStop  |  void OnStop()  |  Обрабатывает событие, возникающее при остановке кампании   
IOnCampaignValidate< |  void OnValidate()  |  Обрабатывает событие, возникающее при валидации кампании. При реализации интерфейса рекомендуется сохранять ошибки в схему кампании, используя метод **AddValidationInfo**  
IOnCampaignCopy  |  void OnCopy()  |  Обрабатывает событие, возникающее перед копированием сущности и схемы кампании   
  
Ниже представлена подробная инструкция по созданию пользовательского элемента кампании. 

## Реализация пользовательского элемента кампании 

### Создание схемы элемента кампании

  1. Перейдите на вкладку «Дизайнер системы» ![Дизайнер системы](../../media/upload/clzdw8vgejg39c4cdqzdydjc0ijv604r.svg), затем «Управление конфигурацией». 
  2. Выберите или создайте пакет, в который будет добавлена схема.  
Для реализации данного примера был создан пакет «BpmCampaignSmsElement», в свойстве «Зависит от пакетов» которого установлен пакет «MarketingCampaign».
  3. Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Модуль».


Рисунок 1 ― Конфигурационный элемент «Модуль» из списка «Добавить» 

![Рисунок 1 ― Конфигурационный элемент «Модуль» из списка «Добавить»](../../media/upload/367rhx7hk5fun6aqhtkqtdcb3kizkydj.bmp)

  4. Заполните свойства схемы:


  * «Код» = «BpmCampaignSmsElementSchema».
  * «Заголовок» = «Схема элемента «Отправить СМС».


Рисунок 2 ― Свойства схемы «BpmCampaignSmsElementSchema» 

![Рисунок 2 ― Свойства схемы «BpmCampaignSmsElementSchema»](../../media/upload/rbdm6rtcug0el2z738rqgasnd7uvyqp5.bmp)

  5. Для корректного отображения строк в разных локализациях стендов рекомендуется использовать локализуемые строки. В таком случае значение заголовка будет зависеть от выбранного в профиле пользователя языка. Для создания константы: 
     * В контекстном меню «Локализуемые строки» выберите добавление новой строки. (Рисунок 3);


Рисунок 3 ― Блок «Локализуемые строки» и «Изображения» 

![Рисунок 3 ― Блок «Локализуемые строки» и «Изображения»](../../media/upload/ddzqbwdihgpz7abx040ymhilloejj3vb.bmp)

     * Заполните свойства локализуемой строки: 
       * «Код» = «BpmSmsElementCaption»;
       * «Значение» = «Отправить СМС».


Рисунок 4 ― Окно добавления локализуемой строки 

![Рисунок 4 ― Окно добавления локализуемой строки](../../media/upload/750wvwe6shpcqze0qizz9jheugwc46ny.bmp)

  6. Добавьте изображения:


Для этого нажмите в блоке ![](../../media/upload/vb77ixzc2u6yqgjas5oxfrhpe2smgixh.png) «Изображения». Заполните свойства «Код», «Подпись», «Изображение». 

Таблица 2 ― Изображения 

Где используется изображение  |  Свойств изображения  |  Значение свойства   
---|---|---  
Используется для отображения в области «Элементы» дизайнера кампании  |  Код  |  BpmElementSmallImage   
Подпись  |  Изображение для панели инструментов   
Изображение  |  Изображения со вкладки «Ресурсы»   
Используется для отображения в рабочей области дизайнера кампании  |  Код  |  BpmElementLargeImage   
Подпись  |  Изображение для рабочей области   
Изображение  |  Изображения со вкладки «Ресурсы»   
Используется для отображения на панели свойств элемента кампании  |  Код  |  BpmElementTitleImage   
Подпись  |  Изображение для панели свойств   
Изображение  |  Изображения со вкладки «Ресурсы»   
  
Рекомендуется использовать изображения в формате *.svg. 

Рисунок 5 ― Окно добавления изображения 

![Рисунок 5 ― Окно добавления изображения](../../media/upload/tnzde40h21k49xu8y0k6ijemq12wkty0.bmp)

  1. Добавьте код, который реализует внешний вид нового элемента кампании: 


      
```javascript
define("BpmCampaignSmsElementSchema", ["BpmCampaignSmsElementSchemaResources", "CampaignBaseCommunicationSchema", "CampaignElementMixin"], function(resources) {
        Ext.define("BPMSoft.manager.BpmCampaignSmsElementSchema", {
                /* Родительская схема. */
                extend: "BPMSoft.CampaignBaseCommunicationSchema",
                
                alternateClassName: "BPMSoft.BpmCampaignSmsElementSchema",
                
                /* Уникальный идентификатор менеджера. */
                managerItemUId: "a1226f93-f3e3-4baa-89a6-11f2a9ab2d71",
                
                /* Подключаемые миксины. */
                mixins: {
                    campaignElementMixin: "BPMSoft.CampaignElementMixin"
                    },
                
                /* Название элемента. */
                name: "BpmCampaignSmsElement",
                
                /* Привязка ресурсов. */
                caption: resources.localizableStrings.BpmSmsElementCaption,
                titleImage: resources.localizableImages.BpmElementTitleImage,
                largeImage: resources.localizableImages.BpmElementLargeImage,
                smallImage: resources.localizableImages.BpmElementSmallImage,
                
                /* Имя схемы страницы элемента. */
                editPageSchemaName: "BpmSmsElementPropertiesPage",
                
                /* Тип элемента. */
                elementType: "BpmCampaignSmsElement",
                
                /* Полное имя класса, который соответствует текущей схеме. */
                typeName: "BPMSoft.Configuration.BpmSmsElement, BPMSoft.Configuration",
                
                /* Переопределение свойств стилей для отображения. */
                color: "#f9763d",
                width: 69,
                height: 55,
                
                /* Настройка специфических свойств элемента. */
                smsText: null,
                phoneNumber: null,
                
                /* Определение типов связей, которые исходят из элемента. */
                getConnectionUserHandles: function() {
                    return ["CampaignSequenceFlow", "CampaignConditionalSequenceFlow"];
                    },
                
                /* Расширение свойств для сериализации. */
                getSerializableProperties: function() {
                    let baseSerializableProperties = this.callParent(arguments);
                    return Ext.Array.push(baseSerializableProperties, ["smsText", "phoneNumber"]);
                    },
                
                /* Настройка отображения иконки на панели свойств элемента кампании. */
                getTitleImage: function() {
                    return this.mixins.campaignElementMixin.getImage(this.titleImage);
                    },
                
                /* Настройка отображения иконки на панели инструментов дизайнера кампании. */
                getSmallImage: function() {
                    return this.mixins.campaignElementMixin.getImage(this.smallImage);
                    },
                
                /* Настройка отображения иконки на рабочей области дизайнера кампании. */
                getLargeImage: function() {
                    return this.mixins.campaignElementMixin.getImage(this.largeImage)
                    }
                
                });
        return BPMSoft.BpmCampaignSmsElementSchema;
        });
```

    
    

Свойство **managerItemUId** должно иметь уникальное значение, то есть не должно быть совпадения по данному свойству с уже созданными элементами. Свойство **typeName** содержит имя C# класса, соответствующего элементу кампании. Данный класс отвечает за сохранение и чтение свойств элемента из метаданных схемы. 

  8. Сохраните схему.


Так же в случае необходимости можно переопределить дополнительные методы для расширения реализации: 

  * onAfterSave ― добавление пользовательской логики после сохранения. Не возвращает значений;
  * prepareCopy ― возвращение копии элемента при копировании (при необходимости очистки некоторых свойств);
  * validate ― выполнение валидации для элементов (например, проверка наличия входящих стрелок в элемент «Рассылка» и т.п.). В случае, если возвращается пустая коллекция, то валидация прошла успешно, иначе в коллекцию добавляются необходимые записи с сообщением об ошибке. 


### Создание группы элементов

Если требуется создать новую группу элементов, то в исходный код схемы элементы компании необходимо внести следующие изменения. 
      
      1. /* Наименование новой группы. */
        2. group: "Scripts",
        3.  
        4. /* Переопределение конструктора для добавления новой группы. */
        5. constructor: function() {
```javascript
if (!BPMSoft.CampaignElementGroups.Items.contains("Scripts")) {
    BPMSoft.CampaignElementGroups.Items.add("Scripts", {
            /* Наименование группы. */
            name: "Scripts",
            /* Заголовок. */
            caption: resources.localizableStrings.ElementGroupCaption
            });
    }
this.callParent(arguments);
}
```

    
    

Для заголовка рекомендуется использовать локализуемые строки. После внесения необходимых изменений сохраните схему. 

### Создание панели свойств элемента кампании

  1. Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Модель представления страницы». 


Рисунок 6 ― Конфигурационный элемент «Модель представления» из списка «Добавить» 

![Рисунок 6 ― Конфигурационный элемент «Модель представления» из списка «Добавить»](../../media/upload/9md6q4std8myrnb5n7tgvtom5buc9f2f.bmp)

  2. Заполните свойства схемы:


  * «Код» = «BpmSmsElementPropertiesPage»;
  * «Заголовок» = «Панель свойств элемента кампании «Отправить СМС»;
  * «Родительский объект» = «BaseCampaignSchemaElementPage».


Рисунок 7 ― Свойства схемы «BpmSmsElementPropertiesPage» 

![Рисунок 7 ― Свойства схемы «BpmSmsElementPropertiesPage»](../../media/upload/zzw45b8aribqxzy1s1zztl4qoxmew7zz.bmp)

  3. Добавьте локализуемые строки:


Для этого нажмите на в блоке «Локализуемые строки» (Рисунок 8), заполните свойства «Код» и «Значение». 

Таблица 3 ― Локализуемы строки схемы «BpmSmsElementPropertiesPage» 

Код  |  Значение   
---|---  
BpmSenderPhoneNumberCaption  |  Номер телефона отправителя   
BpmSmsTextCaption  |  Текст сообщения   
  
Рисунок 8 ― Блок «Локализуемые строки» клиентской схемы 

![Рисунок 8 ― Блок «Локализуемые строки» клиентской схемы](../../media/upload/oent5lqzmdbwhsx3ypjzfy0h3cxc6ehz.bmp)  


  4. Реализуйте схему панели свойств элемента кампании:  
Добавьте два атрибута: первый атрибут **PhoneNumber** отвечает за хранение номера телефона, второй **SmsText** отвечает за хранение текста SMS-сообщения. Для настройки положения и отображения элементов добавьте в свойство **diff** необходимые компоненты (контейнеры, тестовые поля для ввода, и т. д.). В свойстве methods реализуйте методы: **init** , **getContextHelpCode** , **initParameters** , **saveValues** , **getPhoneNumber** , **getSmsText**. 


Исходный код схемы представлен ниже: 
      
```javascript
define("BpmSmsElementPropertiesPage", [],
    function() {
        return {
            /* Атрибуты схемы */
            attributes: {
                /* Хранит номер телефона отправителя. */
                "PhoneNumber": {
                    "dataValueType": this.BPMSoft.DataValueType.TEXT,
                    "type": this.BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN
                    },
                
                /* Хранит текст сообщения. */
                "SmsText": {
                    "dataValueType": this.BPMSoft.DataValueType.TEXT,
                    "type": this.BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN
                    }
                },
            methods: {
                /* Инициализирует модуль. */
                init: function() {
                    this.callParent(arguments);
                    this.initAcademyUrl(this.onAcademyUrlInitialized, this);
                    },
                
                /* Возвращает код элемента для генерации ссылки на контекстную справку. */
                getContextHelpCode: function() {
                    return "CampaignTestSmsElement";
                    },
                
                /* Инициализирует атрибуты текущими значениями свойств схемы. */
                initParameters: function(element) {
                    this.callParent(arguments);
                    this.set("SmsText", element.smsText);
                    this.set("PhoneNumber", element.phoneNumber);
                    },
                
                /* Сохраняет свойства схемы. */
                saveValues: function() {
                    this.callParent(arguments);
                    var element = this.get("ProcessElement");
                    element.smsText = this.getSmsText();
                    element.phoneNumber = this.getPhoneNumber();
                    },
                
                /* Вычитывает текущее значение из атрибута PhoneNumber. */
                getPhoneNumber: function() {
                    var number = this.get("PhoneNumber");
                    return number ? number : "";
                    },
                
                /* Вычитывает текущее значение из атрибута SmsText. */
                getSmsText: function() {
                    var smsText = this.get("SmsText");
                    return smsText ? smsText : "";
                    }
                },
            /* Конфигурация визуального отображения элементов на странице. */
            diff: [
                /* Добавление нового контейнера на страницу. */
                {
                    "operation": "insert",
                    "name": "ContentContainer",
                    "propertyName": "items",
                    "parentName": "EditorsContainer",
                    "className": "BPMSoft.GridLayoutEdit",
                    "values": {
                        "itemType": BPMSoft.ViewItemType.GRID_LAYOUT,
                        "items": []
                        }
                    },
                /* Добавление в контейнер заголовка «Номер телефона отправителя». */
                {
                    "operation": "insert",
                    "name": "PhoneNumberLabel",
                    "parentName": "ContentContainer",
                    "propertyName": "items",
                    "values": {
                        "layout": {
                            "column": 0,
                            "row": 0,
                            "colSpan": 24
                            },
                        "itemType": this.BPMSoft.ViewItemType.LABEL,
                        "caption": {
                            "bindTo": "Resources.Strings.BpmSenderPhoneNumberCaption"
                            },
                        "classes": {
                            "labelClass": ["label-small"]
                            }
                        }
                    },
                /* Добавление в контейнер поля «Номер телефона отправителя». */
                {
                    "operation": "insert",
                    "name": "PhoneNumber",
                    "parentName": "ContentContainer",
                    "propertyName": "items",
                    "values": {
                        "labelConfig": {
                            "visible": false
                            },
                        "layout": {
                            "column": 0,
                            "row": 1,
                            "colSpan": 24
                            },
                        "itemType": this.BPMSoft.ViewItemType.TEXT,
                        "classes": {
                            "labelClass": ["feature-item-label"]
                            },
                        "controlConfig": { "tag": "PhoneNumber" }
                        }
                    },
                /* Добавление в контейнер заголовка «Текст сообщения». */
                {
                    "operation": "insert",
                    "name": "SmsTextLabel",
                    "parentName": "ContentContainer",
                    "propertyName": "items",
                    "values": {
                        "layout": {
                            "column": 0,
                            "row": 2,
                            "colSpan": 24
                            },
                        "classes": {
                            "labelClass": ["label-small"]
                            },
                        "itemType": this.BPMSoft.ViewItemType.LABEL,
                        "caption": {
                            "bindTo": "Resources.Strings.BpmSmsTextCaption"
                            }
                        }
                    },
                /* Добавление в контейнер поля «Текст сообщения». */
                {
                    "operation": "insert",
                    "name": "SmsText",
                    "parentName": "ContentContainer",
                    "propertyName": "items",
                    "values": {
                        "labelConfig": {
                            "visible": false
                            },
                        "layout": {
                            "column": 0,
                            "row": 3,
                            "colSpan": 24
                            },
                        "itemType": this.BPMSoft.ViewItemType.TEXT,
                        "classes": {
                            "labelClass": ["feature-item-label"]
                            },
                        "controlConfig": { "tag": "SmsText" }
                        }
                    }
                ]
            };
        });
```

    
    

  5. Сохраните схему.


### Добавление нового элемента в область элементов 

  1. Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Замещающая модель представления». 


Рисунок 9 ― Конфигурационный элемент «Замещающая модель представления» 

![Рисунок 9 ― Конфигурационный элемент «Замещающая модель представления»](../../media/upload/8cj24j9hic11gotl2a1hzfgmct5c2rrm.bmp)

  2. Заполните свойства схемы:


  * «Родительский объект» = Выберите «CampaignElementSchemaManagerEx». При объявлении замещающей модели представления значения для полей «Код» и «Заголовок» будут заполнены автоматически. 


Рисунок 10 ― Свойства схемы «CampaignElementSchemaManagerEx» 

![Рисунок 10 ― Свойства схемы «CampaignElementSchemaManagerEx»](../../media/upload/nqlpzhf82wlm7529e7p25fgzkrkt3rt3.bmp)

  3. Добавьте новый элемент:


Ниже представлен код добавления нового элемента в область элементов дизайнера кампании. 
      
```javascript
require(["CampaignElementSchemaManager", "BpmCampaignSmsElementSchema"], function() {
        /* Добавление новой схемы в список доступных схем элементов в дизайнере кампании. */
        let coreElementClassNames = BPMSoft.CampaignElementSchemaManager.coreElementClassNames;
        coreElementClassNames.push({
                itemType: "BPMSoft.BpmCampaignSmsElementSchema"
                });
        });	
```

    
    

  4. Сохраните схему.


### Создание исполняемого элемента

  1. Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Исходный код». 


Рисунок 11 ― Конфигурационный элемент «Исходный код» 

![Рисунок 11 ― Конфигурационный элемент «Исходный код»](../../media/upload/sz8ednl8zug30vdd3c4yjqdb8kuyqxvq.bmp)

  2. Заполните свойства схемы:


  * «Код» = «BpmSmsCampaignProcessElement»;
  * «Заголовок» = «Пользовательский элемент процесса "Отправить СМС"».


Рисунок 12 ― Свойства схемы «BpmSmsCampaignProcessElement» 

![Рисунок 12 ― Свойства схемы «BpmSmsCampaignProcessElement»](../../media/upload/mfhl0f2tn2846np89hkzpsiqbs4lqcq4.bmp)

  3. Создайте исполняемый элемент для элемента кампании:


Для этого создайте новый класс, являющийся наследником класса CampaignFlowElement. Переопределите два метода **SingleExecute** и **GetAudienceQuery** . 

Метод **SingleExecute** отвечает за реализации выполнения элемента. 

Метод **GetAudienceQuery** возвращает аудиторию элемента, которую необходимо обработать элементу. 

Исходный код схемы представлен ниже: 
      
```csharp
namespace BPMSoft.Configuration
{
    using BPMSoft.Core.Campaign;
    using BPMSoft.Core.DB;
    
    /// <summary>
    /// Пользовательский элемент процесса "Отправить СМС".
    /// </summary>
    public class BpmSmsCampaignProcessElement : CampaignFlowElement
    {
        public BpmSmsCampaignProcessElement() {
            }
        
        /// <summary>
        /// Свойство элемента кампании.
        /// </summary>
        public string PhoneNumber {
            get;
            set;
            }
        
        /// <summary>
        /// Свойство элемента кампании.
        /// </summary>
        public string SmsText {
            get;
            set;
            }
        
        /// <summary>
        /// Возвращает аудиторию, которую необходимо обработать элементу.
        /// Если метод не переопределен, то по умолчанию базовый класс берет всю аудиторию из текущего шага с признаком "Шаг не выполнен" и статусом "Участвует в кампании".
        /// </summary>
        protected override Query GetAudienceQuery() =>
        new Select(UserConnection)
        .Column("Id")
        .From(CampaignParticipantTable)
        .Where("CampaignItemId").IsEqual(Column.Parameter(CampaignItemId))
        .And("StatusId").IsEqual(Column.Parameter(CampaignConstants.CampaignParticipantParticipatingStatusId))
        .And("StepCompleted").IsEqual(Column.Parameter(0));
        
        /// <summary>
        /// Реализация метода выполнения элемента.
        /// Если не переопределить этот метод, то по умолчанию базовый класс возьмет запрос audienceQuery и для всех, кто подпадает под эту выборку, проставит "Шаг выполнен" без какой-либо дополнительной логики.
        /// </summary>
        protected override int SingleExecute(Query audienceQuery) {
            /* Пользовательская логика отправки СМС-сообщений. 
            Текущий шаг для аудитории устанавливается как выполненный. */
            return SetItemCompleted(audienceQuery as Select);
            }
        }
    }
```

    
    

  4. Сохраните и опубликуйте схему.


### Создание back-end части кампании

  1. Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Исходный код». 


Рисунок 13 ― Конфигурационный элемент «Исходный код» 

![Рисунок 13 ― Конфигурационный элемент «Исходный код»](../../media/upload/sz8ednl8zug30vdd3c4yjqdb8kuyqxvq.bmp)

  2. Заполните свойства схемы:


  * «Код» = «BpmSmsElement»;
  * «Заголовок» = «Элемент «Отправить СМС»».


Рисунок 14 ― Свойства схемы «BpmSmsElement» 

![Рисунок 14 ― Свойства схемы «BpmSmsElement»](../../media/upload/o3fhbkb0zzwqoqxawq3nb3sbdg271lvo.bmp)

  3. Реализуйте back-end часть элемента кампании:  
Back-end часть отвечает за возможность сохранения базовых и пользовательских свойств элемента кампании. Создайте класс, являющийся наследником класса CampaignSchemaElement.Задайте значение ElementType. Для того чтобы элемент мог вызываться по триггеру, необходимо дополнительно указать тип Sessioned. Переопределите методы **ApplyMetaDataValue** и **WriteMetaData**. Метод **ApplyMetaDataValue** отвечает за присвоение значений созданным свойствам при вычитке. Метод **WriteMetaData** отвечает за запись текущих значений свойств.


Исходный код схемы представлен ниже: 
      
```csharp
namespace BPMSoft.Configuration
{
    using System;
    using System.Collections.Generic;
    using BPMSoft.Common;
    using BPMSoft.Core;
    using BPMSoft.Core.Campaign;
    using BPMSoft.Core.Process;
    
    /* Описание новых свойств. */
    [DesignModeProperty(
            Name = "PhoneNumber",
            UsageType = DesignModeUsageType.NotVisible,
            MetaPropertyName = PhoneNumberPropertyName
            )]
    [DesignModeProperty(
            Name = "SmsText",
            UsageType = DesignModeUsageType.NotVisible,
            MetaPropertyName = SmsTextPropertyName
            )]
    public class BpmSmsElement : CampaignSchemaElement
    {
        /// <summary>
        /// Текстовое представление свойства.
        /// </summary>
        private const string PhoneNumberPropertyName = "PhoneNumber";
        
        /// <summary>
        /// Текстовое представление свойства.
        /// </summary>
        private const string SmsTextPropertyName = "SmsText";
        
        /// <summary>
        /// Конструктор класса.
        /// </summary>
        public BpmSmsElement()
        {
            /* Задает тип элемента (СМС - асинхронный элемент и может быть запущен триггером). */
            ElementType = CampaignSchemaElementType.AsyncTask | CampaignSchemaElementType.Sessioned;
            }
        
        /// <summary>
        /// Конструктор класса.
        /// </summary>
        public BpmSmsElement(BpmSmsElement source)
        : this(source, null, null) { }
        
        /// <summary>
        /// Конструктор класса.
        /// </summary>
        public BpmSmsElement(
            BpmSmsElement source,
            Dictionary<Guid, Guid> dictToRebind,
            Core.Campaign.CampaignSchema parentSchema
            )
        : base(source, dictToRebind, parentSchema)
        {
            /* При копировании переносит значения свойств исходного объекта. */
            ElementType = source.ElementType;
            PhoneNumber = source.PhoneNumber;
            SmsText = source.SmsText;
            }
        
        /// <summary>
        /// Метод для отображения в логе кампании.
        /// </summary>
        protected override Guid Action
        {
            get { 
                return CampaignConsts.CampaignLogTypeMailing; 
                }        
            }
        
        /// <summary>
        /// Свойство элемента.
        /// В Атрибут MetaTypeProperty передается уникальный идентификатор. Для каждого свойства генерируется свой.
        /// </summary>
        [MetaTypeProperty("{A67950E7-FFD7-483D-9E67-3C9A30A733C0}")]
        public string PhoneNumber { 
            get; 
            set; 
            }
        
        /// <summary>
        /// Свойство элемента.
        /// В Атрибут MetaTypeProperty передается уникальный идентификатор. Для каждого свойства генерируется свой.
        /// </summary>
        [MetaTypeProperty("{05F86DF2-B9FB-4487-B7BE-F3955703527C}")]
        public string SmsText {
            get; 
            set; 
            }
        
        /// <summary>
        /// При вычитке добавляет присвоенные значения созданным свойствам.
        /// </summary>
        protected override void ApplyMetaDataValue(DataReader reader)
        {
            base.ApplyMetaDataValue(reader);
            switch (reader.CurrentName)
            {
                case PhoneNumberPropertyName:
                PhoneNumber = reader.GetValue<string>();
                break;
                case SmsTextPropertyName:
                SmsText = reader.GetValue<string>();
                break;
                }
            }
        
        /// <summary>
        /// Записывает текущие значения новых свойств.
        /// </summary>
        public override void WriteMetaData(DataWriter writer)
        {
            base.WriteMetaData(writer);
            /* Для PhoneNumber. */
            writer.WriteValue(PhoneNumberPropertyName, PhoneNumber, string.Empty);
            /* Для SmsText. */
            writer.WriteValue(SmsTextPropertyName, SmsText, string.Empty);
            }
        
        /// <summary>
        /// Метод копирования элемента.
        /// </summary>
        public override object Clone()
        {
            return new BpmSmsElement(this);
            }
        
        /// <summary>
        /// Метод копирования элемента.
        /// </summary>
        public override object Copy(
            Dictionary dictToRebind,
            Core.Campaign.CampaignSchema parentSchema
            )
        {
            return new BpmSmsElement(this, dictToRebind, parentSchema);
            }
        
        /// <summary>
        /// Создает исполняемый элемент для текущего элемента схемы.
        /// </summary>
        public override ProcessFlowElement CreateProcessFlowElement(UserConnection userConnection)
        {
            var executableElement = new BpmSmsCampaignProcessElement
            {
                UserConnection = userConnection,
                SmsText = SmsText,
                PhoneNumber = PhoneNumber
                };
            InitializeCampaignProcessFlowElement(executableElement);
            return executableElement;
            }
        }
    }
```

    
    

  4. Сохраните и опубликуйте схему.


### Создать обработчик событий кампании

  1. Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Исходный код». 


Рисунок 15 ― Конфигурационный элемент «Исходный код» 

![Рисунок 15 ― Конфигурационный элемент «Исходный код»](../../media/upload/sz8ednl8zug30vdd3c4yjqdb8kuyqxvq.bmp)

  2. Заполните свойства схемы:


  * «Код» = «BpmSmsElementEventHandler»;
  * «Заголовок» = «Отправка СМС-сообщения при событии кампании».


Рисунок 16 ― Свойства схемы «BpmSmsElementEventHandler» 

![Рисунок 16 ― Свойства схемы «BpmSmsElementEventHandler»](../../media/upload/lzhgkxvvg2dscmz6xdmdmphhti9qqlhl.bmp)

  3. Реализуйте обработчик событий.


Исходный код схемы представлен ниже: 
      
```csharp
namespace BPMSoft.Configuration
{ 
    using System;
    using BPMSoft.Core.Campaign.EventHandler;
    
    public sealed class BpmSmsElementEventHandler : CampaignEventHandlerBase, IOnCampaignValidate, IOnCampaignStart
    {
        /// <summary>
        /// Реализация обработчика события старта кампании.
        /// </summary>
        public void OnStart() {
            /* Реализация логики отправки тестового СМС-сообщения. */
            }
        
        /// <summary>
        /// Реализация обработчика события валидации кампании.
        /// </summary>
        public void OnValidate() {
            try {
                /* Реализация логики валидации соединения с СМС-шлюзом. */
                
                } catch (Exception ex) {
                
                /* При наличии ошибки, добавляет ее в схему кампании. */
                CampaignSchema.AddValidationInfo(ex.Message);
                }
            }
        }
    }
```

    
    

  4. Сохраните и опубликуйте схему.


### Демонстрации примера

После выполнения шагов по созданию элементов кампании необходимо выполнить полную компиляцию приложения, а также очистить кэш. 

В результате выполнения примера в области элементов дизайнера кампаний будет добавлен новый элемент «Отправить СМС». 

Рисунок 17 ― Блок элементов дизайнера кампаний 

![Рисунок 17 ― Блок элементов дизайнера кампаний](../../media/upload/wal1cns3engn5po7g4dj8q3bpcbrr1qw.bmp)

При сохранении кампании возможно возникновение ошибки "Parameter 'type' cannot be null". Она связана с тем, что после компиляции не была обновлена библиотека конфигурации и созданные типы в нее не попали.   
Для устранения ошибки необходимо перекомпилировать проект и очистить все возможные хранилища с закэшированными данными. Если описанные выше шаги не решат возникшую проблему, рекомендуем очистить пул приложения или перезапустить приложение в IIS. 

При выборе нового элемента будет отображена страница со свойствами данного элемента компании. 

Рисунок 18 ― Блок элементов дизайнера кампаний 

![Рисунок 18 ― Блок элементов дизайнера кампаний](../../media/upload/uo1sballgqjl9dw8suhesi7fyrr7vql2.png)

## Ресурсы

[Пакет с реализацией примера](https://educloud.omnichannel.ru/s/cnDgA4MJEiEuGCT/download)  
[Иконка элемента](https://educloud.omnichannel.ru/s/WOC2iZfAkgX6PfC/download)

## Связанные темы

- [Добавление пользовательского перехода для нового элемента кампании](./dobavit-polzovatelskiy-perekhod-dlya-novogo-elementa-kampanii.md) — условный переход по откликам SMS.
