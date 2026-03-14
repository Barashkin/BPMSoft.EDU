---
title: "Справочники"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/spravochniki/"
indexed_for_agents: true
section: "Дизайнер системы"
---
*[База знаний](../INDEX.md)*

[↑ К оглавлению](../INDEX.md)

# Справочники

Справочники (Lookup) — сущности платформы для хранения перечисляемых значений. Каждый справочник представлен отдельной таблицей в БД и соответствующей схемой объекта, наследующей `BaseLookupSchema`. Схема содержит минимум два обязательных поля: `Id` (PK) и `Name`.

Колонки типа «Справочник» в схемах разделов — это FK-связи на таблицу справочника. При добавлении такой колонки платформа автоматически создаёт внешний ключ.

Справочники управляются через UI дизайнера системы или программно через `EntitySchemaManager`.

## Подразделы

- [Настройка справочников](spravochniki/nastroyka-spravochnikov.md)
- [Нестандартные справочники](https://edu.bpmsoft.ru/baza-znaniy/spravochniki/nestandartnye-spravochniki/)
- [Вопросы и ответы о справочниках](https://edu.bpmsoft.ru/baza-znaniy/spravochniki/voprosy-i-otvety-o-spravochnikakh/)

Полное описание см. на портале (требуется авторизация):

[Смотреть на edu.bpmsoft.ru](https://edu.bpmsoft.ru/baza-znaniy/spravochniki/)

## Связанные разделы

- [Оглавление документации](../INDEX.md)
- [Поля](stranitsy-razdela/polya.md) — тип колонки «Справочник»
- [Порядок работы с платформой (для агентов)](../AGENTS_INDEX.md)
