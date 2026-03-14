---
title: "Создание отчёта FastReport"
description: "Создание отчёта типа «Быстрый отчёт»: источники данных в JSON, провайдер IFastReportDataSourceDataProvider, шаблон в дизайнере FastReport."
keywords: [FastReport, быстрый отчёт, IFastReportDataSourceDataProvider, провайдер данных]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Отчёты (настройка)"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/otchety-nastroika/sozdat-otchet-fastreport/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Отчёты***

[↑ К оглавлению](../../INDEX.md)

# Создание отчёта FastReport

> **Назначение:** пошаговое создание отчёта FastReport: настройка источников данных (JSON), реализация провайдера данных (IFastReportDataSourceDataProvider), формирование шаблона в дизайнере Быстрых отчётов и загрузка в BPMSoft.

Алгоритм создания отчёта с использованием Быстрых отчётов следующий: 

  1. Установите дизайнер Быстрых отчетов, для этого скачайте [приложение](https://educloud.omnichannel.ru/s/XW2jj1Om4bSmnDi/download).
  2. После установки конструктора быстрых отчетов необходимо [скачать](https://educloud.omnichannel.ru/s/KYbDgIHjRyXE4H0/download) плагин и добавить его в список загружаемых плагинов. Для этого запустите приложение Быстрых отчетов, откройте меню File → Options → Plugins и добавьте загруженный плагин.
  3. Перейдите в дизайнер системы, затем перейдите в раздел «Настройка отчетов».


Рисунок 1 — Настройка отчетов в дизайнере системы 

![Рисунок 1 – Настройка отчетов в дизайнере системы.png](../../media/upload/op5vi44f377gikgzg2v1oyss77g7cm6b.png)  


  4. Добавьте новый отчет, нажав на кнопку «Добавить отчет» и выбрав тип «Быстрый отчет».


Рисунок 2 — Добавление Быстрого отчета 

![2.png](../../media/upload/z6brfivdix6uw68vj0nghdo0v81u3jro.png)

  5. В области настройки параметров отображения нового отчета задайте его заголовок, раздел, к которому относится отчет, а также другие параметры отображения, такие как его видимость в разделе или на странице записи.


Рисунок 3 — Интерфейс настройки быстрого отчета 

![3.png](../../media/upload/bm636ervm8zqtlprufvgfed28gcr0a1o.png)

  6. Укажите источники данных для отчета. В рабочей области страницы настройки отчетов найдите блок «Укажите источники данных для отчета». Здесь вы можете указать источники данных, используемые в отчете, а также задать локализуемые строки в формате JSON.


      
```json
{
    /* Имя провайдера. Класс C# который будет обрабатывать значения для выгрузки отчета. */
    "ProviderName": "ContactAnniversariesReportDataProvider",
    /* Объекты которые будут использованы в построении отчета. */
    "Schemas": {
        /* Указываются все объекты и колонки, которые будут использоваться в отчете. */
        "Contact": {
            /* Имя колонки. */
            "Id": {
                /* Тип колонки. */
                "DataValueType": 0
                },
            "Name": {
                "DataValueType": 1
                },
            "Phone": {
                "DataValueType": 1
                },
            "HomePhone": {
                "DataValueType": 1
                },
            "MobilePhone": {
                "DataValueType": 1
                },
            "OwnerName": {
                "DataValueType": 1
                }
            },
        "ContactAnniversary": {
            /* Указываются связи между объектами (справочные поля). */
            "ContactId": {
                "DataValueType": 10,
                "ReferenceSchemaName": "Contact",
                "ReferenceColumnName": "Id"
                },
            "TypeName": {
                "DataValueType": 1
                },
            "Date": {
                "DataValueType": 8
                }
            },
        /* Локализуемые строки отчета. */
        "LocalizableStrings": {
            /* Имя локализуемой строки и тип. */
            "ContactTitle": {
                "DataValueType": 1
                },
            "ContactNameLabel": {
                "DataValueType": 1
                },
            "ContactOwnerLabel": {
                "DataValueType": 1
                },
            "ContactBusinessPhoneLabel": {
                "DataValueType": 1
                },
            "ContactMobilePhoneLabel": {
                "DataValueType": 1
                },
            "ContactHomePhoneLabel": {
                "DataValueType": 1
                },
            "NoteworthyEventsTitle": {
                "DataValueType": 1
                },
            "NoteworthyEventsDateLabel": {
                "DataValueType": 1
                },
            "NoteworthyEventsTypeLabel": {
                "DataValueType": 1
                }
            }
        }
    }
```

    
    

В параметре ProviderName необходимо указать имя класса провайдера, который описан в пункте 6. В Schemas указываются объекты и их поля для обработки значений отчета. Для справочных полей указываются связи между объектами. В LocalizableStrings определяются строки которые будут обрабатываться в отчете, такие как заголовки таблиц, имена полей и т. д. 

  7. Создайте провайдер данных отчета, который будет реализовывать логику обработки данных для вашего отчета.


      
```csharp
namespace BPMSoft.Configuration
{
    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Threading.Tasks;
    using BPMSoft.Common;
    using BPMSoft.Configuration.Reporting.FastReport;
    using BPMSoft.Core;
    using BPMSoft.Core.Entities;
    using BPMSoft.Core.Factories;
    
    #region Class: ContactAnniversariesReportDataProvider
    
    // Название класса провайдера данных для отчета, логику которого необходимо реализовать.
    [DefaultBinding(typeof(IFastReportDataSourceDataProvider), Name = "ContactAnniversariesReportDataProvider")]
    public class ContactAnniversariesReportDataProvider : IFastReportDataSourceDataProvider
    {
        #region Fields: Private
        
        private readonly Guid _contactEntitySchemaUId = new Guid("16BE3651-8FE2-4159-8DD0-A803D4683DD3");
        private readonly Guid _contactAnniversaryEntitySchemaUId = new Guid("FA36E9A5-C2FC-47B2-B5CB-2B58EF61D4E6");
        
        private readonly string _resourceManagerName = "ContactAnniversariesReportDataProvider";
        
        private readonly string[] _localizableStringNames = new[] {
            "ContactTitle",
            "ContactNameLabel",
            "ContactOwnerLabel",
            "NoteworthyEventsTitle",
            "ContactHomePhoneLabel",
            "ContactMobilePhoneLabel",
            "NoteworthyEventsDateLabel",
            "ContactBusinessPhoneLabel",
            "NoteworthyEventsTypeLabel"
            };
        
        #endregion
        
        #region Methods: Private
        
        private IEnumerable<IReadOnlyDictionary<string, object>> GetContactData(UserConnection userConnection, Guid entitySchemaUId, IEntitySchemaQueryFilterItem filter)
        {
            var entitySchema = userConnection.EntitySchemaManager.GetInstanceByUId(entitySchemaUId);
            EntitySchemaQuery query = new EntitySchemaQuery(entitySchema);
            var idColumn = query.AddColumn("Id");
            query.AddColumn("Name");
            query.AddColumn("Phone");
            query.AddColumn("HomePhone");
            query.AddColumn("MobilePhone");
            var ownerColumn = query.AddColumn("Owner");
            query.Filters.Add(filter);
            EntityCollection collection = query.GetEntityCollection(userConnection);
            var result = new List<IReadOnlyDictionary<string, object>>();
            
            foreach (var entity in collection) {
                var lookupColumn = entity.Schema.Columns.GetByName(ownerColumn.Name);
                result.Add(new Dictionary<string, object> {
                        ["Name"] = entity.GetColumnValue("Name").ToString(),
                        ["Phone"] = entity.GetColumnValue("Phone").ToString(),
                        ["HomePhone"] = entity.GetColumnValue("HomePhone").ToString(),
                        ["MobilePhone"] = entity.GetColumnValue("MobilePhone").ToString(),
                        ["Id"] = entity.GetTypedColumnValue<Guid>(idColumn.Name),
                        ["OwnerName"] = entity.GetTypedColumnValue<string>(lookupColumn.DisplayColumnValueName)
                        });
                }
            
            return result;
            }
        
        private IEnumerable<IReadOnlyDictionary<string, object>> GetContactAnniversaryData(UserConnection userConnection, Guid entitySchemaUId, IEntitySchemaQueryFilterItem filter)
        {
            var entitySchema = userConnection.EntitySchemaManager.GetInstanceByUId(entitySchemaUId);
            EntitySchemaQuery query = new EntitySchemaQuery(entitySchema);
            var dateColumn = query.AddColumn("Date");
            var contactColumn = query.AddColumn("Contact");
            var typeColumn = query.AddColumn("AnniversaryType");
            var subQueryExpression = query.CreateSubEntitySchemaExpression("Contact.Id");
            subQueryExpression.SubQuery.Filters.Add(filter);
            var subFilter = new EntitySchemaQueryFilter(FilterComparisonType.Exists);
            subFilter.RightExpressions.Add(subQueryExpression);
            query.Filters.Add(subFilter);
            EntityCollection collection = query.GetEntityCollection(userConnection);
            var result = new List<IReadOnlyDictionary<string, object>>();
            
            foreach (var entity in collection) {
                var lookupContactColumn = entity.Schema.Columns.GetByName(contactColumn.Name);
                var lookupTypeColumn = entity.Schema.Columns.GetByName(typeColumn.Name);
                result.Add(new Dictionary<string, object> {
                        ["Date"] = entity.GetTypedColumnValue<DateTime>(dateColumn.Name),
                        ["ContactId"] = entity.GetColumnValue(lookupContactColumn.ColumnValueName),
                        ["TypeName"] = entity.GetTypedColumnValue<string>(lookupTypeColumn.DisplayColumnValueName)
                        });
                }
            return result;
            }
        
        private IEntitySchemaQueryFilterItem ExtractFilterFromParameters(UserConnection userConnection,
            Guid entitySchemaUId, IReadOnlyDictionary<string, object> parameters) {
            var managerItem = userConnection.EntitySchemaManager.GetItemByUId(entitySchemaUId);
            return parameters.ExtractEsqFilterFromReportParameters(userConnection, managerItem.Name) ??
            throw new Exception();
            }
        
        private IEnumerable<IReadOnlyDictionary<string, object>> GetLocalizableStrings(UserConnection userConnection) {
            var localizableStrings = _localizableStringNames.ToDictionary(x => x,
                x => (object)(new LocalizableString(userConnection.ResourceStorage, _resourceManagerName,
                        $"LocalizableStrings.{x}.Value")).Value);
            return new[] { localizableStrings };
            }
        
        #endregion
        
        #region Methods: Public
        
        public Task<ReportDataDictionary> GetData(UserConnection userConnection,
            IReadOnlyDictionary<string, object> parameters) {
            var contactFilter = ExtractFilterFromParameters(userConnection, _contactEntitySchemaUId, parameters);
            
            var result = new ReportDataDictionary {
                ["Contact"] = GetContactData(userConnection, _contactEntitySchemaUId, contactFilter),
                ["ContactAnniversary"] = GetContactAnniversaryData(userConnection, _contactAnniversaryEntitySchemaUId, contactFilter),
                ["LocalizableStrings"] = GetLocalizableStrings(userConnection)
                };
            return Task.FromResult(result);
            }
        
        #endregion
        
        }
    
    #endregion
    
    }
```

    
    

Рисунок 4 — Локализуемые строки провайдера 

![4.png](../../media/upload/jweezmy6fkmv7tnjnp4bn7qrwf925c9b.png)

Для создания провайдера данных отчета в Быстрых отчетах вам необходимо выполнить следующие действия: 

  * Создайте схему типа «Исходный код» в вашем пользовательском пакете разработки;
  * Внутри схемы типа «Исходный код» создайте класс сервиса, который будет являться провайдером данных для отчета. Необходимо использовать BPMSoft.Configuration или его вложенное пространство имен;
  * Пометьте класс сервиса атрибутом «DefaultBinding» с типом и именем провайдера. Для Быстрых отчетов используется IFastReportDataSourceDataProvider, а имя должно совпадать с указанным в ProviderName;


Рисунок 5 — Имя провайдера 

![5.png](../../media/upload/rds3cqx20ipjbgyuunpsp60c1sxs3xt5.png)

  * Внутри класса сервиса реализуйте метод GetLocalizableStrings(UserConnection), который обеспечивает мультиязычность полей отчета. В этом методе вы можете определить локализуемые строки, которые будут использоваться в отчете;
  * Реализуйте метод ExtractFilterFromParameters(UserConnection, Guid, IReadOnlyDictionary) в классе сервиса. Этот метод позволяет добавлять фильтры интерфейса для отчета. Вы можете определить логику извлечения фильтров из переданных параметров и добавления их к отчету;
  * Реализуйте метод GetData(UserConnection, IReadOnlyDictionary) в классе сервиса. Этот метод должен возвращать значение типа Task<ReportDataDictionary> и описывать логику получения данных для отчета. В этом методе вы можете использовать UserConnection для выполнения запросов к базе данных и получения необходимых данных для отчета;
  * Опубликуйте схему типа «Исходный код», чтобы она стала доступной в системе.


  8. Скачайте файл с источниками данных, чтобы сформировать шаблон отчета в дизайнере Быстрых отчетов. Для этого в блоке «Скачайте файл с источниками данных и сформируйте шаблон отчета» нажмите кнопку «Скачать файл».


Рисунок 6 — Скачать шаблон на основе данных JSON 

![6.png](../../media/upload/gywtaaugv0ycz8v4dns9pxqqtcujpu9w.png)

Затем откройте скачанный файл в дизайнере Быстрых отчетов и настройте шаблон отчета по вашим требованиям. 

Рисунок 7 — Интерфейс дизайнера Быстрых отчетов 

![Рисунок 7 – Интерфейс дизайнера Быстрых отчетов.png](../../media/upload/n13f3uprevraauk3at7p9hvh7c833bsx.png)  


  9. После настройки шаблона отчета в Быстрых отчетах, загрузите его обратно в систему BPMSoft. В блоке «Загрузите настроенный шаблон отчета» нажмите кнопку «Загрузить файл», выберите файл шаблона и загрузите его в систему.


Рисунок 8 — Результирующий отчет 

![8.png](../../media/upload/cr6izu0ahszhv53f8at9iq3ky47ad5ia.png)

## Приложение Быстрые отчеты

[Скачать приложение Быстрые отчеты](https://educloud.omnichannel.ru/s/XW2jj1Om4bSmnDi/download)  
[Скачать плагин для Быстрых отчетов](https://educloud.omnichannel.ru/s/KYbDgIHjRyXE4H0/download)

## Связанные темы

- [Быстрые отчёты](./otcheti-fastreport.md) — обзор и настройка страницы отчёта.
- [Создание отчёта FastReport с изображением](./sozdat-otchet-fastreport-s-izobrajeniem.md) — отчёт с полем изображения.
