---
title: "Отправка email-сообщений"
description: "Отправка email из кода: с текущей учётной записи или с явным указанием учётных данных."
keywords: [email, EmailMessage, EmailSender, IEmailClientFactory]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Email-сообщения"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/email-soobshcheniya/otpravka-email-soobshcheniy/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Email-сообщения***

[↑ К оглавлению](../../INDEX.md)

# Отправка email-сообщений

> **Назначение:** отправка email-сообщений не только через UI, но и из кода (бизнес-процессы, задание-сценарий): с использованием текущей учётной записи или с явным указанием учётных данных.

BPMSoft предоставляет возможность отправки email-сообщений не только через пользовательские инструменты, но и через инструменты разработки. Данная функциональность реализуется двумя способами: с использованием текущей учетной записи или явно указав учетные данные. Отправка email-сообщений осуществляется через бизнес-процессы, настройка которых включает элементы «Автогенерируемая страница» и «Задание-сценарий». 

Для отправки электронного сообщения с помощью существующей учетной записи, выполните следующие шаги: 

  1. Откройте конфигуратор.
  2. Нажмите на кнопку «Добавить» и выберите «Бизнес-процесс».
  3. Добавьте блок «Задание-сценарий» и настройте внутри конфиг отправляемого email-сообщения.


Пример конфига (контекст: формирование сообщения в задании-сценарии; предусловия: UserConnection, доступ к BPMSoft.Mail.Sender):

```csharp
var message = new BPMSoft.Mail.Sender.EmailMessage {
    // Email-адрес отправителя.
    From = "Sender@email.com",
    // Email-адреса получателей.
    To = new List<string>{ "first@recepient.co", "second@recepient.co"},
    // Копия (не обязательно).
    Cc = new List<string>{ "first@recepient.co", "second@recepient.co"},
    // Скрытая копия (не обязательно).
    Bcc = new List<string>{ "first@recepient.co", "second@recepient.co"},
    // Тема письма.
    Subject = "Message subject",
    // Тело письма.
    Body = "Body",
    // Приоритет, значения из перечисления BPMSoft.Mail.Sender.EmailPriority.
    Priority = BPMSoft.Mail.Sender.EmailPriority.Normal
    };
```

    
    

  4. Если необходимо добавить вложение, добавьте следующий код, использующий «BPMSoft.Mail.Sender.EmailAttachments»:

```csharp
// Контекст: добавление вложения к сообщению. Предусловия: message создан.
// Создание вложения.
var attachment = new BPMSoft.Mail.Sender.EmailAttachment {
    // Идентификатор вложения.
    Id = new Guid("844F0837-EAA0-4F40-B965-71F5DB9EAE6E"),
    // Имя вложения.
    Name = "attachName.txt",
    // Данные.
    Data = byteData
    };
// Добавление вложения в письмо.
message.Attachments.Add(attachment);
```

    
    

  5. Создайте экземпляры классов «EmailClientFactory» и «EmailSender».


```csharp
// Контекст: получение фабрики и отправителя. Предусловия: UserConnection.
var emailClientFactory = ClassFactory.Get<IEmailClientFactory>(new ConstructorArgument("userConnection", UserConnection));
var emailSender = ClassFactory.Get<IEmailSender>(
    new ConstructorArgument("emailClientFactory", emailClientFactory),
    new ConstructorArgument("userConnection", UserConnection));
```

  6. Вызовите метод «Send» класса «EmailSender» для отправки письма. Для игнорирования прав доступа при отправке задайте параметру `ignoreRights` значение `true`:

```csharp
emailSender.Send(message, ignoreRights);
```

    
    

## Отправка email-сообщения с указанием учетных данных

Для отправки электронного сообщения с указанием учетных данных, выполните следующие шаги: 

  1. Откройте конфигуратор.
  2. Нажмите на кнопку «Добавить» и выберите «Бизнес-процесс».
  3. Добавьте блок «Задание-сценарий» и настройте внутри конфиг отправляемого email-сообщения. Используйте класс EmailClientFactory и EmailContract, как в примере ниже:


```csharp
// Контекст: отправка с явными учётными данными. Предусловия: UserConnection.
var emailClientFactory = ClassFactory.Get<IEmailClientFactory>(
    new ConstructorArgument("userConnection", UserConnection));

var emailSender = ClassFactory.Get<IEmailSender>(
    new ConstructorArgument("emailClientFactory", emailClientFactory),
    new ConstructorArgument("userConnection", UserConnection));

var credentialConfig = new EmailContract.DTO.Credentials {
    // Имя или IP-адрес сервера исходящей почты.
    // Номер порта должен быть целочисленным значением.
    ServiceUrl = "mail service host",
    // Может быть пустым для некоторых протоколов.
    Port = "Port",
    // Использовать протокол SSL для шифрования подключения.
    UseSsl = false,
    // Имя пользователя почтового ящика.
    UserName = "EmailUserName",
    // Пароль пользователя почтового ящика.
    Password = "UserPassword",
    // Тип почтового сервера (Exchange либо IMAP/SMTP).
    // Для Exchange - значение EmailDomain.IntegrationConsts.ExchangeMailServerTypeId
    // Для IMAP/SMTP – значение EmailDomain.IntegrationConsts.ImapMailServerTypeId
    ServerTypeId = EmailDomain.IntegrationConsts.ExchangeMailServerTypeId,
    // Почтовый ящик отправителя.
    SenderEmailAddress = "sender@test.com"
    };
```

    
    

  4. Если необходимо добавить вложение, добавьте следующий код, использующий «EmailContract.DTO.Attachment».


      
```csharp
// Создание вложения для отправки с учётными данными.
var attachment = new EmailContract.DTO.Attachment {
    Name = "FileName",
    Id = "844F0837-EAA0-4F40-B965-71F5DB9EAE6E"
    };
// Установка данных для вложения.
attachment.SetData(byteData);
// Добавление вложения в письмо.
message.Attachments.Add(attachment);
```

    
    

  5. Создайте экземпляры классов «EmailClientFactory» и «EmailSender».


      
```javascript
var emailClientFactory = ClassFactory.Get<IEmailClientFactory>(new ConstructorArgument("userConnection", UserConnection));
var emailSender = ClassFactory.Get<IEmailSender>(
    new ConstructorArgument("emailClientFactory", emailClientFactory),
    new ConstructorArgument("userConnection", UserConnection));
```

    
    

  6. Вызовите метод «Send» класса «EmailSender» для отправки письма.


      
```csharp
// Результат: письмо отправлено через указанный почтовый ящик. ignoreRights — для игнорирования прав доступа.
emailSender.Send(message, credentialConfig, ignoreRights);
```

    
    

## Связанные темы

- [Общие принципы работы c email-сообщениями](./obshchie-printsipy-raboty-c-email-soobshcheniyami.md) — идентификаторы, фильтрация, цепочки.
- [Добавление свойства для фильтрации email-сообщений](./dobavit-svoystvo-dlya-filtratsii-email-soobshcheniy.md) — пользовательская фильтрация.
- [Добавление обработчика макроса шаблона email-сообщения](./dobavit-obrabotchik-makrosa-shablona-email-soobshcheniya.md) — макросы в шаблонах.
- [Отправка email-сообщения с существующей учётной записи](./otpravit-email-soobshchenie-s-sushchestvuyushchey-uchetnoy-zapisi.md) — сценарий с текущим ящиком.
- [Отправка email-сообщения с явным указанием учётных данных](./otpravit-email-soobshchenie-s-yavnym-ukazaniem-uchetnykh-dannykh.md) — сценарий с явными учётными данными.
