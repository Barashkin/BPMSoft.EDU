---
title: "Локализуемые строки в Angular компонентах"
description: "Добавление и использование локализуемых строк в Angular-компонентах продвинутого дизайнера через TranslateService и TranslatePipe."
keywords: [локализация, TranslateService, TranslatePipe, Angular компонент]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Компоненты продвинутого дизайнера"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/komponenty-prodvinutogo-dizaynera-interfeysov/lokalizuemye-stroki-v-angular-komponentakh/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Компоненты продвинутого дизайнера интерфейсов***

[↑ К оглавлению](../../INDEX.md)

# Локализуемые строки в Angular компонентах

> **Назначение:** добавление локализуемых строк в схему Angular-компонента и получение перевода в коде через TranslateService.instant или TranslatePipe.

[Angular компоненты](./sozdanie-angular-komponenta.md) поддерживают функциональность локализуемых строк, которые хранятся централизованно и содержат значения для различных языков. 

## Добавление локализуемой строки

  1. В пользовательском пакете откройте Angular компонент, куда нужно добавить локализуемую строку.
  2. В левой панели нажмите на кнопку ![Добавление локализуемой строки](../../media/upload/w1lv0y78efxkrqsstiz1mzg389i1o3h9.svg) рядом с полем «Локализуемые строки».


Рисунок 1 — Добавление локализуемых строк 

![Рисунок 1 — Добавление локализуемых строк](../../media/upload/zlpm22lgsw6d9ng3c88o6sq1w2qa2k22.png)  
  3. В поле «Код» укажите уникальный идентификатор для доступа к строке.
  4. В поле «Значение» введите текст на русском языке. При необходимости раскройте список языковых локализаций и заполните их значениями.


Рисунок 2 — Настройки локализуемой строки 

![Рисунок 2 — Настройки локализуемой строки](../../media/upload/3x2r3lh7twkxs8dt2s7jwccsx0ztocww.png)  
  5. Нажмите кнопку «Добавить» и выполните действие «Скомпилировать приложение рендеринга».


## Использование локализуемой строки в коде

Для использования добавленной локализуемой строки в коде: 

  1. Импортируйте сервис перевода **TranslateService** из пакета **@ngx-translate/core** :


      
      1. import { TranslateService } from "@ngx-translate/core";
    
    

  2. Импортируйте **inject** из пакета **@angular/core** :


      
      1. import { Component, OnInit, inject } from "@angular/core";
    
    

  3. Выполните внедрение сервиса **TranslateService** :


      
```csharp
private translation: TranslateService = inject(TranslateService);
```

    
    

  4. Для получения перевода вызовите метод **instant** :


      
```javascript
this.translation.instant("UsrUserProfileComponent.WelcomeMessage")  
```

    
    

После добавления локализуемой строки ее полное имя сохраняется в формате: **Код_компоненты.Код_локализуемой_строки**. 

Полный TS код компонента представлен ниже: 

TS 
      
      1. import { Component, OnInit, inject } from "@angular/core";
        2. import { BaseComponent } from "apps/render-app/src/components/base/base.component";
        3. import { TranslateService } from "@ngx-translate/core";
        4. @Component({
        5.   selector: "UsrUserProfileComponent",
        6.   standalone: true,
        7.   imports: [],
        8.   templateUrl: "./UsrUserProfileComponent.component.html",
        9.   styleUrls: ["./UsrUserProfileComponent.component.scss"],
```csharp
})
export class UsrUserProfileComponent extends BaseComponent implements OnInit {
    // Внедрение TranslateService с помощью inject
    private translation: TranslateService = inject(TranslateService);
    
    // Переменная для хранения приветственного сообщения
    public welcomeMessage: string = "";
    
    public ngOnInit(): void {
        // Вызов родительского метода добавляется по умолчанию при создании компонента
        this.initBaseEntityService();
        // Получение перевода строки по ключу и сохранение в переменную
        this.welcomeMessage = this.translation.instant("UsrUserProfileComponent.WelcomeMessage");
        }
    }
```

    
    

Переменная **welcomeMessage** хранит переведенное сообщение, которое можно далее выводить в шаблоне. 

  5. На вкладке «HTML» добавьте шаблон для вывода переведенного значения:


HTML 
      
      1. <span class="title"> {{ welcomeMessage }} </span>
    
    

  6. На вкладке «SCSS» добавьте стили:


HTML 
      
      1. .title {
        2.   font-size: 16px;
        3.   color: #287979;
```javascript
}
```

    
    

  7. Выполните действие «Скомпилировать приложение рендеринга», чтобы компонент стал доступен в продвинутом дизайнере интерфейсов.


Значения локализуемых строк также можно получить через TranslatePipe. Например: 

TS 
      
      1. import { Component, OnInit, inject } from "@angular/core";
        2. import { BaseComponent } from "apps/render-app/src/components/base/base.component";
        3. import { TranslatePipe } from "@ngx-translate/core";
        4.  
        5. @Component({
        6.   selector: "UsrUserProfileComponent",
        7.   standalone: true,
        8.   imports: [TranslatePipe],
        9.   templateUrl: "./UsrUserProfileComponent.component.html",
        10.   styleUrls: ["./UsrUserProfileComponent.component.scss"],
```javascript
})
export class UsrUserProfileComponent extends BaseComponent implements OnInit {
    public TRANSLATE_KEY: string = "UsrUserProfileComponent.WelcomeMessage";
    public ngOnInit(): void {
        this.initBaseEntityService();
        }
    }
```

    
    

HTML 
      
      1. <div>{{ TRANSLATE_KEY | translate }}</div>
    
    

## Связанные темы

- [Продвинутый дизайнер интерфейсов](../komponenty-prodvinutogo-dizaynera-interfeysov.md) — обзор.
- [Создание Angular компонента](./sozdanie-angular-komponenta.md) — алгоритм создания компонента.
