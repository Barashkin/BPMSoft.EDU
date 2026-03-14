---
title: "Фоновое выполнение операций"
description: "Запуск длительных задач асинхронно через Background Tasks (IBackgroundTask, Task.StartNew)."
keywords: [Background Tasks, IBackgroundTask, Task.StartNew, асинхронность]
related_classes: [Task, IBackgroundTask]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Операции с данными (back-end)"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/operatsii-s-dannymi-back-end/fonovoe-vypolnenie-operatsiy/"
---

*[База знаний](../../INDEX.md)*

[↑ К оглавлению](../../INDEX.md)

# Фоновое выполнение операций

> **Назначение:** выполнение длительных задач асинхронно без блокировки HTTP-запроса и UI через механизм Background Tasks (класс `BPMSoft.Core.Tasks.Task`, интерфейс `IBackgroundTask`).

## API запуска

Класс `BPMSoft.Core.Tasks.Task` предоставляет два статических метода:

| Метод | Описание |
|-------|----------|
| `Task.StartNew<TTask, TParameters>(parameters)` | Запуск без контекста пользователя |
| `Task.StartNewWithUserConnection<TTask, TParameters>(parameters)` | Запуск с `UserConnection` — ядро автоматически вызовет `SetUserConnection()` |

- `TTask` — класс с логикой, реализующий `IBackgroundTask<TParameters>`.
- `TParameters` — DTO с входными данными.

## Реализация задачи

### Интерфейс IBackgroundTask

```csharp
namespace BPMSoft.Core.Tasks
{
    public interface IBackgroundTask<in TParameters>
    {
        void Run(TParameters parameters);
    }
}
```

### Интерфейс IUserConnectionRequired

Реализуйте дополнительно, если задаче нужен `UserConnection`:

```csharp
namespace BPMSoft.Core
{
    public interface IUserConnectionRequired
    {
        void SetUserConnection(UserConnection userConnection);
    }
}
```

### Пример

```csharp
[MessagePackObject]
public class MyTaskParameters
{
    [Key(0)]
    public string EntityName { get; set; }

    [Key(1)]
    public Guid RecordId { get; set; }
}

public class MyBackgroundTask : IBackgroundTask<MyTaskParameters>, IUserConnectionRequired
{
    private UserConnection _userConnection;

    public void SetUserConnection(UserConnection userConnection)
    {
        _userConnection = userConnection;
    }

    public void Run(MyTaskParameters parameters)
    {
        var entity = _userConnection.EntitySchemaManager
            .GetInstanceByName(parameters.EntityName)
            .CreateEntity(_userConnection);
        entity.FetchFromDB(parameters.RecordId);
        // Бизнес-логика
    }
}
```

Запуск:

```csharp
Task.StartNewWithUserConnection<MyBackgroundTask, MyTaskParameters>(
    new MyTaskParameters {
        EntityName = "Contact",
        RecordId = contactId
    });
```

## Ограничения сериализации параметров

Параметры сериализуются через **MessagePack-CSharp** в массив байт. Допустимые типы:

| Категория | Типы |
|-----------|------|
| Примитивы | `string`, `int`, `long`, `decimal`, `DateTime`, `Guid`, `bool` |
| Коллекции | `List<T>`, `Dictionary<K,V>` (где T, K, V — примитивы) |
| Пользовательские | Простые DTO с атрибутами `[MessagePackObject]` / `[Key(n)]` |

Не передавайте в параметры:

- `UserConnection` — используйте `IUserConnectionRequired`
- `Entity`, `EntitySchemaQuery` и другие сложные объекты ядра
- Нетипизированные `object`

При несоблюдении ограничений возникнет ошибка сериализации на этапе запуска.

## Важно

- Метод `Run` **не должен** принимать `UserConnection` через параметры — для этого есть `SetUserConnection`.
- Метод `Run` **не должен** вызывать `SetUserConnection` — это делает ядро автоматически.
- Фоновая задача выполняется в отдельном потоке — учитывайте потокобезопасность при работе с общими ресурсами.

## Связанные темы

- [MessagePack-CSharp](https://github.com/MessagePack-CSharp/MessagePack-CSharp) — библиотека сериализации
- [Зарегистрировать фоновую операцию](https://edu.bpmsoft.ru/baza-znaniy/fonovye-operatsii/zaregistrirovat-fonovuyu-operatsiyu/)
