---
title: "Добавление данных"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/dobavlenie-dannykh/"
indexed_for_agents: true
section: "Добавление данных"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Добавление данных

Серверные механизмы вставки записей (пространство имён `BPMSoft.Core.DB`):

| Механизм | Описание |
| --- | --- |
| `Insert` | Вставка одной строки с явным указанием значений колонок |
| `InsertSelect` | INSERT … SELECT — массовая вставка из результата подзапроса |
| `Entity.Save()` | ORM-вставка через `Entity` с учётом прав доступа и событий (`EntityEventListener`) |
| DataService `InsertQuery` | REST-вставка через `POST /0/DataService/json/reply/InsertQuery` |

**Важно:** `Insert` / `InsertSelect` работают напрямую с БД, минуя права доступа.

- [Класс Insert](dobavlenie-dannykh/klass-insert.md) — API и параметры.
- [Класс InsertSelect](dobavlenie-dannykh/klass-insertselect.md) — вставка на основе подзапроса.
- [Добавление данных в базу данных](dobavlenie-dannykh/dobavit-dannye-v-bazu-dannykh.md) — пример вставки записи.
- [Добавление данных с помощью подзапросов](dobavlenie-dannykh/dobavit-dannye-v-bazu-dannykh-s-pomoshchyu-podzaprosov.md) — массовая вставка.
