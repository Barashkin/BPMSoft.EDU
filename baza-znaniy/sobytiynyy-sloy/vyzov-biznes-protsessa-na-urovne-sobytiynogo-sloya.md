---
title: "Вызов бизнес-процесса на уровне событийного слоя"
description: "Запуск бизнес-процессов из кода C# через IProcessExecutor: Execute по имени/заголовку/Uid, передача параметров, получение результирующих значений, отмена."
keywords: [IProcessExecutor, IProcessEngine, ProcessDescriptor, бизнес-процесс]
related_classes: [IProcessExecutor, ProcessDescriptor]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Серверная разработка"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/sobytiynyy-sloy/vyzov-biznes-protsessa-na-urovne-sobytiynogo-sloya/?version=1.9"
---

*[База знаний](../../INDEX.md) \| [Серверная разработка](../servernaya-razrabotka.md) \| [Событийный слой](README.md)*

[↑ К оглавлению](../../INDEX.md)

# Вызов бизнес-процесса на уровне событийного слоя

> **Назначение:** запуск бизнес-процессов из кода C# в событийном слое (или ином серверном контексте) через интерфейс IProcessExecutor пространства имён BPMSoft.Core.Process.

## Методы интерфейса IProcessExecutor

Запуск по имени схемы: `Execute(string processSchemaName)`, `Execute(string processSchemaName, IEnumerable<string> resultParameterNames)`, `Execute(string processSchemaName, IReadOnlyDictionary<string, string> parameterValues)`, `Execute(string processSchemaName, IReadOnlyDictionary<string, string> parameterValues, IEnumerable<string> resultParameterNames)`. Возвращают **ProcessDescriptor**.

Запуск по заголовку: `ExecuteByCaption(string processSchemaCaption)`, `ExecuteByCaption(string processSchemaCaption, IReadOnlyDictionary<string, string> parameterValues)`, `ExecuteByCaption<TResult>(string processSchemaCaption, string resultParameterName)`, `ExecuteByCaption<TResult>(string processSchemaCaption, string resultParameterName, IReadOnlyDictionary<string, string> parameterValues)`.

Запуск по Uid: `Execute(Guid processSchemaUId)`, `Execute(Guid processSchemaUId, IReadOnlyDictionary<string, string> parameterValues)`, `Execute(Guid processSchemaUId, IReadOnlyDictionary<string, string> parameterValues, IEnumerable<string> resultParameterNames)`, `Execute(Guid processSchemaUId, IEnumerable<string> resultParameterNames)`, `Execute<TResult>(Guid processSchemaUId, string resultParameterName)`, `Execute<TResult>(Guid processSchemaUId, string resultParameterName, IReadOnlyDictionary<string, string> parameterValues)`.

Прерывание: `CancelExecutionAsync(Guid processUId)` — void.

## Получение результирующих параметров

Класс **ProcessDescriptor**: свойство **ResultParameterValues** — словарь «имя параметра → значение». Используется после вызова Execute с указанием resultParameterNames или при использовании Execute&lt;TResult&gt;.

## Примеры запуска процесса

### Без передачи параметров

```csharp
UserConnection userConnection = context.UserConnection;
IProcessEngine processEngine = userConnection.ProcessEngine;
IProcessExecutor processExecutor = processEngine.ProcessExecutor;
processExecutor.Execute("TestProcess");
return true;
```

### С передачей параметров (словарь)

```csharp
var values = new Dictionary<string, string>();
values["Parameter1"] = 100.ToString();
processExecutor.Execute("TestProcess", values);
```

### С передачей коллекции записей

Сериализация списка в JSON (например, ObjectList или CompositeObjectList), передача строки в словаре параметров (код параметра в процессе — например, InputValueList).

### С передачей коллекции объектов

CompositeObjectList&lt;CompositeObject&gt;, заполнение элементов, сериализация через BaseSerializableObjectUtilities.SerializeToJson, передача в словаре параметров.

## Связанные темы

- [Возможности событийного слоя](vozmozhnosti-sobytijnogo-sloya.md)
- [Сервис для запуска бизнес-процессов](../servis-zapuska-biznes-protsessov/servis-zapuska-biznes-protsessov.md)
- [Back-end (C#)](../servernaya-razrabotka/back-end-c-.md)
