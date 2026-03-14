---
title: "Обернуть метод миксина"
description: "Создание миксина UsrContentImageMixin, подключение к схеме и обёртка вызова метода через apply(context, arguments)."
keywords: [миксин, обёртка, getImageUrl, apply, mixins]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Схемы"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/skhemy/obernut-metod-miksina/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Схемы***

[↑ К оглавлению](../../INDEX.md)

# Обернуть метод миксина

> **Назначение:** создать и подключить пользовательский миксин (UsrContentImageMixin), затем обернуть вызов его метода в схеме (например getReadImageUrl с вызовом mixins.UsrContentImageMixin.getImageUrl.apply).

##  Создать модуль с миксином

  1. В разделе «Управление конфигурацией» выберите или создайте пользовательский пакет. См. [Создать пользовательский пакет](../rabota-s-paketami/sozdat-polzovatelskiy-paket.md). 
  2. Нажмите на кнопку «Добавить» на панели инструментов. В выпадающем списке выберите «Модуль». 


Рисунок 1 — Создание модуля 

![Рисунок 1 — Создание модуля](../../media/upload/kfxgjzo5tpkf3x0vm260su1l960ajqra.png)  


  3. После открытия дизайнера схем в появившемся модальном окне заполните код и заголовок схемы модуля. Пример заполнения: 
     * «Код» — «UsrContentImageMixin»; 
     * «Заголовок» — «Пользовательский миксин ContentImageMixin».


Рисунок 2 — Заполнение свойств модуля 

![Рисунок 2 — Заполнение свойств модуля](../../media/upload/zsht410lkcc96uxgdj9d89ne4k3wa7j5.png)  


  4. После заполнения свойств нажмите на кнопку «Применить». 
  5. Переходите к наполнению клиентского модуля исходным кодом. Сохраните изменения с помощью кнопки «Сохранить». 


Ниже предоставлен готовый код схемы модуля с классом — примером миксина. 
      
      1. /* Определение модуля. */
```javascript
define("UsrContentImageMixin", ["UsrContentImageMixinResources"], function() { 
        /* Определение класса ContentImageMixin. */
        Ext.define("BPMSoft.configuration.mixins.UsrContentImageMixin", {
                /* Псевдоним (сокращенное название класса). */
                alternateClassName: "BPMSoft.UsrContentImageMixin",
                /**
                * Получает и возвращает URL картинки записи из контекста.
                * @return {String} Ссылка на полученную картинку.
                */
                getImageUrl: function() {
                    let primaryImageColumnValue = this.get(this.primaryImageColumnName);
                    if (primaryImageColumnValue) {
                        return this.getSchemaImageUrl(primaryImageColumnValue);
                        } else {
                        console.log("Картинка отсутствует!");
                        return null;
                        }
                    }
                });
        return Ext.create(BPMSoft.UsrContentImageMixin);
        }); 
```

    
    

## Подключить миксин

После создания схему модуля с тестовым миксином, поместите его на страницу. Для этого выполните следующие шаги: 

  1. В разделе «Управление конфигурацией» выберите или создайте пользовательский пакет для выполнения данного примера. 
  2. Нажмите на кнопку «Добавить» на панели инструментов. В выпадающем списке выберите «Замещающая модель представления». 


Рисунок 3 — Создание замещающей модели представления страницы 

![Рисунок 3 — Создание замещающей модели представления страницы](../../media/upload/ptiy6nxni83twr5a5lp9ys1eq5a2ljfw.png)  


  3. В модальном окне заполнить код, заголовок и родительский объект: при выборе родительского объекта «Код» заполняется автоматически; «Заголовок» — «Замещающая схема "BaseProfileSchema"»; «Родительский объект» — «BaseProfileSchema». 


Рисунок 4 — Заполнение свойств замещающей модели представления 

![Рисунок 4 — Заполнение свойств замещающей модели представления](../../media/upload/gvs4129y3ymr0908ef8evvgzl3eeurob.png)  


  4. После заполнения свойств нажмите на кнопку «Применить». 
  5. В замещающей модели представления подключите ранее созданный миксин **«UsrContentImageMixin»** в блоке «mixins». 
  6. В блоке «diff» модели представления добавьте новый элемент картинку. 
  7. Добавьте **локализуемую строку** для названия картинки:
     * «Код» — «ImageCaption»;
     * «Значение» — «Картинка записи». 
Значение локализуемой строки будет отображено при наведении на элемент с изображением. 
  8. Дальнейшую обертку метода миксина реализуйте в той же клиентской схеме. 


## Обернуть метод миксина

  1. В блоке методов «methods» созданной ранее модели представления страницы реализуйте обертку метода миксина при помощи JS метода функций apply(context, arguments), в текущем примере это getReadImageURL. 
  2. Обернутую функцию getReadImageUrl используйте в блоке diff модели представления. 
  3. Сохраните изменения кода, нажав кнопку «Сохранить». 


Ниже размещен готовый код примера замещенной клиентской схемы «BaseProfileSchema». 
      
      1. /* Объявление модуля. Обязательно укажите в зависимостях созданнный модуль UsrContentImageMixin/ */
```javascript
define("BaseProfileSchema", ["BaseProfileSchemaResources", "UsrContentImageMixin"], function (resources) {
        return {
            mixins: {
                /* Подключение миксина к схеме. */
                UsrContentImageMixin: "BPMSoft.UsrContentImageMixin"
                },
            details: /**SCHEMA_DETAILS*/ {} /**SCHEMA_DETAILS*/ ,
            diff: /**SCHEMA_DIFF*/[
                {
                    "operation": "insert",
                    "parentName": "AddRightsItemsHeaderImagesContainer",
                    "propertyName": "items",
                    "name": "RightsItemsHeaderImage",
                    "values": {
                        "classes": {
                            "wrapClass": ["rights-header-image"]
                            },
                        "getSrcMethod": "getReadImageUrl",
                        "imageTitle": resources.localizableStrings. ImageCaption,
                        "generator": "ImageCustomGeneratorV2.generateSimpleCustomImage"
                        }
                    }
                ]/**SCHEMA_DIFF*/,
            methods: {
                /**
                * Обертка метода "getReadImageUrl" миксина "UsrContentImageMixin".
                * @return {String} Ссылка на полученную картинку.
                */
                getReadImageUrl: function () {
                    /* Пользовательская реализация. */
                    console.log("Получаем url картинки");
                    /* Вызов метода миксина. */
                    return this.mixins.UsrContentImageMixin.getImageUrl.apply(this, arguments);
                    }
                },
            };
        });
```

    
    

## Результат

В результате выполнения примера в блоках «Контрагент», «Основной контакт» и «Руководитель» разделов «Контакты», «Контрагенты» и «Сотрудники» соответственно появится новый элемент, дублирующий первичную картинку записи, к которой привязан блок. 

Рисунок 5 — Результат выполнения примера 

![Рисунок 5 — Результат выполнения примера](../../media/upload/ksbjqgfgdjcebksnczfrafpnnqrwjbwr.png)  


## Связанные темы

- [Переопределить метод миксина](./pereopredelit-metod-miksina.md)
- [Клиентская схема](./klientskaya-skhema.md)
- [Массив модификаций diff](./massiv-modifikatsiy-diff.md)
