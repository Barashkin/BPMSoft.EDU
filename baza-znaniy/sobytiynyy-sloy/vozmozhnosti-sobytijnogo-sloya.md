---
title: "Возможности событийного слоя"
description: "Событийный слой Entity: настройка через IDE (событийный подпроцесс) и создание класса-наследника BaseEntityEventListener; методы-обработчики, аргументы, асинхронность."
keywords: [BaseEntityEventListener, EntityEventListener, EntityBeforeEventArgs, EntityAfterEventArgs, IEntityEventAsyncOperation]
related_classes: [BaseEntityEventListener, EntityAfterEventArgs, EntityBeforeEventArgs, IEntityEventAsyncExecutor, IEntityEventAsyncOperation, EntityEventAsyncOperationArgs]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Серверная разработка"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/sobytiynyy-sloy/vozmozhnosti-sobytijnogo-sloya/?version=1.9"
---

*[База знаний](../../INDEX.md) \| [Серверная разработка](../servernaya-razrabotka.md) \| [Событийный слой](README.md)*

[↑ К оглавлению](../../INDEX.md)

# Возможности событийного слоя

> **Назначение:** механизм обработки данных на сервере после получения с клиента — управление событиями добавления, изменения, сохранения и удаления; реализуется через дизайнер объекта (IDE) или класс-наследник BaseEntityEventListener. Событийный слой Entity выполняется после завершения событийных подпроцессов объекта.

## Событийный слой

Два способа реализации:

1. **В IDE системы** — в дизайнере объекта: указать, какие действия выполнять при событиях (подходит для простых сценариев).
2. **Класс-наследник BaseEntityEventListener** — обработчики в коде конфигурации (файловые сборки, основная конфигурация; внешние сборки не поддерживаются).

События объекта: добавление (до/после), сохранение (проверка, до/после, ошибка), обновление после сохранения (до/после), удаление (до/после), загрузка (значения по умолчанию, до/после загрузки данных).

## Использование IDE для работы с событийным слоем

В дизайнере объекта раздел «События»: отметить нужное событие (например, «Перед добавлением записи» — CaseInserting). После публикации и компиляции — «Открыть процесс»: в процессе добавить элемент «Событийный подпроцесс», в элементе «Сообщение» указать ожидаемое сообщение (например, CaseInserting). В подпроцессе — «Задание-сценарий», «Выполнить действие процесса» и т.д. Для автонумерации записей используют действие «Сгенерировать номер по порядку» и системные настройки `{Объект}CodeMask`, `{Объект}LastNumber`.

## Создание класса-наследника BaseEntityEventListener

Компоненты: **BaseEntityEventListener** (методы-обработчики), **EntityAfterEventArgs** (аргументы после события), **EntityBeforeEventArgs** (аргументы до события), атрибут **EntityEventListener** (регистрация слушателя).

### Методы BaseEntityEventListener

| Метод | Описание |
|-------|----------|
| OnDeleting(sender, EntityBeforeEventArgs e) | Перед удалением записи |
| OnDeleted(sender, EntityAfterEventArgs e) | После удаления записи |
| OnInserting(sender, EntityBeforeEventArgs e) | Перед добавлением записи |
| OnInserted(sender, EntityAfterEventArgs e) | После добавления записи |
| OnSaving(sender, EntityBeforeEventArgs e) | Перед сохранением записи |
| OnSaved(sender, EntityAfterEventArgs e) | После сохранения записи |
| OnUpdating(sender, EntityBeforeEventArgs e) | Перед обновлением записи |
| OnUpdated(sender, EntityAfterEventArgs e) | После обновления записи |

Параметры: `sender` — экземпляр сущности; `e` — EntityBeforeEventArgs или EntityAfterEventArgs. UserConnection получают из `(Entity)sender).UserConnection`.

Последовательность вызовов: создание — OnSaving → OnInserting → OnInserted → OnSaved; изменение — OnSaving → OnUpdating → OnUpdated → OnSaved; удаление — OnDeleting → OnDeleted.

### EntityAfterEventArgs

Свойства: **ModifiedColumnValues** (изменённые колонки), **PrimaryColumnValue** (идентификатор записи).

### EntityBeforeEventArgs

Свойства: **AdditionalCondition** (доп. условия фильтрации), **IsCanceled** (отмена выполнения события), **KeyValue** (идентификатор записи).

### Атрибут EntityEventListener

Регистрация слушателя: `[EntityEventListener(SchemaName = "Contact")]`. Для всех объектов — `IsGlobal = true`. Класс может быть помечен несколькими атрибутами для нескольких сущностей.

### Настройка обработчика

1. Создать класс, наследующийся от BaseEntityEventListener.
2. Добавить атрибут [EntityEventListener], указав имя сущности.
3. Переопределить нужный метод-обработчик.

```csharp
[EntityEventListener(SchemaName = "Contact")]
public class ContactEntityEventListener : BaseEntityEventListener
{
    public override void OnSaved(object sender, EntityAfterEventArgs e)
    {
        base.OnSaved(sender, e);
        // Дополнительные действия
    }
}
```

## Асинхронность в событийном слое Entity

Для тяжёлой логики — асинхронное выполнение, чтобы не замедлять клиент. Компоненты: **IEntityEventAsyncExecutor** (ExecuteAsync), **IEntityEventAsyncOperation** (Execute(UserConnection, EntityEventAsyncOperationArgs)), **EntityEventAsyncOperationArgs** (EntityId, EntitySchemaName, EntityColumnValues, OldEntityColumnValues).

Реализация: создать класс, реализующий IEntityEventAsyncOperation; в обработчике слушателя получить фабрику классов (ClassFactory.Get&lt;IEntityEventAsyncExecutor&gt;), подготовить EntityEventAsyncOperationArgs, вызвать ExecuteAsync&lt;TOperation&gt;(operationArgs). В классе асинхронной операции не изменять основную сущность и не выполнять лёгкие операции (накладные расходы потока).

## Связанные темы

- [Вызов бизнес-процесса на уровне событийного слоя](vyzov-biznes-protsessa-na-urovne-sobytiynogo-sloya.md)
- [EventListener'ы (Base)](../../../Base/docs/server/event-listeners.md)
- [Замещение конфигурационных элементов](../zameshchenie-konfiguratsionnykh-elementov/zameshchenie-konfiguratsionnykh-elementov.md)
- [Клиентская схема](../skhemy/klientskaya-skhema.md)
- [Элемент «Выполнить действие процесса»](https://edu.bpmsoft.ru/baza-znaniy/deystviya-sistemy/element-protsessa-vypolnit-deystvie-protsessa/)
