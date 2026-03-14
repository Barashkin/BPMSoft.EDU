---
title: "Класс SourceCodeEditMixin"
description: "Миксин для редактирования строкового значения с кодом; подсветка HTML, SQL, C#, JS, LESS, SQLSERVER; абстрактные loadSourceCodeValue и saveSourceCodeValue."
keywords: [SourceCodeEditMixin, loadSourceCodeValue, saveSourceCodeValue, openSourceCodeEditModalBox, destroySourceCodeEdit]
related_classes: [BPMSoft.SourceCodeEditMixin, BPMSoft.SourceCodeEdit]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Бизнес-логика элементов управления"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/biznes-logika-elementov-upravleniya/klass-sourcecodeeditmixin/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Бизнес-логика элементов управления***

[↑ К оглавлению](../../INDEX.md)

# Класс SourceCodeEditMixin

> **Назначение:** миксин для реализации элемента управления с редактированием строкового значения в виде кода; в редакторе предусмотрена подсветка синтаксиса (HTML, SQL, C#, JS, LESS, SQLSERVER). Используется только при подключении к другому классу; абстрактные методы loadSourceCodeValue и saveSourceCodeValue требуют реализации.

В интерфейсе редактора кода предусмотрена подсветка синтаксиса: HTML, SQL, C#, JS, LESS, SQLSERVER.

Класс является **миксином** и не используется отдельно; подключается к другим классам для добавления функциональности. См. [Клиентская схема](../skhemy/klientskaya-skhema.md).

## Свойства

Таблица 1 — Свойства класса-миксина SourceEditMixin

| Название свойства | Тип свойства | Описание |
|---|---|---|
| sourceCodeEdit | BPMSoft.SourceCodeEdit | Экземпляр редактора исходного кода. |
| sourceCodeEditContainer | BPMSoft.Container | Корневой контейнер редактора исходного кода. |   
  
## Методы (protected)

Таблица 2 — Protected-методы класса-миксина SourceEditMixin

| Название метода | Описание | Возвращаемые значения |
|---|---|---|
| updateSourceCodeEditValue | Обновляет значение редактора исходного кода из основного источника | — |
| onSourceCodeEditModalBoxClose | Обработчик события нажатия кнопки закрытия модального окна с редактором исходного кода | — |
| onSourceCodeEditModalBoxSave | Обработчик события нажатия кнопки сохранения модального окна редактора исходного кода | — |
| showSourceCodeEditModalBox | Показывает модальное окно с редактором исходного кода | — |
| hideSourceCodeEditModalBox | Скрывает модальное окно с редактором исходного кода | — |
| getIsSourceCodeEditModalBoxRendered | Возвращает **true**, если редактор исходного кода отображается, иначе **false** | Boolean |
| updateSourceCodeStyle | Обновляет стиль модального окна с редактором исходного кода | — |
| updateSourceCodeEditModalBoxStyle | Обновляет стиль наполнения модального окна с редактором исходного кода | — |
| updateSourceCodeEditStyle | Обновляет стиль редактора исходного кода | — |
| getSourceCodeEditModalBoxStyleConfig | Возвращает описание стилей для модального окна редактора. Свойства объекта: **width** (850px), **height** (600px) | Object |
| getSourceCodeEditStyleConfig | Возвращает описание стилей для элементов управления редактора. По умолчанию свойство **height** (460px) | Object |
| initSourceCodeEditModalBox | Инициирует вызов контейнера редактора исходного кода | — |
| getSourceCodeEditModalBoxWrapId | Возвращает идентификатор обертки модального окна редактора исходного кода | String |
| getSourceCodeEditModalBoxContentId | Возвращает идентификатор элемента содержимого модального окна редактора исходного кода | String |
| getSourceCodeEditModalBoxElId | Возвращает идентификатор элемента модального окна редактора исходного кода | String |
| getSourceCodeEditModalBoxWrapEl | Возвращает wrap-элемент модального окна редактора исходного кода | Object |
| getSourceCodeEditResources | Возвращает ресурсы (**resources**) миксина редактора исходного кода | Object |
| renderSourceCodeEditModalBoxWrap | Отображает обертку модального окна редактора исходного кода | — |
| getSourceCodeEditModalWrapConfig | Возвращает описание свойств обертки модального окна. Свойства: **classes**, **id**, **selectors**, **items** | Object |
| initSourceCodeEdit | Инициирует редактор исходного кода, создает объект класса **BPMSoft.SourceCodeEdit** | — |
| getSourceCodeEditConfig | Возвращает описание свойств экземпляра редактора. Свойства: **language** (SourceCodeEditEnums.Language), **theme** (SourceCodeEditEnums.Theme) | Object |
| focusOnSourceCodeEdit | Устанавливает фокус на редактор исходного кода | — |

## Методы (public)

Таблица 3 — Public-методы класса-миксина SourceEditMixin

| Название метода | Описание |
|---|---|
| openSourceCodeEditModalBox | Открывает модальное окно редактора исходного кода. По умолчанию вызывает методы «initSourceCodeEditModalBox», «showSourceCodeEditModalBox», «updateSourceCodeEditValue», «focusOnSourceCodeEdit». |
| loadSourceCodeValue | Реализует логику получения значения для дальнейшего редактирования в редакторе исходного кода (тип возвращаемого значения — **String**). **Абстрактный метод**, нуждается в собственной реализации при использовании миксина в основном классе. |
| saveSourceCodeValue | Реализует логику сохранения результата редактирования исходного кода из редактора в объект основного класса (принимает параметр типа **String**). **Абстрактный метод**, нуждается в собственной реализации при использовании миксина в основном классе. |
| destroySourceCodeEdit | Очищает ресурсы, используемые миксином в приложении. |   
  
## Связанные темы

- [Клиентская схема](../skhemy/klientskaya-skhema.md)
- [Создание элемента управления для редактирования исходного кода](./sozdat-element-upravleniya-dlya-redaktirovaniya-iskhodnogo-koda.md)
- [Создание элемента управления](./sozdat-element-upravleniya.md)
