---
title: "Работа с данными через ORM-модель"
description: "Обзор серверного ORM-слоя BPMSoft для типобезопасного доступа к данным с учётом прав, событий и кэширования."
keywords: [ORM, EntitySchemaQuery, Entity, ESQ, BPMSoft.Core.Entities]
related_classes: [EntitySchemaQuery, Entity, EntitySchemaQueryOptions, EntitySchemaQueryFunction, QueryFunction]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Работа с данными через ORM"
indexed_for_agents: true
---

# Работа с данными через ORM-модель

> **Назначение:** серверный ORM-слой (`BPMSoft.Core.Entities`) обеспечивает типобезопасный доступ к данным с автоматическим учётом прав, событий и кэширования без написания сырого SQL.

## Обзор

| Класс | Назначение | SQL-аналог |
|-------|-----------|------------|
| [EntitySchemaQuery](klass-entityschemaquery-dannye.md) | Query-builder для `SELECT` с правами и кэшированием | `SELECT` |
| [Entity](klass-entity.md) | CRUD-операции над единичной записью | `INSERT` / `UPDATE` / `DELETE` |
| [EntitySchemaQueryOptions](klass-entityschemaqueryoptions.md) | Постраничный вывод, иерархические запросы | `OFFSET` / `FETCH` |
| [EntitySchemaQueryFunction](klass-entityschemaqueryfunction.md) | Функции выражений ESQ: агрегация, CASE, CAST, DATEPART | SQL-функции |
| [QueryFunction](klass-queryfunction.md) | Функции выражений для прямых SQL-запросов (`BPMSoft.Core.DB`) | SQL-функции |

## Концепции

- [Доступ к данным через ORM](dostup-k-dannym-cherez-orm.md) — архитектура ORM, пути к колонкам, JOIN, фильтрация, GROUP BY

## Примеры

- [Примеры EntitySchemaQuery](poluchit-dannye-iz-bazy-dannykh-s-uchetom-prav-polzovatelya.md) — создание ESQ, SQL-текст, кэш, постраничный вывод
- [CRUD-операции через Entity](upravlyat-sushchnostyami-bazy-dannykh.md) — вставка, чтение, обновление, удаление записей

## Связанные темы

- [Доступ к данным через ORM](dostup-k-dannym-cherez-orm.md) — пути колонок, фильтры, агрегация.
- [Прямой доступ к данным](../pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) — классы Select, Insert, Update, Delete.
