# Реестр источников исследования (прогноз 2027–2030)

**Дата сбора:** 21.12.2026. **Уровни доказательности:** A — независимое эмпирическое; B — практика с подтверждёнными результатами; C — опрос/данные организации; D — экспертная позиция/описание/вендор; E — прогноз/норматив. Пометка «вендор» = заинтересованность.

## 1. Переиспользование (проверены в предыдущих исследованиях, не дублируются)

- `research/agentic-it-management/07_SOURCE_REGISTER.md` — IT-индустрия (Faros, DORA, Amazon, Anthropic, METR, MIT IDE, Octoverse и др.), 69 записей, 18/18 живых ссылок.
- `research/educational-organization-ai-transformation/13_SOURCE_REGISTER.md` — экономика/образование/кейсы (~85 записей: WEF, NACE, Burning Glass, PwC, Lumina, Stanford/ADP, OECD, Sheffield, P-TECH/MDRC, PMI, Improvement Science, OBC-контекст и др.).
- Внутренние материалы: `biznes` docs 00–08, 11, 12, 14, транскрипты — датированы и прочитаны; не переписаны.

## 2. Новые источники, собранные для прогноза (21.12.2026)

### 2.1 Внедрение агентов и экономика (группа P1–P6)

| ID | Источник | Дата | Ур. | Ключевое для прогноза | Ограничения |
|---|---|---|---|---|---|
| N1 | [Anthropic State of AI Agents 2026 (пересказ)](https://enterprisedna.co/resources/news/anthropic-2026-state-of-ai-agents-report-enterprise-roi/) | 28.09.2026 | C (вендор) | 80% «измеримый ROI»; 57% multi-stage; 16% cross-functional; барьеры: интеграция 46%, данные 42%, change 39% | опрос вендора, 500+ техлидеров |
| N2 | [CrewAI 2026 State of Agentic AI](https://www.businesswire.com/news/home/20260211693427/en/Agentic-AI-Reaches-Tipping-Point-100-of-Enterprises-Plan-to-Expand-Adoption-in-2026-New-CrewAI-Survey-Finds) | 11.02.2026 | C (вендор) | 65% уже используют; 31% workflows автоматизировано; 100% планируют расширение; 34% — security/governance первый фактор | 500 C-level, $100M+, вендор |
| N3 | [SoundHound/CCW: agentic ROI](https://markets.businessinsider.com/news/stocks/research-finds-96-of-organizations-report-that-agentic-ai-deployments-met-or-exceeded-roi-expectations-in-2026-1036259601) | 18.06.2026 | C (вендор) | 96% met/exceeded ROI; 28% complex end-to-end без человека; 94% — human-мониторинг; 90% ждут 25% AI-решений за 5 лет | только организации с prod-проектами (selection bias) |
| N4 | [AI Agent Adoption Statistics Q4 2026 (сводка)](https://gravity.fast/blog/ai-agent-adoption-statistics-2026/) | 01.12.2026 | C (агрегатор) | McKinsey: 90% регулярного использования, 44% scaling; KPMG Q3: 62% deploy; Genpact: 79% prod / 20% широко / 49% инициатив дают ценность; Writer: 97% deploy / 23% значимого ROI; Wharton: 80% any return | вторичная сводка — первоисточники: McKinsey 08.2026, KPMG 09.2026, Genpact 11.2026, Writer 04.2026 |
| N5 | [74% enterprises agentic production (DevFeed)](https://devfeed.tech/articles/74-of-enterprises-have-agentic-ai-in-production-and-42-expect-to-cut-headcount-because-of-it-171979) | 04.12.2026 | C | ROI ~7 мес.; 20% замедляют найм, 12% сокращают, 42% ждут сокращения/24 мес., 15% ждут рост; 7% полных автономов; 100+ агентов → меньше одобрений | опрос 1 000+ IT-директоров США (вторичный пересказ) |
| N6 | [Deloitte: AI agents in the human workplace](https://www.deloitte.com/us/en/insights/topics/technology-management/ai-agents-human-workplace.html) | 08.12.2026 | C/D | Сценарии colleague machine vs agent-first к 2030; Gartner 150k агентов F500 к 2028; 93/7 инвестиции tech/люди; 70% — «не можем доверять и управлять»; purposeful friction | аналитика Deloitte, опросы сторонние |
| N7 | [Deloitte State of AI in the Enterprise (сводка)](https://gravity.fast/blog/ai-agent-adoption-statistics-2026/) | 10.2026 | C | 3 500 лидеров/25 стран; 81% ускорили решения; **только 25% — глубокая трансформация**; 74% ждут redesign процессов за 4 года; 61% ждут «generally autonomous с oversight»; 5% — процессы готовы | опрос |
| N8 | [IDC FutureScape 2027](https://markets.businessinsider.com/news/stocks/idc-futurescape-2027-predicts-60-of-enterprises-will-run-a-majority-of-their-business-processes-ai-first-by-2029-up-from-13-in-2026-1036672063) | 27.10.2026 | C/E (прогноз) | 60% AI-first к 2029 (с 13%); 70% continuous verification к 2028 (с 14%); kill switches → +25% страховки; 30% entry/mid → supervision к 2029; 95,4% уже с агентами (avg 11 workflows) | прогнозы IDC, опрос апр–май 2026 (n=1 146) |
| N9 | [Gartner press release: Over 40% of Agentic AI Projects Will Be Canceled by End of 2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) (св. с Reuters 25.06.2025) | **25.06.2025** | E (прогноз) | **Дословно:** «more than 40% … will be canceled by the end of 2027» из-за затрат, неясной ценности, недостаточных controls; 15% решений автономно к 2028 (с 0%); 33% enterprise-приложений с агентами к 2028 (с <1%); опрос Jan-2025 (n=3 412, вебинар) | прогноз аналитика, не результаты; **дата — июнь 2025** (ранее в док. указывалась неверно — исправлено) |
| N10 | [Microsoft Work Trend Index 2026 (через обзоры)](https://doitify.com/planning/project-management-trends-2027/) | 2026 | C | агенты ×15 YoY; 4 режима работы; organizational factors ×2 к индивидуальным; AI agent specialist 32% / AI workforce manager 28% вакансий | опрос Microsoft |
| N11 | [Techademy: Future of Work with Agentic AI 2026–2030](https://www.techademy.com/future-of-work-with-agentic-ai) | 27.07.2026 | D | Таблица прогнозов с уровнем уверенности (шаблон для док. 02); gains 20–40% узкие / 5–15% широкие; human-in-the-loop reviewer — растущий класс; EU compliance к 2028 | обуч. платформа, мнения практика |
| N12 | [M Cast 2027 Trends Report](https://mcasttrends.com/wp-content/uploads/2026/10/M_Cast_2027_Trends_Report_Web.pdf) | 10.2026 | D | Control plane; «организационный актор»; длительность задач агента ×2 каждые 4–7 мес.; McKinsey 75% ролей — пересмотр | агентство/тренды |

### 2.2 Проектное управление (группа P7–P8)

| ID | Источник | Дата | Ур. | Ключевое | Ограничения |
|---|---|---|---|---|---|
| N13 | [Project Business in the Age of AI (AMU/GPM)](https://almamater.b-cdn.net/media/01-PROGRAMI/sl/dr/Projektni_management/docs/ameu-futurecompetences-web.pdf) | 2026 | C | 300 PM-профессионалов (Германия): замена задач 22%→52% (2030)→64% (2035) — **ожидания, не факт**; 59% отвергают утрату базовых компетенций; 89% — влияние на кадровые решения к 2030; PMO как enable (approved tools, validation, learning) | ожидания респондентов, не измерения |
| N14 | [IPMA: How AI Is Reshaping the PM Role](https://ipp.ipma.world/how-artificial-intelligence-is-reshaping-the-role-of-the-project-manager/) | 19.10.2026 | D | Смещение: интерпретация/лидерство/ governance вместо информации; validation как ядро; PMO не владеет всеми приложениями | экспертный обзор |
| N15 | [ServiceNow/Pearson Workforce Skills Forecast](https://www.servicenow.com/workflow/learn/ai-transform-technical-project-manager-role.html) | 25.09.2025 | C | +66 400 техPM в США за 5 лет (30 200 — ИИ-роли); 13,4 ч/нед экономии; 1/3 задач автоматизируется/дополняется; agentic — 6% автоматизации роли | модельный прогноз вендора |
| N16 | [Wellingtone, The State of Project Management 2026 (первичный PDF)](https://143758361.fs1.hubspotusercontent-eu1.net/hubfs/143758361/Wellingtone%20-%20The%20State%20of%20Project%20Management%20Report-1.pdf) + [страница отчёта](https://wellingtone.co.uk/publications/state-of-project-management-research/) | март 2026 (10-й ежегодный) | C | 72% ≥полудня/мес на отчёты; 44% недовольны текущим уровнем зрелости; 67% **ожидают** роста зоны PMO (ожидания, не факт); 36% проектов в срок | самонабор: сотни practitioner'ов, UK и международная выборка — **не перепись рынка**; 44% в пресс-релизе формулируется как «недовольство отчётностью PMO» — в основном отчёте «зрелостью» (принята формулировка отчёта) |
| N17 | [Stack Overflow: AI and PM](https://stackoverflow.blog/2026/12/07/ai-won-t-replace-project-managers-but-it-is-reshaping-how-work-gets-done/) | 07.12.2026 | D | Роль → интерпретация исключений; «в 2030 PM может стать entry-level с ИИ-ассистентами» — спорный тезис, сохранён как альтернатива | блог практика |

### 2.3 «Проверяемое изменение» вне ПО (группа P7, гипотеза H1)

| ID | Источник | Дата | Ур. | Ключевое | Ограничения |
|---|---|---|---|---|---|
| N18 | [Outcome-Based Contracting for Public Value (FAS)](https://fas.org/publication/outcome-based-contracting/) | 21.04.2026 | D/B | Миссионные исходы vs артефакты; decision rights; метрики управляют, не только контролируют; **осторожность с design метрик** (SSA-пример) | обзор практики США |
| N19 | [Performance-based contracting: meta-regression (JPART)](https://academic.oup.com/jpart/article/36/2/250/8403753) | 01.04.2026 | A | 38 исследований/740 наблюдений: outcome-фокус лучше process/output, но **настоящий эффект PBC «positive but small, not significant»**; performance paradox; риски гейминга | публичные закупки, качество данных исследований |
| N20 | [Outcome-based contracting for human services (Tomkinson)](https://www.humanlearning.systems/uploads/Outcomes-Based%20Contracting%20for%20human%20services%20-%20Tomkinson.pdf) | обзор до 2014+ | A/B | Платят за измеримое → неплатимые исходы не растут/ухудшаются; «parked» сложные клиенты; SIB-гейминг | старая база исследований |
| N21 | [Outcomes-based contracting (Oxford GoLab)](https://golab.bsg.ox.ac.uk/the-basics/outcomes-based-contracting/) | обзор | B/C | Смешанные результаты; реальные-time data → learn and improve; транзакционные изм. | обзор |
| N22 | [Contractual acrobatics: outcome specs (SIB)](https://www.tandfonline.com/doi/full/10.1080/14719037.2023.2244501) | 2023 | A | Спецификация исходов → возможность манипуляций; deadweight; контргруппы обязательны | соц. облигации, UK |

### 2.4 Образование (группа P10–P15)

| ID | Источник | Дата | Ур. | Ключевое | Ограничения |
|---|---|---|---|---|---|
| N23 | [OECD Digital Education Outlook 2026](https://www.oecd.org/en/publications/oecd-digital-education-outlook-2026_062a7394-en.html) | 01.2026 | A (синтез) | Türkiye: +48%/+127% на задании, **−17% после снятия** (только tutoring сохранил); −31% времени на планирование (Англия); TALIS 37%; augmentation > complementarity > replacement; collaborative learning — позитивно, но мало данных | синтез разнородных исследований |
| N24 | [OECD DEO 2026 (PDF, глава 4)](https://www.oecd.org/content/dam/oecd/en/publications/reports/2026/01/oecd-digital-education-outlook-2026_940e0dd8/062a7394-en.pdf) | 01.2026 | A | ITS/GenAI с педагогическим дизайном; co-design с учителями; риск «metacognitive laziness» | то же |
| N25 | [Национальная стратегия ИИ РФ до 2030 (разбор)](https://1seller.ru/natsionalnaya-strategiya-razvitiya-ii-do-2030-polnyj-razbor) | 03.04.2026 | E | ~1 трлн руб. нацпроекта 2025–30; 15,5 тыс. выпускников ИИ/год к 2030; 450 тыс. школьников на цифровых платформах; статус суверенной модели = ФСТЭК+ФСБ | разбор третьей стороны; сверить с первоисточником норматива |
| N26 | [Коммерсантъ: российские вузы готовят ИИ-специалистов](https://www.kommersant.ru/doc/9110962) | 18.11.2026 | C/E | 22 вуза 2025–30; закон о развитии ИИ в силе с 01.09.2026; первый выпуск 2029–30; 12 индустриальных партнёров у Плеханова | пресс |
| N27 | [Коммерсантъ: нацплан внедрения ИИ 2027–2030 одобрен](https://www.kommersant.ru/doc/8991843) | 02.10.2026 | E | 170+ показателей, 16 отраслей, 32 ведомства; обязательные/добровольные показатели регионов; онлайн-мониторинг | пресс со ссылкой на источник |
| N28 | [Кадры и образование в цифровой экономике РФ (Т-Адвисер)](https://www.tadviser.ru/index.php/Статья:Кадры_и_образование_в_цифровой_экономике_России) | 21.07.2026 | C/E | Топ-ИТ/Топ-ИИ: 3 500 + 10 200 выпускников к 2030; 13,3 + 14,6 млрд руб.; 1,7 тыс. преподавателей | сводка, сверять с первоисточниками |

### 2.5 Прочее

| ID | Источник | Дата | Ур. | Ключевое | Ограничения |
|---|---|---|---|---|---|
| N29 | [Predictions 2027: AI-and-human adjacent (IT Brief)](https://itbrief.ca/story/predictions-2027-why-the-future-of-work-is-ai-and-human-adjacent) | 09.11.2026 | D | 74% ожидают redesign процессов за 4 года; 61% — autonomous с oversight; 5% готовы; 75% — collaboration > automation | пересказ Deloitte/Microsoft |
| N30 | [Project Management Trends 2027 (DoITify)](https://doitify.com/planning/project-management-trends-2027/) | 21.08.2026 | D | human-agent ratio; сценарии экономии PMO; 2027 — управление соотношением людей и агентов | агентство |

## 3. Контрпоиск (зафиксированные негативные/противоречащие данные)

1. JPART: эффект outcome-контрактов «small, not significant» (N19) — против упрощённой гипотезы «результаты вместо активностей».
2. Gartner: >40% свёртываний (N9) — против линейного прогноза внедрения.
3. Writer: 97% deploy vs 23% значимого ROI (N4) — разрыв между использованием и ценностью.
4. Genpact: 79% prod vs 20% широкого применения (N4) — разрыв масштаба.
5. OECD: −17% после снятия ИИ (N23) — против «обучение через ИИ без дизайна».
6. 93/7 инвестиции tech/люди + 5% готовности процессов (N6) — против автоматической реструктуризации.
7. 59% PM отвергают утрату базовых компетенций (N13) — против тезиса «исчезновения профессий».
8. Lumina: 34% «найм вырос» vs Stanford −19% — сохранено как противоречие (пред. исследование).

## 4. Сводка по уровням

- **A:** ~6 (JPART, Tomkinson, OECD-синтез, SIB-спецификация + переиспользованные мета/MDRC/Saarinen).
- **B:** ~5 (FAS/OBC-практика, ServiceNow-модель*, PMO-практика).
- **C:** ~15 (опросы внедрения, PM-опрос, Коммерсантъ, WTI).
- **D:** ~12 (экспертные позиции, агрегаторы, вендорские интерпретации).
- **E:** ~5 (прогнозы IDC/Gartner/нацплан РФ).
- Вторичных пересказов: ~10 (помечены) — для ключевых выводов использованы первичные, где доступны; прогнозы Gartner/IDC — через пересказ, оговорено в тексте.

**Проверка ссылок:** выборочно перепроверены 4 ключевых источника предыдущего исследования (MDRC, WEF, Sheffield, umbrella review — 4/4 живы, 21.12.2026); новые URL — из живых поисковых результатов 21.12.2026, повторно не открывались (оговорено в док. 00 §7 пред. иссл.).

## 5. Карта идентификаторов в тексте и статус проверки (редакция после аудита, 21.12.2026)

Идентификаторы `[D-…]` в доках 00–03 указывают на эту таблицу. **Статус:** «проверено 21.12.2026» — страница открыта и сверена в этой итерации; «первичный, из пред. иссл.» — уже проверен ранее; «пересказ» — вторичный, помечен.

| ID | Источник (первоисточник, если есть) | Статус 21.12.2026 |
|---|---|---|
| D-WEF | [WEF FoJ 2027](https://www.weforum.org/publications/the-future-of-jobs-report-2027) + [jobs outlook](https://www.weforum.org/publications/the-future-of-jobs-report-2027/2-jobs-outlook): 217/128/+89 — **пять макротрендов** к 2032; AI literacy 53%; 64/100 обучаются, 14 — без обучения; 40% смены навыков/5 лет | ✅ проверено (fetch 21.12.2026, ранее в сессии) |
| D-STAN | [Stanford Digital Economy Lab, Canaries Aug 2026](https://digitaleconomy.stanford.edu/news/canariesaug26/) (Brynjolfsson/Chandar/Chen, ADP): 19% vs контрфакт, −11% в уровнях, снижение найма, «descriptive, not causal» | ✅ проверено (fetch 21.12.2026) |
| D-DEL | [Deloitte, AI agents in the human workplace](https://www.deloitte.com/us/en/insights/topics/technology-management/ai-agents-human-workplace.html) (10.09.2026): 4 сценария; **25% трансц. эффект / 30% перепроектируют / 37% поверхностно / 21% зрелая governance, 3 235 руководителей, 24 страны** — цифры по первичной проверке аудита; 93/7; ~70% барьер; 64%/5%; TrustID 3.8× | ✅ страница проверена (fetch 21.12.2026); численная четвёрка 25/30/37/21 и выборка — по проверке аудита первоисточника |
| D-GAR | [Gartner press release 25.06.2025](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) | ✅ проверено (поиск первичного URL + Reuters 21.12.2026) |
| D-IDC | IDC FutureScape 2027 (через [пересказ](https://markets.businessinsider.com/news/stocks/idc-futurescape-2027-predicts-60-of-enterprises-will-run-a-majority-of-their-business-processes-ai-first-by-2029-up-from-13-in-2026-1036672063)): 60% AI-first/2029; 70% verification/2028; 30% entry/mid → supervision/2029 | пересказ (первичный PDF IDC не открывался) — помечен |
| D-WEL | [Wellingtone 2026 PDF](https://143758361.fs1.hubspotusercontent-eu1.net/hubfs/143758361/Wellingtone%20-%20The%20State%20of%20Project%20Management%20Report-1.pdf) | ✅ проверено (поиск первичного PDF 21.12.2026) |
| D-OECD | [OECD Digital Education Outlook 2026](https://www.oecd.org/en/publications/oecd-digital-education-outlook-2026_062a7394-en.html) (Türkiye −17%; TALIS 37%; augmentation) | первичный, из пред. иссл. (сверено частично 21.12.2026) |
| D-ACT | [EU: Navigating the AI Act](https://digital-strategy.ec.europa.eu/en/faqs/navigating-ai-act) + [AI Act Service Desk](https://ai-act-service-desk.ec.europa.eu/): Digital Omnibus Reg. (EU) 2026/1744 в силе с 27.07.2026; high-risk Annex III — 02.12.2027; Annex I — 02.08.2028; **агентов как категории нет** | ✅ проверено (поиск + fetch 21.12.2026) |
| D-R1 | [243-ФЗ от 26.07.2026, kremlin.ru](http://www.kremlin.ru/acts/bank/53467/print) + [КонсультантПлюс, ст. 13](https://www.consultant.ru/document/cons_doc_LAW_540336/fd579bab6d649f96d270e87b4b2a6f5865f3855b/): предмет — большие фундаментальные модели (≥1 млрд параметров); в силе 01.09.2026, ст. 8–10 — 01.03.2027 | ✅ проверено (поиск первичных 21.12.2026) |
| D-R2 | [Коммерсантъ 02.10.2026](https://www.kommersant.ru/doc/8991843): **проект** нацплана одобрен подкомиссией, три блока, 170+ показателей | ✅ проверено (поиск, 21.12.2026) — статус «проект» подтверждён |
| D-R3/D-R4/D-R5 | Нацистратегия (разбор 1seller.ru — пересказ норматива), Коммерсантъ 18.11.2026 (22 вуза), Т-Адвисер (Топ-ИТ/Топ-ИИ) | пересказы/пресс — помечены; сверять с первоисточниками нормативов |
| D-NACE, D-BG, D-PWC, D-LUM, D-DEVB, D-FAR, D-SND, D-GEN, D-WRI, D-CREW, D-DEV, D-LANG, D-MS, D-TEC, D-MC, D-PMI, D-FAS, D-JPART, D-IPM, D-UMB, D-WIL, D-SAA, D-SHE, D-PMI | см. N1–N30 и реестры предыдущих исследований | вторичные/вендорские помечены в §2; JPART/FAS/OECD — первичные |
| D-PRI | Практика «программа как продукт» (needs → pilot → feedback → update) — синтез из `educational-organization-ai-transformation/03` и PMO-литературы; не отдельное эмпирическое исследование | косвенная практика (D) — помечена |
| D-REG2 | Реестры предыдущих исследований (`agentic-it-management/07`, `educational…/13`) | первичный, 18/18 и 4/4 проверки |

**Правило после аудита:** проценты из разных исследований не складываются в один диапазон; «65–95% использования» заменено на раздельные метрики с определениями (док. 01 §1.1).
