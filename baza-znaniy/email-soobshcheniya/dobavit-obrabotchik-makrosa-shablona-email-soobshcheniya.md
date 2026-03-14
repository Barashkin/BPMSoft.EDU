---
title: "Добавление обработчика макроса шаблона email-сообщения"
description: "Реализация IMacrosInvokable и регистрация макроса в EmailTemplateMacros для подстановки в шаблонах."
keywords: [email, макрос, IMacrosInvokable, EmailTemplateMacros, шаблон]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Email-сообщения"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/email-soobshcheniya/dobavit-obrabotchik-makrosa-shablona-email-soobshcheniya/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Email-сообщения***

[↑ К оглавлению](../../INDEX.md)

# Добавление обработчика макроса шаблона email-сообщения

> **Назначение:** создание пользовательского макроса шаблона email (IMacrosInvokable) и его регистрация для подстановки значения в шаблонах сообщений.

В примере используется функциональность BPMSoft «Управление сервисом». 

В примере описано создание макроса шаблона email-сообщения, который будет возвращать строку «Строка для тестирования». 

Для реализации выполните следующие шаги: 

  1. Откройте конфигуратор.
  2. Выберите или создайте пакет, в котором будет реализована функциональность.
  3. Создайте схему исходного кода, нажав на кнопку «Добавить» и выбрав соответствующий пункт: 
     * Укажите заголовок – «Генератор строки»;
     * Код – «UsrStringMacrosGenerator».
  4. Добавьте исходный код: 
         
```csharp
namespace BPMSoft.Configuration
{
    using System;
    using BPMSoft.Core;
    // Класс обработчика макроса шаблона Email-сообщения.
    public class UsrStringMacrosGenerator : IMacrosInvokable
    {
        // Пользовательское соединение.
        public UserConnection UserConnection {
            get;
            set;
            }
        public readonly string MacrosValue = "Строка для тестирования";
        // Метод, возвращающий подставляемое значение.
        public string GetMacrosValue(object arguments) {
            return MacrosValue;
            }
        }
    }
```


  5. Сохраните и опубликуйте схему исходного кода.


Для правильной работы макроса его регистрируют в таблице «EmailTemplateMacros»:

```sql
-- Контекст: регистрация макроса для вызова из шаблона как #@Invoke.UsrStringMacrosGenerator#. Предусловия: запись @Invoke в EmailTemplateMacros.
INSERT INTO EmailTemplateMacros(Name, Parentid, ColumnPath)
VALUES (
    'UsrStringMacrosGenerator',
    (SELECT TOP 1 Id
        FROM EmailTemplateMacros
        WHERE Name = '@Invoke'),
    'BPMSoft.Configuration.UsrStringMacrosGenerator'
    )
```

    
    

После выполнения вышеуказанных шагов данный макрос будет доступен для использования в шаблонах Email-сообщений в справочнике «Шаблоны сообщений». Для этого в тексте шаблона вызовите макрос, добавив строку «#@Invoke.UsrStringMacrosGenerator#». После создания и отправки электронного сообщения вместо макроса будет подставлен результат его работы, в нашем случае – это «Строка для тестирования». 

## Связанные темы

- [Общие принципы работы c email-сообщениями](./obshchie-printsipy-raboty-c-email-soobshcheniyami.md) — макросы и шаблоны.
- [Добавление свойства для фильтрации email-сообщений](./dobavit-svoystvo-dlya-filtratsii-email-soobshcheniy.md) — фильтрация входящих.
- [Отправка email-сообщений](./otpravka-email-soobshcheniy.md) — отправка из кода.
- [Отправка email-сообщения с существующей учётной записи](./otpravit-email-soobshchenie-s-sushchestvuyushchey-uchetnoy-zapisi.md) — сценарий с текущим ящиком.
- [Отправка email-сообщения с явным указанием учётных данных](./otpravit-email-soobshchenie-s-yavnym-ukazaniem-uchetnykh-dannykh.md) — сценарий с учётными данными.
