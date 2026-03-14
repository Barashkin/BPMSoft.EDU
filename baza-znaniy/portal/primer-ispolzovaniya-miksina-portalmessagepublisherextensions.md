---
title: "Пример использования миксина PortalMessagePublisherExtensions"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/portal/primer-ispolzovaniya-miksina-portalmessagepublisherextensions/?version=1.9"
level: medium
indexed_for_agents: true
section: "Портал"
---
*[База знаний](../../INDEX.md) \| **Портал***


[↑ К оглавлению](../../INDEX.md)

# Пример использования миксина PortalMessagePublisherExtensions

> **Назначение:** добавление портальной вкладки и канала в SectionActionsDashboard с помощью миксина PortalMessagePublisherExtensions.

Ниже приведён пример использования миксина PortalMessagePublisherExtensions с использованием метода extendTabsConfig для добавления портальной вкладки PortalMessageTab и метода extendSectionPublishers для добавления портального канала Portal. 

Код предназначен для замещения объекта **SectionActionsDashboard**. Также в модуле необходимо добавить изображение с иконкой «Портала» (Рисунок 1). 

Рисунок 1 — Свойства изображения с иконкой «Портала»

![Рисунок 1 — Свойства изображения с иконкой «Портала»](../../media/upload/qszl57ebz8mg7aj2q5q8lypu8isa8p7r.png)

```javascript
// Контекст: замещение SectionActionsDashboard для добавления вкладки PortalMessageTab и канала Portal. Предусловия: пакет PortalMessagePublisher, изображение иконки.
define("SectionActionsDashboard", ["PortalMessagePublisherExtensions"], function() { 
        return { 
            mixins: { 
                /** 
                * @class PortalMessagePublisherExtensions extends tabs and publishers configs. 
                */ 
                PortalMessagePublisherExtensions: "BPMSoft.PortalMessagePublisherExtensions" 
                }, 
            methods: { 
                /** 
                * @inheritdoc BPMSoft.SectionActionsDashboard#getExtendedConfig 
                * @overridden 
                */ 
                getExtendedConfig: function() { 
                    // Получение объекта конфигурации вкладок из родительского метода. 
                    var config = this.callParent(arguments); 
                    // Вызов метода миксина, добавление конфигурации портальной вкладки. 
                    this.mixins.PortalMessagePublisherExtensions.extendTabsConfig.call(this, config) 
                    // Возвращение расширенного объекта конфигурации. 
                    return config; 
                    }, 
                
                /** 
                * @inheritdoc BPMSoft.SectionActionsDashboard#getSectionPublishers 
                * @overridden 
                */ 
                getSectionPublishers: function() { 
                    // Получение коллекции издателей сообщений из родительского метода. 
                    var publishers = this.callParent(arguments); 
                    // Вызов метода миксина, добавление портального канала. 
                    this.mixins.PortalMessagePublisherExtensions.extendSectionPublishers.call(this, publishers); 
                    // Возвращение расширенной коллекции издателей сообщений. 
                    return publishers; 
                    } 
                }, 
            diff: /**SCHEMA_DIFF*/[ 
                { 
                    "operation": "insert", 
                    "name": "PortalMessageTab", 
                    "parentName": "Tabs", 
                    "propertyName": "tabs", 
                    "values": { 
                        "items": [] 
                        } 
                    }, 
                { 
                    "operation": "insert", 
                    "name": "PortalMessageTabContainer", 
                    "parentName": "PortalMessageTab", 
                    "propertyName": "items", 
                    "values": { 
                        "itemType": this.BPMSoft.ViewItemType.CONTAINER, 
                        "classes": { 
                            "wrapClassName": ["portal-message-content"] 
                            }, 
                        "items": [] 
                        } 
                    }, 
                { 
                    "operation": "insert", 
                    "name": "PortalMessageModule", 
                    "parentName": "PortalMessageTab", 
                    "propertyName": "items", 
                    "values": { 
                        "classes": { 
                            "wrapClassName": ["portal-message-module", "message-module"] 
                            }, 
                        "itemType": this.BPMSoft.ViewItemType.MODULE, 
                        "moduleName": "PortalMessagePublisherModule", 
                        "afterrender": { 
                            "bindTo": "onMessageModuleRendered" 
                            }, 
                        "afterrerender": { 
                            "bindTo": "onMessageModuleRendered" 
                            } 
                        } 
                    } 
                ]/**SCHEMA_DIFF*/ 
            }; 
        });
```

    
    

В результате на страницах, где используется модуль **SectionActionsDashboard** , появится вкладка для портальных сообщений. 

Рисунок 2 — Вкладка «Портал» на странице контакта 

![Рисунок 2 — Вкладка «Портал» на странице контакта](../../media/upload/v2lyhmk263ic6cjykru8l49hjhq8m7ef.png)  


## Связанные темы

- [Миксин PortalMessagePublisherExtensions](./miksin-portalmessagepublisherextensions.md) — описание методов миксина.
