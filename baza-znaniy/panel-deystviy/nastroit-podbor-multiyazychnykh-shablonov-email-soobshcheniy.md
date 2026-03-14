---
title: "Настройка подбора мультиязычных шаблонов email-сообщений"
description: "Подбор шаблона email на панели действий по языку общения связанного контакта."
keywords: [панель действий, email, шаблон, BaseLanguageRule, BaseLanguageIterator]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Панель действий"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/panel-deystviy/nastroit-podbor-multiyazychnykh-shablonov-email-soobshcheniy/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Панель действий***

[↑ К оглавлению](../../INDEX.md)

# Настройка подбора мультиязычных шаблонов email-сообщений

> **Назначение:** настройка подбора мультиязычного шаблона email на панели действий пользовательского раздела по языку общения связанного контакта при выборе шаблона на вкладке «Сообщение».

В системе существует возможность реализовать собственную логику подбора шаблона email-сообщения на панели действий страницы. Подбор выполняется по специализированным правилам. Если для раздела не установлены правила подбора шаблона email-сообщения, то в таком случае используется системная настройка «Язык сообщений по умолчанию» (DefaultMessageLanguage). 

## Предварительные настройки

Для примера используется пользовательский раздел и панель действий на странице записи. См. [Добавить новый раздел](../razrabotka-prilozheniya/shag-1-sozdanie-razdela.md) и [Добавить инструментальную панель действий](./dobavit-instrumentalnuyu-panel-deystviy.md). 

## Добавление правила выбора языка для шаблона email-сообщения

  1. Перейдите на вкладку «Дизайнер системы» ![Дизайнер системы.svg](../../media/upload/clzdw8vgejg39c4cdqzdydjc0ijv604r.svg), затем «Управление конфигурацией» и выберите нужный пакет для реализации функциональности.
  2. Создайте модуль с исходным кодом. Для этого выберите вкладку «Добавить» → «Исходный код».


Рисунок 1 — Создание модуля 

![Рисунок 1 — Создание модуля](../../media/upload/84ef1xho4jzj08nzl3kd6ojdsto53g0j.bmp)

  3. В новом окне заполните все необходимые поля для настройки модуля с исходным кодом:
     * «Код» — «BpmContactInCustomEntityLanguageRule»;
     * «Заголовок» — «Правило получения языка контакта в пользовательском разделе».


Рисунок 2 — Заполнение полей модуля с исходным кодом 

![Рисунок 2 — Заполнение полей модуля с исходным кодом](../../media/upload/t6uvvu3ddk3biyy6j8rmiuurvd4gqmb9.bmp)

  4. Создайте новый класс для правила выбора языка. Класс должен быть наследован от базового класса **BaseLanguageRule**.
  5. Переопределите базовый метод **GetLanguageId**. Метод должен возвращать идентификатор записи справочника «Язык». В нашем случае метод возвращает идентификатор записи из поля «Язык общения» (**Language**) объекта «Контакт».


Исходный код:

// Контекст: правило выбора языка для шаблона email по полю «Язык общения» контакта пользовательского раздела.
// Предусловия: объект BpmCustomEnt с связью на Contact, у Contact — поле Language.

```csharp
namespace BPMSoft.Configuration
{
    using System;
    using BPMSoft.Core;
    using BPMSoft.Core.Entities;
    
    /// <summary>
    /// Правило получения языка контакта.
    /// </summary>
    public class BpmContactInCustomEntityLanguageRule : BaseLanguageRule
    {
        /// <summary>
        /// Создает сущность <see cref="BpmContactInCustomEntityLanguageRule" />.
        /// </summary>
        public BpmContactInCustomEntityLanguageRule (UserConnection userConnection) : base(userConnection) 
        {
            }   
        
        /// <summary>
        /// Получение языка контакта.
        /// </summary>
        /// <param name="currentId"> Идентификатор текущей записи. </param>
        /// <returns> Идентификатор записи языка. </returns>
        public override Guid GetLanguageId(Guid currentId)
        {
            // Создание экземпляра EntitySchemaQuery для получения полей записи пользовательского раздела.
            var esq = new EntitySchemaQuery(UserConnection.EntitySchemaManager, "BpmCustomEnt");
            // Инициализация поля с идентификатором языка контакта.
            var languageColumn = esq.AddColumn("BpmContact.Language.Id");
            // Получение экземпляра текущей записи.
            Entity currentEntity = esq.GetEntity(UserConnection, currentId);
            // Получение значения идентификатора языка пользователя.
            Guid languageId = currentEntity.GetTypedColumnValue<Guid>(languageColumn.Name);
            return languageId;
            }
        }
    }
```

    
    

## Определение порядка отработки правил выбора языка для шаблона email-сообщения

  1. Создайте модуль с исходным кодом. Для этого выберите вкладку «Добавить» → «Исходный код».


Рисунок 3 — Создание модуля 

![Рисунок 3 — Создание модуля](../../media/upload/84ef1xho4jzj08nzl3kd6ojdsto53g0j.bmp)

  2. В новом окне заполните все необходимые поля для настройки модуля с исходным кодом: 
     * «Код» — «BpmContactInCustomEntityLanguageIterator»;
     * «Заголовок» — «Итератор правил выбора языка контакта пользовательского раздела».


Рисунок 4 — Заполнение полей модуля с исходным кодом 

![Рисунок 4 — Заполнение полей модуля с исходным кодом](../../media/upload/1z2yer6dvev6yj7bo44wv7aqiphxdj9a.bmp)

  3. Создайте новый класс для задания порядка отработки правил выбора языка. Класс должен быть наследован от базового класса **BaseLanguageIterator**.
  4. В конструкторе класса для свойства **LanguageRules** определите порядок отработки правил на поиск языка. Так же последним объектом массива добавьте **DefaultLanguageRule**. Это правило используется для получения языка из системной настройки «Язык сообщений по умолчанию» (DefaultMessageLanguage), в случае если язык не был найден другими, более приоритетными правилами.


Исходный код:

// Контекст: порядок применения правил выбора языка; последним — DefaultLanguageRule (системная настройка).
// Результат: при выборе шаблона сначала проверяется контакт, затем используется язык по умолчанию.

```csharp
namespace BPMSoft.Configuration
{
    using BPMSoft.Core;
    
    /// <summary>
    /// Итератор правил подбора языка для раздела.
    /// </summary>
    public class BpmContactInCustomEntityLanguageIterator: BaseLanguageIterator
    {
        /// <summary>
        /// Устанавливает пользовательское правило в массив правил подбора языка. 
        /// </summary>
        public BpmContactInCustomEntityLanguageIterator(UserConnection userConnection): base(userConnection)
        { 
            // Массив правил выбора языка.
            LanguageRules = new ILanguageRule[] {
                // Пользовательское правило.
                new BpmContactInCustomEntityLanguageRule(UserConnection),
                // Правило по умолчанию.
                new DefaultLanguageRule(UserConnection),
                };
            }
        }
    }
```

    
    

## Привязка итератора правил к пользовательскому разделу

  1. Создайте модуль с исходным кодом. Для этого выберите вкладку «Добавить» → «Исходный код».


Рисунок 5 — Создание модуля 

![Рисунок 5 — Создание модуля](../../media/upload/84ef1xho4jzj08nzl3kd6ojdsto53g0j.bmp)

  2. В новом окне заполните все необходимые поля для настройки модуль с исходным кодом: 
     * «Код» — «BpmCustomEntityLanguageBinder»;
     * «Заголовок» «Привязка модулей подбора языка контакта пользовательского раздела».


Рисунок 6 — Заполнение полей модуля с исходным кодом 

![Рисунок 6 — Заполнение полей модуля с исходным кодом](../../media/upload/xnevbwb60y32hgtfu4l02vo2onlrska9.bmp)

  3. Создайте новый класс для привязки итератора правил к пользовательскому разделу. Класс должен быть наследовать от базового класса **AppEventListenerBase**.
  4. Переопределите базовый метод **OnAppStart** который срабатывает при старте системы. В методе вызовите базовую реализацию метода с помощью **OnAppStart(context)** , а затем с использованием фабрики к пользовательскому разделу добавьте ранее созданный итератор.


Исходный код:

// Контекст: привязка итератора правил языка к объекту пользовательского раздела при старте приложения.
// Результат: для раздела BpmCustomEnt при подборе шаблона email используется BpmContactInCustomEntityLanguageIterator.

```csharp
namespace BPMSoft.Configuration
{
    using BPMSoft.Core.Factories;
    using BPMSoft.Web.Common;
    
    /// <summary>
    /// Привязка итератора правил к пользовательскому разделу.
    /// </summary>
    public class BpmActivityLanguageBinder: AppEventListenerBase
    {
        /// <summary>
        /// Переопределение метода, который срабатывает при запуске системы.
        /// </summary>
        public override void OnAppStart(AppEventContext context)
        {
            // Вызов базовой логики.
            base.OnAppStart(context);
            // Привязка итератора к пользовательскому разделу.
            // BpmCustomEnt — название объекта раздела.
            ClassFactory.Bind<ILanguageIterator, BpmContactInCustomEntityLanguageIterator>("BpmCustomEnt");
            }
        }
    }
```

    
    

## Результат реализации функциональности

После выполнения всех пунктов разработки рекомендуется очистить кэш и обновить страницу. 

В результате для пользовательского раздела была добавлена логика подбора шаблона email-сообщения в зависимости от выбранного языка для записи «Контакт». Для демонстрации примера для контакта «Елисеева Светлана Олеговна» в поле «Язык общения» было заполнено значение «Французский (Франция)». 

Рисунок 7 — Заполнение поля «Язык общения» 

![Рисунок 7 — Заполнение поля «Язык общения»](../../media/upload/w29fjlpyrexabdqcev7i48no1jcqwma9.png)

При выборе шаблона email-сообщения на панели действий пользовательского раздела будет автоматически подставлен шаблон для языка, который является приоритетным у выбранного контакта в поле «Контакт». 

Рисунок 8 — Пример заполнения шаблона email-сообщения 

![Рисунок 8 — Пример заполнения шаблона email-сообщения](../../media/upload/mmnjxd2lm07izyrnkbdbnu0dikwhx1nl.png)

## Ресурсы

[Пакет с реализацией примера (файлы для загрузки)](../../upload/files/README.md)

## Связанные темы

- [Панель действий](panel-deystviy.md) — обзор панели действий.
- [Добавление инструментальной панели действий](dobavit-instrumentalnuyu-panel-deystviy.md) — добавление панели на страницу.
- [Добавление нового канала на инструментальную панель действий](dobavit-novyy-kanal-na-instrumentalnuyu-panel-deystviy.md) — добавление канала.
