---
title: "Шаг 4. Валидация данных"
description: "Клиентская валидация поля «Код продукта» по формату П-{Категория}-{Число} через setValidationConfig и addColumnValidator."
keywords: [валидация, addColumnValidator, setValidationConfig, BasePageV2]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Разработка приложения"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/razrabotka-prilozheniya/shag-4-validatsiya-dannykh/?version=1.9"
---

*[База знаний](../../INDEX.md) \| [Разработка приложения](../razrabotka-prilozheniya.md)*

[↑ К оглавлению](../../INDEX.md)

# Шаг 4. Валидация данных

> **Назначение:** добавить клиентскую валидацию поля «Код продукта» по формату `П-{КатегорияСокращение}-{Число}` с использованием `setValidationConfig` и `addColumnValidator`.

Предыдущий шаг: [Шаг 3. Добавление данных](./shag-3-dobavlenie-dannykh.md).

## Задача

Добавить клиентскую валидацию поля «Код продукта» по формату `П-{КатегорияСокращение}-{Число}` (например, `П-БТ-001`).

Формат кода:
- `П` — литерал «Продукт»
- `БТ` / `ОО` / `ПП` — сокращения категорий (бытовая техника / одежда и обувь / продукты питания)
- `\d{3}` — трёхзначный номер

## Минимальный рабочий пример

Регистрация валидатора для колонки в `setValidationConfig` и функция-валидатор, возвращающая `{ invalidMessage }`:

```javascript
// Контекст: валидация кода продукта по шаблону П-БТ-001.
// Предусловия: схема BpmProductPage, колонка BpmProductCode, локализуемая строка BpmProductCodeValidatorInvalidMessage.

setValidationConfig: function() {
    this.callParent(arguments);
    this.addColumnValidator("BpmProductCode", this.productCodeValidator);
},

productCodeValidator: function() {
    var invalidMessage = "";
    var pattern = /^[П]\-(БТ|ОО|ПП)\-(\d{3})$/;
    var productCode = this.get("BpmProductCode");
    if (!pattern.test(productCode)) {
        invalidMessage = this.get("Resources.Strings.BpmProductCodeValidatorInvalidMessage");
    }
    return { invalidMessage: invalidMessage };
}

// Результат: при несоответствии формату поле подсвечивается, сохранение блокируется.
```

## Механизм валидации

Платформа предоставляет два метода в `BasePageV2` для клиентской валидации полей:

| Метод | Назначение |
|-------|-----------|
| `setValidationConfig()` | Вызывается при инициализации страницы; здесь регистрируются валидаторы |
| `addColumnValidator(columnName, validatorFn)` | Связывает колонку с функцией-валидатором |

Функция-валидатор должна возвращать объект `{ invalidMessage: string }`. Если строка пуста — валидация пройдена.

## Реализация в схеме BpmProductPage

1. В разделе «Конфигурация» открыть схему `BpmProductPage`.
2. Добавить локализуемую строку: код `BpmProductCodeValidatorInvalidMessage`, значение — «Неверный шаблон кода продукта. Пример кода: П-БТ-001».
3. В методах страницы добавить `setValidationConfig` и `productCodeValidator` как в примере выше (полный diff и остальные методы оставить без изменений).

Как это работает:
1. При загрузке карточки вызывается `setValidationConfig()`, который регистрирует `productCodeValidator` для колонки `BpmProductCode`.
2. При каждом изменении значения поля платформа вызывает валидатор.
3. Если `pattern.test()` возвращает `false`, в `invalidMessage` записывается текст из локализуемой строки — поле подсвечивается красным с подсказкой.
4. При попытке сохранения записи с невалидным полем платформа показывает блокирующее уведомление.

Валидация выполняется только на клиенте. Для серверной валидации использовать событие `Saving` в `EntityEventListener` или бизнес-правила в `EntitySchema`.

## Troubleshooting

| Элемент | Содержание |
|---------|------------|
| Валидатор не вызывается | Убедиться, что переопределён `setValidationConfig` и вызван `this.callParent(arguments)`; проверить имя колонки в `addColumnValidator`. |
| Сообщение не отображается | Проверить наличие локализуемой строки и путь `Resources.Strings.BpmProductCodeValidatorInvalidMessage`. |

## Следующий шаг

- [Шаг 5. Автозаполнение предложения дня](./shag-5-avtozapolnenie-predlozheniya-dnya.md)

## Связанные темы

- [Клиентская схема](../skhemy/klientskaya-skhema.md) — структура страницы и methods.
- [Шаг 3. Добавление данных](shag-3-dobavlenie-dannykh.md) — предыдущий шаг.
- [Типовые ошибки и решения](../start-razrabotki/tipovye-oshibki-i-resheniya.md) — валидатор не вызывается.
