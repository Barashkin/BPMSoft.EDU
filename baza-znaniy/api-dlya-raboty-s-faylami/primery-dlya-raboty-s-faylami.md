---
title: "Примеры для работы с файлами"
description: "Получение IFile по локатору, создание файла, запись/чтение контента, копирование, перемещение, удаление."
keywords: [IFile, EntityFileLocator, CreateFile, GetFile, FileWriteOptions]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "API для работы с файлами"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/api-dlya-raboty-s-faylami/primery-dlya-raboty-s-faylami/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **API для работы с файлами***

[↑ К оглавлению](../../INDEX.md)

# Примеры для работы с файлами

> **Назначение:** типовые сценарии работы с файлами через IFile и EntityFileLocator — получение, создание, запись/чтение контента, копирование, перемещение, удаление.

Для работы с примерами используются пространства имён **BPMSoft.Common** и **BPMSoft.File**.

## Получить IFile для существующего файла

```csharp
// Контекст: получение объекта IFile по локатору существующего файла CaseFile.
// Предусловия: UserConnection, recordId — Id записи файла в схеме CaseFile.
IFileFactory fileFactory = UserConnection.GetFileFactory();
var caseFileLocator = new EntityFileLocator("CaseFile", recordId);
IFile file = fileFactory.Get(caseFileLocator);

// Результат: file — для чтения/записи контента и метаданных.
```

## Получить IFile для нового файла

```csharp
// Контекст: создание объекта IFile для нового файла (метаданные и контент ещё не сохранены).
Guid recordId = Guid.NewGuid();
var caseFileLocator = new EntityFileLocator("CaseFile", recordId);
IFile file = UserConnection.CreateFile(caseFileLocator);

// Результат: file — экземпляр для последующего задания Name, атрибутов, контента и Save().
```

## Создание нового файла

```csharp
// Контекст: создание файла в схеме ActivityFile с именем и привязкой к активности, запись контента.
// Предусловия: UserConnection, activityId — Id активности.
Guid fileId = Guid.NewGuid();
var activityFileLocator = new EntityFileLocator("ActivityFile", fileId);
IFile file = UserConnection.CreateFile(activityFileLocator);
file.Name = "New file";
file.SetAttribute("ActivityId", activityId);
file.Save();
var content = new byte[] { 0x10, 0x12, 0x14 };
using (var stream = new MemoryStream(content)) {
    file.Write(stream, FileWriteOptions.SinglePart);
}

// Результат: метаданные и контент сохранены в хранилищах.
```

## Читать содержимое файла

```csharp
// Контекст: чтение всего контента файла ActivityFile в массив байт.
// Предусловия: recordId — Id записи файла.
var content = new byte[] {};
var activityFileLocator = new EntityFileLocator("ActivityFile", recordId);
IFile file = UserConnection.GetFile(activityFileLocator);
using (Stream stream = file.Read()) {
    content = stream.ReadToEnd();
}

// Результат: content — содержимое файла.
```

## Копировать файл, переместить и удалить

```csharp
// Контекст: копирование файла в новый ActivityFile, затем перемещение в ContactFile и удаление исходного.
// Предусловия: fileId — Id существующего файла ActivityFile.
var activityfileLocator = new EntityFileLocator("ActivityFile", fileId);
IFile file = UserConnection.GetFile(activityfileLocator);
// ... чтение content через file.Read() ...

Guid copyFileId = Guid.NewGuid();
var copyFileLocator = new EntityFileLocator("ActivityFile", copyFileId);
IFile copyFile = UserConnection.CreateFile(copyFileLocator);
copyFile.Name = file.Name + " - Copy";
copyFile.Save();
copyFile.Write(new MemoryStream(content), FileWriteOptions.SinglePart);
// Альтернатива: file.Copy(copyFile);

Guid newFileId = Guid.NewGuid();
var newFileLocator = new EntityFileLocator("ContactFile", newFileId);
IFile newFile = UserConnection.CreateFile(newFileLocator);
newFile.Name = file.Name + " - New";
newFile.Save();
file.Move(newFile);
file.Delete();

// Результат: контент в newFile, исходный file удалён.
```

## Связанные темы

- [Интерфейсы для работы с файлами](./api-dlya-raboty-s-faylami.md)
