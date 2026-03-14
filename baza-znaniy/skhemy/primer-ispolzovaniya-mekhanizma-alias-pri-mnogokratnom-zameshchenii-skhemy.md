---
title: "Пример использования механизма alias при многократном замещении схемы"
description: "Переименование и фиксация положения элемента в diff через alias (excludeProperties, excludeOperations)."
keywords: [diff, alias, excludeProperties, excludeOperations]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Схемы"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/skhemy/primer-ispolzovaniya-mekhanizma-alias-pri-mnogokratnom-zameshchenii-skhemy/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Схемы***

[↑ К оглавлению](../../INDEX.md)

# Пример использования механизма alias при многократном замещении схемы

> **Назначение:** свойство alias в элементе массива diff связывает элемент со старым именем и ограничивает операции/свойства для последующих замещений (excludeProperties, excludeOperations).

Свойство «diff» содержит в себе объект с названием «NewObject» с перечнем своих свойств. В качества родительского объекта выбран объект с названием «BaseContainer». 

Пример 1. Изначальный вид объекта NewObject.
      
      1. diff: /**SCHEMA_DIFF*/ [{
        2. 	// Операция вставки.
        3. 	"operation": "insert",
        4. 	// Имя элемента-родителя, в который осуществляется вставка.
        5. 	"parentName": "BaseContainer",
        6. 	// Имя свойства элемента-родителя, с которым производится операция.
        7. 	"propertyName": "items",
        8. 	// Имя элемента.
        9. 	"name": "NewObject",
        10. 	// Объект значений свойств элемента.
        11. 	"values": {
        12. 		// Разметка.
        13. 		"layout": {
        14. 			// Номер колонки.
        15. 			"column": 0,
        16. 			// Номер строки.
        17. 			"row": 1,
        18. 			// Количество объединенных колонок.
        19. 			"colSpan": 24
```javascript
}
}
}] /**SCHEMA_DIFF*/
```

    
    

В примере необходимо переименовать (на «CustomName») и изменить положение объекта «NewObject», указав ему новый родительский объект «NewLocation». При этом необходимо закрепить его там так, чтобы последующие замещения не изменили его положения. Сделать это можно, используя конфигурационный объект **alias** элемента массива модификаций. См. [Массив модификаций diff](./massiv-modifikatsiy-diff.md).

В «alias» указывается старое название объекта, массив игнорируемых свойств и массив игнорируемых операций. 

Пример 2. Измененный объект.
      
      1. diff: /**SCHEMA_DIFF*/ [
```javascript
{
    // Операция вставки.
    "operation": "insert",
    // Имя элемента-родителя, в который осуществляется вставка.
    "parentName": "NewLocation",
    // Имя свойства элемента-родителя, с которым производится операция.
    "propertyName": "items",
    // Новое имя элемента.
    "name": "CustomName",
    // Объект значений свойств элемента.
    "values": {
        // Привязка к значению свойства или функции.
        "bindTo": "Name",
        // Разметка.
        "layout": {
            // Номер колонки.
            "column": 0,
            // Номер строки.
            "row": 0,
            // Количество объединенных колонок.
            "colSpan": 12
            }
        },
    
    // Конфигурационный объект alias.
    "alias": {
        // Старое имя элемента.
        "name": " NewObject",
        // Массив игнорируемых свойств пользовательского замещения.
        "excludeProperties": [ "layout" ],
        // Массив игнорируемых операций пользовательского замещения.
        "excludeOperations": [ "remove", "move" ]
        }
    }
] /**SCHEMA_DIFF*/
```

    
    

В данном примере в свойства **excludeProperties** и **excludeOperations** были добавлены значения «layout», «remove» и «move». Вследствие чего для всех наследников данного объекта будут запрещены операции удаления и изменения положения объекта и свойство отвечающее за положение объекта. 

## Связанные темы

- [Клиентская схема](./klientskaya-skhema.md)
- [Массив модификаций diff](./massiv-modifikatsiy-diff.md)
- [Пример использования свойства diff](./primer-ispolzovaniya-svoystva-diff.md)
- [Переопределить метод миксина](./pereopredelit-metod-miksina.md)
- [Примеры объявления методов](./primery-obyavleniya-metodov.md)
- [Бизнес-правила в клиентской схеме](./svoystva-rules-i-businessrules-.md)
- [Свойство attributes](./svoystvo-attributes.md)
- [Свойство messages](./svoystvo-messages.md)
