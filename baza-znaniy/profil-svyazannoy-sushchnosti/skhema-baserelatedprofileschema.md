---
title: "Схема BaseRelatedProfileSchema"
description: "Схема для профилей, зависимых или встроенных в другие профили (пакет NUI)."
keywords: [BaseRelatedProfileSchema, профиль связанной сущности, встраиваемый профиль]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Профиль связанной сущности"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/profil-svyazannoy-sushchnosti/skhema-baserelatedprofileschema/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Профиль связанной сущности***

[↑ К оглавлению](../../INDEX.md)

# Схема BaseRelatedProfileSchema

> **Назначение:** схема для профилей, зависимых или встроенных в другие профили (пакет NUI).

**BaseRelatedProfileSchema** — реализует профили, зависимые или встроенные в другие профили, находится в пакете **NUI**. 

## Сообщения базовой схемы профиля

Таблица 1 — Сообщения базовой схемы профиля 

Наименование сообщения  |  Тип  |  Направление  |  Описание   
---|---|---|---  
ProfileEntityColumnChanges  |  Широковещательное  |  Публикация  |  Обрабатывает изменения колонки объекта профиля   
GetProfileEntityColumnChanges  |  Адресное  |  Подписка  |  Получает значение первичной колонки   
ProfileOpenCard  |  Адресное  |  Подписка  |  Производит открытие карточки по конфигурационному объекту   
  
Типы сообщений представлены перечислением **BPMSoft.core.enums.MessageMode** , а направления сообщений — перечислением **BPMSoft.core.enums.MessageDirectionType**. См. [Библиотека классов JS](../biblioteka-net-klassov.md).

## Связанные темы

- [Профиль связанной сущности](profil-svyazannoy-sushchnosti.md) — обзор профилей.
- [Добавление пользовательского профиля связанной сущности на страницу записи](dobavit-polzovatelskiy-profil-svyazannoy-sushchnosti-na-stranitsu-zapisi.md) — добавление на страницу.
- [Схема BaseProfileSchema](skhema-baseprofileschema.md) — базовая схема профиля.
- [Схема BaseMultipleProfileSchema](skhema-basemultipleprofileschema.md) — профиль с несколькими вкладками.
