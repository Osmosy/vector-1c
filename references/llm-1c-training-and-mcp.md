# LLM и 1С: обучение, документация, MCP

> Дата: 2026-07-25
> Контекст: обсуждение публикации 1С документации на английском (kb.1ci.com), бенчмарка vibecoding1c.ru/bench, и правил comol/ai_rules_1c

## 1. Публикация документации 1С на английском — влияет ли на LLM?

**Краткий вывод:** Нет, кардинально не влияет. Публикация документации ≠ умение программировать на 1С.

### Почему документация не помогает синтаксису

- LLM учит синтаксис на **pretraining** из actual кода (GitHub scrape, StackOverflow), не из документации
- FIM (Fill in the Middle) — стандартная техника для code models: часть кода скрыта, модель восстанавливает. Документация тут не участвует
- 1С — маргинальная платформа в мировом масштабе. На GitHub 1С-кода пренебрежимо мало по сравнению с Python/JS/Java
- SFT-датасеты для программирования (HumanEval, MBPP, CodeAlpaca и подобные) 1С не включают
- Документация попадает в pretraining через Common Crawl, но для синтаксиса это почти бесполезно. Для концептуального понимания (справочник, документ, регистр) — немного полезно

### Что реально нужно для улучшения 1С-кодинга от LLM

1. **Больше качественного 1С-кода в открытом доступе** — GitHub, открытые конфигурации
2. **Task-code пары в SFT-формате** — "задача текстом → код на 1С", короткие, до 4000 токенов (под Full Attention). Бот сбора seed с высокой вероятностью заберёт такой контекст
3. **Контракты в коде** — описание API встроено в код как комментарии/директивы, чтобы бот ловил seed для задач
4. **Ссылки из индексируемых репозиториев** — если на документацию нет ссылок с GitHub/StackOverflow/Reddit/Хабра, crawl priority низкий

### Английский vs русский

- Английский контент имеет больший вес в pretraining corpora
- Но сигнатуры 1С — русские (НайтиПоСсылке, ТаблицаЗначений). Если доки только на английском (FindByRef), модель понимает концепцию, но при генерации 1С-кода активирует английские токены
- Русские сигнатуры в доках — якорь для правильных токенов при генерации
- "Датасеты даже самых тупых моделей очень умные — документация переводится" (Igor Apresov)

### Перенос знаний между языками

- LLM переносит концепции (циклы, условия, запросы) на 1С даже без dedicated SFT
- Косвенное улучшение через алгоритмический seed: бот находит алгоритм → делает seed → генерирует примеры на Python/JS/20 языках → модель учится программировать вообще → переносит на 1С

### Версионность — фундаментальная проблема

- В pretraining нет versioning. Модель не различает "это 8.3.23" от "это 8.0"
- При генерации вытащит то, что лучше matches контексту — может быть устаревшая сигнатура
- Документация в pretraining — ненадёжная память без версий
- **Решение: runtime-поиск (RAG/MCP) с versioned ответом**

## 2. Бенчмарк vibecoding1c.ru/bench

URL: https://vibecoding1c.ru/bench (SPA на Lovable, рендерится через React)
Альтернативный URL: https://onec-llm-bench.lovable.app/

### Ключевые задачи (из обсуждения)

- **Задача 7**: Решение СЛАУ на 1С — практически ни одна новая модель не справляется
- **Задача 8**: Запись файла на сервер новой процедурой — модели не знают новую сигнатуру

### Почему модели падают

- СЛАУ: модель пытается писать Гаусса-Жордана на BSL с нуля, не зная что в платформе может быть готовый класс
- Запись файла: новая процедура = новая сигнатура. Если модель не видела её в обучении — выдумает старую
- Документация в pretraining не помогает с versioned API — model remembers what it saw, not what's current

### Вывод

"Модель найдёт ту документацию, которая ей удобна в моменте, и это может быть хоть от 8.0 платформы, если по сигнатурам совпадает" (Igor Apresov)

## 3. MCP для 1С — runtime-решение

### comol/ai_rules_1c (форк: https://github.com/Osmosy/ai_rules_1c)

Набор правил, skills, субагентов для разработки на 1С с ИИ. 74 коммита, 11 адаптеров (Cursor, Claude Code, Codex, OpenCode, Kilo, Kimi, Qwen, Command Code, Cline, Pi, other).

### MCP-серверы экосистемы 1С (vibecoding1c.ru/mcp_server)

| MCP | Назначение |
|-----|-----------|
| **1C-docs-mcp** | Поиск по справке платформы (RAG). `docsearch` (вектор+BM25), `docinfo` (точный поиск по имени) |
| **1c-ssl-mcp** | Поиск по БСП (Библиотека Стандартных Подсистем) |
| **1c-templates-mcp** | Шаблоны кода + память проекта (`remember`/`recall`) |
| **1c-graph-metadata-mcp** | Граф метаданных (Neo4j/Cypher): impact analysis, call graph |
| **1c-code-metadata-mcp** | Поиск по коду и метаданным, навигация |
| **1c-code-check-mcp** | 1С:Напарник — ревью кода, ИТС |
| **1c-syntax-checker-mcp** | BSL LS — синтаксис и стиль |
| **1c-data-mcp** | Live-IB: выполнение BSL, запросов, проверка запросов |

### Ключевое правило: Platform-Capability Discovery

Перед реализацией специализированного механизма с нуля — проверить через `docsearch` → `docinfo`, есть ли он в платформе.

Триггер-домены: криптография, СЛАУ/численные методы, анализ данных, система взаимодействия/боты, шина/очереди, полнотекстовый поиск, regex, файлы/архивы, геосхемы, фоновые задания.

**Hand-rolling when a usable mechanism was found is a defect.**

### Ключевое правило: MCP-first Search

MCP project-index tools идут первыми. Grep/Glob/Read-scanning — last resort с justification note. "Bounded priority, not a prohibition" — после MCP miss fallback сразу, без ритуальных повторов.

### Ключевое правило: Template Pre-flight

`templatesearch` принимает task description verbatim (не keyword salad). Pre-flight чеклист из 5 пунктов. "Keyword salad is a defect equal to skipping the tool." Найденный шаблон → copy-then-adapt, не rewrite from scratch.

### Ключевое правило: Metadata Hard Gate

Мутации метаданных — только через skill или subagent. Hand-editing while skill is available — defect. Исключения: one-line typo fix, skill не установлен, read-only.

### Ключевое правило: Update Retry Loop

/update1cbase: log first (exit code 0 может быть с ошибкой), terminate Configurator before retry, fix before retry, bounded budget 3 attempts.

### Ключевое правило: Memory Gates

- Correction-capture: user correction → `remember` в том же turn
- Recall-first: перед solution design
- Standing conditions remember-worthy ("я бенчмаркаю тебя" → remember сразу)

### Query Optimization Checklist (новый)

1. Virtual-table filters — в parameters, не в ГДЕ
2. Virtual-table periodicity matches join granularity
3. Every temp table → ИНДЕКСИРОВАТЬ ПО на join/dedup keys
4. No redundant РАЗЛИЧНЫЕ (внутри ОБЪЕДИНИТЬ или поверх СГРУППИРОВАТЬ ПО)
5. Correlated subqueries → pre-collected indexed temp table + join
6. Heavy join feeding СГРУППИРОВАТЬ ПО → narrowed через temp table
7. Field lists minimal
8. Composite references → ВЫРАЗИТЬ; display → ПРЕДСТАВЛЕНИЕ

## 4. Ссылки

- 1С документация (англ): https://kb.1ci.com/1C_Enterprise_Platform
- Бенчмарк: https://vibecoding1c.ru/bench
- MCP серверы: https://vibecoding1c.ru/mcp_server
- ai_rules_1c (оригинал): https://github.com/comol/ai_rules_1c
- ai_rules_1c (форк Osmosy): https://github.com/Osmosy/ai_rules_1c
- book-to-skill (форк Osmosy): https://github.com/Osmosy/book-to-skill
- cc-1c-skills (оригинал 71 навык): https://github.com/Nikolay-Shirokov/cc-1c-skills
- Vector 1C (71 навык адаптированный): https://github.com/Osmosy/vector-1c

## 5. Итог

Документация в pretraining — ненадёжная память без версионности. MCP docsearch — надёжный runtime-поиск с версией. Разница как между "я вроде читал об этом когда-то" и "я открыл справочник на нужной странице".

Это не специфика 1С. Любая платформа с versioned API и малым кодом в open source (SAP, Oracle PL/SQL, ABAP) имеет ту же проблему. 1С — яркий пример.

Инструментарий (MCP) поиска по справке платформы актуальнее, чем ожидание что модели "обучатся". Правила comol/ai_rules_1c обкатаны на множестве разнотипных задач и моделей.