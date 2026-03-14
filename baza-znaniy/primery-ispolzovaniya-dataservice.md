---
title: "Примеры использования DataService"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/primery-ispolzovaniya-dataservice/"
indexed_for_agents: true
section: "Примеры использования DataService"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Примеры использования DataService

Примеры HTTP-запросов к REST-endpoint `/0/DataService/json/reply/{Operation}`.

**CRUD-операции:**
- [Создание записи](primery-ispolzovaniya-dataservice/sozdat-novuyu-zapis-v-razdele.md) — `InsertQuery`
- [Добавление и изменение записи](primery-ispolzovaniya-dataservice/dobavit-i-izmenit-zapis-razdela.md) — `InsertQuery` + `UpdateQuery`
- [Обновление записи](primery-ispolzovaniya-dataservice/obnovit-zapis-razdela.md) — `UpdateQuery`
- [Чтение записей](primery-ispolzovaniya-dataservice/prochitat-zapisi-razdela.md) — `SelectQuery`
- [Удаление записи](primery-ispolzovaniya-dataservice/udalit-zapis-razdela.md) — `DeleteQuery`

**Фильтрация:**
- [Базовая фильтрация](primery-ispolzovaniya-dataservice/otfiltrovat-zapisi-razdela.md) — `Filters` в `SelectQuery`
- [Фильтрация по роли пользователя](primery-ispolzovaniya-dataservice/otfiltrovat-zapisi-razdela-po-istochniku-vkhozhdeniya-polzovatelya-v-rol.md) — фильтр по `SysUserInRole`
- [Фильтрация с макросом](primery-ispolzovaniya-dataservice/otfiltrovat-zapisi-razdela-s-ispolzovaniem-makrosa.md) — использование макросов в фильтрах
