# Порядок работы с платформой BPMSoft (для агентов)

Документ задаёт рекомендуемую последовательность изучения документации при автоматическом определении порядка работы с платформой BPMSoft. Используйте его для индексации и выбора разделов.

---

## Назначение

- **Индексация:** все статьи базы знаний помечены заголовками и метаданными (`indexed_for_agents`, `section`) для поиска по разделам.
- **Порядок работы:** ниже приведена последовательность разделов и ключевых статей — от старта разработки до справочника API.

---

## Рекомендуемый порядок разделов

### 1. Старт разработки (Getting started)

Изучить первым: обзор платформы, первый сценарий, инструменты low-code/no-code.

| Порядок | Документ | Описание |
|--------|----------|----------|
| 1.1 | [Первый сценарий за 5–10 минут](baza-znaniy/start-razrabotki/pervyy-scenariy-5-minut.md) | Быстрый старт |
| 1.2 | [Старт разработки](baza-znaniy/start-razrabotki.md) | Оглавление раздела |
| 1.3 | [Low-code и no-code инструменты](baza-znaniy/start-razrabotki/low-code-i-no-code-instrumenty-v-bpmsoft.md) | Обзор инструментов |
| 1.4 | [Разработка приложений на платформе](baza-znaniy/start-razrabotki/razrabotka-prilozheniy-na-platforme-sistemy.md) | Основы разработки |
| 1.5 | [Рекомендации для разработчика](baza-znaniy/start-razrabotki/rekomendatsii-dlya-razrabotchika.md) | Практические советы |
| 1.6 | [Словарь терминов](baza-znaniy/start-razrabotki/slovar-terminov.md) | Терминология |
| 1.7 | [Типовые ошибки и решения](baza-znaniy/start-razrabotki/tipovye-oshibki-i-resheniya.md) | Отладка |

### 2. Архитектура (Architecture)

Понимание структуры системы: основное приложение, микросервисы, синхронизация.

| Порядок | Документ | Описание |
|--------|----------|----------|
| 2.1 | [Архитектура](baza-znaniy/arkhitektura.md) | Обзор архитектуры |
| 2.2 | [Основное приложение](baza-znaniy/arkhitektura/osnovnoe-prilozhenie.md) | Ядро системы |
| 2.3 | [Микросервисы](baza-znaniy/servisy_ar.md) | Сервисы (поиск, почта и др.) |
| 2.4 | [Механизм синхронизации Sync Engine](baza-znaniy/mekhanizm-sinkhronizatsii-sync-engine.md) | Синхронизация данных |

### 3. Инструменты разработки (Development tools)

IDE, Git, пакеты, тестирование, поставки.

| Порядок | Документ | Описание |
|--------|----------|----------|
| 3.1 | [Общие принципы разработки](baza-znaniy/obshchie-printsipy-razrabotki.md) | Git, БД, практики |
| 3.2 | [Принципы разработки в IDE](baza-znaniy/vstroennye-instrumenty/printsipy-razrabotki-v-ide-sistemy.md) | Работа в среде |
| 3.3 | [Встроенные инструменты](baza-znaniy/vstroennye-instrumenty.md) | Конфигурация, SQL, действия |
| 3.4 | [Сторонние инструменты](baza-znaniy/storonnie-intsurmenty.md) | Внешние IDE, C#, клиент |
| 3.5 | [Работа с пакетами](baza-znaniy/rabota-s-paketami.md) | Пакеты, TypeScript, локализация |
| 3.6 | [Типовые ошибки и решения при работе с пакетами](baza-znaniy/rabota-s-paketami/tipovye-oshibki-i-resheniya.md) | Отладка при работе с пакетами |
| 3.7 | [Управление поставками](baza-znaniy/upravlenie-postavkami.md) | Импорт, экспорт, перенос |

### 4. Серверная разработка (Back-end)

Данные, ORM, OData, DataService, файлы, кэш.

| Порядок | Документ | Описание |
|--------|----------|----------|
| 4.1 | [Серверная разработка](baza-znaniy/servernaya-razrabotka.md) | Обзор back-end |
| 4.2 | [Замещение конфигурационных элементов](baza-znaniy/zameshchenie-konfiguratsionnykh-elementov.md) | Расширение схем |
| 4.3 | [Чтение данных](baza-znaniy/chtenie-dannykh.md) | Select, получение данных |
| 4.4 | [Добавление данных](baza-znaniy/dobavlenie-dannykh.md) | Insert, добавление |
| 4.5 | [Изменение данных](baza-znaniy/izmenenie-dannykh.md) | Update |
| 4.6 | [Работа с данными через ORM](baza-znaniy/rabota-s-dannymi-cherez-orm-model.md) | Entity, EntitySchemaQuery |
| 4.7 | [OData](baza-znaniy/odata/odata.md) | Веб-сервисы OData |
| 4.8 | [Описание классов DataService](baza-znaniy/opisanie-klassov-dataservice.md) | BatchQuery, SelectQuery и др. |
| 4.9 | [API для работы с файлами](baza-znaniy/api-dlya-raboty-s-faylami.md) | Файловые операции |

### 5. Клиентская разработка (Front-end)

Модули, схемы, разделы, детали, поля, кнопки, страницы записи.

| Порядок | Документ | Описание |
|--------|----------|----------|
| 5.1 | [Клиентская разработка](baza-znaniy/klientskaya-razrabotka.md) | Обзор front-end |
| 5.2 | [Модули](baza-znaniy/moduli.md) | Виды модулей, define() |
| 5.3 | [Схемы](baza-znaniy/skhemy.md) | Клиентские схемы, diff, правила |
| 5.4 | [Раздел](baza-znaniy/razdel/razdel.md) | BaseSectionV2, представления |
| 5.5 | [Деталь](baza-znaniy/detal/detal.md) | Детали, реестры |
| 5.6 | [Поле](baza-znaniy/pole/pole.md) | Поля страницы записи |
| 5.7 | [Данные (клиент)](baza-znaniy/dannye.md) | DataManager, запросы на клиенте |

### 6. Кастомизация платформы

Управление элементами интерфейса, Feature Toggle.

| Порядок | Документ |
|--------|----------|
| 6.1 | [Управление элементами интерфейса](baza-znaniy/upravlenie-elementami-interfeysa.md) |

### 7. Интеграции и API

DataService, аутентификация, телефония, чаты, email, портал, лендинги.

| Порядок | Документ | Описание |
|--------|----------|----------|
| 7.1 | [Интеграции](baza-znaniy/integratsii.md) | Обзор интеграций |
| 7.2 | [Аутентификация](baza-znaniy/autentifikatsiya.md) | Реализация аутентификации |
| 7.3 | [Интеграция с телефонией](baza-znaniy/integratsiya-s-telefoniey.md) | Asterisk, Infinity |
| 7.4 | [Чаты](baza-znaniy/chaty.md) | Настройка чатов |
| 7.5 | [Email-сообщения](baza-znaniy/email-soobshcheniya.md) | Отправка писем |
| 7.6 | [Портал](baza-znaniy/portal.md) | Портальные решения |
| 7.7 | [Лендинги](baza-znaniy/lendingi.md) | Web-to-Case, веб-формы |

### 8. Компоненты системы

Маркетинг, сервис, отчёты, виджеты, хронология.

| Порядок | Документ |
|--------|----------|
| 8.1 | [Компоненты системы](baza-znaniy/komponenty-sistemy.md) |
| 8.2 | [Отчёты](baza-znaniy/otchety-nastroika.md) | FastReport, MS Word |

### 9. Разработка приложения (туториал по шагам)

Последовательное прохождение: от раздела до веб-сервиса.

| Порядок | Документ | Описание |
|--------|----------|----------|
| 9.1 | [Разработка приложения](baza-znaniy/razrabotka-prilozheniya.md) | Введение в туториал |
| 9.2 | [Начало разработки](baza-znaniy/razrabotka-prilozheniya/nachalo-razrabotki.md) | Задача и предварительные настройки |
| 9.3 | [Шаг 1. Создание раздела](baza-znaniy/razrabotka-prilozheniya/shag-1-sozdanie-razdela.md) | |
| 9.4 | [Шаг 2. Создание детали](baza-znaniy/razrabotka-prilozheniya/shag-2-sozdanie-detali.md) | |
| 9.5 | [Шаг 3. Добавление данных](baza-znaniy/razrabotka-prilozheniya/shag-3-dobavlenie-dannykh.md) | |
| 9.6 | [Шаг 4. Валидация данных](baza-znaniy/razrabotka-prilozheniya/shag-4-validatsiya-dannykh.md) | |
| 9.7 | [Шаг 5. Автозаполнение предложения дня](baza-znaniy/razrabotka-prilozheniya/shag-5-avtozapolnenie-predlozheniya-dnya.md) | |
| 9.8 | [Шаг 6. Создание веб-сервиса](baza-znaniy/razrabotka-prilozheniya/shag-6-sozdanie-veb-servisa.md) | |
| 9.9 | [Перенос приложения](baza-znaniy/razrabotka-prilozheniya/perenos-prilozheniya.md) | Поставка |

### 10. Справочник API

Справочные материалы по классам платформы.

| Порядок | Документ |
|--------|----------|
| 10.1 | [Библиотека .NET классов ядра платформы](baza-znaniy/biblioteka-net-klassov.md) |
| 10.2 | [Описание классов DataService](baza-znaniy/opisanie-klassov-dataservice.md) |

---

## Поэтапная индексация (под-индексы)

Полный перечень документов (~497 статей) разбит на **несколько индексных файлов** в папке `agents-index/`, чтобы избежать перегрузки при загрузке одного большого файла.

**Как использовать агенту:**
1. Открыть [agents-index/README.md](agents-index/README.md) — там список под-индексов по темам.
2. По ключевым словам запроса выбрать нужный под-индекс (один или несколько).
3. Открыть только выбранные файлы вида `agents-index/01-getting-started.md` и т.д.
4. По таблицам внутри под-индекса перейти к конкретному документу в `baza-znaniy/`.

Список под-индексов см. в [agents-index/README.md](agents-index/README.md).

---

## Оглавление по разделам

Полный перечень статей с группировкой по разделам: [INDEX.md](INDEX.md).

## Метаданные для индексации

- В статьях-заглушках (контент на edu.bpmsoft.ru) в frontmatter указаны: `title`, `source_url`, `indexed_for_agents: true`, `section`.
- Заголовок первого уровня (H1) в каждом документе совпадает с темой статьи для единообразного поиска.
- Разделы «Назначение», «Источник», «Связанные разделы» задают контекст и ссылки для агентов.
