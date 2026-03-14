---
title: "Добавление механизма маршрутизации чатов"
description: "Реализация правила маршрутизации очереди чатов (IOperatorRoutingRule / BaseOperatorRoutingRule) и связывание через AppEventListener."
keywords: [чаты, маршрутизация, IOperatorRoutingRule, BaseOperatorRoutingRule]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Чаты"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/chaty/dobavit-mekhanizm-marshrutizatsii-chatov/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Чаты***

[↑ К оглавлению](../../INDEX.md)

# Добавление механизма маршрутизации чатов

> **Назначение:** создание пользовательского правила маршрутизации очереди чатов (например, назначение новых чатов на системного пользователя «Supervisor»).

В процессе [настройки очереди чата](../nastroyka-bpmsoft-occ.md) существует параметр «Правило маршрутизации» — алгоритм, определяющий, на кого из операторов очереди будет назначен новый чат. В данной статье приведен пример создания нового правила маршрутизации. 

Рисунок 1 — Выбор правила маршрутизации 

![Рисунок 1 — Выбор правила маршрутизации](../../media/upload/71dox6ep4btfzvv8pzc96dt4honfghc0.png)

_**Пример:** Создать правило маршрутизации, в котором новые чаты назначать на системного пользователя «Supervisor», а для чатов, у которых уже указан оператор, выбрать его._

## Выбор пакета

В разделе «Управление конфигурацией» выберите или создайте пользовательский **пакет** для ведения разработки. См. [Создать пользовательский пакет](../rabota-s-paketami/sozdat-polzovatelskiy-paket.md). 

Следите за тем, чтобы вся разработка велась в одном пакете, выбранном или созданном в начале. 

## Добавление нового провайдера канала в справочник провайдеров

  1. Откройте дизайнер системы при помощи кнопки ![MainHeaderSchema-SystemDesignerIcon](../../media/upload/rh15grav8pclxigkqesrgd7hfwkkwl44.svg).
  2. В группе пунктов дизайнера системы «Настройка системы» выберите пункт «Справочники».
  3. В справочник «Правила маршрутизации чатов в очереди» добавьте значение «Новые чаты системному пользователю» с кодом UsrNewToSupervisor.


Рисунок 2 — Добавление нового правила маршрутизации в справочник 

![Рисунок 2 — Добавление нового правила маршрутизации в справочник](../../media/upload/dbia5iwmjyd047qjtx438fv9k0voan7h.png)

## Реализовать логику маршрутизации чатов в классе

Для создания нового правила маршрутизации необходимо создать класс, либо реализующий интерфейс «IOperatorRoutingRule», либо наследующий «BaseOperatorRoutingRule», в котором так же будет реализован интерфейс «IOperatorRoutingRule». 

В классе «BaseOperatorRoutingRule» реализация интерфейса «IOperatorRoutingRule» уже выполнена ввиду наличия в нем метода «GetOperatorIds», который: 

  * проверяет, есть ли у чата оператор посредством вызова метода «GetChatOperator» и, если есть, возвращает его идентификатор;
  * если у чата оператор не назначен, то получает список доступных операторов при помощи метода «PickUpFreeQueueOperators» и возвращает его.


Реализация интерфейса IOperatorRoutingRule в наследуемом классе BaseOperatorRoutingRule:

```csharp
public List<Guid> GetOperatorIds(string chatId, Guid queueId) {
    var parsedChatId = Guid.Parse(chatId);
    var chatOperator = GetChatOperator(parsedChatId);
    return chatOperator.IsNotEmpty() ? new List <Guid> {
        chatOperator
        } : PickUpFreeQueueOperators(parsedChatId, queueId);
    }
```

    
    

В качестве примера реализуйте в новом классе «UsrNewToSupervisorRoutingRule», наследующем «BaseOperatorRoutingRule», следующую логику: 

  * Для начала в переопределении абстрактного метода «GetChatOperator», проверьте, есть ли у чата уже назначенный оператор. Это можно сделать по колонке «OperatorId» в таблице чатов «OmniChat». Если там есть идентификатор пользователя, то выберите этого пользователя как оператора чата;
  * Если же у чата нет назначенного оператора, то вам нужно найти свободного оператора или несколько операторов. Для этого в переопределении абстрактного метода «PickUpFreeQueueOperators», который возвращает список идентификаторов операторов в формате «List<Guid>», реализуйте возврат списка с одним элементом — идентификатор системного пользователя «Supervisor» из таблицы пользователей «SysAdminUnit». В результате системный пользователь будет получать уведомления и получит доступ к новым.


Для реализации вышеописанного класса: 

  1. В разделе «Управление конфигурацией» создайте схему исходного кода для реализации веб-сервиса при помощи кнопки «Добавить +» → «Исходный код».
  2. В открывшемся окне свойств схемы исходного кода заполните следующие поля: 

     * «Код» — **UsrNewToSupervisorRoutingRule** ;
     * «Заголовок» — «Правило маршрутизации «Новые чаты системному пользователю»».
  3. Реализуйте логику маршрутизации в классе по аналогии с приведенным примером.


UsrNewToSupervisorRoutingRule.cs
      
```csharp
namespace BPMSoft.Configuration.Omnichannel.Messaging
{
    using System;
    using System.Collections.Generic;
    using BPMSoft.Core;
    using BPMSoft.Core.DB;
    
    #region Class: UsrNewToSupervisorRoutingRule
    
    /// <summary>
    /// Назначает агентов для чата.
    /// </summary>
    public class UsrNewToSupervisorRoutingRule : BaseOperatorRoutingRule
    {
        #region Constructors: Public
        
        /// <summary>
        /// Создает новый экземпляр <see cref="UsrNewToSupervisorRoutingRule"/>.
        /// </summary>
        /// <param name="userConnection"><see cref="UserConnection"/> the instance.</param>
        public UsrNewToSupervisorRoutingRule(UserConnection userConnection) : base(userConnection) { }
        
        #endregion
        
        #region Methods: Protected
        
        /// <inheritdoc cref="BaseOperatorRoutingRule.PickUpFreeQueueOperators(Guid, Guid)"/>
        protected override List<Guid> PickUpFreeQueueOperators(Guid chatId, Guid queueId)
        {
            var supervisorId = (new Select(UserConnection)
                .Column("Id")
                .From("SysAdminUnit", "au")
                .Where("au", "Name")
                .IsEqual(Column.Parameter("Supervisor")) as Select).ExecuteScalar<Guid>();
            return new List<Guid> {
                supervisorId 
                };
            }
        
        /// <inheritdoc cref="BaseOperatorRoutingRule.GetChatOperator(Guid)"/>
        protected override Guid GetChatOperator(Guid chatId)
        {
            var operatorId = (new Select(UserConnection).Column("OperatorId").From("OmniChat", "oc").Where("oc", "Id").IsEqual(Column.Parameter(chatId))
                as Select).ExecuteScalar<Guid>();
            return operatorId;
            }
        
        #endregion
        
        }
    
    #endregion
    }
```

    
    

  4. Примените внесенные изменения в схему исходного кода при помощи кнопки «Опубликовать».


## Выполнить связывание интерфейсов

Чтобы BPMSoft могла использовать вышеописанный класс в качестве реализации интерфейса «IOperatorRoutingRule», необходимо создать класс, наследующий класс «AppEventListenerBase» в котором будет выполнено связывание. 

  1. В разделе «Управление конфигурацией» создайте схему исходного кода для реализации веб-сервиса при помощи кнопки «Добавить+» →; «Исходный код».
  2. В открывшемся окне свойств схемы исходного кода заполните следующие поля: 

     * «Код» — **UsrNewToSupervisorRoutingRuleAppEventListener** ;
     * «Заголовок» — «Класс связи интерфейсов для правила маршрутизации «Новые чаты системному пользователю»».
  3. Реализуйте класс «UsrNewToSupervisorRoutingRuleAppEventListener».


UsrNewToSupervisorRoutingRuleAppEventListener.cs
      
```csharp
namespace BPMSoft.Configuration.Omnichannel.Messaging {
    using Common;
    using Core;
    using BPMSoft.Core.Factories;
    using Web.Common;
    #region Class: UsrNewToSupervisorRoutingRuleAppEventListener
    
    // Класс выполняющий предварительную обработку для корректной работы OmnichannelMessaging при старте приложения. 
    public class UsrNewToSupervisorRoutingRuleAppEventListener: AppEventListenerBase {
        #endregion
        #region Methods: Protected
        
        protected void BindInterfaces() {
            ClassFactory.Bind<IOperatorRoutingRule,
            UsrNewToSupervisorRoutingRule >("UsrNewToSupervisor");
            }
        
        #endregion
        
        #region Methods: Public
        
        /// <summary>
        /// Обработка старта приложения.
        /// </summary>
        /// <param name="context">Область событий приложения.</param>
        public override void OnAppStart(AppEventContext context) {
            base.OnAppStart(context);
            BindInterfaces();
            }
        
        #endregion
        
        }
    
    #endregion
    
    }
```

    
    

  4. Примените внесенные изменения в схему исходного кода при помощи кнопки «Опубликовать».


## Перезапустите приложение в IIS

Для применения изменений перезапустите приложение в IIS. 

После перезапуска вы сможете выбирать новое правило маршрутизации «Новые чаты системному пользователю», которое будет действовать по указанным в нем правилам. 

## Связанные темы

- [API для работы с чатами](../chaty.md) — клиентское API чатов.
