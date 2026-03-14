---
title: "Изменение доступа к сервису для пользователей портала"
description: "Префиксы маршрутов (DefaultServiceRoute, SspServiceRoute), SspServiceAccess для DataService/ManagerService."
keywords: [портал, ServiceRoute, SspServiceRoute, SspServiceAccess, доступ]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Портал"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/portal/izmenit-dostup-k-servisu-dlya-polzovateley-portala/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Портал***

[↑ К оглавлению](../../INDEX.md)

# Изменение доступа к сервису для пользователей портала

> **Назначение:** разграничение доступа к веб-сервисам для портальных и внутренних пользователей с помощью префиксов маршрутов (ServiceRoute, SspServiceRoute, SspServiceAccess).

Портал является точкой входа в приложения для пользователей, которых можно классифицировать как внешних агентов с точки зрения прав доступа к ресурсам системы. Ввиду этого существует необходимость обеспечить управление разграничениями доступа к веб-сервисам приложения в зависимости от пользователя — портальный он или пользователь компании. 

## Использование префиксов маршрутов для разграничения доступа

Для решения указанной задачи в приложении используются префиксы для маршрутов. Префиксы задаются с помощью атрибута ServiceRoute для класса сервиса. 

Таблица 1 — Префиксы маршрутизации веб-сервисов конфигурации 

ServiceRoute  |  Префикс  |  Доступ  |  Пример   
---|---|---|---  
DefaultServiceRoute либо без использования ServiceRoute  |  Отсутствует  |  Внутренние пользователи  |  [ServiceContract]  
public class InternalService : BaseService  
{  
  
}  или  [ServiceContract]  
[DefaultServiceRoute]  
public class InternalService : BaseService  
{  
  
}  Пример вызова:  
~/rest/InternalService  
~/soap/InternalService   
Совместное применение DefaultServiceRoute и SspServiceRoute  |  /ssp или пустой  |  Нет ограничений для всех типов пользователей  |  [ServiceContract]  
[DefaultServiceRoute]  
[SspServiceRoute]  
public class CommonService : BaseService  
{  
  
}  Пример вызова:  
~/rest/CommonService  
~/soap/CommonService ~/ssp/rest/CommonService  
~/ssp/soap/CommonService   
SspServiceRoute  |  /ssp  |  Пользователи портала  |  [ServiceContract]  
[SspServiceRoute]  
public class SspOnlyService : BaseService  
{  
  
}  Пример вызова:  
~/ssp/rest/SspOnlyService  
~/ssp/soap/SspOnlyService   
Атрибут ServiceRoute, инициализированный нужным префиксом (если это "default", то атрибут будет выглядеть так: ServiceRoute("default"))  |  произвольный  |  —  |  [ServiceContract]  
[ServiceRoute("custom")]  
public class CustomPrefixService : BaseService  
{  
  
}  Пример вызова:  
~/custom/rest/CustomPrefixService  
~/custom/soap/CustomPrefixService   
  
Стоит отметить, что одновременное использование нескольких атрибутов ServiceRoute допустимо. В таком случае для сервиса будут доступны маршруты для каждого из вариантов префикса. 

## Возвращаемый результат при несанкционированном доступе

При попытке пользователя (портального или внутреннего) получить ответ от сервиса, не имеющего маршрута для типа этого пользователя, в качестве ответа сервис возвратит пользователю ошибку 403. 

### Конфигурация доступа к ServiceStack сервисам ядра

Сервисы ядра ServiceStack, такие как, например, DataService или ManagerService не доступны для использования из портала по умолчанию. 

Для этих методов доступно расширение доступа на портальных пользователей атрибутом `SspServiceAccess` — добавляется маршрут с префиксом `~/DataService/ssp/`. Для переопределения логики метода создаётся новый сервис с атрибутом `SspServiceAccess` и указанием переопределяемого метода в конструкторе:

```csharp
// Контекст: открытие метода DeleteQuery для портала по маршруту ~/DataService/ssp/DeleteQuery.
[SspServiceAccess(nameof(DeleteQuery))]
public class SspDeleteQuery : DeleteQuery
{
}
```

    
    

В примере описано переопределение метода DeleteQuery, маршрут доступа к которому будет выглядеть следующим образом: ~/DataService/ssp/DeleteQuery. 

В таком случае, портальным пользователям будет доступен только метод с префиксом SSP, а внутренним — без SSP. 

## Связанные темы

- [Миксин PortalMessagePublisherExtensions](./miksin-portalmessagepublisherextensions.md) — расширение вкладок портала.
