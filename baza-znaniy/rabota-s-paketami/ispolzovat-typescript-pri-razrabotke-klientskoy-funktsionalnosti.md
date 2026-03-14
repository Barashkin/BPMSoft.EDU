---
title: "Использовать TypeScript при разработке клиентской функциональности"
description: "Интеграция TypeScript в клиентскую разработку: компиляция tsc в AMD-модули, bootstrap.js, require.config, пример валидации поля."
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Работа с пакетами"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/rabota-s-paketami/ispolzovat-typescript-pri-razrabotke-klientskoy-funktsionalnosti/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Работа с пакетами***

[↑ К оглавлению](../../INDEX.md)

# Использовать TypeScript при разработке клиентской функциональности

> **Назначение:** поддержка интеграции TypeScript (и других transpiled-to-JS языков) через файловый контент пакета: исходники компилируются в AMD-модули и подключаются через bootstrap.js и require.config; компиляция выполняется вне BPMSoft.

BPMSoft поддерживает интеграцию TypeScript (и других transpiled-to-JS языков) в клиентскую разработку через механизм [файлового контента пакета](./faylovyy-kontent-paketov.md). TypeScript-исходники компилируются командой `tsc` в AMD-модули (`.js`), которые размещаются в `Files/src/js` и регистрируются через `require.config` в `bootstrap.js`.

> **Примечание.** TypeScript не поддерживается нативно платформой — компиляция выполняется вне BPMSoft. В VCS фиксируются и `.ts`-исходники, и скомпилированные `.js`-файлы.

## Архитектура интеграции

| Компонент | Путь / файл | Назначение |
|-----------|-------------|-----------|
| Файловый контент | `[Пакет]/Files/` | Корневой каталог клиентских файлов пакета |
| `descriptor.json` | `[Пакет]/Files/descriptor.json` | Регистрация `bootstrap.js` как точки входа |
| `bootstrap.js` | `[Пакет]/Files/src/js/bootstrap.js` | Регистрация AMD-путей через `require.config` |
| TypeScript-модули | `[Пакет]/Files/src/js/*.ts` | Исходный код на TypeScript |
| `tsconfig.json` | `[Пакет]/Files/src/js/tsconfig.json` | Конфигурация компилятора TypeScript |
| Скомпилированные модули | `[Пакет]/Files/src/js/*.js` | Результат компиляции `tsc`, подключаемый через AMD |

## Предварительные требования

- **Node.js и npm** — установлены на рабочей станции. Подробнее: [Развертывание BPMSoft на Windows](../razvertyvanie-on-site/razvertyvanie-bpmsoft-na-windows.md), [Развертывание BPMSoft .NET на Linux](../razvertyvanie-on-site/razvertyvanie-bpmsoft-net-core-na-linux.md).
- **TypeScript** — установлен глобально:

      
      1. npm install -g typescript
    
    

- **Режим разработки в файловой системе** — активирован. Подробнее: [Файловый контент пакетов](./faylovyy-kontent-paketov.md).
- Выполнена полная компиляция приложения («Перекомпилировать все»).

Рисунок 1 — Кнопка «Перекомпилировать все» 

![Рисунок 1 — Кнопка «Перекомпилировать все»](../../media/upload/36tbkd61j2b317n4otj6vitc5ncawra1.bmp)

## Пример: валидация поля на TypeScript

_**Задача.** При сохранении записи раздела «Контакты» выполнить клиентскую валидацию поля «Полное название должности» (JobTitle). При некорректном значении — информационное уведомление без отмены сохранения._

### Структура файлового контента

В каталоге пакета (`BPMSoft.Configuration/Pkg/[ИмяПакета]`) создаётся подструктура `Files/src/js`.

**`Files/descriptor.json`** — регистрация точки входа:

      
```json
{
    "bootstraps": [
        "src/js/bootstrap.js"
        ]
    }
```

    
    

**`Files/src/js/bootstrap.js`** — регистрация AMD-пути к скомпилированному модулю. `BPMSoft.getFileContentUrl()` возвращает URL файлового контента пакета:

      
      1. (function() {
```javascript
require.config({
        paths: {
            "JobTitleValidator": BPMSoft.getFileContentUrl("BpmStringFieldValidation", "src/js/JobTitleValidator.js")
            }
        });
})();
```

    
    

### TypeScript-модули

**`Validation.ts`** — интерфейс валидатора:

      
      1. interface TextValidator {
```javascript
isCorrect(s: string): boolean;
}
export = TextValidator;
```

    
    

**`JobTitleValidator.ts`** — реализация валидатора. Класс принадлежит пространству имён `BPMSoft`:

      
      1. /* Импорт модуля, в котором реализован интерфейс JobTitleValidator. */
        2. import JobTitleValidator = require("Validation");
        3.  
        4. /* Создаваемый класс должен принадлежать пространству имен (модулю) BPMSoft. */
        5. module BPMSoft {
        6.     /* Объявление класса валидации значений. */
        7.     export class LettersOnlyValidator implements JobTitleValidator {
        8.         /* Регулярное выражение, допускающее использование только букв, точки, тире и состоящее максимум из 3 слов через пробел. */
        9.         lettersRegexp: any = /^(?:[A-Za-zА-Яа-яёЁ.-]+\s?){1,3}$/;
        10.         /* Реализация метода с валидацией передаваемой строки. */
```javascript
isAcceptable(s: string) {
    return !Ext.isEmpty(s) && this.lettersRegexp.test(s);
    }
}
}
```

    
    

**`tsconfig.json`** — конфигурация компиляции (AMD-модули, target ES5):

      
```json
{
    "compilerOptions":
    {
        "target": "es5",
        "module": "amd",
        "sourceMap": true
        }
    }
```

    
    

### Компиляция

Компиляция выполняется командой `tsc` из каталога `Files/src/js`:

      
      1. C:\[Директория приложения]\BPMSoft.Configuration\Pkg\[Пользовательский пакет]\Files\src\js>tsc
    
    

Результат — `JobTitleValidator.js` (AMD-модуль) и `.js.map` для отладки:

      
```javascript
define(["require", "exports"], function (require, exports) {
        "use strict";
        /* Создаваемый класс должен принадлежать пространству имен (модулю) BPMSoft. */
        var BPMSoft;
        (function (BPMSoft) {
                /* Объявление класса валидации значений. */
                var JobTitleValidator = /** @class */ (function () {
                        function JobTitleValidator() {
                            /* Регулярное выражение, допускающее использование только букв, точки, тире и состоящее максимум из 5 слов через пробел. */
                            this.lettersRegexp = /^(?:[A-Za-zА-Яа-яёЁ.-]+\s?){1,3}$/;
                            }
                        /* Реализация метода с валидацией передаваемой строки. */
                        JobTitleValidator.prototype.isCorrect = function (s) {
                            return !Ext.isEmpty(s) && this.lettersRegexp.test(s);
                            };
                        return JobTitleValidator;
                        }());
                BPMSoft.JobTitleValidator = JobTitleValidator;
                })(BPMSoft || (BPMSoft = {}));
        return new BPMSoft.JobTitleValidator();
        });
//# sourceMappingURL=JobTitleValidator.js.map
```

    
    

После компиляции TypeScript необходимо синхронизировать файловый контент с конфигурацией:
- «Управление конфигурацией» → «Обновить пакеты из файловой системы».
- Выполнить полную компиляцию приложения («Перекомпилировать все»).

Рисунок 2 — Действие «Обновить пакеты из файловой системы» 

![Рисунок 2 — Действие «Обновить пакеты из файловой системы»](../../media/upload/mp6hb9224r6m9olydyh6k2e6wp3iez3p.bmp)

Рисунок 3 — Кнопка «Перекомпилировать все» 

![Рисунок 3 — Кнопка «Перекомпилировать все»](../../media/upload/36tbkd61j2b317n4otj6vitc5ncawra1.bmp)

### Подключение в клиентской схеме

Скомпилированный модуль `JobTitleValidator` подключается как AMD-зависимость в замещающей модели `ContactPageV2`:

Рисунок 4 — Создание замещающей схемы модели представления 

![Рисунок 4 — Создание замещающей схемы модели представления для страницы](../../media/upload/y8c2yz2bjh2jdn8guo7lx89i75cgqs6u.bmp)

Рисунок 5 — Поля замещающей схемы 

![Рисунок 5 — Поля замещающей схемы](../../media/upload/jjt3ccx0nbhr01081ecsmftecpga6l45.bmp)

Реализация валидации — переопределение метода `save()` с вызовом `JobTitleValidator.isCorrect()`:

      
```javascript
define("ContactPageV2", ["JobTitleValidator"], function(JobTitleValidator) {
        return {
            /**
            * Наименование объекта клиентской схемы.
            */
            entitySchemaName: "Contact",
            /**
            * Методы клиентской схемы.
            */
            methods: {
                /**
                * Метод валидации поля "Полное название должности".
                */
                validateMethod: function() {
                    if(!JobTitleValidator.isCorrect(this.get("JobTitle"))){
                        /* Отображение пользователю информационного окна. */
                        BPMSoft.showInformation("Значение поля заполнено некорректно.");
                        }
                    },
                /*
                * Переопределение метода родительской схемы, вызываемого при сохранении записи.
                */
                save: function() {
                    /* Вызов метода валидации. */
                    this.validateMethod();
                    // Вызов базовой функциональности.
                    this.callParent(arguments);
                    }
                }
            };
        });
```

    
    

## Результат

При сохранении записи контакта с некорректным значением поля «Полное название должности» отображается информационное уведомление. Сохранение при этом не блокируется.

Рисунок 6 — Валидация в действии 

![Рисунок 6 — Пример работы валидации](../../media/upload/76y6yym6m6zzlvro0rlj9kd3c77r3vfx.bmp)

## Ресурсы

[Пакет с реализацией примера](https://educloud.omnichannel.ru/s/0GrSKdyRD4dxiXj/download)  

## Связанные темы

- [Клиентская схема](../skhemy/klientskaya-skhema.md)
- [Файловый контент пакетов](./faylovyy-kontent-paketov.md)
