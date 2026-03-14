---
title: "Создание стандартного и утилитного модулей"
description: "Пошаговое создание утилитного модуля и визуального модуля с вызовом init() и render()."
keywords: [модуль, утилитный модуль, визуальный модуль, init, render]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Модули"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/moduli/sozdat-standartnyy-i-utilitnyy-moduli/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Модули***

[↑ К оглавлению](../../INDEX.md)

# Создание стандартного и утилитного модулей

> **Назначение:** демонстрация автоматического вызова методов init() и render() на примере стандартного визуального модуля с подключённым утилитным модулем; поочерёдный вывод сообщений из init() и render().

## Минимальный рабочий пример

Утилитный модуль без зависимостей с методом вывода сообщения; стандартный модуль импортирует его и вызывает в init() и render().

### Утилитный модуль UsrExampleUtilitiesModule

```javascript
// Контекст: объявление утилитного модуля с методом showInformation.
// Предусловия: пакет в конфигурации, элемент «Модуль» с кодом UsrExampleUtilitiesModule.

define("UsrExampleUtilitiesModule", [], function () {
    return {
        showInformation: function (information) {
            alert(information);
        }
    };
});

// Результат: модуль доступен по имени; при вызове showInformation отображается переданная строка.
```

### Визуальный модуль UsrExampleModule

```javascript
// Контекст: визуальный модуль вызывает init() и в render() выводит сообщение через утилитный модуль.
// Предусловия: UsrExampleUtilitiesModule создан; пакет содержит оба модуля.

define("UsrExampleModule", ["UsrExampleUtilitiesModule"], function (UsrExampleUtilitiesModule) {
    return {
        init: function () {
            alert("Вызов метода init() модуля UsrExampleModule");
        },
        render: function (renderTo) {
            UsrExampleUtilitiesModule.showInformation(
                "Вызов метода render() из модуля UsrExampleModule. Модуль загружен в контейнере: " + renderTo.id
            );
        }
    };
});

// Результат: при загрузке модуля сначала alert из init(), затем из render() с id контейнера (по умолчанию centerPanel).
```

## Создание утилитного модуля

1. В «Управление конфигурацией» выбрать или создать пользовательский пакет. См. [Создать пользовательский пакет](../rabota-s-paketami/sozdat-polzovatelskiy-paket.md).
2. Добавить элемент «Модуль» (кнопка «+ Добавить»).
3. В свойствах: «Код» — «UsrExampleUtilitiesModule», «Заголовок» — «Пример утилитного модуля».
4. «Применить», затем вставить код схемы как в примере выше и сохранить.

![Добавить «Модуль»](../../media/upload/5rx3iaq453q129nshu0ywj5h5thnzo3l.png)

![Свойства утилитного модуля](../../media/upload/sc6kl8ut6q250pnssyby8hwcfkt535yb.png)

## Создание визуального модуля

1. Выбрать пакет с утилитным модулем.
2. Добавить элемент «Модуль».
3. «Код» — «UsrExampleModule», «Заголовок» — «Пример стандартного модуля».
4. «Применить», вставить код UsrExampleModule (как выше), «Сохранить».

![Добавить «Модуль»](../../media/upload/5rx3iaq453q129nshu0ywj5h5thnzo3l.png)

![Свойства модуля](../../media/upload/3yeird75ty0q2y4uv7pvjzut9j4de5ph.png)

## Вызов визуального модуля

Визуальный модуль можно открыть для проверки по адресу:

`[адрес приложения]/NUI/ViewModule.aspx#[имя модуля]`

Например: `https://localhost/NUI/ViewModule.aspx#UsrExampleModule`

Уведомления на странице приложения в браузере должны быть разрешены. После перехода по адресу по очереди выводятся два уведомления — из init() и render().

![Оповещение init()](../../media/upload/sry7g0t832bw6f93xq1rdu2rn23g0ol5.png)

![Оповещение render()](../../media/upload/qw8egf5l4xjrv5l50es145ei6pagpzzr.png)

## Связанные темы

- [Создание пользовательского пакета](../rabota-s-paketami/sozdat-polzovatelskiy-paket.md)
- [Виды модулей](./vidy-moduley.md)
- [Функция define()](./funktsiya-define.md)
