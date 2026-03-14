---
title: "Изменение логики расчёта в воронке продаж"
description: "Изменение типа расчёта воронки продаж с фильтрацией «По количеству»: с количества продаж на количество продуктов в сделке."
keywords: [воронка продаж, виджеты итогов, расчёт, фильтрация по количеству]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Виджеты итогов"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/vidzhety-itogov/izmenit-raschety-v-voronke-prodazh/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Виджеты итогов***

[↑ К оглавлению](../../INDEX.md)

# Изменение логики расчёта в воронке продаж

> **Назначение:** изменение типа расчёта для воронки продаж с фильтрацией «По количеству» — с количества продаж на количество продуктов в сделке.

Воронка продаж — инструмент для измерения эффективности сделок, выявления и устранения проблем в работе отдела продаж. С помощью воронки вы можете анализировать, как переходят сделки от одной стадии к другой, как заполнена воронка, как работают разные менеджеры или подразделения. 

Для случая, если вы хотите добавить отображаемое значение дополнительного поля в выборке данных воронки продаж с фильтрацией «По количеству», в данной статье будет рассмотрен следующий пример: 

_**Пример.** Изменить тип расчета для воронки продаж с типом фильтрации «По количеству» с количества продаж на количество продуктов в сделке._

## Создать класс для изменения логики расчетов

  1. В разделе «Управление конфигурацией» выбрать или создать пользовательский пакет. См. [Создать пользовательский пакет](../rabota-s-paketami/sozdat-polzovatelskiy-paket.md).
  2. Добавьте элемент «Модуль» при помощи кнопки «+Добавить» с панели инструментов раздела конфигурация.


Рисунок 1 — Добавить «Модуль» 

![Рисунок 1 — Добавить «Модуль»](../../media/upload/5zrv8aohpg1d39x5my0e5cdpp1n3ano3.png)  



  3. В открывшемся окне **свойств** нового «Модуля» заполните обязательные поля: 
     * «Код» — «UsrFunnelByProductCountDataProvider».
     * «Заголовок» — «Провайдер расчета для воронки по количеству продуктов».


Рисунок 2 — Свойства модуля провайдера расчетов 

![Рисунок 2 — Свойства модуля провайдера расчетов](../../media/upload/7d5es3ygb3tgjdl3zdpxwnrgbwiik277.png)  



  4. Добавьте локализируемые строки для названий лейблов на модели отображения воронки: «Количество продуктов» и «Количество продаж»: 
     * В узле «Локализируемые строки» панели инструментов редактора схем, при помощи кнопки «+» добавьте две локализируемые строки со следующими свойствами: 
       * «Код» — «UsrFunnelProductionCaption», «Значение» — «Количество продуктов».


Рисунок 3 — Свойства локализируемой строки «Количество продуктов» 

![Рисунок 3 — Свойства локализируемой строки «Количество продуктов»](../../media/upload/wjm20x4pl61vjr1898z8o5fqb41r9n4s.png)


      * «Код» — «UsrFunnelOpportunityCaption», «Значение» — «Количество продаж».


Рисунок 4 — Свойства локализируемой строки «Количество продаж» 

![Рисунок 4 — Свойства локализируемой строки «Количество продаж»](../../media/upload/n8spupvhwrdn41wuhfb4aq5zukl1qf2p.png)


      * Подтверждайте создание новых локализируемых строк при помощи кнопки «Добавить».


  5. Реализуйте логику расчета для нового класса провайдера: 
     * Создайте класс «UsrFunnelByProductCountDataProvider», наследующийся от «FunnelBaseDataProvider».
     * Переопределитеметоды: 
       * **addQueryColumns** — для изменения выборки записей.
       * **getSeriesDataConfigByItem** — для обработки одной записи.
       * **prepareFunnelResponseCollection** — для обработки нескольких записей.
       * **applyFunnelPeriodFilters** — для установки фильтрации по выборке.


UsrFunnelByProductCountDataProvider.js
      
```javascript
define("UsrFunnelByProductCountDataProvider", ["UsrFunnelByProductCountDataProviderResources",
        "FunnelBaseDataProvider"],
    function(resources) {
        // Определение нового провайдера расчетов.
        Ext.define("BPMSoft.configuration.UsrFunnelByProductCountDataProvider", {
                // Наследование от базового провайдера.
                extend: "BPMSoft.FunnelBaseDataProvider",
                // Сокращенное имя нового провайдера
                alternateClassName: "BPMSoft.UsrFunnelByProductCountDataProvider",
                // Метод для обработки всей коллекции.
                prepareFunnelResponseCollection: function(collection) {
                    this.callParent(arguments);
                    },
                // Расширение метода базового модуля FunnelBaseDataProvider. 
                // Устанавливает колонку количества продуктов для выборки данных.
                addQueryColumns: function(entitySchemaQuery) {
                    // Вызов родительского метода.
                    this.callParent(arguments);
                    // Добавляет в выборку колонку количества продуктов
                    entitySchemaQuery.addAggregationSchemaColumn("[OpportunityProductInterest:Opportunity].Quantity",
                        BPMSoft.AggregationType.SUM, "ProductsAmount");
                    },
                // Расширение метода базового класса FunnelBaseDataProvider.
                // Устанавливает фильтрацию для выборки
                applyFunnelPeriodFilters: function(filterGroup) {
                    // Вызов родительского метода.
                    this.callParent(arguments);
                    // Создает группу фильтров.
                    let endStageFilterGroup = BPMSoft.createFilterGroup();
                    // Устанавливает тип оператора для группы.
                    endStageFilterGroup.logicalOperation = BPMSoft.LogicalOperatorType.OR;
                    // Добавляет фильтр, который указывает, что стадия на продаже еще не окончена.
                    endStageFilterGroup.addItem(
                        BPMSoft.createColumnIsNullFilter(this.getDetailColumnPath("DueDate")));
                    // Добавляет фильтр, который указывает, что стадия на продаже является завершающей.
                    endStageFilterGroup.addItem(
                        BPMSoft.createColumnFilterWithParameter(BPMSoft.ComparisonType.EQUAL,
                            this.getDetailColumnPath("Stage.End"), true, BPMSoft.DataValueType.BOOLEAN));
                    filterGroup.addItem(endStageFilterGroup);
                    },
                // Расширение метода базового модуля FunnelBaseDataProvider. 
                // Обрабатывает данные для стадий в воронке.
                getSeriesDataConfigByItem: function(responseItem) {
                    // Объект, хранящий локализируемые строки.
                    let lcz = resources.localizableStrings;
                    // Получает объект данных стадии из родительского метода.
                    let config = this.callParent(arguments);
                    // Получает данные о количестве продуктов в продаже из результата выборки.
                    let products = responseItem.get("ProductsAmount");
                    products = Ext.isNumber(products) ? products : 0;
                    // Форматирует строки.
                    let name = Ext.String.format("{0}<br/>{1}: {2}<br/>{3}: {4}",
                        config.menuHeaderValue, lcz.UsrFunnelOpportunityCaption, config.y, lcz.UsrFunnelProductionCaption, products);
                    let displayValue = Ext.String.format("<br/>{0}: {1}", lcz.UsrFunnelProductionCaption, products);
                    // Устанавливает новые данные в объект данных и возвращает его.
                    return Ext.apply(config, {
                            name: name,
                            displayValue: displayValue
                            });
                    }
                });
        });
```

    
    

Примените внесенные изменения при помощи кнопки «Сохранить». 

## Реализовать замещающую модель представления воронки продаж

  1. Убедитесь в том, что выбран **пакет** , в котором велись предыдущие шаги разработки.
  2. В разделе управления конфигурацией создайте замещающую модель представления графика воронки продаж «FunnelChartSchema»:


Рисунок 5 — Добавить замещающую модель представления 

![Рисунок 5 — Добавить замещающую модель представления](../../media/upload/2k5r1yfxgj2z3zupyn53babqhrwl3ryg.png)


  3. В качестве родительского объекта выберите схему модели представления графика воронки продаж «FunnelChartSchema».


Рисунок 6 — Свойства замещающей модели представления воронки продаж 

![6.png](../../media/upload/xn4c3mop3sx8sl17uzy7b5n8seeyx366.png)


  4. Укажите в зависимостях модуля новый провайдер для расчетов «UsrFunnelByProductCountDataProvider»
  5. Реализуйте логику отображения графика воронки продаж.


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
                    byCount.item.className = "BPMSoft.UsrFunnelByProductCountDataProvider";
                    return config;
                    }
                }
            };
        });
```

    
    

Примените внесенные изменения при помощи кнопки «Сохранить». 

## Результат выполнения примера 

После внесения изменений в вышеописанные схемы воронка продаж «По количеству» будет выглядеть следующим образом: 

Рисунок 7 — Результат выполнения примера 

![Рисунок 7 — Результат выполнения примера](../../media/upload/uc0ukmb67srfl0nj1x4b7rv0azy5lpyd.png)


## Связанные темы

- [Виджеты итогов](vidzhety-itogov.md) — обзор виджетов итогов.
- [Настройка дополнительной фильтрации для воронки](nastroit-dopolnitelnuyu-filtraciyu-dlya-voronki.md) — фильтрация воронки.
