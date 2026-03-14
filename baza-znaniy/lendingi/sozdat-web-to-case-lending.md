---
title: "Создание Web-to-Case лендинга"
description: "Создание лендинга в разделе «Лендинги и web-формы», настройка полей, конфигурационный объект config, размещение страницы."
keywords: [лендинг, Web-to-Case, createObject, config, landingId, serviceUrl]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Лендинги"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/lendingi/sozdat-web-to-case-lending/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Лендинги***

[↑ К оглавлению](../../INDEX.md)

# Создание Web-to-Case лендинга

> **Назначение:** пошаговое создание записи лендинга и HTML-страницы с формой для регистрации обращений, настройка config и размещение на сайте.

Для создания новой записи лендинга нужно перейти в раздел «Лендинги и web-формы», нажать кнопку «Добавить» и в выпадающем списке выбрать нужный тип лендинга (Рисунок 1). Рассмотрим пример создания обращения.  


Рисунок 1 — Добавить лендинг 

![](../../media/upload/x1qxu8muasencldm6pw56qyrdgvgggw2.png)  


На странице необходимо заполнить поля (Рисунок 2): 

  1. «Название» — это заголовок лендинга в системе.
  2. «Домены сайта» — здесь указывается URL посадочной страницы.
  3. «Состояние» — это текущее состояние лендинга.
  4. «Адрес перехода» — это URL страницы, на которую клиент будет перенаправлен после регистрации на посадочной странице.


Рисунок 2 — Обязательные поля лендинга 

![](../../media/upload/jbi2v58e6bsur5pt6nuewodsf0ptdn02.png)  


Для создания веб-страницы для лендинга, необходимо воспользоваться любым текстовым редактором и создать HTML-страницу. В скрипт страницы необходимо скопировать код из «Шаг 2» со страницы создания лендинга. 

Скрипт включает в себя конфигурационный объект config, который содержит следующие свойства: 

  1. «fields» — это объект, который содержит свойства. Значения этих свойств должны совпадать с селекторами атрибутов «id» соответствующих полей формы.
  2. «landingId» — содержит идентификатор лендинга в базе данных.
  3. «serviceUrl» — содержит URL службы, на который будут отправляться данные формы.
  4. «redirectUrl» — содержит URL-адрес, на который пользователь будет перенаправлен после успешной отправки данных формы. Этот URL-адрес берется из поля «Адрес перехода» лендинга.
  5. «onSuccess» — необязательное свойство, которое содержит функцию-обработчик успешного создания обращения.
  6. «onError» — необязательное свойство, которое содержит функцию-обработчик ошибки при создании обращения.


Конфигурационный объект config передается в качестве аргумента функции createObject(), которая должна выполняться при отправке формы. 

Чтобы функция createObject() была вызвана при отправке формы, в тег формы HTML-страницы лендинга необходимо добавить атрибут onSubmit="createObject(); return false". 

Пример шага 2: 
      
      1. <!DOCTYPE html>
        2. <html>
        3. <head>
        4.     <meta charset="UTF-8">
        5.     <!--ШАГ 2-->
        6.     <!--Эту часть необходимо скопировать из поля ШАГ 2 страницы редактирования лендинга-->
        7. 	<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js"></script>
        8. 	<script src="https://files.cloudbpm.ru/Delivery/js/track-cookies.js"></script>
        9. 	<script src="https://files.cloudbpm.ru/Delivery/js/create-object.js"></script>
        10.     <script>
        11.         /**
        12.          * Replace the "css-selector" placeholders in the code below with the element selectors on your landing page.
        13.          * You can use #id or any other CSS selector that will define the input field explicitly.
        14.          * Example: "Email": "#MyEmailField".
        15.          * If you don't have a field from the list below placed on your landing, leave the placeholder or remove the line.
        16.          */
```javascript
var config = {
    fields: {
        "Subject": "#subject-field", // Case subject
        "Email": "#email-field", // Visitor's email
        "Name": "#name-field", // Visitor's name code
        "Phone": "#phone-field", // Visitor's phone number
        },
    landingId: "631d7fbd-0a6d-449b-a188-c55078a19c11",
    serviceUrl: "http://localhost/0/ServiceModel/GeneratedObjectWebFormService.svc/SaveWebFormObjectData",
    redirectUrl: "http://bpmsoft.ru",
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
<h1>Landing web-page</h1>
<div>
<h2>Case form</h2>
<form class="mainForm" name="landingForm" onSubmit="createObject(); return false">
Subject:<br>
<input type="text" name="subject" id="subject-field"><br>
Email:<br>
<input type="text" name="Email" id="email-field"><br>
Name:<br>
<input type="text" name="Name" id="name-field"><br>
Phone:<br>
<input type="text" name="Phone" id="phone-field"><br><br>
<input type="submit" value="Submit">
</font>
</form>
</div>
</body>
</html>
```

    
    

## Разместить Web-страницу на сайт

Разместим код из примера шага 2 в HTML-файл и откроем его с помощью браузера: 

Рисунок 3 — HTML-страница с ошибкой вызова 

![HTML-файл](../../media/upload/ni2cjuy3gc1f6p0korxads5pp2hsku23.png)  


Ошибка возникает из-за несоответствия адреса страницы с указанным в лендинге доменом. Обработка ошибки реализована в методе «onError». 

Запустим сайт с доменом localhost, который указан в лендинге: 

Для запуска лендинга необходимо развернуть его, воспользовавшись соответствующими веб-серверами, такими как, например, IIS. 

Рисунок 4 — Корректная работа web-формы 

![Сайт с лендингом](../../media/upload/vtvqzxngr8ltj2u0b217a54qh5cu88x1.png)  


  


Перейдем в BPMSoft для проверки создания обращения: 

Рисунок 5 — Новое обращение, созданное с помощью лендинга 

![Обращение](../../media/upload/cl4c33lq06y7i565jqp07awr43381ali.png)  


## Связанные темы

- [Web-to-Case](./web-to-case.md) — возможности и логика Web-to-Case.
