# 00a. Поисковая карта исследования

**Назначение:** этап 2 ТЗ — перечень исследовательских вопросов, поисковых запросов и основных источников. Документ фиксирует, **что и как искалось**, чтобы работу можно было воспроизвести и продолжить.
**Дата:** 21 декабря 2026 г. | **Статус:** завершён (живой документ для продолжения)

---

## 1. Логика поиска

Каждое направление ТЗ (§5) раскладывалось на три слоя запросов:
1. **Факты и числа** — «metric + subject + year» (для таблиц и доказательств);
2. **Первичные источники** — названия организаций и отчётов (METR, DORA, Octoverse, Science);
3. **Контрпоиск** — запросы, способные **опровергнуть** гипотезу («no impact», «failed», «bottleneck», «without AI») — специально, чтобы не подтвердить гипотезу заранее.

## 2. Карта запросов по направлениям

### Направление 1. Software Engineering
| Вопрос | Типичные запросы | Ключевые находки |
|---|---|---|
| Влияние на скорость разработки | `METR randomized controlled trial AI tools developers slower` ; `Microsoft study AI coding agent 24% PR lift` | A1, A2, B13 |
| Масштаб использования | `GitHub Octoverse 2025 AI agents report` ; `JetBrains Developer Ecosystem 2026 AI coding agents` | B5, B6, C1 |
| Реальный код от ИИ | `Science study share of AI-written code countries 2026` | A3 |
| Практика ревью | `Anthropic Claude Code how team does code review` | B7, B8 |

### Направление 2. Software Delivery / SDLC
| Вопрос | Запросы | Находки |
|---|---|---|
| Узкие места конвейера | `Faros AI study code review time pull requests 10000 developers` ; `AI productivity paradox review bottleneck` | B1, B2 |
| Стабильность поставки | `DORA State of DevOps 2025 report AI adoption` | B3, B4 |
| Тестирование | `AI agents software testing QA transformation 2026 agentic` ; `Playwright Test Agents` | B9, D10 |
| Продукт/дискавери | `product management AI agents 2026 product discovery` | C/D по продукту (док. 02, Таблица 1) |

### Направление 3. Проектное управление
| Вопрос | Запросы | Находки |
|---|---|---|
| Агенты в управлении | `AI agents transformation project management 2026 PM roles agentic` | D1–D5, B10, B11 |
| Академические роадмапы | `agentic software project management vision roadmap arXiv` | D2 (arXiv 2601.16392) |
| Уровни автономности PMO | `agentic AI PMO decision rights observe recommend execute` | D3 |
| Методологии | `PMBOK AI 2026 PMI standard artificial intelligence project` | D1 |

### Направление 4. Организационные модели
| Вопрос | Запросы | Находки |
|---|---|---|
| Модель А vs Б | `AI agent operating model centralized vs individual adoption 2026` ; `grassroots adoption AI structure scale` | B1, B12, C11, C12 |
| AI-native operating model | `AI-native engineering operating model shift human-agent coordination` | D7, D6 |
| Централизация ИИ-функций | `enterprise AI operating model hub-and-spoke federated centralized` | C15 |

### Направление 5. Корпоративные кейсы
| Организация | Запросы | Находки |
|---|---|---|
| Anthropic | `Anthropic Claude Code engineers agents internal` | B7, B8 |
| Shopify | `Shopify Tobi Lutke AI memo engineering playbook LLM proxy River` | G3, C-интервью |
| Amazon | `Amazon pathfinder Bedrock 76 days AI native development Kiro` | B12, G4 |
| Microsoft | `Microsoft dose-response study16223 engineers Claude Code Copilot CLI` | B13, G5 |
| GitHub | `Octoverse coding agent pull requests` | B5, B6, G1 |
| OpenAI | `OpenAI Codex internal adoption default99.8%` | C16 |
| Accenture / госсектор / банки | `Accenture Copilot RCT 55% faster` ; `UK public sector AI trial 56 minutes` ; `NAB 40% code AI` | C17, C18, кейсы док. 04 |
| Индия / SEA | `Agoda AI developer report 2026` ; `BairesDev Dev Barometer India` | C9, C10 |

### Направление 6. Производительность и экономика
Сводные запросы: `AI productivity study2026 paradox organizational level` ; `Amdahl law AI code generation review queue` ; `why AI coding rollout isn't improving delivery`. Находки: A1–A8, B1–B4, вторичные H-обзоры.

### Направление 7. Рынок труда
| Вопрос | Запросы | Находки |
|---|---|---|
| Требования | `developer job requirements AI agents 2026 survey skills hiring` | C4, C5, C6 |
| Вход в профессию | `junior developer entry level jobs AI impact 2026 hiring` | A4, C3, C7, C8 |
| Навыки 2026 | `AI engineer skills hiring 2026 evals MCP RAG` | C5, док. 05 §3 |

### Направление 8. Барьеры и сопротивление
Запросы: `Deloitte agentic AI strategy barriers production 2026` ; `AI adoption organizational culture resistance survey` ; `agent washing legacy integration governance`. Находки: C11, C12, C13, C14.

### География
| Регион | Запросы | Находки |
|---|---|---|
| США/Европа | (основной массив запросов выше) | A, B, C |
| Китай/Индия/Япония/Корея | `China India AI coding adoption software developers 2026 survey` ; `JetBrains survey China Cursor adoption drop` | A3, C1, C9, C10 |
| Россия | `Ведомости управленческие дисциплины для айтишников Минцифры` | F1–F5 |

### Контрпоиск (поиск опровержений гипотезы)
- `DORA 2025 throughput positive AI` → нашлось: throughput положительный (B3) — **против** упрощённой гипотезы.
- `METR2026 update speedup` → нашлось: разворот оценки (A2) — против.
- `project management tools AI agents GA 2026 Jira Planner` → нашлось: быстрое догонивание управления (B10, B11, D1) — против.
- `AI does not improve productivity study failed` → усилило позицию с осторожными интерпретациями (A1, C11).

## 3. Основные источники для постоянного мониторинга (продолжение исследования)

1. **DORA** — ежегодный отчёт (следующий — 2026/2027).
2. **METR** — продолжения RCT по продуктивности разработчиков.
3. **GitHub Octoverse** — ежегодно (октябрь).
4. **JetBrains Developer Ecosystem / AI Pulse** — ежегодно + пульс-опросы.
5. **Science / arXiv (cs.SE, cs.HC)** — каузальные исследования внедрения.
6. **PMI** — стандарт по ИИ и обновления гайдлайнов.
7. **Stack Overflow Developer Survey** — следующий цикл (ожидается публикация после 2026).
8. **Stanford Digital Economy Lab (ADP)** — обновления «Canaries in the Coal Mine».
9. **Indeed Hiring Lab, LinkedIn, Lightcast/AI Index** — ежеквартально/ежегодно.
10. **Инженерные блоги** Anthropic, Google, Microsoft, Amazon, Shopify, Atlassian.

## 4. Неисследованные зоны (кандидаты на следующий этап)

- Интервьюная часть (вопросы — док. 06 §8).
- Производственные кейсы Китая, Японии, Кореи (в открытых англоязычных источниках почти отсутствуют).
- Российские кейсы внедрения агентов (не найдены независимые исследования).
- Стоимость governance и провалы внедрений (нет публичных данных).
- Закрытые отчёты Gartner/Forrester — только через первичные пересказы.

---

**Связано:** 00 (индекс), 07 (реестр), 06 §8 (вопросы интервью).
