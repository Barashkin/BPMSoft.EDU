---
title: "Описание классов DataService"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/opisanie-klassov-dataservice/"
indexed_for_agents: true
section: "Описание классов DataService"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Описание классов DataService

DataService — REST-сервис BPMSoft для выполнения CRUD-операций через HTTP POST на endpoint `/0/DataService/json/reply/{ClassName}`. Каждая операция представлена C#-классом:

| Класс | Операция | Описание |
| --- | --- | --- |
| [SelectQuery](opisanie-klassov-dataservice/klass-selectquery-c.md) | SELECT | Чтение записей с фильтрами, сортировкой, агрегацией |
| [InsertQuery](opisanie-klassov-dataservice/klass-insertquery-c.md) | INSERT | Добавление новой записи |
| [UpdateQuery](opisanie-klassov-dataservice/klass-updatequery-c.md) | UPDATE | Обновление записи по фильтру |
| [DeleteQuery](opisanie-klassov-dataservice/klass-deletequery-c.md) | DELETE | Удаление записи по фильтру |
| [BatchQuery](opisanie-klassov-dataservice/klass-batchquery-c.md) | BATCH | Пакетное выполнение нескольких операций в одном HTTP-запросе |

Механизмы фильтрации и построения выражений — [Классы Filters и BaseExpression (C#)](opisanie-klassov-dataservice/klassy-filters-i-baseexpression-c.md).
