---
title: "Отправка email-сообщения с существующей учётной записи"
description: "Бизнес-процесс с автогенерируемой страницей для отправки email с выбранной учётной записи."
keywords: [email, бизнес-процесс, MailboxSyncSettings, EmailMessage]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Email-сообщения"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/email-soobshcheniya/otpravit-email-soobshchenie-s-sushchestvuyushchey-uchetnoy-zapisi/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Email-сообщения***

[↑ К оглавлению](../../INDEX.md)

# Отправка email-сообщения с существующей учётной записи

> **Назначение:** пример бизнес-процесса с автогенерируемой страницей для отправки email с существующей учётной записи (выбор ящика из справочника).

В примере показано, как создать бизнес-процесс по написанию и отправке email-сообщения с существующей учетной записи. 

Для создания бизнес-процесса, необходимо открыть конфигуратор и выполнить следующие шаги: 

  1. Настроить автогенерируемую страницу.
  2. Настроить логику страницы.


## Настройка автогенерируемой страницы

  1. Откройте конфигуратор и выберите (или создайте) необходимый пакет.
  2. Нажмите на кнопку «Добавить» и выберите «Бизнес-процесс».
  3. Введите заголовок бизнес-процесса – «Отправка Email сообщения с текущей учетной записи» и код бизнес-процесса – «UsrSendEmailFromExistingUserProcess».


Рисунок 1 – Параметры процесса 

![Screenshot_1.png](../../media/upload/8wy3ytkqb11q3hxdtfwg4mklfiodi36o.png)

  4. Добавьте элемент «Автогенерируемая страница», укажите название страницы – «Заполнение параметров Email». Остальные параметры остаются по умолчанию.


Рисунок 2 – Блок страницы 

![Screenshot_2.png](../../media/upload/z78tj1x7fckg6inwldpwvhxs41ulwq3l.png)

  5. Добавьте кнопку на автогенерируемую страницу, для этого нажмите на «+» напротив надписи «Кнопки», и заполните её параметры: 
     * Название – «Продолжить»;
     * Код – «ContinueButton»;
     * Стиль – «Акцентный».


Остальные параметры по умолчанию. 

Рисунок 3 – Добавление кнопки 

![Screenshot_3.png](../../media/upload/4m649e34n11lz7da1nn9sie3fdwh3qdo.png)

  6. Добавьте элемент «Справочное поле» на автогенерируемую страницу, для этого нажмите на «+» напротив надписи «Элементы страницы», и заполните его параметры: 
     * Заголовок – «Почтовый ящик отправителя»;
     * Код – «SenderMailbox»;
     * Источник данных – «E-mail адреса»;
     * Вид – «Выбор значения из справочника».


Рисунок 4 – Добавление элементов страницы 

![Screenshot_4.png](../../media/upload/jfmx078hhuxgnvmt3vr46j387ffedzch.png)

  7. Для добавления элемента, который будет содержать информацию о получателе письма, добавьте элемент «Строковое поле», заполните его параметры: 
     * Заголовок – «Получатель (для указания нескольких, разделите значения точкой с запятой)»;
     * Код – «Recipient»;
     * Установите обязательность поля.
  8. Для добавления элемента, который будет содержать тему письма, добавьте элемент «Строковое поле», заполните его параметры: 
     * Заголовок – «Тема»;
     * Код – «Subject»;
     * Установите обязательность поля.
  9. Для добавления элемента, который будет содержать тело письма, добавьте элемент «Строковое поле», заполните его параметры: 
     * Заголовок – «Тело письма»;
     * Код – «Body»;
     * Установите обязательность поля.


## Настройка логики страницы

Для настройки логики автогенерируемой страницы в бизнес-процессе выполните следующие шаги: 

  1. Добавьте элемент «Задание сценарий» с названием «Отправка Email» и вставьте в него следующий код:


      
```csharp
// Контекст: задание-сценарий отправки email с выбранного ящика. Предусловия: схема MailboxSyncSettings, пакеты Mail.Sender, Core.Factories, Core.
var mailBoxSettingId = Get<Guid>("SenderMailbox");
// Создание экземпляра EmailClientFactory.
var emailClientFactory = ClassFactory.Get<IEmailClientFactory>(
    new ConstructorArgument("userConnection", UserConnection));
// Создание экземпляра IEmailSender.
var emailSender = ClassFactory.Get<IEmailSender>(
    new ConstructorArgument("emailClientFactory", emailClientFactory),
    new ConstructorArgument("userConnection", UserConnection));

var entity = UserConnection.EntitySchemaManager.GetInstanceByName("MailboxSyncSettings").CreateEntity(UserConnection);
if (entity.FetchFromDB("Id", mailBoxSettingId, new List<string> { "SenderEmailAddress" })) {
    // Получение почтового адреса отправителя из выбранного почтового ящика.
    var senderEmailAddress = entity.GetTypedColumnValue<string>("SenderEmailAddress");
    // Заполнение параметров отправляемого сообщения.
    var message = new BPMSoft.Mail.Sender.EmailMessage {
        // Email-адрес отправителя.
        From = senderEmailAddress,
        // Email-адреса получателей.
        To = Get<string>("Recipient").Split(';').ToList<string>(),
        // Копия (не обязательно).
        // Cc = List<string>{ "first@recepient.co", "second@recepient.co"},
        // Скрытая копия (не обязательно).
        // Bcc = List<string>{ "first@recepient.co", "second@recepient.co"},
        // Тема письма.
        Subject = Get<string>("Subject"),
        // Тело письма.
        Body = Get<string>("Body"),
        // Приоритет, значения из перечисления BPMSoft.Mail.Sender.EmailPriority.
        Priority = BPMSoft.Mail.Sender.EmailPriority.Normal
        };
    // Дополнительно можно прикреплять вложения (в примере используются тестовые значения).
    // Создание вложения.
    var attachment = new BPMSoft.Mail.Sender.EmailAttachment {
        // Идентификатор вложения.
        Id = Guid.NewGuid(),
        // Название файла.
        Name = "test.txt",
        // Данные.
        Data = Encoding.ASCII.GetBytes("some test text")
        };
    // Добавление вложения в письмо.
    message.Attachments.Add(attachment);
    // Отправка письма.
    emailSender.Send(message);
    }

return true;
```

    
    

  2. Добавьте параметры процесса для правильной работы отправки письма: 
     * Справочный параметр «Почтовый ящик отправителя», код – «SenderMailbox», значение – выберите параметр процесса «Заполнение параметров Email» и укажите параметр элемента процесса «Почтовый ящик отправителя»;
     * Текстовый параметр «Получатель», код – «Recipient», значение – выберите параметр процесса «Заполнение параметров Email» и укажите параметр элемента процесса «Получатель»;
     * Текстовый параметр «Тема письма», код – «Subject», значение – выберите параметр процесса «Заполнение параметров Email» и укажите параметр элемента процесса «Тема письма»;
     * Текстовый параметр «Тело письма», код – «Body», значение – выберите параметр процесса «Заполнение параметров Email» и укажите параметр элемента процесса «Тело письма».


Рисунок 5 – Добавление параметров процесса 

![Screenshot_5_V2.png](../../media/upload/4yst8jtu1dfvxofdnr4e39ikuio27tc7.png)

  3. Добавьте пространства имен процесса, для этого нажмите на вкладку «Методы» и на «+» в блоке Usings в окне настройки бизнес-процесса: 
     * Mail.Sender;
     * Core.Factories;
     * Core;
     * Mail;
     * IntegrationApi;
     * System.Linq.  


  4. Сохраните и опубликуйте бизнес-процесс.


В результате работы бизнес-процесса пользователю будет открываться страница для отправки Email с текущей учетной записи. 

Рисунок 6 – Результат работы бизнес-процесса 

![Screenshot_6.png](../../media/upload/pdpf2j1ql5pveg5kfbbi28h1mdx23dat.png)

## Связанные темы

- [Общие принципы работы c email-сообщениями](./obshchie-printsipy-raboty-c-email-soobshcheniyami.md) — основы работы с email.
- [Добавление свойства для фильтрации email-сообщений](./dobavit-svoystvo-dlya-filtratsii-email-soobshcheniy.md) — фильтрация входящих.
- [Добавление обработчика макроса шаблона email-сообщения](./dobavit-obrabotchik-makrosa-shablona-email-soobshcheniya.md) — макросы в шаблонах.
- [Отправка email-сообщений](./otpravka-email-soobshcheniy.md) — обзор отправки из кода.
- [Отправка email-сообщения с явным указанием учётных данных](./otpravit-email-soobshchenie-s-yavnym-ukazaniem-uchetnykh-dannykh.md) — сценарий с учётными данными.
