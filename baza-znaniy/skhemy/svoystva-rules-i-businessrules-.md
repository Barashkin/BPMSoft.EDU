---
title: "Бизнес-правила в клиентской схеме"
description: "Свойства rules, businessRules и businessRulesMultiplyActions: типы правил, условия, фильтрация, приоритеты."
keywords: [бизнес-правила, rules, businessRules, BusinessRuleModule, BINDPARAMETER, FILTRATION]
platform_version: "1.9"
last_updated: "2026-03-13"
level: medium
section: "Схемы"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/skhemy/svoystva-rules-i-businessrules-/?version=1.9"
indexed_for_agents: true
---
*[База знаний](../../INDEX.md) \| **Схемы***

[↑ К оглавлению](../../INDEX.md)

# Бизнес-правила в клиентской схеме

> **Назначение:** бизнес-правила позволяют менять поведение визуальных компонентов (поля, вкладки, группы): видимость, доступность, обязательность, фильтрация, заполнение. Реализация в свойствах rules, businessRules и businessRulesMultiplyActions.

Бизнес-правила — механизмы, которые дают возможность изменять поведение визуальных компонентов на странице или в деталях, например, полей, вкладок или групп полей. Их реализация представлена в свойствах: 

  * **rules** — содержит бизнес-правила, созданные или измененные разработчиком в редакторе кода в клиентской схеме;
  * **businessRules** — содержит бизнес-правила, созданные или измененные с помощью мастера разделов или мастера деталей при добавлении базовых бизнес-правил;
  * **businessRulesMultiplyActions** — содержит бизнес-правила, созданные или измененные с помощью мастера разделов или мастера деталей при добавлении продвинутых бизнес-правил.


## Функции бизнес правил

Основные функции бизнес-правил включают: 

  * Скрытие или отображение полей;
  * Блокировку или разблокировку полей для редактирования;
  * Установку полей как обязательных или необязательных;
  * Фильтрацию полей на основе значений, выбранных в других полях;
  * Заполнение полей значениями.


Реализация бизнес-правил из блока «rules» находится в модуле **BusinessRuleModule**. Чтобы использовать эту функциональность, достаточно добавить **BusinessRuleModule** в список зависимостей. Для правил, созданных из мастера раздела, подключение модуля не имеет значения. 

Пример 
      
```javascript
define("CustomPageModule", ["BusinessRuleModule"],
    function(BusinessRuleModule) {
        return {
            // Реализация клиентского модуля.
            };
        });
```

    
    

## Особенности бизнес-правил

Объявление бизнес-правил: 

  * Описание бизнес-правил находится в свойстве схемы «rules»;
  * Каждое бизнес-правило должно иметь имя;
  * Опции бизнес-правил указываются в конфигурации.


Бизнес-правила, содержащиеся в «businessRules», имеют следующие особенности: 

  * Они создаются в мастерах разделов или деталей;
  * При создании нового бизнес-правила, мастер раздела или детали создает имя и добавляет правило в клиентскую схему модели;
  * BPMSoft не использует перечисления «BusinessRuleModule» при описании сгенерированных бизнес-правил;
  * Комментарии маркера /**SCHEMA_BUSINESS_RULES*/ обязательны, поскольку они необходимы для работы мастеров;
  * При выполнении они имеют повышенный приоритет перед правилами, определенными в свойстве «rules»;
  * Когда бизнес-правило отключено, BPMSoft устанавливает для свойства «enabled» объекта конфигурации значение «false»;
  * Объект конфигурации остается в клиентской схеме модели просмотра страниц записей даже после удаление соответствующего правила, но BPMSoft устанавливает для свойства «remove» значение «true».


Бизнес-правила, содержащиеся в «businessRulesMultiplyActions», имеют следующие особенности: 

  * Они создаются в мастерах разделов или деталей при добавлении продвинутых бизнес-правил;
  * При создании нового продвинутого бизнес-правила можно указать его заголовок. Если заголовок не задан, он будет сгенерирован автоматически;
  * После создания продвинутого бизнес-правила оно будет добавлено в клиентскую схему модели;
  * В исходном коде страницы, на которой нет ни одного продвинутого бизнес-правила, свойство businessRulesMultiplyActions выглядит следующим образом:  
businessRulesMultiplyActions: /**SCHEMA_ANGULAR_BUSINESS_RULES*/{}/**SCHEMA_ANGULAR_BUSINESS_RULES*/,
  * Комментарии маркера /**SCHEMA_ANGULAR_BUSINESS_RULES*/ обязательны, поскольку они необходимы для работы мастеров;
  * При выполнении они имеют повышенный приоритет перед правилами, определенными в свойстве «rules»;
  * Когда бизнес-правило отключено, BPMSoft устанавливает для свойства «enabled» объекта конфигурации значение «false»;
  * Объект конфигурации остается в клиентской схеме модели просмотра страниц записей даже после удаления соответствующего правила, но BPMSoft устанавливает для свойства «removed» значение «true».


## Редактирование бизнес-правила

### Редактирование базового бизнес-правила

Когда мастер изменяет бизнес-правило, созданное вручную, объект конфигурации в «rules» модели просмотра страницы записи остается прежним. Однако новая версия объекта конфигурации правила с одинаковым именем создается и добавляется в свойство «businessRules». 

В дальнейшем все изменения бизнес-правила необходимо делать в свойстве «businessRules». Любые изменения, внесенные в это бизнес-правило в свойстве «rules», не окажут никакого влияния на BPMSoft. 

### Редактирование продвинутого бизнес-правила

Редактирование исходного кода бизнес-правил доступно только в мастере продвинутых бизнес-правил. 

Для открытия редактора исходного кода бизнес-правила в правом верхнем углу мастера необходимо нажать на кнопку ![icon.png](../../media/upload/2yuh1uewkc7iiavr3i3b94oxc0lwxswo.png) . 

Рисунок 1 — Открытие редактора кода бизнес-правил 

![Рисунок 1 — Открытие редактора кода бизнес-правил](../../media/upload/17c69wihgihpqxusql4p51b2ddjmgz9q.png)

После нажатия кнопки откроется вкладка с кодом бизнес-правила, разделенная на две области: слева отображается код условий и группы условий, а справа — код действий. 

Рисунок 2 — Вкладка с кодом бизнес-правила 

![Рисунок 2 — Вкладка с кодом бизнес-правила](../../media/upload/dt02z56mfkvpu3555t0ogy1ur0df7q4c.png)

При редактировании области с элементами бизнес-правил изменения автоматически синхронизируются с соответствующей колонкой элемента в исходном коде. 

Аналогично, при внесении изменений в код внутри колонок обновления мгновенно отражаются в области с элементами бизнес-правил. 

Программный код, связанный с данным элементом, сохраняется в свойстве businessRulesMultiplyActions в исходном коде страницы при сохранении изменений в Мастере страницы. 

## Свойства бизнес-правил

### Основные свойства

#### «ruleType»

Определяет тип правила, которое будет применено к полю. Может принимать значения перечисления «BusinessRuleModule.enums.RuleType»: 

  * «BINDPARAMETER» — применяется для изменения видимости, прав или других свойств поля с учетом значения, указанного в другом поле;
  * «FILTRATION» — применяется для фильтрации значений поля с учетом значения, указанного в других полях;
  * «DISABLED» — бизнес-правило отключено;
  * «POPULATE_ATTRIBUTE» — применяется для заполнения поля указанным значением по условию.


#### «property»

Определяет свойство, изменяемое при типе правила «BINDPARAMETER». Может принимать значения перечисления **BusinessRuleModule.enums.Property** : 

  * «VISIBLE» — видимость поля;
  * «ENABLED» — доступность поля;
  * «REQUIRED» — обязательность поля к заполнению;
  * «READONLY» — доступность поля только для чтения.


#### «Conditions»

Определяет условия для типа правила «BINDPARAMETER». Может принимать значения: 

  * «leftExpression» — выражение левой части условия. Конфигурационный объект, который содержит в себе несколько свойств: 
    * «type». Определяет тип выражение. Может принимать значения перечисления «BusinessRuleModule.enums.ValueType»: 
      * «CONSTANT» — константа;
      * «ATTRIBUTE» — значение поля модели представления;
      * «SYSSETTING» — системная настройка;
      * «SYSVALUE» — системное значение из «BPMsoft.core.enums.SystemValueType»;
      * «CARDSTATE» — состояние карточки;
      * «PARAMETER» — параметр;
      * «FORMULA» — формула.
    * «attribute» — название;
    * «attributePath» — путь к колонке для сравнения;
    * «value» — значение выражения.
  * «comparisonType» — тип сравнения, принимает значение из перечисления **BPMSoft.core.enums.ComparisonType** ;
  * «rightExpression» — выражение правой части условия.


#### «logical»

Определяет способ объединения условий для бизнес-правил типа «BINDPARAMETER». Может принимать значения из перечисления **BPMSoft.LogicalOperatorType**. 

#### «autocomplete»

Определяет использование обратной фильтрации для бизнес-правил типа «FILTRATION». 

#### «autoClean»

Определяет использование автоочистки значения фильтруемого поля при изменении поля, на основе которого происходит фильтрация. 

#### «baseAttributePatch»

Определяет путь к колонке справочника для фильтрации. Для построения пути используются методы аналогичные **EntitySchemaQuery**. 

#### «comparisonType»

Определяет тип сравнения для бизнес-правил типа «FILTRATION», принимает значения из перечисления **BPMSoft.ComparisonType**. 

#### «type»

Определяет тип значения, используемый для сравнения с **baseAttributePatch**. Может принимать значения из перечисления **BusinessRuleModule.enums.ValueType**. 

#### «attribute»

Определяет имя колонки модели представления для бизнес-правил типа «FILTRATION». Записывается в том случае, если указан тип значения «type» = «ATTRIBUTE». 

#### «attributePath»

Определяет путь к колонке схемы объекта для фильтрации. Для построения пути используются методы аналогичные **EntitySchemaQuery**. 

#### «value»

Определяет значение для фильтрации. 

#### «uId»

Идентификатор, задающийся только для правил, определенных в свойстве «businessRules». 

#### «enabled»

Определяет используется ли правило, определенное в свойстве «businessRules». 

#### «removed»

Признак удаление правил, определенных в свойстве «businessRules». 

#### «invalid»

Признак корректности правил, определенных в свойстве «businessRules». 

### Дополнительные свойства для продвинутого бизнес-правила

#### Поля для левого и правого выражения

В продвинутом редакторе бизнес-правил для полей **leftExpression** и **rightExpression** добавлены следующие параметры: 

  * «expressionType» — расширенный тип выражения, используемый при построении бизнес-правил. Значение данного параметра расширяет значение поля «type» в соответствии с сопоставлениями, приведёнными в таблице 1;
  * «metaPath» — путь к связанной колонке в виде последовательности uId, разделенных точкой. Используется для загрузки данных о связанной колонке в редакторе;
  * «entitySchemaName» — имя схемы, которой соответствует выбранный в выражении справочник (например, «Contact»). Указывается только в том случае, если значение поля dataValueType равно 10 (Справочник). В иных случаях параметр не должен быть указан;
  * «dataModelName» — имя источника данных, которому принадлежит связанная колонка (например, «Contact1»).


Поле «attribute» должно содержать имя источника данных, если он используется в условии источника данных (например, «Contact1.CreatedBy»). Для действий бизнес-правила, использующих источник данных, это требование применяется к полю «columnName», а не «attribute». 

#### Поле «type» и «expressionType»

В контексте условий поле type может принимать значения из перечисления BusinessRuleModule.enums.ValueType (в скобках указано сериализованное значение): 

  * **CONSTANT (0)** — константа;
  * **ATTRIBUTE (1)** — значение поля модели представления;
  * **SYSSETTING (2)** — системная настройка;
  * **SYSVALUE (3)** — системная переменная (список системных переменных описан в BPMsoft.core.enums.SystemValueType);
  * **PARAMETER (5)** — параметр.


**_Примечание._**_BPMSoft.core.enums.SystemValueType представляет собой список названий доступных системных переменных и не является источником информации о их содержании или значениях._

Поле expressionType, также в контексте условий, может принимать значения из перечисления BPMSoft.ExpressionEnums.ExpressionType (в скобках указано сериализованное значение): 

  * **CONSTANT (ConstantBusinessRuleExpression)** — константа;
  * **ATTRIBUTE (AttributeBusinessRuleExpression)** — атрибут;
  * **SYSSETTING (SysSettingBusinessRuleExpression)** — системная настройка;
  * **SYSVALUE (SysValueBusinessRuleExpression)** — системная переменная (список системных переменных описан в BPMsoft.core.enums.SystemValueType);
  * **COLUMN (ColumnBusinessRuleExpression)** — поле;
  * **PARAMETER (ParameterBusinessRuleExpression)** — параметр;
  * **DATASOURCE (DataSourceBusinessRuleExpression)** — источник данных.


Поле expressionType соответствует полю type следующим образом: 

Таблица 1 — Сопоставление значений для expressionType и type 

Для expressionType  |  Для type   
---|---  
BPMSoft.ExpressionEnums.ExpressionType.CONSTANT  |  BusinessRuleModule.enums.ValueType.CONSTANT   
BPMSoft.ExpressionEnums.ExpressionType.ATTRIBUTE  |  BusinessRuleModule.enums.ValueType.ATTRIBUTE   
BPMSoft.ExpressionEnums.ExpressionType.SYSSETTING  |  BusinessRuleModule.enums.ValueType.SYSSETTING   
BPMSoft.ExpressionEnums.ExpressionType.SYSVALUE  |  BusinessRuleModule.enums.ValueType.SYSVALUE   
BPMSoft.ExpressionEnums.ExpressionType.COLUMN  |  BusinessRuleModule.enums.ValueType.ATTRIBUTE   
BPMSoft.ExpressionEnums.ExpressionType.PARAMETER  |  BusinessRuleModule.enums.ValueType.PARAMETER   
BPMSoft.ExpressionEnums.ExpressionType.DATASOURCE  |  BusinessRuleModule.enums.ValueType.ATTRIBUTE   
  
Наличие полей в выражении определяется значениями параметров type и expressionType. Если expressionType не поддерживается, для определения доступных полей используется type. 

Таблица 2 — Сопоставление полей в expressionType и type 

Имя поля  |  Для type  |  Для expressionType   
---|---|---  
type  |  Все  |  Все   
dataValueType  |  Все  |  Все   
attribute  |  ATTRIBUTE, PARAMETER  |  ATTRIBUTE, PARAMETER, COLUMN, DATASOURCE   
attributePath  |  ATTRIBUTE  |  COLUMN, DATASOURCE   
value  |  CONSTANT, SYSVALUE, SYSSETTING  |  CONSTANT, SYSVALUE, SYSSETTING   
expressionType  |  Все  |  Все   
metaPath*  |  ATTRIBUTE  |  COLUMN, DATASOURCE   
entitySchemaName*  |  Все с dataValueType = 10 (Справочник)  |  Все с dataValueType = 10 (Справочник)   
dataModelName*  |  ATTRIBUTE  |  DATASOURCE   
  
Примечания: 

  * Поля, отмеченные звездочкой (*), используются только в бизнес-правилах, созданных в продвинутом редакторе (businessRulesMultiplyActions);
  * Поле entitySchemaName присутствует только у выражений с dataValueType = 10 (тип справочник);
  * Поле attributePath является необязательным и может отсутствовать, если значение не указано.


_**_Примечание._** Для базовых бизнес-правил можно не указывать значение для поля «dataValueType», если используются типы «Поле», «Параметр», «Источник данных», «Атрибут»._

#### Поле «operandType»

Поле operandType принимает значения из перечисления BPMSoft.ComparisonType (в скобках указано сериализованное значение): 

  * **IS_NULL (1)** — заполнено;
  * **IS_NOT_NULL (2)** — не заполнено;
  * **EQUAL (3)** — равно;
  * **NOT_EQUAL (4)** — не равно;
  * **LESS (5)** — меньше;
  * **GREATER (7)** — больше.


Особенности использования операторов: 

  1. Для операторов сравнения «Заполнено» (IS_NULL) и «Не заполнено» (IS_NOT_NULL) правое выражение не должно быть указано.
  2. Операторы «Заполнено» (IS_NULL) и «Не заполнено» (IS_NOT_NULL) недоступны для выражений с типами CONSTANT (константа) и SYSVALUE (системная переменная).


#### Поле «expressionColumnType»

Для типов действий «Показать элемент на странице», «Сделать поле обязательным», «Сделать поле редактируемым» предусмотрено поле «expressionColumnType», которое может принимать следующие значения: 

  * **ConstantBusinessRuleExpression** — константное значение;
  * **AttributeBusinessRuleExpression** — атрибут;
  * **SysSettingBusinessRuleExpression** — системная настройка;
  * **SysValueBusinessRuleExpression** — системная переменная;
  * **ColumnBusinessRuleExpression** — поле;
  * **ColumnBusinessRuleExpression** — параметр (только для преднастроенной страницы);
  * **DetailBusinessRuleExpression** — деталь;
  * **ModuleBusinessRuleExpression** — модуль;
  * **GroupBusinessRuleExpression** — группа полей;
  * **TabBusinessRuleExpression** — вкладка;
  * **DataSourceBusinessRuleExpression** — источник данных (только для преднастроенной страницы).


Для типа действия «Добавлять фильтр значений в поле» предусмотрены следующие поля: 

  * **rightExpressionSelectedExpressionType** — тип действия, выбранный для правого операнда. Соответствует типу expressionColumnType;
  * **dataValueType** — задаётся, если rightExpressionSelectedExpressionType имеет значение ConstantBusinessRuleExpression. Допустимые значения выбираются из перечисления BPMSoft.DataValueType;
  * **value** — значение правого операнда, используется, если rightExpressionSelectedExpressionType равно ConstantBusinessRuleExpression. Допустимые значения определяются перечислением BPMSoft.DataValueType;
  * **rightValueCaption** — используется для формирования заголовка бизнес-процесса;
  * **leftValueCaption** — используется для формирования заголовка бизнес-процесса;
  * **emptyRightExpression** — не сохраняется при записи бизнес-процесса, но может выступать флагом, указывающим на отсутствие правой части выражения.


Для типа действия «Заполнять значение поля» предусмотрены следующие поля: 

  * **valuePickerData** — данные, необходимые для работы компонента выбора значения (value-picker), включают:
    * **source** — тип работы value-picker-а — определяет тип работы value-picker:
      * **FormulaValuePickerProvider** — используется для выбора формулы;
      * **EntityColumnValuePickerProvider** — используется для выбора поля.
    * **value** — уникальный идентификатор (uId) выбранной записи (для EntityColumnValuePickerProvider) или данные из поля formula (в случае использования FormulaValuePickerProvider) в атрибуте populatingAttributeSource;
    * **displayValue** — отображаемое значение.


#### Особенности работы с преднастроенной страницей

При работе с преднастроенной страницей действуют следующие ограничения: 

  1. Добавление действия с типом «Заполнить значение поля» недоступно.
  2. Если в действии левый операнд представляет собой «Источник данных», то значение поля ColumnName формируется по следующему принципу:
     * <Имя схемы источника данных на преднастроенной странице>.Связанная_колонка.
  3. Для типа действия «Добавить фильтр значений поля» значение baseAttributePatch формируется по принципу:
     * <Связанная_колонка_от_предыдущей_связанной_колонки>., где n — это последующие связанные колонки..


Для преднастроенной страницы в рамках типа действия «Добавить фильтр значений в поле» дополнительно используются следующие поля (помимо указанных в разделе [Поле expressionColumnType](./svoystva-rules-i-businessrules-.md)): 

  * Если в левом выражении выбран «Параметр»:
    * **columnMetaPath** — метапуть, соответствующий uId поля baseAttributePatch (не сохраняется в итоговом правиле);
    * **preconfiguredPageLeftExpressionItem** — для параметра значение всегда равно null;
    * **preconfiguredPageLeftExpressionSelectedType** — принимает значение ParameterBusinessRuleExpression.
  * Если в левом операнде выбран «Источник данных»:
    * **preconfiguredPageLeftExpressionItem** — объект, содержащий описание сущности, выбранной в качестве источника данных. Включает свойства:
      * id;
      * label;
      * value;
      * hash;
      * entitySchemaName;
      * columnDataModelName;
      * DataValueType;
      * expressionType.
    * **preconfiguredPageLeftExpressionSelectedType** — принимает значение DataSourceBusinessRuleExpression.


**_Примечание._**_Если в фильтрах в правом операнде выбрано «Атрибут» или «Поле», то в итоговом коде будет присутствовать поле attribute. Однако, если выбран тип «Поле» и при этом указано связанное значение, то, помимо attribute, будет добавлено поле attributePath, представляющее путь к связанному значению. Для всех остальных типов правого операнда, которые считаются константами с точки зрения логики работы, вместо attribute и attributePath используется поле value._

## Примеры бизнес-правил

### Бизнес-правила, созданные вручную

Пример. Бизнес-правило «BINDPARAMETER» в свойстве «rules» 
      
      1. rules: {
        2.     "ActivityCategory": {
        3.         "BindParameterVisibleActivityCategoryToType": {
        4.             "ruleType": BusinessRuleModule.enums.RuleType.BINDPARAMETER,
        5.             "property": BusinessRuleModule.enums.Property.VISIBLE,
        6.             "conditions": [
```json
{
    "leftExpression": {
        "type": BusinessRuleModule.enums.ValueType.ATTRIBUTE,
        "attribute": "Type"
        },
    "comparisonType": BPMSoft.ComparisonType.EQUAL,
    "rightExpression": {
        "type": BusinessRuleModule.enums.ValueType.CONSTANT,
        "value": "fbe0acdc-cfc0-df11-b00f-001d60e938c6"
        }
    }
]
},
},
}
```

    
    

Пример. Бизнес-правило «FILTRATION» в свойстве «rules» 
      
      1. rules: {
        2. 	"Contact": {
        3. 		"FiltrationContactByAccount": {
        4. 			"ruleType": BusinessRuleModule.enums.RuleType.FILTRATION,
        5. 			"autocomplete": true,
        6. 			"autoClean": true,
        7. 			"baseAttributePatch": "Account",
        8. 			"comparisonType": BPMSoft.ComparisonType.EQUAL,
        9. 			"type": BusinessRuleModule.enums.ValueType.ATTRIBUTE,
        10. 			"attribute": "Account"
```javascript
}
}
}
```

    
    

### Базовые бизнес-правила

Пример. Бизнес-правило «BINDPARAMETER» в свойстве «businessRules» 
      
      1. businessRules: /**SCHEMA_BUSINESS_RULES*/ 
```javascript
{
    // Набор правил для колонки Type модели представления.
    "Type": {
        // Сгенерированный мастером код правила.
        "ca246daa-6634-4416-ae8b-2c24ea61d1f0": {
            // Уникальный идентификатор правила.
            "uId": "ca246daa-6634-4416-ae8b-2c24ea61d1f0",
            // Признак активности.
            "enabled": true,
            // Признак, указывающий, является ли правило удаленным.
            "removed": false,
            // Признак, указывающий, является ли правило корректным.
            "invalid": false,
            // Тип правила.
            "ruleType": 0,
            // Код свойства, которое регулирует правило.
            "property": 0,
            // Логическая взаимосвязь между несколькими условиями правила.
            "logical": 0,
            // Массив условий, при выполнении которых срабатывает правило.
            // Сравнивает значение Account.PrimaryContact.Type со значением в колонке Type.
            "conditions": [
                {
                    // Тип операции сравнения.
                    "comparisonType": 3,
                    // Выражение левой части условия.
                    "leftExpression": {
                        // Тип выражения — колонка (атрибут) модели представления.
                        "type": 1,
                        // Название колонки модели представления.
                        "attribute": "Account",
                        // Путь к колонке в справочной схеме Account, значение
                        // которой сравнивается в выражении.
                        "attributePath": "PrimaryContact.Type"
                        },
                    // Выражение правой части условия.
                    "rightExpression": {
                        // Тип выражения — колонка (атрибут) модели представления.
                        "type": 1,
                        // Название колонки модели представления.
                        "attribute": "Type"
                        }
                    }
                ]
            }
        }
    }/**SCHEMA_BUSINESS_RULES*/
```

    
    

Пример. Бизнес-правило «FILTRATION» в свойстве «businessRules» 
      
      1. businessRules: /**SCHEMA_BUSINESS_RULES*/
```javascript
{
    // Набор правил для колонки Type модели представления.
    "Account": {
        // Сгенерированный мастером код правила.
        "a78b898c-c999-437f-9102-34c85779340d": {
            // Уникальный идентификатор правила.
            "uId": "a78b898c-c999-437f-9102-34c85779340d",
            // Признак активности.
            "enabled": true,
            // Признак, указывающий, является ли правило удаленным.
            "removed": false,
            // Признак, указывающий, является ли правило корректным.
            "invalid": false,
            // Тип правила.
            "ruleType": 1,
            // Путь к колонке для фильтрации в справочной схеме Account,
            // на которую ссылается колонка Type модели представления
            // страницы редактирования.
            "baseAttributePatch": "PrimaryContact.Type",
            // Тип операции сравнения в фильтре.
            "comparisonType": 3,
            // Тип выражения — колонка (атрибут) модели представления.
            "type": 1,
            // Название колонки модели представления,
            // по значению которой будет выполняться фильтрация.
            "attribute": "Type"            
            }
        }
    }/**SCHEMA_BUSINESS_RULES*/
```

    
    

### Продвинутые бизнес-правила

Пример бизнес-правила в свойстве «businessRulesMultiplyActions» 
      
      1. businessRulesMultiplyActions: /**SCHEMA_ANGULAR_BUSINESS_RULES*/{
        2. 	"d91995f7-a8a8-a7be-4591-34ff5b61574e": {
        3. 		"businessRulesMultiplyActions": true,
        4. 		"name": [
```javascript
{
    "cultureName": "en-US",
    "value": "Email: Show element on page"
    },
{
    "cultureName": "ru-RU",
    "value": "Email: Показывать элемент на странице"
    }
],
"enabled": true,
"removed": false,
"businessRuleTree": {
    "id": "d91995f7-a8a8-a7be-4591-34ff5b61574e",
    "type": "group",
    "logicalOperator": "&",
    "actions": [
        {
            "ruleType": 0,
            "property": 0,
            "columnName": "Email",
            "expressionColumnType": "ColumnBusinessRuleExpression"
            }
        ],
    "childRuleTree": [
        {
            "id": "9571b64e-0db9-f23c-415c-a38311845557",
            "type": "condition",
            "conditions": {
                "comparisonType": 2,
                "leftExpression": {
                    "type": 1,
                    "expressionType": "ColumnBusinessRuleExpression",
                    "dataValueType": 10,
                    "metaPath": "0661117a-11a0-23ff-3d66-b305689f59b1",
                    "attribute": "GroupCompany",
                    "entitySchemaName": "GroupCompany"
                    }
                }
            }
        ]
    }
}
}/**SCHEMA_ANGULAR_BUSINESS_RULES*/,
```

    
    

## Связанные темы

- [Клиентская схема](./klientskaya-skhema.md)
- [Массив модификаций diff](./massiv-modifikatsiy-diff.md)
- [Пример использования свойства diff](./primer-ispolzovaniya-svoystva-diff.md)
- [Переопределить метод миксина](./pereopredelit-metod-miksina.md)
- [Пример использования механизма alias при многократном замещении схемы](./primer-ispolzovaniya-mekhanizma-alias-pri-mnogokratnom-zameshchenii-skhemy.md)
- [Примеры объявления методов](./primery-obyavleniya-metodov.md)
- [Свойство attributes](./svoystvo-attributes.md)
- [Свойство messages](./svoystvo-messages.md)
