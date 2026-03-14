---
title: "Профиль связанной сущности"
description: "Блок страницы записи с краткой информацией по связанной записи (например, профиль руководителя на странице сотрудника)."
keywords: [профиль связанной сущности, BaseProfileSchema, BaseRelatedProfileSchema, BaseMultipleProfileSchema]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Профиль связанной сущности"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/profil-svyazannoy-sushchnosti/profil-svyazannoy-sushchnosti/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Профиль связанной сущности***

[↑ К оглавлению](../../INDEX.md)

# Профиль связанной сущности

> **Назначение:** блок страницы записи с краткой информацией по связанной записи; используется на страницах записей разделов (например, профиль руководителя на странице сотрудника).

**Профиль связанной сущности** — определённый блок страницы с краткой информацией по связанной записи. Профили связанных сущностей используются на страницах записей раздела. Например, при открытии страницы записи раздела «Сотрудники» в контейнере «LeftContainer» размещен профиль связанной сущности «Сотрудники», который ссылается на поле «Руководитель» (Рисунок 1). Подробнее: [Страница записи](../stranitsi-zapisi/stranitsa-zapisi.md)

Рисунок 1 — Отображение профиля связанной сущности  


![Рисунок 1 — Отображение профиля связанной сущности.png](../../media/upload/5v9f7kd6aizdlghwhjay66codk2h6tol.png)

Схемы, с помощью которых реализованы профили связанных сущностей: 

  * **BaseProfileSchema** — базовая схема для профилей связанных сущностей (пакет NUI). При создании пользовательского профиля наследоваться от данной схемы. Схема позволяет отобразить любой набор полей по связанной сущности. См. [Схема BaseProfileSchema](skhema-baseprofileschema.md);
  * **BaseRelatedProfileSchema** — профили, зависимые или встроенные в другие профили. См. [Схема BaseRelatedProfileSchema](skhema-baserelatedprofileschema.md);
  * **BaseMultipleProfileSchema** — схема профиля с несколькими вложенными профилями и переключением между ними (наследуется от BaseRelatedProfileSchema). См. [Схема BaseMultipleProfileSchema](skhema-basemultipleprofileschema.md).

## Связанные темы

- [Добавление пользовательского профиля связанной сущности на страницу записи](dobavit-polzovatelskiy-profil-svyazannoy-sushchnosti-na-stranitsu-zapisi.md) — добавление профиля на страницу.
- [Схема BaseProfileSchema](skhema-baseprofileschema.md) — базовая схема профиля.
- [Схема BaseMultipleProfileSchema](skhema-basemultipleprofileschema.md) — профиль с несколькими вкладками.
- [Схема BaseRelatedProfileSchema](skhema-baserelatedprofileschema.md) — встраиваемый профиль.
