---
title: "Настройка web-формы для создания пользовательского объекта"
description: "Тип лендинга, пакет, модель представления UsrAccountWebFormPage, SysModuleEdit, скрипт лендинга."
keywords: [лендинг, BaseGeneratedWebFormPageV2, LandingType, SysModuleEdit, createObjectFromLanding]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Лендинги"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/lendingi/nastroit-web-formu-dlya-sozdaniya-polzovatelskogo-obekta/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Лендинги***

[↑ К оглавлению](../../INDEX.md)

# Настройка web-формы для создания пользовательского объекта

> **Назначение:** создание типа лендинга для пользовательского объекта (например, контрагент): модель представления, связь с типом лендинга, скрипт для посадочной страницы.

**Пример:** создать контрагента BPMSoft с помощью web-формы лендинга.

  1. Создайте новый тип лендинга.


Перейдите в дизайнер системы ![Дизайнер системы](../../media/upload/clzdw8vgejg39c4cdqzdydjc0ijv604r.svg) и нажмите по ссылке «Справочники». Найдите справочник «Типы лендингов», добавьте в него запись с названием «Контрагент» и выберите из списка объект «Контрагент». 

Рисунок 1 — Создание нового типа лендинга 

![Рисунок 1 — Создание нового типа лендинга](../../media/upload/2z544uzuhze31u4bz93cz6s1dd9oczcv.png)  


  2. Создайте новый пакет.


Перейдите в дизайнер системы ![Дизайнер системы](../../media/upload/clzdw8vgejg39c4cdqzdydjc0ijv604r.svg) и откройте раздел «Управление конфигурацией». Нажмите кнопку ![Добавить пакет](../../media/upload/xxx5zietlj42e7wc5m41s7nuic51j6i4.svg) для создания нового пакета. Укажите имя пакета «AccountWebFormPackage» и нажмите кнопку «Создать и добавить зависимости». 

Рисунок 2 — Создание пакета 

![Рисунок 2 — Создание пакета.png](../../media/upload/z5jusobacu0x2oi4hg0xfjx69usdru5u.png)  


В свойствах пакета добавьте зависимость от пакета «WebForm». 

Рисунок 3 — Добавление зависимости пакета 

![Рисунок 3 — Добавление зависимости пакета.png](../../media/upload/fhmqsgvy6azuck1mv5b323qwra0f7icp.png)  


  3. Создайте модель представления.


В конфигурации приложения выберите созданный пакет и создайте «Модель представления страницы». 

Рисунок 4 — Создать модель представления страницы 

![Рисунок 4 — Создать модель представления страницы](../../media/upload/i4tw1en0nhy843i5uj1w3gvflzz7w4l6.png)  


В новом окне укажите код модуля – «UsrAccountWebFormPage», заголовок – «AccountWebFormPage». В качестве родительского объекта необходимо указать «Landing edit page (BaseGeneratedWebFormPageV2)». 

Рисунок 5 — Свойства клиентского модуля 

![Рисунок 5 — Свойства клиентского модуля](../../media/upload/qblvscku32yes8r0bepfze8hzxnmuxk9.png)  


Добавьте следующий код в модуль представления: 
      
      1. // UsrAccountWebFormPage — уникальное название схемы.
```javascript
define("UsrAccountWebFormPage", ["UsrAccountWebFormPageResources"],
    function() {
        return {
            methods: {
                getScriptTemplateFromResources: function() {
                    var scriptTemplate;
                    if (this.getIsFeatureEnabled("OutboundCampaign")) {
                        // AccountScriptTemplate — имя локализуемой строки.
                        scriptTemplate = this.get("Resources.Strings.AccountScriptTemplate");
                        } else {
                        scriptTemplate = this.get("Resources.Strings.ScriptTemplate");
                        }
                    
                    return scriptTemplate;
                    }
                },
            };
        }
    );
```

    
    

Рисунок 6 — Свойства локализуемой строки 

![Рисунок 6 — Свойства локализуемой строки](../../media/upload/sih1sljp4417dym1j3jogvvatw19srtm.png)  


  4. Свяжите новый тип лендинга с модулем представления.


Выполните следующий SQL-скрипт для создания новой записи в таблице «SysModuleEdit», предварительно заменив значения переменных скрипта на необходимые. 
      
      1. -- Переменные скрипта
        2. DECLARE @editPageName NVARCHAR(250) = N'UsrAccountWebFormPage'; -- Введите название клиентского модуля
        3. DECLARE @landingTypeName NVARCHAR(250) = N'Контрагент'; -- Введите название типа лендинга из справочника
        4. DECLARE @actionCaption NVARCHAR(250) = N'Форму создания контрагента'; -- Введите отображаемый текст кнопки на странице BPMSoft
        5.  
        6. -- Системные переменные
        7. DECLARE @generatedWebFormEntityUId UNIQUEIDENTIFIER = '41AE7D8D-BEC3-41DF-A6F0-2AB0D08B3967';
        8. DECLARE @cardSchemaUId UNIQUEIDENTIFIER = (SELECT TOP 1 UId
        9.    FROM   SysSchema
        10.    WHERE  NAME = @editPageName);
        11. DECLARE @pageCaption NVARCHAR(250) = (SELECT TOP 1 Caption
        12.    FROM   SysSchema
        13.    WHERE  NAME = @editPageName);
        14. DECLARE @sysModuleEntityId UNIQUEIDENTIFIER = (SELECT TOP 1 Id
        15.    FROM   SysModuleEntity
        16.    WHERE  SysEntitySchemaUId = @generatedWebFormEntityUId);
        17. DECLARE @landingTypeId UNIQUEIDENTIFIER = (SELECT TOP 1 id
        18.    FROM   LandingType
        19.    WHERE  NAME = @landingTypeName);
        20.  
        21. -- Добавить запись в SysModuleEdit
```sql
INSERT INTO SysModuleEdit
(Id,
    SysModuleEntityId,
    TypeColumnValue,
    UseModuleDetails,
    CardSchemaUId,
    ActionKindCaption,
    ActionKindName,
    PageCaption)
VALUES      (Newid(),
    @sysModuleEntityId,
    @landingTypeId,
    1,
    @cardSchemaUId,
    @actionCaption,
    @editPageName,
    @pageCaption)
```

    
    

После выполнения скрипта очистите кэш браузера и перейдите в раздел «Лендинги и web-формы». При нажатии на кнопку «Добавить» в списке отобразится кнопка с текстом «Форму создания контрагента», указанным в SQL-скрипте в переменной _@actionCaption_. 

Рисунок 7 — Кнопка добавления формы создания контрагента 

![Рисунок 7 — Кнопка добавления формы создания контрагента](../../media/upload/vojszv36kxho3r7kiuj2nydscd12vnx3.png)  


Однако, если мы попытаемся создать форму по этой кнопке, то увидим, что поле скрипта для добавления на посадочную страницу не заполнено. 

Рисунок 8 — Пустое поле скрипта 

![Рисунок 8 — Пустое поле скрипта](../../media/upload/cp701gs2dvkwhjewrgmrvaaqptbc7wxc.png)  


  5. Добавьте текст скрипта лендинга.


Добавление текста в поле скрипта необходимо произвести вручную с помощью SQL-скрипта ниже. В переменной _@editPageName_ укажите название клиентского модуля. 
      
      1. -- Введите название клиентского модуля
        2. DECLARE @editPageName NVARCHAR(250) = N'UsrAccountWebFormPage'; 
        3. -- Переменные для блока <script>
        4. DECLARE @scriptPrefix NVARCHAR(max) =
        5. N'<div style="font-family: &quot;Courier New&quot;, monospace; font-size: 10pt;">&lt;script&nbsp;src=&quot;https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js&quot;&gt;&lt;/script&gt;<br>&lt;script&nbsp;src=&quot;https://files.cloudbpm.ru/Delivery/js/track-cookies.js&quot;&gt;&lt;/script&gt;<br>&lt;script&nbsp;src=&quot;https://files.cloudbpm.ru/Delivery/js/create-object.js&quot;&gt;&lt;/script&gt;<br>&lt;script&gt;<br>/**<br>*&nbsp;Replace&nbsp;the&nbsp;&quot;<span style="color: #0c0cec;">css-selector</span>&quot;&nbsp;placeholders&nbsp;in&nbsp;the&nbsp;code&nbsp;below&nbsp;with&nbsp;the&nbsp;element&nbsp;selectors&nbsp;on&nbsp;your&nbsp;landing&nbsp;page.<br>*&nbsp;You&nbsp;can&nbsp;use&nbsp;#id&nbsp;or&nbsp;any&nbsp;other&nbsp;CSS&nbsp;selector&nbsp;that&nbsp;will&nbsp;define&nbsp;the&nbsp;input&nbsp;field&nbsp;explicitly.<br>*&nbsp;Example:&nbsp;&quot;Email&quot;:&nbsp;&quot;#MyEmailField&quot;.<br>*&nbsp;If&nbsp;you&nbsp;don&quot;t&nbsp;have&nbsp;a&nbsp;field&nbsp;from&nbsp;the&nbsp;list&nbsp;below&nbsp;placed&nbsp;on&nbsp;your&nbsp;landing,&nbsp;leave&nbsp;the&nbsp;placeholder&nbsp;or&nbsp;remove&nbsp;the&nbsp;line.<br>*/<br>var&nbsp;config&nbsp;=&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;fields:&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'
```sql
;
DECLARE @scriptDelimiter NVARCHAR(max) =
N'<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;';
DECLARE @scriptSuffix NVARCHAR(max) =
N'<br>&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;landingId:&nbsp;##landingId##,<br>&nbsp;&nbsp;&nbsp;&nbsp;serviceUrl:&nbsp;##serviceUrl##,<br>&nbsp;&nbsp;&nbsp;&nbsp;redirectUrl:&nbsp;##redirectUrl##<br>};<br>/**<br>*&nbsp;The&nbsp;function&nbsp;below&nbsp;creates&nbsp;a&nbsp;object&nbsp;from&nbsp;the&nbsp;submitted&nbsp;data.<br>*&nbsp;Bind&nbsp;this&nbsp;function&nbsp;call&nbsp;to&nbsp;the&nbsp;&quot;onSubmit&quot;&nbsp;event&nbsp;of&nbsp;the&nbsp;form&nbsp;or&nbsp;any&nbsp;other&nbsp;elements&nbsp;events.<br>*&nbsp;Example:&nbsp;&lt;form&nbsp;class=&quot;mainForm&quot;&nbsp;name=&quot;landingForm&quot;&nbsp;onSubmit=&quot;createObject();&nbsp;return&nbsp;false&quot;&gt;<br>*/<br>function&nbsp;createObject()&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;landing.createObjectFromLanding(config)<br>}<br>/**<br>*&nbsp;The&nbsp;function&nbsp;below&nbsp;inits&nbsp;landing&nbsp;page&nbsp;using&nbsp;URL&nbsp;parameters.<br>*/<br>function&nbsp;initLanding()&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;landing.initLanding(config)<br>}<br>jQuery(document).ready(initLanding)<br>&lt;/script&gt;</div>'
;

-- Переменные web-формы
DECLARE @scriptNameColumn NVARCHAR(max); 
DECLARE @scriptWebColumn NVARCHAR(max);

-- Переменная для результирующей строки
DECLARE @scriptResult NVARCHAR(max);


-- Добавление переменных формы в лендинг
SET @scriptNameColumn =
N'&quot;Name&quot;:&nbsp;&quot;<span style="color: #0c0cec;">css-selector</span>&quot;,&nbsp;//&nbsp;Name&nbsp;of&nbsp;a&nbsp;contact';
SET @scriptWebColumn =
N'&quot;Web&quot;:&nbsp;&quot;<span style="color: #0c0cec;">css-selector</span>&quot;,&nbsp;//&nbsp;Web';

-- Объединяем строки в итоговый вариант
SET @scriptResult = @scriptPrefix + @scriptNameColumn
+ @scriptDelimiter + @scriptWebColumn
+ @scriptSuffix;

-- Обновить запись скрипта лендинга
UPDATE SysLocalizableValue
SET    [Value] = @scriptResult
WHERE  [SysSchemaId] = (SELECT TOP 1 [Id]
    FROM   [SysSchema]
    WHERE  [Name] = @editPageName)
AND [Key] LIKE '%ScriptTemplate.Value'
```

    
    

Символы двойных кавычек и пробела необходимо заменить на экранированные: &quot; и &nbsp;. 

В блоке «Добавление переменных формы в лендинг» укажите поля формы. Новые переменные необходимо добавить в результирующую строку в блоке «Объединяем строки в итоговый вариант». 

После выполнения скрипта пересохраните схему представления для обновления ресурсов. 

Теперь при создании лендинга в BPMSoft текст скрипта будет отображаться корректно: 

Рисунок 9 — Скрипт для внедрения на посадочную страницу 

![Рисунок 9 — Скрипт для внедрения на посадочную страницу](../../media/upload/nox67qvweumtwn6qqsnjbee5nab7g6je.png)  


  6. Внедрите форму создания контрагента на посадочную страницу.


Создадим лендинг с названием «Контрагент Лендинг» и укажем домен сайта «localhost». 

Рисунок 10 — Новый лендинг 

![Рисунок 10 — Новый лендинг](../../media/upload/mbxst5y1ibn18c0yghkpfqpksniiq53f.png)  


Для примера развернем сайт с доменом localhost. См. [Связь лендинга с BPMSoft](../lendingi-i-veb-formy/sozdanie-i-nastroyka-lendinga.md). 

По этому адресу будет доступна страница index.html со следующим кодом: 
      
      1. <!DOCTYPE html>
        2. <html>
        3. 	<head>
        4. 		<meta charset="UTF-8">
        5. 		<!--ШАГ 2-->
        6. 		<!--Эту часть необходимо скопировать из поля ШАГ 2 страницы редактирования лендинга-->
        7. 		<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js"></script>
        8. 		<script src="https://files.cloudbpm.ru/Delivery/js/track-cookies.js"></script>
        9. 		<script src="https://files.cloudbpm.ru/Delivery/js/create-object.js"></script>
        10. 		<script>
        11. 			/**
        12. 				* Replace the "css-selector" placeholders in the code below with the element selectors on your landing page.
        13. 				* You can use #id or any other CSS selector that will define the input field explicitly.
        14. 				* Example: "Email": "#MyEmailField".
        15. 				* If you don't have a field from the list below placed on your landing, leave the placeholder or remove the line.
        16. 			*/
```javascript
var config = {
    fields: {
        "Name": "#name-field", // Name of a contact
        "Web": "#web-field", // Web
        },
    landingId: "17dc4f5a-9376-4ded-945e-78ffc2368e37",
    serviceUrl: "http://localhost/0/ServiceModel/GeneratedObjectWebFormService.svc/SaveWebFormObjectData",
    redirectUrl: "",
    onSuccess: function(response) {
        window.alert(response.resultMessage);
        },
    onError: function(response) {
        window.alert(response.resultMessage);
        }
    };
/**
* The function below creates a object from the submitted data.
* Bind this function call to the "onSubmit" event of the form or any other elements events.
* Example: <form class="mainForm" name="landingForm" onSubmit="createObject(); return false">
*/
function createObject() {
    landing.createObjectFromLanding(config)
    }
</script>
<!--ШАГ 2-->
</head>
<body>
<h1>Посадочная страница</h1>
<div>
<h2>Форма создания контрагента</h2>
<form class="mainForm" name="landingForm" onSubmit="createObject(); return false">
Имя контрагента:<br>
<input type="text" name="Name" id="name-field"><br>
Web-страница:<br>
<input type="text" name="Web" id="web-field"><br>
<input type="submit" value="Отправить">
</font>
</form>
</div>
</body>
</html>
```

    
    

Заполним web-форму на странице данными и нажмем на кнопку «Отправить». Появится сообщение об успешном сохранении данных. 

Рисунок 11 — Web-форма посадочной страницы 

![Рисунок 11 — Web-форма посадочной страницы](../../media/upload/oa4wi0ogwibtu1v0aks0nvojhtvl9d1k.png)  


Перейдем в раздел «Контрагенты» и убедимся, что контрагент «BPMSoft» был создан. 

Рисунок 12 — Созданный с помощью web-формы контрагент 

![Рисунок 12 — Созданный с помощью web-формы контрагент](../../media/upload/b5pcar258xo21rasjv0qkh938qt84tog.png)  


  7. (Опционально) Добавление лендинга в маркетинговую кампанию.


Пользовательский объект перед использованием в маркетинговой кампании необходимо зарегистрировать. 

Для этого перейдите в дизайнер системы ![Дизайнер системы](../../media/upload/clzdw8vgejg39c4cdqzdydjc0ijv604r.svg) и откройте раздел «Справочники». Найдите справочник «Настройки объекта для элемента кампании «Лендинг»», добавьте в него запись, как показано на Рисунке 13. 

Рисунок 13 — Запись объекта в справочнике 

![Рисунок 13 — Запись объекта в справочнике](../../media/upload/ozvm8yyljkbtqo7pqozqp3htbig55k7c.png)  


Перейдите на схему маркетинговой кампании. Перетащите элемент «Лендинг» на схему и укажите в параметре «С каким лендингом связать?» = «Контрагент Лендинг». 

Рисунок 14 — Использование лендинга в схеме кампании 

![Рисунок 14 — Использование лендинга в схеме кампании](../../media/upload/f095304q2s2q06tkiq21bfa5ilrqn7la.png)  


## Связанные темы

- [Web-to-Case](./web-to-case.md) — создание обращений с внешнего сайта.
- [Реализация обработчика для создания сущности с помощью web-формы](./realizovat-obrabotchik-dlya-sozdaniya-sushchnosti-s-pomoshchyu-web-formy.md) — IGeneratedWebFormPreProcessHandler.
