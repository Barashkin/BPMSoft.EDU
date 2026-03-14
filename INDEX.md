# Оглавление документации

Единый указатель разделов и статей базы знаний BpmSoft. Документация приведена к [требованиям разработчиков](../developer-documentation-requirements.md); правила трансформации — в [STYLE-GUIDE.md](STYLE-GUIDE.md).

---

## Быстрый поиск: задача → документ

| Задача | Документ |
|--------|----------|
| Первый сценарий за 5–10 минут | [Первый сценарий за 5–10 минут](baza-znaniy/start-razrabotki/pervyy-scenariy-5-minut.md) |
| Создать раздел | [Шаг 1. Создание раздела](baza-znaniy/razrabotka-prilozheniya/shag-1-sozdanie-razdela.md), [Раздел](baza-znaniy/razdel/razdel.md) |
| Создать деталь | [Шаг 2. Создание детали](baza-znaniy/razrabotka-prilozheniya/shag-2-sozdanie-detali.md), [Деталь](baza-znaniy/detal/detal.md) |
| Создать веб-сервис (C#) | [Шаг 6. Создание веб-сервиса](baza-znaniy/razrabotka-prilozheniya/shag-6-sozdanie-veb-servisa.md), [Конфигурационные веб-сервисы](baza-znaniy/veb-servisy-servernaya-razrabotka/veb-servisy.md), [Back-end (C#)](baza-znaniy/servernaya-razrabotka/back-end-c-.md) |
| Запрос данных (ESQ, сервер) | [Класс EntitySchemaQuery](baza-znaniy/rabota-s-dannymi-cherez-orm-model/klass-entityschemaquery-dannye.md), [Доступ к данным через ORM](baza-znaniy/rabota-s-dannymi-cherez-orm-model/dostup-k-dannym-cherez-orm.md) |
| Клиентская схема, модуль | [Клиентская схема](baza-znaniy/skhemy/klientskaya-skhema.md), [Модули](baza-znaniy/moduli/ponyatiya-modulya.md) |
| EventListener, события сущности | [EventListener'ы](../Base/docs/server/event-listeners.md), [Back-end (C#)](baza-znaniy/servernaya-razrabotka/back-end-c-.md) |
| Пакеты, поставки | [Работа с пакетами](baza-znaniy/rabota-s-paketami/obshchie-printsipy-raboty-s-paketami.md), [Управление поставками](baza-znaniy/upravlenie-postavkami/protsess-upravleniya-postavkami.md) |
| Отладка back-end | [Отладка back-end](baza-znaniy/servernaya-razrabotka/otladka-back-end.md) |
| Типовые ошибки | [Типовые ошибки и решения](baza-znaniy/start-razrabotki/tipovye-oshibki-i-resheniya.md), [Типовые ошибки при работе с пакетами](baza-znaniy/rabota-s-paketami/tipovye-oshibki-i-resheniya.md) |

---

## Путь обучения (Learning Path)

- **Базовый:** сущности → страницы → события.  
  [Первый сценарий](baza-znaniy/start-razrabotki/pervyy-scenariy-5-minut.md) → [Разработка приложения](baza-znaniy/razrabotka-prilozheniya/README.md) (шаги 1–6) → [Раздел](baza-znaniy/razdel/razdel.md), [Страница записи](baza-znaniy/stranitsi-zapisi/stranitsa-zapisi.md), [Клиентская схема](baza-znaniy/skhemy/klientskaya-skhema.md).

- **Продвинутый:** процессы → кастомные сервисы → интеграции.  
  [Back-end (C#)](baza-znaniy/servernaya-razrabotka/back-end-c-.md) → [ORM](baza-znaniy/rabota-s-dannymi-cherez-orm-model/dostup-k-dannym-cherez-orm.md) → [Замещение](baza-znaniy/zameshchenie-konfiguratsionnykh-elementov/zameshchenie-konfiguratsionnykh-elementov.md) → [Сервисы](baza-znaniy/integratsii/dataservice.md), [OData](baza-znaniy/odata/odata.md), [DataService](baza-znaniy/primery-ispolzovaniya-dataservice/README.md).

- **Экспертный:** ядро платформы, оптимизация, масштабирование.  
  [Архитектура](../Base/docs/architecture/platform-overview.md) → [Базовые классы](../Base/docs/reference/base-classes.md) → [Кэширование](baza-znaniy/servernaya-razrabotka/keshirovanie.md) → [Прямой доступ к БД](baza-znaniy/pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md) → [Развёртывание](baza-znaniy/razvertyvanie-on-site/razvertyvanie-bpmsoft-na-windows.md), микросервисы ([сервис глобального поиска](baza-znaniy/servisy_ar/servis-globalnogo-poiska.md)).

---

## Архитектура платформы (схема)

```mermaid
flowchart LR
    subgraph client [Клиент]
        UI[Страницы, разделы, детали]
        Modules[AMD-модули, схемы]
        UI --> Modules
    end
    subgraph server [Сервер]
        API[REST, WCF]
        ORM[EntitySchemaQuery, Entity]
        EL[EventListener]
        API --> ORM
        API --> EL
    end
    subgraph data [Данные]
        DB[(БД)]
    end
    client --> API
    ORM --> DB
```

---

## 01. Начало работы (Getting started)

- [Первый сценарий за 5–10 минут](baza-znaniy/start-razrabotki/pervyy-scenariy-5-minut.md) — Quick Start
- [Старт разработки](baza-znaniy/start-razrabotki.md)
- [Онлайн-курсы и обучающие модули](online-kursy.md)

### Старт разработки
  - **[Старт разработки](baza-znaniy/start-razrabotki.md)**
    - [Low-code и no-code инструменты в BPMSoft](baza-znaniy/start-razrabotki/low-code-i-no-code-instrumenty-v-bpmsoft.md)
    - [Инструменты и принципы разработки](baza-znaniy/start-razrabotki/instrumenty-i-printsipy-razrabotki.md)
    - [Разработка приложений на платформе системы](baza-znaniy/start-razrabotki/razrabotka-prilozheniy-na-platforme-sistemy.md)
    - [Рекомендации для разработчика](baza-znaniy/start-razrabotki/rekomendatsii-dlya-razrabotchika.md)
    - [Словарь терминов](baza-znaniy/start-razrabotki/slovar-terminov.md)
    - [Типовые ошибки и решения](baza-znaniy/start-razrabotki/tipovye-oshibki-i-resheniya.md)

---

## 02. Учебные пособия (Tutorials)

  - **[Разработка приложения](baza-znaniy/razrabotka-prilozheniya.md)** — пошаговый сценарий
    - [Начало разработки](baza-znaniy/razrabotka-prilozheniya/nachalo-razrabotki.md)
    - [Перенос приложения](baza-znaniy/razrabotka-prilozheniya/perenos-prilozheniya.md)
    - [Шаг 1. Создание раздела](baza-znaniy/razrabotka-prilozheniya/shag-1-sozdanie-razdela.md)
    - [Шаг 2. Создание детали](baza-znaniy/razrabotka-prilozheniya/shag-2-sozdanie-detali.md)
    - [Шаг 3. Добавление данных](baza-znaniy/razrabotka-prilozheniya/shag-3-dobavlenie-dannykh.md)
    - [Шаг 4. Валидация данных](baza-znaniy/razrabotka-prilozheniya/shag-4-validatsiya-dannykh.md)
    - [Шаг 5. Автозаполнение предложения дня](baza-znaniy/razrabotka-prilozheniya/shag-5-avtozapolnenie-predlozheniya-dnya.md)
    - [Шаг 6. Создание веб-сервиса](baza-znaniy/razrabotka-prilozheniya/shag-6-sozdanie-veb-servisa.md)

---

## 03. Руководства (Guides)

### Архитектура

  - **[Архитектура](baza-znaniy/arkhitektura.md)**
    - [Основное приложение](baza-znaniy/arkhitektura/osnovnoe-prilozhenie.md)
  - **[Микросервисы](baza-znaniy/servisy_ar.md)**
    - [Сервис глобального поиска](baza-znaniy/servisy_ar/servis-globalnogo-poiska.md)
    - [Сервис синхронизации почты](baza-znaniy/servisy_ar/servis-sinkhronizatsii-pochty.md)
  - **[Сервисы обогащения данных](baza-znaniy/servisy-obogashcheniya-dannykh.md)**
    - [Сервис обогащения контактов из email](baza-znaniy/servisy-obogashcheniya-dannykh/servis-obogashcheniya-kontaktov-iz-email.md)
  - **[Сервис поиска и объединения дублей](baza-znaniy/servis-poiska-i-obedineniya-dubley.md)**
    - [Правила слияния дублей](baza-znaniy/servis-poiska-i-obedineniya-dubley/pravila-sliyaniya-dubley.md)
  - **[Сервис машинного обучения](baza-znaniy/servis-mashinnogo-obucheniya/servis-mashinnogo-obucheniya.md)**
    - [Примеры запросов на выборку данных для модели машинного обучения](baza-znaniy/servis-mashinnogo-obucheniya/primery-zaprosov-na-vyborku-dannykh-dlya-modeli-mashinnogo-obucheniya.md)
    - [Реализация новой предиктивной модели](baza-znaniy/servis-mashinnogo-obucheniya/realizovat-novuyu-prediktivnuyu-model.md)
    - [Справочник MLModel](baza-znaniy/servis-mashinnogo-obucheniya/spravochnik-mlmodel.md)
  - **[Механизм синхронизации Sync Engine](baza-znaniy/mekhanizm-sinkhronizatsii-sync-engine.md)**
    - [Общие принципы работы механизма синхронизации Sync Engine](baza-znaniy/mekhanizm-sinkhronizatsii-sync-engine/obshchie-printsipy-raboty-mekhanizma-sinkhronizatsii-sync-engine.md)
    - [Синхронизация с MS Exchange](baza-znaniy/mekhanizm-sinkhronizatsii-sync-engine/sinkhronizatsiya-s-ms-exchange.md)

---

### Инструменты разработки

#### Общие принципы разработки
  - **[Общие принципы разработки](baza-znaniy/obshchie-printsipy-razrabotki.md)**
    - [Контроль версий в Git](baza-znaniy/obshchie-printsipy-razrabotki/kontrol-versiy-v-git.md)
    - [Работа с базой данных](baza-znaniy/obshchie-printsipy-razrabotki/rabota-s-bazoy-dannykh.md)
    - [Вопросы и ответы об общих принципах разработки](baza-znaniy/obshchie-printsipy-razrabotki/voprosy-i-otvety-ob-obshchih-principah-razrabotki.md)

#### IDE
  - **[Принципы разработки в IDE системы](baza-znaniy/vstroennye-instrumenty/printsipy-razrabotki-v-ide-sistemy.md)**
  - **[Встроенные инструменты](baza-znaniy/vstroennye-instrumenty.md)**
    - [Разработка конфигурационных элементов](baza-znaniy/vstroennye-instrumenty/razrabotka-konfiguratsionnykh-elementov.md)
    - [SQL сценарий](baza-znaniy/vstroennye-instrumenty/sql-stsenariy.md)
    - [Создание пользовательского действия](baza-znaniy/vstroennye-instrumenty/sozdat-polzovatelskoe-deystvie.md)

#### Внешние IDE
  - **[Сторонние инструменты](baza-znaniy/storonnie-intsurmenty.md)**
    - [Внешние IDE](baza-znaniy/storonnie-intsurmenty/vneshnie-ide.md)
    - [Разработка кода C# в конфигурационном проекте](baza-znaniy/storonnie-intsurmenty/razrabotka-c-koda-v-konfiguratsionnom-proekt.md)
    - [Разработка кода C# в пользовательском проекте](baza-znaniy/storonnie-intsurmenty/razrabotka-c-koda-v-polzovatelskom-proekte.md)
    - [Разработка клиентского кода](baza-znaniy/storonnie-intsurmenty/razrabotka-klientskogo-koda.md)

#### Пакеты
  - **[Работа с пакетами](baza-znaniy/rabota-s-paketami.md)**
    - [Общие принципы работы с пакетами](baza-znaniy/rabota-s-paketami/obshchie-printsipy-raboty-s-paketami.md)
    - [Пакет-проект](baza-znaniy/rabota-s-paketami/paket-proekt.md)
    - [Пакет-сборка](baza-znaniy/rabota-s-paketami/paket-sborka.md)
    - [Привязка данных к пакету](baza-znaniy/rabota-s-paketami/privyazat-dannye-k-paketu.md)
    - [Создание пользовательского пакета](baza-znaniy/rabota-s-paketami/sozdat-polzovatelskiy-paket.md)
    - [Использование TypeScript при разработке клиентской функциональности](baza-znaniy/rabota-s-paketami/ispolzovat-typescript-pri-razrabotke-klientskoy-funktsionalnosti.md)
    - [Локализование файловый контент с помощью конфигурационных ресурсов](baza-znaniy/rabota-s-paketami/lokalizovat-faylovyy-kontent-s-pomoshchyu-konfiguratsionnykh-resursov.md)
    - [Типовые ошибки и решения при работе с пакетами](baza-znaniy/rabota-s-paketami/tipovye-oshibki-i-resheniya.md)

#### Тестирование и отладка
  - **[Инструменты тестирования запросов](baza-znaniy/instrumenty-testirovaniya-zaprosov.md)**
    - [Postman](baza-znaniy/instrumenty-testirovaniya-zaprosov/postman.md)
    - [Выполнение запроса в Postman с авторизацией вручную](baza-znaniy/instrumenty-testirovaniya-zaprosov/vypolnit-zapros-v-postman-s-avtorizatsiey-vruchnuyu.md)
    - [Выполнение коллекции запросов к системе в Postman](baza-znaniy/instrumenty-testirovaniya-zaprosov/vypolnit-kollektsiyu-zaprosov-k-sisteme-v-postman.md)
  - [Отладка back-end](baza-znaniy/servernaya-razrabotka/otladka-back-end.md)
  - [Отладка клиентской части](baza-znaniy/klientskaya-razrabotka/otladka-front-end.md)

#### База данных
  - [Работа с базой данных](baza-znaniy/obshchie-printsipy-razrabotki/rabota-s-bazoy-dannykh.md)
  - **[Прямой доступ к базе данных](baza-znaniy/pryamoy-dostup-k-baze-dannykh.md)**
    - [Прямой доступ к данным](baza-znaniy/pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md)

#### Поставка
  - **[Управление поставками](baza-znaniy/upravlenie-postavkami.md)**
    - [Импорт пакета в базу данных](baza-znaniy/upravlenie-postavkami/importirovat-paket-v-bazu-dannykh.md)
    - [Перенос пакетов](baza-znaniy/upravlenie-postavkami/perenesti-pakety.md)
    - [Перенос схемы конфигурационных элементов](baza-znaniy/upravlenie-postavkami/perenesti-skhemy-konfiguratsionnykh-elementov.md)
    - [Понятие рабочей среды](baza-znaniy/upravlenie-postavkami/ponyatie-rabochey-sredy.md)
    - [Процесс управления поставками](baza-znaniy/upravlenie-postavkami/protsess-upravleniya-postavkami.md)
    - [Управление поставками в IDE системы](baza-znaniy/upravlenie-postavkami/upravlenie-postavkami-v-ide-sistemy.md)
    - [Экспорт пакетов из базы данных](baza-znaniy/upravlenie-postavkami/eksportirovat-pakety-iz-bazy-dannykh.md)
    - [Вопросы и ответы об управлении поставками](baza-znaniy/upravlenie-postavkami/voprosy-i-otvety-ob-upravlenii-postavkami.md)
  - [Файлы для загрузки (пакеты и примеры)](upload/files/README.md)
  - [Перенос приложения](baza-znaniy/razrabotka-prilozheniya/perenos-prilozheniya.md)

---

### Серверная разработка

  - **[Серверная разработка](baza-znaniy/servernaya-razrabotka.md)**
    - [Back-end (C#)](baza-znaniy/servernaya-razrabotka/back-end-c-.md)
    - [История изменений пространств имен](baza-znaniy/servernaya-razrabotka/istoriya-izmeneniy-prostranstv-imen.md)
    - [Кэширование](baza-znaniy/servernaya-razrabotka/keshirovanie.md)
  - **[Веб-сервисы (серверная разработка)](baza-znaniy/veb-servisy-servernaya-razrabotka/README.md)**
    - [Конфигурационные веб-сервисы](baza-znaniy/veb-servisy-servernaya-razrabotka/veb-servisy.md)
    - [Разработка веб-сервиса с аутентификацией](baza-znaniy/veb-servisy-servernaya-razrabotka/razrabotat-polzovatelskiy-veb-servis-s-autentifikatsiey-na-osnove-cookies.md)
    - [Разработка анонимного веб-сервиса](baza-znaniy/veb-servisy-servernaya-razrabotka/razrabotat-polzovatelskiy-veb-servis-s-anonimnoy-autentifikatsiey.md)
    - [Вызов веб-сервиса из клиентской схемы](baza-znaniy/veb-servisy-servernaya-razrabotka/vyzvat-polzovatelskiy-veb-servis-iz-front-end-chasti.md)
    - [Вызов веб-сервиса с помощью Postman](baza-znaniy/veb-servisy-servernaya-razrabotka/vyzvat-polzovatelskiy-veb-servis-s-pomoshchyu-postman.md)
  - **[Событийный слой](baza-znaniy/sobytiynyy-sloy/README.md)**
    - [Возможности событийного слоя](baza-znaniy/sobytiynyy-sloy/vozmozhnosti-sobytijnogo-sloya.md)
    - [Вызов бизнес-процесса на уровне событийного слоя](baza-znaniy/sobytiynyy-sloy/vyzov-biznes-protsessa-na-urovne-sobytiynogo-sloya.md)
  - **[Замещение конфигурационных элементов](baza-znaniy/zameshchenie-konfiguratsionnykh-elementov.md)**
    - [Замещение конфигурационных элементов](baza-znaniy/zameshchenie-konfiguratsionnykh-elementov/zameshchenie-konfiguratsionnykh-elementov.md)
    - [Пример работы механизма замещения](baza-znaniy/zameshchenie-konfiguratsionnykh-elementov/primer-raboty-mekhanizma-zameshcheniya-dlya-skhemy-iskhodnyy-kod.md)
    - [Пример работы с замещающими классами](baza-znaniy/zameshchenie-konfiguratsionnykh-elementov/primer-raboty-s-zameshchayushchimi-klassami.md)
  - **[Данные (серверная разработка)](baza-znaniy/dannye-servernaya-razrabotka.md)**
  - **[Чтение данных](baza-znaniy/chtenie-dannykh.md)**
    - [Класс Select](baza-znaniy/chtenie-dannykh/klass-select.md)
    - [Получение данных из базы данных](baza-znaniy/chtenie-dannykh/poluchit-dannye-iz-bazy-dannykh.md)
  - **[Добавление данных](baza-znaniy/dobavlenie-dannykh.md)**
    - [Добавление данных в базу данных](baza-znaniy/dobavlenie-dannykh/dobavit-dannye-v-bazu-dannykh.md)
    - [Добавление данных в базу данных с помощью подзапросов](baza-znaniy/dobavlenie-dannykh/dobavit-dannye-v-bazu-dannykh-s-pomoshchyu-podzaprosov.md)
    - [Класс Insert](baza-znaniy/dobavlenie-dannykh/klass-insert.md)
    - [Класс InsertSelect](baza-znaniy/dobavlenie-dannykh/klass-insertselect.md)
  - **[Изменение данных](baza-znaniy/izmenenie-dannykh.md)**
    - [Изменение данных в базе данных](baza-znaniy/izmenenie-dannykh/izmenit-dannye-v-baze-dannykh.md)
  - **[Работа с данными через ORM-модель](baza-znaniy/rabota-s-dannymi-cherez-orm-model.md)**
    - [Доступ к данным через ORM](baza-znaniy/rabota-s-dannymi-cherez-orm-model/dostup-k-dannym-cherez-orm.md)
    - [Класс Entity](baza-znaniy/rabota-s-dannymi-cherez-orm-model/klass-entity.md)
    - [Класс EntitySchemaQuery](baza-znaniy/rabota-s-dannymi-cherez-orm-model/klass-entityschemaquery-dannye.md)
    - [Класс EntitySchemaQueryFunction](baza-znaniy/rabota-s-dannymi-cherez-orm-model/klass-entityschemaqueryfunction.md)
    - [Класс EntitySchemaQueryOptions](baza-znaniy/rabota-s-dannymi-cherez-orm-model/klass-entityschemaqueryoptions.md)
    - [Класс QueryFunction](baza-znaniy/rabota-s-dannymi-cherez-orm-model/klass-queryfunction.md)
    - [Получение данных из базы данных с учётом прав пользователя](baza-znaniy/rabota-s-dannymi-cherez-orm-model/poluchit-dannye-iz-bazy-dannykh-s-uchetom-prav-polzovatelya.md)
    - [Управление сущностями базы данных](baza-znaniy/rabota-s-dannymi-cherez-orm-model/upravlyat-sushchnostyami-bazy-dannykh.md)
  - **[Операции с данными (back-end)](baza-znaniy/operatsii-s-dannymi-back-end.md)**
    - [Автоматическая привязка данных](baza-znaniy/operatsii-s-dannymi-back-end/avtomaticheskaya-privyazka-dannykh.md)
    - [Копирование иерархических данных](baza-znaniy/operatsii-s-dannymi-back-end/kopirovanie-ierarkhicheskikh-dannykh.md)
    - [Сопоставление данных](baza-znaniy/operatsii-s-dannymi-back-end/sopostavlenie-dannykh.md)
  - **[Прямой доступ к базе данных](baza-znaniy/pryamoy-dostup-k-baze-dannykh.md)** (см. также в разделе «Инструменты разработки»)
    - [Прямой доступ к данным](baza-znaniy/pryamoy-dostup-k-baze-dannykh/pryamoy-dostup-k-dannym.md)
  - **[OData](baza-znaniy/odata/odata.md)**
    - [Веб-сервис EntityDataService.svc (OData 3)](baza-znaniy/odata/veb-servis-entitydataservice-svc-odata-3.md)
    - [Веб-сервис OData (OData 4)](baza-znaniy/odata/veb-servis-odata-odata-4.md)
    - [Примеры запросов с типом данных Stream](baza-znaniy/odata/primery-zaprosov-s-tipom-dannykh-stream.md)
    - [Примеры пакетных запросов](baza-znaniy/odata/primery-paketnykh-zaprosov.md)
  - **[Описание классов DataService](baza-znaniy/opisanie-klassov-dataservice.md)**
    - [Класс BatchQuery (C#)](baza-znaniy/opisanie-klassov-dataservice/klass-batchquery-c.md)
    - [Класс DeleteQuery (C#)](baza-znaniy/opisanie-klassov-dataservice/klass-deletequery-c.md)
    - [Класс InsertQuery (C#)](baza-znaniy/opisanie-klassov-dataservice/klass-insertquery-c.md)
    - [Класс SelectQuery (C#)](baza-znaniy/opisanie-klassov-dataservice/klass-selectquery-c.md)
    - [Класс UpdateQuery (C#)](baza-znaniy/opisanie-klassov-dataservice/klass-updatequery-c.md)
    - [Классы Filters и BaseExpression (C#)](baza-znaniy/opisanie-klassov-dataservice/klassy-filters-i-baseexpression-c.md)
  - **[Примеры использования DataService](baza-znaniy/primery-ispolzovaniya-dataservice.md)**
    - [Добавление и изменение записи раздела](baza-znaniy/primery-ispolzovaniya-dataservice/dobavit-i-izmenit-zapis-razdela.md)
    - [Обновление записи раздела](baza-znaniy/primery-ispolzovaniya-dataservice/obnovit-zapis-razdela.md)
    - [Фильтрация записей раздела](baza-znaniy/primery-ispolzovaniya-dataservice/otfiltrovat-zapisi-razdela.md)
    - [Фильтрация записей раздела по вхождению пользователя в роль](baza-znaniy/primery-ispolzovaniya-dataservice/otfiltrovat-zapisi-razdela-po-istochniku-vkhozhdeniya-polzovatelya-v-rol.md)
    - [Фильтрация записей раздела с использованием макроса](baza-znaniy/primery-ispolzovaniya-dataservice/otfiltrovat-zapisi-razdela-s-ispolzovaniem-makrosa.md)
    - [Чтение записей раздела](baza-znaniy/primery-ispolzovaniya-dataservice/prochitat-zapisi-razdela.md)
    - [Создание новой записи в разделе](baza-znaniy/primery-ispolzovaniya-dataservice/sozdat-novuyu-zapis-v-razdele.md)
    - [Удаление записи раздела](baza-znaniy/primery-ispolzovaniya-dataservice/udalit-zapis-razdela.md)
  - **[API для работы с файлами](baza-znaniy/api-dlya-raboty-s-faylami.md)**
    - [Интерфейсы для работы с файлами](baza-znaniy/api-dlya-raboty-s-faylami/api-dlya-raboty-s-faylami.md)
    - [Примеры для работы с файлами](baza-znaniy/api-dlya-raboty-s-faylami/primery-dlya-raboty-s-faylami.md)
  - **[Библиотека .NET классов ядра платформы](baza-znaniy/biblioteka-net-klassov.md)**

---

### Клиентская разработка

  - **[Клиентская разработка](baza-znaniy/klientskaya-razrabotka.md)**
  - **[Модули](baza-znaniy/moduli.md)**
    - [Виды модулей](baza-znaniy/moduli/vidy-moduley.md)
    - [Класс модуля](baza-znaniy/moduli/klass-modulya.md)
    - [Понятие модуля](baza-znaniy/moduli/ponyatiya-modulya.md)
    - [Пример объявления модуля](baza-znaniy/moduli/primer-obyavleniya-modulya.md)
    - [Создание стандартного и утилитного модулей](baza-znaniy/moduli/sozdat-standartnyy-i-utilitnyy-moduli.md)
    - [Функция define()](baza-znaniy/moduli/funktsiya-define.md)
  - **[Схемы](baza-znaniy/skhemy.md)**
    - [Бизнес-правила в клиентской схеме](baza-znaniy/skhemy/svoystva-rules-i-businessrules-.md)
    - [Клиентская схема](baza-znaniy/skhemy/klientskaya-skhema.md)
    - [Массив модификаций diff](baza-znaniy/skhemy/massiv-modifikatsiy-diff.md)
    - [Обернуть метод миксина](baza-znaniy/skhemy/obernut-metod-miksina.md)
    - [Переопределить метод миксина](baza-znaniy/skhemy/pereopredelit-metod-miksina.md)
    - [Пример использования механизма alias при многократном замещении схемы](baza-znaniy/skhemy/primer-ispolzovaniya-mekhanizma-alias-pri-mnogokratnom-zameshchenii-skhemy.md)
    - [Пример использования свойства diff](baza-znaniy/skhemy/primer-ispolzovaniya-svoystva-diff.md)
    - [Примеры объявления методов](baza-znaniy/skhemy/primery-obyavleniya-metodov.md)
    - [Свойство attributes](baza-znaniy/skhemy/svoystvo-attributes.md)
    - [Свойство messages](baza-znaniy/skhemy/svoystvo-messages.md)
  - **[Элементы интерфейса](baza-znaniy/elementy-interfeysa.md)**
    - [Верхняя панель](baza-znaniy/elementy-interfeysa/verkhnyaya-panel.md)
    - [Главное меню](baza-znaniy/elementy-interfeysa/glavnoe-menyu.md)
    - [Командная строка](baza-znaniy/elementy-interfeysa/komandnaya-stroka-dev.md)
  - **[Раздел](baza-znaniy/razdel/razdel.md)**
    - [Cхема раздела BaseSectionV2](baza-znaniy/razdel/ckhema-razdela-basesectionv2.md)
    - [Добавление в раздел действия с использованием справочника для нескольких записей раздела](baza-znaniy/razdel/dobavit-v-razdel-deystvie-s-ispolzovaniem-spravochnika-dlya-neskolkikh-zapisey-razdela.md)
    - [Добавление в раздел действий для единичной записи](baza-znaniy/razdel/dobavit-v-razdel-deystviya-dlya-edinichnoy-zapisi.md)
    - [Добавление в раздел нового представления](baza-znaniy/razdel/dobavit-v-razdel-novoe-predstavlenie.md)
    - [Настройка блока быстрых фильтров раздела](baza-znaniy/razdel/nastroit-blok-bystrykh-filtrov-razdela.md)
    - [Настройка обработки действия для нескольких записей раздела](baza-znaniy/razdel/nastroit-obrabotku-deystviya-dlya-neskolkikh-zapisey-razdela.md)
    - [Настройка стилей отображения записей реестра раздела](baza-znaniy/razdel/nastroit-stili-otobrazheniya-zapisey-reestra-razdela.md)
  - **[Деталь](baza-znaniy/detal/detal.md)**
    - [Добавление действия в меню детали](baza-znaniy/detal/dobavit-deystvie-v-menyu-detali.md)
    - [Добавление кнопки над реестром детали](baza-znaniy/detal/dobavit-knopku-nad-reestrom-detali.md)
    - [Добавление редактируемого реестра в деталь](baza-znaniy/detal/dobavit-redaktiruemyy-reestr-v-detal.md)
    - [Реализация детали с выбором из справочника](baza-znaniy/detal/realizovat-detal-s-vyborom-iz-spravochnika.md)
    - [Реализация детали с редактируемым реестром](baza-znaniy/detal/realizovat-detal-s-redaktiruemym-reestrom.md)
    - [Реализация детали со страницей добавления](baza-znaniy/detal/realizovat-detal-so-stranitsey-dobavleniya.md)
    - [Реализация детали типа «Файлы и ссылки»](baza-znaniy/detal/realizovat-detal-tipa-fayly-i-ssylki.md)
    - [Скрытие пунктов меню детали с реестром](baza-znaniy/detal/skryt-punkty-menyu-detali-s-reestrom.md)
    - [Схема BaseFieldsDetail](baza-znaniy/detal/skhema-basefieldsdetail.md)
  - **[Кнопка](baza-znaniy/knopka/knopka.md)**
    - [Добавление кнопки в строку записи раздела](baza-znaniy/knopka/dobavit-knopku-v-stroku-zapisi-razdela.md)
    - [Добавление кнопки выбора цвета на страницу записи](baza-znaniy/knopka/dobavit-knopku-vybora-tsveta-na-stranitsu-zapisi.md)
    - [Добавление кнопки на панель инструментов раздела](baza-znaniy/knopka/dobavit-knopku-na-panel-instrumentov-razdela.md)
    - [Добавление кнопки на панель инструментов страницы записи](baza-znaniy/knopka/dobavit-knopku-na-panel-instrumentov-stranitsy-dobavleniya-zapisi.md)
    - [Свойство diff объекта кнопки](baza-znaniy/knopka/svoystvo-diff-obekta-knopki.md)
  - **[Поле](baza-znaniy/pole/pole.md)**
    - [Автонумерация к полю на странице создания записи](baza-znaniy/pole/dobavit-avtonumeratsiyu-k-polyu-na-stranitse-sozdaniya-zapisi-front-end.md)
    - [Блокировка поля на странице записи](baza-znaniy/pole/nastroit-usloviya-blokirovki-polya-na-stranitse-zapisi-s-ispolzovaniem-bindparameter.md)
    - [Валидация поля на странице записи](baza-znaniy/pole/realizovat-validatsiyu-polya-tipa-data-na-stranitse-zapisi.md)
    - [Вычисляемое поле на странице записи](baza-znaniy/pole/dobavit-vychislyaemoe-pole-na-stranitsu-zapisi.md)
    - [Значение по умолчанию для поля на странице записи](baza-znaniy/pole/ustanovit-znachenie-po-umolchaniyu-dlya-polya-na-stranitse-zapisi.md)
    - [Мультивалютное поле на странице записи](baza-znaniy/pole/dobavit-multivalyutnoe-pole-na-stranitsu-zapisi.md)
    - [Мультисправочное поле на странице записи](baza-znaniy/pole/multispravochnoe-pole.md)
    - [Обязательность для поля на странице записи](baza-znaniy/pole/nastroit-obyazatelnost-dlya-polya-na-stranitse-zapisi.md)
    - [Отображение поля на странице записи](baza-znaniy/pole/nastroit-usloviya-otobrazheniya-polya-na-stranitse-zapisi-s-ispolzovaniem-bindparameter.md)
    - [Подсказка к полю на странице записи](baza-znaniy/pole/dobavit-informatsionnuyu-knopku-k-polyu-na-stranitse-zapisi.md)
    - [Поле с изображением на странице записи](baza-znaniy/pole/dobavit-pole-s-izobrazheniem-na-stranitsu-zapisi.md)
    - [Поле страницы записи](baza-znaniy/pole/dobavit-pole-na-stranitsu-zapisi-s-ispolzovaniem-novoy-kolonki.md)
    - [Фильтрация значений справочного поля на странице записи](baza-znaniy/pole/nastroit-filtratsiyu-znacheniy-spravochnogo-polya-na-stranitse-zapisi.md)
  - **[Страница записи](baza-znaniy/stranitsi-zapisi/stranitsa-zapisi.md)**
    - [Добавление действия на страницу записи](baza-znaniy/stranitsi-zapisi/dobavit-deystvie-na-stranitsu-zapisi.md)
    - [Схема BaseEntityPage](baza-znaniy/stranitsi-zapisi/skhema-baseentitypage.md)
    - [Схема BasePageV2](baza-znaniy/stranitsi-zapisi/skhema-basepagev2.md)
  - **[Модальное окно](baza-znaniy/modalnoe-okno/modalnoe-okno.md)**
    - [Реализация модального окна](baza-znaniy/modalnoe-okno/realizatsiya-modalnogo-okna.md)
  - **[Мини-карточка](baza-znaniy/mini-kartochka/mini-kartochka-dev.md)**
    - [Добавление мини-карточки к произвольному модулю](baza-znaniy/mini-kartochka/dobavit-mini-kartochku-k-proizvolnomu-modulyu.md)
    - [Создание мини-карточки добавления](baza-znaniy/mini-kartochka/sozdat-mini-kartochku-dobavleniya.md)
    - [Создание пользовательской мини-карточки](baza-znaniy/mini-kartochka/sozdat-polzovatelskuyu-mini-kartochku.md)
  - **[Панель действий](baza-znaniy/panel-deystviy/panel-deystviy.md)**
    - [Добавление инструментальной панели действий](baza-znaniy/panel-deystviy/dobavit-instrumentalnuyu-panel-deystviy.md)
    - [Добавление нового канала на инструментальную панель действий](baza-znaniy/panel-deystviy/dobavit-novyy-kanal-na-instrumentalnuyu-panel-deystviy.md)
    - [Настройка подбора мультиязычных шаблонов email-сообщений](baza-znaniy/panel-deystviy/nastroit-podbor-multiyazychnykh-shablonov-email-soobshcheniy.md)
  - **[Коммуникационная панель](baza-znaniy/kommunikatsionnaya-panel/kommunikatsionnaya-panel-elementy-interfeysa.md)**
    - [Отображение часового пояса контакта](baza-znaniy/kommunikatsionnaya-panel/otobrazit-chasovoy-poyas-kontakta.md)
    - [Скрытие области ленты в едином окне](baza-znaniy/kommunikatsionnaya-panel/skryt-oblast-lenty-v-edinom-okne.md)
    - [Создание пользовательского напоминания](baza-znaniy/kommunikatsionnaya-panel/sozdat-polzovatelskoe-napomninanie.md)
    - [Создание пользовательской страницы действия верификации](baza-znaniy/kommunikatsionnaya-panel/sozdat-polzovatelskuyu-stranitsu-deystviya-verifikatsii.md)
  - **[Профиль связанной сущности](baza-znaniy/profil-svyazannoy-sushchnosti/profil-svyazannoy-sushchnosti.md)**
    - [Добавление пользовательского профиля связанной сущности на страницу записи](baza-znaniy/profil-svyazannoy-sushchnosti/dobavit-polzovatelskiy-profil-svyazannoy-sushchnosti-na-stranitsu-zapisi.md)
    - [Схема BaseMultipleProfileSchema](baza-znaniy/profil-svyazannoy-sushchnosti/skhema-basemultipleprofileschema.md)
    - [Схема BaseProfileSchema](baza-znaniy/profil-svyazannoy-sushchnosti/skhema-baseprofileschema.md)
    - [Схема BaseRelatedProfileSchema](baza-znaniy/profil-svyazannoy-sushchnosti/skhema-baserelatedprofileschema.md)
  - **[Данные (клиент)](baza-znaniy/dannye.md)**
    - [Класс DataManager](baza-znaniy/dannye/klass-datamanager.md)
    - [Класс EntitySchemaQuery](baza-znaniy/dannye/klass-entityschemaquery.md)
    - [Операции с данными (front-end)](baza-znaniy/dannye/operatsii-s-dannymi-front-end.md)
    - [Примеры добавления колонок в запрос](baza-znaniy/dannye/primery-dobavleniya-kolonok-v-zapros.md)
    - [Примеры получения результатов запроса](baza-znaniy/dannye/primery-polucheniya-rezultatov-zaprosa.md)
    - [Примеры управления фильтрами в запросе](baza-znaniy/dannye/primery-upravleniya-filtrami-v-zaprose.md)
    - [Примеры формирования путей к колонкам](baza-znaniy/dannye/primery-formirovaniya-putey-k-kolonkam.md)
  - **[Работа с Angular модулями](baza-znaniy/rabota-s-angular-modulyami.md)**
    - [Передача параметров в бизнес-процесс для модуля «Кнопка»](baza-znaniy/rabota-s-angular-modulyami/peredacha-parametrov-v-biznes-protsess-dlya-modulya-knopka.md)
    - [Повышение версии Angular в пользовательских модулях](baza-znaniy/rabota-s-angular-modulyami/povyshenie-versii-angular-v-polzovatelskikh-modulyakh.md)
    - [Создание компонента Angular с помощью Angular Elements](baza-znaniy/rabota-s-angular-modulyami/sozdat-komponent-angular-c-pomoshchyu-angular-elements.md)
  - **[Создание пользовательского модуля Angular](baza-znaniy/sozdat-polzovatelskiy-modul-angular.md)**
    - [Добавление пользовательского модуля Angular](baza-znaniy/sozdat-polzovatelskiy-modul-angular/dobavlenie-polzovatelskogo-modulya-angular.md)
    - [Получение значения из параметра модуля Angular](baza-znaniy/sozdat-polzovatelskiy-modul-angular/poluchenie-znacheniya-iz-parametra-modulya-angular.md)
    - [Создание модуля Angular](baza-znaniy/sozdat-polzovatelskiy-modul-angular/sozdanie-modulya-angular.md)
  - **[Компоненты продвинутого дизайнера интерфейсов](baza-znaniy/komponenty-prodvinutogo-dizaynera-interfeysov.md)**
    - [Локализуемые строки в Angular компонентах](baza-znaniy/komponenty-prodvinutogo-dizaynera-interfeysov/lokalizuemye-stroki-v-angular-komponentakh.md)
    - [Создание Angular компонента](baza-znaniy/komponenty-prodvinutogo-dizaynera-interfeysov/sozdanie-angular-komponenta.md)
  - **[Передача сообщений](baza-znaniy/peredacha-soobshcheniy.md)**
    - [WebSocket](baza-znaniy/peredacha-soobshcheniy/websocket.md)
  - **[Sandbox](baza-znaniy/sandbox/sandbox.md)**
    - [Настройка загрузки и выгрузки модулей](baza-znaniy/sandbox/nastroit-zagruzku-i-vygruzku-moduley.md)
    - [Объект Sandbox](baza-znaniy/sandbox/obekt-sandbox.md)
    - [Пример асинхронного обмена сообщениями](baza-znaniy/sandbox/primer-asinkhronnogo-obmena-soobshcheniyami.md)
    - [Пример использования двунаправленных сообщений](baza-znaniy/sandbox/primer-ispolzovaniya-dvunapravlennykh-soobshcheniy.md)
    - [Реализация обмена сообщениями между модулями](baza-znaniy/sandbox/realizovat-obmen-soobshcheniyami-mezhdu-modulyami.md)
  - **[Бизнес-логика элементов управления](baza-znaniy/biznes-logika-elementov-upravleniya.md)**
    - [Класс SourceCodeEditMixin](baza-znaniy/biznes-logika-elementov-upravleniya/klass-sourcecodeeditmixin.md)
    - [Понятие элемента управления](baza-znaniy/biznes-logika-elementov-upravleniya/ponyatie-elementa-upravleniya.md)
    - [Создание элемента управления](baza-znaniy/biznes-logika-elementov-upravleniya/sozdat-element-upravleniya.md)
    - [Создание элемента управления для редактирования исходного кода](baza-znaniy/biznes-logika-elementov-upravleniya/sozdat-element-upravleniya-dlya-redaktirovaniya-iskhodnogo-koda.md)
  - **[HTML-элемент iframe](baza-znaniy/html-element-iframe/html-element-iframe-client-development.md)**
    - [Добавление HTML-элемента iframe](baza-znaniy/html-element-iframe/dobavlenie-html-elementa-iframe.md)

---

### Кастомизация платформы

  - **[Управление элементами интерфейса](baza-znaniy/upravlenie-elementami-interfeysa.md)**
    - [Механизм управления функциональностью «Feature Toggle»](baza-znaniy/upravlenie-elementami-interfeysa/mekhanizm-upravleniya-funktsionalnostyu-feature-toggle.md)
  - Настройка разделов, деталей, полей, представлений — см. соответствующие разделы в [Клиентская разработка](#клиентская-разработка) (Раздел, Деталь, Поле и др.)

---

### Интеграции и API

  - **[Интеграции](baza-znaniy/integratsii.md)**
    - [DataService](baza-znaniy/integratsii/dataservice.md)
    - [Возможности интеграции](baza-znaniy/integratsii/vozmozhnosti-integratsii.md)
  - **[Аутентификация](baza-znaniy/autentifikatsiya.md)**
    - [Реализация аутентификации на C#](baza-znaniy/autentifikatsiya/realizovat-autentifikatsiyu-na-c.md)
  - Data services (OData, DataService): см. [Серверная разработка](#серверная-разработка) — OData, Описание классов DataService, Примеры использования DataService.
  - **[Инструменты тестирования запросов](baza-znaniy/instrumenty-testirovaniya-zaprosov.md)** (см. также в разделе «Инструменты разработки»)
  - **[Интеграция с телефонией](baza-znaniy/integratsiya-s-telefoniey.md)**
    - [Коннекторы к телефонией](baza-znaniy/integratsiya-s-telefoniey/konnektory-k-telefonii.md)
    - [Настройка интеграции с телефонией Asterisk](baza-znaniy/integratsiya-s-telefoniey/nastroyka-integracii-s-telefoniey-asterisk.md)
    - [Настройка интеграции с телефонией Infinity](baza-znaniy/integratsiya-s-telefoniey/nastroyka-integracii-s-telefoniey-infinity.md)
  - **[Чаты](baza-znaniy/chaty.md)**
    - [Настройка чатов](baza-znaniy/nastroyka-chatov/nastroyka-chatov.md)
    - [Добавление механизма маршрутизации чатов](baza-znaniy/chaty/dobavit-mekhanizm-marshrutizatsii-chatov.md)
    - [Добавление нового провайдера канала](baza-znaniy/chaty/dobavit-polzovatelskiy-provayder-kanala.md)
    - [Интеграция с каналами чатов](baza-znaniy/chaty/integratsiya-s-kanalami-chatov.md)
  - **[Email-сообщения](baza-znaniy/email-soobshcheniya.md)**
    - [Добавление обработчика макроса шаблона email-сообщения](baza-znaniy/email-soobshcheniya/dobavit-obrabotchik-makrosa-shablona-email-soobshcheniya.md)
    - [Добавление свойства для фильтрации email-сообщений](baza-znaniy/email-soobshcheniya/dobavit-svoystvo-dlya-filtratsii-email-soobshcheniy.md)
    - [Общие принципы работы c email-сообщениями](baza-znaniy/email-soobshcheniya/obshchie-printsipy-raboty-c-email-soobshcheniyami.md)
    - [Отправка email-сообщения с существующей учётной записи](baza-znaniy/email-soobshcheniya/otpravit-email-soobshchenie-s-sushchestvuyushchey-uchetnoy-zapisi.md)
    - [Отправка email-сообщения с явным указанием учётных данных](baza-znaniy/email-soobshcheniya/otpravit-email-soobshchenie-s-yavnym-ukazaniem-uchetnykh-dannykh.md)
    - [Отправка email-сообщений](baza-znaniy/email-soobshcheniya/otpravka-email-soobshcheniy.md)
  - **[Подключение к сервису DaData](baza-znaniy/podklyuchenie-k-servisu-dadata.md)**
    - [Добавление пользовательского поля для синхронизации с DaData](baza-znaniy/podklyuchenie-k-servisu-dadata/dobavlenie-polzovatelskogo-polya-dlya-sinkhronizatsii-s-dadata.md)
    - [Добавление решения DaData для пользовательского раздела](baza-znaniy/podklyuchenie-k-servisu-dadata/dobavlenie-resheniya-dadata-dlya-polzovatelskogo-razdela.md)
    - [Настройка решения DaData](baza-znaniy/podklyuchenie-k-servisu-dadata/nastroyka-resheniya-dadata.md)
  - **[Портал](baza-znaniy/portal.md)**
    - [Изменение доступа к сервису для пользователей портала](baza-znaniy/portal/izmenit-dostup-k-servisu-dlya-polzovateley-portala.md)
    - [Конфигурирование портала самообслуживания](baza-znaniy/portal/portal-samoobsluzhivaniya-portal.md)
    - [Миксин PortalMessagePublisherExtensions](baza-znaniy/portal/miksin-portalmessagepublisherextensions.md)
    - [Общие принципы работы портала](baza-znaniy/portal/obshchie-printsipy-raboty-portala.md)
    - [Пример использования миксина PortalMessagePublisherExtensions](baza-znaniy/portal/primer-ispolzovaniya-miksina-portalmessagepublisherextensions.md)
  - **[Лендинги](baza-znaniy/lendingi.md)**
    - [Web-to-Case](baza-znaniy/lendingi/web-to-case.md)
    - [Web-to-Object](baza-znaniy/lendingi/web-to-object.md)
    - [Настройка web-формы для создания пользовательского объекта](baza-znaniy/lendingi/nastroit-web-formu-dlya-sozdaniya-polzovatelskogo-obekta.md)
    - [Реализация обработчика для создания сущности с помощью web-формы](baza-znaniy/lendingi/realizovat-obrabotchik-dlya-sozdaniya-sushchnosti-s-pomoshchyu-web-formy.md)
    - [Создание Web-to-Case лендинга](baza-znaniy/lendingi/sozdat-web-to-case-lending.md)
  - **[Сервис для запуска бизнес-процессов](baza-znaniy/servis-zapuska-biznes-protsessov/servis-zapuska-biznes-protsessov.md)**
    - [Запустить бизнес-процесс из клиентского модуля](baza-znaniy/servis-zapuska-biznes-protsessov/zapustit-biznes-protsess-iz-klientskogo-modulya.md)
    - [Запустить бизнес-процесс через веб-сервис «ProcessEngineService»](baza-znaniy/servis-zapuska-biznes-protsessov/zapustit-biznes-protsess-cherez-veb-servis-processengineservice.md)

---

### Компоненты системы

  - **[Компоненты системы](baza-znaniy/komponenty-sistemy.md)**
  - **[Компоненты Управления маркетингом](baza-znaniy/komponenty-upravleniya-marketingom.md)**
    - [Добавление пользовательского перехода для нового элемента кампании](baza-znaniy/komponenty-upravleniya-marketingom/dobavit-polzovatelskiy-perekhod-dlya-novogo-elementa-kampanii.md)
    - [Общие принципы работы с маркетинговыми кампаниями](baza-znaniy/komponenty-upravleniya-marketingom/obshchie-printsipy-raboty-s-marketingovymi-kampaniyami.md)
    - [Создание пользовательского элемента кампании](baza-znaniy/komponenty-upravleniya-marketingom/sozdat-polzovatelskiy-element-kampanii.md)
    - [Создание пользовательского напоминания о дате актуализации продажи в лиде](baza-znaniy/komponenty-upravleniya-marketingom/sozdat-polzovatelskoe-napominanie-o-date-aktualizatsii-prodazhi-v-lide.md)
  - **[Компоненты Управления сервисом](baza-znaniy/komponenty-upravleniya-servisom.md)**
    - [Добавление нового правила расчёта сроков в обращении](baza-znaniy/komponenty-upravleniya-servisom/dobavit-novoe-pravilo-rascheta-srokov-v-obrashchenii.md)
    - [Наполнение динамических очередей](baza-znaniy/komponenty-upravleniya-servisom/napolnenie-dinamicheskikh-ocheredey.md)
    - [Обращения](baza-znaniy/komponenty-upravleniya-servisom/obrashcheniya.md)
    - [Правила перерасчета срока реакции и разрешения обращения](baza-znaniy/komponenty-upravleniya-servisom/pravila-pererascheta-sroka-reaktsii-i-razresheniya-obrashcheniya.md)
  - **[Отчеты](baza-znaniy/otchety-nastroika.md)**
    - [Быстрые отчеты](baza-znaniy/otchety-nastroika/otcheti-fastreport.md)
    - [Отчеты Microsoft Word](baza-znaniy/otchety-nastroika/otchety-ms-word.md)
    - [Создание отчёта FastReport](baza-znaniy/otchety-nastroika/sozdat-otchet-fastreport.md)
    - [Создание отчёта FastReport с изображением](baza-znaniy/otchety-nastroika/sozdat-otchet-fastreport-s-izobrajeniem.md)
    - [Создание отчёта Microsoft Word с использованием базовых макросов](baza-znaniy/otchety-nastroika/sozdat-otchet-ms-word-s-ispolzovaniem-bazovykh-makrosov.md)
    - [Создание отчёта Microsoft Word с использованием пользовательских макросов](baza-znaniy/otchety-nastroika/sozdat-otchet-ms-word-s-ispolzovaniem-polzovatelskikh-makrosov.md)
  - **[Виджеты итогов](baza-znaniy/vidzhety-itogov/vidzhety-itogov.md)**
    - [Изменение логики расчёта в воронке продаж](baza-znaniy/vidzhety-itogov/izmenit-raschety-v-voronke-prodazh.md)
    - [Настройка дополнительной фильтрации для воронки](baza-znaniy/vidzhety-itogov/nastroit-dopolnitelnuyu-filtraciyu-dlya-voronki.md)
  - **[Хронология](baza-znaniy/khronologiya/khronologiya_razrabotka.md)**
    - [Пример использования базовой плитки](baza-znaniy/khronologiya/primer-ispolzovaniya-bazovoy-plitki.md)
    - [Хронология](baza-znaniy/khronologiya/khronologiya_razrabotka.md)
  - API для работы с файлами — см. [Серверная разработка](#серверная-разработка).

---

## 04. Справочник API (API Reference)

- [Библиотека .NET классов ядра платформы](baza-znaniy/biblioteka-net-klassov.md)
- [Описание классов DataService](baza-znaniy/opisanie-klassov-dataservice.md) (BatchQuery, DeleteQuery, InsertQuery, SelectQuery, UpdateQuery, Filters)
