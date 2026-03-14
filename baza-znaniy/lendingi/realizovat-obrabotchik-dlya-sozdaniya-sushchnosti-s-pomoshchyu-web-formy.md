---
title: "Реализация обработчика для создания сущности с помощью web-формы"
description: "Класс IGeneratedWebFormPreProcessHandler, регистрация в WebFormProcessHandlers или справочнике."
keywords: [лендинг, IGeneratedWebFormPreProcessHandler, WebFormProcessHandlers, FormData]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Лендинги"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/lendingi/realizovat-obrabotchik-dlya-sozdaniya-sushchnosti-s-pomoshchyu-web-formy/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Лендинги***

[↑ К оглавлению](../../INDEX.md)

# Реализация обработчика для создания сущности с помощью web-формы

> **Назначение:** реализация пользовательского обработчика (IGeneratedWebFormPreProcessHandler) для предобработки данных формы лендинга и регистрация в справочнике «Обработчики веб-форм».

1. Для реализации пользовательского обработчика в конфигурацию необходимо добавить схему «Исходный код» (Рисунок 1).


Рисунок 1 — Добавить исходный код 

![](../../media/upload/k9jg8a0lqljzzqwqhcvzyruxyjao0fsv.png)  


  2. Для реализации класса пользовательского обработчика необходимо: 
     1. Использовать пространство имен BPMSoft.Configuration;
     2. Добавить необходимые директивы (using), которые задействованы в классе;
     3. Унаследовать класс от  _IGeneratedWebFormPreProcessHandler_ ;
     4. Реализовать метод  _Execute()_.


Пример для создания контакта представлен ниже. 
      
```csharp
namespace BPMSoft.Configuration
{
    using System;
    using System.Linq;
    using Core.Entities;
    using Core;
    using GeneratedWebFormService;
    
    // Обработчик кастомной web-формы.
    public class CustomWebFormEventTargetPreProcessHandler: IGeneratedWebFormPreProcessHandler
    {
        /* Пользовательское подключение. */
        private UserConnection _userConnection { get; set; }
        /* Данные формы. */
        private FormData _formData { get; set; }
        
        /* Создать контакт перед обработкой данных формы лендинга. */
        protected void CreateContact() {
            
            EntitySchema contactSchema = _userConnection.EntitySchemaManager.GetInstanceByName(nameof(Contact));
            Entity contact = contactSchema.CreateEntity(_userConnection);
            contact.SetDefColumnValues();
            /* Заполняем "Имя" создаваемого контакта данными из формы. */
            contact.SetColumnValue("Name", this._formData.formFieldsData
                .FirstOrDefault(x => x.name == "Name"));
            
            contact.Save(false);
            }
        
        /* Переопределяем метод интерфейса.*/
        public FormData Execute(UserConnection userConnection, FormData formData,
            IWebFormImportParamsGenerator paramsGenerator) {
            _userConnection = userConnection;
            _formData = formData;
            /* Обрабатываем данные формы. Создаем контакт с полученным именем*/
            CreateContact();
            return formData;
            }
        }
    }
```

    
    

  3. Зарегистрировать пользовательский обработчик в базе данных:
     * С помощью справочника:
       1. Откройте дизайнер системы и перейдите в раздел «Справочники» (Рисунок 2).

Рисунок 2 — Раздел «Справочники» в дизайнере системы 

![](../../media/upload/zqj3g59txd1vmbiderb79rweu37ugqe8.png)  


           2. Добавьте новую запись в справочник «Обработчики веб-форм». Если этот справочник не создан, зарегистрируйте его на основании существующего объекта, указав объект «Обработчики веб-форм». См. [Создание справочника](../spravochniki/nastroyka-spravochnikov.md).
           3. Заполните необходимые поля в записи: 
              * «Имя объекта» — «EventTarget»;
              * «Полное имя класса» — «BPMSoft.Configuration.CustomWebFormEventTargetPreProcessHandler, BPMSoft.Configuration»;
              * Установите флаг «Активный» (isActive).
        2. С помощью SQL-запроса — Для регистрации пользовательского обработчика через SQL-запрос выполните следующий запрос:

Microsoft SQL
         
```sql
INSERT INTO WebFormProcessHandlers (Id, EntityName, FullClassName, IsActive)
VALUES (NEWID(), N'EventTarget', 'BPMSoft.Configuration.CustomWebFormEventTargetPreProcessHandler, BPMSoft.Configuration', 1)
```


Если пользовательская схема наследует функциональность коробочного обработчика и базовая логика вызывается из вашей схемы, то коробочный обработчик следует отключить (убрать флаг «Активный» (isActive) или в запросе заменить 1 на 0). 

Таким образом, при получении данных от формы лендинга будет создаваться контакт с указанным именем. 


## Связанные темы

- [Настройка web-формы для создания пользовательского объекта](./nastroit-web-formu-dlya-sozdaniya-polzovatelskogo-obekta.md) — форма для контрагента и др.
