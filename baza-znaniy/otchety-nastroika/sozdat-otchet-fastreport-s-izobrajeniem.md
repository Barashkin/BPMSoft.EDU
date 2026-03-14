---
title: "Создание отчёта FastReport с изображением"
description: "Создание отчёта FastReport с полем изображения: провайдер ContactInfoProvider, тип DataValueType 14, BindableControl Picture в шаблоне."
keywords: [FastReport, изображение, провайдер данных, Photo]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Отчёты (настройка)"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/otchety-nastroika/sozdat-otchet-fastreport-s-izobrajeniem/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Отчёты***

[↑ К оглавлению](../../INDEX.md)

# Создание отчёта FastReport с изображением

> **Назначение:** создание отчёта FastReport, включающего поле изображения (например, фото контакта): конфигурация Schemas с DataValueType 14, провайдер с GetData и вывод изображения в шаблоне (Picture).

Алгоритм создания отчёта с использованием Быстрых отчётов следующий: 

  1. Установите дизайнер Быстрых отчетов, для этого скачайте [приложение](https://educloud.omnichannel.ru/s/XW2jj1Om4bSmnDi/download).
  2. После установки конструктора быстрых отчетов необходимо [скачать](https://educloud.omnichannel.ru/s/KYbDgIHjRyXE4H0/download) плагин и добавить его в список загружаемых плагинов. Для этого запустите приложение Быстрых отчетов, откройте меню File → Options → Plugins и добавьте загруженный плагин.
  3. Перейдите в дизайнер системы, затем перейдите в раздел «Настройка отчетов».


Рисунок 1 — Настройка отчетов в дизайнере системы 

![](../../media/upload/venxragawezxogyd3ac1i9ts64xn3cmm.png)

  4. Добавьте новый отчет, нажав на кнопку «Добавить отчет» и выбрав тип «Быстрый отчет».


Рисунок 2 — Добавление Быстрого отчет 

![2.png](../../media/upload/z6brfivdix6uw68vj0nghdo0v81u3jro.png)

  5. В области настройки параметров отображения нового отчета задайте его заголовок, раздел, к которому относится отчет, а также другие параметры отображения, такие как его видимость в разделе или на странице записи.


Рисунок 3 — Стандартная страница настройки Контакта 

![3.png](../../media/upload/nztxssb0hf09f2eq6hdk8d31ysokap38.png)

  6. Укажите источники данных для отчета. В рабочей области страницы настройки отчетов найдите блок «Укажите источники данных для отчета». Здесь вы можете указать источники данных, используемые в отчете, а также задать локализуемые строки в формате JSON.


      
```json
{
    /* Название класса провайдера данных. */
    "ProviderName": "ContactInfoProvider",
    "Schemas": {
        "Data": {
            "Name": {
                "DataValueType": 1
                },
            "Photo": {
                "DataValueType": 14
                }
            },
        /* Добавляется для локализации. */
        "LocalizableStrings": {
            "NameLabel": {
                "DataValueType": 1
                },
            "PhotoLabel": {
                "DataValueType": 1
                }
            }
        }
    }
```

    
    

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
    
    // Название класса провайдера данных для отчета, логику которого необходимо реализовать.
    [DefaultBinding(typeof(IFastReportDataSourceDataProvider), Name = "ContactInfoProvider")]
    public class ContactInfoProvider : IFastReportDataSourceDataProvider
    {
        // Название схемы c исходным кодом.
        private readonly string _resourceManagerName = "BpmContactInfoSourceCode";
        // Локализуемые строки исходного кода.
        private readonly string[] _localizableStringNames = new[] 
        {
            "NameLabel",
            "PhotoLabel"
            };
        
        // Заполнение колонок в отчете.
        private IEnumerable<IReadOnlyDictionary<string, object>> GetData(UserConnection userConnection, IEntitySchemaQueryFilterItem filter)
        {
            // Запрос данных из базы.
            var esq = new EntitySchemaQuery(userConnection.EntitySchemaManager, "Contact");
            // Добавление колонок в запрос.
            var nameColumn = esq.AddColumn("Name").OrderByDesc();
            var photoColumn = esq.AddColumn("Photo.Data");
            // Добавление созданного фильтра.
            esq.Filters.Add(filter);
            return esq.GetEntityCollection(userConnection)
            // Формируем словарь для передачи данных.
            .Select(x => new Dictionary
                {
                    ["Name"] = x.GetTypedColumnValue(nameColumn.Name),
                    ["Photo"] = x.GetStreamValue(photoColumn.Name)?.ToArray()
                    });
            }
        
        // Локализация заголовков отчета.
        private IEnumerable<IReadOnlyDictionary<string, object>> GetLocalizableStrings(UserConnection userConnection)
        {
            // Получааем локализуемые строки из файла исходного кода.
            var localizableStrings = _localizableStringNames.ToDictionary(x => x,
                x => (object)(new LocalizableString(userConnection.ResourceStorage, _resourceManagerName,
                        $"LocalizableStrings.{x}.Value")).Value);
            return new[] { localizableStrings };
            }
        55.         // Добавление фильтров интерфейса.
        private IEntitySchemaQueryFilterItem ExtractFilterFromParameters(UserConnection userConnection, IReadOnlyDictionary parameters)
        {
            return parameters.ExtractEsqFilterFromReportParameters(userConnection, "Contact") ?? throw new Exception();
            }
        61.         // Получить данные.
        public Task GetData(UserConnection userConnection, IReadOnlyDictionary parameters)
        {
            var filter = ExtractFilterFromParameters(userConnection, parameters);
            //Формируем объект данных для печатной формы.
            var result = new ReportDataDictionary
            {
                // Заполняем колонки в отчете.
                ["Data"] = GetData(userConnection, filter),
                ["LocalizableStrings"] = GetLocalizableStrings(userConnection)
                };
            return Task.FromResult(result);
            }
        }
    }
```

    
    

Для создания провайдера данных отчета в Быстрых отчетах вам необходимо выполнить следующие действия: 

  * Создайте схему типа «Исходный код» в вашем пользовательском пакете разработки;
  * Внутри схемы типа «Исходный код» создайте класс сервиса, который будет являться провайдером данных для отчета. Необходимо использовать **BPMSoft.Configuration** или его вложенное пространство имен;
  * Пометьте класс сервиса атрибутом «DefaultBinding» с типом и именем провайдера. Для Быстрых отчетов используется **IFastReportDataSourceDataProvider** , а имя должно совпадать с указанным в ProviderName;


Рисунок 4 — Атрибут «DefaultBinding» 

![4.png](../../media/upload/hyw5ywaoi7vzud46n6rfxkqhzuskm18p.png)

  * Внутри класса сервиса реализуйте метод **GetLocalizableStrings(UserConnection)** , который обеспечивает мультиязычность полей отчета. В этом методе вы можете определить локализуемые строки, которые будут использоваться в отчете;
  * Реализуйте метод **ExtractFilterFromParameters(UserConnection, Guid, IReadOnlyDictionary)** в классе сервиса. Этот метод позволяет добавлять фильтры интерфейса для отчета. Вы можете определить логику извлечения фильтров из переданных параметров и добавления их к отчету;
  * Реализуйте метод **GetData(UserConnection, IReadOnlyDictionary)** в классе сервиса. Этот метод должен возвращать значение типа Task<ReportDataDictionary> и описывать логику получения данных для отчета. В этом методе вы можете использовать UserConnection для выполнения запросов к базе данных и получения необходимых данных для отчета;
  * Опубликуйте схему типа «Исходный код», чтобы она стала доступной в системе.


  8. Скачайте файл с источниками данных, чтобы сформировать шаблон отчета в дизайнере Быстрых отчетов. Для этого в блоке «Скачайте файл с источниками данных и сформируйте шаблон отчета» нажмите кнопку «Скачать файл». Затем откройте скачанный файл в дизайнере Быстрых отчетов и настройте шаблон отчета по вашим требованиям.
  9. Обратите внимание, что для картинки необходимо установить BindableControl – Picture, чтобы на шаблоне поле приняло вид картинки.


Рисунок 5 — Интерфейс дизайнера Быстрых отчетов 

![5.png](../../media/upload/8dmpm8sl2rm12zs5vc0voeuztze9t8il.png)

  10. После настройки шаблона отчета в Быстрых отчетах, загрузите его обратно в систему BPMSoft. В блоке «Загрузите настроенный шаблон отчета» нажмите кнопку «Загрузить файл», выберите файл шаблона и загрузите его в систему.


Рисунок 6 — Результирующий отчет 

![6.png](../../media/upload/s7ye4y9ue2h45e8xhi7ru3tt3tkgngja.png)

## Приложение Быстрые отчеты

[Скачать приложение Быстрые отчеты](https://educloud.omnichannel.ru/s/XW2jj1Om4bSmnDi/download)  
[Скачать плагин для Быстрых отчетов](https://educloud.omnichannel.ru/s/KYbDgIHjRyXE4H0/download)

## Связанные темы

- [Быстрые отчёты](./otcheti-fastreport.md) — обзор.
- [Создание отчёта FastReport](./sozdat-otchet-fastreport.md) — базовый сценарий без изображений.
