---
title: "Прямой доступ к базе данных"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/pryamoy-dostup-k-baze-dannykh/"
indexed_for_agents: true
section: "Прямой доступ к базе данных"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Прямой доступ к базе данных

Классы пространства имён `BPMSoft.Core.DB` для формирования SQL-запросов из серверного C#-кода. **Не проверяют права доступа** — используйте только когда ORM (`Entity`, ESQ) не подходит.

| Класс | SQL-операция |
| --- | --- |
| `Select` | SELECT |
| `Insert` | INSERT |
| `Update` | UPDATE |
| `Delete` | DELETE |
| `DBExecutor` | Произвольный SQL |

- [Прямой доступ к данным](pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) — архитектура, `UserConnection`, примеры использования.

Детальные описания по операциям: [добавление данных](dobavlenie-dannykh.md), [чтение данных](chtenie-dannykh.md), [изменение данных](izmenenie-dannykh.md).
