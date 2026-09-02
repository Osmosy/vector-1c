# Vector 1C

[![Ecosystem: Vector](https://img.shields.io/badge/Ecosystem-Vector-blue.svg)](https://osmosy.github.io/)

![Vector 1C](assets/logo.png)

**1C:Enterprise skills and tools for AI agents** — коллекция навыков для AI-агентов (Hermes Agent, Claude Code, Codex), работающих с платформой 1С:Предприятие 8.

Собрано на основе [cc-1c-skills](https://github.com/Nikolay-Shirokov/cc-1c-skills) (431★) — 71 навык, 189 скриптов. Адаптировано для Hermes Agent.

## Что внутри

| Категория | Навыки | Описание |
|-----------|--------|---------|
| **Конфигурации** | cf-init, cf-info, cf-edit, cf-validate | Создание, анализ, редактирование и валидация конфигураций |
| **Расширения (CFE)** | cfe-init, cfe-borrow, cfe-patch-method, cfe-diff, cfe-validate | Создание расширений, заимствование объектов, перехват методов |
| **Базы данных** | db-create, db-run, db-list, db-dump-*, db-load-* | Управление ИБ, выгрузка/загрузка CF/DT/XML, Git |
| **Внешние обработки** | epf-init, epf-build, epf-dump, epf-validate, epf-bsp-* | Создание, сборка, разбор EPF, интеграция с БСП |
| **Внешние отчёты** | erf-init, erf-build, erf-dump, erf-validate | Создание, сборка, разбор ERF |
| **Управляемые формы** | form-add, form-compile, form-decompile, form-edit, form-info, form-patterns, form-remove, form-validate | Проектирование и модификация форм |
| **Метаданные** | meta-compile, meta-edit, meta-info, meta-remove, meta-validate | Создание и редактирование объектов метаданных |
| **Роли** | role-compile, role-info, role-validate | Управление правами и RLS |
| **СКД** | skd-compile, skd-decompile, skd-edit, skd-info, skd-validate | Схемы компоновки данных |
| **Табличные документы** | mxl-compile, mxl-decompile, mxl-info, mxl-validate | Макеты печатных форм |
| **Подсистемы** | subsystem-compile, subsystem-edit, subsystem-info, subsystem-validate | Настройка разделов и интерфейса |
| **Веб-публикации** | web-publish, web-unpublish, web-info, web-stop, web-test | Публикация через Apache, тестирование |
| **Прочее** | support-edit, template-add, template-remove, help-add, img-grid, interface-edit, interface-validate | Поддержка, макеты, справка, интерфейс |

## Установка

```bash
# Через Hermes Agent
hermes skills install https://github.com/Osmosy/vector-1c

# Или вручную — скопировать skills/ в ~/.hermes/skills/
cp -r skills/* ~/.hermes/skills/
```

## Использование

Навыки загружаются автоматически при обнаружении 1С-контекста. Можно загрузить вручную:

```
/skill cf-info     # анализ конфигурации
/skill form-edit   # редактирование формы
/skill skd-compile # компиляция СКД
```

## Стек LLM для 1С-разработки

Подробности: [references/llm-stack-1c.md](references/llm-stack-1c.md)

| Уровень | Модель | Назначение |
|---------|--------|------------|
| Архитектура | Frontier-модель (Opus-класс) | Сложная архитектура, дизайн-решения |
| Рутина | Быстрая модель (Grok-класс) + MCP | Повседневная разработка, типовые операции |
| Ревью | GPT-класс с автономными агентами | Code review, бэкап, оркестрация |

Главный вывод: инфраструктура (MCP + [ai_rules_1c](https://github.com/Osmosy/ai_rules_1c)) вытягивает дешёвые модели на уровень топов и экономит токены. Бенчмарк: [vibecoding1c.ru/bench](https://vibecoding1c.ru/bench).

## Связанные проекты

- [cc-1c-skills](https://github.com/Nikolay-Shirokov/cc-1c-skills) — оригинальный набор навыков для Claude Code (431★)
- [tools_ui_1c](https://github.com/cpr1c/tools_ui_1c) — универсальные инструменты 1С для управляемых форм (1524 коммита)
- [Connector](https://github.com/vbondarevsky/Connector) — HTTP-клиент для 1С
- [SerLib1C](https://github.com/arkuznetsov/SerLib1C) — библиотека сериализации 1С
- [RegEx1C](https://github.com/cpr1c/RegEx1C_cfe) — регулярные выражения в 1С
- [clipboard_1c](https://github.com/cpr1c/clipboard_1c) — буфер обмена ОС в 1С

## Лицензия

MIT
