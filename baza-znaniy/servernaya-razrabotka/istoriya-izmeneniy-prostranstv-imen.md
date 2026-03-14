---
title: "История изменений пространств имен"
description: "Сводка переносов классов лицензирования в BPMSoft 1.6: старые и новые пространства имён для корректировки using."
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Серверная разработка"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/servernaya-razrabotka/istoriya-izmeneniy-prostranstv-imen/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Серверная разработка***

[↑ К оглавлению](../../INDEX.md)

# История изменений пространств имен

> **Назначение:** при обновлении BPMSoft на новую версию часть классов может быть перенесена в другие пространства имён; статья содержит таблицу изменений для корректировки директив `using` и перекомпиляции.

При обновлении BPMSoft на новую версию некоторые классы и интерфейсы могут быть перенесены в другие пространства имён. После обновления необходимо скорректировать директивы `using` в затронутых файлах и перекомпилировать конфигурацию.

## BPMSoft версии 1.6

В версии 1.6 выполнен рефакторинг подсистемы лицензирования — классы перенесены из `BPMSoft.Core` в специализированные пространства имён (`BPMSoft.Licensing.*`, `BPMSoft.Core.Licensing.*`). 

**Класс или интерфейс** |  **Пространство имен в****BPMSoft****версии 1.5 и ниже** |  **Пространство имен в****BPMSoft****версии 1.6 и выше**  
---|---|---  
LicData  |  BPMSoft.Core  |  BPMSoft.Core.Licensing.Domain   
LicHelper  |  BPMSoft.Core  |  BPMSoft.Licensing.Application   
LicManager  |  BPMSoft.Core.LicManager  |  BPMSoft.Licensing.Application.LicManager   
LicenseValidator  |  BPMSoft.Core  |  BPMSoft.Licensing.Application   
LicException  |  BPMSoft.Core  |  BPMSoft.Licensing.Domain.Exceptions   
CompetitiveLicException  |  BPMSoft.Core  |  BPMSoft.Licensing.Domain.Exceptions   
LicInvalidCustomerException  |  BPMSoft.Core  |  BPMSoft.Licensing.Domain.Exceptions   
PersonalLicCountException  |  BPMSoft.Core  |  BPMSoft.Licensing.Domain.Exceptions   
LicInvalidCustomerException  |  BPMSoft.Core  |  BPMSoft.Licensing.Domain.Exceptions   
LicInvalidFormatException  |  BPMSoft.Core  |  BPMSoft.Licensing.Domain.Exceptions   
LicInvalidVersionException  |  BPMSoft.Core  |  BPMSoft.Licensing.Domain.Exceptions   
SysPackageValidationException  |  BPMSoft.Core  |  BPMSoft.Licensing.Domain.Exceptions   
LicPersonalValidationException  |  BPMSoft.Core  |  BPMSoft.Licensing.Domain.Exceptions   
SysPackageOperationAllowedException  |  BPMSoft.Core  |  BPMSoft.Licensing.Domain.Exceptions   
ILicManager  |  BPMSoft.Core  |  BPMSoft.Core.Licensing.Abstractions   
LicData  |  BPMSoft.Core  |  BPMSoft.Core.Licensing.Domain   
SysLicInfo  |  BPMSoft.Core  |  BPMSoft.Licensing.Domain.Dto   
SysLicType  |  BPMSoft.Core.Configuration  |  BPMSoft.Licensing.Domain.Enums   
  
> **Совет.** При ошибках компиляции вида `CS0246` (type or namespace not found) после обновления — проверьте эту таблицу и обновите `using`-директивы.

## Связанные темы

- [Back-end (C#)](./back-end-c-.md)
- [Миграция на .NET 8: типичные проблемы](../obshchie-printsipy-razrabotki/voprosy-i-otvety-ob-obshchih-principah-razrabotki.md)
