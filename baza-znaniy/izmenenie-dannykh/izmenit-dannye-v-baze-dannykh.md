---
title: "Изменение данных в базе данных"
description: "Сравнение обновления через Entity (ORM) и Update (прямой SQL); примеры с фильтрами и подзапросами."
keywords: [Update, Entity, изменение данных, прямой доступ, BPMSoft.Core.DB]
related_classes: [Update, Entity, EntitySchemaQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Изменение данных"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/izmenenie-dannykh/izmenit-dannye-v-baze-dannykh/?version=1.9"
---

*[База знаний](../../INDEX.md) \| **Изменение данных***

[↑ К оглавлению](../../INDEX.md)

# Изменение данных в базе данных

> **Назначение:** выбор между обновлением через ORM (`Entity.Save()` с правами и событиями) и прямым SQL (`Update`) для массовых и служебных операций.

Два подхода к обновлению записей на сервере:

| Подход | Класс | Пространство имён | Особенности |
|--------|-------|-------------------|-------------|
| **ORM** | `Entity` | `BPMSoft.Core.Entities` | Учёт прав доступа, события (`Saving`, `Updating`, `Saved`, `Updated`), валидация, кэширование |
| **Direct SQL** | `Update` | `BPMSoft.Core.DB` | Прямой доступ к БД, без проверки прав, без событий Entity. Подходит для массовых/административных операций |

## Минимальный рабочий пример (ORM)

```csharp
// Контекст: обновление названия контрагента через Entity.
// Предусловия: userConnection, схема Account, accountId.

var esq = new EntitySchemaQuery(userConnection.EntitySchemaManager, "Account");
esq.AddAllSchemaColumns();
var entity = esq.GetEntity(userConnection, accountId);

entity.SetColumnValue("Name", "Новое название");
entity.Save();
```

При вызове `Save()` срабатывают события Entity (`Saving` → `Updating` → `Updated` → `Saved`) и проверяются права текущего пользователя.

## Обновление через Update (Direct SQL)

Класс `Update` (`BPMSoft.Core.DB`) генерирует SQL-запрос `UPDATE` напрямую. Права доступа, события Entity и кэш **не задействуются**.

Без условия `Where` обновляются **все** записи таблицы.

### Простое обновление с фильтром

Переименование контрагента по текущему имени:

```csharp
public string ChangeAccountName(string oldName, string newName)
{
    var update = new Update(UserConnection, "Account")
        .Set("Name", Column.Parameter(newName))
        .Where("Name").IsEqual(Column.Parameter(oldName));
    int affectedRows = update.Execute();
    return $"Переименовано {affectedRows} записей: {oldName} → {newName}";
}
```

Генерируемый SQL:

```sql
UPDATE [Account]
SET [Name] = @P1
WHERE [Name] = @P2
```

### Обновление с подзапросом

Установка поля `ModifiedBy` для всех контрагентов, изменённых в указанную дату. Значение `ModifiedById` берётся из подзапроса `Select`:

```csharp
public string ChangeAllAccountModifiedBy(string contactName, DateTime date)
{
    var update = new Update(UserConnection, "Account")
        .Set("ModifiedById",
            new Select(UserConnection).Top(1)
                .Column("Id")
                .From("Contact")
                .Where("Name").IsEqual(Column.Parameter(contactName)))
        .Where("ModifiedOn").IsEqual(Column.Parameter(date));
    int affectedRows = update.Execute();
    return $"Обновлено {affectedRows} записей за {date:d} → {contactName}";
}
```

### Обновление нескольких колонок

```csharp
var update = new Update(UserConnection, "Contact")
    .Set("Phone", Column.Parameter("+7-999-000-0000"))
    .Set("ModifiedOn", Column.Parameter(DateTime.UtcNow))
    .Where("Id").IsEqual(Column.Parameter(contactId));
update.Execute();
```

## Сравнение подходов

| Критерий | Entity (ORM) | Update (Direct SQL) |
|----------|-------------|-------------------|
| Права доступа | Да | Нет |
| События Entity | Saving, Updating, Updated, Saved | Нет |
| Валидация | Да (Validating) | Нет |
| Кэш | Автоинвалидация | Ручная инвалидация |
| Массовые операции | Медленно (по одной записи) | Быстро (один SQL) |
| Подзапросы | Нет | Да |
| Рекомендация | Бизнес-логика, пользовательские операции | Миграции, массовые обновления, служебные скрипты |

## Связанные темы

- [Добавление данных в базу данных](../dobavlenie-dannykh/dobavit-dannye-v-bazu-dannykh.md) — класс Insert.
- [Удаление данных из базы данных](../udalenie-dannykh/udalit-dannye-iz-bazy-dannykh.md) — класс Delete.
- [Класс Entity](../rabota-s-dannymi-cherez-orm-model/klass-entity.md) — Save, события.
- [Прямой доступ к данным](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) — Update, Delete.
