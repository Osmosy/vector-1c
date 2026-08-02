# Токен-экономика 1С-разработки: caveman, RTK, правила

> Дата: 2026-08-02
> Контекст: обсуждение ai_rules_1c, caveman (JuliusBrussee 95.2k★ / Matt Pocock), ponytail, RTK, бенчмарк vibecoding1c.ru/bench

## Ключевой принцип

Инфраструктура > интеллект модели. Токен-экономика 1С-разработки строится на трёх слоях: правила (якорь), output-compression (caveman), input-compression (MCP/RTK).

## Правила: 17k токенов на старте — почему не 7k

- Правила работают как system prompt → попадают в KV cache → пересчитываются один раз за сессию
- Сессия на 1С-задачу: 60-300k токенов. 17k = 6-28% от сессии. На простой задаче — оверхед, на сложной — капля в море
- Объём 17k против 7k намеренный: больше контекста = сильнее якорь = меньше шанс что модель проигнорирует
- Модель может сказать "тут много лишнего, можно убрать" — на бенче проверено: она ошибается
- Обучающая выборка под 1С у всех моделей хромает — без правил модель выдумывает синтаксис → переделывает → тратит больше
- "Слишком умные" модели игнорируют правила ("я сам лучше знаю") — 17k уменьшает этот риск

## Caveman — output compression

- Режет output tokens ~65-75%, не режет смысл. Код, команды, ошибки — byte-for-byte exact
- Применяется после каждого tool call — которых в реальной задаче масса
- Дополнительно меняет reasoning: сжатый output → меньше "размышлений вслух" → модель быстрее к сути
- Минус: в отдельных случаях модель не показывает ход мысли. Для 1С-рутины — приемлемо
- /caveman off — отключает для репозитория. /lightmode on — облегчённый режим если кажется оверинжиниринг
- У нас установлен (адаптация Matt Pocock, ~/.hermes/skills/claude-skills/engineering/caveman/)

## Ponytail — почему НЕ нужен для 1С

- Ponytail = сокращение кода (code compression)
- 1С-стандарты разработки уже вшиты в правила ai_rules_1c — зажимают модель в рамки
- Два компрессора одновременно конфликтуют
- Вывод: ponytail в текущих правилах отсутствует намеренно

## RTK (Runtime Token Killer) — костыль без MCP

- Менее мягкий чем caveman, больше экономии
- ОБЯЗАЛЕН для тех у кого НЕТ MCP: grep/readfile по проекту сжирают 50-200k токенов на поиск
- caveman не помогает с input — он режет только output
- При MCP-first поиске RTK не нужен: docsearch/docinfo возвращает точный ответ за 2-5k токенов

## MCP-first vs RTK

| Без MCP | С MCP |
|---------|-------|
| grep/Glob/Read по всему проекту | docsearch/docinfo — точный ответ |
| 50-200k токенов на поиск | 2-5k токенов на поиск |
| RTK обязателен | RTK не нужен |
| caveman режет output, input растёт | caveman режет output, MCP режет input |

## Контекст с нашим стеком

У нас:
- MCP: Hindsight (retain/recall/reflect), context-mode (BM25), nothumansearch → input compression
- Caveman: установлен, output compression
- ai_rules_1c: форк Osmosy, 17k правил → якорь для модели
- RTK: НЕ нужен — MCP-first покрывает то что RTK компенсирует

Треугольник замкнут: правила (якорь) + caveman (output) + MCP (input).

## Следующая проблема: context offload

Caveman режет output, MCP режет input, но логи tool calls накапливаются. При 60-300k токенах за сессию это следующая точка роста. TencentDB Agent Memory решает через Context Offload (логи→диск, диаграмма состояний в контексте). Пока открытая проблема.

## Источники

- caveman (JuliusBrussee): https://github.com/juliusbrussee/caveman (95.2k★)
- caveman (Matt Pocock, оригинал): https://github.com/mattpocock/skills
- ai_rules_1c (оригинал): https://github.com/comol/ai_rules_1c
- ai_rules_1c (форк Osmosy): https://github.com/Osmosy/ai_rules_1c
- Бенчмарк: https://vibecoding1c.ru/bench