---
title: "Свойство messages"
description: "Обмен данными между модулями через свойство messages: режимы, направления, публикация и подписка."
keywords: [messages, sandbox, MessageMode, MessageDirectionType, publish, subscribe]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Схемы"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/skhemy/svoystvo-messages/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Схемы***

[↑ К оглавлению](../../INDEX.md)

# Свойство messages

> **Назначение:** свойство messages задаёт обмен данными между модулями. Режим задаётся перечислением BPMSoft.MessageMode; в подписке и отправке можно указывать теги для фильтрации.

## Режимы и направления

**Режим (mode):**

| Режим | Описание | Значение |
|-------|----------|----------|
| Адресное | Сообщение принимает только последний подписчик | BPMSoft.MessageMode.PTP |
| Широковещательное | Все подписчики получают сообщение | BPMSoft.MessageMode.BROADCAST |

**Направление (direction):**

| Направление | Описание | Значение |
|-------------|----------|----------|
| Публикация | Исходящее сообщение в Sandbox | BPMSoft.MessageDirectionType.PUBLISH |
| Подписка | Входящее сообщение | BPMSoft.MessageDirectionType.SUBSCRIBE |
| Двунаправленное | Публикация и подписка в рамках одной иерархии; в иерархии наследования недопустимо одно имя с разным направлением | BPMSoft.MessageDirectionType.BIDIRECTIONAL |

См. [Sandbox](../sandbox/sandbox.md) по двунаправленным сообщениям.

## Публикация сообщения

Объявление с направлением «публикация»:

```javascript
messages: {
    "GetColumnsValues": {
        mode: this.BPMSoft.MessageMode.PTP,
        direction: this.BPMSoft.MessageDirectionType.PUBLISH
    }
}
```

Публикация через **sandbox.publish()**. Массив тегов (key) должен совпадать с массивом при подписке, иначе подписчики не получат сообщение.

```javascript
getColumnsValues: function(argument) {
    return this.sandbox.publish("GetColumnsValues", argument, ["key"]);
}
```

## Подписка на сообщение

Объявление с направлением «подписка»:

```javascript
messages: {
    "GetColumnsValues": {
        mode: this.BPMSoft.MessageMode.PTP,
        direction: this.BPMSoft.MessageDirectionType.SUBSCRIBE
    }
}
```

Подписка через **sandbox.subscribe()**. Теги при подписке должны совпадать с тегами при публикации.

```javascript
this.sandbox.subscribe("GetColumnsValues", this.messageHandler, context, ["key"]);
```

В адресном режиме (PTP) обработчик может возвращать значение — оно будет результатом публикации. В широковещательном режиме обработчик не должен возвращать значение.

## Связанные темы

- [Клиентская схема](./klientskaya-skhema.md)
- [Массив модификаций diff](./massiv-modifikatsiy-diff.md)
- [Пример использования свойства diff](./primer-ispolzovaniya-svoystva-diff.md)
- [Переопределить метод миксина](./pereopredelit-metod-miksina.md)
- [Пример использования механизма alias при многократном замещении схемы](./primer-ispolzovaniya-mekhanizma-alias-pri-mnogokratnom-zameshchenii-skhemy.md)
- [Примеры объявления методов](./primery-obyavleniya-metodov.md)
- [Бизнес-правила в клиентской схеме](./svoystva-rules-i-businessrules-.md)
- [Свойство attributes](./svoystvo-attributes.md)
- [Sandbox](../sandbox/sandbox.md)
