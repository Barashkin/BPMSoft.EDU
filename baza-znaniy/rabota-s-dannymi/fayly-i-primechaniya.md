---
title: "Файлы и примечания"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-dannymi/fayly-i-primechaniya/"
indexed_for_agents: true
section: "Работа с данными"
---
*[База знаний](../../INDEX.md)*

[↑ К оглавлению](../../INDEX.md)

# Файлы и примечания

## Архитектура файловой подсистемы

Каждая сущность, к которой можно прикрепить файлы, имеет связанную файловую сущность — наследника базовой схемы `File` (`BPMSoft.Configuration.FileSchema`). Конвенция именования: `{EntityName}File` (например, `ContactFile`, `AccountFile`).

### Базовая сущность File

| Колонка | Тип | Описание |
|---------|-----|----------|
| `Name` | `MediumText` | Имя файла / URL ссылки |
| `Data` | `Binary` | Бинарные данные файла |
| `Type` | `Lookup → FileType` | Тип: файл, ссылка, ссылка на сущность |
| `Version` | `Integer` | Номер версии (инкрементируется при обновлении Data) |
| `Size` | `Integer` | Размер в байтах |
| `LockedBy` | `Lookup → Contact` | Кем заблокирован для редактирования |
| `LockedOn` | `DateTime` | Дата блокировки |
| `SysFileStorage` | `Lookup → SysFileContentStorage` | Хранилище контента |

### Типы файлов (FileConsts)

```csharp
FileConsts.FileTypeUId       // 529BC2F8-... — файл (бинарные данные в Data)
FileConsts.LinkTypeUId       // 539BC2F8-... — внешняя ссылка (URL в Name)
FileConsts.EntityLinkTypeUId // 549BC2F8-... — ссылка на сущность (БЗ и т. д.)
```

### Файловые сущности базового решения

| Сущность | Файловая сущность | FK-колонка |
|----------|--------------------|-----------|
| `Contact` | `ContactFile` | `ContactId` |
| `Account` | `AccountFile` | `AccountId` |
| `Activity` | `ActivityFile` | `ActivityId` |
| `KnowledgeBase` | `KnowledgeBaseFile` | `KnowledgeBaseId` |
| `Product` | `ProductFile` | `ProductId` |

## Хранилища контента

| Хранилище | Контент хранится | Описание |
|-----------|-----------------|----------|
| **Database** (по умолчанию) | Колонка `Data` (varbinary) | Стандартный режим |
| **IFile API** | Определяется `IFileFactory` | Включается через Feature Toggle `FeatureUseFileApi` |

При включённом File API работа идёт через абстракцию `IFile`:

```csharp
IFileFactory fileFactory = userConnection.GetFileFactory();
var locator = new EntityFileLocator("ContactFile", fileId);
IFile file = fileFactory.Get(locator);

using (Stream stream = file.Read()) { /* чтение */ }
file.Write(dataStream, FileWriteOptions.SinglePart);
file.Delete();
```

## Программное добавление файла

### Через Entity API

```csharp
var schema = userConnection.EntitySchemaManager.GetInstanceByName("ContactFile");
var entity = schema.CreateEntity(userConnection);
entity.SetDefColumnValues();
entity.SetColumnValue("Id", Guid.NewGuid());
entity.SetColumnValue("Name", "Договор.pdf");
entity.SetColumnValue("ContactId", contactId);
entity.SetColumnValue("TypeId", FileConsts.FileTypeUId);
entity.SetStreamValue("Data", new MemoryStream(fileBytes));
entity.SetColumnValue("Size", fileBytes.Length);
entity.Save();
```

### Через IFile API (рекомендуется для нового кода)

```csharp
var fileId = Guid.NewGuid();
var locator = new EntityFileLocator("ContactFile", fileId);
IFile file = userConnection.GetFileFactory().Create(locator);
file.Name = "Договор.pdf";
file.SetAttribute("ContactId", contactId);
using (var stream = new MemoryStream(fileBytes))
{
    file.Write(stream, FileWriteOptions.SinglePart);
}
```

### Через FileRepository

```csharp
var repo = new FileRepository(userConnection);
var uploadInfo = new FileEntityUploadInfo("ContactFile", fileId, "Договор.pdf") {
    TotalFileLength = fileBytes.Length
};
uploadInfo.Content = new MemoryStream(fileBytes);
repo.UploadFile(uploadInfo);
```

### Добавление ссылки вместо файла

```csharp
entity.SetColumnValue("Name", "https://example.com/document.pdf");
entity.SetColumnValue("TypeId", FileConsts.LinkTypeUId);
entity.Save();
```

## REST API

| Операция | URL | Метод |
|----------|-----|-------|
| Загрузка | `/0/rest/FileApiService/UploadFile?entitySchemaName={}&fileId={}&...` | POST (multipart) |
| Скачивание | `/0/rest/FileService/GetFile/{schemaUId}/{fileId}` | GET |

Параметры загрузки: `entitySchemaName`, `fileId`, `fileName`, `parentColumnName`, `parentColumnValue`, `totalFileLength`, `columnName` (обычно `Data`).

Для больших файлов поддерживается chunked upload: заголовок `Content-Range: bytes 0-524287/1048576`, режимы `FileWriteOptions.FirstPart` / `NextPart` / `FinalPart`.

Системная настройка `MaxFileSize` (МБ) ограничивает максимальный размер. При превышении — `MaxFileSizeExceededException`.

## Версионность

Версия автоинкрементируется в событии `OnFileSaving`:

- Тип **файл**: версия +1 при изменении бинарных данных (`Data`)
- Тип **ссылка**: версия +1 при изменении URL (`Name`)
- При создании — версия = 1

Старые версии **не сохраняются** — хранится только текущая. Колонка `Version` показывает количество обновлений.

## Каскадное удаление

`BaseEntityFileDeleteListener` автоматически удаляет связанные файлы при удалении записи сущности:

1. `OnDeleting` — находит файлы по конвенции `{EntityName}File`, обнуляет FK (чтобы избежать constraint violation)
2. `OnDeleted` — удаляет файлы через `IFile.Delete()`
3. `OnDeleteFailed` — восстанавливает FK при ошибке

Feature Toggle: `UseBaseEntityFileDeleteListener`.

## Привязка файлов к пользовательской сущности

### 1. Создайте файловую сущность

Наследник `File` с Lookup-колонкой на вашу сущность (`IsCascade = true`):

```csharp
public class MyEntityFileSchema : BPMSoft.Configuration.FileSchema
{
    protected override void InitializeColumns()
    {
        base.InitializeColumns();
        Columns.Add(CreateMyEntityColumn());
    }

    protected virtual EntitySchemaColumn CreateMyEntityColumn()
    {
        return new EntitySchemaColumn(this, DataValueTypeManager.GetInstanceByName("Lookup")) {
            Name = "MyEntity",
            ReferenceSchemaUId = new Guid("<MyEntity-Schema-UId>"),
            IsIndexed = true,
            IsCascade = true
        };
    }
}
```

### 2. Зарегистрируйте деталь на странице карточки

```javascript
define("MyEntityPageV2", [], function() {
    return {
        entitySchemaName: "MyEntity",
        details: {
            Files: {
                schemaName: "FileDetailV2",
                entitySchemaName: "MyEntityFile",
                filter: {
                    masterColumn: "Id",
                    detailColumn: "MyEntity"
                }
            }
        },
        diff: [
            {
                "operation": "insert",
                "name": "Files",
                "parentName": "NotesAndFilesTab",
                "propertyName": "items",
                "values": {
                    "itemType": BPMSoft.ViewItemType.DETAIL
                }
            }
        ]
    };
});
```

`FileDetailV2` предоставляет UI: drag-and-drop загрузку, списочное/плиточное представление, просмотр файлов (через сервис «Мой офис»), добавление ссылок, скачивание и удаление.

## Поле «Примечания»

Поле `Notes` (тип `MaxSizeText`) — стандартная колонка для хранения HTML-заметок. При сохранении значение проходит HTML-санитизацию (`HtmlSanitizerHelper.Sanitize`). На странице карточки отображается в группе полей «Примечания» на вкладке «Файлы и примечания».

## Связанные разделы

- [API для работы с файлами](../api-dlya-raboty-s-faylami/api-dlya-raboty-s-faylami.md) — интерфейсы IFile, IFileFactory
- [Примеры работы с файлами](../api-dlya-raboty-s-faylami/primery-dlya-raboty-s-faylami.md)
- [Реализация детали «Файлы и ссылки»](../detal/realizovat-detal-tipa-fayly-i-ssylki.md)
- [Класс Entity](../operatsii-s-dannymi-back-end/klass-entity.md) — `SetStreamValue`, `Save`
