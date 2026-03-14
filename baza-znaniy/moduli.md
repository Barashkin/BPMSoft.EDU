---
title: "Модули"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/moduli/"
indexed_for_agents: true
section: "Модули"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Модули

Клиентский код BPMSoft организован по спецификации AMD (Asynchronous Module Definition) с загрузчиком RequireJS. Концепция модуля — [Понятие модуля](moduli/ponyatiya-modulya.md).

## Структура AMD-модуля

```javascript
define("ModuleName", ["dep1", "dep2"], function(dep1, dep2) {
    return {
        init: function() { /* инициализация */ },
        render: function(renderTo) { /* отрисовка */ },
        destroy: function() { /* очистка */ }
    };
});
```

Регистрация — через [функцию define()](moduli/funktsiya-define.md). Пример — [Пример объявления модуля](moduli/primer-obyavleniya-modulya.md).

## Жизненный цикл модуля

1. **`init()`** — вызывается контейнером при загрузке модуля. Здесь выполняется подписка на sandbox-сообщения и инициализация состояния.
2. **`render(renderTo)`** — отрисовка DOM-представления в указанный контейнер.
3. **`destroy()`** — вызывается при выгрузке модуля. Отписка от сообщений, освобождение ресурсов.

Для модулей страниц жизненный цикл расширяется: `init()` → `onEntityInitialized()` → `onPageInitialized()` → `save()` / `destroy()`.

## Виды модулей

В BPMSoft выделяют базовые (визуальные / невизуальные) и клиентские (схемы страниц, деталей, разделов) типы — подробнее в [Видах модулей](moduli/vidy-moduley.md). Практическое руководство — [Создание стандартного и утилитного модулей](moduli/sozdat-standartnyy-i-utilitnyy-moduli.md).

## Классы и наследование

Объявление классов, наследование через `Ext.define` и подключение миксинов — [Класс модуля](moduli/klass-modulya.md).
