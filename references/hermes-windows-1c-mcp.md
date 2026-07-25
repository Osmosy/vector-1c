# Hermes Agent + 1С: конфигурирование на Windows

> Дата: 2026-07-25
> Источники: https://hermes-agent.nousresearch.com/docs/user-guide/windows-native, https://vibecoding1c.ru/mcp_server, https://docs.onerpa.ru/mcp-servery-1c

## Hermes на Windows

Hermes Agent работает нативно на Windows 10/11 — без WSL, без Cygwin, без Docker.

- CLI, TUI, messaging gateway, cron scheduler — всё работает
- MCP-серверы (stdio и HTTP) — поддерживаются
- Browser tool (Chromium via Node) — работает
- Локальные LLM (Ollama, LM Studio, llama-server) — работают
- Установка: PowerShell one-liner
- Данные: %LOCALAPPDATA%\hermes (native) или ~/.hermes (WSL)
- Переменные: HERMES_GIT_BASH_PATH, HERMES_DISABLE_WINDOWS_UTF8, EDITOR/VISUAL

## Полная схема 1С-конфигурирования

### Слой 1: XML-операции (бесплатно, кроссплатформенно)

71 навык 1c-enterprise в ~/.hermes/skills/1c-enterprise/:
- cf-init/cf-edit/cf-validate — конфигурации
- meta-compile/meta-edit/meta-info — объекты метаданных
- form-compile/form-decompile/form-edit — управляемые формы
- skd-compile/skd-decompile — схемы компоновки
- mxl-compile/mxl-decompile — макеты
- role-compile/role-info — роли
- epf-init/epf-build/epf-dump — внешние обработки
- erf-init/erf-build/erf-dump — внешние отчёты
- db-create/db-load-xml/db-dump-xml/db-load-git — операции с ИБ
- web-publish/web-unpublish/web-info/web-test — веб-публикации
- subsystem-compile/subsystem-edit — подсистемы
- interface-edit/interface-validate — командный интерфейс
- cfe-init/cfe-borrow/cfe-patch-method/cfe-diff — расширения (CFE)
- support-edit — поддержка типовой конфигурации
- template-add/template-remove — макеты
- help-add — встроенная справка

Работают через XML-манипуляцию. Скрипты на Python/PowerShell. Не нужен Docker, не нужен 1С-клиент для генерации XML.

### Слой 2: Платформа 1С (нужна установка 1С на Windows)

1cv8.exe для:
- Загрузки конфигурации в базу (db-load-xml, db-load-cf, db-load-git)
- Выгрузки конфигурации из базы (db-dump-xml, db-dump-cf, db-dump-dt)
- Обновления конфигурации БД (db-update)
- Запуска 1С:Предприятие (db-run)
- Web-публикации через Apache (web-publish)

### Слой 3: MCP-серверы vibecoding1c (коммерческие, Docker)

Цена: 7000 руб. Требуют Docker Desktop на Windows.

| MCP-сервер | Порт | Назначение | Данные |
|-----------|------|-----------|--------|
| HelpSearchServer | 8003 | Поиск по справке платформы 1С (RAG) | Да (папка bin) |
| CodeMetadataSearchServer | 8000 | Поиск по метаданным и коду конфигурации | Да (выгрузка) |
| GraphMetadataSearch | 8006 | Графовый поиск связей метаданных (Neo4j) | Да (выгрузка) |
| SSLSearchServer | 8008 | Поиск по БСП | Нет |
| SyntaxCheckServer | 8002 | Проверка синтаксиса BSL (BSL LS) | Нет |
| TemplatesSearchServer | 8004 | Шаблоны кода 1С (2000+ entries) | Нет |
| 1CCodeChecker | 8007 | 1С:Напарник — ревью, ИТС | Нет (нужен токен) |

Embedding-модель: локальная (Qwen3-Embedding-4B через LM Studio) или OpenAI API.
License key обязателен.

### Слой 4: OneRPA MCP Constructor (коммерческий, .cfe)

Расширение OneMCP.cfe ставится в конфигурацию 1С.
Требует 1С:Предприятие 8.3.20+ + Apache 2.4+ или IIS для HTTP-публикации.

Инструменты:
- vcexecutequery — выполнение запросов на live-базе
- vcexecutecode — выполнение BSL-фрагментов на live-базе
- validatequery — проверка парсинга запроса
- vcloggetlasterror — последняя ошибка из журнала

Параметры публикации: base (URL-путь), ib (строка подключения), reuseSessions, sessionMaxAge, poolSize, poolTimeout.

### Слой 5: Правила и стратегия (ai_rules_1c, бесплатно)

comol/ai_rules_1c (форк: https://github.com/Osmosy/ai_rules_1c):
- Platform-capability discovery: docsearch → docinfo перед реализацией механизма с нуля
- MCP-first search: MCP project-index → Grep/Glob как last resort
- Template pre-flight: task description verbatim, не keyword salad
- Metadata hard gate: мутации через skill, hand-editing — defect
- Update retry loop: log first, terminate before retry, fix before retry, 3 attempts
- Memory gates: correction-capture, recall-first, standing conditions
- Query optimization checklist: 8 пунктов (temp table indexing, redundant РАЗЛИЧНЫЕ, etc.)
- 11 адаптеров: Cursor, Claude Code, Codex, OpenCode, Kilo, Kimi, Qwen, Command Code, Cline, Pi, other

## Что нужно для старта

Минимум (бесплатно):
1. Windows 10/11
2. 1С:Предприятие 8.3.20+ установлена
3. Hermes Agent установлен нативно (PowerShell)
4. Навыки 1c-enterprise + ai_rules_1c в ~/.hermes/skills/

С MCP (полная картина):
+ Docker Desktop на Windows
+ License key vibecoding1c (7000 руб)
+ Опционально: license key OneRPA
+ Опционально: токен 1С:Напарник

## Что я могу без MCP

- Создавать конфигурации с нуля (XML)
- Редактировать существующие XML-исходники
- Собирать/разбирать EPF/ERF
- Валидировать XML по XSD
- Загружать в базу через 1cv8.exe (если установлен)

Чего не могу без MCP:
- Runtime-поиск по справке/коде/шаблонам
- Выполнение BSL на live-базе
- Syntax check через BSL Language Server
- Графовый анализ метаданных
- Поиск по БСП

## Ссылки

- Hermes Windows Native: https://hermes-agent.nousresearch.com/docs/user-guide/windows-native
- vibecoding1c MCP: https://vibecoding1c.ru/mcp_server
- OneRPA MCP: https://docs.onerpa.ru/mcp-servery-1c
- OneRPA Конструктор: https://docs.onerpa.ru/konstruktor-mcp-serverov-1c
- ai_rules_1c: https://github.com/comol/ai_rules_1c (форк: https://github.com/Osmosy/ai_rules_1c)
- cc-1c-skills (оригинал): https://github.com/Nikolay-Shirokov/cc-1c-skills
- Vector 1C: https://github.com/Osmosy/vector-1c