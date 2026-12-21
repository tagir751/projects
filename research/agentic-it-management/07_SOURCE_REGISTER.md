# 07. Реестр источников

**Дата актуальности:** 21 декабря 2026 г.
**Статус:** завершён (включает все источники, использованные в док. 00–09)
**Классификация:** A — сильное эмпирическое; B — подтверждённая практика; C — корпоративное исследование/опрос; D — экспертная оценка; E — прогноз.

> Оговорка: у ряда вторичных обзоров дата в источнике — дата последнего обновления; первоисточник и его дата указаны отдельно. Источники, доступные только пересказом (закрытые отчёты), помечены как C/D с указанием посредника.

---

## A. Независимые научные и контролируемые исследования

| № | Источник | Дата | Ссылка | Уровень | Основные выводы | Ограничения |
|---|---|---|---|---|---|---|
| A1 | METR. Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity (блог + arXiv 2507.09089) | 10.07.2025 (обновление 24.02.2026) | https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ ; https://arxiv.org/abs/2507.09089 | A | RCT: 16 разработчиков, 246 задач, −19% (медленнее) при ожидании +24% | 16 чел., зрелые репозитории, инструменты начала 2025; сам METR пометил результат устаревшим |
| A2 | METR. We are Changing our Developer Productivity Experiment Design | 24.02.2026 | https://metr.org/blog/2026-02-24-uplift-update/ | A | 57 разработчиков, 800+ задач: −18% (вернувшиеся), −4% (новые), ДИ пересекают 0; сигнал «ненадёжный» из-за отбора участников и задач | Снижение оплаты, самосelection, ненадёжное время при параллельных агентах |
| A3 | Daniotti, Wachs, Feng, Neffke. Who is using AI to code? (Science, DOI 10.1126/science.adz9311) | 22.01.2026 | https://www.eurekalert.org/news-releases/1112957 | A | 30 млн Python-вкладов: доля ИИ-кода США 29%, Германия 23%, Франция 24%, Индия 20%, Россия 15%, Китай 12%; +3,6% продуктивности, только у опытных | Данные до начала 2025; классификация кода моделью; корреляция |
| A4 | Brynjolfsson, Chandar, Chen. Canaries in the Coal Mine? (Stanford Digital Economy Lab, ADP) | авг. 2025; ревизия авг. 2026 | https://www.danilchenko.dev/posts/ai-replacing-junior-developers/ (вторичный обзор) | A | Занятость 22–25 в подверженных ИИ профессиях −19% к контрольной группе; через сокращение найма | Авторы: описательные факты, не каузация; разрыв сужается при контроле образования |
| A5 | Cui et al. (Microsoft field RCT, 3 компании) | 2025 | цит. по https://businessdatasolutions.github.io/ai-wiki/sources/2025-09-23-dora-2025-state-of-ai-assisted-software-development | A | +26,08% выполненных задач, 4 867 разработчиков; новички выигрывали больше | Прямая ссылка на статью не проверена в этом исследовании (вторичная цитата) |
| A6 | Google enterprise RCT (96 инженеров) | 2024 | цит. по https://roboticforce.io/reports/state-of-ai-software-productivity | A/B | +21% на реальных задачах | Вторичная цитата |
| A7 | Sarkar (U. Chicago Booth). Раскатка Cursor Agent в 1 000 организаций (рабочая статья) | 11.2025 | https://theaiinsider.tech/2025/11/17/study-ai-agents-are-quietly-delivering-the-productivity-gains-the-hype-cycle-forgot/ | A− | +39% недельных слияний после перехода агента в дефолт; revert/bugfix не выросли; «plan-first» сообщения коррелируют с принятием | Не рецензирована; отбор организаций |
| A8 | Harvard (62 млн работников) | 2026 | цит. по https://hakia.com/news/junior-developer-crisis-2026/ | A− | Внедрение GenAI → −9–10% занятости junior-разработчиков через 6 кварталов | Вторичная цитата |

## B. Телеметрия и данные платформ (подтверждённая практика)

| № | Источник | Дата | Ссылка | Основные выводы | Ограничения |
|---|---|---|---|---|---|
| B1 | Faros AI. The AI Productivity Paradox | июль 2025 (анализ по июнь 2025) | https://243608892.fs1.hubspotusercontent-na2.net/hubfs/243608892/AI_Engineering_Impact_Report_July_2025_Faros_AI.pdf | 10 тыс. разработчиков, 1 255 команд: +21% задач, +98% PR, +91% ревью, +154% размер PR, +9% багов; на уровне компании — нет значимых изменений | Корреляция, не эксперимент; вендорская аналитика |
| B2 | Faros AI. The Acceleration Whiplash (2026) | 2026 | https://testchimp.io/guides/qa-in-the-age-of-ai/ai-code-review-overload/ (вторичный обзор) | ~22 тыс. разработчиков: ревью +441%, инциденты на PR +242,7%, PR без ревью +31,3%, баги +54% | Корреляция; состав выборки не раскрыт |
| B3 | DORA / Google Cloud. State of AI-assisted Software Development 2025 | 23.09.2025 | https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report | 90% используют ИИ; throughput впервые положительный; стабильность — отрицательная; 7 архетипов команд; платформенная инженерия — фундамент | Опрос самовыборочный; связь ≠ причинность; Google заинтересован |
| B4 | DORA 2024 (Accelerate State of DevOps) | 23.10.2024 | цит. по https://www.theregister.com/software/2025/09/24/dora-report-reframes-ai-as-central-to-software-development/1122275 | +25% внедрения ИИ → −1,5% throughput, −7,2% стабильность | Опрос |
| B5 | GitHub Octoverse 2025 | 28.10.2025 | https://blog.github.com/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/ | 1,1 млн репозиториев с LLM SDK (+178%); >1 млн PR от Copilot coding agent; TypeScript №1; 80% новичков — Copilot за первую неделю | Данные платформы; классификация по SDK/тегам; не ценность |
| B6 | GitHub Octoverse (окт.2025–сен.2026) | окт. 2026 | https://xabcnews.com/reads/2053914f-e097-4b35-9388-ec7b269322e2?lang=en (вторичный пересказ) | 17,9 млрд push, 1,3 млрд PR; агентные PR 17% → 40%; merge rate агентных PR 83% → 90%; 55% пользователей Copilot используют агентные функции | Вторичный источник; detection неполон |
| B7 | Anthropic. How the Claude Code team does code review | 15.10.2026 | https://claude.dev/blog/solving-code-review-at-anthropic/ | ~90% кода Claude Code от Claude; многоагентное ревью с верификацией; risk tiers; одноразовое прохождение 65% → 78% | Вендор о своём продукте; нет внешнего аудита |
| B8 | TechCrunch. Запуск Claude Ship | 23.11.2026 | https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/ | Code Review + PR Steward + Claude Approvals (политики в файле репозитория) | Пресс-релиз |
| B9 | Playwright Test Agents (v1.56) | окт. 2025 (v1.59 — апр. 2026) | https://www.refontelearning.com/blog/qa-automation-engineering-playwright-ai-test-agents | Planner/generator/healer; MCP-интеграция; без встроенного LLM | Документация вендора |
| B10 | Atlassian: Agents in Jira GA; Rovo | 2026 | https://newstardom.com/ai-weekly/ai-has-changed-project-management-now-its-changing-the-project-team | Назначение агента на work item, триггеры workflow | Вендорские документы |
| B11 | Microsoft: Planner Agent (бывш. Project Manager agent) | март 2026 (переименование) | https://www.epicflow.com/blog/ai-agents-for-project-management/ | Статусы, задачи из целей, правки планов в Copilot chat; изменения как черновики | Вендорская документация |
| B12 | Amazon. How frontier teams are reinventing AI-native development | 07.12.2026 | https://aws.amazon.com/blogs/machine-learning/how-frontier-teams-are-reinventing-ai-native-development/ | Pathfinder 76 дней; Prime Video 556 коммитов/10 дней; **25 команд «tools+practices» > «tools only»**; mediana ×4,5 | Вендорские данные, «hero-условия», нет независимого аудита |
| B13 | Microsoft: дозовое исследование (16 223 инженера) и раскатка CLI (2026) | 2026 | https://larridin.com/blog/microsoft-study-ai-coding-agent-roi ; https://roboticforce.io/reports/state-of-ai-software-productivity | +40,5% PR (high usage); +24% смерженных PR (ДИ 14,5–33,7%) | PR ≠ ценность; внутри Microsoft; есть смена инструмента в конце окна |

## C. Опросы, аналитика рынка, корпоративные отчёты

| № | Источник | Дата | Ссылка | Ключевое | Ограничения |
|---|---|---|---|---|---|
| C1 | JetBrains Developer Ecosystem Survey 2026 | публ. авг. 2026, поле май–июль 2026 | https://blog.jetbrains.com/research/2026/08/ai-coding-agent-adoption-2026/ | 90% еженедельно / 68% ежедневно код-агенты; Claude Code 39%; Copilot 21% | Самовыборка; вендор-разработчик IDE |
| C2 | Stack Overflow Developer Survey 2025 | 2025 (публикация 29.12.2025) | https://gainam.com/insights/ai-talent-index (цит.) | 31% используют агентов; 46% недоверяют против 33% доверяющих | Самовыборка; вопрос о доверии несопоставим с DORA |
| C3 | Indeed Hiring Lab | 2026 | https://www.cnbc.com/2026/10/11/ai-software-developer-jobs.html ; https://rockstardeveloperuniversity.com/entry-level-software-engineer-job-market-statistics/ | 4,5% entry-level вакансий; 71% прироста — senior; индекс 78,3 | Вакансии ≠ найм; спад начался до ChatGPT |
| C4 | LinkedIn Jobs on the Rise 2026 | 2026 | https://gainam.com/insights/ai-talent-index | AI Engineer — №1 по росту; навыки RAG/LangChain/PyTorch | Рост ≠ объём; вакансии |
| C5 | Stanford HAI AI Index 2026 / Lightcast | 2026 | https://dev.to/ilinmaks/the-ai-job-market-in-2026-who-gets-hired-what-they-earn-and-which-roles-are-fading-3fk2 ; https://unicoconnect.com/blogs/ai-engineer-skills-when-hiring | agentic AI 0,06% → 0,23% вакансий; «Agentic AI» 0,69% → 18,9% в ИИ-вакансиях; 13,2% в секторе IT | Lightcast — коммерческие данные |
| C6 | PwC Global AI Jobs Barometer 2026 | 15.06.2026 | https://dev.to/ilinmaks/the-ai-job-market-in-2026-who-gets-hired-what-they-earn-and-which-roles-are-fading-3fk2 | +69% вакансий с ИИ-навыками (против +9%); премия 62% | Вендорский опрос |
| C7 | SignalFire State of Tech Talent 2026 | июнь 2026 | https://www.danilchenko.dev/posts/ai-replacing-junior-developers/ | Найм новичков в tech majors −65% к 2019 | Данные венчурной платформы |
| C8 | NACE Job Outlook 2026 | 2026 | https://intuitionlabs.ai/articles/ai-entry-level-employment-hiring-data | 61% работодателей не заменяют entry-level ИИ; >1/3 entry-level вакансий требуют ИИ-навыки | Опрос работодателей |
| C9 | Agoda AI Developer Report 2026 (с Macramé Consulting) | нояб. 2026 | https://www.hotelnewsresource.com/article143110.html ; https://cio.economictimes.indiatimes.com/news/artificial-intelligence/four-in-five-developers-in-southeast-asia-and-india-now-work-under-ai-usage-limits/136213690 | >800 респондентов SEA/Индия: 53% используют агентов в части продакшена; 79% требуют одобрения человека; лимиты у 80%; барьеры: стоимость/интеграция/governance | Заказчик — компания, внедряющая ИИ |
| C10 | BairesDev Dev Barometer Q3 2026 | сен. 2026 | https://www.hrobserver.com/74-of-indian-developers-now-spend-less-than-half-their-week-coding-one-year-of-quarterly-data-shows/ | Индия: −73% времени на ручном написании; 78% CTO увеличили траты на ревью/QA | Вендорский опрос (705 чел.) |
| C11 | McKinsey State of AI 2026 | 2026 | https://dev.to/alirezaai/the-real-ai-agent-trends-of-2026-software-is-learning-to-act-organizations-are-learning-to-let-it-15ni | 40% крупных компаний масштабируют агентов (было 27%); EBIT-эффект ~37% без роста; ~75% high performers перепроектировали процессы | Опрос; ассоциация ≠ причинность |
| C12 | Deloitte Tech Trends 2026, гл. «The agentic reality check» | 10.12.2025 (дата на странице; исправлено при проверке 21.12.2026) | https://www.deloitte.com/us/en/insights/topics/technology-management/tech-trends/2026/agentic-ai-strategy.html | 30% изучают, 38% пилотят, 14% готовы к развёртыванию, 11% в проде; 35% без стратегии; «agent washing»; цитирует прогнозы Gartner | Аналитика+прогнозы |
| C13 | Databricks State of AI Agents 2026 | 2026 | https://agentmarketcap.ai/blog/2026/04/24/multi-agent-327-percent-growth-orchestration-adoption-wall | +327% multi-agent workflow за 4 месяца; supervisor pattern — 37%; только 14% масштабировали пилот | Телеметрия вендора платформы |
| C14 | MIT Sloan / BCG global survey | 2025 | https://cmr.berkeley.edu/2026/03/governing-the-agentic-enterprise-a-new-operating-model-for-autonomous-ai-at-scale/ | Agentic AI — 35% организационного внедрения за 2 года | Опрос |
| C15 | IBM (ROI моделей CAIO) | 2026 | https://aiassemblylines.com/resources/ai-initiatives-operating-model | Централизованные модели +36% ROI | Вендорские данные |
| C16 | OpenAI internal (The Shift to Agentic AI: Evidence from Codex) | 2026 | https://ide.mit.edu/insights/ai-adoption-2026/ | Codex: <10% → 99,8% ИИ-вывода за ~10 мес.; юр./рекрутинг ~90% | Рабочая статья внутри компании |
| C17 | Accenture RCT | 2025 | https://enterpriseaiexecutive.ai/p/enterprise-ai-coding-case-studies | −55% времени задачи; 73% отмечают ускорение | Корпоративный эксперимент |
| C18 | UK public sector trial | 2025 | https://roboticforce.io/reports/state-of-ai-software-productivity | 2 500 лицензий, −56 мин/день | Госсектор Великобритании, самооценки |
| C19 | GitHub Copilot code review interviews (Octoverse) | 2025 | https://blog.github.com/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/ | 72,6% отмечают рост эффективности | Интервью пользователям продукта |
| C20 | Sonar State of Code | янв. 2026 | https://fosspost.org/ai-coding-statistics/ | 42% кода — ИИ-генерация/ассист; 96% не полностью доверяют; 48% всегда проверяют | Опрос вендора |

## D. Экспертные оценки, стандарты, роадмапы

| № | Источник | Дата | Ссылка | Суть | Уровень |
|---|---|---|---|---|---|
| D1 | PMI. Standard for AI in Portfolio, Program and Project Management | июнь 2026 | https://newstardom.com/ai-weekly/ai-has-changed-project-management-now-its-changing-the-project-team | Первый глобальный стандарт применения ИИ в проектной работе; human-in-the-loop = ответственность человека | B (стандарт отраслевого института) |
| D2 | Toward Agentic Software Project Management: A Vision and Roadmap (ACM workshop / arXiv 2601.16392) | янв. 2026 | https://arxiv.org/html/2601.16392v1 | Agentic PM как мультиасистема; 4 рабочих режима автономности | A/E (видение, не эмпирика) |
| D3 | OnePlan. How Agentic AI is Reshaping the PMO | 03.11.2026 (исправлено при проверке 21.12.2026) | https://oneplan.ai/articles/agentic-ai-for-pmos/ | Лестница decision rights: Observe→Recommend→Prepare→Execute; единая модель портфеля; MCP | D (вендор PM-инструментов) |
| D4 | Quire. Agentic Project Management: The 2026 Playbook | 03.09.2026 | https://quire.io/blog/p/agentic-project-management.html | Определение agentic PM; project graph; границы прав; ответственность не меняется | D |
| D5 | Stack Overflow Blog. AI won't replace project managers… | 07.12.2026 | https://stackoverflow.blog/2026/12/07/ai-won-t-replace-project-managers-but-it-is-reshaping-how-work-gets-done/ | PM → системный архитектор координации; новые роли (AI Operations Manager и др.); прогнозы до 2030 | D |
| D6 | California Management Review (Berkeley). Governing the Agentic Enterprise | 03.2026 | https://cmr.berkeley.edu/2026/03/governing-the-agentic-enterprise-a-new-operating-model-for-autonomous-ai-at-scale/ | Agentic Operating Model: cognitive/coordination/control/governance layers; HITL→HOTL; «switchboard operators» | D (академический обзор) |
| D7 | Augment Code. AI-Native Engineering: The Operating Model Shift | 18.06.2026 | https://www.augmentcode.com/guides/ai-native-engineering | AI-assisted vs AI-native (таблица); bottleneck'и: review saturation, merge queue; human-on-the-loop | D (вендор) |
| D8 | Япония. Note: Managing PM → Deciding PM | 09.2026 | https://note.com/yuro1969/n/nae6b7ff3cb99?hl=en | 8 шагов процесса «ИИ собирает, человек решает»; 5 способностей PM; McKinsey 09.09.2026 о redesign operating model | D |
| D9 | Epicflow. AI Agents for Project Management (2026) | 05.11.2026 | https://www.epicflow.com/blog/ai-agents-for-project-management/ | Обзор инструментов; Planner Agent; уровни зрелости | D (вендор) |
| D10 | Tricentis / QA-эксперты об agentic QA | 2026 | https://www.tricentis.com/blog/qa-trends-ai-agentic-testing ; https://remote.qa/blog/agentic-qa-autonomous-test-agents-2026/ | «агенты расширяют охват, QA владеет стратегией/oracle»; guardrails | D |
| D11 | Thoughtworks (human-in/on-the-loop) | 2026 | цит. по https://www.augmentcode.com/guides/ai-native-engineering | Различение HITL (каждое изменение) / HOTL (надзор за конвейером) | D |
| D12 | WEF 2026 report | 2026 | цит. по https://www.augmentcode.com/guides/ai-native-engineering | Эскалации по confidence thresholds, а не по чек-листам | D |

## E. Прогнозы аналитиков (не факты)

| № | Источник | Прогноз |
|---|---|---|
| E1 | Gartner | 40% enterprise-приложений с агентами к концу 2026 (было <5% в 2025); 15% решений — автономно к 2028; >40% агентных проектов провалятся к 2027 |
| E2 | Deloitte | 15% day-to-day решений автономно к 2028; 33% enterprise-приложений с agentic AI |
| E3 | Stack Overflow Blog / практики | PM как entry-level-роль к 2030 (D5) |
| E4 | Agoda respondents | 70% ждут, что агенты будут делать большую часть разработки через 3 года |

## F. Россия: нормативные акты и СМИ

| № | Источник | Дата | Ссылка | Суть |
|---|---|---|---|---|
| F1 | Ведомости. «В Минцифры сочли управленческие дисциплины в IT непрофильными» | 16.12.2026 | https://www.vedomosti.ru/technology/articles/2026/12/16/1421141-upravlencheskie-distsiplini-dlya-aitishnikov | Минцифры при проверке первых отчётов поставило под сомнение профильность дисциплин «управление IT-проектами», «менеджмент IT-проектов», «управление цифровой экономикой» для зачёта расходов. Источник: В. Яковлева («МИТ — МыИТ»), форум «Руссофт» 11.12.2026 |
| F2 | Habr (перепечатка) | 16.12.2026 | https://habr.com/ru/articles/1120694/ | Подтверждение: критерии — компетенции, результаты, темы, а не название; окончательная оценка — при аккредитации в 2027; замечания по «Проектному практикуму» |
| F3 | CNews | 16.12.2026 | https://www.cnews.ru/news/top/2026-12-16_mogut_lishit_akkreditatsii | Контекст: постановление Правительства № 1949 от 28.11.2025 (3% от экономии на налогах для компаний >1 млрд руб. и >100 чел. с 01.01.2026); приказ Минцифры № 27 от 22.01.2026 (перечень специальностей), приказ № 270 (порядок соглашений) |
| F4 | Капитал страны; CISCLUB | 16.12.2026 | https://kapital-rus.ru/news/432585-... ; https://cisoclub.ru/rossijskie-it-kompanii-mogut-lishitsja-zachjota-rashodov-na-prepodavanie-upravlencheskih-disciplin | Комментарии: риск ~500 тыс. руб. на группу компаний; предложение закрепить критерии задним числом не применять; **не является запретом на преподавание** — вопрос зачёта расходов |
| F5 | Постановление Правительства РФ № 1949 (28.11.2025) | 2025 | контекст по F3 | Обязательство тратить 3% экономии на ИТ-образование (соглашения с вузами/колледжами) |

## G. Инструменты и платформы (первоисточники продукта)

| № | Что | Дата | Ссылка |
|---|---|---|---|
| G1 | GitHub Copilot coding agent / code review / Autofix | 2025–2026 | https://blog.github.com/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/ |
| G2 | Anthropic Code Review for Claude Code (GA), Claude Ship (beta) | 2026 | https://claude.com/resources/articles/code-review ; https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/ |
| G3 | Shopify: LLM proxy, River, Aquifer, Quick | 2026 | https://www.bvp.com/atlas/inside-shopifys-ai-first-engineering-playbook ; https://agentusecaseindex.com/business-functions/software-development/ |
| G4 | Amazon Kiro (spec-driven), Agent Core, StoreGen | 2025–2026 | https://zenn.dev/kiiwami/articles/1c4b05e5770bb499 ; https://www.efficientlyconnected.com/agentic-ai-sdlc-aws-summit-2026/ |
| G5 | Microsoft Agent 365 / Microsoft 365 E7 (GA 01.05.2026) | 2026 | https://www.remio.ai/post/microsofts-fy26-pushes-enterprise-ai-from-pilots-into-operations |
| G6 | MCP (Anthropic, 2024), A2A (Linux Foundation, 2026) | 2024–2026 | https://dev.to/alirezaai/the-real-ai-agent-trends-of-2026-software-is-learning-to-act-organizations-are-learning-to-let-it-15ni |
| G7 | Playwright Test Agents | v1.56 (10.2025), v1.59 (04.2026) | https://www.refontelearning.com/blog/qa-automation-engineering-playwright-ai-test-agents |

## H. Вторичные обзоры, использованные для навигации (не как первоисточник фактов)

- RoboticForce. The State of AI Software Productivity 2026 — https://roboticforce.io/reports/state-of-ai-software-productivity (сводка исследований).
- spotdev. Why your AI coding rollout isn't improving delivery (21.10.2026) — https://www.spotdev.co.uk/blog/ai-coding-rollout-not-improving-delivery (обзор отсутствия прямых сравнений).
- danilchenko.dev, devrimozcay1.substack.com, sandrobuetler.com — обзоры bottleneck'ов ревью.
- agentusecaseindex.com — каталог корпоративных кейсов.
- enterpriseaiexecutive.ai — сводка enterprise-кейсов.

---

**Итого в реестре:** 8 независимых исследований уровня A, 13 источников уровня B (телеметрия/практика), 20+ опросов и аналитических отчётов уровня C, 12 экспертных/стандартных материалов D, 4 прогноза E, 5 российских источников F, 7 первоисточников инструментов G.
