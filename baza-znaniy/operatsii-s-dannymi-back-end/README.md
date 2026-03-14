---
title: "Операции с данными (back-end)"
description: "Обзор серверных способов доступа к данным: ORM, прямой SQL, привязка, маппинг, фоновые задачи."
keywords: [ORM, прямой доступ, Entity, Select, Insert, Update, Delete, EntityMapper]
related_classes: [EntitySchemaQuery, Entity, Select, Insert, Update, Delete]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Операции с данными (back-end)"
indexed_for_agents: true
---

# Операции с данными (back-end)

> **Назначение:** сводный раздел по серверной работе с данными — доступ через ORM и прямой SQL, добавление записей, маппинг сущностей, копирование иерархий, фоновое выполнение.

## Доступ к данным

- [Доступ к данным через ORM](dostup-k-dannym-cherez-orm.md) — EntitySchemaQuery, Entity
- [Прямой доступ к данным](pryamoy-dostup-k-dannym.md) — Select, Insert, Update, Delete, DBExecutor
- [Класс Entity](klass-entity.md) — CRUD через ORM, события жизненного цикла
- [Добавить данные в базу данных](dobavit-dannye-v-bazu-dannykh.md) — примеры Insert

## Механизмы платформы

- [Автоматическая привязка данных](avtomaticheskaya-privyazka-dannykh.md) — привязка записей к пакету
- [Копирование иерархических данных](kopirovanie-ierarkhicheskikh-dannykh.md) — копирование записи со связанными деталями
- [Сопоставление данных](sopostavlenie-dannykh.md) — EntityMapper, маппинг между сущностями
- [Фоновое выполнение операций](fonovoe-vypolnenie-operatsiy.md) — Background Tasks

## Связанные темы

- [Работа с данными через ORM](../rabota-s-dannymi-cherez-orm-model/README.md) — полный раздел по ORM.
- [Прямой доступ к базе данных](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) — обзор прямого доступа.
