---
title: "Email-сообщения"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/email-soobshcheniya/"
indexed_for_agents: true
section: "Email-сообщения"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Email-сообщения

Работа с электронной почтой в BPMSoft реализована через сущность `Activity` (тип — Email). Идентификация писем — по заголовку `Message-ID`, цепочки формируются через `In-Reply-To` / `References`.

- [Общие принципы работы c email-сообщениями](email-soobshcheniya/obshchie-printsipy-raboty-c-email-soobshcheniyami.md) — идентификация, цепочки, фильтрация нежелательных сообщений.
- [Добавление свойства для фильтрации email-сообщений](email-soobshcheniya/dobavit-svoystvo-dlya-filtratsii-email-soobshcheniy.md) — расширение логики фильтрации.
- [Добавление обработчика макроса](email-soobshcheniya/dobavit-obrabotchik-makrosa-shablona-email-soobshcheniya.md) — кастомные макросы в шаблонах писем.

**Программная отправка:**
- [Отправка email-сообщений](email-soobshcheniya/otpravka-email-soobshcheniy.md) — обзор API.
- [Отправка с существующей учётной записи](email-soobshcheniya/otpravit-email-soobshchenie-s-sushchestvuyushchey-uchetnoy-zapisi.md) — через `MailboxSyncSettings`.
- [Отправка с явным указанием учётных данных](email-soobshcheniya/otpravit-email-soobshchenie-s-yavnym-ukazaniem-uchetnykh-dannykh.md) — прямое подключение к SMTP.
