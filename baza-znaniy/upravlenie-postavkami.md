---
title: "Управление поставками"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/upravlenie-postavkami/"
indexed_for_agents: true
section: "Управление поставками"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Управление поставками

Управление поставками — перенос конфигурационных изменений между средами BPMSoft по конвейеру **dev → pre-prod → prod**.

## Ключевые понятия

- **Пакет** — единица поставки. Содержит схемы объектов, исходный код, клиентские модули, SQL-сценарии, данные привязки. Подробнее: [Пакет](rabota-s-paketami.md).
- **Рабочая среда** — изолированный экземпляр приложения (разработка, предпромышленная, промышленная). Подробнее: [Понятие рабочей среды](upravlenie-postavkami/ponyatie-rabochey-sredy.md).

## Конвейер поставки

| Этап | Среда | Действие |
|---|---|---|
| Разработка | dev | Создание и отладка пакетов |
| Тестирование | pre-prod | Импорт пакетов, регрессионное тестирование |
| Развёртывание | prod | Импорт протестированных пакетов |

Полный процесс: [Процесс управления поставками](upravlenie-postavkami/protsess-upravleniya-postavkami.md).

## Механизмы экспорта и импорта

- **IDE системы** — экспорт/импорт через раздел «Конфигурация»: [Управление поставками в IDE](upravlenie-postavkami/upravlenie-postavkami-v-ide-sistemy.md).
- **WorkspaceConsole** — утилита командной строки для автоматизации:
  - [Экспорт пакетов из БД](upravlenie-postavkami/eksportirovat-pakety-iz-bazy-dannykh.md)
  - [Импорт пакета в БД](upravlenie-postavkami/importirovat-paket-v-bazu-dannykh.md)
- **Перенос между средами**:
  - [Перенос пакетов](upravlenie-postavkami/perenesti-pakety.md)
  - [Перенос схем конфигурационных элементов](upravlenie-postavkami/perenesti-skhemy-konfiguratsionnykh-elementov.md)

FAQ: [Вопросы и ответы](upravlenie-postavkami/voprosy-i-otvety-ob-upravlenii-postavkami.md).
