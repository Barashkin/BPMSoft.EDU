---
title: "Интерфейсы для работы с файлами"
description: "IFileLocator, IFile, IFileFactory, хранилища метаданных и контента, регистрация своего хранилища."
keywords: [IFileLocator, IFile, IFileFactory, IFileContentStorage, FileMetadata]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "API для работы с файлами"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/api-dlya-raboty-s-faylami/api-dlya-raboty-s-faylami/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **API для работы с файлами***

[↑ К оглавлению](../../INDEX.md)

# Интерфейсы для работы с файлами

> **Назначение:** обзор интерфейсов и классов BPMSoft для операций с файлами — локаторы, метаданные, хранилища контента и регистрация пользовательского хранилища.

В BPMSoft для разработчика предоставлены специальные интерфейсы и классы для выполнения различных операций с файлами. 

## Поиск файлов

Интерфейс **BPMSoft.File.Abstractions.IFileLocator** описывает возможности файлового локатора — определение местоположения файла в хранилище. Параметр **RecordId** — уникальный идентификатор файла в локаторе.

В BPMSoft предусмотрена возможность разработки различных реализаций локаторов для разных типов хранилищ. Класс **BPMSoft.File.EntityFileLocator** — реализация локатора для встроенного хранилища «Файлы и ссылки»; в классе есть свойство для указания имени схемы объекта, в котором хранится файл. 

## Компоненты файла

Файл в системе состоит из двух компонентов — метаданных файла, которые описывают размер, имя, дату создания, а также другие свойства файла и непосредственно самого контента файла, который представляет собой содержимое файла. 

Метаданные файлов описываются абстрактным классом BPMSoft.File.Abstractions.Metadata.FileMetadata. Для хранения метаданных в объекте [Файлы и ссылки] применяется его конкретная реализация — BPMSoft.File.Metadata.EntityFileMetadata. 

Метаданные файла и его контент хранятся в системе в разных хранилищах: 

  * **IFileMetadataStorage** — хранилище метаданных файла;
  * **IFileContentStorage** — хранилище контента;
  * **IFile** — методы для асинхронной работы с файлами из любых хранилищ; **FileUtils** — синхронные варианты.


## Получить файл

Интерфейс BPMSoft.File.Abstractions.IFileFactory предоставляет методы для создания и получения объектов некоторого класса, реализующего интерфейс BPMSoft.File.Abstractions.IFile. Доступ к фабрике, которая реализует этот интерфейс, осуществляется методами класса BPMSoft.File.FileFactoryUtils, расширяющего класс UserConnection. 

Файловый локатор однозначно определяет место хранения всех файлов. Доступ к файлу осуществляется по его уникальному идентификатору. 

## Создать и зарегистрировать новый тип хранилища файлов

Для создания нового типа хранилища файлов необходимо:

  1. Разработать реализацию интерфейса **BPMSoft.File.Abstractions.Content.IFileContentStorage**. Пример:

```csharp
// Контекст: пользовательское файловое хранилище (чтение/запись/удаление/копирование/перемещение).
// Предусловия: пространства имён BPMSoft.File.Abstractions, BPMSoft.File.Metadata.
namespace BPMSoft.Configuration
{
    using System.IO;
    using System.Threading.Tasks;
    using BPMSoft.File.Abstractions;
    using BPMSoft.File.Abstractions.Content;
    using BPMSoft.File.Abstractions.Metadata;
    using BPMSoft.File.Metadata;
    
    /// <summary>
    /// Реализует создание пользовательского файлового хранилища.
    /// </summary>
    public class CustomFileStorage : IFileContentStorage
    {
        /// <summary>
        // Путь к хранилищу.
        /// </summary>
        private const string BaseFileStoragePath = "[Путь к хранилищу]";
        
        /// <summary>
        /// Получает путь к файлу.
        /// <param name=“fileMetadata”> FileMetadata. </param>
        /// </summary>
        private static string GetPath(FileMetadata fileMetadata) {
            var metadata = (EntityFileMetadata)fileMetadata;
            string key = $"{metadata.EntitySchemaName}\\{metadata.RecordId}_{fileMetadata.Name}";
            return Path.Combine(BaseFileStoragePath, key);
            }
        
        /// <summary>
        /// Читает файл.
        /// <param name=“context”> FileContentReadContext. </param>
        /// </summary>
        public Task<Stream> ReadAsync(IFileContentReadContext context) {
            string filePath = GetPath(context.FileMetadata);
            Stream stream = System.IO.File.OpenRead(filePath);
            return Task.FromResult(stream);
            }
        
        /// <summary>
        /// Записывает файл.
        /// param name=“context”> IFileContentWriteContext. </param>
        /// </summary>
        public async Task WriteAsync(IFileContentWriteContext context) {
            string filePath = GetPath(context.FileMetadata);
            FileMode flags = context.WriteOptions != FileWriteOptions.SinglePart
            ? FileMode.Append
            : FileMode.OpenOrCreate;
            string dirPath = Path.GetDirectoryName(filePath);
            if (!Directory.Exists(dirPath)) {
                Directory.CreateDirectory(dirPath);
                }
            using (var fileStream = System.IO.File.Open(filePath, flags)) {
                context.Stream.CopyToAsync(fileStream);
                }
            }
        
        /// <summary>
        /// Удаляет файл.
        /// <param name=”context” > IFileContentDeleteContext. </param>
        /// </summary>
        public Task DeleteAsync(IFileContentDeleteContext context) {
            string filePath = GetPath(context.FileMetadata);
            System.IO.File.Delete(filePath);
            return Task.CompletedTask;
            }
        
        /// <summary>
        /// Копирует файл.
        /// <param name=“context” > IFileContentCopyMoveContext. </param>
        /// </summary>
        public Task CopyAsync(IFileContentCopyMoveContext context) {
            string sourceFilePath = GetPath(context.SourceMetadata);
            string targetFilePath = GetPath(context.TargetMetadata);
            System.IO.File.Copy(sourceFilePath, targetFilePath);
            return Task.CompletedTask;
            }
        
        /// <summary>
        /// Перемещает файл.
        /// <param name=“context” > IFileContentCopyMoveContext. </param>
        /// </summary>
        public Task MoveAsync(IFileContentCopyMoveContext context) {
            string sourceFilePath = GetPath(context.SourceMetadata);
            string targetFilePath = GetPath(context.TargetMetadata);
            System.IO.File.Move(sourceFilePath, targetFilePath);
            return Task.CompletedTask;
            }
        }
    }
```

Результат: класс, пригодный для регистрации в SysFileContentStorage.

  2. При необходимости создать хранилище метаданных, свои типы локатора и метаданных.
  3. Зарегистрировать хранилище в справочнике «Хранилища содержимого файлов» (таблица **SysFileContentStorage**). В колонке «Название типа хранилища» указать имя по шаблону **BPMSoft.Configuration.CustomFileStorage, BPMSoft.Configuration** (CustomFileStorage — класс, реализующий IFileContentStorage).
  4. В системных настройках установить «Активное хранилище содержимого файлов» (код **ActiveFileContentStorage**) на новый тип хранилища (Рисунок 1).


Рисунок 1 — Активное хранилище содержимого файлов

![Рисунок 1 — Активное хранилище содержимого файлов](../../media/upload/wl0ow04qtgggqvfpgogsxc3jth1j1d1j.png)  
## Исключения при работе с файлами 

Ниже представлено описание исключений при работе с файлами. 

Таблица 1 — Набор исключений при работе с файлами 

**** |  **Ошибки**  
---|---  
**Условия возникновения** |  **Тип исключения** |  **Сообщение**  
При обращении к любому свойству или методу интерфейса IFile, если метаданные файла отсутствуют  |  BPMSoft.File.Abstractions. FileNotFoundByLocatorException  |  File not found by locator '{тип_локатора}{локатор.ToString}'   
Попытка удалить файл с состоянием FileMetadata.StoringState == FileStoringState.New, который был только что создан  |  System.InvalidOperationException  |  Can't delete new file: '{тип_локатора}, {локатор.ToString}'   
Попытка сохранения файла с пустым значением в свойстве Name (без указания имени файла)  |  BPMSoft.Common.NullOrEmptyException  |  File name cannot be null or empty   
Хранилище метаданных файла не обнаружено  |  System.InvalidOperationException  |  Can't find a metadata storage for the '{тип_локатора}' locator type   
Хранилище контента файла не обнаружено  |  System.InvalidOperationException  |  Can't find a content storage for the '{тип_метаданных}' metadata type   
  
## Связанные темы

- [Примеры для работы с файлами](./primery-dlya-raboty-s-faylami.md)
- [Стабилизация производительности при одновременном скачивании больших файлов](../diagnostika-proizvoditelnosti-bpmsoft/stabilizatsiya-proizvoditelnosti-pri-odnovremennom-skachivanii-bolshikh-faylov.md)
