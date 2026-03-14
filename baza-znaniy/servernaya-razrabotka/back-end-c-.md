---
title: "Back-end (C#)"
description: "Обзор серверной разработки: ядро и конфигурация, ORM и прямой доступ к данным, WCF-сервисы, EntityEventListener, бизнес-процессы, инструменты."
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Серверная разработка"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/servernaya-razrabotka/back-end-c-/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Серверная разработка***

[↑ К оглавлению](../../INDEX.md)

# Back-end (C#)

> **Назначение:** серверная часть разделена на ядро (неизменяемый runtime) и конфигурацию (слой разработки); вся пользовательская back-end логика реализуется на уровне конфигурации — данные, веб-сервисы, событийная модель Entity, бизнес-процессы.

Способы размещения серверного кода:

| Способ | Когда использовать |
|--------|-------------------|
| Схема «Исходный код» | Конфигурационные классы, EventListener'ы, сервисы — редактирование во встроенной IDE или внешней IDE |
| Действие процесса | Переиспользуемая логика в бизнес-процессах (элемент «Выполнить действие процесса») |
| Пакет-проект | Полноценный C#-проект (`.csproj`), удобная отладка и unit-тесты |
| Внешняя библиотека (DLL) | Скомпилированная сборка, подключаемая к пакету |

## Работа с данными

### ORM: `EntitySchemaQuery` и `Entity`

Рекомендуемый подход к работе с данными. Классы из пространства имён `BPMSoft.Core.Entities`:

| Класс | Назначение |
|-------|-----------|
| **EntitySchemaQuery** (ESQ) | Построитель запросов `SELECT` с учётом прав доступа и кэша. Поддерживает фильтры, сортировки, агрегации, JOIN через lookup-колонки |
| **Entity** | Объект-запись таблицы. Предоставляет CRUD-операции (`FetchFromDB`, `Save`, `Delete`), доступ к значениям колонок и метаданным |

```csharp
var esq = new EntitySchemaQuery(userConnection.EntitySchemaManager, "Contact");
esq.AddColumn("Name");
esq.AddColumn("Account.Name");
esq.Filters.Add(esq.CreateFilterWithParameters(
    FilterComparisonType.Equal, "City.Name", "Москва"));
var contacts = esq.GetEntityCollection(userConnection);
```

См. [Класс EntitySchemaQuery](../dannye/klass-entityschemaquery.md), [Класс Entity](../operatsii-s-dannymi-back-end/klass-entity.md), [Доступ к данным через ORM](../operatsii-s-dannymi-back-end/dostup-k-dannym-cherez-orm.md).

### Прямой доступ: `BPMSoft.Core.DB`

Низкоуровневый SQL-билдер. **Игнорирует права доступа** и Entity-кэш — запросы выполняются напрямую к СУБД. Используется для массовых операций, сложных подзапросов и случаев, когда ORM избыточен.

| Класс | SQL-аналог |
|-------|-----------|
| `Select` | `SELECT` — выборка с JOIN, подзапросами, агрегациями |
| `Insert` | `INSERT` — вставка записей |
| `InsertSelect` | `INSERT INTO ... SELECT ...` |
| `Update` | `UPDATE` — изменение записей |
| `Delete` | `DELETE` — удаление записей |
| `DBExecutor` | Выполнение произвольных SQL-строк или экземпляров билдера |

```csharp
var select = new Select(userConnection)
    .Column("c", "Name")
    .Column("a", "Name").As("AccountName")
    .From("Contact").As("c")
    .InnerJoin("Account").As("a").On("c", "AccountId").IsEqual("a", "Id")
    .Where("c", "CityId").IsEqual(Column.Parameter(cityId)) as Select;

using (DBExecutor executor = userConnection.EnsureDBConnection()) {
    using (IDataReader reader = select.ExecuteReader(executor)) {
        while (reader.Read()) {
            string name = reader.GetColumnValue<string>("Name");
        }
    }
}
```

См. [Прямой доступ к данным](../operatsii-s-dannymi-back-end/pryamoy-dostup-k-dannym.md), [Класс Select](../chtenie-dannykh/klass-select.md).

> **Рекомендация.** По умолчанию используйте ORM (`EntitySchemaQuery` / `Entity`). Прибегайте к `BPMSoft.Core.DB` только при обоснованной необходимости — массовые обновления, сложные SQL-конструкции, работа вне контекста прав.

## Веб-сервисы

### Системные сервисы

BPMSoft предоставляет встроенные REST-сервисы для внешних интеграций:

| Сервис | URL | Назначение |
|--------|-----|-----------|
| **OData 4** | `/0/odata/{EntityName}` | CRUD-операции по стандарту OData. Стандартные HTTP-методы (`GET`, `POST`, `PATCH`, `DELETE`) |
| **DataService** | `/0/DataService/json/SyncReply/{ClassName}` | Проприетарный REST-сервис для CRUD через JSON data contracts |
| **ProcessEngineService** | `/0/ServiceModel/ProcessEngineService.svc/{ProcessName}/Execute?params` | Запуск бизнес-процессов с передачей входных параметров |

См. [OData](../odata/odata.md), [DataService](../integratsii/dataservice.md), [ProcessEngineService](../servis-zapuska-biznes-protsessov/zapustit-biznes-protsess-cherez-veb-servis-processengineservice.md).

### Пользовательские WCF-сервисы

Конфигурационные REST/JSON сервисы для реализации серверной бизнес-логики, вызываемой с клиента.

**Базовый URL:** `POST /0/rest/{ServiceName}/{MethodName}`

Структура сервиса:

```csharp
using System.ServiceModel;
using System.ServiceModel.Web;
using System.ServiceModel.Activation;

namespace BPMSoft.Configuration
{
    [ServiceContract]
    [AspNetCompatibilityRequirements(RequirementsMode = AspNetCompatibilityRequirementsMode.Required)]
    public class MyService
    {
        private UserConnection _userConnection;
        private UserConnection UserConnection =>
            _userConnection ?? (_userConnection =
                (UserConnection)HttpContext.Current.Session["UserConnection"]);

        [OperationContract]
        [WebInvoke(Method = "POST", UriTemplate = "DoSomething",
            BodyStyle = WebMessageBodyStyle.Wrapped,
            RequestFormat = WebMessageFormat.Json,
            ResponseFormat = WebMessageFormat.Json)]
        public ConfigurationServiceResponse DoSomething(string paramName)
        {
            var response = new ConfigurationServiceResponse();
            try {
                // бизнес-логика
            } catch (Exception e) {
                response.Exception = e;
            }
            return response;
        }
    }
}
```

Ключевые атрибуты:

| Атрибут | Назначение |
|---------|-----------|
| `[ServiceContract]` | Объявление WCF-контракта |
| `[OperationContract]` | Объявление метода контракта |
| `[DefaultServiceRoute]` | Маршрут `/0/rest/...` |
| `[SspServiceRoute]` | Маршрут для портала самообслуживания |
| `[WebInvoke]` | HTTP-метод, URI-шаблон, формат запроса/ответа |

`ConfigurationServiceResponse` — стандартный DTO ответа с полями `Success` и `Exception`.

Вызов с клиента:

```javascript
BPMSoft.ServiceHelper.callService("MyService", "DoSomething",
    function(response) { /* обработка */ },
    { paramName: "value" }, this);
```

См. [Возможности интеграции](../integratsii/vozmozhnosti-integratsii.md).

## Бизнес-логика объектов (событийный слой)

Два механизма обработки событий Entity:

### 1. EntityEventListener (рекомендуемый)

Декларативный подход — класс-слушатель, привязанный к схеме через атрибут. Платформа находит слушателей рефлексией.

```csharp
using BPMSoft.Core.Entities;
using BPMSoft.Core.Entities.Events;

[EntityEventListener(SchemaName = "Contact")]
public class ContactCustomEventListener : BaseEntityEventListener
{
    public override void OnSaving(object sender, EntityBeforeEventArgs e)
    {
        var entity = (Entity)sender;
        UserConnection userConnection = entity.UserConnection;

        var changedColumns = entity.GetChangedColumnValues();
        bool nameChanged = changedColumns.Any(c => c.Name == "Name");

        if (nameChanged) {
            // валидация, обогащение данных и т.д.
        }
    }

    public override void OnSaved(object sender, EntityAfterEventArgs e)
    {
        // логика после сохранения
    }
}
```

Доступные события:

| Метод | Когда срабатывает |
|-------|------------------|
| `OnSaving` / `OnSaved` | Перед / после сохранения (INSERT или UPDATE) |
| `OnInserting` / `OnInserted` | Перед / после вставки |
| `OnUpdating` / `OnUpdated` | Перед / после обновления |
| `OnDeleting` / `OnDeleted` | Перед / после удаления |

Для отмены операции: `e.IsCanceled = true;`

### 2. EventsProcess (встроенный процесс событий)

Более ранний механизм — EmbeddedProcess, привязанный к жизненному циклу Entity. Используется в базовом решении для сложных цепочек обработки (синхронизация адресов, коммуникаций, карьеры и т.д.). Код генерируется платформой в partial-классах:

- `{Entity}Schema.Base.cs` — FlowElement'ы и маршрутизация
- `{Entity}.Base.cs` — virtual-методы с бизнес-логикой

```csharp
public partial class Contact_BaseEventsProcess<TEntity>
{
    public virtual void FillSgmOrNameField() {
        var changedColumns = Entity.GetChangedColumnValues();
        if (NamePartColumnChanged(changedColumns, "Name")) {
            SetSgm(Entity as Contact);
        } else if (NamePartColumnChanged(changedColumns, "Surname") ||
                   NamePartColumnChanged(changedColumns, "GivenName")) {
            SetName(Entity as Contact);
        }
    }
}
```

> **Рекомендация.** Для новой логики используйте `EntityEventListener`. EventsProcess применяйте только при расширении существующих цепочек базового решения.

### AppEventListener — события жизненного цикла приложения

Для логики, выполняемой при старте/остановке приложения или сессии:

```csharp
public class MyAppEventListener : IAppEventListener
{
    public void OnAppStart(AppEventContext context) {
        // регистрация DI-сервисов, планировщиков и т.д.
    }
    public void OnAppEnd(AppEventContext context) { }
    public void OnSessionStart(AppEventContext context) { }
    public void OnSessionEnd(AppEventContext context) { }
}
```

## Бизнес-процессы

### Задание-сценарий (ScriptTask)

Элемент бизнес-процесса для выполнения произвольного C#-кода:

```csharp
bool ScriptTask1Execute(ProcessExecutingContext context) {
    var contactId = Get<Guid>("ContactId");
    // произвольная логика
    Set<string>("Result", "Done");
    return true;
}
```

Ограничения: код привязан к конкретному процессу, сложно переиспользовать и тестировать.

### Действие процесса (UserTask)

Переиспользуемый элемент, состоящий из:
- **Конфигурационная схема** — определяет параметры и логику (создаётся один раз)
- **Экземпляр** — конкретное использование в элементе «Выполнить действие процесса» с заданными значениями параметров

Преимущества перед ScriptTask:
- Повторное использование в разных процессах
- Централизованное обновление логики
- Явные входные/выходные параметры

См. [Разработка конфигурационных элементов](../vstroennye-instrumenty/razrabotka-konfiguratsionnykh-elementov.md), [Дизайнер процессов](../nachalo-raboty-s-biznes-protsessami/dizayner-protsessov.md).

## Инструменты разработки

### Схема «Исходный код»

C#-схема в составе пакета. Редактируется во встроенной IDE (раздел «Конфигурация») или во внешней IDE после синхронизации с файловой системой.

Жизненный цикл: редактирование → **Сохранить** (метаданные) → **Опубликовать** (компиляция, применение в runtime).

> **Важно.** Наименования пользовательских классов не должны совпадать с базовыми — при обновлении платформы могут появиться одноимённые классы ядра, что приведёт к ошибкам компиляции.

См. [Разработка конфигурационных элементов](../vstroennye-instrumenty/razrabotka-konfiguratsionnykh-elementov.md), [Внешние IDE](../storonnie-intsurmenty/vneshnie-ide.md).

### Внешние библиотеки

Скомпилированные .NET-сборки (DLL), подключаемые к пакету. Позволяют использовать наследование, инкапсуляцию и сторонние NuGet-зависимости.

### Пакеты-проекты

Особый тип пакета со структурой полноценного C#-проекта (`.csproj`). Содержит исходные `.cs`-файлы, что упрощает отладку, навигацию по коду и написание тестов.

См. [Пакет-проект](../rabota-s-paketami/paket-proekt.md).

## Связанные темы

- [Доступ к данным через ORM](../operatsii-s-dannymi-back-end/dostup-k-dannym-cherez-orm.md)
- [Прямой доступ к данным](../operatsii-s-dannymi-back-end/pryamoy-dostup-k-dannym.md)
- [Кэширование](./keshirovanie.md)
- [Отладка back-end](./otladka-back-end.md)
- [Возможности интеграции](../integratsii/vozmozhnosti-integratsii.md)
