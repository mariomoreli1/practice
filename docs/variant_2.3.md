# Вариативная часть — Вариант 2.3: Вклад в открытый проект

## Ссылка на проект

- **Открытый проект:** [PyPI Warehouse](https://github.com/pypi/warehouse)
- **Учебный репозиторий:** [github.com/dekaa101/lab-works](https://github.com/dekaa101/lab-works.git)
- **Pull Request:** [pypi/warehouse#20004](https://github.com/pypi/warehouse/pull/20004)
- **Задача (Issue):** [Add form field macro #6393](https://github.com/pypi/warehouse/issues/6393)

---

## Описание проблемы

Проект **PyPI Warehouse** — официальный бэкенд Python Package Index (PyPI), один из наиболее
популярных open source проектов на Python (более 4000 звёзд на GitHub).

В шаблонах Jinja2 многократно дублировался HTML-код для отрисовки полей формы: метка поля,
индикация обязательности, само поле ввода и блок вывода ошибок. Это усложняло поддержку
шаблонов и могло приводить к расхождениям между формами при изменениях.

**Пример дублирующегося блока (до изменений):**

```html
<div class="form-group">
  <label for="{{ field.id }}" class="form-group__label">
    {{ field.label.text }} {% if field.flags.required %}
    <span class="form-group__required">(required)</span>
    {% endif %}
  </label>
  {{ field(placeholder=field.label.text, class_="form-group__input") }} {% if
  field.errors %}
  <ul id="{{ field.id }}-errors" class="form-errors" role="alert">
    {% for error in field.errors %}
    <li>{{ error }}</li>
    {% endfor %}
  </ul>
  {% endif %}
</div>
```

Такой блок повторялся в нескольких шаблонах без каких-либо отличий.

---

## Краткое руководство по внесённым изменениям

### Шаг 1. Изучение кодовой базы

Изучил структуру проекта Warehouse: шаблоны находятся в `warehouse/templates/`,
стили — в `warehouse/static/`. С помощью поиска по ключевым CSS-классам
(`form-group__label`, `form-errors`, `form-group__input`) нашёл все дублирующиеся блоки.

### Шаг 2. Создание макроса

В файле `warehouse/templates/macros/forms.html` создан макрос `render_form_field`:

```jinja2
{% macro render_form_field(field, label=None, placeholder=None,
                           class_="form-group__input", show_required=True) %}
<div class="form-group">
  <label for="{{ field.id }}" class="form-group__label">
    {{ label or field.label.text }}
    {% if show_required and field.flags.required %}
      <span class="form-group__required">(required)</span>
    {% endif %}
  </label>
  {{ field(placeholder=placeholder or label or field.label.text,
           class_=class_, **{"aria-describedby": field.id + "-errors"}) }}
  {% if field.errors %}
    <ul id="{{ field.id }}-errors" class="form-errors" role="alert">
      {% for error in field.errors %}
        <li>{{ error }}</li>
      {% endfor %}
    </ul>
  {% endif %}
</div>
{% endmacro %}
```

Макрос принимает объект поля WTForms и необязательные параметры:

- `label` — переопределить текст метки
- `placeholder` — переопределить placeholder
- `class_` — CSS-класс поля ввода
- `show_required` — показывать ли индикатор обязательности

### Шаг 3. Импорт макроса

Макрос импортирован в базовый шаблон `base.html`:

```jinja2
{% from "macros/forms.html" import render_form_field %}
```

### Шаг 4. Замена дублирующихся блоков

Каждый найденный блок проанализирован по критериям:

- **Стандартная структура** (прямой цикл ошибок, `id` ошибок = `field.id + "-errors"`) — заменён на вызов макроса
- **Нестандартная структура** (с `field_errors`, обёртками, `data`-атрибутами) — оставлен без изменений

Изменённые файлы:

- `warehouse/templates/accounts/register.html` — поля `full_name`, `email`, `username`
- `warehouse/templates/manage/account.html` — поле `name`

**Пример после замены:**

```jinja2
{{ render_form_field(form.email) }}
```

### Шаг 5. Отправка Pull Request

Изменения зафиксированы в отдельной ветке форка, после чего создан
Pull Request [#20004](https://github.com/pypi/warehouse/pull/20004).

---

## Ссылка на Pull Request

[https://github.com/pypi/warehouse/pull/20004](https://github.com/pypi/warehouse/pull/20004)

---

## Файлы в репозитории

| Файл            | Описание                        |
| --------------- | ------------------------------- |
| `src/main.html` | Исходный код созданного макроса |
