---
title: "Скрытие области ленты в едином окне"
description: "Скрытие области ленты в разделе «Единое окно» (Agent Desktop) путём замещения схемы страницы."
keywords: [единое окно, Agent Desktop, лента, OperatorSingleWindowPage, ESNFeedModule]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Коммуникационная панель"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/kommunikatsionnaya-panel/skryt-oblast-lenty-v-edinom-okne/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Коммуникационная панель***

[↑ К оглавлению](../../INDEX.md)

# Скрытие области ленты в едином окне

> **Назначение:** скрытие области ленты в разделе «Единое окно» (Agent Desktop) путём замещения схемы страницы и удаления контейнера ленты из загружаемых модулей.

**Единое окно** (Agent Desktop) — инструмент в продуктах «Управление сервисом», раздел рабочего места «Контакт-центр» для приёма и обработки обращений с различных каналов, звонков и элементов очереди. Единое окно отображает обращения, назначенные на сотрудника по настройкам очереди. 

Рисунок 1 — «Единое окно» с контейнером ленты 

![Рисунок 1 — «Единое окно» с контейнером ленты](../../media/upload/z0xw1di48swnlpzpqmff3fmvq46pmu7z.png)  


Для того чтобы скрыть область ленты: 

  1. В пользовательском пакете создать новую схему замещающей модели представления с родительским объектом **Страница единого окна оператора** (Agent desktop page). См. [Клиентская схема](../skhemy/klientskaya-skhema.md);


Рисунок 2 — Свойства новой замещающей схемы 

![Рисунок 2 — Свойства новой замещающей схемы](../../media/upload/of6v7274o79mbqbxjki5d79m76hyqdgy.png)

  2. В созданную схему добавить следующий код:

// Контекст: удаление контейнера ленты из единого окна и отключение загрузки ESNFeedModule.
// Результат: область ленты в едином окне скрыта.

```javascript
define("OperatorSingleWindowPage", [],
    function() {
        return {
            methods: {
                // Замещение базового метода для исключения из состава загружаемых модулей модуля ленты ENSFeedModule.
                loadContent: function() {
                    // Т.к. контейнер centerContainer удален, то модуль ESNFeedModule загружать не нужно.
                    //this.loadModule("ESNFeedModule", "centerContainer");
                    this.loadModule("SectionDashboardsModule", "rightContainer");
                    this.loadModule("OperatorQueuesModule", "leftContainer");
                    }
                },
            diff: /**SCHEMA_DIFF*/[
                // Контейнер, который необходимо удалить для скрытия ленты
                {
                    "operation": "remove",
                    "name": "centerContainer"
                    }
                ]/**SCHEMA_DIFF*/
            };
        }
    );
```

    
    

  3. Сохраните схему;
  4. Обновите страницу с очисткой кэша.


В результате область ленты скрыта из единого окна. 

Рисунок 3 — Раздел «Единое окно» (Agent Desktop) 

![Рисунок 3 — Раздел «Единое окно» \(Agent Desktop\)](../../media/upload/bjkt716frifzae1qufna9jwzq36sfcrd.png)  


## Ресурсы

[Пакет с выполненным примером](https://educloud.omnichannel.ru/s/egLmEdqHFF7BAkP/download)

## Связанные темы

- [Коммуникационная панель](kommunikatsionnaya-panel-elementy-interfeysa.md) — обзор панели.
- [Добавить всплывающую кнопку для сообщений](dobavit-vsplyvayushchuyu-knopku-dlya-soobshcheniy.md) — кастомизация панели.
