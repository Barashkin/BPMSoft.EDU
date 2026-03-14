---
title: "Системные настройки и справочники"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/sistemnye-nastroyki-i-spravochniki/"
indexed_for_agents: true
section: "Дизайнер системы"
---
*[База знаний](../INDEX.md)*

[↑ К оглавлению](../INDEX.md)

# Системные настройки и справочники

Системные настройки (`SysSettings`) — пары «ключ-значение», определяющие глобальные параметры приложения: культура по умолчанию, пути к ресурсам, параметры интеграций и пр. Хранятся в таблице `SysSettings` и кэшируются на уровне приложения.

Программный доступ — через `BPMSoft.Core.Configuration.SysSettings`:

- `SysSettings.GetValue<T>(UserConnection, string code)` — чтение значения.
- `SysSettings.SetDefValue(UserConnection, string code, object value)` — запись значения по умолчанию.

Управление через UI — раздел «Системные настройки» дизайнера системы.

## Подразделы

- [Страница системной настройки](sistemnye-nastroyki-i-spravochniki/stranitsa-sistemnoy-nastroyki.md)
- [Описание существующих системных настроек](https://edu.bpmsoft.ru/baza-znaniy/sistemnye-nastroyki-i-spravochniki/opisanie-sushchestvuyushchikh-sistemnykh-nastroek/)

Полное описание см. на портале (требуется авторизация):

[Смотреть на edu.bpmsoft.ru](https://edu.bpmsoft.ru/baza-znaniy/sistemnye-nastroyki-i-spravochniki/)

## Связанные разделы

- [Справочники](spravochniki.md)
- [Оглавление документации](../INDEX.md)
- [Порядок работы с платформой (для агентов)](../AGENTS_INDEX.md)
