---
title: "Настройка интеграции с телефонией Asterisk"
description: "Настройка AMI, установка BMS для .NET Framework и .NET 8 (Windows, Linux)."
keywords: [телефония, Asterisk, AMI, BMS, appsettings.json]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Интеграция с телефонией"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/integratsiya-s-telefoniey/nastroyka-integracii-s-telefoniey-asterisk/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Интеграция с телефонией***

[↑ К оглавлению](../../INDEX.md)

# Настройка интеграции с телефонией Asterisk

> **Назначение:** подготовка Asterisk (AMI, features.conf) и настройка BMS для .NET Framework и .NET 8 (Windows/Linux).

Для установки телефонии Asterisk необходимо выполнить следующие шаги: 

  1. Произвести подготовку Asterisk к интеграции.
  2. Настроить сервис для взаимодействия с телефониями BPMSoft Messaging Service (BMS).


Для использования функциональности телефонии Asterisk в BPMSoft требуется приобретение отдельной лицензии. Вам необходимо направить запрос на получение лицензий в службу поддержки, затем загрузить полученный файл лицензий в BPMSoft и распределить лицензии между пользователями. См. [Предоставление лицензий](../upravlenie-polzovatelyami/predostavlenie-litsenziy.md). 

При выполнении настройки интеграции необходимо убедиться, что все предварительные настройки телефонной станции Asterisk были выполнены администратором телефонии. 

_**_Примечание._** BPMSoft поддерживает интеграцию с Asterisk версии 13._

## Подготовка Asterisk

Для связи с Asterisk применяется интерфейс AMI (Asterisk Manager Interface), который служит для соединения с сервером Asterisk, конфигурации и управления пользовательскими приложениями. 

Для настройки интерфейса AMI выполните следующие шаги: 

  1. Добавьте AMI-пользователя, задав параметры в конфигурационном файле "manager.conf", например: 


      
```javascript
[ BPMSoft ]
secret = BPMSoft
deny=X.X.X.X/X.X.X.X
permit=X.X.X.X/X.X.X.X
read = system,call,log,verbose,command,agent,user,originate
write = system,call,log,verbose,command,agent,user,originate
```

    
    

В значениях «deny» и «permit» укажите адреса, с которых Asterisk разрешит подключение по AMI. Если установить значение deny=0.0.0.0, то это будет означать, что любые подключения к AMI запрещены, и наоборот, значение permit=0.0.0.0 разрешает любые подключения. 

  2. Осуществите проверку включена ли функция парковки и проверьте настройки, указанные в файле «features.conf»:


      
      1. parkext => 700
        2. parkpos => 701-720
        3. context => parkedcalls
        4. parkingtime => 45
    
    

Параметр «parkingtime» устанавливает максимальную продолжительность времени, в течение которого звонок может находиться в состоянии удержания. Когда это время истекает, абонент автоматически возобновит разговор с оператором. Очень важно выбрать достаточно большое значение для «parkingtime», чтобы избежать преждевременного возврата звонка обратно оператору. 

## Настройка сервиса для взаимодействия с телефониями BPMSoft Messaging Service

Подключаясь по протоколу AMI с помощью сервиса сообщений BMS, можно настроить соединение между BPMSoft и телефонией Asterisk для распределения звонков между пользователями. Сервис Asterisk может быть подключен как к BPMSoft, основанной на платформе .NET Framework, так и .NET 8. Далее в статье будет представлено описание процесса настройки обеих платформ. 

## Установка для .NET Framework

### Установите пакеты

Для получения установочных файлов BMS обратитесь в службу поддержки BPMSoft. После получения для успешной установки сервиса распакуйте архив. Если запустить установку непосредственно из архива, могут возникнуть ошибки в работе установщика. 

Далее для установки BMS необходимо выполнить шаги, описанные ниже в данной статье. 

### Скопируйте конфигурационные файлы BMS

Скопируйте из BPMSoft.Messaging.Service необходимые коннекторы телефоний и выполните настройку конфигурационных файлов при необходимости заменив названия сервиса. 

Далее необходимо: 

  * Провести настройку конфигурационного файла BPMSoft.Messaging.Service.exe.config;
  * Добавить в корневую директорию BMS из папки Connectors → Asterisk файл BPMSoft.Messaging.Asterisk.dll.


### Настройте конфигурационные файлы BMS

Конфигурационный файл BPMSoft.Messaging.Service.exe.config расположен в корневой папке сервиса. 

  * Настройте параметры коннектора Asterisk в конфигурационном файле: 


      
      1. <asterisk
        2. filePath=""
        3. url="Имя_или_адрес_сервера_Asterisk"
        4. port="Порт_сервера_Asterisk"
        5. userName="Логин Asterisk"
        6. secret="Пароль Asterisk"
        7. originateContext="Исходящий контекст"
        8. parkingLotContext="Контекст парковки"
        9. autoPauseOnCommutationStart="true"
        10. queueExtensionFormat="Local/{0}@from-queue/n"
        11. asyncOriginate="true"
        12. sendRingStartedOnRingingState="true"
        13. traceQueuesState="false"
        14. protocol="Используемый тип протокола — SIP/ либо PJSIP/"
        15. packetInfoConfig="Дополнительные параметры пакетов для обработки в конфигурации" />
    
    

Таблица 1 — Описание параметров коннектора Asterisk в конфигурационном файле 

Параметр  |  Описание   
---|---  
FilePath  |  Функция системной диагностики, позволяющая воспроизводить набор событий из заранее настроенного файла сценария. По умолчанию значение данного параметра должно быть пустым   
url  |  IP-адрес сервера Asterisk   
port  |  Порт AMI протокола. Значение по умолчанию «5038»   
originateContext  |  Команда служит для запуска звонка по указанному номеру из BPMSoft. Параметр содержит имя контекста, в котором будет выполнен звонок на телефонный номер пользователя. Значение по умолчанию для платформы FreePBX — «from-internal»   
parkingLotContext  |  Контекст служит для инициирования звонка для получения паркованной линии. По умолчанию устанавливается значение «originateContext»   
autoPauseOnCommutationStart  |  Настройка обеспечивает правильную работу с очередями Asterisk. Если данная настройка активирована, оператор будет автоматически переведен в режим паузы во всех очередях после ответа на звонок. Это позволяет исключить возможность принятия второго звонка во время обработки или удержания текущего звонка   
queueExtensionFormat  |  Формат определения канала для входящих звонков из очереди. Если используется LocalChannel в FreePBX, то значение по умолчанию будет «Local/{0}@from-queue»   
asyncOriginate  |  Параметр означает, что Аsterisk примет команду, но выполнит вызов асинхронно, а затем через некоторое время с помощью события сообщит в пакете типа «Event» удалось ли выполнить команду или нет. Рекомендуется установить значение «true»   
sendRingStartedOnRingingState  |  Параметр обеспечивает правильную обработку входящих звонков из очереди. При включенном параметре звонок будет отображаться пользователю после получения события AMI «NewState» с параметром Ringing. Значение по умолчанию — «включено»   
traceQueuesState  |  Данная опция предназначена для проверки состояния оператора в очередях и используется в целях отладки, если оператор получает второй звонок из очереди во время обработки первого звонка. Сведения о состоянии операторов записываются в лог-файл соединителя. По умолчанию значение этой опции установлено на «выключено»   
protocol  |  Параметр предоставляет возможность выбрать тип протокола для использования: SIP или PJSIP. Для определения необходимого типа протокола рекомендуется обратиться к администраторам вашей АТС   
packetInfoConfig  |  В данной настройке указываются дополнительные параметры пакетов для обработки в конфигурации   
  
  * Настройте сервер и сертификат для https подключения:


      
      1. <servers>
      
        2.         <server name="ClientWebSocketService" serviceName="ClientWebSocketService" ip="Any" port="2013" mode="Tcp" idleSessionTimeOut="10000" maxRequestLength="4096" maxCommandLength="4096" security="Tls12" SendTimeOut="30000">
      
        3.             <!--<certificate filePath="certificate.pfx" password="password"></certificate>-->
      
        4.             <!--<certificate storeName="My" thumbprint="39c1c12831e2fc09e0e40f714332381776c88738"--> 
      
        5.             <certificate storeName="My" thumbprint="4c0f4da8bcfac22556c06fdb28b408911591ea76" storeLocation="LocalMachine"></certificate>
      
        6.         </server>
      
        7.     </servers>
      
        8. 		
    
    

Где port — номер порта, к которому в будущем будет обращаться сайт. 

Также в данном примере представлена настройка для подключения типа https с использованием сертификата. Если сертификат не нужен, то нужно удалить параметр security="Tls12" и запись <certificate>. 

### Создание службы BMS

Необходимо открыть командную строку в текущей директории от имени администратора и выполнить следующие шаги: 

  1. Создать службу командой:   
BPMSoft.Messaging.Service.exe -i


Рисунок 1 — Результат выполнения команды создания службы в консоли 

![Рисунок 1 — Результат выполнения команды создания службы в консоли](../../media/upload/3agcgl714ukbcj8r6qkg2owahj6wjtch.png)
Убедитесь, что в консоли вывелось уведомление об успешном создании службы и нет никаких ошибок. 

  2. Запустить службу командой:  
net start "Название службы"


_**_Примечание._** По умолчанию, служба имеет название «BPMSoftMessagingService»._

Рисунок 2 — Уведомление об успешном запуске службы BPMSoftMessageingService в консоли 

![Рисунок 2 — Уведомление об успешном запуске службы BPMSoftMessageingService в консоли](../../media/upload/pqks5uc7fb3wspqhbw2gw4qbsullcedw.png)
Также запуск службы доступен через диспетчер задач в разделе службы. 

Рисунок 3 — Запуск службы BMS из диспетчера задач 

![Рисунок 3 — Запуск службы BMS из диспетчера задач](../../media/upload/qdnz5xji7rajj7851r9qjn6y2afq0k01.png)
Удалить службу можно командой: 

sc delete "Название службы"

_**_Примечание._** По умолчанию, служба имеет название «BPMSoftMessagingService»._

Рисунок 4 — Удаление службы BMS в консоли 

![Рисунок 4 — Удаление службы BMS в консоли](../../media/upload/3jr5yen0edv4i2yj4v46yxxa3rqj1zjr.png)
Настройка BMS для Asterisk на .NET Framework на этом завершена. Для продолжения: [Коннекторы к телефонии](./konnektory-k-telefonii.md).

## Установка для .NET 8

Установку можно выполнить как на Linux (в примерах ниже используются дистрибутивы Ubuntu и Debian, однако пакет можно установить и на другие дистрибутивы), так и на Windows. Важно отметить, что приложение должно работать на платформе .NET 8 вне зависимости от используемой операционной системы. 

### Windows

Для установки необходимо выполнить следующие шаги: 

  1. Распакуйте архив BMSNet8 в директорию C:\inetpub\wwwroot.
  2. Скачайте [файл](https://educloud.omnichannel.ru/s/sSA9syX9J9dJNwv/download) и замените им существующий файл web.config в каталоге коннектора.
  3. Настройте файл appsettings.json согласно инструкции, изменив параметры только в блоке asterisk.


      
      1. "asterisk": {
        2. "url": "Имя_или_адрес_сервера_Asterisk",
        3. "port": "Порт_сервера_Asterisk",
        4. "userName": "Логин Asterisk",
        5. "secret": "Пароль Asterisk ",
        6. "originateContext": "Исходящий контекст",
        7. "parkingLotContext": "Контекст парковки",
        8. "autoPauseOnCommutationStart": "true",
        9. "queueExtensionFormat": "Local/{0}@from-queue/n",
        10. "asyncOriginate": "true",
        11. "sendRingStartedOnRingingState": "true",
        12. "traceQueuesState": "false",
        13. "protocol": "Используемый тип протокола – SIP/ либо PJSIP/",
        14. "packetInfoConfig": "Дополнительные параметры пакетов для обработки в конфигурации",
        15. "filePath": ""
```javascript
}
```

    
    

  4. Добавьте новый сайт в IIS, указав в качестве корневой директории папку, содержащую файлы коннектора.


_**Примечание.** Если вы сталкиваетесь с проблемой обрыва соединения на вкладке браузера, увеличьте значение параметра ClientTimeoutInterval в файле appsettings.json. Параметр позволяет регулировать время ожидания ответа открытого сокета в секундах. Значение по умолчанию: 120 секунд._

После завершения настройки при обращении к сайту в браузере должно отображаться сообщение: «Connection ID required». 

Затем выполните следующие действия: 

  1. Укажите адрес сайта в системной настройке BPMSoft «Сервер обмена сообщениями» (код: SysMsgServerNode) без указания порта.
  2. В системной настройке «Библиотека обмена сообщениями по умолчанию» (код: SysMsgLib) выберите значение «Библиотека интеграции с телефонией по протоколу Asterisk (AMI)».


_**Примечание.** Если Asterisk не передает версию AMI-интерфейса, укажите ее вручную, добавив в appsettings.json в блоке asterisk параметр amiVersion с номером версии, например: "amiVersion": "6.0.0". В противном случае возможна неработоспособность перевода звонков._

### Linux

Для установки необходимо выполнить следующие шаги: 

  1. Установить .NET 8:


      
      1. apt-get update && apt-get install-y apt-transport-https unzip
        2.  
        3. wget -q https://packages.microsoft.com/config/ubuntu/18.04/packages-microsoft-prod.deb -O packages-microsoftprod.deb #Debian 9
        4.  
        5. wget -q https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoftprod.deb #Ubuntu 20.04 
        6.  
        7. dpkg -i packages-microsoft-prod.deb 
        8.  
        9. apt-get update && apt-get install -y dotnet-sdk-8.0 libgdiplus libc6-dev unzip
    
    

  2. Подготовить рабочую директорию:


      
      1. mkdir /etc/bms #Создание директории, где будут лежать бинарные файлы BMS
        2.  
        3. scp ... #Копирование любым удобным способом архива BMS на сервер
        4.  
        5. unzip BMS.zip -d /etc/bms/ #Разархивация в созданную выше директорию
        6.  
        7. scp ... #Копирование любым удобным способом сертификата ssl (.pfx) в корень сайта /etc/bms
        8.  
        9. adduser bmsuser #Создание пользователя, под которым будет работать служба BMS 
        10.  
        11. chown -R bmsuser: /etc/bms #Предоставление прав на директорию пользователю bmsuser
    
    

  3. Перейти в директорию с бинарными файлами и внести изменения в appsettings.json: 
     * В секции Endpoints укажите порты (при необходимости можно поменять);
     * В секции https укажите SSL сертификат и пароль к нему;
     * В секции asterisk укажите подключение к телефонии (в нашем примере - asterisk).


Пример appsettings.json после внесения изменений: 
      
```json
{
    "Kestrel": {
        "Endpoints": {
            "Http": {
                "Url": "http://::5003"
                },
            "Https": {
                "Url": "https://::5001",
                "Certificate": {
                    "Path": "cert.pfx",
                    "Password": "password"
                    }
                }
            }
        },
    "Logging": {
        "LogLevel": {
            "Default": "Warning",
            "Microsoft": "Warning",
            "Microsoft.Hosting.Lifetime": "Information"
            }
        },
    "AllowedHosts": "*",
    "CommonLogging": {
        "factoryAdapter": {
            "type": "Common.Logging.NLog.NLogLoggerFactoryAdapter, Common.Logging.NLog45",
            "arguments": {
                "configType": "FILE",
                "configFile": "nlog.config"
                }
            }
        },
    "MsgUserPasswordDESCryptoServiceKey": "SegFOF6gUpo=",
    "ServiceIndependentMode": false,
    "ClientTimeoutInterval": "120",
    "asterisk": {
        "url": "Имя_или_адрес_сервера_Asterisk",
        "port": "Порт_сервера_Asterisk",
        "userName": "Логин Asterisk",
        "secret": "Пароль Asterisk ",
        "originateContext": "Исходящий контекст",
        "parkingLotContext": "Контекст парковки",
        "autoPauseOnCommutationStart": "true",
        "queueExtensionFormat": "Local/{0}@from-queue/n",
        "asyncOriginate": "true",
        "sendRingStartedOnRingingState": "true",
        "traceQueuesState": "false",
        "protocol": "Используемый тип протокола— SIP/ либо PJSIP/",
        "packetInfoConfig": "Дополнительные параметры пакетов для обработки в конфигурации",
        "filePath": ""
        }
    }
```

    
    

_**Примечание.** Если Asterisk не передает версию AMI-интерфейса, укажите ее вручную, добавив в appsettings.json в блоке asterisk параметр amiVersion с номером версии, например: "amiVersion": "6.0.0". В противном случае возможна неработоспособность перевода звонков._

  4. Настроить службу автозапуска:


      
      1. vim /etc/systemd/system/bms.service
        2.  
```javascript
[Unit]
Description=DotNet BMS Service

[Service]
ExecStart=/bin/bash -c "dotnet BPMSoft.Messaging.Host.dll" WorkingDirectory=/etc/bms
User=root
Group=root
Restart=always
SyslogIdentifier=bms-service
PrivateTmp=true

[Install] 
WantedBy=multi-user.target
```

    
    

  5. Запустить службу и проверить ее статус:


      
      1. systemctl start bms.service #Запуск службы
        2. systemctl enable bms.service #Включение автозапуска при перезапуске сервера
        3. systemctl status bms.service #Проверка статуса
    
    

Перейдите в лог и проверьте результат выполнения команд. Расположение лога: etc/bms/Logs/info.log 

Настройка BMS для Asterisk на .NET 8 завершена. Для продолжения: [Коннекторы к телефонии](./konnektory-k-telefonii.md).

**Примечание.** При обрыве соединения на вкладке браузера увеличивают параметр `ClientTimeoutInterval` в appsettings.json (время ожидания сокета в секундах, по умолчанию 120).
