---
title: "Создание Angular компонента"
description: "Создание Angular-компонента для продвинутого дизайнера интерфейсов: алгоритм, BaseEntityObjectService, получение и установка значений колонок."
keywords: [Angular компонент, продвинутый дизайнер, BaseEntityObjectService, getAttributeValue, setAttributeValue]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Компоненты продвинутого дизайнера"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/komponenty-prodvinutogo-dizaynera-interfeysov/sozdanie-angular-komponenta/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Компоненты продвинутого дизайнера интерфейсов***

[↑ К оглавлению](../../INDEX.md)

# Создание Angular компонента

> **Назначение:** создание визуальных Angular-компонентов для продвинутого дизайнера интерфейсов с привязкой к данным сущности через BaseEntityObjectService (чтение и запись колонок, отслеживание изменений).

В BPMSoft схема «Angular компонент» позволяет создавать визуальные элементы для использования в [продвинутом дизайнере интерфейсов](../komponenty-prodvinutogo-dizaynera-interfeysov.md). Доступны как преднастроенные компоненты, так и возможность [разработки собственных](./sozdanie-angular-komponenta.md), которые можно [связать с данными](./sozdanie-angular-komponenta.md) редактируемого объекта. 

## Алгоритм создания Angular компонента

Новые Angular компоненты, как и все клиентские схемы системы, создаются в разделе «Управление конфигурацией». Для создания нового компонента выполните следующие действия: 

  1. Перейдите в дизайнер системы ![Дизайнер системы](../../media/upload/clzdw8vgejg39c4cdqzdydjc0ijv604r.svg) по кнопке «Открыть дизайнер системы».
  2. Откройте раздел «Управление конфигурацией» в блоке «Конфигурирование разработчиком».
  3. Выберите нужный пакет для реализации функциональности. Работа с пакетами описана в статье [Начало разработки](../razrabotka-prilozheniya/nachalo-razrabotki.md).
  4. Создайте новый компонент Angular. Для этого нажмите на кнопку «Добавить» → «Angular компонент».


Рисунок 1 — Создание Angular компонента 

![Рисунок 1 — Создание Angular компонента](../../media/upload/ggy2u9oxrpf6iquriwrle9sxpvxrejdb.png)  
  5. В появившемся окне заполните все необходимые поля для настройки нового Angular компонента. Ниже приведено описание значений полей.


Таблица 1 — Свойство Angular компонента 

Свойство | Описание  
---|---  
Код  |  Код для определения схемы   
Заголовок  |  Используется при отображении модуля в мастере раздела   
Пакет  |  Название пакета, в который добавляется компонент   
Описание  |  Подробное описание компонента   
Тип модуля Angular  |  Для выбора доступны: 

  * Элементы действия — модули, требующие действия от пользователя, например, кнопка;
  * Поля ввода — стандартные поля ввода, например, справочник или число;
  * Визуальные элементы — преднастроенные модули Angular, например, слайдер или ссылка;
  * Другие — тип по умолчанию, который присваивается компоненту при создании

  
  
Рисунок 2 — Пример заполнения полей компонента 

![Рисунок 2 — Пример заполнения полей компонента](../../media/upload/xdood4ky227w0ok1qhxr2wso69bboxyr.png)  
  6. Реализуйте функциональность компонента. См. раздел «Пример создания Angular компонента» ниже.
  7. Выполните действие «Скомпилировать приложение рендеринга», чтобы собрать компонент.
  8. Используйте созданный компонент в продвинутом дизайнере интерфейсов.


## Статус Angular компонента

В разделе «Конфигурация» можно просмотреть статус Angular-компонента 

Таблица 2 — Статусы Angular компонентов 

Статус  |  Описание  |  Иконка   
---|---|---  
Не опубликован  |  Статус устанавливается после нажатия кнопки «Сохранить»  |  ![Статус Не опубликован](../../media/upload/ak9big79dif1fe74k6sp5dwudq3bw20x.png)  
Опубликован  |  Статус устанавливается после нажатия кнопки «Опубликовать»  |  ![Статус Опубликован](../../media/upload/2e34qgdfhu9laqgrgh14h93muz6h4ql6.png)  
Добавлен в рендеринг  |  Статус устанавливается после нажатия действия «Скомпилировать приложение рендеринга»  |  ![Статус Добавлен в рендеринг](../../media/upload/3adf73728rnaf771s34rmlrigrkvpofk.png)  
  
## Работа с колонками

Для работы со значениями колонок объекта в исходном коде Angular-компонента используется сервис **BaseEntityObjectService**. Этот сервис служит оберткой для хранения, получения, изменения и валидации данных конкретного экземпляра сущности. 

Основные функции сервиса: 

  * Получение текущих значений колонок сущности;
  * Установка новых значений колонок с валидацией;
  * Отслеживание изменений полей (например, флаг IsChanged);
  * Интеграция с системами событий и хранилищем данных.


Ключевые методы сервиса: 

  1. getAttributeValue — [получение значения параметра](./sozdanie-angular-komponenta.md).
  2. setAttributeValue — [установка значения параметра](./sozdanie-angular-komponenta.md).
  3. isChanged — [проверка наличия изменений](./sozdanie-angular-komponenta.md).


### Получение значения

**Метод getAttributeValue(fieldName: string): BaseEntityObjectColumn | undefined**

Метод предназначен для чтения значения конкретной колонки текущего экземпляра сущности из внутреннего хранилища данных (entitiesStorageArray). 

Он позволяет получить не только само значение, но и метаданные колонки, такие как тип поля (FieldType) и признак изменения (IsChanged). 

Параметр **fieldName (string)** — имя или идентификатор колонки, значение которой требуется получить. 

Если колонка с указанным именем или ID присутствует в entitiesStorageArray, метод возвращает объект типа **BaseEntityObjectColumn** , представляющий эту колонку. Если такой колонки нет, возвращается значение **undefined**. 

#### Пример получения значения

##### Шаг 1. Импорт необходимых зависимостей

Для корректной работы с сервисом необходимо подключить Angular-модули и интерфейсы жизненного цикла. 

Добавление зависимостей 
      
      1. import { Component, OnInit } from "@angular/core";
        2. import { BaseComponent } from "apps/render-app/src/components/base/base.component";
    
    

Если используется двусторонняя привязка через [(ngModel)], дополнительно требуется: 
      
      1. import { FormsModule } from "@angular/forms";
    
    

##### Шаг 2. Описание компонента

  1. Наследуйте компонент от BaseComponent, чтобы обеспечить доступ к экземпляру baseEntityObjectService.


      
      1. @Component({
        2.   selector: "UsrAngularComponent_GetValue",
        3.   standalone: true,
        4.   imports: [FormsModule],
        5.   templateUrl: "./UsrAngularComponent_GetValue.component.html",
```javascript
})
export class UsrAngularComponent_GetValue
extends BaseComponent
implements OnInit {
```

    
    

  2. Определите имена колонок и локальные свойства для хранения значений:


      
      1. // Имя колонки сущности
```javascript
public entityColumn: string = "Notes";

// Локальная переменная для хранения значения
public value: string = "";
```

    
    

  3. В методе ngOnInit() вызовите initBaseEntityService(). Этот метод подготавливает BaseEntityObjectService и связывает компонент с текущим экземпляром сущности.


      
```javascript
public ngOnInit(): void {
    this.initBaseEntityService();
    this.loadAttributeValue();
    }
```

    
    

##### Шаг 3. Реализация метода получения значения

Реализуем метод для получения значения колонки: 
      
```csharp
private loadAttributeValue(): void {
    const attribute =
    this.baseEntityObjectService.getAttributeValue(this.entityColumn);
    
    this.value = attribute?.Value || "";
    }
```

    
    

Здесь: 

  1. Метод getAttributeValue() принимает имя колонки ("Notes").
  2. Если колонка найдена в хранилище, возвращается объект типа BaseEntityObjectColumn.
  3. Значение колонки извлекается из свойства Value.
  4. Если колонка отсутствует, используется пустая строка, что предотвращает ошибки выполнения.


Таким образом, компонент получает **актуальное состояние данных сущности** на момент загрузки страницы. 

#### Типы колонок

Каждая колонка объекта в BPMSoft имеет строго определенный тип данных, который задается свойством **FieldType**. Тип колонки определяет формат хранимого значения, правила его валидации, особенности отображения в пользовательском интерфейсе и способы обработки в Angular-компонентах. 

Колонка сущности представляется следующей структурой: 
      
      1. interface Attribute 
```javascript
{ 
    FieldName: string; // Имя колонки 
    FieldType: number; // Тип данных колонки 
    IsChanged: boolean; // Признак изменения значения 
    Value: any; // Текущее значение 
    }
```

    
    

В таблице ниже перечислены типы колонок, поддерживаемые в Angular компонентах. 

Таблица 3 — Типы колонок 

Формат значений  |  Код   
---|---  
Дата/Время   
Дата/Время  |  7   
Дата  |  8   
Время  |  9   
Строка   
Строка (50 символов)  |  27   
Строка (250 символов)  |  28   
Строка (500 символов)  |  29   
Строка неограниченной длины  |  30   
Число   
Дробное число (0.1)  |  31   
Дробное число (0.01)  |  32   
Дробное число (0.001)  |  33   
Дробное число (0.0001)  |  34   
Целое число  |  4   
Деньги  |  6   
Дробное число  |  5   
Другие   
Логическое  |  12   
Цвет  |  18   
Уникальный идентификатор  |  0   
Справочник  |  10   
  
Тип колонки доступен через объект атрибута, получаемый методом getAttributeValue(): 
      
```javascript
const attribute = this.baseEntityObjectService.getAttributeValue("Notes"); 
const fieldType = attribute?.FieldType;
```

    
    

### Изменение значения

**Метод setAttributeValue(fieldName: string, value: any): void**

Метод выполняет: 

  * установку нового значения колонки;
  * валидацию данных;
  * установку флага IsChanged = true;
  * публикацию события изменения через EventBusDataService.


Это обеспечивает синхронизацию данных между компонентами и системой в целом. 

Параметры метода: 

  * fieldName (string) — имя или идентификатор колонки, для которой устанавливается значение;
  * value (any) — новое значение атрибута (допускается любой тип данных).


Метод не возвращает значение. 

#### Пример установки значения

##### Шаг 1. Импорт необходимых зависимостей

Для корректной работы с сервисом необходимо подключить Angular-модули и интерфейсы жизненного цикла. 
      
      1. import { Component, OnInit } from "@angular/core";
        2. import { BaseComponent } from "apps/render-app/src/components/base/base.component";
    
    

BaseComponent реализует инициализацию BaseEntityObjectService. 

Если используется двусторонняя привязка через [(ngModel)], дополнительно требуется: 
      
      1. import { FormsModule } from "@angular/forms";
    
    

##### Шаг 2. Описание компонента

  1. Наследуйте компонент от BaseComponent, чтобы обеспечить доступ к экземпляру baseEntityObjectService.


      
      1. @Component({
        2.   selector: "UsrAngularComponent_SetValue",
        3.   standalone: true,
        4.   imports: [FormsModule],
        5.   templateUrl: "./UsrAngularComponent_SetValue.component.html",
```javascript
})
export class UsrAngularComponent_SetValue
extends BaseComponent
implements OnInit {
```

    
    

  2. Определите имена колонок и локальные свойства для хранения значений:


      
      1. // Имя колонки сущности
```javascript
public entityColumn: string = "Notes";

// Локальная переменная для хранения значения
public value: string = "";
```

    
    

  3. В методе ngOnInit() вызовите initBaseEntityService(). Этот метод подготавливает BaseEntityObjectService и связывает компонент с текущим экземпляром сущности.


      
```javascript
public ngOnInit(): void {
    this.initBaseEntityService();
    this.loadAttributeValue();
    }
```

    
    

##### Шаг 3. Реализация формы ввода

В HTML-шаблоне компонента используем директиву [(ngModel)] для двусторонней привязки данных: 
      
      1. <div>
        2.   <label>Заметки</label>
        3.   <input
        4.     type="text"
```javascript
[(ngModel)]="value"
(ngModelChange)="modelChanged()"
/>
</div>
```

    
    

Здесь: 

  * [(ngModel)]="value" — автоматически обновляет локальную переменную value;
  * (ngModelChange) — при каждом изменении вызывает метод сохранения.


##### Шаг 4. Реализация метода установки значения

Реализуем метод для изменения значения колонки: 
      
```javascript
public modelChanged(): void {
    this.baseEntityObjectService.setAttributeValue(
        this.entityColumn,
        this.value
        );
    }
```

    
    

При вызове метода setAttributeValue() происходит следующая последовательность действий: 

  1. По имени колонки определяется соответствующий атрибут в entitiesStorageArray.
  2. Новое значение сохраняется в свойство Value.
  3. Выполняется проверка данных через EntityValidationService.
  4. Свойство IsChanged устанавливается в true.
  5. Через EventBusDataService публикуется событие изменения.
  6. Все подписанные компоненты автоматически получают обновление.


#### Отслеживание изменений

Каждая колонка сущности содержит логическое свойство IsChanged, которое указывает было ли изменено значение атрибута после загрузки данных. 
      
      1. interface Attribute 
```javascript
{
    FieldName: string;
    FieldType: number;
    IsChanged: boolean;
    Value: any;
    }
```

    
    

  * IsChanged = false — значение колонки соответствует исходному состоянию;
  * IsChanged = true — значение колонки было изменено.


Признак изменения устанавливается автоматически при вызове метода **setAttributeValue()**. 

Для определения факта изменения данных в текущем экземпляре сущности используется метод **isChanged()**. 

Данный метод проверяет все колонки текущей сущности и возвращает: 

  * true, если хотя бы один атрибут имеет IsChanged = true;
  * false, если изменений не обнаружено.


Пример использования: 
      
```javascript
const hasChanges = this.baseEntityObjectService.isChanged();
```

    
    

## Пример создания Angular компонента

Рассмотрим создание Angular компонента «Номер» (код: UsrAngularComponent_Number), предназначенного для чтения и изменения значения колонки сущности с использованием сервиса BaseEntityObjectService. 

  1. Создайте в пользовательском пакете Angular компонент согласно [Алгоритм создания Angular компонента](./sozdanie-angular-komponenta.md).
  2. Выполните импорт зависимостей:


TS код 
      
      1. import { Component, OnInit } from "@angular/core";
        2. import { FormsModule } from "@angular/forms";
        3. import { BaseComponent } from "apps/render-app/src/components/base/base.component";
    
    

  3. В декораторе компонента выполните подключение **FormsModule** в параметре imports:


TS код 
      
      1. @Component({
        2.   selector: "UsrAngularComponent_Number",
        3.   standalone: true,
        4.   imports: [FormsModule],
        5.   templateUrl: "./UsrAngularComponent_Number.component.html",
        6.   styleUrls: ["./UsrAngularComponent_Number.component.scss"],
```javascript
})
```

    
    

  4. Добавьте свойства компонента:


TS код 
      
      1. // Код колонки объекта (колонка «Номер»)
```javascript
public entityColumn: string = "Number"; 
// Локальное значение для привязки к UI 
public value: string = "";
```

    
    

  5. Реализуйте метод для загрузки начального значения колонки **entityColumn** :


TS код 
      
```csharp
private loadAttributeValue(): void {
    const attribute = this.baseEntityObjectService.getAttributeValue(
        this.entityColumn
        );
    this.value = attribute?.Value || "";
    }
```

    
    

Переменная value внутри компонента будет обновлять значение автоматически при редактировании поля. 

  6. Добавьте в метод ngOnInit вызов метода из шага 5.


TS код 
      
```javascript
public ngOnInit(): void {
    this.initBaseEntityService();
    this.loadAttributeValue();
    }
```

    
    

Метод loadAttributeValue запускается при загрузке компонента и загружает данные для отображения в поле. 

  7. Реализуйте метод для сохранения изменений:


TS код 
      
```javascript
public modelChanged(): void {
    this.baseEntityObjectService.setAttributeValue(
        this.entityColumn,
        this.value
        );
    }
```

    
    

  8. На вкладке «HTML» реализуйте шаблон отображения компоненты:


HTML 
      
      1. <div>
        2.   Код колонки: {{ entityColumn }}
        3.   <input
        4.     class="input-custom"
```javascript
[(ngModel)]="value"
(ngModelChange)="modelChanged()"
/>
</div>
```

    
    

  9. На вкладке «SCSS» добавьте стили:


SCSS 
      
      1. .input-custom { 
        2. 	border: none; 
        3. 	outline: none; 
        4. 	border-bottom: 1px solid #bababa; 
```javascript
}
```

    
    

Стили улучшают визуальное восприятие компонента. 

  10. Выполните действие «Скомпилировать приложение рендеринга».


Рисунок 3 — Действие «Скомпилировать приложение рендеринга» 

![Рисунок 3 — Действие «Скомпилировать приложение рендеринга»](../../media/upload/zwahqgu9quhppj27twlbsdd2flv1tzly.png)  
После успешной компиляции компонент станет доступен для размещения через продвинутый дизайнер интерфейсов на странице записи. 

Новый компонент можно разместить на странице раздела «Счета», активировав предварительно продвинутый дизайнер интерфейсов для данного раздела. 

Рисунок 4 — Компонент в продвинутом дизайнере интерфейсов 

![Рисунок 4 — Компонент в продвинутом дизайнере интерфейсов](../../media/upload/qt1pu2m2gbrt6mhhni25f2488azwoulg.png)  
## Связанные темы

- [Продвинутый дизайнер интерфейсов](../komponenty-prodvinutogo-dizaynera-interfeysov.md) — обзор и размещение компонентов.
- [Локализуемые строки в Angular компонентах](./lokalizuemye-stroki-v-angular-komponentakh.md) — TranslateService и локализация.
