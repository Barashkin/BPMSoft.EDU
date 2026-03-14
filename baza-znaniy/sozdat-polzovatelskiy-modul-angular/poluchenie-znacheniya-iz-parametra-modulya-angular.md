---
title: "Получение значения из параметра модуля Angular"
description: "Получение значений параметров модуля через ComponentsDataService, работа с базовыми типами, локализуемыми строками и справочными полями."
keywords: [модуль Angular, параметры, ComponentsDataService, getComponentsData]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Создание пользовательского модуля Angular"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/sozdat-polzovatelskiy-modul-angular/poluchenie-znacheniya-iz-parametra-modulya-angular/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Создать пользовательский модуль Angular***

[↑ К оглавлению](../../INDEX.md)

# Получение значения из параметра модуля Angular

> **Назначение:** получение в компоненте Angular значений параметров, заданных при добавлении модуля на страницу: инъекция ComponentsDataService, getComponentsData, работа с объектами, локализуемыми строками и справочниками.

Для получения значений параметров, заданных при добавлении модуля, необходимо выполнить следующие шаги: 

  1. Перед началом работы убедитесь, что в Angular модуле присутствуют необходимые параметры. В качестве примера рассмотрим параметр с кодом myParam1.
  2. Для доступа к значениям параметров необходимо импортировать соответствующий сервис и сделать его инъекцию в компонент Angular модуля.


      
      1. import { ComponentsDataService } from "src/services/components-data-service";
        2.  
        3. ...
        4.  
```csharp
constructor (
    //Предыдущие инъекции
    private componentsDataService: ComponentsDataService
    ) {}
```

    
    

  3. Для получения объекта со значениями параметров необходимо вызвать метод getComponentsData сервиса. Поскольку метод возвращает **Observable** , нужно подписаться на него или использовать операторы из библиотеки **rxjs**.


      
```javascript
ngOnInit(): void { 
    this.componentsDataService 
    .getComponentsData()
    .subscribe((params: any) => {
            // Будет выведено значение параметра myParam1 
            console.log(params.myParam1); 
            };
        }
```

    
    

## Работа с базовыми типами данных

Параметры, содержащие объектные и логические значения, хранятся в виде строк, поэтому их необходимо преобразовать с помощью JSON.parse().
      
```javascript
ngOnInit(): void {
    this.componentsDataService
    .getComponentsData()
    .subscribe((res: any) => {
            const myParam1Value = JSON.parse(res.myParam1);
            console.log(myParam1Value);
            });
    }
```

    
    

_**_Примечание._** В настоящее время числовые значения параметров также хранятся в виде строк. Рекомендуется использовать метод JSON.parse() для их преобразования._

## Работа с локализуемой строкой

Для работы с локализуемыми строками необходимо использовать сервис LocalizationService. 
      
      1. import { LocalizationService } from "src/services/localization.service";
        2.  
        3. ...
        4.  
```csharp
constructor(
    //Предыдущие инъекции
    private localizationService: LocalizationService
    ) {}

...

ngOnInit(): void {
    this.componentsDataService
    .getComponentsData()
    .subscribe((res: any) => {
            const caption = this.localizationService.parseLocalizationString(res.myLocalizableParam1);
            });
    }
```

    
    

В данном примере myLocalizableParam1 — это код добавленного параметра с типом «Строка». 

Метод parseLocalizationString преобразует объект локализованной строки, сериализованный в строку, и возвращает текст для текущей локали пользователя. 

## Работа со справочным полем

Для работы со справочными полями выполняется запрос для получения имени схемы по имеющемуся UId. Затем по этому имени выполняется запрос на получение содержимого этой схемы (справочника). 
      
      1. type LookupData = {
        2.   Id: string;
        3.   Name: string;
```csharp
};

// Значение rowCount для загрузки всех доступных записей через EntitySchemaQueryService
private readonly DROPDOWN_LOAD_ALL_ITEMS: number = -1;

…

//Поле для хранения загруженных из справочника данных
private lookupData: LookupData[] = [];

…

ngOnInit(): void {
    this.componentsDataService
    .getComponentsData()
    .pipe(
        switchMap((componentsData: any) => 
            this.getSchemaNameByUId(componentsData.lookup)
            ),
        switchMap((schemaName: string) => 
            this.loadDataFromLookup(
                schemaName,
                this.lookupData,
                this.DROPDOWN_LOAD_ALL_ITEMS
                )
            ),
        map((data: any[]) => [...this.lookupData, ...data])
        )
    .subscribe((data: LookupData[]) => {
            this.lookupData = data;
            });
    }
```

    
    

В данном примере lookup — это код добавленного параметра с типом «Справочник». Значение поля DROPDOWN_LOAD_ALL_ITEMS содержит значение -1 и передается в сервис EntitySchemaQueryService как число записей, которое необходимо загрузить (rowCount). В данном случае значение -1 указывает на то, что будут загружены все записи из справочника. 

Для работы со справочными полями необходимо: 

  1. Выполнить запрос на получение имени схемы по UId:


      
```javascript
this.getSchemaNameByUId(componentsData.lookup)
```

    
    

Реализация метода getSchemaNameByUId в компоненте: 
      
      1. import { HttpClient } from "@angular/common/http";
        2.  
        3. …
        4.  
```csharp
constructor(
    //Предыдущие инъекции
    private httpClient: HttpClient
    ) {}  

private getSchemaNameByUId(schemaNameUId: string): Observable {
    const url = this.getLoadDataUrl(schemaNameUId);
    
    return this.httpClient
    .get(url)
    .pipe(map((response: any) => response.entityInfo.entityName));
    }

private getLoadDataUrl(schemaUId: string): string {
    const isSspUser =
    window.BPMSoft.CurrentUser.userType === window.BPMSoft.UserType.SSP;
    return isSspUser
    ? `${window.BPMSoft.workspaceBaseUrl}/api/angularModuleController/ssp/json/SyncReply/GetColumnDataByUId?sysSchemaUId=${schemaUId}`
    : `${window.BPMSoft.workspaceBaseUrl}/api/angularModuleController/json/SyncReply/GetColumnDataByUId?sysSchemaUId=${schemaUId}`;
    }
```

    
    

В данном примере выполняется запрос к конечной точке системы, чтобы получить данные о справочнике по его UId. В частности, извлекается имя справочника. 

  2. Выполнить запрос на получение содержимого этой схемы:


      
```javascript
this.loadDataFromLookup(schemaName, this.lookupData, this.DROPDOWN_LOAD_ALL_ITEMS)
```

    
    

Параметры метода loadDataFromLookup: 

  * Первый параметр: имя схемы справочника;
  * Второй параметр: коллекция типа LookupData, хранящая элементы справочника, загруженные в модуль;
  * Третий параметр: количество записей для загрузки (в данном случае загружаются все записи).


Реализация метода loadDataFromLookup в компоненте: 
      
      1. //Добавить импорт EntitySchemaQueryService и ColumnConfig
        2. import { EntitySchemaQueryService, ColumnConfig } from "src/services/entity-schema-query-service";
        3.  
        4. …
        5.  
```javascript
constructor(
    //Предыдущие инъекции
    private esq: EntitySchemaQueryService //Добавить инъекцию EntitySchemaQueryService
    ) {}

private loadDataFromLookup(
    lookupSchemaName: string | null,
    currentData: LookupData[] = [],
    rowCount: number = -1
    ): Observable {
    if (!lookupSchemaName) return of([]);
    
    this.esq.entitySchemaName = lookupSchemaName;
    this.esq.rowCount = rowCount;
    
    const columns: ColumnConfig[] = [{ name: "Id" }, { name: "Name" }];
    
    const filters: TypedFilters[] = [];
    
    if (currentData.length) {
        filters.push({
                filterType: 1,
                item: {
                    comparisonType: ComparisonType.Not_equal,
                    columnPath: "Id",
                    value: currentData.map((data) => data.Id),
                    },
                });
        }
    
    return this.esq
    .getItems(columns, filters)
    .pipe(map((response) => response.result));
    }
```

    
    

В данном примере EntitySchemaQueryService представляет собой сервис, который предоставляет методы для выполнения CRUD операций. Он используется для извлечения данных, содержащихся в загружаемом справочнике. 

  3. Объединить полученные данные с уже загруженными записями:


      
```javascript
map((data: any[]) => [...this.lookupData, ...data])
```

    
    

Пример реализации получения значений из добавляемых параметров Angular модуля приведен в ресурсах статьи. Пример не является полноценно реализованной функциональностью, используйте его для анализа реализации получения значений. 

## Ресурсы

[Модуль с реализацией примера](https://educloud.omnichannel.ru/s/etdSUVxmlmZsSFL/download)  


## Связанные темы

- [Создание модуля Angular](./sozdanie-modulya-angular.md) — структура схемы и параметры.
- [Добавление пользовательского модуля Angular](./dobavlenie-polzovatelskogo-modulya-angular.md) — размещение модуля на странице.
