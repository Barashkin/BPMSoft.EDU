---
title: "Изменение данных"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/izmenenie-dannykh/"
indexed_for_agents: true
section: "Изменение данных"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Изменение данных

Серверные механизмы обновления записей:

| Механизм | Описание |
| --- | --- |
| `Update` (`BPMSoft.Core.DB`) | Прямой SQL UPDATE — таблица, SET-значения, WHERE-условия. Без проверки прав |
| `Entity.Save()` | ORM-обновление через `Entity` с учётом прав и событий `EntityEventListener` |
| DataService `UpdateQuery` | REST-обновление через `POST /0/DataService/json/reply/UpdateQuery` |

- [Изменение данных в базе данных](izmenenie-dannykh/izmenit-dannye-v-baze-dannykh.md) — использование класса `Update`: построение запроса, задание параметров, выполнение.
