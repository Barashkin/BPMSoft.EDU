---
title: "Повышение версии Angular в пользовательских модулях"
description: "Миграция модулей Angular при переходе на BPMSoft 1.7+ и перевод на standalone-компоненты."
keywords: [Angular, миграция, standalone, PackageJson]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Работа с Angular модулями"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-angular-modulyami/povyshenie-versii-angular-v-polzovatelskikh-modulyakh/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Работа с Angular модулями***


[↑ К оглавлению](../../INDEX.md)

# Повышение версии Angular в пользовательских модулях

> **Назначение:** миграция пользовательских модулей Angular при переходе на BPMSoft 1.7+ (Angular 18.2.0): обновление PackageJson, изменение AppModule, перевод на standalone-компоненты и Control Flow в шаблонах.

Начиная с BPMSoft версии 1.7 используется Angular 18.2.0. При обновлении с более ранней версии до 1.7 необходимо выполнить [миграцию модулей](../sozdat-polzovatelskiy-modul-angular/povyshenie-versii-angular-v-polzovatelskikh-modulyakh.md). 

Для работы с новой версией Angular необходимо обновить Node.js до версии 22.11.0 и NPM до версии 10.9.0. 

## Миграция модулей

Основные шаги для миграции модулей: 

  1. Для повышения версии Angular замените «PackageJson» модуля на актуальную версию. Актуальную версию можно получить в системной настройке «PackageJson для Angular модуля» или сгенерировать через действие «Сгенерировать package.json для Angular модулей» в Конфигурации.
  2. Если в пользовательском модуле используются сторонние библиотеки, убедитесь в их совместимости с Angular версии 18.2.0 и выше. При необходимости обновите версии сторонних пакетов на вкладке «PackageJson».
  3. Изменения в «AppModule»: 
     * Исключите строку **entryComponents** из декоратора **@NgModule**.
     * В массиве **imports** оставьте только используемые в модуле сущности. Например, удалите **FormsModule** , если функциональность Angular форм не применяется. **BrowserModule** рекомендуется оставлять, если не планируется переход на standalone-компоненты. См. раздел «Перевод модулей на standalone-подход» ниже.
     * Если модуль использовал **HttpClientModule** , удалите его. Все модули теперь по умолчанию имеют доступ к HttpClient.
     * Убедитесь в совместимости сторонних пакетов с Angular 18.2.0 и правильности подключения на уровне модуля.


## Перевод модулей на standalone-подход

Для перевода клиентского модуля на standalone необходимо предварительно выполнить все пункты главы [Миграция модулей](../sozdat-polzovatelskiy-modul-angular/povyshenie-versii-angular-v-polzovatelskikh-modulyakh.md). 

Для перевода модуля в формат standalone необходимо выполнить следующие шаги: 

  1. Вкладка «AppModule»: 
     * В декораторе **@NgModule** в поле **imports** оставить только импорт вашей компоненты (перенести ее объявление из массива declarations). Все остальные импорты необходимо перенести в поле **imports** декоратора **@Component** (см. п. 2.d).
     * Очистить массив **declarations** , так как при использовании standalone компонент уже задекларирован и может применяться без привязки к модулю. Вместо этого добавить компонент в поле **imports**.
  2. Вкладка «TS»: 
     * В декораторе **@Component** добавить флаг standalone: true.
     * Если ранее использовался компонент ошибки **(ErrorComponent)** из src/ui-components/, заменить путь на @bpmsoft/ui-components. Можно использовать как модуль **uiComponentModule** , так и сам компонент **ErrorComponent**.
     * При работе с **Observable** , если ранее не указывалась типизация, могут возникать ошибки. Например, если использовался **Subject** для очистки подписок, его следует явно типизировать как Subject<void>.
     * Все ранее подключенные сторонние модули перенести в поле **imports** декоратора **@Component**. Например, если ранее использовался **BrowserModule** , его импорт теперь будет выглядеть так:


Импорт модуля BrowserModule на вкладке «TS» 
      
      1. import { Component } from "@angular/core";
        2. import { BrowserModule } from "@angular/platform-browser";
        3.  
        4. @Component({
        5.   selector: "CustomAngularModule",
        6.   templateUrl: "./CustomAngularModule.component.html",
        7.   styleUrls: ["./CustomAngularModule.component.scss"],
        8.   imports: [BrowserModule],
        9.   standalone: true,
```javascript
})
```

    
    

  


  3. Вкладка «HTML»:


С версии Angular 17 в шаблонах доступен новый [Control Flow](https://angular.dev/guide/templates/control-flow). Данный пункт не является обязательным для работы со standalone, однако рекомендуется обновить код для обеспечения консистентности.

Пример использования Control Flow: 

Код контроллера модуля Angular 
      
      1. import { Component } from "@angular/core";
        2. @Component({
        3.   selector: "TestAngularModule",
        4.   templateUrl: "./ TestAngularModule.component.html",
        5.   styleUrls: ["./TestAngularModule.component.scss"],
        6.   imports: [],
        7.   standalone: true,
```javascript
})
export class TestAngularModule {
    public counter: number = 0;
    public data: number[] = [1, 2, 3, 4, 5];
    
    public increment(): void {
        this.counter++;
        }
    
    public decrement(): void {
        this.counter--;
        }
    }
```

    
    

Код шаблона модуля Angular 
      
      1. <button (click)="increment()">+1</button>
        2. <button (click)="decrement()">-1</button>
        3. <div>{{counter}}</div>
        4. <div>
        5. 	@if(counter > 1) {
```javascript
{{ Значение параметра counter больше 1 }}
} @else {
{{ Значение параметра counter меньше 1 }}
}
</div>

<ul>
@for(item of data; track $index) {
    <li>
    {{ item }}
    </li>
    }
</ul>
```

    
    

## Связанные темы

- [Создание модуля Angular](../sozdat-polzovatelskiy-modul-angular/sozdanie-modulya-angular.md) — структура схемы модуля.
