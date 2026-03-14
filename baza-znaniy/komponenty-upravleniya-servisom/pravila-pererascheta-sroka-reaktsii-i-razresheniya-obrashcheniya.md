---
title: "Правила перерасчета срока реакции и разрешения обращения"
description: "Механизмы перерасчёта ResponseDate и SolutionDate: через бизнес-процесс или на событийном слое (CalculateTermOnCaseEntity), метод CaseTermCalculationManager.Calculate."
keywords: [обращения, срок реакции, срок разрешения, CalculateTermOnCaseEntity]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Компоненты Управления сервисом"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/komponenty-upravleniya-servisom/pravila-pererascheta-sroka-reaktsii-i-razresheniya-obrashcheniya/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Компоненты Управления сервисом***

[↑ К оглавлению](../../INDEX.md)

# Правила перерасчета срока реакции и разрешения обращения

> **Назначение:** описание того, когда и как пересчитываются поля «Время реакции» и «Время разрешения» в обращении: функциональность CalculateTermOnCaseEntity, бизнес-процесс ActualizeCalculationTermsAfterStatusChange, событие CaseSaving и метод CaseTermCalculationManager.Calculate.

В BPMSoft при добавлении нового обращения или изменении его состояния выполняется автоматический перерасчет значений в полях «Время реакции» (ResponseDate) и «Время разрешения» (SolutionDate). 

##  Механизмы перерасчета сроков в обращении 

Механизм перерасчета сроков в обращении определяется функциональностью **CalculateTermOnCaseEntit** : 

  * Если функциональность **выключена (по умолчанию)** — сроки пересчитываются через бизнес-процесс «Актуализировать расчет сроков после смены состояния» (см. подраздел «Через бизнес-процесс» ниже);
  * Если функциональность **включена** — сроки пересчитываются на событийном слое при сохранении обращения (событие CaseSaving) (см. подраздел «На событийном слое» ниже).


_**Примечание.** О включении функциональности для всех пользователей: см. [Механизм управления функциональностью «Feature Toggle»](../upravlenie-elementami-interfeysa/mekhanizm-upravleniya-funktsionalnostyu-feature-toggle.md)._

###  Через бизнес-процесс 

В BPMSoft бизнес-процесс **«Актуализировать расчет сроков после смены состояния»** (ActualizeCalculationTermsAfterStatusChang) по умолчанию включен. 

Бизнес-процесс инициируется, если от объекта «Обращение» получен один из сигналов: 

  * Добавлена новая запись; 
  * Изменена существующая запись — изменено значение поля «Состояние».


Запись при этом должна соответствовать следующим условиям: 

  1. Статус обращения не находится в состоянии паузы (Состояние.Состояние паузы = Нет).
  2. Поле «Время разрешения» (SolutionDate) не заполнено.


Если условия выполнены, то выполняется действие бизнес-процесса — скрипт CalculateTerms. 

Рисунок 1 — Бизнес-процесс «Актуализировать расчет сроков после смены состояния» (ActualizeCalculationTermsAfterStatusChang) 

![Рисунок 1 — Бизнес-процесс «Актуализировать расчет сроков после смены состояния» \(ActualizeCalculationTermsAfterStatusChang\)](../../media/upload/rhmnxyt0pvtm0q0nv09sne4n79ufm7ti.png)  
Логика скрипта CalculateTerms: если запись обращения найдена и функциональность CalculateTermOnCaseEntity выключена, то вызывается[ метод CaseTermCalculationManager.Calculate ](./pravila-pererascheta-sroka-reaktsii-i-razresheniya-obrashcheniya.md)для перерасчета сроков в обращении. 

###  На событийном слое модели «Обращения» (Case) 

При сохранении обращения (в CaseSaving) выполняется скрипт UpdateColumnsScriptTask, который вызывает функцию CalculateTerms для перерасчета сроков. 

Расчет сроков осуществляется при соблюдении следующих условий: 

  * [ Включена функциональность ](./pravila-pererascheta-sroka-reaktsii-i-razresheniya-obrashcheniya.md)CalculateTermOnCaseEntity;
  * Состояние обращения отличается от «Новая»;
  * Изменено значение поля «Состояние»;
  * Поле «Время разрешения» (SolutionDate) не заполнено;
  * Статус обращения не равен «Ожидает реакцию пользователя».


Если все условия выполнены, то расчет значений в полях «Время реакции» (ResponseDate) и «Время разрешения» (SolutionDate) выполняется с помощью[ метода CaseTermCalculationManager.Calculate](./pravila-pererascheta-sroka-reaktsii-i-razresheniya-obrashcheniya.md). 

## Метод CaseTermCalculationManager.Calculate

Независимо от способа вызова, расчет сроков в обращении выполняется с помощью метода CaseTermCalculationManager.Calculate. 

Логика метода: 

  1. Производится расчет следующих значений:
     * Фактическая реакция (RespondedOn);
     * Время реакции (ResponseDate);
     * Время разрешения (SolutionDate).

Расчет значений производится согласно [ настройкам расчета сроков реакции и разрешения](../obrabotka-obrashcheniy/opredelenie-srokov-reaktsii-i-razresheniya.md). 

  2. В поле «Время разрешения» (SolutionDate) устанавливается вычисленное значение. 
  3. Выполняется проверка функциональности **DoNotRecalculateResponseDateIfAlreadyResponded** , которая предназначена для предотвращения автоматического пересчета и изменения планового времени реакции (ResponseDate), если по обращению уже была зафиксирована фактическая реакция (RespondedOn). 
     * Если функциональность **включена** — поле «Время реакции» (ResponseDate) заполняется рассчитанным значением только при выполнении одного из следующих условий: 
       * Если «Фактическая реакция» (RespondedOn) не заполнена (равна default(DateTime)); 
       * Если «Время реакции» (ResponseDate) не заполнена (равна default(DateTime)). 
     * Если функциональность **выключена (по умолчанию)** — поле «Время реакции» (ResponseDate) заполняется рассчитанным значением.


_**Примечание.** О включении функциональности для всех пользователей: см. [Механизм управления функциональностью «Feature Toggle»](../upravlenie-elementami-interfeysa/mekhanizm-upravleniya-funktsionalnostyu-feature-toggle.md)._

## Связанные темы

- [Обращения](./obrashcheniya.md) — настройка пользовательских правил расчёта сроков.
- [Время реакции и разрешения](../obrabotka-obrashcheniy/opredelenie-srokov-reaktsii-i-razresheniya.md) — настройки расчёта сроков.
