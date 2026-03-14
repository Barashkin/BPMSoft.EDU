---
title: "Добавление свойства для фильтрации email-сообщений"
description: "Реализация IHeaderPropertyHandler для анализа заголовка (например, No-reply) и обработки как черный список."
keywords: [email, фильтрация, IHeaderPropertyHandler, черный список]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Email-сообщения"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/email-soobshcheniya/dobavit-svoystvo-dlya-filtratsii-email-soobshcheniy/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Email-сообщения***

[↑ К оглавлению](../../INDEX.md)

# Добавление свойства для фильтрации email-сообщений

> **Назначение:** добавление пользовательского свойства (например, «No-reply») для анализа входящих email и обработки по правилам черного списка через интерфейс IHeaderPropertyHandler.

В примере используется функциональность BPMSoft «Управление сервисом». 

В примере добавляется свойство «No-reply» для анализа email-обращения. Если значение данного свойства – «Yes», оно должно быть обработано, как обращение из черного списка. 

Для реализации выполните следующие шаги: 

«IHeaderPropertyHandler» находится в пакете «JunkFilter», поэтому необходимо указать его в зависимостях используемого пакета. 

  1. Откройте конфигуратор.
  2. Выберите или создайте пакет, в котором будет реализована функциональность.
  3. Создайте схему исходного кода, нажав на кнопку «Добавить» и выбрав соответствующий пункт.
  4. Добавьте класс, который реализует интерфейс «IHeaderPropertyHandler».


```csharp
// Контекст: обработчик заголовка для фильтрации; при "Yes" письмо обрабатывается как из черного списка. Предусловия: пакет с зависимостью JunkFilter.
namespace BPMSoft.Configuration
{
    using System;
    public class NoreplyHandler: IHeaderPropertyHandler
    {
        public bool Check(object value) {
            return string.Equals(value.ToString(), "No", StringComparison.OrdinalIgnoreCase);
            }
        }
    }
```

    
    

  5. Сохраните и опубликуйте схему исходного кода.


Чтобы применить новый фильтр, создайте в справочнике «Управление свойствами заголовков Email» новое свойство «No-reply». В качестве обработчика «handler» укажите созданный по шагам выше класс. 

После применения фильтра при получении письма, в котором есть свойство «No-Reply» со значением «Yes», обращение не будет создано, если включена системная настройка «Создавать обращения по нежелательным письмам», иначе оно будет создано со статусом, который стоит в системной настройке «Состояние нежелательных обращений по умолчанию», если она включена. 

## Связанные темы

- [Общие принципы работы c email-сообщениями](./obshchie-printsipy-raboty-c-email-soobshcheniyami.md) — фильтрация и справочники.
- [Добавление обработчика макроса шаблона email-сообщения](./dobavit-obrabotchik-makrosa-shablona-email-soobshcheniya.md) — макросы в шаблонах.
- [Отправка email-сообщений](./otpravka-email-soobshcheniy.md) — отправка из кода.
- [Отправка email-сообщения с существующей учётной записи](./otpravit-email-soobshchenie-s-sushchestvuyushchey-uchetnoy-zapisi.md) — сценарий с текущим ящиком.
- [Отправка email-сообщения с явным указанием учётных данных](./otpravit-email-soobshchenie-s-yavnym-ukazaniem-uchetnykh-dannykh.md) — сценарий с учётными данными.
