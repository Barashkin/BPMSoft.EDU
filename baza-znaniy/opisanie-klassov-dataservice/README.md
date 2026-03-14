---
title: "Описание классов DataService"
description: "REST API для CRUD над сущностями: контракты SelectQuery, InsertQuery, UpdateQuery, DeleteQuery, BatchQuery."
keywords: [DataService, SelectQuery, InsertQuery, UpdateQuery, DeleteQuery, BatchQuery]
related_classes: [SelectQuery, InsertQuery, UpdateQuery, DeleteQuery, BatchQuery]
platform_version: "1.9"
last_updated: "2026-03-13"
level: basic
section: "Описание классов DataService"
indexed_for_agents: true
---

# Описание классов DataService

> **Назначение:** описание REST API для CRUD-операций над сущностями BPMSoft. Все контракты — POST в формате JSON к `/DataService/json/reply/{QueryType}`. Сборка: `BPMSoft.Nui.ServiceModel.dll`, пространство имён: `BPMSoft.Nui.ServiceModel.DataContract`.

## Контракты данных

| Класс | Операция | SQL-аналог |
|-------|----------|------------|
| [SelectQuery](klass-selectquery-c.md) | Чтение | `SELECT` |
| [InsertQuery](klass-insertquery-c.md) | Создание | `INSERT` |
| [UpdateQuery](klass-updatequery-c.md) | Обновление | `UPDATE` |
| [DeleteQuery](klass-deletequery-c.md) | Удаление | `DELETE` |
| [BatchQuery](klass-batchquery-c.md) | Пакетный запрос | Несколько операций в одном HTTP-запросе |

## Фильтрация

- [Filters и BaseExpression](klassy-filters-i-baseexpression-c.md) — построение условий WHERE: типы фильтров, сравнения, выражения

## Связанные темы

- [Примеры использования DataService](../primery-ispolzovaniya-dataservice/README.md) — чтение, создание, обновление, удаление записей раздела.
