---
title: "Схема BaseMultipleProfileSchema"
description: "Схема профиля с несколькими вложенными профилями и переключением между ними (наследуется от BaseRelatedProfileSchema)."
keywords: [BaseMultipleProfileSchema, профиль связанной сущности, несколько профилей]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Профиль связанной сущности"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/profil-svyazannoy-sushchnosti/skhema-basemultipleprofileschema/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Профиль связанной сущности***

[↑ К оглавлению](../../INDEX.md)

# Схема BaseMultipleProfileSchema

> **Назначение:** базовая схема профиля связанной сущности с несколькими вложенными профилями и переключением между ними (справочники); наследуется от BaseRelatedProfileSchema. Встроенные профили могут взаимодействовать через сообщения.

**BaseMultipleProfileSchema** — схема профиля с несколькими профилями и переключением между ними (пакет NUI, наследуется от **BaseRelatedProfileSchema**). 

## Сообщения базовой схемы профиля

Таблица 1 — Сообщения базовой схемы профиля 

Наименование сообщения  |  Тип  |  Направление  |  Описание   
---|---|---|---  
ProfileEntityColumnChanges  |  Широковещательное  |  Публикация  |  Обрабатывает изменения колонки объекта профиля   
GetProfileEntityColumnChanges  |  Адресное  |  Подписка  |  Получает значение главной колонки   
ProfileOpenCard  |  Адресное  |  Подписка  |  Производит открытие карточки по конфигурационному объекту   
  
Типы сообщений представлены перечислением **BPMSoft.core.enums.MessageMode** , а направления сообщений — перечислением **BPMSoft.core.enums.MessageDirectionType**. См. [Библиотека классов JS](../biblioteka-net-klassov.md).

## Атрибуты базовой схемы профиля

Таблица 2 — Атрибуты базовой схемы профиля 

Атрибут  |  Тип  |  Описание   
---|---|---  
EditColumnName  |  STRING  |  Наименование главной колонки профиля   
MasterColumnNames  |  CUSTOM_OBJECT  |  Массив наименований первичных колонок   
  
Все типы данных для атрибутов находятся в перечислении **BPMSoft.core.enums.DataValueType**. См. [Библиотека классов JS](../biblioteka-net-klassov.md).

## Связанные темы

- [Профиль связанной сущности](profil-svyazannoy-sushchnosti.md) — обзор профилей.
- [Добавление пользовательского профиля связанной сущности на страницу записи](dobavit-polzovatelskiy-profil-svyazannoy-sushchnosti-na-stranitsu-zapisi.md) — добавление на страницу.
- [Схема BaseProfileSchema](skhema-baseprofileschema.md) — базовая схема профиля.
- [Схема BaseRelatedProfileSchema](skhema-baserelatedprofileschema.md) — встраиваемый профиль.
