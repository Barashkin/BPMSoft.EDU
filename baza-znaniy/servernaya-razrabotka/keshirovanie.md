---
title: "Кэширование"
description: "Хранилища данных и кэш BPMSoft: уровни Request/Session/Application, доступ через UserConnection, прокси, локальное кэширование."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Серверная разработка"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/servernaya-razrabotka/keshirovanie/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Серверная разработка***

[↑ К оглавлению](../../INDEX.md)

# Кэширование

> **Назначение:** механизм хранилищ данных (data store) и кэша (cache) для размещения редко и часто запрашиваемых данных на внешнем сервере (Redis, Dragonfly, KeyDB) или в памяти процесса; минимизация сетевых обращений критична для производительности.

## Хранилища данных и кэш

BPMSoft предоставляет два типа хранилищ: **хранилище данных** (data store) и **кэш** (cache). Оба размещаются на внешнем сервере хранения — **Redis**, **Dragonfly** или **KeyDB** (исключение — уровень Request, хранящийся в памяти процесса).

Каждое обращение к хранилищу — это сетевой вызов с сериализацией/десериализацией, поэтому минимизация запросов критична для производительности.

Базовые операции: чтение/запись по ключу и удаление по ключу.

## Хранилище данных

Хранит редко изменяемые данные до явного удаления.

| Уровень | Область видимости | Время жизни |
|---------|------------------|-------------|
| **Request** | Текущий HTTP-запрос | До завершения запроса (in-memory) |
| **Session** | Сессия текущего пользователя | До завершения сессии |
| **Application** | Всё приложение | До явной очистки или перезапуска хранилища |

## Хранилище кэша

Хранит часто запрашиваемые данные с контролем устаревания. Элементы автоматически удаляются по истечении TTL или произвольно (eviction). При обращении к отсутствующему ключу данные необходимо повторно загрузить из источника.

| Уровень | Область видимости | Удаление |
|---------|------------------|----------|
| **Workspace** | Все пользователи рабочего пространства | При удалении workspace |
| **Session** | Сессия текущего пользователя | При завершении сессии |
| **Application** | Всё приложение | До явной очистки хранилища |

## Классы хранилищ (`BPMSoft.Core.Store`)

| Класс / Интерфейс | Назначение |
|-------------------|-----------|
| `IBaseStore` | Базовый интерфейс: `this[key]`, `Remove(key)`, `Initialize(params)` |
| `IDataStore` | Расширяет `IBaseStore` свойством `Keys` (использовать только в крайних случаях) |
| `ICacheStore` | Расширяет `IBaseStore` методом `GetValues(IEnumerable<string> keys)` для пакетного чтения |
| `Store` | Статический класс с провайдерами `Store.Data[level]` и `Store.Cache[level]` |

> **Важно (.NET 8).** Статические свойства `Store.Data` / `Store.Cache` недоступны. Используйте свойства `UserConnection` (см. ниже).

## Доступ через UserConnection

`UserConnection` предоставляет короткие ссылки на все уровни хранилищ:

| Свойство | Тип | Уровень |
|----------|-----|---------|
| `RequestData` | Data Store | Request |
| `SessionData` | Data Store | Session |
| `ApplicationData` | Data Store | Application |
| `SessionCache` | Cache | Session |
| `WorkspaceCache` | Cache | Workspace |
| `ApplicationCache` | Cache | Application |

```csharp
// Контекст: запись и чтение значения из кэша сессии.
// Предусловия: UserConnection.

string cacheKey = "MyKey";
UserConnection.SessionCache[cacheKey] = "MyValue";
string value = UserConnection.SessionCache[cacheKey] as string;
// Результат: value содержит "MyValue".
```

## Кэш в EntitySchemaQuery

`EntitySchemaQuery` поддерживает кэширование результатов. По умолчанию — кэш уровня сессии с локальным хранением. Ключ задаётся через `CacheItemName`, хранилище — через `Cache` (любая реализация `ICacheStore`).

```csharp
var esq = new EntitySchemaQuery(UserConnection.EntitySchemaManager, "Contact");
esq.AddColumn("Name");
esq.CacheItemName = "EsqResultItem";
var contacts = esq.GetEntityCollection(UserConnection);
// При повторном вызове (если запрос не изменился) данные берутся из кэша.
```

## Прокси-классы хранилищ

Прокси-классы — промежуточный слой между вызывающим кодом и хранилищем. Каждый прокси сам реализует интерфейс хранилища, что позволяет выстраивать цепочки обработки.

Применение:
- **Трансформация ключей** — добавление префикса для изоляции данных между пользователями или модулями
- **Локальное кэширование** — снижение обращений к внешнему хранилищу
- **Произвольная логика** — валидация, логирование, трансформация данных

Цепочки прокси настраиваются в `Web.config` (секции `storeDataAdapters` / `storeCacheAdapters`):

```xml
<storeDataAdapters>
    <storeAdapter levelName="Request" type="RequestDataAdapterClassName">
        <proxies>
            <proxy name="Proxy1" type="ProxyClassName1" />
            <proxy name="Proxy2" type="ProxyClassName2" />
        </proxies>
    </storeAdapter>
</storeDataAdapters>
```

Порядок выполнения: `Proxy2 → Proxy1 → Adapter` (обратный порядку объявления).

### Интерфейсы прокси

| Интерфейс | Свойство |
|-----------|----------|
| `IDataStoreProxy` | `DataStore` — ссылка на нижележащее хранилище данных |
| `ICacheStoreProxy` | `CacheStore` — ссылка на нижележащий кэш |

### Трансформация ключей

**`PrefixKeyTransformerProxy`** (для кэша) и **`DataStoreKeyTransformerProxy`** (для данных) — добавляют префикс к ключу, обеспечивая уникальность:

```csharp
string prefix = "ModuleA_";
ICacheStore proxyCache = new PrefixKeyTransformerProxy(prefix, UserConnection.SessionCache);

proxyCache["key"] = "CachedValue";
// Фактический ключ в хранилище: "ModuleA_key"

var fromProxy = (string)proxyCache["key"];
var fromGlobal = (string)UserConnection.SessionCache["ModuleA_key"];
// fromProxy == fromGlobal
```

```csharp
string prefix = "customPrefix";
IDataStore proxyStorage = new DataStoreKeyTransformerProxy(prefix) {
    DataStore = UserConnection.SessionData
};
proxyStorage["Key"] = "StoredValue";
// Фактический ключ: "customPrefixKey"
```

Для создания собственных прокси наследуйтесь от `KeyTransformerProxy` (кэш) — он содержит готовую реализацию `ICacheStoreProxy`.

## Локальное кэширование

`LocalCachingProxy` — встроенный прокси для in-memory кэша с контролем актуальности. Обращается к внешнему хранилищу только при устаревании локальных данных. Элементы объединяются в **группы актуальности** для пакетной инвалидации.

Методы расширения из `CacheStoreUtilities`:

| Метод | Назначение |
|-------|-----------|
| `WithLocalCaching()` | Возвращает `LocalCachingProxy` |
| `WithLocalCachingOnly(group)` | Локальное кэширование с контролем актуальности группы |
| `ExpireGroup(group)` | Пометить все элементы группы как устаревшие |

```csharp
ICacheStore cache1 = UserConnection.WorkspaceCache.WithLocalCaching("Group1");
cache1["Key1"] = "Value1";

ICacheStore cache2 = UserConnection.WorkspaceCache.WithLocalCaching("Group1");
cache2["Key2"] = "Value2";

cache2.ExpireGroup("Group1");

// Key1 и Key2 помечены как устаревшие (оба в Group1)
var v1 = cache1["Key1"]; // null
var v2 = cache1["Key2"]; // null
```

## Рекомендации по работе с хранилищами

### Все объекты должны быть сериализуемыми

Ядро сериализует данные перед записью и десериализует при чтении.

### Минимизируйте обращения к хранилищу

**Плохо** — двойное обращение (проверка + чтение):

```csharp
if (UserConnection.SessionData["SomeKey"] != null) {
    return (string)UserConnection.SessionData["SomeKey"];
}
```

**Хорошо** — одно обращение:

```csharp
object value = UserConnection.SessionData["SomeKey"];
if (value != null) {
    return (string)value;
}
```

Или через extension-метод:

```csharp
return UserConnection.SessionData.GetValue<string>("SomeKey");
```

**Плохо** — проверка перед удалением:

```csharp
if (UserConnection.SessionData["SomeKey"] != null) {
    UserConnection.SessionData.Remove("SomeKey");
}
```

**Хорошо** — удаление без проверки:

```csharp
UserConnection.SessionData.Remove("SomeKey");
```

### Явно записывайте изменённые объекты

Изменения в полученном из хранилища объекте **не** сохраняются автоматически:

```csharp
var dic = (Dictionary<string, string>)UserConnection.SessionData["SomeDictionary"];
dic["Key"] = "ChangedValue";
dic.Add("NewKey", "NewValue");

// Без этой строки изменения потеряются:
UserConnection.SessionData["SomeDictionary"] = dic;
```

## Связанные темы

- [Back-end (C#)](./back-end-c-.md)
- [Класс EntitySchemaQuery](../dannye/klass-entityschemaquery.md)
