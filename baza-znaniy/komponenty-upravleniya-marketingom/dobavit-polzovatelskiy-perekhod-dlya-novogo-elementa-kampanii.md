---
title: "Добавление пользовательского перехода для нового элемента кампании"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/komponenty-upravleniya-marketingom/dobavit-polzovatelskiy-perekhod-dlya-novogo-elementa-kampanii/?version=1.9"
level: advanced
indexed_for_agents: true
section: "Компоненты Управления маркетингом"
---
*[База знаний](../../INDEX.md) \| **Компоненты Управления маркетингом***


[↑ К оглавлению](../../INDEX.md)

# Добавление пользовательского перехода для нового элемента кампании

> **Назначение:** добавление пользовательского условного перехода по откликам SMS-рассылки: схема перехода, панель свойств, исполняемый элемент, серверная часть и маппинг коннектора.

В данном примере для реализованного ранее элемента кампании добавим пользовательский переход, с возможностью выбора условия отклика по рассылке SMS-сообщений. Предварительно необходимо выполнить все шаги разработки из статьи [Создать пользовательский элемент кампании](./sozdat-polzovatelskiy-element-kampanii.md) или установить [пакет](https://educloud.omnichannel.ru/s/cnDgA4MJEiEuGCT/download), включающий все пользовательские настройки. 

## Алгоритм добавления пользовательского перехода

  * Создать схему пользовательского перехода. Схема для пользовательского перехода наследуется от схемы ProcessCampaignConditionalSequenceFlowSchema и содержит основные привязки, такие как привязка схемы отображения карточки и схемы элемента стрелки.
  * Создать панель свойств пользовательского перехода. Схема содержит настройки карточки для перехода.
  * Создать исполняемый элемент пользовательского перехода. Необходимо для добавления функциональности учета откликов по отправленной рассылке.
  * Реализовать серверную часть пользовательского перехода.
  * Реализовать логику работы перехода при изменении источника.
  * Подключить логику работы перехода.


## Предварительные действия

Перед созданием схемы пользовательского перехода добавим несколько дополнительных объектов: «Получатель СМС», «Отклики по рассылке». А также необходимо добавить справочник «Статус отправки СМС». 

### Создание и наполнение справочника «Статус отправки СМС»

Алгоритм создания объекта справочника: 

  1. Перейдите на вкладку «Дизайнер системы» ![Дизайнер системы](../../media/upload/clzdw8vgejg39c4cdqzdydjc0ijv604r.svg), затем «Управление конфигурацией» и выберите нужный пакет для реализации функциональности.
  2. Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Объект».


Рисунок 1 — Создание нового объекта 

![Рисунок 1 — Создание нового объекта](../../media/upload/5bvzk5syc3czfwuy39rte7mdgtezw5pa.bmp)  


  3. Заполните свойства нового объекта: 
     * «Код» = «BpmSmsSendingStatus»;
     * «Заголовок» = «Статус отправки СМС»;
     * «Родительский объект» = «BaseLookup».


Рисунок 2 — Заполнение полей объекта 

![Рисунок 2 — Заполнение полей объекта](../../media/upload/zg7t1mg9ktd4bnptzfez029hk2dbkxwe.bmp)  


  4. Сохраните и опубликуйте объект.
  5. В блоке «Настройка системы» дизайнера системы выберите «Справочники».


Рисунок 3 — Справочники 

![Рисунок 3 — Справочники](../../media/upload/0ak1tknprulalan0wk83bi2wkqji5dtn.bmp)

  6. На панели инструментов нажмите на кнопку «Добавить справочник».


Рисунок 4 — Добавление справочника в реестр 

![Рисунок 4 — Добавление справочника в реестр](../../media/upload/7nebkj39omc7mvltavu2dnfs0gqq1mm5.bmp)  


  7. Заполните обязательные свойства справочника: 
     * «Название» = «Статус отправки СМС»;
     * «Объект» = Выберите созданный ранее объект «Статус отправки СМС».


Рисунок 5 — Справочник «Статус отправки СМС» 

![Рисунок 5 — Справочник «Статус отправки СМС»](../../media/upload/x538dveqofp9t7y7xwd42a06et91hgcu.bmp)  


  8. Сохраните внесенные изменения для справочника.
  9. Откройте созданный справочник и наполните его значениями: 
     * «Доставлено»;
     * «Отменено»;
     * «Ошибка доставки».


Рисунок 6 — Пример заполнения справочника «Статус отправки СМС» 

![Рисунок 6 — Пример заполнения справочника «Статус отправки СМС»](../../media/upload/4t8k3f5jjkdka840by41q9iqpqfdestk.bmp)  


### Создание объекта «Отклики по рассылке»

  1. Создайте новый объект «Отклики по рассылке» по примеру из предыдущего пункта и заполните необходимые поля: 
     * «Код» = «Отклики по СМС рассылке»;
     * «Заголовок» = «BpmUserResponses»;
     * «Родительский объект» = «BaseEntity».


Рисунок 7 — Заполнение полей объекта «Отклики по рассылке» 

![Рисунок 7 — Заполнение полей объекта «Отклики по рассылке»](../../media/upload/mmanwh9e8tcz88yi1235x2bt6sb5e89v.bmp)  


  2. Добавьте новую колонку, которая будет хранить ответ на SMS-сообщение, для этого нажмите на кнопку ![Кнопка + Добавить](../../media/upload/gc8jd2f2ucjlrekxd22393fco5n63pm9.png) и выберите тип новой колонки.


Рисунок 8 — Создание новой колонки объекта 

![Рисунок 8 — Создание новой колонки объекта](../../media/upload/08qrqd3k83bmz9d32hegsud87487w3fc.bmp)  


  3. Заполните свойства новой колонки: 
     * «Код» = «BpmUserResponse»;
     * «Заголовок» = «Отклик»;
     * «Тип данных» = «Строка (50 символов)».


Рисунок 9 — Заполнение значений для поля «Отклик» 

![Рисунок 9 — Заполнение значений для поля «Отклик»](../../media/upload/cf6wjbkpuy4q0b0o09slst543v7xne7s.bmp)  


  4. Сохраните и опубликуйте объект.


### Создание объекта «Получатель СМС»

  1. Создайте новый объект «Получатель СМС» по примеру из предыдущего пункта и заполните необходимые поля: 
     * «Код» = «BpmSmsRecipient»;
     * «Заголовок» = «Получатель СМС»;
     * «Родительский объект» = «BaseEntity».


Рисунок 10 — Заполнение значений для поля «Получатель СМС» 

![Рисунок 10 — Заполнение значений для поля «Получатель СМС»](../../media/upload/cl1uz3e8tnftat7j864d0eq0yi03qg31.bmp)  


  2. Добавьте следующие колонки по примеру из п.1:


Таблица 1 ― Колонки объекта «Получатель смс» 

Заголовок колонки  |  Код  |  Тип данных  |  Описание   
---|---|---|---  
Текст сообщения  |  BpmSmsText  |  Строка (50 символов)  |  Хранит SMS-сообщение   
Контакт  |  BpmContactId  |  Справочник  |  Контакт получателя SMS-сообщения   
Статус отправки  |  BpmSmsSendingStatusId  |  Справочник  |  Статус отправки сообщения   
Номер телефона  |  BpmPhoneNumber  |  Строка (50 символов)  |  Хранит номер телефона получателя   
  
  3. Сохраните и опубликуйте объект.


## Создание схемы пользовательского перехода

### Создание схемы перехода

Для настройки отображения пользовательского перехода в дизайнере кампаний необходимо создать новую схему модуля, для этого: 

  1. Из списка «Добавить» панели инструментов рабочей области раздела «Конфигурация» выберите «Модуль».


Рисунок 11 — Создание нового модуля 

![Рисунок 11 — Создание нового модуля](../../media/upload/j7921bs3nzj9t69w3bkcchpl835izd7m.bmp)  


  2. Заполнит свойства схемы: 
     * «Код» = «ProcessSmsConditionalTransitionSchema»;
     * «Заголовок» = «Схема перехода пользовательского элемента».


Наименование схемы для перехода должно начинаться с префикса "Process". 

  3. Вставьте исходный код:


      
```javascript
define("ProcessSmsConditionalTransitionSchema ", ["CampaignEnums", "ProcessSmsConditionalTransitionSchemaResources", "ProcessCampaignConditionalSequenceFlowSchema"], function(CampaignEnums) {
        /* Создание нового класса. */
        Ext.define("BPMSoft.manager.ProcessSmsConditionalTransitionSchema", {
                /* Наследование от схемы "ProcessCampaignConditionalSequenceFlowSchema". */
                extend: "BPMSoft.ProcessCampaignConditionalSequenceFlowSchema",
                /* Альтернативное имя класса. */
                alternateClassName: "BPMSoft.ProcessSmsConditionalTransitionSchema",
                /* Миксины. */
                mixins: {
                    parametrizedProcessSchemaElement: "BPMSoft.ParametrizedProcessSchemaElement"
                    },
                /* Наименование элемента стрелки. */
                typeName: "BPMSoft.Configuration.BpmSmsConditionalTransitionElement, BPMSoft.Configuration",
                /* Наименование элемента стрелки для привязки к элементам кампании. */
                connectionUserHandleName: "BpmSmsConditionalTransition",
                /* Наименование схемы страницы. */
                editPageSchemaName: "BpmSmsConditionalTransitionPropertiesPage",
                /* Тип - Стрелка. */
                elementType: CampaignEnums.CampaignSchemaElementTypes.CONDITIONAL_TRANSITION,
                /* Коллекция откликов по SMS-рассылке. */
                smsResponseId: null,
                /* Признак, который учитывает условие откликов при переводе контактов. */
                isResponseBasedStart: false,
                getSerializableProperties: function() {
                    var baseSerializableProperties = this.callParent(arguments);
                    /* Передача свойств при сохранении на серверную часть. */
                    Ext.Array.push(baseSerializableProperties, ["smsResponseId", "isResponseBasedStart"]);
                    return baseSerializableProperties;
                    }
                });
        return BPMSoft.ProcessSmsConditionalTransitionSchema;
        });
```

    
    

  4. Сохраните схему.


### Создание панели свойств пользовательского перехода

Для отображения и изменения свойств элемента кампании необходимо создать отдельную схему для карточки. 

  1. Из списка «Добавить» панели инструментов раздела «Конфигурация» выберите «Модель представления страницы».


Рисунок 12 — Создание модели представления страницы 

![Рисунок 12 — Создание модели представления страницы](../../media/upload/531m00h45yiy5twkafz6cti3vc77w3w9.bmp)  


  2. Заполните свойства схемы: 
     * «Код» = «BpmSmsConditionalTransitionPropertiesPage»;
     * «Заголовок» = «Панель свойств перехода»;
     * «Родительский объект» = «CampaignConditionalSequenceFlowPropertiesPage».


  3. Добавьте локализуемые строки:


Для этого нажмите на ![Кнопка + Добавить.png](../../media/upload/gc8jd2f2ucjlrekxd22393fco5n63pm9.png) в блоке «Локализуемые строки» (см. рисунок 8), заполните свойство «Код» и «Значение». 

Код  |  Значение   
---|---  
BpmReactionModeCaption  |  Результат {0} шага?   
BpmReactionModeDefault  |  Передача участников независимо от их ответа   
BpmReactionModeWithCondition  |  Настройка ответов для передачи участников   
BpmIsTestSmsDelivered  |  Тестовое сообщение доставлено   
BpmIsErrorWhileReceiving  |  Ошибка при получении   
  
  4. Вставьте исходный код:


      
```javascript
define("BpmSmsConditionalTransitionPropertiesPage", ["BusinessRuleModule"], function(BusinessRuleModule) {
        return {
            /**
            * Атрибуты схемы. 
            */
            attributes: {
                /* Пользователькое перечисление. */
                "BpmReactionModeEnum": {
                    dataValueType: this.BPMSoft.DataValueType.CUSTOM_OBJECT,
                    type: this.BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN,
                    value: {
                        Default: {
                            value: "0",
                            captionName: "Resources.Strings.BpmReactionModeDefault"
                            },
                        WithCondition: {
                            value: "1",
                            captionName: "Resources.Strings.BpmReactionModeWithCondition"
                            }
                        }
                    },
                /* Тип ответа. */
                "BpmReactionMode": {
                    "dataValueType": this.BPMSoft.DataValueType.LOOKUP,
                    "type": this.BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN,
                    "isRequired": true
                    },
                /* Логическое значение доставки сообщения. */
                "IsSmsDelivered": {
                    "dataValueType": this.BPMSoft.DataValueType.BOOLEAN,
                    "type": this.BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN
                    },
                /* Логическое значение ошибки при получении смс. */
                "IsErrorWhileReceiving": {
                    "dataValueType": this.BPMSoft.DataValueType.BOOLEAN,
                    "type": this.BPMSoft.ViewModelColumnType.VIRTUAL_COLUMN
                    }
                },
            /**
            * Бизнес-правила схемы. 
            */
            rules:
            {
                "ReactionConditionDecision": {
                    "BindReactionConditionDecisionRequiredToReactionMode": {
                        "ruleType": BusinessRuleModule.enums.RuleType.BINDPARAMETER,
                        "property": BusinessRuleModule.enums.Property.REQUIRED,
                        "conditions": [{
                                "leftExpression": {
                                    "type": BusinessRuleModule.enums.ValueType.ATTRIBUTE,
                                    "attribute": "BpmReactionMode"
                                    },
                                "comparisonType": this.BPMSoft.ComparisonType.EQUAL,
                                "rightExpression": {
                                    "type": BusinessRuleModule.enums.ValueType.CONSTANT,
                                    "value": "1"
                                    }
                                }]
                        }
                    }
                },
            /**
            * Методы схемы. 
            */
            methods: {
                /**
                * Формирование конфигурационного объекта на основании справочника "Статус отправки СМС".
                */
                getResponseConfig: function() {
                    return {
                        "IsSmsDelivered": " b94ef797-d8db-466b-bc12-94ce1d3881ba",
                        "IsErrorWhileReceiving": "770d935b-4c26-4747-b1b3-12fbe562cceb"
                        };
                    },
                
                /**
                * Привязка событий изменения значений.
                */
                subscribeEvents: function() {
                    this.callParent(arguments);
                    /* Привязка обработчика к событию изменения значения атрибута "BpmReactionMode" */
                    this.on("change:BpmReactionMode", this.onReactionModeLookupChanged, this);
                    },
                
                /**
                * Метод-обработчик события изменения атрибута "BpmReactionMode".
                */
                onReactionModeLookupChanged: function() {
                    var reactionModeEnum = this.get("BpmReactionModeEnum");
                    var reactionMode = this.get("BpmReactionMode");
                    var decisionModeEnabled = (reactionMode && reactionMode.value === reactionModeEnum.WithCondition.value);
                    if (!decisionModeEnabled) {
                        this.set("ReactionConditionDecision", null);
                        }
                    },
                
                /**
                * Переопределение метода инициализации карточки.
                */
                initParameters: function(element) {
                    this.callParent(arguments);
                    var isResponseBasedStart = element.isResponseBasedStart;
                    this.initReactionMode(isResponseBasedStart);
                    this.initSmsResponses(element.smsResponseId);
                    },
                
                /**
                * Вспомогательный метод, обрезающий строку до указанной длины и добавляющий троеточие в конце.
                */
                cutString: function(strValue, strLength) {
                    var ellipsis = Ext.String.ellipsis(strValue.substring(strLength), 0);
                    return strValue.substring(0, strLength) + ellipsis;
                    },
                
                /**
                * Установка статуса "СМС доставлено".
                */
                initIsSmsDelivered: function(value) {
                    if (value === undefined) {
                        value = this.get("IsSmsDelivered");
                        }
                    this.set("IsSmsDelivered", value);
                    },
                
                /**
                * Установка статуса "Ошибка при получении".
                */
                initIsErrorWhileReceiving: function(value) {
                    if (value === undefined) {
                        var isErrorWhileReceiving = this.get("IsErrorWhileReceiving");
                        value = isErrorWhileReceiving;
                        }
                    this.set("IsErrorWhileReceiving", value);
                    },
                
                /**
                * Инициализирует отклики при открытии карточки.
                */
                initSmsResponses: function(responseIdsJson) {
                    if (!responseIdsJson) {
                        return;
                        }
                    var responseIds = JSON.parse(responseIdsJson);
                    var config = this.getResponseConfig();
                    BPMSoft.each(config, function(propValue, propName) {
                            if (responseIds.indexOf(propValue) > -1) {
                                this.set(propName, true);
                                }
                            }, this);
                    },
                
                /**
                * Инициализирует отклики при открытии карточки.
                */
                initReactionMode: function(value) {
                    var isDefault = !value;
                    this.setLookupValue(isDefault, "BpmReactionMode", "WithCondition", this);
                    },
                
                /**
                * Вспомогательный метод, извлекающий массив идентификаторов из входящего JSON параметра.
                */
                getIds: function(idsJson) {
                    if (idsJson) {
                        try {
                            var ids = JSON.parse(idsJson);
                            if (this.Ext.isArray(ids)) {
                                return ids;
                                }
                            } catch (error) {
                            return [];
                            }
                        }
                    return [];
                    },
                
                onPrepareReactionModeList: function(filter, list) {
                    this.prepareList("BpmReactionModeEnum", list, this);
                    },
                
                /**
                * Сохраняет значения откликов и настройку, добавлять условия откликов или нет.
                */
                saveValues: function() {
                    this.callParent(arguments);
                    var element = this.get("ProcessElement");
                    var isResponseBasedStart = this.getIsReactionModeWithConditions();
                    element.isResponseBasedStart = isResponseBasedStart;
                    element.smsResponseId = this.getSmsResponseId(isResponseBasedStart);
                    },
                
                /**
                * Получает сериализированные id выбранных откликов.
                */
                getSmsResponseId: function(isResponseActive) {
                    var responseIds = [];
                    if (isResponseActive) {
                        var config = this.getResponseConfig();
                        BPMSoft.each(config, function(propValue, propName) {
                                var attrValue = this.get(propName);
                                if (attrValue && propValue) {
                                    responseIds.push(propValue);
                                    }
                                }, this);
                        }
                    return JSON.stringify(responseIds);
                    },
                
                /**
                * Вспомогательные функции.
                */
                getLookupValue: function(parameterName) {
                    var value = this.get(parameterName);
                    return value ? value.value : null;
                    },
                
                getContextHelpCode: function() {
                    return "CampaignConditionalSequenceFlow";
                    },
                
                getIsReactionModeWithConditions: function() {
                    return this.isLookupValueEqual("BpmReactionMode", "1", this);
                    },
                
                getSourceElement: function() {
                    var flowElement = this.get("ProcessElement");
                    if (flowElement) {
                        return flowElement.findSourceElement();
                        }
                    return null;
                    },
                
                /**
                * Подставляет в текст название элемента, из которого выходит стрелка.
                */
                getQuestionCaption: function() {
                    var caption = this.get("Resources.Strings.BpmReactionModeCaption");
                    caption = this.Ext.String.format(caption, this.getSourceElement().getCaption());
                    return caption;
                    }
                },
            /* Конфигурация визуального отображения элементов на странице. */
            diff: /**SCHEMA_DIFF*/[
                /* Добавление нового контейнера на страницу. */
                {
                    "operation": "insert",
                    "name": "ReactionContainer",
                    "propertyName": "items",
                    "parentName": "ContentContainer",
                    "className": "BPMSoft.GridLayoutEdit",
                    "values":
                    {
                        "layout":
                        {
                            "column": 0,
                            "row": 2,
                            "colSpan": 24
                            },
                        "itemType": this.BPMSoft.ViewItemType.GRID_LAYOUT,
                        "items": []
                        }
                    },
                /* Добавление заголовка поля. */
                {
                    "operation": "insert",
                    "name": "ReactionModeLabel",
                    "parentName": "ReactionContainer",
                    "propertyName": "items",
                    "values":
                    {
                        "layout":
                        {
                            "column": 0,
                            "row": 0,
                            "colSpan": 24
                            },
                        "itemType": this.BPMSoft.ViewItemType.LABEL,
                        "caption":
                        {
                            "bindTo": "getQuestionCaption"
                            },
                        "classes":
                        {
                            "labelClass": ["t-title-label-proc"]
                            }
                        }
                    },
                /* Добавление списка откликов. */
                {
                    "operation": "insert",
                    "name": "BpmReactionMode",
                    "parentName": "ReactionContainer",
                    "propertyName": "items",
                    "values":
                    {
                        "contentType": this.BPMSoft.ContentType.ENUM,
                        "controlConfig":
                        {
                            "prepareList":
                            {
                                "bindTo": "onPrepareReactionModeList"
                                }
                            },
                        "isRequired": true,
                        "layout":
                        {
                            "column": 0,
                            "row": 1,
                            "colSpan": 24
                            },
                        "labelConfig":
                        {
                            "visible": false
                            },
                        "wrapClass": ["no-caption-control"]
                        }
                    },
                /* Добавление пользовательского элемента списка. */
                {
                    "operation": "insert",
                    "parentName": "ReactionContainer",
                    "propertyName": "items",
                    "name": "IsSmsDelivered",
                    "values":
                    {
                        "wrapClass": ["t-checkbox-control"],
                        "visible":
                        {
                            "bindTo": "BpmReactionMode",
                            "bindConfig":
                            {
                                converter: "getIsReactionModeWithConditions"
                                }
                            },
                        "caption":
                        {
                            "bindTo": "Resources.Strings.BpmIsSmsDelivered"
                            },
                        "layout":
                        {
                            "column": 0,
                            "row": 2,
                            "colSpan": 22
                            }
                        }
                    },
                /* Добавление пользовательского элемента списка. */
                {
                    "operation": "insert",
                    "parentName": "ReactionContainer",
                    "propertyName": "items",
                    "name": "IsErrorWhileReceiving",
                    "values":
                    {
                        "wrapClass": ["t-checkbox-control"],
                        "visible":
                        {
                            "bindTo": "BpmReactionMode",
                            "bindConfig":
                            {
                                converter: "getIsReactionModeWithConditions"
                                }
                            },
                        "caption":
                        {
                            "bindTo": "Resources.Strings.BpmIsErrorWhileReceiving"
                            },
                        "layout":
                        {
                            "column": 0,
                            "row": 3,
                            "colSpan": 22
                            }
                        }
                    }
                ]/**SCHEMA_DIFF*/
            };
        });
```

    
    

В методе **getResponseConfig** осуществляется формирование конфигурационного объекта на основании справочника «Статус отправки СМС» вместе с идентификаторами записей. При добавлении записей в справочник «Статус отправки СМС» на стенде необходимо заменить идентификаторы значений «IsSmsDelivered» и «IsErrorWhileReceiving».  


  5. Сохраните схему.


### Создать исполняемый элемент для перехода элемента кампании

Чтобы добавить функциональность, которая выполнит учет условия откликов по отправленной SMS-рассылке, создайте исполняемый элемент. 

  1. Из списка «Добавить» панели инструментов раздела «Конфигурация» выберите «Исходный код».
  2. Заполните свойства схемы: 
     * «Код» = «BpmSmsConditionalTransitionFlowElement»;
     * «Заголовок» = «Исполняемый элемент для пользовательского перехода».


  3. Вставьте исходный код:


      
```csharp
namespace BPMSoft.Configuration
{
    using System;
    using System.Collections.Generic;
    using System.Linq;
    using BPMSoft.Common;
    using BPMSoft.Core.DB;
    
    /// <summary>
    /// Пользовательский класс для перехода элемента кампании.
    /// </summary>
    public class BpmSmsConditionalTransitionFlowElement : ConditionalTransitionFlowElement
    {
        /// <summary>
        /// Текст сообщения.
        /// </summary>
        public string SmsText { get; set; }
        
        /// <summary>
        /// Номер телефона.
        /// </summary>
        public string PhoneNumber { get; set; }
        
        /// <summary>
        /// Отклики по рассылке.
        /// </summary>
        public IEnumerable<Guid> SmsResponses { get; set; }
        
        /// <summary>
        /// Получение откликов по рассылке.
        /// </summary>
        private void ExtendWithResponses() {
            TransitionQuery.CheckArgumentNull("TransitionQuery");
            if (SmsResponses.Any()) {
                Query responseSelect = GetSelectByParticipantResponses();
                TransitionQuery.And("BpmContactId").In(responseSelect);
                }
            }
        
        /// <summary>
        /// Получение откликов по номеру телефона и сообщению.
        /// </summary>
        private Query GetSelectByParticipantResponses() {
            var responseSelect = new Select(UserConnection)
            .Column("BpmContactId")
            .From("BpmSmsRecipient")
            .Where("BpmSmsText").IsEqual(Column.Parameter(SmsText))
            .And("BpmPhoneNumber").IsEqual(Column.Parameter(PhoneNumber))
            .And("BpmSmsResponseId")
            .In(Column.Parameters(SmsResponses)) as Select;
            responseSelect.SpecifyNoLockHints(true);
            return responseSelect;
            }
        
        /// <summary>
        /// Переопределение базового метода получения данных.
        /// </summary>
        protected override void CreateQuery() {
            base.CreateQuery();
            ExtendWithResponses();
            }
        }
    }
```

    
    

  4. Сохраните и опубликуйте схему.


### Реализовать серверную часть пользовательского перехода

Чтобы реализовать возможность сохранения базовых и пользовательских свойств элемента кампании, для него необходимо создать класс, взаимодействующий с серверной частью приложения. Класс должен быть наследником «CampaignSchemaElement» и переопределять методы ApplyMetaDataValue() и WriteMetaData(). 

  1. Из списка «Добавить» панели инструментов раздела «Конфигурация» выберите «Исходный код».
  2. Заполните свойства схемы: 
     * «Код» = «BpmSmsConditionalTransitionElement»;
     * «Заголовок» = «Класс сохранения базовых и пользовательских свойств элемента кампании».


  3. Вставьте исходный код:


Пример получения UserConnection 
      
```csharp
namespace BPMSoft.Configuration
{
    using System;
    using System.Collections.Generic;
    using System.Collections.ObjectModel;
    using System.Globalization;
    using System.Linq;
    using Newtonsoft.Json;
    using BPMSoft.Common;
    using BPMSoft.Core;
    using BPMSoft.Core.Campaign;
    using BPMSoft.Core.DB;
    using BPMSoft.Core.Process;
    
    /// <summary>
    /// Класс сохранения базовых и пользовательских свойств элемента кампании.
    /// </summary>
    [DesignModeProperty(Name = "SmsResponseId",
            UsageType = DesignModeUsageType.NotVisible, MetaPropertyName = SmsResponseIdPropertyName)]
    [DesignModeProperty(Name = "IsResponseBasedStart",
            UsageType = DesignModeUsageType.Advanced, MetaPropertyName = IsResponseBasedStartPropertyName)]
    public class BpmSmsConditionalTransitionElement : ConditionalSequenceFlowElement
    {
        
        private const string SmsResponseIdPropertyName = "SmsResponseId";
        private const string IsResponseBasedStartPropertyName = "IsResponseBasedStart";
        private string _smsResponseIdJson;
        
        /// <summary>
        /// Конструктор класса.
        /// </summary>
        public BpmSmsConditionalTransitionElement() {}
        
        /// <summary>
        /// Конструктор класса.
        /// </summary>
        public BpmSmsConditionalTransitionElement(BpmSmsConditionalTransitionElement source)
        : this(source, null, null) {}
        
        /// <summary>
        /// Конструктор класса.
        /// </summary>
        public BpmSmsConditionalTransitionElement(BpmSmsConditionalTransitionElement source,
            Dictionary<Guid, Guid> dictToRebind, Core.Campaign.CampaignSchema parentSchema)
        : base(source, dictToRebind, parentSchema) {
            IsResponseBasedStart = source.IsResponseBasedStart;
            _smsResponseIdJson = JsonConvert.SerializeObject(source.SmsResponseId);
            }
        
        /// <summary>
        /// Отклики.
        /// </summary>	
        private IEnumerable<Guid> Responses {
            get {
                return SmsResponseId;
                }
            }
        
        /// <summary>
        /// Отклики сообщения.
        /// </summary>	
        [MetaTypeProperty("{DC597899-B831-458A-A58E-FB43B1E266AC}")]
        public IEnumerable<Guid> SmsResponseId {
            get {
                return !string.IsNullOrWhiteSpace(_smsResponseIdJson)
                ? JsonConvert.DeserializeObject<IEnumerable<Guid>>(_smsResponseIdJson)
                : Enumerable.Empty<Guid>();
                }
            }
        
        /// <summary>
        /// Учитывать ли отклики.
        /// </summary>	       
        [MetaTypeProperty("{3FFA4EA0-62CC-49A8-91FF-4096AEC561F6}",
                IsExtraProperty = true, IsUserProperty = true)]
        public virtual bool IsResponseBasedStart {
            get;
            set;
            }
        
        /// <summary>
        /// Переопределенный метод получения значений.
        /// </summary>
        protected override void ApplyMetaDataValue(DataReader reader) {
            base.ApplyMetaDataValue(reader);
            switch (reader.CurrentName) {
                case SmsResponseIdPropertyName:
                _smsResponseIdJson = reader.GetValue<string>();
                break;
                case IsResponseBasedStartPropertyName:
                IsResponseBasedStart = reader.GetBoolValue();
                break;
                default:
                break;
                }
            }
        
        /// <summary>
        /// Переопределенный метод записи значений.
        /// </summary>
        public override void WriteMetaData(DataWriter writer) {
            base.WriteMetaData(writer);
            writer.WriteValue(IsResponseBasedStartPropertyName, IsResponseBasedStart, false);
            writer.WriteValue(SmsResponseIdPropertyName, _smsResponseIdJson, null);
            }
        
        /// <summary>
        /// Переопределенный метод клонирования.
        /// </summary>
        public override object Clone() {
            return new BpmSmsConditionalTransitionElement(this);
            }
        
        /// <summary>
        /// Переопределенный метод копирования.
        /// </summary>
        public override object Copy(Dictionary<Guid, Guid> dictToRebind, Core.Campaign.CampaignSchema parentSchema) {
            return new BpmSmsConditionalTransitionElement(this, dictToRebind, parentSchema);
            }
        
        /// <summary>
        /// Переопределяет фабричный метод по созданию исполняемого элемента.
        /// Возвращает элемент с типом BpmSmsConditionalTransitionFlowElement.
        /// </summary>
        public override ProcessFlowElement CreateProcessFlowElement(UserConnection userConnection) {
            var sourceElement = SourceRef as BpmSmsElement;
            var executableElement = new BpmSmsConditionalTransitionFlowElement {
                UserConnection = userConnection,
                SmsResponses = SmsResponseId,
                PhoneNumber = sourceElement.PhoneNumber,
                SmsText = sourceElement.SmsText
                };
            InitializeCampaignProcessFlowElement(executableElement);
            InitializeCampaignTransitionFlowElement(executableElement);
            InitializeConditionalTransitionFlowElement(executableElement);
            InitializeAudienceSchemaInfo(executableElement, userConnection);
            return executableElement;
            } 
        }  
    }
```

    
    

  4. Сохраните и опубликуйте схему.


### Реализовать логику работы перехода при изменении источника

  1. Из списка «Добавить» панели инструментов раздела «Конфигурация» выберите «Замещающая модель представления».
  2. Заполните свойства схемы: 
     * «Код» = «BpmSmsCampaignConnectorManager»;
     * «Заголовок» = «Логика работы перехода при изменении источника».


  3. Вставьте исходный код:


      
```javascript
define("BpmSmsCampaignConnectorManager", [], function() {
        /* Определение нового класса. */
        Ext.define("BPMSoft.BpmSmsCampaignConnectorManager", {
                /* Переопределение модуля CampaignConnectorManager. */
                override: "BPMSoft.CampaignConnectorManager",
                
                /* Добавление маппинга между схемой новой стрелки и пользовательским элементом кампании. */
                initMappingCollection: function() {
                    this.callParent(arguments);
                    this.connectorTypesMappingCollection.addIfNotExists("BpmSmsElementSchema",
                        "BPMSoft.BpmSmsConditionalTransitionSchema");
                    },
                
                /* Виртуальный метод для переопределения. Логика для процессинга стрелки перед ее подменой стрелкой с новым типом. */
                additionalBeforeChange: function(prevTransition, sourceItem, targetItem) {
                    /* Пользовательская логика. */
                    },
                
                /* Виртуальный метод для переопределения. Заполнение специфических полей созданной стрелки на основе предыдущей стрелки. */
                fillAdditionalProperties: function(prevElement, newElement) {
                    if (newElement.getTypeInfo().typeName === "BpmSmsConditionalTransitionSchema") {
                        // Переносим настроенные отклики, если предыдущая стрелка такого же типа
                        newElement.smsResponseId = prevElement.smsResponseId ? prevElement.smsResponseId : null;
                        // Так же переносим и настройку учета откликов
                        newElement.isResponseBasedStart = prevElement.isResponseBasedStart ? prevElement.isResponseBasedStart : false;
                        }
                    }
                });
        });
```

    
    

  4. Сохраните и опубликуйте схему.


### Подключить логику работы перехода

  1. Из списка «Добавить» панели инструментов раздела «Конфигурация» выберите «Замещающая модель представления».
  2. В поле «Родительский объект» схемы укажите «BootstrapModulesV2».
  3. Вставьте следующий код:


      
      1. /* В зависимости добавьте схему перехода и коннектор. */
```javascript
define("BootstrapModulesV2", ["BpmSmsCampaignConnectorManager", "BpmSmsConditionalTransitionSchema"], function() {});
```

    
    

_**Примечание**. При реализации данного примера рекомендуется создать отдельную схему объекта «СМС-рассылка». «Id» этого объекта будут содержать бъекты «BpmSmsElement» и «BpmSmsConditionalTransitionElement», а не поля «SmsText», «PhoneNumber». Исполняемый элемент «BpmSmsCampaignProcessElement» в методе Execute() должен содержать логику по добавлению контактов в аудиторию рассылки. Отдельный механизм (или несколько механизмов) должны выполнить отправку рассылки, а затем зафиксировать отклики участников. На основании этих откликов и будет выполнена работа стрелки по перемещению аудитории кампании на следующий шаг._

## Ресурсы

[Пакет с реализацией примера](https://educloud.omnichannel.ru/s/xjh1K0aOqO1dJno/download)  
[Пакет с реализацией примера пользовательского элемента кампании](https://educloud.omnichannel.ru/s/cnDgA4MJEiEuGCT/download)

## Связанные темы

- [Создание пользовательского элемента кампании](./sozdat-polzovatelskiy-element-kampanii.md) — базовый элемент кампании (например, «Отправить СМС»).
