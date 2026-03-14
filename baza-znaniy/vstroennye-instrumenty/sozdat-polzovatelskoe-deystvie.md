---
title: "Создание пользовательского действия"
description: "Конфигурационные элементы ProcessUserTask и ProcessUserTaskSchemaExtension для автоматизации в бизнес-процессах: интерактивные и неинтерактивные действия."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Встроенные инструменты"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/vstroennye-instrumenty/sozdat-polzovatelskoe-deystvie/?version=1.9"
---

# Создание пользовательского действия

> **Назначение:** пользовательские действия процесса — конфигурационные элементы для автоматизации бизнес-задач; запуск через элемент «Выполнить действие процесса», многократное использование в разных процессах.

**Пространство имён:** `BPMSoft.Core.Process`

## Базовые классы

### ProcessUserTask

Класс для реализации основной логики. Наследники замещают методы в зависимости от типа действия.

| Сигнатура метода | Аргументы | Описание |
|------------------|-----------|----------|
| `protected virtual bool InternalExecute(ProcessExecutingContext context)` | `ProcessExecutingContext context` — контекст процесса | Замещается для обоих типов. `true` — действие завершено, статус «Выполнено», процесс продолжается. `false` — выполнение приостановлено, далее вызываются `CompleteExecuting()` или `CancelExecuting()` |
| `public virtual bool CompleteExecuting(params object[] parameters)` | `object[] parameters` — параметры для `IProcessEngine.CompleteExecuting` | Только для интерактивных. Обязателен вызов `base.CompleteExecuting(parameters)`. Возвращает `true` |
| `public virtual void CancelExecuting(params object[] parameters)` | `object[] parameters` — параметры обратной совместимости | Только для интерактивных. Выполняется при прерывании. Отменяет активности, созданные в `InternalExecute()` |
| `protected internal virtual void WriteExecutionData(IProcessExecutionDataWriter dataWriter)` | `IProcessExecutionDataWriter dataWriter` — сериализатор | Передаёт данные для открытия страницы элемента действия |

### ProcessUserTaskSchemaExtension

Класс для расширения возможностей: синхронизация параметров, зависимости и т.п.

**Соглашение по именованию:** имя класса = имя действия + `SchemaExtension` (например, `BpmTestProcessUserTask` → `BpmTestProcessUserTaskSchemaExtension`).

| Сигнатура метода | Аргументы | Описание |
|------------------|-----------|----------|
| `public virtual Dictionary<Guid, string> GetResultParameterAllValues(UserConnection userConnection, ProcessSchemaUserTask userTask)` | `userConnection`, `userTask` — схема элемента | Возвращает возможные значения результирующих параметров |
| `public virtual void SynchronizeDynamicParameters(UserConnection userConnection, ProcessUserTaskSchema target)` | `userConnection`, `target` — схема действия | Синхронизирует динамические параметры |
| `public virtual void SynchronizeParameters(ProcessSchemaUserTask schemaElement)` | `schemaElement` — схема элемента | Синхронизирует параметры, созданные в дизайнере |

## Типы действий

| Тип | Описание | Замещаемые методы |
|-----|----------|-------------------|
| Интерактивные | Требуется взаимодействие с пользователем или приложением (ввод данных, выбор режима, ожидание сигнала) | `InternalExecute()`, `CompleteExecuting()`, `CancelExecuting()` |
| Неинтерактивные | Завершение без взаимодействия | `InternalExecute()` |

## Создание действия процесса

1. **Конфигурация** → выберите пользовательский пакет → «Добавить» → «Действие процесса».

![Конфигурационный элемент «Действие процесса»](../../media/upload/6j0z83oj1sy2kbbnpzfneu21uozc6lpd.png)

2. **Свойства схемы:**

| Свойство | Описание |
|----------|----------|
| Код | Имя схемы. Префикс из «Префикс названия объекта». Латинские буквы и цифры |
| Заголовок | Локализуемый заголовок |
| Пакет | Пользовательский пакет |
| Описание | Описание схемы |
| Страница редактирования параметров | Страница настройки в бизнес-процессах |
| Страница редактирования параметров кейса | Страница настройки в дизайнере кейсов |
| Цвет | HEX-код цвета в дизайнере (например, `#839DC3`) |
| Маленькое векторное изображение | Иконка в дизайнере процессов |

![Свойства элемента «Действие процесса»](../../media/upload/qkk2iqbg9ndy34kxk5sd1igd20ypj2dl.png)

3. Нажмите «Применить» — начнётся генерация кода.

4. **Параметры:** откройте схему → нажмите кнопку ![](../../media/upload/besen6syxfk85zm9cjdkehgdtnbqm66b.png).

![Добавление параметров действия](../../media/upload/fejj3w8lvi6vprhvutbz311vghs59n8i.png)

### Свойства параметров

| Свойство | Описание |
|----------|----------|
| Код | Имя параметра (обязательно) |
| Заголовок | Локализуемый заголовок |
| Тип данных | Тип параметра (обязательно) |
| Справочник | При типе «Справочник» |
| Схема | Связанная схема |
| Обязательный для заполнения | Обязательность параметра |
| Результирующий | Используется в условии условного потока |
| Содержит Id исполнителя | Идентификатор исполнителя (при типе «Справочник») |
| Отложенная загрузка | Загрузка параметра перед использованием, без задержки диаграммы |
| Сериализуемый | Сохранение значения между `InternalExecute()` и `CompleteExecuting()` — для интерактивных действий |
| Копировать значение | Устаревшее, не рекомендуется |

## Пример: отправка уведомления

Параметр: **Код** `BpmNotificationReceiver`, **Заголовок** «Получатель уведомления», **Тип** «Уникальный идентификатор», **Сериализуемый** — Да.

Реализация в `InternalExecute`:

```csharp
var remindingSchema = UserConnection.EntitySchemaManager.GetInstanceByName("Reminding");
var reminding = remindingSchema.CreateEntity(UserConnection);
reminding.SetDefColumnValues();
reminding.SetColumnValue("Id", Guid.NewGuid());
reminding.SetColumnValue("AuthorId", UserConnection.CurrentUser.ContactId);
reminding.SetColumnValue("ContactId", BpmNotificationReceiver);
reminding.SetColumnValue("SourceId", new Guid("a66d08e1-2e2d-e011-ac0a-00155d043205"));
reminding.SetColumnValue("RemindTime", UserConnection.CurrentUser.GetCurrentDateTime());
reminding.SetColumnValue("SubjectCaption", "Содержание уведомления");
reminding.SetColumnValue("PopupTitle", "Заголовок уведомления");
reminding.SetColumnValue("SysEntitySchemaId", new Guid("1BAB9DCF-17D5-49F8-9536-8E0064F1DCE0"));
reminding.Save();
return true;  // действие завершено, процесс продолжается
```

`InternalExecute` обязан возвращать `bool`.

## Добавление в бизнес-процесс

1. Конфигурация → пакет (тот же, что у действия, или с зависимостью от него).
2. «Добавить» → «Бизнес-процесс».
3. Заполните «Название» и «Имя».

![Свойства бизнес-процесса](../../media/upload/edkauqamvk74gkrdkkyu6nyfwg7xwk6n.png)

4. Добавьте элемент «Выполнить действие процесса».

![Элемент «Выполнить действие процесса»](../../media/upload/qqslph3i5xztqiyu2lyow0j4j3qshhvn.png)

![Схема бизнес-процесса](../../media/upload/keh02jhhfdcpakiviapmtkxw16xzzvmu.png)

5. Добавьте параметр процесса (например, системная переменная «Контакт текущего пользователя»).

![Параметр процесса](../../media/upload/wgkjiw7mkujxm8lq20v9pscmsb21rewk.png)

6. Настройте элемент: «Какое пользовательское действие выполнить» = «Отправить уведомление пользователю», заполните «Получатель уведомления».

![Параметры элемента «Выполнить действие процесса»](../../media/upload/fsd5055vmjws5wqir12s7m9look9bequ.png)

7. Сохраните. Уведомление появится в [коммуникационной панели](../kommunikatsionnaya-panel/kommunikatsionnaya-panel-elementy-interfeysa.md) получателя.

![Уведомление в коммуникационной панели](../../media/upload/q6i67x3jxzi7mr9j66gq57npmt0kbwby.png)

## Регистрация во вкладке «Действия пользователя»

![Список «Действия пользователя»](../../media/upload/w1rby2cn6n8ba4jcznwg98hjmi8zcss2.png)

Выполните SQL-сценарий (замените `[Имя процесса]` на имя схемы действия):

**MSSQL:**
```sql
INSERT INTO SysProcessUserTask(SysUserTaskSchemaUId, Caption)
SELECT s.UId, s.Caption 
FROM SysSchema s 
WHERE s.Name = '[Имя процесса]'
```

**PostgreSQL:**
```sql
INSERT INTO "SysProcessUserTask" ("SysUserTaskSchemaUId", "Caption")
SELECT s."UId", s."Caption" 
FROM "SysSchema" AS s 
WHERE s."Name" = '[Имя процесса]';
```

После выполнения — перелогин или перекомпиляция.

![Список после работы sql-сценария](../../media/upload/3shx073irrig9knctobzc3zpkpki6tnd.png)

## Связанные темы
