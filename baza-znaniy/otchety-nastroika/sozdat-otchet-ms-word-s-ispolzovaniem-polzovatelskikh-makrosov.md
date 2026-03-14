---
title: "Создание отчёта Microsoft Word с использованием пользовательских макросов"
description: "Создание отчёта MS Word и реализация пользовательского макроса: класс с IExpressionConverter и атрибутом ExpressionConverter."
keywords: [отчёт MS Word, пользовательский макрос, IExpressionConverter, ExpressionConverter]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Отчёты (настройка)"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/otchety-nastroika/sozdat-otchet-ms-word-s-ispolzovaniem-polzovatelskikh-makrosov/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Отчёты***

[↑ К оглавлению](../../INDEX.md)

# Создание отчёта Microsoft Word с использованием пользовательских макросов

> **Назначение:** добавление пользовательского макроса в отчёт MS Word через схему «Исходный код»: класс, наследующий IExpressionConverter, атрибут ExpressionConverter и метод Evaluate.

Для создания нового отчёта в MS Word необходимо: 

  1. Перейдите в дизайнер системы, затем перейдите в раздел «Настройка отчетов».


Рисунок 1 — Настрока отчетов 

![Рисунок 1 — Настрока отчетов](../../media/upload/wijax6lr3d8haan068lbu7a71xiw781v.png)

  2. Добавьте новый отчет, нажав на кнопку «Добавить отчет» и выбрав тип «MS Word».


Рисунок 2 — MS Word 

![Рисунок 2 — MS Word](../../media/upload/lyq66tfovwy3xhpq266wr0bcpk1juzv9.png)

  3. В области настройки параметров отображения нового отчета задайте его заголовок, раздел, к которому относится отчет, а также другие параметры отображения, такие как его видимость в разделе или на странице записи.


Рисунок 3 — Основные параметры отчета 

![Рисунок 3 — Основные параметры отчета](../../media/upload/8ronb1aihcqn10pchkh60ive49sbxkbi.png)

  4. В блоке «Поля отчета» добавьте поля, которые необходимо отобразить в отчете. Для этого нажмите «Добавить поле отчета» и в списке выберите ФИО, Адрес и Возраст.


Рисунок 4 — Добавление поля отчета 

![Рисунок 4 — Добавление поля отчета](../../media/upload/xevkup0d8snffn3sx3ni27vn5x0u3k99.png)

  5. Для реализации пользовательского макроса в конфигурацию неоходимо добавить схему «Исходный код».


Рисунок 5 — Исходный код 

![Рисунок 5 — Исходный код](../../media/upload/0bjnqk8d2osev4yih1l438yiawb135tn.png)

  6. Для реализации класса макроса необходимо: 
     * Унаследовать класс макроса от IexpressionConverter;
     * Пометить класс макроса атриббутом ExpressionConverter в котором указать псевдоним, по которому будет формироваться шаблон;
     * Переопределить метод Evaluate;
     * Использовать namespace BPMSoft.Configuration.


Пример реализации пользовательского класса макроса
      
```csharp
using System;

namespace BPMSoft.Configuration 
{
    /// <summary>
    /// Макрос замены пустого значения.
    /// </summary>
    [ExpressionConverter("ReplaceEmpty")]
    public class BpmReplaceEmptyExpressionConverter : IExpressionConverter
    {
        #region Methods : Public
        
        /// <summary>
        /// Проверка строки на пустоту.
        /// </summary>
        public string Evaluate(object value, string arguments = "")
        {
            var valueString = value.ToString();
            if (arguments == null) 
            {
                arguments = "";
                }
            if (int.TryParse(valueString, out int valueInt)) 
            {
                return (valueInt == 0) ? arguments : valueString;
                }
            
            if (valueString.Contains(",")) {
                if (double.TryParse(valueString, out double valueDouble)) 
                {
                    return (valueDouble == 0) ? arguments : valueString;
                    }
                }
            if (string.IsNullOrWhiteSpace(valueString)) 
            {
                if (string.IsNullOrWhiteSpace(arguments)) 
                {
                    arguments = "-";
                    }
                return arguments;
                }
            return valueString;
            }
        
        #endregion
        }
    }
```

    
    

Рисунок 6 — Использование макроса 

![Рисунок 6 — Использование макроса](../../media/upload/gvveu80aqqke44uhnqvlk2fs17wx4144.png)

  7. Откройте MS Word и Нажмите кнопку «Connect». Авторизуйтесь в BPMSoft указав адрес, логин и пароль пользователя.


Рисунок 7 — Авторизация BPMSoft в Word 

![Рисунок 7 — Авторизация BPMSoft в Word](../../media/upload/1l1g3cgym3n7salchcnzvsmq8hs1jmy8.png)

  8. Нажмите кнопку «Select report» и выберите созданный отчет.


Рисунок 8 — Открытие отчета 

![Рисунок 8 — Открытие отчета](../../media/upload/h50jfo6rgzlfpbxtkzqmp1klk2p54wpd.png)

  9. Настройте шаблон и нажмите на «Save to BPMConstructor».


Рисунок 9 — Настройка шаблона с добавлением макросов 

![Рисунок 9 — Настройка шаблона с добавлением макросов](../../media/upload/e5su3d82ggqrqpoxn5xj5h51p5ugt6iu.png)

  10. В итоге выгрузка печатной формы будет доступна из раздела и со страницы Контакта.


Рисунок 10 — Печатная форма в разделе «Контакты» 

![Рисунок 10 — Печатная форма в разделе «Контакты»](../../media/upload/8eco8710abd009j5qyy3jqm24b7q44yi.png)

## Связанные темы

- [Отчёты MS Word](./otchety-ms-word.md) — базовые и пользовательские макросы.
- [Создание отчёта MS Word с использованием базовых макросов](./sozdat-otchet-ms-word-s-ispolzovaniem-bazovykh-makrosov.md) — базовые макросы.
