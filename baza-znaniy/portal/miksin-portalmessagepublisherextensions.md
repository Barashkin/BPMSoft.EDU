---
title: "Миксин PortalMessagePublisherExtensions"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/portal/miksin-portalmessagepublisherextensions/?version=1.9"
level: medium
indexed_for_agents: true
section: "Портал"
---
*[База знаний](../../INDEX.md) \| **Портал***


[↑ К оглавлению](../../INDEX.md)

# Миксин PortalMessagePublisherExtensions

> **Назначение:** расширение SectionActionsDashboard — добавление вкладки PortalMessageTab и портального канала Portal для отображения портальных сообщений.

**PortalMessagePublisherExtensions** \- это миксин, который добавляет дополнительную функциональность схеме SectionActionsDashboard. Он расширяет объект контейнера вкладок SectionActionsDashboard путем добавления к ней новой вкладки - PortalMessageTab, содержащей в себе канал портальных сообщений Portal. Реализация миксина содержится в пакете PortalMessagePublisher. 

## Методы

### extendTabsConfig(config) : Object

Отвечает за расширение контейнера вкладок SectionActionsDashboard и добавления в него нового элемента - вкладки портальных сообщений PortalMessageTab. 

Принимаемое значение - исходный объект контейнера вкладок, являющийся списком конфигураций для каждой из добавленных вкладок. 

Пример объекта конфигурации вкладки:

```javascript
TelegramMessageTab: {
	Align: "right",
        3. 	Id: "Telegram-message-tab-645170ab-c67a-4dcc-9def-c0e5236bdfe0",
        4. 	ImageSrc: "https://bpmsoft.ru/0/img/source-code/SectionActionsDashboard/TelegramMessageTabImage",
        5. 	MarkerValue: "Telegram-message-tab",
        6. 	Tag: Telegram,
        7. 	Visible: true
}
```

    
    

Возвращаемое значение — модифицированный объект контейнера вкладок SectionActionsDashboard. 

Таблица 1 — Входные параметры и результирующий объект 

Параметр config  |  Результирующий объект   
---|---  
{  
// Путь до иконки вкладки  
"ImageSrc",  
  
// Значение атрибута data-marker-value  
"MarkerValue",  
  
// Расположение вкладки внутри контейнера  
"Align",  
  
// Значение атрибута data-tag  
"Tag",  
  
// Видимость вкладки  
"Visible"  
}  |  Объект конфигурации вкладок SectionActionsDashboard   
  
### extendSectionPublishers(publishers) : Array

Отвечает за добавление портального канала (Portal) в коллекцию издателей сообщений. 

Возвращаемое значение - модифицированная коллекция издателей сообщений (Array). 

Таблица 2 — Параметры метода 

Параметр  |  Описание параметра   
---|---  
publishers (Array)  |  Коллекция издателей сообщений   
  
## Связанные темы

- [Пример использования миксина PortalMessagePublisherExtensions](./primer-ispolzovaniya-miksina-portalmessagepublisherextensions.md) — добавление вкладки и канала.
