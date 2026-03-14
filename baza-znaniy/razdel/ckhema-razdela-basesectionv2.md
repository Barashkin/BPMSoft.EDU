---
title: "Схема раздела BaseSectionV2"
description: "Базовая схема модели представления раздела: сообщения, атрибуты, методы и переопределение."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Раздел"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/razdel/ckhema-razdela-basesectionv2/?version=1.9"
related_classes: [BaseSectionV2, BaseDataView]
---
*[База знаний](../../INDEX.md) \| **Раздел***

[↑ К оглавлению](../../INDEX.md)

# Схема раздела BaseSectionV2

> **Назначение:** BaseSectionV2 — базовая реализация модели представления раздела (грид, фильтры, аналитика, действия). Все схемы разделов наследуются от неё (см. Base/docs/client/pages-sections-details.md).

**BaseSectionV2** — базовая реализация модели представления раздела. Реализация схемы раздела находится в пакете **NUI** и наследуется от схемы **BaseDataView**. Все схемы разделов наследованы от схемы **BaseSectionV2**. 

## Сообщения базовой схемы раздела

Таблица 1 — Сообщения базового раздела 

Наименование  |  Тип сообщения  |  Направление  |  Описание   
---|---|---|---  
RerenderModule  |  Адресное  |  Публикация  |  Перезагрузка модуля   
ReloadDataOnRestore  |  Широковещательное  |  Подписка  |  Указывает на необходимость перезагрузки данных при следующей перезагрузке   
SelectedPackageResult  |  Адресное  |  Подписка  |  Выбранный результат   
  
Типы сообщений представлены перечислением **BPMSoft.core.enums.MessageMode** , а направления сообщений — перечислением **BPMSoft.core.enums.MessageDirectionType**. 

## Атрибуты базовой схемы раздела

Таблица 2 — Атрибуты базовой схемы раздела 

Атрибут  |  Тип  |  Описание   
---|---|---  
ChartEditSchemaName  |  TEXT  |  Наименование текущей схемы редактирования диаграммы   
IsEmptyChart  |  BOOLEAN  |  Логический признак пустой схемы   
AnalyticsChartActiveRow  |  GUID  |  Идентификатор активной записи схемы аналитики   
AnalyticsGridData  |  COLLECTION  |  Коллекция модулей аналитики раздела   
IsAnalyticsPrintButtonVisible  |  BOOLEAN  |  Логическое значение видимости кнопки печати аналитической формы   
AnalyticsData  |  COLLECTION  |  Коллекция данных аналитики раздела   
IsAnalyticsAction  
ButtonsContainerVisible  |  BOOLEAN  |  Логическое значение видимости контейнера «AnalyticsModeActionButtonsRightContainer», который включает в себя список действий «Настройка вида»   
AnalyticsDataViewName  |  TEXT  |  Содержит наименование раздела аналитики   
IsBindDataActionVisible  |  BOOLEAN  |  Логическое значение привязки данных   
  
Все типы данных для атрибутов находятся в перечислении **BPMSoft.core.enums.DataValueType.**

## Методы базовой схемы раздела

  * **checkCanManageAnalytics()** — Проверяет, есть ли у пользователя разрешение на выполнение CRUD-операций с представлением аналитики. Доступ устанавливается системной настройкой «Настройка аналитики»;
  * **onCanManageAnalytics(result)** — Устанавливает значение для атрибута «CanManageAnalytics», в зависимости от значения системных настроек «Отображать Демо cсылки» и «Настройка аналитики».


## Переопределение базовой схемы раздела

Переопределение базовой схемы раздела позволяет изменять базовую или добавлять новую функциональность для всех разделов системы. При переопределении базовой схемы стоит учитывать, что функциональность должна корректно работать на всех разделах. Ниже приведен пример добавления фильтра по полю «Дата создания». 

Код замещающей схемы «BaseSectionV2»
      
```javascript
define("BaseSectionV2", ["BaseFiltersGenerateModule"], function(BaseFiltersGenerateModule) {
        return {
            /**
            * Методы модели представления раздела.
            */
            methods: {
                /**
                * Инициализирует фиксированные фильтры при загрузке страницы. 
                */
                initFixedFiltersConfig: function() {
                    /* Создает конфигурационный объект. */
                    const fixedFilterConfig = {
                        /* В качестве схемы объекта для фиксированных фильтров указывается схема объекта раздела. */
                        entitySchema: this.entitySchema,
                        /* Массив фильтров. */
                        filters: [
                            /* Фильтр периода. */
                            {
                                /* Название фильтра. */
                                name: "PeriodFilter",
                                /* Заголовок фильтра. */
                                caption: this.get("Resources.Strings.BpmPeriodFilterCaption"),
                                /* Тип данных — дата. */
                                dataValueType: this.BPMSoft.DataValueType.DATE,
                                /* Дата начала периода фильтрации. */
                                startDate: {
                                    /* Фильтрация по полю [Дата создания]. */
                                    columnName: "CreatedOn"
                                    },
                                /* Дата завершения периода фильтрации. */
                                dueDate: {
                                    /* Фильтрация по полю [Дата создания]. */
                                    columnName: "CreatedOn"
                                    }
                                }
                            ]
                        };
                    /* Атрибуту [FixedFilterConfig] присваивается ссылка на созданный конфигурационный объект. */
                    this.set("FixedFilterConfig", fixedFilterConfig);
                    }
                }
            };
        });
```

    
    

Поле «Дата создания» является полем базового объекта **BaseEntity** , благодаря чему фильтр будет корректно отрабатывать на всех разделах системы. 

Рисунок 1 — Пример отображения фильтра по полю «Дата создания» 

![Рисунок 1 — Пример отображения фильтра по полю «Дата создания»](../../media/upload/pdxfw9gpveq4at2q5fldr3x13827u6c1.png)

## Связанные темы

- [Настройка блока быстрых фильтров раздела](./nastroit-blok-bystrykh-filtrov-razdela.md)
- [Раздел](razdel.md)
- [Добавление в раздел нового представления](./dobavit-v-razdel-novoe-predstavlenie.md)
