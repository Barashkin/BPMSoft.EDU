---
title: "Механизм управления функциональностью «Feature Toggle»"
description: "Включение и отключение функциональности в работающем приложении через таблицы БД и проверку в коде."
keywords: [Feature Toggle, функциональность, AdminUnitFeatureState, Feature]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Управление элементами интерфейса"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/upravlenie-elementami-interfeysa/mekhanizm-upravleniya-funktsionalnostyu-feature-toggle/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Управление элементами интерфейса***

[↑ К оглавлению](../../INDEX.md)

# Механизм управления функциональностью «Feature Toggle»

> **Назначение:** централизованное включение и отключение дополнительной функциональности в развёрнутом приложении без изменения работоспособности системы; состояние хранится в БД и проверяется в коде (front-end и back-end).

Механизм «Feature Toggle» основан на хранении состояния функции в отдельной таблице и проверке этого состояния в исходном коде. 

## Включить функциональность

### Для текущего пользователя системы

Для управления функциональностью текущего пользователя используется страница «FeaturesPage»:

1. .NET 8: `[BPMSoftApp]/Nui/ViewModule.aspx#BaseSchemaModuleV2/FeaturesPage`
2. .NET Framework: `[BPMSoftApp]/0/Nui/ViewModule.aspx#BaseSchemaModuleV2/FeaturesPage`

*[BPMSoftApp] — базовый http(s) адрес приложения BPMSoft.*

Включение или выключение выполняется переключателем (1); для применения нажимается «Сохранить изменения» (2). Во всплывающей подсказке отображается статус для группы пользователей. В БД функциональность настраивается отдельно для текущего пользователя и для группы. 

Рисунок 1 — Включение функциональности для текущего пользователя 

![Рисунок 1 — Включение функциональности для текущего пользователя](../../media/upload/ivflktctagv9lqm83yaqknrefxptz0zp.png)

Включение на странице не меняет статус для группы: создаётся правило только для текущего пользователя с более высоким приоритетом. 

### Для всех пользователей системы

Для активации или деактивации функциональности для всех пользователей выполняется запрос к БД. В переменной `@featureCode` указывается код функциональности. В колонке `FeatureState` таблицы `AdminUnitFeatureState`: 1 — включение, 0 — выключение.

```sql
-- Контекст: включение функциональности для двух групп пользователей (All portal users, All employees).
-- Предусловия: доступ к БД; при необходимости запись в Feature создаётся скриптом.

DECLARE
  @featureCode varchar(max) = 'FeatureCode',
  @featureId uniqueidentifier,
  @user1 uniqueidentifier = 'A29A3BA5-4B0D-DE11-9A51-005056C00008',
  @user2 uniqueidentifier = '720B771C-E7A7-4F31-9CFB-52CD21C3739F';

SET @featureId = (SELECT TOP 1 Id FROM Feature WHERE Code = @featureCode);
IF @featureId IS NULL
BEGIN
  INSERT INTO Feature (Name, Code) VALUES (@featureCode, @featureCode);
  SET @featureId = (SELECT TOP 1 Id FROM Feature WHERE Code = @featureCode);
END;
DELETE FROM AdminUnitFeatureState WHERE FeatureId = @featureId;
INSERT INTO AdminUnitFeatureState (SysAdminUnitId, FeatureState, FeatureId)
VALUES (@user1, 1, @featureId), (@user2, 1, @featureId);

-- Результат: функциональность включена для указанных групп. Деактивация — те же шаги с FeatureState = 0.
```

## Добавить функциональность

Добавление функциональности: заполняются поля «Код функциональности», «Имя функциональности» и «Описание функциональности» (1), затем нажимается «Сохранить изменения» (2). 

Рисунок 2 — Добавление функциональности 

![Рисунок 2 — Добавление функциональности](../../media/upload/x3ihshtbxkkrzjh45mp9iq066gh1uunl.png)

## Хранение данных о функциональности в БД

Список функций хранится в таблице **Feature** (по умолчанию записей нет).

| Поле | Тип | Описание |
|------|-----|----------|
| Id | Уникальный идентификатор | Идентификатор записи |
| Name | Строка (250) | Имя |
| Code | Строка (50) | Код |

Состояние (вкл/выкл) хранится в таблице **AdminUnitFeatureState** (поле FeatureState); таблица связывает Feature и SysAdminUnit (пользователи и группы).

| Поле | Тип | Описание |
|------|-----|----------|
| Id | Уникальный идентификатор | Идентификатор состояния |
| FeatureId | Уникальный идентификатор | Ссылка на Feature |
| SysAdminUnitId | Уникальный идентификатор | Пользователь или группа |
| FeatureState | Целое число | 1 — включена, 0 — выключена |

### Диаграмма взаимосвязи таблиц

![Рисунок 3 — Диаграмма взаимосвязи таблиц](../../media/upload/81bx4yh7730srx8434gfx1nz0whe55lp.png)

## Определение новой функциональности в программном коде

В коде состояние функции проверяется условным оператором.

**Front-end (модуль):**

```javascript
// Контекст: выполнение кода только при включённой функциональности TestFeature.
// Предусловия: функциональность зарегистрирована в Feature, состояние задано в AdminUnitFeatureState.

testFeatureProcessing: function() {
    if (BPMSoft.Features.getIsEnabled("TestFeature")) {
        // Действия при активной функциональности
    }
}

// Результат: блок выполняется только если функциональность включена для текущего пользователя/группы.
```

**Back-end (C#):**

```csharp
// Контекст: проверка функциональности на сервере.
// Предусловия: UserConnection, функциональность с кодом TestFeature в БД.

using BPMSoft.Configuration;

public void TestFeatureProcessing() {
    if (UserConnection.GetIsFeatureEnabled("TestFeature")) {
        // Действия при активной функциональности
    }
}

// Результат: серверная логика выполняется только при включённой функциональности.
```

## Связанные темы

- [Деактивация записей объектов](./deaktivatsiya-zapisey-obektov.md) — порядок работы с платформой.
