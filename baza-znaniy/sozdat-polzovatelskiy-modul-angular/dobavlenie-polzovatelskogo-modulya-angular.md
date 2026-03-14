---
title: "Добавление пользовательского модуля Angular"
description: "Пошаговое добавление пользовательского модуля Angular на страницу (на примере компонента QR-кода) и публикация схемы."
keywords: [модуль Angular, QR-код, PackageJson, AppModule]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Создание пользовательского модуля Angular"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/sozdat-polzovatelskiy-modul-angular/dobavlenie-polzovatelskogo-modulya-angular/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Создать пользовательский модуль Angular***

[↑ К оглавлению](../../INDEX.md)

# Добавление пользовательского модуля Angular

> **Назначение:** пошаговая реализация примера пользовательского модуля Angular (компонент генерации QR-кода) и размещение экземпляра модуля на странице раздела.

С помощью модулей Angular можно создавать пользовательские элементы для страниц разделов и деталей, а также использовать готовые решения в виде библиотек. 

Рассмотрим создание нового пользовательского модуля Angular на примере компонента генерации QR-кода, который будет отображаться на странице раздела «Контрагенты». Для генерации использована библиотека angularx-qrcode. 

## Подготовительные действия

Создайте новый клиентский модуль. Для этого выполните инструкции из статьи [Создание модуля Angular](./sozdanie-modulya-angular.md) и оставьте схему открытой для добавления функциональности. 

## Реализация примера

  1. Добавьте библиотеку «angularx-qrcode» в список пакетов, для этого в блоке «PackageJson» для свойства «dependencies» добавьте загружаемую библиотеку и версию. 


      
```json
{
    "name": "angular",
    "version": "0.0.0",
    "scripts": {
        …
        },
    "dependencies": {
        …,
        "angularx-qrcode": "~12.0.0"
        },
    }
```

    
    

  2. В блоке «AppModule» добавьте библиотеку в список импортируемых библиотек. Далее объявите библиотеку при определении экземпляра класса «NgModule» в свойстве «imports». 


      
      1. import { NgModule } from "@angular/core";
        2. …
        3. import { QRCodeModule } from "angularx-qrcode";
        4.  
        5. @NgModule({
        6.   imports: […, QRCodeModule],
```javascript
})
export class ComponentModule {}
```

    
    

  3. Опишите конфигурацию визуального отображения компонента, для этого в блоке «HTML» добавьте следующий код. 


      
      1. <qrcode [qrdata]="'myAngularxQrCode'" [colorDark]="'#F9763D'"></qrcode>
    
    

  4. Опишите логику получения или преобразования значения QR-кода, для этого в блоке «TS» добавьте следующий код.


      
      1. import { Component } from "@angular/core";
        2. /* Импорт библиотеки. */
        3. import { QRCodeModule } from 'angularx-qrcode';
        4.  
        5. @Component({
        6. 	selector: "UsrCustomModuleAngular",
        7. 	templateUrl: "./UsrCustomModuleAngular.component.html",
        8. 	styleUrls: ["./UsrCustomModuleAngular.component.scss"],
```javascript
})

export class UsrCustomModuleAngular {
    /* Переменная для хранения значения QR-кода. */
    myAngularxQrCode: string = '';
    
    /* Конструктор класса. */
    constructor () {
        /* Пользовательская логика получения QR-кода */
        this.myAngularxQrCode = 'Пользовательский QR-code';
        }
    }
```

    
    

  5. Сохраните и опубликуйте схему.


В случае, если схема не будет опубликована, нельзя будет создать экземпляр модуля для размещения его на странице раздела. 

После выполнения пунктов инструкции очистите кэш браузера и перезагрузите страницу. 

## Результат примера

После выполнения пунктов разработки новый экземпляр модуля Angular добавляется на страницу редактирования записи раздела: открывается схема страницы (или мастер раздела), в блоке конфигурации страницы добавляется элемент с выбранным модулем, схема сохраняется и публикуется. См. [Создание модуля Angular](./sozdanie-modulya-angular.md). Ниже представлен пример отображения ранее созданного модуля на странице записи раздела «Контрагенты». 

Рисунок 1 — Пример отображения QR-кода 

![Рисунок 1 – Пример отображения QR-кода.png](../../media/upload/ly53r2niweyy24s96sb2xgravjb15ggg.png)  


## Ресурсы

[Пакет с реализацией примера](https://educloud.omnichannel.ru/s/RYsweQ1to9UXXjm/download)

## Связанные темы

- [Создание модуля Angular](./sozdanie-modulya-angular.md) — создание и структура схемы модуля.
