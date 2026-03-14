---
title: "Настройка интеграции с телефонией Infinity"
description: "Подготовка Infinity и установка BMS: пакеты, конфигурация, создание службы."
keywords: [телефония, Infinity, BMS, BPMSoft Messaging Service]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Интеграция с телефонией"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/integratsiya-s-telefoniey/nastroyka-integracii-s-telefoniey-infinity/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Интеграция с телефонией***

[↑ К оглавлению](../../INDEX.md)

# Настройка интеграции с телефонией Infinity

> **Назначение:** подготовка Infinity и настройка BPMSoft Messaging Service (BMS) для интеграции с телефонией Infinity.

Для установки телефонии Infinity необходимо выполнить следующие шаги: 

  1. Произвести подготовку Infinity к интеграции.
  2. Настроить сервис для взаимодействия с телефониями BPMSoft Messaging Service (BMS).


Для использования функциональности телефонии Infinity в BPMSoft требуется приобретение отдельной лицензии. Вам необходимо направить запрос на получение лицензий в службу поддержки, затем загрузить полученный файл лицензий в BPMSoft и распределить лицензии между пользователями. См. [Предоставление лицензий](../upravlenie-polzovatelyami/predostavlenie-litsenziy.md). 

При выполнении процедуры интеграции необходимо убедиться, что все предварительные настройки телефонной станции Infinity были выполнены администратором телефонии. 

## Подготовка Infinity к интеграции

Первым шагом для осуществления интеграции с Infinity, необходимо создать учетную запись пользователя с ролью «Интеграционное подключение Third-Party». Важно отметить, что данную учетную запись предполагается использовать на уровне службы интеграции и не рекомендуется авторизовываться в ней и использовать ее для других целей, поскольку это может вызвать ошибки в процессе интеграции. 

## Настройка сервиса для взаимодействия с телефониями BPMSoft Messaging Service

Сервис обмена сообщениями предоставляет возможность интеграции BPMSoft с телефонией через специальный протокол, взаимодействуя с Infinity, и автоматически разделяя информацию о звонках между пользователями. 

### Установите пакеты

Для получения установочных файлов BMS обратитесь в службу поддержки BPMSoft. После получения для успешной установки сервиса распакуйте архив. Если запустить установку непосредственно из архива, могут возникнуть ошибки в работе установщика. 

Далее для установки BMS необходимо выполнить шаги, описанные ниже в данной статье. 

### Скопируйте конфигурационные файлы BMS

Скопируйте из BPMSoft.Messaging.Service необходимые коннекторы телефоний и выполните настройку конфигурационных файлов при необходимости заменив названия сервиса на требуемые. 

Далее необходимо: 

  * Провести настройку конфигурационного файла BPMSoft.Messaging.Service.exe.config.
  * Скопировать папку Client из Infinity в корневую директорию BMS.
  * Добавить в корневую директорию BMS из папки Connectors → Infinity файлы: 
    * Cx.Integration.Integration.AgatInfinityConnectorFactory.dll
    * Cx.Integration.Integration.AgatInfinityConnectorInterfaces.dll
    * Cx.Integration.Integration.BaseConnector.dll
    * DualSocketLib.dll
    * Infinity4ConnectorCore.dll
    * InfinityConnector.dll
    * msvcp100d.dll
    * msvcr100d.dll
    * QtCored4.dll
    * Utils.dll
    * BPMSoft.Messaging.Infinity.dll


### Настройте конфигурационные файлы BMS

Конфигурационный файл **BPMSoft.Messaging.Service.exe.config** расположен в корневой папке сервиса. 

  * Настройте сервис:


      
      1. <appSettings>
        2. 	<add key="ServiceName" value="BPMSoftMessagingService" /> 
        3. 	<add key="ClientSettingsProvider.ServiceUri" value="" />
        4. 	<add key="ServiceIndependentMode" value="false" />
        5. 	<add key="MsgUserPasswordDESCryptoServiceKey" value="SegFOF6gUpo=" /> 
        6. 	<add key="DefConnectionTimeout" value="30000" />
        7. 	<add key="SocketSendTimeout" value="30000" />
        8. </appSettings>
    
    

Где **ServiceName** — будущее название службы. 

  * Настройте сервер и сертификат для https подключения:


      
      1. <servers>
        2. 	<server name="ClientWebSocketService" serviceName="ClientWebSocketService" ip="Any" port="2013" mode="Tcp" idleSessionTimeOut="10000" maxRequestLength="4096" maxCommandLength="4096" security="Tls12" SendTimeOut="30000">
        3. 		<!--<certificate filePath="certificate.pfx" password="password"></certificate>-->
        4. 		<!--<certificate storeName="My" thumbprint="39c1c12831e2fc09e0e40f714332381776c88738"--> 
        5. 		<certificate storeName="My" thumbprint="4c0f4da8bcfac22556c06fdb28b408911591ea76" 
        6. 		storeLocation="LocalMachine"></certificate>
        7. 	</server>
        8. </servers>
    
    

Где **port** \- номер порта, к которому в будущем будет обращаться сайт. 

Также в данном примере представлена настройка для подключения типа https с использованием сертификата. Если сертификат не нужен, то нужно удалить параметр **security="Tls12"** , и запись **< certificate>**. 

  * Настройте телефонию:


      
      1. <infinity infinityXClientPath="\Client" thirdPartyIntegrationLogin="" thirdPartyIntegrationPassword="" logFileName="" />
    
    

Где: 

  * **infinityXClientPath** — путь до папки Client;
  * **thirdPartyIntegrationLogin** — логин; 
  * **thirdPartyIntegrationPassword** — пароль; 
  * **logFileName** — путь до файла с логами.


### Создайте службу BMS

Необходимо открыть командную строку в текущей директории от имени администратора и выполнить следующие шаги: 

  1. Создать службу командой:


      
      1. BPMSoft.Messaging.Service.exe -i
    
    

Рисунок 1 — Результат выполнения команды создания службы в консоли 

![Рисунок 1 — Результат выполнения команды создания службы в консоли](../../media/upload/q35s8oyzdw4doe9r2mm9cux2e5idgpvi.png)
Убедиться, что в консоли вывелось уведомление об успешном создании службы и нет никаких ошибок. 

  2. Запустить службу командой:


      
      1. net start "Название службы"
    
    

_**_Примечание._** По умолчанию служба имеет название «BPMSoftMessagingService»._

Результат успешного запуска команды изображен на рисунке (Рисунок 2). 

Рисунок 2 — Уведомление об успешном запуске службы BPMSoftMessageingService в консоли 

![Рисунок 2 — Уведомление об успешном запуске службы BPMSoftMessageingService в консоли](../../media/upload/f8hoovrlf9kkvh4nw2894jgw65xh116z.png)
Также запуск службы доступен через диспетчер задач в разделе службы. 

Рисунок 3 — Запуск службы BMS из диспетчера задач 

![Рисунок 3 — Запуск службы BMS из диспетчера задач](../../media/upload/mkqh25p6jrzzyeac9ig05y6v4f3i6z31.png)
Удалить службу можно командой: 
      
      1. sc delete "Название службы"
    
    

Успешный результат удаления отображен на рисунке (Рисунок 4). 

Рисунок 4 — Удаление службы BMS в консоли 

![Рисунок 4 — Удаление службы BMS в консоли](../../media/upload/o09wxvw7bp4pwz4prljacsvjat903zpn.png)
Настройка BMS для подключения к Infinity на .NET Framework на этом завершена. Для продолжения: [Коннекторы к телефонии](./konnektory-k-telefonii.md).
