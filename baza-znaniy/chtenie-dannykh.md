---
title: "Чтение данных"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/chtenie-dannykh/"
indexed_for_agents: true
section: "Чтение данных"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Чтение данных

Серверное чтение данных — класс `BPMSoft.Core.DB.Select` (пространство имён `BPMSoft.Core.DB`). Формирует SQL SELECT с колонками, JOIN, WHERE, ORDER BY. Результат — `IDataReader` или скалярное значение через `ExecuteScalar<T>()`.

**Важно:** `Select` обращается к БД напрямую, минуя проверку прав доступа. Для запросов с учётом прав используйте `EntitySchemaQuery` (ESQ).

Альтернативы чтения: ESQ (серверная сторона), DataService `SelectQuery` (REST API), OData `$filter`/`$select`.

- [Класс Select](chtenie-dannykh/klass-select.md) — API класса, методы построения запроса.
- [Получение данных из базы данных](chtenie-dannykh/poluchit-dannye-iz-bazy-dannykh.md) — построение запроса, выполнение, обработка `IDataReader`.
