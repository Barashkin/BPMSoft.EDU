---
title: "Бизнес-логика элементов управления"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/biznes-logika-elementov-upravleniya/"
indexed_for_agents: true
section: "Бизнес-логика элементов управления"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Бизнес-логика элементов управления

Клиентские элементы управления BPMSoft наследуются от `BPMSoft.controls.Component`. Жизненный цикл компонента включает инициализацию, рендеринг, обработку событий (change, focus, blur) и уничтожение. Валидация реализуется через переопределение метода `setValidationConfig` в AMD-модуле страницы.

- [Понятие элемента управления](biznes-logika-elementov-upravleniya/ponyatie-elementa-upravleniya.md) — архитектура `BPMSoft.controls.Component`, иерархия классов, события и свойства.
- [Создание элемента управления](biznes-logika-elementov-upravleniya/sozdat-element-upravleniya.md) — реализация кастомного компонента (целочисленное поле с валидацией диапазона).
- [Класс SourceCodeEditMixin](biznes-logika-elementov-upravleniya/klass-sourcecodeeditmixin.md) — миксин для подсветки синтаксиса (HTML, SQL, C#, JS).
- [Создание элемента для редактирования исходного кода](biznes-logika-elementov-upravleniya/sozdat-element-upravleniya-dlya-redaktirovaniya-iskhodnogo-koda.md) — применение `SourceCodeEditMixin` в компоненте.
