---
title: "Запустить бизнес-процесс через веб-сервис «ProcessEngineService»"
description: "Создание процессов UsrAddNewAccount и UsrGetAllAccounts, вызов по GET с параметрами."
keywords: [ProcessEngineService, Execute, UsrAddNewAccount, UsrGetAllAccounts]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Сервис запуска бизнес-процессов"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/servis-zapuska-biznes-protsessov/zapustit-biznes-protsess-cherez-veb-servis-processengineservice/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Сервис для запуска бизнес-процессов***

[↑ К оглавлению](../../INDEX.md)

# Запустить бизнес-процесс через веб-сервис «ProcessEngineService»

> **Назначение:** пример реализации бизнес-процессов (создание контрагента, получение списка контрагентов) и вызова их через ProcessEngineService.svc по HTTP GET.

**Пример:** реализовать бизнес-процессы для создания нового контрагента и вычитки всех контрагентов. Вызывать данные бизнес-процессы, используя веб-сервис «ProcessEngineService.svc»_ _._

## Создать бизнес-процесс создания нового контрагента

  1. В разделе «Управление конфигурацией» выберите или создайте пользовательский **пакет** для ведения разработки. См. [Создать пользовательский пакет](../rabota-s-paketami/sozdat-polzovatelskiy-paket.md).
  2. Откройте дизайнер системы при помощи кнопки ![Дизайнер системы.svg](../../media/upload/ib2wjyw1jlaezpxjb7j7xzi4k0u7p1gp.svg).
  3. В группе пунктов «Процессы» дизайнера системы выберите пункт «Библиотека процессов».
  4. Для открытия дизайнера процессов нажмите на кнопку «Добавить процесс». См. [Дизайнер процессов](../nastroyka-protsessov/dizayner-protsessov.md).
  5. В открывшемся дизайнере процессов заполните поля в пункте «Настройки» свойств процесса: 
     * «Заголовок» — «Создать нового контрагента»;
     * «Имя» — «UsrAddNewAccount».


Рисунок 1 — Настройки процесса 

![Рисунок 1 — Настройки процесса](../../media/upload/njn533ebzkzwlkyaj4pgr9w0ct35skii.png)


  6. На вкладке «Параметры» свойств процесса добавьте два строковых параметра для получения данных для заполнения полей нового контрагента при помощи кнопки «Добавить параметр»: 
     * Название контрагента: 
       * «Название» — «Название контрагента»;
       * «Код» — «UsrAccountName»;
       * «Тип данных» — «Строка (500 символов)»;
       * «Направление» — «Входящий».


Рисунок 2 — Свойства параметра «Название контрагента» 

_

![Рисунок 2 — Свойства параметра «Название контрагента»](../../media/upload/28zeslwjoyo0sd3djj8a5dh8gx45vrwh.png)  



_

    * Основной номер контрагента: 
      * «Название» — «Основной номер контрагента»;
      * «Код» — «UsrAccountPhone»;
      * «Тип данных» — «Строка (500 символов)»;
      * «Направление» — «Входящий».


Рисунок 3 — Свойства параметра «Основной номер контрагента»  


![Рисунок 3 — Свойства параметра «Основной номер контрагента»](../../media/upload/xn90ti8822uoejqh7kd3kmnv7iekxj1a.png)  



  7. Реализуйте задание-сценарий, содержащее код, создающий нового контрагента: 
     * Создайте элемент «Задание-сценарий» и добавите его на схему процесса;  


Рисунок 4 — Создать задание-сценарий 

![Рисунок 4 - Создать задание-сценарий](../../media/upload/vb10iwjvclrkquwg4z21smapfbckaolo.png)  



    * После добавления элемента на схему процесса нажмите «Задание-сценарий» для открытия окна редактирования его свойств и заполните следующие поля: 
      * «Название» — «Создать нового контрагента»;
      * ![....png](../../media/upload/3daz4x5nylg993b0pm7h0fn2uhzbcelo.png)→ «Подробный режим» → «Настройки» → «Имя» → «UsrAddNewAccountScriptTask».


    * В поле для ввода кода задания-сценария реализуйте логику добавления нового контрагента:  


UsrAddNewAccountScriptTask.cs 
      
      1. // Создание экземпляра схемы объекта Контрагент. 
```javascript
var schema = UserConnection.EntitySchemaManager.GetInstanceByName("Account");
// Создание экземпляра нового объекта. 
var entity = schema.CreateEntity(UserConnection);
// Установка значений по умолчанию для колонок объекта. 
entity.SetDefColumnValues();
var accountName = Get<string>("UsrAccountName");
var accountPhone = Get<string>("UsrAccountPhone");
// Установка значения колонки Name из параметра процесса. 
entity.SetColumnValue("Name", accountName);
// Установка значения колонки Phone из параметра процесса. 
entity.SetColumnValue("Phone", accountPhone);
// Сохранение нового контакта. 
entity.Save();
return true;
```

    
    


Рисунок 5 — Свойства задания-сценария «Создать нового контрагента» 

![Рисунок 5 — Свойства задания-сценария «Создать нового контрагента»](../../media/upload/drrdg5e8hyzpy3rvr6rj731st01tetoc.png)


  8. Примените изменения, внесенные в бизнес-процесс, при помощи кнопки «Сохранить».


## Создать бизнес-процесс получения списка контрагентов

  1. В разделе «Управление конфигурацией» выберите или создайте пользовательский **пакет** для ведения разработки. См. [Создать пользовательский пакет](../rabota-s-paketami/sozdat-polzovatelskiy-paket.md).
  2. Откройте дизайнер системы при помощи кнопки ![Дизайнер системы.svg](../../media/upload/clzdw8vgejg39c4cdqzdydjc0ijv604r.svg).
  3. В группе пунктов дизайнера системы «Процессы» выберите пункт «Библиотека процессов».
  4. Для открытия дизайнера процессов нажмите на кнопку «Добавить процесс». См. [Дизайнер процессов](../nastroyka-protsessov/dizayner-protsessov.md).
  5. В открывшемся дизайнере процессов заполните поля в пункте «Настройки» свойств процесса: 
     * «Заголовок» — «Получить список всех контрагентов»;
     * «Имя» — «UsrGetAllAccounts».


Рисунок 6 — Настройки процесса 

_

![Рисунок 6 - Настройки процесса](../../media/upload/xvf5y0yyku8apif0cblt1c0at7ihd7g9.png)  



_

  6. Добавьте параметр, который будет хранить список всех контрагентов в JSON формате: 
     * «Название» — «Список всех контрагентов»;
     * «Код» — «UsrAllAccountsList»;
     * «Тип данных» — «Строка неограниченной длины»;
     * «Направление» — «Исходящий».


Рисунок 7 — Свойства параметра «Список всех контрагентов» 

_

![Рисунок 7 - Свойства параметра «Список всех контрагентов»](../../media/upload/c7qrz8m4quqnqmyhhvda7ck69jg4f8t3.png)  



_

  7. Реализуйте задание-сценарий, содержащее код, заполняющий параметр «UsrAllAccountsList» информацией о контрагентах: 
     * Создайте элемент «Задание-сценарий» и добавите его на схему процесса;  


Рисунок 8 — Создать задание-сценарий

![Рисунок 8 - Создать задание-сценарий](../../media/upload/vb10iwjvclrkquwg4z21smapfbckaolo.png)  



  * После добавления элемента на схему процесса нажмите «Задание-сценарий» для открытия окна редактирования его свойств и заполните следующие поля: 
    * «Название» — «Заполнить список всех контрагентов».
    * ![....png](../../media/upload/3daz4x5nylg993b0pm7h0fn2uhzbcelo.png)→ «Подробный режим» → «Настройки» → «Имя» → «UsrGetAllAccountsScriptTask».


  * В поле для ввода кода задания-сценария реализуйте логику заполнения параметра списком всех контрагентов в формате JSON:  


UsrGetAllAccountsScriptTask.cs 
      
      1. // Создание экземпляра EntitySchemaQuery. 
        2. EntitySchemaQuery query = new EntitySchemaQuery(UserConnection.EntitySchemaManager, "Account");
        3. // Признак для обязательного выбора первичной колонки Id. 
        4. query.PrimaryQueryColumn.IsAlwaysSelect = true;
        5. // Добавление в запрос колонок. 
```javascript
query.AddColumn("Name");
query.AddColumn("Phone");
// Получение результирующей коллекции. 
var entities = query.GetEntityCollection(UserConnection);
// Формирование списка контрагентов для сериализации в JSON. 
List<object> accounts = new List<object>();
foreach (var item in entities)
{
    var account = new
    {
        Id = item.GetTypedColumnValue<Guid>("Id"),
        Name = item.GetTypedColumnValue<string>("Name"),
        Phone = item.GetTypedColumnValue<string>("Phone")
        };
    accounts.Add(account);
    }
// Сохранение сериализованной в JSON коллекции контрагентов в параметр UsrAllAccountsList. 
var accountList = JsonConvert.SerializeObject(accounts);
Set("UsrAllAccountsList", accountList);
return true;
```

    
    

Рисунок 9 — Свойства задания-сценария «Заполнить список всех контрагентов» 

![Рисунок 9 — Свойства задания-сценария «Заполнить список всех контрагентов».png](../../media/upload/ns1edo62h616oa44kefco79gj7rt5wda.png)


  * Примените изменения внесенные в бизнес-процесс при помощи кнопки «Сохранить».  


## Демонстрация выполнения примера

### Запуск процесса «Создать нового контрагента»

В адресной строке браузера выполните GET-запрос к сервису «ProcessEngineService.svc» посредством открытия страницы со следующим URL-адресом: 

[https://localhost/ServiceModel/ProcessEngineService.svc/UsrAddNewAccount/Execute?UsrAccountName=](https://localhost/ServiceModel/ProcessEngineService.svc/UsrAddNewAccount/Execute?UsrAccountName=New)Новый контрагент&UsrAccountPhone=8 999 999 99 99  


После выполнения запроса в BPMSoft будет создан новый контрагент с заполненными полями «Название» — «Новый контрагент» и «Основной телефон» — «8 999 999 99 99». 

Рисунок 10 — Создание нового контрагента 

![Рисунок 10 — Создание нового контрагента.png](../../media/upload/k6m0vqr913g5ges93hoeyysud1qdvjy2.png)


При обновлении или повторной загрузке страницы по этому URL будут создаваться контрагенты с такими же полями «Название» и «Основной телефон» без ограничений на дублирование. 

### Запуск процесса «Получить список всех контрагентов»

В адресной строке браузера выполните GET-запрос к сервису «ProcessEngineService.svc» посредством открытия страницы со следующим URL-адресом: 

<https://localhost/ServiceModel/ProcessEngineService.svc/UsrGetAllAccounts/Execute?ResultParameterName=UsrAllAccountsList>  


После выполнения запроса в BPMSoft на открывшейся странице будет выведен список всех контрагентов в формате JSON. 

Рисунок 11 — Получение списка контрагентов 

![Рисунок 11 — Получение списка контрагентов.png](../../media/upload/r0r2962h34khil0mb9h2x5gva18trm2a.png)  



## Связанные темы

- [Создание пользовательского пакета](../rabota-s-paketami/sozdat-polzovatelskiy-paket.md) — пакеты для разработки.
- [Дизайнер процессов](../nastroyka-protsessov/dizayner-protsessov.md) — создание процессов.
