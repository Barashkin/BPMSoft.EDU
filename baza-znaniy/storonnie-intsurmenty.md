---
title: "Сторонние инструменты"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/storonnie-intsurmenty/"
indexed_for_agents: true
section: "Сторонние инструменты"
---
***База знаний***

[↑ К оглавлению](../INDEX.md)

# Сторонние инструменты

BPMSoft поддерживает разработку во внешних IDE (Visual Studio, VS Code, WebStorm и др.) через режим файловой системы (РФС). Это даёт полноценную отладку, рефакторинг, автодополнение и Git-интеграцию.

## Два типа проектов

- **Конфигурационный проект** — результат выгрузки пакетов из конфигурации в файловую систему. Исходный код остаётся частью схем «Исходный код» внутри пакетов; артефакты хранятся в базе конфигурации. Жизненный цикл: выгрузка → редактирование во внешней IDE → загрузка обратно → компиляция.
- **Пользовательский проект** — стандартный C#-проект (`.csproj`), не входящий в пакеты. Подключается через WorkspaceConsole. Используется для изолированной серверной логики без привязки к схемам платформы.

## Рабочий процесс

1. Настройка — [Внешние IDE](storonnie-intsurmenty/vneshnie-ide.md): включение РФС, подключение WorkspaceConsole, синхронизация пакетов.
2. Серверная разработка:
   - [C# в конфигурационном проекте](storonnie-intsurmenty/razrabotka-c-koda-v-konfiguratsionnom-proekt.md) — схемы «Исходный код» (веб-сервисы, EventListener'ы и т.д.).
   - [C# в пользовательском проекте](storonnie-intsurmenty/razrabotka-c-koda-v-polzovatelskom-proekte.md) — библиотеки классов с WorkspaceConsole.
3. Клиентская разработка — [Клиентский код](storonnie-intsurmenty/razrabotka-klientskogo-koda.md): редактирование JS-модулей через VS Code / Sublime Text / WebStorm.
