---
title: "Пример работы с замещающими классами"
description: "Замещение C#-класса через атрибут [Override] и ClassFactory: конструкторы, virtual/override, скрытие через new."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Замещение конфигурационных элементов"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/zameshchenie-konfiguratsionnykh-elementov/primer-raboty-s-zameshchayushchimi-klassami/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Замещение конфигурационных элементов***

[↑ К оглавлению](../../INDEX.md)

# Пример работы с замещающими классами

> **Назначение:** демонстрация замещения класса на уровне типа: производный класс с атрибутом `[Override]` подменяет базовый при запросе через `ClassFactory.Get<T>()`.

Замещение класса выполняется на уровне типа: создаётся производный класс с атрибутом `[Override]`. При запросе экземпляра базового типа через `ClassFactory.Get<T>()` фабрика возвращает экземпляр последнего замещающего класса в цепочке наследования.

## 1. Замещающий класс без параметров конструктора базового класса

Базовый класс имеет конструктор по умолчанию. Производный класс добавляет собственное свойство и может иметь как конструктор по умолчанию, так и параметризованный.

**Базовый класс:**

```csharp
public class BpmReplacedClass
{
    public int OriginalValue { get; private set; }

    public BpmReplacedClass()
    {
        OriginalValue = 5;
    }

    public virtual int GetMultipliedValue()
    {
        return OriginalValue * 5;
    }
}
```

**Замещающий класс:**

```csharp
[BPMSoft.Core.Factories.Override]
public class BpmReplacementClass : BpmReplacedClass
{
    public int AdditionalValue { get; private set; }

    public BpmReplacementClass()
    {
        AdditionalValue = 15;
    }

    public BpmReplacementClass(int additionalValue)
    {
        AdditionalValue = additionalValue;
    }

    public override int GetMultipliedValue()
    {
        return AdditionalValue * 3;
    }
}
```

**Использование через фабрику:**

```csharp
// Конструктор по умолчанию: OriginalValue=5, AdditionalValue=15
var instance = ClassFactory.Get<BpmReplacedClass>();
instance.GetMultipliedValue(); // 45

// Параметризованный конструктор: OriginalValue=5, AdditionalValue=20
var instance2 = ClassFactory.Get<BpmReplacedClass>(
    new ConstructorArgument("additionalValue", 20));
instance2.GetMultipliedValue(); // 60
```

`ConstructorArgument` принимает имя параметра конструктора производного класса и его значение.

## 2. Замещающий класс с параметрами конструктора базового класса

Если у базового класса только параметризованный конструктор, замещающий класс **обязан** явно вызвать `base(...)`.

**Базовый класс:**

```csharp
public class BpmReplacedClass
{
    public int OriginalValue { get; private set; }

    public BpmReplacedClass(int originalValue)
    {
        OriginalValue = originalValue;
    }

    public virtual int GetMultipliedValue()
    {
        return OriginalValue * 5;
    }
}
```

**Замещающий класс:**

```csharp
[BPMSoft.Core.Factories.Override]
public class BpmReplacementClass : BpmReplacedClass
{
    public int AdditionalValue { get; private set; }

    public BpmReplacementClass(int additionalValue) : base(additionalValue + 1)
    {
        AdditionalValue = additionalValue;
    }

    public override int GetMultipliedValue()
    {
        return AdditionalValue * 3;
    }
}
```

**Использование:**

```csharp
var instance = ClassFactory.Get<BpmReplacedClass>(
    new ConstructorArgument("additionalValue", 10));
// OriginalValue = 11 (10 + 1 из base-вызова), AdditionalValue = 10
instance.GetMultipliedValue(); // 30
```

> Создание через конструктор по умолчанию (`ClassFactory.Get<BpmReplacedClass>()`) в этом случае вызовет ошибку, т.к. у базового класса нет конструктора без параметров.

## 3. Паттерны замещения методов

### 3.1. Переопределение virtual-методов (`override`)

Стандартный полиморфизм C#. Метод вызывается по фактическому типу объекта в runtime.

```csharp
public class Shape
{
    public virtual double GetArea() => 0;
}

public class Rectangle : Shape
{
    public double Width { get; }
    public double Height { get; }

    public Rectangle(double width, double height)
    {
        Width = width;
        Height = height;
    }

    public override double GetArea() => Width * Height;
}
```

```csharp
Shape s = new Rectangle(3, 4);
s.GetArea(); // 12 — вызывается Rectangle.GetArea()
```

### 3.2. `[Override]` + `ClassFactory.Get<T>()` + переопределение

Атрибут `[Override]` обеспечивает подмену типа на этапе создания. Далее работает стандартный полиморфизм: если метод `virtual` и переопределён через `override`, вызывается реализация замещающего класса.

```csharp
public class EmailSender
{
    public virtual void SendEmail(string message)
    {
        Console.WriteLine(message);
    }
}

[Override]
public class CustomEmailSender : EmailSender
{
    public override void SendEmail(string text)
    {
        Console.WriteLine($"{text} (Отправлено с особой пометкой!)");
    }
}
```

```csharp
// Через фабрику — подмена типа
var sender = ClassFactory.Get<EmailSender>(); // фактически CustomEmailSender
sender.SendEmail("Привет"); // "Привет (Отправлено с особой пометкой!)"

// Прямое создание — подмена НЕ применяется
var baseSender = new EmailSender();
baseSender.SendEmail("Привет"); // "Привет"
```

### 3.3. Скрытие невиртуальных методов (`new`)

Если метод базового класса не объявлен как `virtual`, `override` невозможен. Альтернатива — `new`, которое **скрывает** базовый метод. Выбор метода происходит на этапе компиляции по статическому типу переменной, а не по фактическому типу объекта.

```csharp
public class BaseNotifier
{
    public void Notify(string message)
    {
        Console.WriteLine($"Базовое: {message}");
    }
}

public class AdvancedNotifier : BaseNotifier
{
    public new void Notify(string message)
    {
        Console.WriteLine($"Расширенное: {message}");
    }
}
```

```csharp
BaseNotifier n1 = new BaseNotifier();
BaseNotifier n2 = new AdvancedNotifier();     // статический тип — BaseNotifier
AdvancedNotifier n3 = new AdvancedNotifier();

n1.Notify("!"); // "Базовое: !"
n2.Notify("!"); // "Базовое: !" — new не даёт полиморфизма
n3.Notify("!"); // "Расширенное: !"
```

При совместном использовании с `[Override]` и `ClassFactory` механизм `new` позволяет изменять поведение невиртуальных методов: `ClassFactory` подменяет тип при создании, а `new` скрывает базовую реализацию. Это работает, если весь вызывающий код оперирует замещающим типом (что `ClassFactory` и обеспечивает).

> **Предпочитайте `virtual` + `override`.** Механизм `new` — крайний случай, когда базовый класс нельзя модифицировать и метод не объявлен виртуальным.

## Связанные темы

- [Замещение конфигурационных элементов](zameshchenie-konfiguratsionnykh-elementov.md)
- [Пример работы механизма замещения](primer-raboty-mekhanizma-zameshcheniya-dlya-skhemy-iskhodnyy-kod.md)
