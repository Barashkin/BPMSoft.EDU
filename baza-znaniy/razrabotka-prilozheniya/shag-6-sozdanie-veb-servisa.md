---
title: "Шаг 6. Создание веб-сервиса"
description: "Создание WCF-сервиса на BaseService для расчёта суммы продуктов в предложении и вызов с карточки через ServiceHelper."
keywords: [BaseService, WCF, EntitySchemaQuery, ServiceHelper]
related_classes: [BaseService, EntitySchemaQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Разработка приложения"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/razrabotka-prilozheniya/shag-6-sozdanie-veb-servisa/"
---

*[База знаний](../../INDEX.md) \| [Разработка приложения](../razrabotka-prilozheniya.md)*

[↑ К оглавлению](../../INDEX.md)

# Шаг 6. Создание веб-сервиса

> **Назначение:** создать WCF-сервис, возвращающий суммарную стоимость продуктов в указанном предложении дня, и вызвать его с карточки предложения через ServiceHelper.

Предыдущий шаг: [Шаг 5. Автозаполнение предложения дня](./shag-5-avtozapolnenie-predlozheniya-dnya.md).

## Задача

Создать WCF-сервис, возвращающий суммарную стоимость продуктов в указанном предложении дня. Вызвать сервис с карточки предложения.

## Минимальный рабочий пример

Сервис наследует `BaseService`, использует `UserConnection` и ESQ для запроса к детали `BpmProductInDeal` с фильтром по названию предложения, суммирует цену.

```csharp
// Контекст: расчёт суммы цен продуктов в предложении дня по имени предложения.
// Предусловия: пакет с исходным кодом, EntitySchema BpmProductInDeal, колонки BpmProduct.BpmProductPrice, BpmDealsOfDay.BpmDealName.

namespace BPMSoft.Configuration.BpmDayOfferAmountService
{
    using System.ServiceModel;
    using System.ServiceModel.Web;
    using System.ServiceModel.Activation;
    using BPMSoft.Core;
    using BPMSoft.Web.Common;
    using BPMSoft.Core.Entities;
    using System.Linq;

    [ServiceContract]
    [AspNetCompatibilityRequirements(RequirementsMode = AspNetCompatibilityRequirementsMode.Required)]
    public class BpmDayOfferAmountService : BaseService
    {
        [OperationContract]
        [WebInvoke(Method = "POST",
            RequestFormat = WebMessageFormat.Json,
            BodyStyle = WebMessageBodyStyle.Wrapped,
            ResponseFormat = WebMessageFormat.Json)]
        public decimal GetOfferAmount(string offerName)
        {
            if (string.IsNullOrWhiteSpace(offerName))
            {
                return -1;
            }

            var esq = new EntitySchemaQuery(UserConnection.EntitySchemaManager, "BpmProductInDeal");
            var priceColumn = esq.AddColumn("BpmProduct.BpmProductPrice").Name;

            esq.Filters.Add(esq.CreateFilterWithParameters(
                FilterComparisonType.Equal,
                "BpmDealsOfDay.BpmDealName",
                offerName));

            var collection = esq.GetEntityCollection(UserConnection);
            if (!collection.Any())
            {
                return -1;
            }

            return collection.Sum(e => e.GetTypedColumnValue<decimal>(priceColumn));
        }
    }
}

// Результат: метод возвращает сумму или -1 при пустом/неверном имени. Эндпоинт: POST /0/rest/BpmDayOfferAmountService/GetOfferAmount.
```

Нажать «Опубликовать» — платформа скомпилирует код и зарегистрирует эндпоинт.

### Эндпоинт

```
POST /0/rest/BpmDayOfferAmountService/GetOfferAmount
Content-Type: application/json

{ "offerName": "Предложение 01" }
```

### Ключевые моменты

| Элемент | Назначение |
|---------|-----------|
| `[ServiceContract]` | WCF-атрибут, маркирующий класс как контракт сервиса |
| `[OperationContract]` | Маркирует метод как операцию сервиса |
| `[WebInvoke]` | Определяет HTTP-метод, формат запроса/ответа и стиль сериализации тела |
| `BaseService` | Базовый класс, предоставляющий `UserConnection` и интеграцию с pipeline BPMSoft |
| `EntitySchemaQuery` | ORM-запрос с учётом прав доступа и колоночных прав |

При использовании `BodyStyle = WebMessageBodyStyle.Wrapped` параметры передаются как JSON-объект с ключами, совпадающими с именами параметров метода. Если параметр один и используется `Bare` — передаётся сырое значение.

## Вызов сервиса из клиентской схемы

На странице `BpmDealsOfDayPage`:

1. Добавить зависимость от модуля `ServiceHelper`.
2. Добавить локализуемую строку с текстом кнопки (например, `BpmCalculateAmountCaption`).
3. В `methods` добавить обработчик:

```javascript
// Контекст: вызов пользовательского сервиса с карточки и отображение результата.
// Предусловия: миксин ServiceHelper (callService), BpmDayOfferAmountService опубликован.

onCalculateAmountButtonClick: function() {
    var offerName = this.get("BpmDealName");
    var config = {
        serviceName: "BpmDayOfferAmountService",
        methodName: "GetOfferAmount",
        data: { offerName: offerName }
    };
    this.callService(config, function(response) {
        var result = response.GetOfferAmountResult;
        BPMSoft.showInformation("Сумма: " + result);
    }, this);
}
```

4. В `diff` добавить кнопку:

```javascript
{
    "operation": "insert",
    "name": "CalculateAmountButton",
    "parentName": "LeftContainer",
    "propertyName": "items",
    "values": {
        "itemType": BPMSoft.ViewItemType.BUTTON,
        "caption": {bindTo: "Resources.Strings.BpmCalculateAmountCaption"},
        "click": {bindTo: "onCalculateAmountButtonClick"},
        "style": BPMSoft.controls.ButtonEnums.style.DEFAULT
    }
}
```

Метод `this.callService()` (из миксина `ServiceHelper`) выполняет POST-запрос к `/0/rest/{serviceName}/{methodName}` с автоматической подстановкой CSRF-токена.

## Следующий шаг

- [Перенос приложения](./perenos-prilozheniya.md)

## Связанные темы

- [Шаг 5. Автозаполнение предложения дня](shag-5-avtozapolnenie-predlozheniya-dnya.md) — предыдущий шаг.
- [Перенос приложения](perenos-prilozheniya.md) — экспорт и установка пакета.
- [Разработка приложений на платформе системы](../start-razrabotki/razrabotka-prilozheniy-na-platforme-sistemy.md) — сервисный слой и BaseService.
