---
name: vector-1c
description: "1C:Enterprise skills and tools for AI agents — конфигурации, расширения, внешние обработки, управляемые формы, СКД, роли, веб-публикации. Адаптация cc-1c-skills для Hermes Agent."
---

# Vector 1C

Коллекция из 71 навыка для AI-агентов, работающих с платформой 1С:Предприятие 8.

## Состав

| Категория | Навыки |
|-----------|--------|
| Конфигурации | cf-init, cf-info, cf-edit, cf-validate |
| Расширения (CFE) | cfe-init, cfe-borrow, cfe-patch-method, cfe-diff, cfe-validate |
| Базы данных | db-create, db-run, db-list, db-dump-cf/dt/xml, db-load-cf/dt/xml/git |
| Внешние обработки | epf-init, epf-build, epf-dump, epf-validate, epf-bsp-init, epf-bsp-add-command |
| Внешние отчёты | erf-init, erf-build, erf-dump, erf-validate |
| Управляемые формы | form-add, form-compile, form-decompile, form-edit, form-info, form-patterns, form-remove, form-validate |
| Метаданные | meta-compile, meta-edit, meta-info, meta-remove, meta-validate |
| Роли | role-compile, role-info, role-validate |
| СКД | skd-compile, skd-decompile, skd-edit, skd-info, skd-validate |
| Табличные документы | mxl-compile, mxl-decompile, mxl-info, mxl-validate |
| Подсистемы | subsystem-compile, subsystem-edit, subsystem-info, subsystem-validate |
| Веб-публикации | web-publish, web-unpublish, web-info, web-stop, web-test |
| Прочее | support-edit, template-add, template-remove, help-add, img-grid, interface-edit, interface-validate |

## Использование

Навыки загружаются автоматически при обнаружении 1С-контекста. Для ручной загрузки:

```
/skill cf-info
/skill form-edit
/skill skd-compile
```

## Источник

Оригинальный набор: [Nikolay-Shirokov/cc-1c-skills](https://github.com/Nikolay-Shirokov/cc-1c-skills) (431★, 71 навык, 189 скриптов).

## References

- [llm-1c-training-and-mcp.md](references/llm-1c-training-and-mcp.md) — LLM и 1С: обучение, документация, MCP, бенчмарк
- [llm-stack-1c.md](references/llm-stack-1c.md) — Стек LLM для 1С-разработки: цена/качество
- [token-economics-1c.md](references/token-economics-1c.md) — Токен-экономика: caveman, RTK, правила, MCP-first
- [hermes-windows-1c-mcp.md](references/hermes-windows-1c-mcp.md) — Hermes Agent + 1С на Windows: нативный режим, MCP
- [tools-ui-1c.md](references/tools-ui-1c.md) — Инструменты 1С для управляемых форм
