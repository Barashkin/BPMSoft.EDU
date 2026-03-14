---
title: "Пример работы механизма замещения"
description: "Пошаговый пример: базовый класс с virtual-методом, замещающий класс с [Override], WCF-сервис для проверки подмены через ClassFactory."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Замещение конфигурационных элементов"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/zameshchenie-konfiguratsionnykh-elementov/primer-raboty-mekhanizma-zameshcheniya-dlya-skhemy-iskhodnyy-kod/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Замещение конфигурационных элементов***

[↑ К оглавлению](../../INDEX.md)

# Пример работы механизма замещения

> **Назначение:** пошаговый tutorial по созданию замещаемого и замещающего C#-классов и проверке подмены через WCF-сервис и ClassFactory.

Пошаговый пример: создаём базовый класс с virtual-методом (сумма двух чисел), замещающий класс с `[Override]` (умножение суммы на коэффициент) и WCF-сервис для демонстрации разницы.

## 1. Замещаемый (базовый) класс

Раздел «Конфигурация» → пакет **BpmSubstitutionMechanism** (зависимость от ProductCore) → «Добавить» → «Исходный код».

![Рисунок 1 — Создание замещаемого класса](../../media/upload/sl8l9n2lztzznxf05bamc54e0cm0u16y.bmp)

![Рисунок 2 — Свойства замещаемого класса](../../media/upload/yqq4sidyqrhh1s9bt6mea40ehqrefmrr.png)

```csharp
namespace BPMSoft.Configuration
{
    public class BpmBaseCalculator
    {
        public virtual int GetAmount(int firstNumber, int secondNumber)
        {
            return firstNumber + secondNumber;
        }
    }
}
```

Сохраните и опубликуйте.

## 2. Замещающий (производный) класс

В том же пакете (или в зависимом) → «Добавить» → «Исходный код».

![Рисунок 3 — Свойства замещающего класса](../../media/upload/33v2oa7ugc1vhdkud6fxsp0hzvngku5f.bmp)

```csharp
namespace BPMSoft.Configuration
{
    using BPMSoft.Core.Factories;

    [Override]
    public class BpmCalculator : BpmBaseCalculator
    {
        public virtual int Rate { get; private set; }

        public BpmCalculator(int rateValue)
        {
            Rate = rateValue;
        }

        public override int GetAmount(int firstNumber, int secondNumber)
        {
            return (firstNumber + secondNumber) * Rate;
        }
    }
}
```

Сохраните и опубликуйте.

## 3. WCF-сервис для демонстрации

В том же пакете → «Добавить» → «Исходный код».

![Рисунок 4 — Свойства веб-сервиса](../../media/upload/k2whkl6drtsuxudhma4875he9bt6iu1v.bmp)

```csharp
namespace BPMSoft.Configuration
{
    using System;
    using System.ServiceModel;
    using System.ServiceModel.Activation;
    using System.ServiceModel.Web;
    using BPMSoft.Core.Factories;
    using BPMSoft.Web.Common;

    [ServiceContract]
    [AspNetCompatibilityRequirements(RequirementsMode = AspNetCompatibilityRequirementsMode.Required)]
    public class BpmAmountService : BaseService
    {
        [OperationContract]
        [WebGet(RequestFormat = WebMessageFormat.Json,
            BodyStyle = WebMessageBodyStyle.Wrapped,
            ResponseFormat = WebMessageFormat.Json)]
        public string GetAmount(int firstNumber, int secondNumber)
        {
            var baseCalc = new BpmBaseCalculator();
            var overriddenCalc = ClassFactory.Get<BpmBaseCalculator>(
                new ConstructorArgument("rateValue", 2));

            int baseResult = baseCalc.GetAmount(firstNumber, secondNumber);
            int overriddenResult = overriddenCalc.GetAmount(firstNumber, secondNumber);

            return $"Базовый класс: {baseResult}; Замещающий класс: {overriddenResult}";
        }
    }
}
```

Сохраните и опубликуйте.

## 4. Проверка

Вызов в браузере:

```
[Адрес приложения]/0/rest/BpmAmountService/GetAmount?firstNumber=25&secondNumber=125
```

| Параметр | Значение |
|----------|---------|
| `BpmAmountService` | Имя сервиса |
| `GetAmount` | Метод |
| `firstNumber`, `secondNumber` | Входные параметры |

> В .NET 8 префикс `/0` не нужен.

Ожидаемый результат: `Базовый класс: 150; Замещающий класс: 300`

- `new BpmBaseCalculator()` — прямое создание, замещение не применяется → `25 + 125 = 150`
- `ClassFactory.Get<BpmBaseCalculator>(...)` — фабрика возвращает `BpmCalculator` → `(25 + 125) * 2 = 300`

![Рисунок 5 — Результат вызова](../../media/upload/9z3mfwms03cl4tz78gn2383nrnfishnz.bmp)

> **Ключевой вывод.** Замещение работает только при создании объектов через `ClassFactory.Get<T>()`. Прямой вызов `new BaseClass()` возвращает исходный тип без подмены.

## Ресурсы

[Пакет с реализацией примера](https://educloud.omnichannel.ru/s/MB9i1lVOT78Ur3B/download)

## Связанные темы

- [Замещение конфигурационных элементов](zameshchenie-konfiguratsionnykh-elementov.md)
- [Пример работы с замещающими классами](primer-raboty-s-zameshchayushchimi-klassami.md)
