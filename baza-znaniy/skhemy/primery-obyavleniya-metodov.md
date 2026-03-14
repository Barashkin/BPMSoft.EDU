---
title: "Примеры объявления методов"
description: "Замещение существующего метода с вызовом callParent и объявление нового метода в клиентской схеме."
keywords: [methods, callParent, замещение метода]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Схемы"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/skhemy/primery-obyavleniya-metodov/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Схемы***

[↑ К оглавлению](../../INDEX.md)

# Примеры объявления методов

> **Назначение:** показать объявление двух методов — замещение существующего с сохранением базовой реализации через callParent(arguments) и добавление нового метода.

При замещении уже существующего метода есть возможность вызова базовой реализации данного метода. Это необходимо в случае, если требуется сохранить родительскую логику и добавить необходимые изменения. Для этого в методе определите вызов базовой реализации с помощью метода **this.callParent(arguments)**. 

### Замещение метода

```javascript
// Контекст: замещение getActions с добавлением пункта меню.
// Предусловия: замещающая модель представления страницы (например, сотрудников).

getActions: function() {
    let actionMenuItems = this.callParent(arguments);
    actionMenuItems.addItem(this.getButtonMenuItem({
        "Caption": "SomeCaption",
        "Click": { bindTo: "newMethod" },
        "Enabled": true
    }));
    return actionMenuItems;
},

// Результат: в меню действий появляется новый пункт, вызывающий newMethod.
```

### Объявление нового метода

```javascript
newMethod: function() {
    console.log("This is completely new Method!");
    BPMSoft.showConfirmation("This is completely new Method!");
}
```

    
    

  


Результат добавления метода на замещающую модель представления страницы раздела сотрудников представлен на рисунках 1 и 2. 

Рисунок 1 — Результат выполнения примера 

![Рисунок 1 — Результат выполнения примера](../../media/upload/ckna2wi79z0wlmpgh8zhx6wpok59vtb9.png)  


Рисунок 2 — Результат выполнения примера 

![Рисунок 2 — Результат выполнения примера](../../media/upload/a3bnzqllhbeczok3zxjwfl4j8wvhwa1u.png)

## Связанные темы

- [Клиентская схема](./klientskaya-skhema.md)
- [Массив модификаций diff](./massiv-modifikatsiy-diff.md)
- [Пример использования свойства diff](./primer-ispolzovaniya-svoystva-diff.md)
- [Переопределить метод миксина](./pereopredelit-metod-miksina.md)
- [Пример использования механизма alias при многократном замещении схемы](./primer-ispolzovaniya-mekhanizma-alias-pri-mnogokratnom-zameshchenii-skhemy.md)
- [Бизнес-правила в клиентской схеме](./svoystva-rules-i-businessrules-.md)
- [Свойство attributes](./svoystvo-attributes.md)
- [Свойство messages](./svoystvo-messages.md)
