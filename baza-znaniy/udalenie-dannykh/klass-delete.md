---
title: "Класс Delete"
description: "Низкоуровневый билдер SQL DELETE (BPMSoft.Core.DB) без проверки прав и событий Entity."
keywords: [Delete, BPMSoft.Core.DB, удаление, прямой доступ]
related_classes: [Delete, Entity]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Удаление данных"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/udalenie-dannykh/klass-delete/"
---

*[База знаний](../../INDEX.md) \| **Удаление данных***

[↑ К оглавлению](../../INDEX.md)

# Класс Delete

> **Назначение:** построитель параметризованного SQL `DELETE` в пространстве имён `BPMSoft.Core.DB`. Fluent-синтаксис, выполнение через `Execute()`. Права доступа не проверяются, события Entity не вызываются, каскады на уровне Entity-схемы не выполняются (FK-каскады СУБД действуют). См. [Класс Entity](../rabota-s-dannymi-cherez-orm-model/klass-entity.md) для удаления с правами и событиями.

## Базовый пример

```csharp
var delete = new Delete(UserConnection)
    .From("Contact")
    .Where("Id").IsEqual(Column.Parameter(contactId));
int affectedRows = delete.Execute();
```

## Конструкторы

| Конструктор | Описание |
|-------------|----------|
| `Delete(UserConnection)` | Создаёт экземпляр `Delete` с привязкой к текущему соединению |

## Основные методы

| Метод | Описание |
|-------|----------|
| `From(string schemaName)` | Указывает целевую таблицу. Возвращает текущий экземпляр `Delete` |
| `From(ModifyQuerySource source)` | Указывает источник данных |
| `Where(...)` | Добавляет начальное условие фильтрации (несколько перегрузок) |
| `And(...)` | Добавляет условие по `AND` |
| `Or(...)` | Добавляет условие по `OR` |
| `int Execute()` | Выполняет запрос. Возвращает количество удалённых строк |
| `int Execute(DBExecutor dbExecutor)` | Выполняет запрос через переданный `DBExecutor` (для работы в рамках общей транзакции) |

## Вспомогательные методы

| Метод | Описание |
|-------|----------|
| `void ResetCachedSqlText()` | Сбрасывает кэшированный SQL-текст запроса |
| `QueryParameterCollection GetUsingParameters()` | Возвращает коллекцию параметров запроса |

## Сравнение с Entity.Delete()

| Критерий | `Delete` (BPMSoft.Core.DB) | `Entity.Delete()` |
|----------|---------------------------|-------------------|
| Проверка прав доступа | Нет | Да |
| Срабатывание событий (`Deleting`/`Deleted`) | Нет | Да |
| Каскадное удаление (Entity-уровень) | Нет (только FK СУБД) | Да |
| Массовое удаление | Эффективно (один SQL) | Поштучно (по записи) |
| Использование `DBExecutor` | Поддерживается | Нет |

## Связанные темы

- [Удалить данные из базы данных](udalit-dannye-iz-bazy-dannykh.md) — примеры Delete.
- [Прямой доступ к данным](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) — обзор Delete, Update, Select.
- [Класс Entity](../rabota-s-dannymi-cherez-orm-model/klass-entity.md) — Entity.Delete() с правами и событиями.
