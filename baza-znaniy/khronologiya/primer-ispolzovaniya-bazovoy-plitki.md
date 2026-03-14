---
title: "Пример использования базовой плитки"
description: "Добавление базовой плитки хронологии «Лиды» на страницу раздела «Продажи» через TimelinePageSetting."
keywords: [хронология, базовая плитка, TimelinePageSetting, OpportunityPageV2]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Хронология"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/khronologiya/primer-ispolzovaniya-bazovoy-plitki/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Хронология***

[↑ К оглавлению](../../INDEX.md)

# Пример использования базовой плитки

> **Назначение:** добавление базовой вкладки хронологии на страницу раздела «Продажи», связанной с разделом «Лиды» по полю «Продажи», путём обновления данных в таблице TimelinePageSetting.

В примере добавляется базовая плитка хронологии «Лиды» на страницу раздела «Продажи». См. [Хронология](khronologiya_razrabotka.md). 

## Регистрация плитки хронологии для раздела «Продажи»

Информация о зарегистрированных плитках хронологии для отдельных страниц хранится в специальной таблице – **«TimelinePageSetting»**. Для добавления информации о плитке хронологии необходимо обновить данные о размещенных плитках для страницы **«OpportunityPageV2»**. Ниже приведены sql-скрипты для отдельных СУБД. 

Стоит учитывать, что колонка «Data» имеет тип «varbinar(max)» и необходимо приведение к данному типу. 

Для СУБД MS SQL:
      
      1. DECLARE @DataPage NVARCHAR(MAX) = '[Data]'
        2. DECLARE @NamePage NVARCHAR(50) = 'OpportunityPageV2'
```sql
UPDATE TimelinePageSetting
SET Data = CONVERT(varbinary(max), @DataPage)
WHERE [Key] = @NamePage
```

    
    

Перед использованием скрипта замените значение **[Data]** на массив конфигурационных объектов, которые включают в себя информацию о плитках, добавленных для текущего раздела. 

Первоначально для раздела «Продажи» уже настроены некоторые плитки. Необходимо добавить новый объект и выполнить скрипт. Ниже приведен пример заполнения колонки **«Data»**
      
```javascript
[
    {
        "entityConfigKey":"706f803d-6a30-4bcd-88e8-36a0e722ea41",
        "entitySchemaName":"Activity",
        "referenceColumnName":"Opportunity",
        "masterRecordColumnName":"Id"
        },
    {
        "entityConfigKey":"09a70391-b767-40ab-97b8-6d1b538adbe6",
        "entitySchemaName":"Activity",
        "typeColumnName":"Type",
        "typeColumnValue":"e2831dec-cfc0-df11-b00f-001d60e938c6",
        "referenceColumnName":"Opportunity",
        "masterRecordColumnName":"Id"
        },
    {
        "entityConfigKey":"aeca6df0-5c89-4066-bdfa-eff486ae8fed",
        "entitySchemaName":"Call",
        "referenceColumnName":"Opportunity",
        "masterRecordColumnName":"Id"
        }…
    ]
```

    
    

Ниже представлен объект, который необходимо добавить в массив для добавления плитки. 
      
```javascript
{
    "entityConfigKey":"26d211f2-dcbb-4df8-bc17-32e316c73e78",
    "entitySchemaName":"Lead",
    "referenceColumnName":"Opportunity",
    "masterRecordColumnName":"Id"
    }
```

    
    

В этом примере используется базовая плитка «Лиды». Для нее в таблице **«TimelineTileSettings»** уже существует запись с идентификатором **«26d211f2-dcbb-4df8-bc17-32e316c73e78»**. 

## Результат реализации функциональности

После выполнения всех пунктов разработки рекомендуется очистить кэш и обновить страницу. 

Для демонстрации реализации примера была создана новая запись раздела «Лиды», связанная с текущей записью раздела «Продажи». 

Рисунок 1 – Лиды, связанные с текущей записью раздела «Продажи» 

![Рисунок 1](../../media/upload/yt73hhz000pwzp23123wszqmc23db3jm.bmp)
После создания записи раздела «Лиды» на вкладке «Хронология» будет отображаться краткая информация о созданной записи. 

Рисунок 2 – Отображение записи в хронологии 

![Рисунок 2](../../media/upload/zpab9sxu3gzxqw1mw7why5wa287qf8ht.bmp)
## Связанные темы

- [Хронология](khronologiya_razrabotka.md) — обзор хронологии и таблиц.
- [Создать плитки вкладки «Хронология», связанные с пользовательским разделом](sozdat-plitki-vkladki-khronologiya-svyazannye-s-polzovatelskim-razdelom.md) — плитки для пользовательского раздела.
