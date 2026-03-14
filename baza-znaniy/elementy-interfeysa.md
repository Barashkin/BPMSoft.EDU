---
title: "Элементы интерфейса"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/elementy-interfeysa/"
indexed_for_agents: true
section: "Элементы интерфейса"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Элементы интерфейса

UI-компоненты BPMSoft строятся на AMD-модулях (`BasePageV2`, `BaseSectionV2`, `BaseDetailV2`) и конфигурируются через массив `diff` с использованием `ViewItemType`. Взаимодействие между модулями — через `Sandbox` (publish/subscribe).

**Навигация:**
- [Верхняя панель](elementy-interfeysa/verkhnyaya-panel.md) — шапка приложения, кнопки действий.
- [Главное меню](elementy-interfeysa/glavnoe-menyu.md) — навигация по разделам.
- [Командная строка](elementy-interfeysa/komandnaya-stroka-dev.md) — быстрый вызов операций.

**Структурные элементы:**
- [Раздел](razdel/razdel.md) — `BaseSectionV2`, верхнеуровневая единица приложения.
- [Страница записи](stranitsi-zapisi/stranitsa-zapisi.md) — `BasePageV2`, карточка объекта.
- [Деталь](detal/detal.md) — `BaseDetailV2`, вложенный список связанных записей.

**Элементы ввода/действий:**
- [Поле](pole/pole.md) — элементы ввода различных типов.
- [Кнопка](knopka/knopka.md) — действия пользователя.
- [Панель действий](panel-deystviy/panel-deystviy.md) — контекстные операции.

**Дополнительные компоненты:**
[Мини-карточка](mini-kartochka/mini-kartochka-dev.md), [Модальное окно](modalnoe-okno/modalnoe-okno.md), [Коммуникационная панель](kommunikatsionnaya-panel/kommunikatsionnaya-panel-elementy-interfeysa.md), [Хронология](khronologiya/khronologiya_razrabotka.md), [Виджеты итогов](vidzhety-itogov/vidzhety-itogov.md), [Чаты](chaty.md), [Профиль связанной сущности](profil-svyazannoy-sushchnosti/profil-svyazannoy-sushchnosti.md).

Механизмы управления видимостью и доступностью — [Управление элементами интерфейса](upravlenie-elementami-interfeysa.md).
