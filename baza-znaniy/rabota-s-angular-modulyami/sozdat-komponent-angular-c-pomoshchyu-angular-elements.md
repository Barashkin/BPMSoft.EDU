---
title: "Создание компонента Angular с помощью Angular Elements"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-angular-modulyami/sozdat-komponent-angular-c-pomoshchyu-angular-elements/?version=1.9"
level: medium
indexed_for_agents: true
section: "Работа с Angular модулями"
---
*[База знаний](../../INDEX.md) \| **Работа с Angular модулями***


[↑ К оглавлению](../../INDEX.md)

# Создание компонента Angular с помощью Angular Elements

> **Назначение:** создание Angular-компонента в виде web-компонента (Angular Elements), сборка в один файл и подключение к BPMSoft через файловый контент и bootstrap; передача и получение параметров.

Angular Elements — функциональность в Angular, которая позволяет создавать компоненты Angular в виде автономных элементов (web-компонентов). Это значит, что вы можете использовать компоненты, разработанные с использованием Angular, подключив их как обычные HTML-элементы. 

Angular Elements — один из способов использования Angular; в BPMSoft также доступны встроенные модули Angular: [преднастроенные модули](../prednastroennye-moduli.md) и [создание собственных](../sozdat-polzovatelskiy-modul-angular/sozdanie-modulya-angular.md). 

## Предварительные настройки

Для создания нового компонента рекомендуется установить [Angular CLI](https://angular.io/cli). Angular CLI — это инструмент командной строки, который упрощает разработку и управление проектами на Angular. Содержит набор команд, которые помогают в создании, сборке, тестировании и развертывании Angular-приложений. Для установки Angular CLI выполните следующие действия: 

  1. Откройте интерпретатор командной строки (CMD);
  2. Выполните следующую команду для установки Angular CLI.


      
      1. npm install -g @angular/cli
    
    

## Создание пользовательского Angular-компонента

  1. Создайте новое приложение Angular. Для этого в командной строке перейдите в необходимый каталог и выполните команду **ng new**. В качестве первого параметра укажите название приложения, для параметра **\--style** укажите значение **scss**.


      
      1. ng new angular-element --style=scss
    
    

  2. Для ранее созданного приложения установите пакет Angular Для этого перейдите в каталог ранее созданного приложения и выполните команду.


      
      1. ng add @angular/elements
    
    

  3. Создайте новый компонент Angular. В качестве первого параметра укажите название компонента.


      
      1. ng g c new-element
    
    

## Регистрация компонента как Custom Element

Пример реализован на Angular версии 12. 

Для трансформации компонента в пользовательский HTML-элемент откройте файл **app.module.ts** в любом текстовом редакторе и выполните следующие действия: 

  1. Добавьте импорт модуля **createCustomElement**.


      
      1. import { сustomElement } from "@angular/elements";
    
    

  2. Для свойства **entryComponents** класса **NgModule** укажите название компонента.


      
      1. @NgModule({
        2. 	…,
        3. 	entryComponents: [AngularElementComponent]
```javascript
})
```

    
    

  3. Используя метод **ngDoBootstrap** зарегистрируйте компонент с HTML-тегом.


      
      1. export class AppModule implements DoBootstrap {
```javascript
constructor(private injector: Injector) {
    }
ngDoBootstrap(appRef: ApplicationRef): void {
    const el = сustomElement(AngularElementComponent, { injector: this._injector });
    customElements.define('new-element-component', el);
    }
}
```

    
    

Полный пример регистрации компонента 
      
      1. import { NgModule, DoBootstrap, Injector, ApplicationRef } from "@angular/core";
        2. import { BrowserModule } from '@angular/platform-browser';
        3. import { AppRoutingModule } from './app-routing.module';
        4. import { AppComponent } from './app.component';
        5. import { сustomElement } from "@angular/elements";
        6.  
        7. @NgModule({
        8.     declarations: [
        9.         AppComponent
```javascript
],
imports: [
    BrowserModule
    ],
entryComponents: [AngularElementComponent]
})
export class AppModule implements DoBootstrap {
    constructor(private injector: Injector) {
        }
    ngDoBootstrap(appRef: ApplicationRef): void {
        const el = сustomElement(AngularElementComponent, { injector:   this._injector });
        customElements.define('new-element-component', el);
        }
    }
```

    
    

## Выполнение сборки приложения

Сборка проекта предполагает генерацию нескольких *.js-файлов. Для удобства использования нового компонента рекомендуется поставлять весь исходный код в одном файле. Для того чтобы сформировать общий файл компонента, выполните следующие действия: 

  1. В корне приложения создайте новый файл **build.js** со следующим наполнением. Для константы **componentPath** укажите путь компиляции отдельного файла компонента.


      
```javascript
const fs = require('fs-extra');
const concat = require('concat');
const componentPath = './dist/new-element/new-element.js';

(async function build() {
        const files = [
            './dist/new-element/runtime.js',
            './dist/new-element/polyfills.js',
            './dist/new-element/main.js',
            './lodash/lodash-fix.js',
            ].filter((x) => fs.pathExistsSync(x));
        await fs.ensureFile(componentPath);
        await concat(files, componentPath);
        })();
```

    
    

В случае, если в компоненте используется библиотека **lodash** , необходимо файлы **main.js** (так же при необходимости styles.js) объединять со скриптом, устраняющим конфликты по lodash. Для этого в корне проекта создайте папку lodash. Далее в ранее созданной папке создайте **lodash-fix.js** и заполните следующим исходным кодом. 
      
```javascript
window._.noConflict(); 
```

    
    

Если библиотека lodash не используется, файл lodash-fix.js не создаётся; строку «./lodash/lodash-fix.js» из массива files необходимо удалить. 

  2. Установите пакеты **concat** и **fs-extra** как dev-dependency. Для этого выполните в командной строке следующие команды:


      
      1. npm i concat -D
        2. npm i fs-extra -D
    
    

  3. В файле **package.json** добавьте следующие команды, которые отвечают за сборку элемента. В результате выполнения команд вся бизнес логика помещается в один файл **new-element.js** , с которым мы будем работать далее.


      
      1. ...
        2. "build-ng-element": "ng build --output-hashing none && node build.js",
        3. "build-ng-element:prod": "ng build --prod --output-hashing none && node build.js",
        4. ...
    
    

  4. Выполните сборку компонента, для этого выполните в командной строке следующую команду:


      
      1. ng build --output-hashing none && node build.js
    
    

## Подключение пользовательского элемента к BPMSoft

  1. Поместите ранее созданный в результате сборки файл в пакет системы как [файловый контент](../rabota-s-paketami/faylovyy-kontent-paketov.md).
  2. Откройте файл **bootstrap.js** из пакета, в который помещен ранее созданный файл, и внесите следующие изменения.


      
      1. (function() {
```javascript
require.config({
        paths: {
            "angular-element-component": BPMSoft.getFileContentUrl("MyPackageName", "src/js/angular-element-component.js"),
            }
        });
})();
```

    
    

Для загрузки bootstrap укажите путь к данному файлу. Для этого создайте файл **descriptor.json** по пути <Название текущего пакета>\Files со следующим наполнением. 
      
```json
{
    "bootstraps": [
        "src/js/bootstrap.js"
        ]
    }
```

    
    

  3. Выполните загрузку компонента для схемы в блоке подключения зависимости модуля.


      
```javascript
define("Module", ["angular-element-component"], function () {
        ...
        });
```

    
    

  4. Создайте новый HTML элемент и добавьте его в модель DOM страницы с помощью метода **render**.


      
      1. /**
        2.  * @inheritDoc BPMSoft.BaseModule#render
        3.  * @override
        4.  */
        5. render: function(renderTo) {
```javascript
this.callParent(arguments);
const component = document.createElement("angular-element-component");
component.setAttribute("value", CustomElement);
renderTo.appendChild(component);
}
```

    
    

## Передача параметров в пользовательский компонент

Для осуществления передачи параметра в Angular компонент используются публичные свойства, помеченные декоратором **@Input**. 

Описанные в camelCase свойства без указания в декораторе явного имени будут переведены в HTML-атрибуты в kebab-case. 

Ниже представлен пример использования публичного свойства в файле **app.component.ts**. 
      
      1. @Input('id')
```javascript
public set id(id: string) {
    this._id = id;
    }
```

    
    

В таком случае передача параметра из клиентской схемы будет выглядеть следующим образом. 
      
      1. /**
        2.  * @inheritDoc BPMSoft.BaseModule#render
        3.  * @override
        4.  */
        5. render: function(renderTo) {
```javascript
this.callParent(arguments);
const component = document.createElement("angular-element-component");
component.setAttribute("id", this.id);
renderTo.appendChild(component);
}
```

    
    

## Получение параметров из пользовательского компонента

Получение параметров от пользовательского компонента реализовано через механизм событий. Для этого необходимо публичное поле (тип EventEmiter<T>) пометить декоратором @Output. При инициализации события необходимо у поля вызвать метод emit(T) и передать необходимые данные. Ниже представлен пример реализации события в файле **app.component.ts**. 
      
      1. /**
        2.  * Публичное свойство для передачи параметра.
        3.  */
        4. @Output() buttonClicked = new EventEmitter<any>();
        5.  
        6. /**
        7.  * Обработчик события нажатия на кнопку.
        8.  * @param data – Значение для передачи.
        9.  */
```javascript
public onButtonClick(data: any) {
    this. buttonClicked.emit(data);
    }
```

    
    

Пример добавления кнопки в файл angular-element.component.html. 
      
      1. <button (click)="onButtonClick()">Пользовательская кнопка</button>
    
    

В таком случае прием параметра в клиентской схеме будет выглядеть следующим образом. 
      
      1. /**
        2.  * @override
        3.  */
        4. initDomEvents: function() {
```javascript
this.callParent(arguments);
const element = this.component;
if (element) {
    element.on("itemClick", this.onItemClickHandler, this);
    }
}
```

    
    

## Связанные темы

- [Файловый контент пакетов](../rabota-s-paketami/faylovyy-kontent-paketov.md) — размещение собранного файла компонента в пакете.

## Полезные ссылки

[Angular CLI](https://angular.io/cli)
