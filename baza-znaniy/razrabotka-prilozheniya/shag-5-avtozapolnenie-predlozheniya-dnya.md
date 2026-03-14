---
title: "Шаг 5. Автозаполнение предложения дня"
description: "Бизнес-процесс наполнения детали продуктами, WebSocket-уведомление через ClientMessageBridge и действие на странице (ProcessModuleUtilities)."
keywords: [бизнес-процесс, WebSocket, ClientMessageBridge, ProcessModuleUtilities, Sandbox]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Разработка приложения"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/razrabotka-prilozheniya/shag-5-avtozapolnenie-predlozheniya-dnya/?version=1.9"
---

*[База знаний](../../INDEX.md) \| [Разработка приложения](../razrabotka-prilozheniya.md)*

[↑ К оглавлению](../../INDEX.md)

# Шаг 5. Автозаполнение предложения дня

> **Назначение:** реализовать автоматическое наполнение детали «Продукт в предложении дня» продуктами по категории предложения: бизнес-процесс, маршрутизация WebSocket через ClientMessageBridge и кнопка на странице с подпиской на сообщение.

Предыдущий шаг: [Шаг 4. Валидация данных](./shag-4-validatsiya-dannykh.md).

## Задача

Реализовать автоматическое наполнение детали «Продукт в предложении дня» продуктами, соответствующими категории текущего предложения. Решение состоит из трёх частей:

1. **Бизнес-процесс** — low-code логика выборки и создания записей.
2. **Замещающая модель `ClientMessageBridge`** — маршрутизация WebSocket-сообщений на клиент.
3. **Действие на странице** — кнопка запуска процесса и подписка на уведомление о завершении.

## Часть 1: Бизнес-процесс

### Алгоритм

1. Считать количество продуктов с категорией, равной категории предложения дня.
2. Если продуктов нет → завершить процесс.
3. Иначе в цикле создать записи `BpmProductInDeal` (количество = системная настройка `BpmProductCountInProductDayOffer`).
4. По завершении отправить WebSocket-сообщение `CompleteDeal` для обновления UI.

### Параметры процесса

| Название | Код | Тип | Направление |
|----------|-----|-----|-------------|
| Ид. категории товара | `ProcessBpmProductCategoryIdParameter` | Guid | Входящий |
| Ид. предложения дня | `ProcessBpmDealIdParameter` | Guid | Входящий |
| Количество из настройки | `ProcessProductCountFromSysSettings` | int | Двунаправленный |
| Счётчик созданных | `ProcessCreatedProductInDealCount` | int | Двунаправленный |
| Количество продуктов в системе | `ProcessProductCountFromSystem` | int | Двунаправленный |

Значения `ProcessProductCountFromSysSettings` и `ProcessProductCountFromSystem` устанавливаются формулами:
- `ProcessProductCountFromSysSettings` = значение `SysSettings.GetValue("BpmProductCountInProductDayOffer")`
- `ProcessProductCountFromSystem` = результат элемента «Читать данные» (количество записей `BpmProduct` с фильтром по категории)

### Элементы процесса

| Элемент | Назначение |
|---------|-----------|
| **Читать данные** | Запрос к `BpmProduct` с фильтром `BpmProductCategory = ProcessBpmProductCategoryIdParameter`, результат — количество записей → `ProcessProductCountFromSystem` |
| **Исключающее «или» (1)** | Ветвление: `ProcessProductCountFromSystem > 0` → продолжить, иначе → завершить |
| **Исключающее «или» (2)** | Цикл: `ProcessCreatedProductInDealCount <= ProcessProductCountFromSysSettings` → добавить запись |
| **Добавить данные** | Создание записи `BpmProductInDeal` со ссылкой на случайный продукт из выборки и текущее предложение |
| **Формула** | `ProcessCreatedProductInDealCount = ProcessCreatedProductInDealCount + 1` |
| **Исключающее «или» (3)** | Проверка: все записи созданы → задание-сценарий, иначе → обратно к ветвлению (2) |
| **Задание-сценарий** | Отправка WebSocket-уведомления клиенту |

### Задание-сценарий (C#)

```csharp
// Контекст: отправка WebSocket-сообщения клиенту по завершении процесса.
// Предусловия: процесс BpmCompleteOfferLowCodeProcess, UserConnection в контексте процесса.

BPMSoft.Configuration.MsgChannelUtilities
    .PostMessage(UserConnection, "CompleteDeal", "");
return true;

// Результат: сообщение "CompleteDeal" доставляется в браузер текущего пользователя; ClientMessageBridge транслирует его в Sandbox.
```

Метод `MsgChannelUtilities.PostMessage` отправляет сообщение через WebSocket-канал текущему пользователю. На клиенте сообщение принимается через `ClientMessageBridge`.

Сохранить и опубликовать процесс (имя: `BpmCompleteOfferLowCodeProcess`).

## Часть 2: Замещающая модель ClientMessageBridge

Для маршрутизации WebSocket-сообщения `CompleteDeal` от сервера к клиентским модулям необходимо зарегистрировать его в `ClientMessageBridge`.

Создать замещающий клиентский модуль `ClientMessageBridge` в своём пакете:

```javascript
// Контекст: регистрация WebSocket-сообщения для публикации в Sandbox.
// Предусловия: пакет с клиентскими схемами, модуль ClientMessageBridge создаётся как замещение.

define("ClientMessageBridge", ["ConfigurationConstants"],
    function(ConfigurationConstants) {
        return {
            messages: {
                "CompleteDeal": {
                    "mode": BPMSoft.MessageMode.BROADCAST,
                    "direction": BPMSoft.MessageDirectionType.PUBLISH
                }
            },
            methods: {
                init: function() {
                    this.callParent(arguments);
                    this.addMessageConfig({
                        sender: "CompleteDeal",
                        messageName: "CompleteDeal"
                    });
                }
            }
        };
    });
```

`addMessageConfig` регистрирует маппинг: при получении WebSocket-сообщения с `sender: "CompleteDeal"` модуль публикует Sandbox-сообщение `"CompleteDeal"` в режиме `BROADCAST`.

Подробнее: [WebSocket](../peredacha-soobshcheniy/websocket.md).

## Часть 3: Действие на странице предложения дня

На карточке `BpmDealsOfDayPage` добавить:
- Подписку на сообщение `CompleteDeal` для обновления детали
- Пользовательское действие «Наполнить предложение» для запуска процесса

```javascript
// Контекст: фрагмент BpmDealsOfDayPage — подписка на CompleteDeal и запуск процесса.
// Предусловия: ProcessModuleUtilities, процесс BpmCompleteOfferLowCodeProcess, деталь BpmProductInDeal в details.

define("BpmDealsOfDayPage", ["ProcessModuleUtilities"], function(ProcessModuleUtilities) {
    return {
        entitySchemaName: "BpmDealsOfDay",
        messages: {
            "CompleteDeal": {
                "mode": BPMSoft.MessageMode.BROADCAST,
                "direction": BPMSoft.MessageDirectionType.SUBSCRIBE
            }
        },
        // ... attributes, modules, details (BpmProductInDeal, Files), businessRules ...
        methods: {
            init: function() {
                this.callParent(arguments);
                this.sandbox.subscribe("CompleteDeal", this.updateProducts, this);
            },

            updateProducts: function() {
                this.updateDetail({detail: "BpmProductInDeal", reloadAll: true});
            },

            getActions: function() {
                var actionMenuItems = this.callParent(arguments);
                actionMenuItems.addItem(this.getButtonMenuItem({
                    "Caption": {bindTo: "Resources.Strings.BpmActionButtonCompleteOffer"},
                    "Click": {bindTo: "completeTheDeal"},
                    "Enabled": true
                }));
                return actionMenuItems;
            },

            completeTheDeal: function() {
                var args = {
                    sysProcessName: "BpmCompleteOfferLowCodeProcess",
                    parameters: {
                        ProcessBpmProductCategoryIdParameter: this.get("BpmProductCategory").value,
                        ProcessBpmDealIdParameter: this.get("Id")
                    }
                };
                ProcessModuleUtilities.executeProcess(args);
            }
        },
        // dataModels, diff ...
    };
});
```

### Ключевые моменты

- **`ProcessModuleUtilities.executeProcess(args)`** — утилитный метод для запуска бизнес-процесса с передачей параметров. Под капотом выполняет POST-запрос к `ProcessEngineService.svc`.
- **`this.sandbox.subscribe("CompleteDeal", ...)`** — подписка на Sandbox-сообщение. Когда процесс завершается и отправляет WebSocket-сообщение, `ClientMessageBridge` транслирует его в Sandbox, и метод `updateProducts` перезагружает деталь.
- **`getActions()`** — переопределение базового метода `BasePageV2` для добавления пользовательского пункта в меню «Действия» карточки.
- Добавить локализуемую строку `BpmActionButtonCompleteOffer` с текстом действия.

## Следующий шаг

- [Шаг 6. Создание веб-сервиса](./shag-6-sozdanie-veb-servisa.md)

## Связанные темы

- [Настройка процессов](../nastroyka-protsessov.md) — дизайнер процессов.
- [Передача сообщений через WebSocket](../peredacha-soobshcheniy/websocket.md) — WebSocket и ClientMessageBridge.
- [Шаг 4. Валидация данных](shag-4-validatsiya-dannykh.md) — предыдущий шаг.
- [Шаг 6. Создание веб-сервиса](shag-6-sozdanie-veb-servisa.md) — следующий шаг.
