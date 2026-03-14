---
title: "Сервис для запуска бизнес-процессов"
description: "ProcessEngineService.svc: методы Execute и ExecProcElByUId, запуск из клиента через ProcessModuleUtilities."
keywords: [ProcessEngineService, бизнес-процесс, Execute, ProcessModuleUtilities]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Сервис запуска бизнес-процессов"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/servis-zapuska-biznes-protsessov/servis-zapuska-biznes-protsessov/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Сервис для запуска бизнес-процессов***

[↑ К оглавлению](../../INDEX.md)

# Сервис для запуска бизнес-процессов

> **Назначение:** веб-сервис ProcessEngineService.svc для запуска бизнес-процессов и их элементов по HTTP или из клиентского модуля (ProcessModuleUtilities).

Для задач интеграции часто может потребоваться запуск бизнес-процессов в BPMSoft. Для реализации данных задач в рамках BPMSoft существует веб-сервис «ProcessEngineService.svc», при помощи которого можно осуществить запуск бизнес-процессов и их отдельные элементы как при помощи обращения через протокол HTTP, так и вызовом из клиентского модуля (посредством модуля «ProcessModuleUtilities»). См. [Возможности интеграции](../integratsii/vozmozhnosti-integratsii.md). 

## Внешние запросы через HTTP

Для вызова веб-сервиса «ProcessEngineService.svc» необходимо отправить GET-запрос по адресу: https://localhost/ServiceModel/ProcessEngineService.svc

Есть два способа обратиться к сервису, которые реализованы в виде двух методов:

  * Запуск бизнес процесса по имени — «Execute()»;
  * Запуск отдельного элемента выполняющегося процесса — «ExecProcElByUId()».


Веб-сервис ProcessEngineService.svc требует аутентификацию при вызове из внешних систем. См. [Аутентификация](../polzovateli-i-dostup/autentifikatsiya.md).

### Параметры вызова сервиса

Для метода «Execute()» могут быть использованы следующие **опциональные** параметры:

  * «ProcessSchemaName» — позволяет указать название схемы бизнес-процесса;
  * «ResultParameterName» — используется для передачи информации о том из какого параметра считывать результат выполнения процесса;


Пример вызова бизнес-процесса получения списка контрагентов из статьи [Запустить бизнес-процесс через веб-сервис](./zapustit-biznes-protsess-cherez-veb-servis-processengineservice.md): https://localhost/ServiceModel/ProcessEngineService.svc/UsrGetAllAccounts/Execute?ResultParameterName=UsrAllAccountsList

Пример вызова бизнес-процесса создания нового контрагента из статьи [Запустить бизнес-процесс через веб-сервис](./zapustit-biznes-protsess-cherez-veb-servis-processengineservice.md): https://localhost/ServiceModel/ProcessEngineService.svc/UsrAddNewAccount/Execute?UsrAccountName=New Account&UsrAccountPhone=1 111 111 111

Для метода «ExecProcElByUId()» необходимо использовать только один параметр, «ProcessElementUID», используемый для передачи идентификатора запускаемого элемента процесса. См. [Возможности интеграции](../integratsii/vozmozhnosti-integratsii.md).

## Запуск бизнес-процесса из клиентского модуля

Запуск бизнес-процесса из клиентского модуля осуществляется при помощи модуля «ProcessModuleUtilities» из пакета «NUI».

Для запуска бизнес-процесса при помощи «ProcessModuleUtilities» необходимо:

  1. Добавить модуль «ProcessModuleUtilities» в список зависимостей модуля, а также в аргумент анонимной функции.
  2. Реализовать логику вызова бизнес-процесса в одном из методов, используя метод «ProcessModuleUtilities.executeProcess(args)», принимающий на вход следующие аргументы: 
     * «sysProcessName» — необязательный параметр, если использован параметр «sysProcessId». Передает информацию о коде процесса, который вы собираетесь вызывать;
     * «sysProcessId» — необязательный параметр, если использован параметр «sysProcessName». Передает информацию об идентификаторе процесса, который вы собираетесь вызывать;
     * «parameters» — объект, хранящий в себе входящие параметры для вызова бизнес-процесса.


См. [Запустить бизнес-процесс из клиентского модуля](./zapustit-biznes-protsess-iz-klientskogo-modulya.md).

## Связанные темы

- [Возможности интеграции](../integratsii/vozmozhnosti-integratsii.md) — обзор входящих API.
- [Запустить бизнес-процесс через веб-сервис](./zapustit-biznes-protsess-cherez-veb-servis-processengineservice.md) — примеры вызова по HTTP.
