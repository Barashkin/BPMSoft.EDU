---
title: "Настройка дополнительной фильтрации для воронки"
description: "Фильтрация данных воронки продаж «По количеству»: в воронку попадают только продажи контрагентам."
keywords: [воронка продаж, фильтрация, виджеты итогов]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Виджеты итогов"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/vidzhety-itogov/nastroit-dopolnitelnuyu-filtraciyu-dlya-voronki/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Виджеты итогов***


[↑ К оглавлению](../../INDEX.md)

# Настройка дополнительной фильтрации для воронки

> **Назначение:** настройка фильтрации данных воронки продаж (тип «По количеству») так, чтобы в воронку попадали только продажи контрагентам.

**Пример.**_Изменить тип фильтрации данных для воронки продаж с типом фильтрации «По количеству_ » таким образом, чтобы в воронку попадали только продажи контрагентам.  


## Создать класс для изменения логики расчетов

  1. В разделе «Управление конфигурацией» выбрать или создать пользовательский пакет. См. [Создать пользовательский пакет](../rabota-s-paketami/sozdat-polzovatelskiy-paket.md).
  2. Добавьте элемент «Модуль» при помощи кнопки «+ Добавить» с панели инструментов раздела конфигурация.


Рисунок 1 — Добавить «Модуль» 

![Рисунок 1 — Добавить «Модуль»](../../media/upload/5zrv8aohpg1d39x5my0e5cdpp1n3ano3.png)


  3. В открывшемся окне **свойств** нового «Модуля» заполните обязательные поля: 
     * «Код» — «UsrFunnelByCountDataProvider»;
     * «Заголовок» — «Провайдер расчета для воронки по количеству».


Рисунок 2 — Свойства модуля провайдера расчетов 

![Рисунок 2 — Свойства модуля провайдера расчетов](../../media/upload/jx83a1ke2xk64w47t5jkd9ooo11peyqf.png)  



  4. Реализуйте логику расчета для нового класса провайдера: 
     * Создайте класс «UsrFunnelByCountDataProvider», наследующийся от «FunnelBaseDataProvider»;
     * Переопределите метод: «getFunnelFixedFilters» — для изменения выборки записей.


UsrFunnelByCountDataProvider.js
      
```javascript
define("UsrFunnelByCountDataProvider", ["UsrFunnelByCountDataProviderResources",
        "FunnelByCountDataProvider"],
    function(resources) {
        Ext.define("BPMSoft.configuration.UsrFunnelByCountDataProvider", {
                extend: " BPMSoft.FunnelByCountDataProvider",
                alternateClassName: " BPMSoft.UsrFunnelByCountDataProvider",
                getFunnelFixedFilters: function() {
                    var esqFiltersGroup = this.callParent(arguments);
                    // Добавляет фильтр, который указывает, что в продаже клиентом указан контрагент.
                    esqFiltersGroup.addItem(
                        BPMSoft.createColumnIsNotNullFilter("Account"));
                    return esqFiltersGroup;
                    }
                });
        });
```

    
    

Примените внесенные изменения при помощи кнопки «Сохранить». 

## Реализовать замещающую модель представления воронки продаж

  1. Убедитесь в том, что выбран **пакет** , в котором велись предыдущие шаги разработки.
  2. В разделе управления конфигурацией создайте замещающую модель представления графика воронки продаж «FunnelChartSchema»:


Рисунок 3 — Добавить замещающую модель представления 

![Рисунок 3 — Добавить замещающую модель представления](../../media/upload/2k5r1yfxgj2z3zupyn53babqhrwl3ryg.png)


  * В качестве родительского объекта выберите схему модели представления графика воронки продаж «FunnelChartSchema»;


Рисунок 4 — Свойства замещающей модели представления воронки продаж 

![Рисунок 4 — Свойства замещающей модели представления воронки продаж](../../media/upload/bi3sri2im7hl8n5qbq0h204pkhf04yfc.png)


  * Укажите в зависимостях модуля новый провайдер для расчетов «UsrFunnelByCountDataProvider»;  

  * Реализуйте логику отображения графика воронки продаж.


FunnelChartSchema.js
      
```javascript
define("FunnelChartSchema", ["UsrFunnelByProductCountDataProvider"],
    function() {
        return {
            entitySchemaName: "Opportunity",
            methods: {
                getProvidersCollectionConfig: function() {
                    // Вызывает родительский метод.
                    // Возвращает массив провайдеров.
                    let config = this.callParent();
                    // Ищет провайдер данных в срезе по количеству продаж.
                    let byCount = BPMSoft.findItem(config, {tag: "byNumberConversion"});
                    // Заменяет на новый класс.
                    byCount.item.className = "BPMSoft.UsrFunnelByCountDataProvider";
                    return config;
                    }
                }
            };
        });
```

    
    

Примените внесенные изменения при помощи кнопки «Сохранить». 

## Результат выполнения примера

После внесения изменений в описанные выше схемы воронка продаж «По количеству» будет учитывать только продажи контрагентам. 

Рисунок 5 — Результат выполнения примера 

![Рисунок 5 — Результат выполнения примера](../../media/upload/63i81wf63c9sbj8hz2pr1546ktp4u8j7.png)


## Связанные темы

- [Виджеты итогов](vidzhety-itogov.md) — обзор виджетов итогов.
- [Изменение логики расчёта в воронке продаж](izmenit-raschety-v-voronke-prodazh.md) — изменение расчётов воронки.
