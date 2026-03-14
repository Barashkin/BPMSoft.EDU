---
title: "Добавление нового правила расчёта сроков в обращении"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/komponenty-upravleniya-servisom/dobavit-novoe-pravilo-rascheta-srokov-v-obrashchenii/?version=1.9"
level: medium
indexed_for_agents: true
section: "Компоненты Управления сервисом"
---
*[База знаний](../../INDEX.md) \| **Компоненты Управления сервисом***


[↑ К оглавлению](../../INDEX.md)

# Добавление нового правила расчёта сроков в обращении

> **Назначение:** пошаговый пример создания пользовательского правила расчёта сроков обращений: объект TermCalculationRule, справочник, класс-наследник BaseTermStrategy, запись в справочнике «Правила расчета сроков по обращениям».

_**Задача:** для контрагента «Наша компания» создать пользовательское правило для определения временных параметров обращений для сервисного договора «Техническая поддержка» и сервиса «Техническое обслуживание» со значениями: _

_

  1. Время реакции — 2 часа.
  2. Время разрешения — 3 дня.
  3. Календарь — типовой календарь.

_

## Создание схемы объекта

  1. Перейдите на вкладку «Дизайнер системы» ![Дизайнер системы](../../media/upload/ib2wjyw1jlaezpxjb7j7xzi4k0u7p1gp.svg), затем «Управление конфигурацией» и выберите нужный пакет для реализации функциональности. В нашем случае — «BpmCustomServiceTerm».
  2. Добавьте замещающий объект «Добавить» → «Объект» (Рисунок 1).


Рисунок 1 — Добавление объекта 

![Рисунок 1 — Добавление объекта](../../media/upload/n5lzf3xi2usxnjopzvzdlhk9qzf4qpxw.png)

  3. Заполните необходимые параметры объекта (Рисунок 2): 
     * **«Код»** — «TermCalculationRule»;
     * **«Заголовок»** — «Правило расчета срока»;
     * **«Родительский объект»** — выберите «BaseEntity».


Рисунок 2 — Заполнение основных полей объекта 

![Рисунок 2 — Заполнение основных полей объекта](../../media/upload/obqsw0k74c5zbginxakqwnqsdb5mr1pl.png)

  4. Добавьте колонки в объект: 
     * В контекстном меню «Колонки» выберите добавление нового поля ![+](../../media/upload/9hgmml2tz2w4fev8e3r1pzw47l1xy645.png);
     * В списке выберите «Справочник» (Рисунок 3).


Рисунок 3 — Создание справочного поля «Календарь» 

![Рисунок 3 — Создание справочного поля «Календарь»](../../media/upload/x2k9hd477b337ids6u0zbynnrdwvbj7c.png)

  * Заполните необходимые параметры для поля (Рисунок 4):
    * **«Код»** — «Calendar»;
    * **«Заголовок»** — «Календарь»;
    * **«Выбор объекта»** — выберите «Calendar».


Рисунок 4 — Заполнение основных параметров справочного поля 

![Рисунок 4 — Заполнение основных параметров справочного поля](../../media/upload/uh4mhu7020lijqu8foch4gvvu8god7u7.png)

  * Аналогично добавьте остальные колонки (Таблица 1).


Таблица 1 — Описание добавляемых колонок 

Код  |  Заголовок  |  Тип   
---|---|---  
ResponseTimeUnit  |  Единица измерения времени реакции  |  Справочник.  
Источник данных — объект TimeUnit   
ResolutionTimeValue  |  Время разрешения  |  Целое число  
  
ResolveTimeUnit  |  Единица измерения времени разрешения  |  Справочник.  
Источник данных — объект TimeUnit   
ResponseTimeValue  |  Значение времени реакции  |  Целое число   
Service  |  Сервис  |  Справочник.  
Источник данных — объект ServiceItem   
ServiceAgreement  |  Сервисный договор  |  Справочник.  
Источник данных — объект ServicePact   
  
На панели действий дизайнера объектов выберите «Сохранить», а затем «Опубликовать». 

## Создание справочника «Правила расчета сроков» и создание в нем записи с необходимыми значениями

Создайте справочник, используя добавленную схему, так как для определения временных сроков реакции и разрешения обращений необходимо внести конкретные значения времени. 

Для этого: 

  1. Перейдите в дизайнер системы ![Дизайнер системы](../../media/upload/ib2wjyw1jlaezpxjb7j7xzi4k0u7p1gp.svg) в раздел «Справочники».
  2. Нажмите на кнопку для создания нового справочника.
  3. Заполните свойства объекта и нажмите на кнопку (Рисунок 5):


    * **«Название»** — «Правила расчета сроков»;
    * **«Объект»** — выберите «Правило расчета срока».


Рисунок 5 — Заполнение свойств справочника 

![Рисунок 5 — Заполнение свойств справочника](../../media/upload/rxair77uebrr2qdq0jctw4mahpz7fw75.png)

  4. Настройте колонки справочника. Для этого откройте созданный справочник и нажмите «Настройка вида» → «Настроить колонки». Расположение колонок представлено на рисунке 6.


Рисунок 6 — Настройка колонок справочника «Правила расчета сроков» 

![Рисунок 6 — Настройка колонок справочника «Правила расчета сроков»](../../media/upload/yx2rjx4k2jvfdode1a6jbo7i3btnia44.png)

  5. Добавьте запись с данными. Нажмите на кнопку добавить и заполните поля; 
     * **«Календарь»** — «Типовой календарь»;
     * **«Единица измерения времени реакции»** — «Календарных часов»;
     * **«Единица измерения времени разрешения»** — «Календарных дней»;
     * **«Сервисный договор»** — «Техническая поддержка». На рисунке ниже представлена запись объекта «Сервисный договор» (Service agreement).


Рисунок 7 — Запись объекта «Сервисный договор» 

![Рисунок 7 — Запись объекта «Сервисный договор»](../../media/upload/m7hr7npydnewgv2idc6kuw3e26osfi2q.png)

    * **«Время разрешения»** — 3;
    * **«Сервис»** — «Техническое обслуживание». На рисунке 8 представлена запись объекта «Сервис» (Service);


Рисунок 8 — Запись объекта «Сервис» 

![Рисунок 8 — Запись объекта «Сервис»](../../media/upload/z39kk2ac8cfi1c461m6kf4ovrfe3dbm2.png)

    * **«Значение времени реакции»** \- 2.


## Создание исходного кода

  1. Перейдите на вкладку «Дизайнер системы» ![Дизайнер системы](../../media/upload/ib2wjyw1jlaezpxjb7j7xzi4k0u7p1gp.svg), затем «Управление конфигурацией» и выберите нужный пакет для реализации функциональности. В нашем случае — «BpmCustomServiceTerm».
  2. Добавьте исходный код «Добавить» → «Исходный код» (Рисунок 9).


Рисунок 9 — Создание исходного кода 

![Рисунок 9 — Создание исходного кода](../../media/upload/lebahp3v58p6ov54gwwsc1ax5dcmu8u0.png)

  3. Заполните необходимые параметры исходного кода (Рисунок 10): 
     * **«Код»** — «TermCalculationStrategy»;
     * **«Заголовок»** — «TermCalculationStrategy».


Рисунок 10 — Заполнение параметров исходного кода 

![Рисунок 10 — Заполнение параметров исходного кода](../../media/upload/p60i5jsc8u5t38d8kkyr1kx6tuah9jop.png)

  4. Заполните схему исходного кода.


Необходимо создать класс-наследник абстрактного класса BaseTermStrategy с параметризированным конструктором и переопределенным методом GetTermInterval(). 
      
```csharp
namespace BPMSoft.Configuration
{
    using System;
    using System.Collections.Generic;
    using System.Linq;
    using BPMSoft.Common;
    using BPMSoft.Configuration.Calendars;
    using BPMSoft.Core;
    using BPMSoft.Core.Entities;
    using CalendarsTimeUnit = Calendars.TimeUnit;
    
    #region Class: TermCalculationStrategy
    
    /// <summary>
    /// Стратегия расчета срока.
    /// </summary>
    public class TermCalculationStrategy: BaseTermStrategy<CaseTermInterval, CaseTermStates>
    {
        #region Classes: Private
        /// <summary>
        /// Вложенный класс-контейнер для конкретных данных стратегии.
        /// </summary>
        private class StrategyData
        {
            public Guid ServiceItemId { get; set; }
            public Guid ServicePactId { get; set; }
            }
        #endregion
        #region Properties: Private
        /// <summary>
        /// Хранит данные типа StrategyData.
        /// </summary>
        private readonly StrategyData _strategyData;
        #endregion
        #region Constructors: Public
        /// <summary>
        /// Инициализирует новый экземпляр <see cref="TermCalculationStrategy"/> класса.
        /// </summary>
        /// <param name="userConnection"> User Connection.</param>
        /// <param name="args"> Аргументы. </param>
        public TermCalculationStrategy(UserConnection userConnection, Dictionary<string, object> args): base(userConnection) 
        {
            _strategyData = args.ToObject<StrategyData>();
            }
        #endregion
        #region Methods: Public
        /// <summary>
        /// Получает CaseTermInterval для данной стратегии.
        /// </summary>
        /// <param name="state" > CaseTermStates. </param>
        /// <returns> Экземпляр класса CaseTermInterval. </returns>
        public override CaseTermInterval GetTermInterval(CaseTermStates state) 
        {
            // Создание ESQ запроса.
            var esq = new EntitySchemaQuery(UserConnection.EntitySchemaManager, nameof(TermCalculationRule));
            
            // Количество записей = 1.
            esq.RowCount = 1;
            
            // Добавление колонок в ESQ запрос.
            esq.AddColumn("Calendar.Id");
            esq.AddColumn("ResponseTimeUnit.Code");
            esq.AddColumn("ResponseTimeValue");
            esq.AddColumn("ResolveTimeUnit.Code");
            esq.AddColumn("ResolutionTimeValue");
            
            // Добавление фильтров в ESQ запрос.
            esq.Filters.Add(esq.CreateFilterWithParameters(FilterComparisonType.Equal, "Service", _strategyData.ServiceItemId));
            esq.Filters.Add(esq.CreateFilterWithParameters(FilterComparisonType.Equal, "ServiceAgreement", _strategyData.ServicePactId));
            // Получение записи TermCalculationRule.
            var termCalculationRule = esq.GetEntityCollection(UserConnection).FirstOrDefault();			
            var result = new CaseTermInterval();
            if (termCalculationRule != default) {
                if (!state.HasFlag(CaseTermStates.ContainsResponse)) {		
                    // Добавление времени реакции.
                    result.ResponseTerm = new TimeTerm {
                        Type = termCalculationRule.GetTypedColumnValue<CalendarsTimeUnit>("ResponseTimeUnit_Code"),
                        Value = termCalculationRule.GetTypedColumnValue<int>("ResponseTimeValue"),
                        CalendarId = termCalculationRule.GetTypedColumnValue<Guid>("Calendar_Id")
                        };
                    }
                if (!state.HasFlag(CaseTermStates.ContainsResolve)) {
                    // Добавление времени разрешения.
                    result.ResolveTerm = new TimeTerm {
                        Type = termCalculationRule.GetTypedColumnValue<CalendarsTimeUnit>("ResolveTimeUnit_Code"),
                        Value = termCalculationRule.GetTypedColumnValue<int>("ResolutionTimeValue"),
                        CalendarId = termCalculationRule.GetTypedColumnValue<Guid>("Calendar_Id")
                        };
                    }
                }
            return result;
            }
        #endregion
        }
    #endregion
    }
```

    
    

На панели действий дизайнера объектов выберите «Сохранить», а затем «Опубликовать». 

## Создание записи в справочнике «Правила расчета сроков по обращениям»

В справочник «Правила расчета сроков по обращениям» добавляется запись со значениями (Рисунок 11). См. [Управление значениями справочника](../spravochniki/nastroyka-spravochnikov.md).

Заполните следующие поля: 

  * **«Название»** — «По технической поддержке»;
  * **«Обработчик»** — «BPMSoft.Configuration.TermCalculationStrategy»;
  * **«По умолчанию»** — «Да».


Рисунок 11 — Добавление записи в справочник «Правила расчета сроков по обращениям» 

![Рисунок 11 — Добавление записи в справочник «Правила расчета сроков по обращениям»](../../media/upload/d1royukhoqns5cyuj5p20xpytgrgms7d.png)

## Результат реализации функциональности

После выполнения всех пунктов разработки рекомендуется очистить кэш и обновить страницу. 

В разделе «Обращения» нажмите на кнопку «Добавить обращение» и заполните поля: 

  * **«Контрагент»** — «Наша компания».
  * **«Сервисный договор»** — «Техническая поддержка».
  * **«Сервис»** — «Техническое обслуживание».


В результате для данного обращения будет применено пользовательское правило расчета сроков в обращении (Рисунок 12). 

Рисунок 12 — Применение пользовательского правила расчета сроков в обращении 

![Рисунок 12 — Применение пользовательского правила расчета сроков в обращении](../../media/upload/o67y13t8dv0m9ku89jmful037hhu935y.png)

## Связанные темы

- [Управление значениями справочника](../spravochniki/nastroyka-spravochnikov.md) — настройка справочников.
- [Обращения](./obrashcheniya.md) — обзор процесса добавления стратегии.

## Ресурсы

[Пакет с реализацией примера](https://educloud.omnichannel.ru/s/DOGjwxwINRFzlA3/download "BpmCustomServiceTerm.zip")
