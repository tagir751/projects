# Реестр источников и атрибуции

**Дата повторной проверки:** 21.12.2026. **Область:** утверждения, фактически использованные в док. 00–03, методологические исключения и отдельный журнал исправленных заявлений. Первый аудит `05` сохранён без изменений; фактический статус этой проверки — в `06_AUDIT_RECHECK_2026-12-21.md`.

## 1. Как читать реестр

- **«Проверено»** означает: в этой итерации открыта первичная страница/PDF и сверена **конкретная формулировка**, дата, выборка и знаменатель. Это не подтверждение причинности, репрезентативности или истинности прогноза.
- **«Частично»** означает: проверены не все chunks, есть внутреннее расхождение или не закрыт знаменатель. Источник не используется для более сильного вывода, чем указано.
- Дата публикации и даты поля разделены. **«Не раскрыто»** означает отсутствие сведений в прочитанном первичном тексте, а не нулевую выборку.
- Опрос или telemetry вендора — первичный источник **его собственных данных**, но не независимое подтверждение рынка. Прогноз аналитика — позиция аналитика, не наблюдённый факт. Официальный FAQ — официальное разъяснение, не замена consolidated law и юридическому заключению.
- Нужно различать **издания одного серии отчётов**. В частности, январский и октябрьский Deloitte State of AI имеют разные выборки и даты поля; текущий landing может относиться к более позднему изданию, чем press release.
- Generic ID `D-IDC`, `D-MS`, `D-DEL`, `D-ACT`, `D-FAR` в док. 00–03 не используются. Каждый ID ниже обозначает конкретный источник и ограниченный набор метрик. Background-only ID не является доказательством активного прогноза.

## 2. Карта прогнозов и источников

| Элемент док. 00–03 | Используемые ID |
|---|---|
| Текущая реальность в док. 00–01 | D-LANG, D-GEN, D-DEL-STATEAI, D-DEL-STATEAI-OCT, D-WRI, D-FAROS, D-MS-WTI2026, D-STAN, D-NACE |
| P1 / В12 | D-STAN, D-NACE, D-WIL |
| P2 | D-MS-WTI2026, D-FAROS, D-NACE |
| P3 | D-IDC-WORKFORCE, D-FAROS |
| P4 | D-WEF |
| P5 | D-GAR, D-GEN, D-WRI, D-DEL-STATEAI |
| P6 | D-GEN, D-LANG |
| P7 / В4 | D-JPART, D-FAS, D-R2, D-R4, D-R5 |
| P8 / В6 | D-WEL |
| P9 | D-EU-ANNEX, D-EU-ART6, D-EU-FAQ, D-R1, D-R4 |
| P10 / В1–В2 | D-PNAS, D-OECD |
| P11 | D-UMB, D-WIL |
| P12 | D-OECD |
| P13 / В7 | D-WEF, D-R3, D-R4 |
| P14 / В13 | D-R1, D-R2, D-R4, D-R5 |
| P15 | D-REG2 — только контекст отсутствия собранного реестра, не доказательство частоты |
| Сценарии док. 01 §5 | D-DEL-GOV, D-WEF, D-GAR, D-FAROS, D-JPART, D-UMB, D-IDC-AIFIRST |
| Методологические исключения | D-CREW и D-MS-WTI2025 используются только чтобы зафиксировать исправленные атрибуции, не как числовая опора прогнозов |
| Принципы/гипотезы док. 03 | Внешние ID обосновывают только матрицу А; Б1–Б10 — авторские принципы; В1–В13 — гипотезы, а не результаты источников |

## 3. Реестр источников

### 3.1 Внедрение, производительность, труд и навыки

#### D-STAN — Stanford Digital Economy Lab / ADP, Canaries in the Coal Mine
- **Источники:** https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/ ; PDF https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf
- **Даты:** revised August 12, 2026; данные ADP до June 2026. Предыдущая версия — 2025; сравнение 15% и 19% использует один и тот же описательный kept-pace measure на разных data vintages.
- **Выборка:** anonymized administrative payroll data ADP; analysis sample — balanced panel фирм, наблюдаемых ежемесячно January 2021–June 2026, примерно **3,5–5 млн full-time работников в месяц**, США; full-time workers under 70 с positive earnings. ADP обслуживает более 26 млн работников, но это не знаменатель analysis sample. Для проверки pre-trends используется отдельный panel с January 2018.
- **Используемые результаты:** занятость workers 22–25 в AI-exposed occupations на **19% ниже уровня, если бы она сохраняла темп менее экспонированных peers** на June 2026; на July 2025 data vintage тот же measure был 15%. В levels за November 2022–June 2026 занятость этой возрастной группы в двух наиболее exposed quintiles снизилась примерно на 11%, а в трёх наименее exposed выросла примерно на 10%. Divergence operates primarily through reduced hiring, not increased separations. Авторы также сообщают об отсутствии widespread economy-wide displacement в их данных.
- **Ограничения/статус:** **primary landing и PDF chunks 0–3, 8–10 проверены; chunks 4–7 и Online Appendix не читаны построчно**. Это working paper и ранние **descriptive indicators**, не causal estimates; авторы явно не делают прогноз будущего. Есть divergent pre-trends, attenuation при контроле образования и различия с national benchmarks. Job titles отсутствуют примерно у 30% sample с последующей imputation; balanced panel учитывает только непрерывно наблюдаемые фирмы (survivorship limitation); ADP sample overrepresents manufacturing/wholesale и крупные фирмы, few firms <10 сотрудников. 19% нельзя называть причинным эффектом ИИ, сокращением всех junior-вакансий или прогнозом на 2029.

#### D-LANG — LangChain, State of Agent Engineering
- **Источник:** https://www.langchain.com/2026-state-of-agent-engineering
- **Даты:** публикация 12.06.2026; public survey 18.11–02.12.2025.
- **Выборка:** 1 340 ответов; self-selected professionals; 63% technology, 49% в организациях <100 сотрудников, 9% в организациях 10 000+.
- **Используемые показатели:** 57,3% респондентов имеют агентов в production; ещё 30,4% actively developing с concrete plans; 89% implemented some observability, 62% detailed tracing; 52,4% running offline evaluations и 37,3% online evaluations.
- **Ограничения/статус:** **проверено по первичной странице chunks 0–1 и methodology**. Это не доля всех организаций; страница местами говорит «respondents», местами «organizations», поэтому в пакете используется осторожное «респонденты». Vendor interest: LangChain/LangSmith.

#### D-GEN — Genpact, Autonomy in Practice
- **Источник:** https://www.genpact.com/content/dam/genpact/web/insight/documents/autonomy-in-practice.pdf.coredownload.inline.pdf
- **Даты:** отчёт 2026; funded initiatives оцениваются за предыдущие 24 месяца; точные даты поля в доступном тексте не подтверждены.
- **Выборка:** 2 005 global enterprise executives, 17 отраслей, supplemented by interviews. Для Figure 10 указан range **1 584–2 005** global enterprise executives; human/agent data excludes respondents who have not deployed agents. Точный n varies by question, поэтому 1 584 нельзя объявлять единым subset для всех human/agent metrics.
- **Используемые показатели:** 79% report agents live in production = 27% isolated + 32% across some functions + 20% broadly/consistently across functions; 17% pilots/POC, 4% planning. Weighted average **49% funded AI initiatives delivered originally expected business value**; это не «49% инициатив» как доля респондентов. Отдельно 15% fully linked AI investment to P&L; **49% относится только к Leaders** для full P&L integration, а не ко всей выборке и не к expected value. Governance: 51% at deployment + periodic monitoring, 17% embedded across lifecycle; RAI: 49% controls at deployment without dynamic enforcement, 21% real-time guardrails + continuous monitoring; только 20% имеют dedicated named agent owner. Leaders versus rest: 47%/11% lifecycle governance и 49%/7% P&L-integrated value metrics — отдельные subgroup metrics.
- **Ограничения/статус:** **проверены cited passages в primary PDF chunks 0–8**. Self-report, vendor research и vendor-defined Leaders/AI Maturity Index; нет независимой проверки reported value. Полная methodology и точные field dates в доступном parsed text не подтверждены, поэтому не добавлять число функций или дату опроса.

#### D-WRI — WRITER / Workplace Intelligence AI Adoption Survey
- **Источники:** https://go.writer.com/ai-adoption-enterprise-2026 и связанный PDF https://go.writer.com/hubfs/pdfs/ai-adoption-survey-2026-wpi.pdf ; ранее также https://writer.com/blog/enterprise-ai-adoption-2026/
- **Даты:** landing/report 2026; blog 07.04.2026; точные даты поля на прочитанном landing не указаны.
- **Выборка:** 2 400 knowledge workers в US, UK, France, Germany, Australia: 1 200 C-suite + 1 200 employees; response rate и веса на landing не раскрыты.
- **Используемый показатель:** **23% компаний видят значимый ROI от AI agents**. На том же landing 97% относится к **employees, которые лично получают пользу от ИИ**, а не к deployment.
- **Ограничения/статус:** **частично**: primary landing прочитан, полный PDF/questionnaire не проверен построчно. Vendor-selected sample. Более ранняя формулировка blog «97% executives report deployment» не смешивается с current landing и не используется до сверки questionnaire.

#### D-CREW — CrewAI 2026 State of Agentic AI Survey, primary release
- **Источник:** https://www.businesswire.com/news/home/20260211693427/en/Agentic-AI-Reaches-Tipping-Point-100-of-Enterprises-Plan-to-Expand-Adoption-in-2026-New-CrewAI-Survey-Finds
- **Даты:** release 11.02.2026; даты поля в release не указаны.
- **Выборка:** 500 C-level executives/senior leaders; организации с revenue $100M+ и 5 000+ employees; семь global regions.
- **Показатели только для журнала различий:** 65% currently using AI agents; 81% fully adopted or actively scaling; 100% plan expansion in 2026; **74% считают production deployment critical priority/strategic imperative**, а не 74% уже в production; 34% выбирают security/governance как top evaluation factor.
- **Ограничения/статус:** **проверено по primary vendor release**. Self-report и vendor interest. В док. 00–03 CrewAI не является количественной опорой; ID нужен чтобы зафиксировать исправление DevFeed.

#### D-FAROS — Faros AI Engineering Impact Report
- **Источник:** https://243608892.fs1.hubspotusercontent-na2.net/hubfs/243608892/AI_Engineering_Impact_Report_July_2025_Faros_AI.pdf
- **Даты:** July 2025 report; versioning note — analysis as of June 2025; telemetry до двух лет.
- **Выборка:** 1 255 teams, >10 000 developers; сравнение двух кварталов с низким и высоким AI adoption; correlations reported only для metrics с data from ≥6 companies и p<0.05; точное общее число компаний в использованном excerpt не указано.
- **Используемые показатели:** average low→high AI change: +21,4% task throughput/dev, +97,8% PR merge rate/dev, **+91,1% median PR review time**, +154,7% PR size, +9,1% bugs/dev. Team DORA signals смешанные/ограниченные: deployment frequency slightly positive, lead time longer, change failure rate и MTTR flat; no significant company-level improvement обнаружено.
- **Ограничения/статус:** **проверено по первичному PDF chunks 0–2**. Spearman correlations, within-company standardization, outlier/coverage exclusions; vendor telemetry, не RCT и не causal estimate. **+91,1% — median review time, не количество review-задач; прежние 64% удалены.** Утверждение о bottleneck является интерпретацией вендора, а не доказанным causal mechanism.

#### D-MS-WTI2026 — Microsoft Work Trend Index 2026
- **Источник:** https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization
- **Даты:** публикация 05.05.2026. Methodology: online survey Edelman Data x Intelligence, **18.02–07.04.2026**. Отдельные charts на странице указывают **18.02–20.04.2026**.
- **Выборка:** 20 000 full-time/self-employed knowledge workers, использующих AI at work, 10 markets, по 2 000 на рынок; AI users screened to exclude «never/don't know». Отдельные analysis samples: 16 971 для readiness index, 19 854 для AI Impact; separate Microsoft People Science survey n=1 800, July 2025, не смешивать с WTI n=20 000.
- **Используемые показатели:** 50% называют quality control of AI output и 46% critical thinking более важными human skills по мере роста ИИ; это perceived importance, не вакансии и не measured behaviour. 86% say AI output — starting point и они stay responsible for thinking (дополнительный self-report, не использован как факт поведения).
- **Ограничения/статус:** **частично из-за внутреннего расхождения дат поля**: methodology до 07.04, charts до 20.04; точная единая дата окончания не утверждается. Self-report, vendor survey; organizational/AI-impact associations не causal. Microsoft 365 telemetry March 2025–March 2026 — отдельный источник внутри страницы, не опрос n=20 000.

#### D-MS-WTI2025 — Microsoft Work Trend Index 2025, background-only
- **Источник:** https://www.microsoft.com/en-us/worklab/work-trend-index/2025-the-year-the-frontier-firm-is-born
- **Даты:** report April 2025 (page dated 23.04.2025); основное поле **06.02–24.03.2025**; отдельный US sample n=4 500.
- **Выборка:** 31 000 full-time/self-employed knowledge workers в 31 market, по 1 000 на market; отдельно US n=4 500. Audiences leaders, managers и employees различаются; методики разных cuts не объединять.
- **Статус использования:** **background-only; числовые показатели не используются в активных прогнозах док. 00–03**. Primary page содержит отдельные вопросы: 78% leaders considering hiring for AI-specific roles; 33% leaders considering headcount reductions среди top three workforce strategies на следующие 12–18 месяцев; 28% managers considering hiring AI workforce managers. В body указано 32% plan to hire AI agent specialists, но endnote 4 перечисляет AI Agent Specialist **30%** — внутреннее расхождение не разрешено.
- **Исправление:** прежние формулировки «28% leaders planned to hire specialized AI roles» и «32% planned to reduce headcount» **неверны** и исключены. Даже корректно прочитанные intentions не являются вакансиями, состоявшимся наймом/увольнениями или прогнозом на 2027–2030. Подробности — в §5.

#### D-NACE — NACE, Demand for AI Skills in Entry-Level Jobs
- **Источник:** https://www.naceweb.org/job-market/trends-and-predictions/demand-for-ai-skills-in-entry-level-jobs-nearly-triples-since-fall-2025/
- **Даты:** публикация 20.04.2026; Job Outlook 2026 Spring Update field 12.02–17.03.2026.
- **Выборка:** 185 total respondents: 142 NACE employer members (19,9% eligible member respondents) + 43 nonmember companies; спонсор Jobscan; расчёт по числу ответивших на конкретный вопрос.
- **Используемые показатели:** по оценке работодателей более 1/3 **entry-level jobs/позиций** требуют AI skills; спрос почти утроился с осени 2025; 28% ищут early-career AI users. Контрсигналы в той же статье: только 11% обсуждают замену ИИ некоторых позиций, а более половины сообщают, что ИИ не сокращает задачи entry-level workers.
- **Ограничения/статус:** **проверено по primary article chunks 0–1 и methodology**. Небольшая выборка работодателей, не census вакансий и не анализ всех job postings; «требуют AI skills» не равно «требуют проверку ИИ-выводов». Все результаты — perceptions работодателей, включая контрсигналы; NACE не доказывает ни замещение, ни его отсутствие.

#### D-WEF — World Economic Forum, Future of Jobs Report 2027
- **Источники:** https://www.weforum.org/publications/the-future-of-jobs-report-2027 ; https://www.weforum.org/publications/the-future-of-jobs-report-2027/annex-report-methodology ; https://www.weforum.org/publications/the-future-of-jobs-report-2027/preface
- **Даты:** публикация 03.12.2026; field May–September 2026; прогнозный горизонт 2027–2032.
- **Выборка:** **1 568 unique responses**, >24 млн работников, 28 отраслей, 55 экономик; target — крупные multinational/national работодатели с минимум 500 сотрудников; малый бизнес и informal sector вне scope; economy/industry minimum n=20 для включённых cuts. **N=1 250 относится только к регрессии skill disruption в главе 3**, где организации ответили на все relevant questions и указали industry/economy headquarters; это не общий analysis sample для всех показателей.
- **Используемые показатели:** работодатели ожидают к 2032 **217 млн созданных и 128 млн вытесненных jobs от пяти макротрендов**, net +89 млн; отдельный modelled AI component **+0,4 млн net**. Ожидают изменение **40% core skills** за пять лет; из условных 100 работников **64** нуждаются в training к 2032, из них 14 unlikely to receive relevant training. Ожидают some form of workplace AI deployment в **79% ролей к 2032**: около 40% task/workflow augmentation под oversight + ещё 38% более автономные формы (опубликованная сумма округлена). AI literacy и AI/automation/data application занимают первое и второе места среди core skills для 2027; отдельно 82% employers ожидают increased use AI literacy к 2032.
- **Ограничения/статус:** **проверены primary report chunks 0–1, preface и methodology chunks 0–4**. Это expectations/modelled estimates крупных работодателей, не наблюдённые jobs и не прогноз только до 2030. **53% AI literacy не подтверждено**: 53% в report относится к observing risk of skill erosion, поэтому прежняя атрибуция исключена.

### 3.2 IDC — четыре отдельных прогноза

Общее ограничение для D-IDC-*: первичные canonical definition pages датированы **October 2026** в supporting evidence и прочитаны 21.12.2026. Это **прогнозы IDC**, не измеренные baseline. На страницах перечислены отдельные опросы, но не раскрыта единая выборка/модель для каждого прогноза; нельзя автоматически приписывать им blog survey n=1 146 или любой другой n.

#### D-IDC-WORKFORCE — роли entry/mid
- **Источник:** https://www.idc.com/resource-center/definitions/what-is-a-human-agent-workforce/ ; IDC FutureScape #US54822326, October 2026.
- **Показатель:** к 2029 G2000 enterprises сдвинут **30% entry- and midlevel execution roles** от individual task execution к agent-supervision/orchestration.
- **Знаменатель/ограничение:** **roles в G2000**, не задачи, не все работники, не вакансии и не новая профессия. Отдельно на странице: >60% enterprises ≥1 000 сотрудников имеют agents in production по IDC Agentic AI and Digital Labor Survey, November 2025, **n=465**; этот n относится только к указанному отдельному показателю, не автоматически к 30% forecast. Также приведены 43%→3% organizations assigning no workload (surveys August 2025/May 2026), но в пакете не используются.
- **Статус:** **прогноз проверен дословно по primary page; метод прогноза не раскрыт на странице**.

#### D-IDC-CHANGE — formal change tracking
- **Источники:** https://www.idc.com/resource-center/definitions/what-is-a-human-agent-workforce/ и https://www.idc.com/resource-center/definitions/what-is-agent-lineage-and-decision-trace/
- **Показатель:** **60% global enterprises** будут mandating formal change tracking for agentic AI workloads к 2027.
- **Ограничение:** прогноз, не текущая доля и не «continuous verification 14%→70%». Выборка/модель для 60% на страницах не раскрыты.
- **Статус:** **проверено по двум primary pages**.

#### D-IDC-LINEAGE — agent lineage
- **Источник:** https://www.idc.com/resource-center/definitions/what-is-agent-lineage-and-decision-trace/ ; IDC FutureScape #US54978626, October 2026.
- **Показатель:** **45% G2000** будут require agent lineage, связывающий binding actions с verifiable identity, model/data provenance и decision trace, к 2028.
- **Ограничение:** прогноз и специфический G2000 denominator; не все предприятия и не текущее наличие lineage. Выборка/модель не раскрыты.
- **Статус:** **проверено по primary page**.

#### D-IDC-AIFIRST — AI-first enterprise
- **Источник:** https://www.idc.com/resource-center/definitions/what-is-an-ai-first-enterprise/ ; IDC FutureScape #US54818326 и #US55001626, October 2026.
- **Показатель:** **60% enterprises** будут AI-first к 2029 против **13% в 2026**.
- **Точное определение:** AI-first означает, что **majority бизнес-процессов** начинаются с AI agents как default, а люди assist/provide oversight. Страница прямо говорит, что prediction text **не задаёт numeric threshold или список процессов**, которые должны counted; поэтому нельзя добавлять собственный порог, но и нельзя отрицать само определение majority.
- **Ограничение:** formula «enterprises», не специально G2000; география/выборка/модель для 60%/13% в прочитанном text не раскрыты. Не смешивать с 30% roles, 60% change tracking и 45% lineage.
- **Статус:** **проверено по primary page; прогноз, не факт**.

### 3.3 Deloitte — три разных опроса/издания

#### D-DEL-STATEAI — State of AI in the Enterprise, январская волна
- **Источник:** https://www.deloitte.com/us/en/about/press-room/state-of-ai-report-2026.html
- **Даты:** press release 21.01.2026; field August–September 2025.
- **Выборка:** 3 235 business and IT leaders, 24 страны, шесть отраслей; director–C-suite с direct involvement в AI initiatives.
- **Используемые показатели по press release:** 34% компаний reporting using AI to “deeply transform” business; 30% redesigning key processes around AI; 37% surface-level use с little/no change to underlying business processes. Отдельно 25% leaders report transformative effect; 25% respondents moved **≥40% своих AI pilots** into production; close to three-quarters/~74% **plan to deploy agentic AI within two years**. Press release: **21% of those companies** — компании, планирующие deployment, — report mature agent governance; это не 21% всех 3 235. Точный unweighted n подвыборки не дан.
- **Ограничения/статус:** **primary press release проверен**. Полный январский PDF по прежней ссылке не получен (`fetch failed`), поэтому не утверждается проверка всех figures и не добавляются собственные выводы о figure 3 или rounding. Показатели нельзя складывать или считать взаимоисключающими. Октябрский n=3 500/25 стран относится к отдельному D-DEL-STATEAI-OCT, а readiness n=501 — к D-DEL-GOV.

#### D-DEL-STATEAI-OCT — State of AI in the Enterprise, октябрьская волна
- **Источники:** PDF https://www.deloitte.com/content/dam/assets-zone3/us/en/docs/services/consulting/2026/the-state-of-ai-in-the-enterprise-2026.pdf ; текущий landing https://www.deloitte.com/us/en/what-we-do/capabilities/applied-artificial-intelligence/content/state-of-ai-in-the-enterprise.html
- **Даты:** report October 2026; field May–June 2026.
- **Выборка:** 3 500 senior leaders, 25 стран, шесть отраслей; board/C-suite/president/VP/director levels, roughly evenly IT и line-of-business; **все participating companies имеют одну или более working AI implementations в daily use**; supplemented by 15 interviews.
- **Используемые показатели:** **25%** are deeply transforming the business; PDF прямо говорит, что это **down from 34% in the January report**.
- **Ограничения/статус:** **primary PDF chunks 0–1, 5–6 и landing проверены; весь PDF не читан построчно**. Не смешивать с январскими n=3 235/24 странами, readiness n=501 или более старыми Tech Trends. Screening «working AI implementations» ограничивает обобщение на компании без внедрённого AI.

#### D-DEL-GOV — Deloitte Agentic AI Readiness Survey
- **Источник:** https://www.deloitte.com/us/en/about/press-room/deloitte-survey-examines-ai-readiness-agentic-ai-success.html ; связанный report https://www.deloitte.com/us/en/insights/industry/technology/path-to-agentic-transformation.html
- **Даты:** press release 12.08.2026; field April–June 2026.
- **Выборка:** 501 US senior manager–C-suite, пять отраслей; 55% technology-focused functional leaders, 45% line-of-business/other; +20 интервью. Methodology говорит, что все participating organizations должны были минимум pilot agentic AI solutions. В том же release отдельно reported 42% tested/deployed AI agents — формулировки screening и result не полностью согласованы, поэтому adoption rate из них не выводится.
- **Используемые показатели:** 70% don’t feel they can trust/govern agents; 72% lack unified accessible data; 67% integration too costly/complex; **21% business-process readiness**, отдельно 5% highly prepared (не выводить неподтверждённые 16% prepared). **74%** ожидают, что в течение четырёх лет nearly half процессов будут redesigned/rebuilt around AI agents; отдельно **31%** ожидают redesign **majority** процессов в течение двух лет. **61%** ожидают, что most AI agents будут generally autonomous с human oversight; **75%** agree human collaboration создаёт больше value, чем automation alone; 15% scaled orchestrated cross-functional multi-agent adoption.
- **Ограничения/статус:** **проверено по primary release chunks 0–1**. Ожидания не реализация; US/пять отраслей/специальный screening ограничивают обобщение. Внутреннее расхождение all-piloting versus 42% зафиксировано и остаётся ограничением.

### 3.4 Gartner

#### D-GAR — отмена agentic AI projects
- **Источник:** https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027
- **Дата:** 25.06.2025.
- **Показатель:** Gartner **predicts more than 40% of agentic AI projects will be canceled by the end of 2027** из-за escalating costs, unclear business value или inadequate risk controls.
- **Выборка/ограничение:** это аналитический прогноз, не измеренная доля. Poll January 2025 n=3 412 webinar attendees на странице относится к отдельным вопросам и **не является методологической основой этого прогноза**. Не добавлять «projects именно 2026 года».
- **Статус:** **проверено по primary press release**.

### 3.5 Outcome-based contracting

#### D-JPART — Bel, Espaillat & Esteve, meta-regression
- **Источники:** https://academic.oup.com/jpart/article/36/2/250/8403753 ; открытый manuscript https://discovery.ucl.ac.uk/id/eprint/10222760/1/Esteve_muaf037.pdf ; DOI 10.1093/jopart/muaf037
- **Даты:** advance access 23.12.2025; journal volume 36(2), April 2026, pages 250–266. Studies published up to 2024; final check January 2025.
- **Выборка:** в abstract — 38 empirical studies, 740 observations, 10 public-service areas; predominantly publicly funded и contractually managed public-sector PBC; counterfactual required. В **Table 4 указано N=739 и 37 studies/clusters**; эти знаменатели нельзя подменять друг другом.
- **Используемые результаты:** пустая CRVE model — coefficient **0,008, p=0,303, CI −0,0076…0,02389**, positive but not statistically significant. Наивный pooled DL estimate в forest plot — 0,03, p<0,000, но авторы прямо говорят, что он assumes independent effect sizes и не recommended для inferences. В adjusted model baseline constant — 0,1187 (p=0,008 CRVE; p=0,005 GEE); process/output measures имеют коэффициент **−0,0382** относительно outcome/impact (p=0,029 CRVE; p=0,023 GEE), robustness на уровне 5–10%. Описательно 48% effects не значимы. Поэтому нельзя без оговорки писать «общий эффект PBC не значим» или «PBC доказанно работает».
- **Ограничения/статус:** **проверены primary UCL manuscript chunks 0–1, 6–8 и OUP metadata**. Public outsourcing не равен школьному проекту; meta-regression не доказывает, что outcome metrics всегда лучше, и результат зависит от модели, moderators и specification.

#### D-FAS — Federation of American Scientists, Outcome-Based Contracting
- **Источник:** https://fas.org/publication/outcome-based-contracting/
- **Дата:** 21.04.2026.
- **Используемое содержание:** описания outcome-based contracting для public value: mission outcomes вместо artifacts, decision rights, metrics и design risks.
- **Ограничения/статус:** **проверено как primary conceptual/practice overview**. Это не empirical estimate роста adoption и не доказательство эффекта; sample для эффекта не применим.

### 3.6 Образование и learning

#### D-PNAS — Bastani et al., Generative AI without guardrails can harm learning
- **Источники:** https://www.pnas.org/doi/10.1073/pnas.2422633122 ; correction https://www.pnas.org/doi/10.1073/pnas.2518204122
- **Даты:** article 25.06.2025, 122(26), e2422633122; field Fall 2023 (2023–2024 academic year); correction 20.08.2025 исправляет affiliation Осберта Бастани, не результаты.
- **Выборка:** nearly 1 000 students в grades 9–11, about 50 classes, одна large high school в Türkiye; математика; четыре 90-minute sessions; 2 848 student-session observations в main Table 1; classroom-level assignment to control/GPT Base/GPT Tutor; honors classes excluded from main sample.
- **Используемые результаты:** assisted practice versus control: GPT Base +48%, GPT Tutor +127%. Subsequent **unassisted closed-book/closed-laptop exam**: GPT Base −0,054 normalized score = −17% против control mean 0,321, p<0,05; GPT Tutor −0,004, statistically indistinguishable from control, **не положительный learning effect**. Exam — immediate conceptually similar near-transfer в той же сессии.
- **Ограничения/статус:** **проверены primary article chunks 0–5, включая methods и main Table 1, и correction**. Один предмет, одна школа, короткий горизонт, GPT-4 era; нельзя обобщать на все предметы/модели или утверждать, что tutoring доказал learning gain.

#### D-OECD — OECD Digital Education Outlook 2026
- **Источники:** https://www.oecd.org/en/publications/oecd-digital-education-outlook-2026_062a7394-en.html ; PDF https://www.oecd.org/content/dam/oecd/en/publications/reports/2026/01/oecd-digital-education-outlook-2026_940e0dd8/062a7394-en.pdf ; DOI 10.1787/062a7394-en
- **Даты:** публикация 19.01.2026; TALIS data 2024; Türkiye experiment — отдельный PNAS 2025, field Fall 2023.
- **Выборка:** synthesis разных исследований; для TALIS figure 1.4 — representative comparative lower-secondary teacher data с caution о non-response bias. Для Türkiye использовать D-PNAS, а не считать OECD первичным экспериментом.
- **Используемые положения:** различение task performance и learning; риск overreliance/direct answers; pedagogical purpose, human judgement и educational systems designed with teachers — **рекомендации**, не измеренная доля co-design.
- **Числа TALIS:** OECD landing сообщает **37/57/72**: 37% lower-secondary teachers использовали AI для работы в 2024; 57% agree, что AI помогает писать/улучшать lesson plans; 72% считают, что AI может вредить academic integrity, позволяя выдавать чужую работу за свою. PDF narrative/figure 1.4 публикует **36/53/72**: 36% использовали AI в teaching за предыдущие 12 месяцев, 53% для lesson plans и 72% для academic integrity. Underlying TALIS Tables 1.59/1.61/1.62 и причину различий (вопрос, округление или выгрузка) в этой итерации не сверены.
- **Ограничения/статус:** **частично**: landing chunks 0–1 и relevant PDF chunks 0, 4–7 прочитаны, не весь отчёт. Landing **37/57/72** и PDF **36/53/72** приводятся как разные опубликованные формулировки/выгрузки, **не как точный baseline и не как доказанное противоречие**. OECD не доказывает обязательную закрытую проверку или majority co-design.

#### D-UMB — Farshad & Fortin, umbrella review of PjBL meta-analyses
- **Источник:** https://www.sciencedirect.com/science/article/abs/pii/S1747938X26000485 ; DOI 10.1016/j.edurev.2026.100809
- **Даты:** journal issue August 2026; section snippet подтверждает, что включённые 15 reviews опубликованы **2018–2025**; прежняя дата 12.06.2026 не используется.
- **Выборка:** 15 meta-analyses; 11 с PjBL как primary intervention и 4 с PjBL-specific subgroup/moderator results; **351 unique primary studies**, recoverable across 13 reviews с identifiable study lists.
- **Используемые результаты:** направление эффектов для academic/higher-order/21st-century outcomes положительное, но magnitude uncertain; все 15 reviews rated **AMSTAR 2 Critically Low**; corrected covered area **CCA=0,28%**. Abstract сообщает о поиске с 2010 onwards, но включённый диапазон 2018–2025 подтверждён отдельным section snippet.
- **Ограничения/статус:** **частично**: primary landing, abstract и section snippets chunks 0–1 прочитаны, полный text за paywall не проверен построчно. Не использовать точные pooled effect sizes. PjBL (project-based) не путать с problem-based PBL; review не изолирует обязательную закрытую проверку или WIL.

#### D-WIL — определение Work-Integrated Learning
- **Источник:** https://staff.flinders.edu.au/learning-teaching/wil (Flinders University, page updated 11.02.2026); дополнительный контекст CEWIL через https://www.ualberta.ca/en/experiential-learning/work-integrated-learning.html
- **Используемое определение:** структурированная и целенаправленно спроектированная learning/assessment activity, интегрирующая теорию с практикой работы; включает placements, internships, field education и industry projects. WIL может происходить с host organization, с external partner в университете или в simulated/workplace context в зависимости от определения.
- **Ограничения/статус:** **проверено как терминологический primary institutional source**, не как международный стандарт и не как оценка эффекта. Университетские определения различаются; поэтому в пакете WIL не сводится только к оплачиваемой стажировке и не отождествляется с PjBL.

### 3.7 Право и российский контекст

#### D-EU-ANNEX — EU AI Act, Annex III
- **Источник:** https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3
- **Используемые положения:** educational/vocational high-risk use cases — конкретные **3(a)** access/admission/assignment; **3(b)** evaluation of learning outcomes, including steering learning; **3(c)** assessment of appropriate education level/access; **3(d)** monitoring/detecting prohibited student behaviour during tests. Не любой образовательный ИИ автоматически high-risk.
- **Ограничения/статус:** **проверено по primary Service Desk text**. Service Desk summary helpful, но не legally binding; применять consolidated regulation и конкретный intended purpose.

#### D-EU-ART6 — EU AI Act, Article 6
- **Источник:** https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-6
- **Используемые положения:** **6(3)** — derogation/filter для Annex III систем при отсутствии significant risk и выполнении одного из условий (narrow procedural, improve prior human activity, detect patterns/deviations without replacing human assessment, preparatory task); **profiling always high-risk**. **6(4)** — provider документация assessment до placing on market/putting into service и registration obligation по Article 49(2). Страница также содержит markings NEW для paragraphs 1a–1c.
- **Ограничения/статус:** **проверено по current Service Desk text 21.12.2026**. Ранее фильтр и документация были перепутаны; исправлено. Summaries не legally binding; перед решением нужна сверка consolidated act и юридическая оценка.

#### D-EU-FAQ — European Commission, Navigating the AI Act
- **Источник:** https://digital-strategy.ec.europa.eu/en/faqs/navigating-ai-act
- **Даты:** last update **02.12.2026**; проверены chunks 0, 2–5.
- **Используемые даты по текущему FAQ:** prohibitions/definitions/AI literacy apply since 02.02.2025; governance/GPAI obligations since 02.08.2025; general application 02.08.2026 с исключениями; high-risk rules starting **02.12.2027**; AI embedded in physical products **02.08.2028**; Article 50 transparency obligations 02.08.2026. FAQ сообщает, что Digital Omnibus proposal 19.11.2025 связывал high-risk timeline с support measures, а Digital Omnibus entered into force **27.07.2026**.
- **Ограничения/статус:** **официальный FAQ проверен, но consolidated regulation и все amendments не проверены построчно**. Даты цитируются как «по FAQ обновлённому 02.12.2026», не как независимое юридическое заключение; номер Regulation (EU) 2026/1744 не используется без отдельной сверки.

#### D-R1 — Федеральный закон 243-ФЗ от 26.07.2026
- **Источники:** http://www.kremlin.ru/acts/bank/53467/print ; статья 13 https://www.consultant.ru/document/cons_doc_LAW_540336/fd579bab6d649f96d270e87b4b2a6f8865f3855b/
- **Даты:** принят ГД 08.07.2026, одобрен СФ 17.07.2026, подписан 26.07.2026; общий entry into force 01.09.2026; статьи 8–10 и указанные положения — 01.03.2027; отдельные переходные правила до 01.09.2032.
- **Используемые положения:** предмет — разработка/внедрение/применение **больших фундаментальных моделей ИИ**; определение включает ≥1 млрд параметров и применение для большого количества различных задач; риск-ориентированный подход среди принципов.
- **Ограничения/статус:** **проверено по официальному тексту и статье 13**. Не распространять автоматически на всех ИИ-агентов или любую образовательную ИИ-систему; нужен анализ конкретного use case и подзаконных актов.

#### D-R2 — Правительство РФ, показатели национального плана, 30.09.2026
- **Источник:** http://government.ru/news/60036/
- **Дата:** 30.09.2026.
- **Используемые факты:** подкомиссия рассмотрела ключевые показатели для 2027–2030, которые **должны войти в состав** национального плана; >170 проектных показателей, 16 отраслей, 32 ведомства; утверждены методики расчёта >100 показателей и структура онлайн-мониторинга в ФГИС КИ.
- **Ограничения/статус:** **проверено по primary government release**. Это не публикация окончательно утверждённого плана и не независимая оценка будущего эффекта. Заголовок СМИ «правительство одобрило план» не заменяет текст.

#### D-R3 — Национальная стратегия развития ИИ до 2030, официальные акты
- **Источники:** Указ 10.10.2019 №490 http://www.kremlin.ru/acts/bank/44731/print ; изменения 15.02.2024 №124 http://www.kremlin.ru/acts/bank/50326/print
- **Используемое содержание:** существование национальной стратегии и кадровых/monitoring механизмов; основание говорить о внешнем стратегическом контексте.
- **Ограничения/статус:** **официальные акты проверены для существования/рамки**. Конкретные targets «22 вуза», «15,5 тыс. выпускников» и другие числа не используются без сверки с актуальной consolidated редакцией. **26.11.2026 предложено обновить стратегию до 2036 [D-R4]**, поэтому старый горизонт нельзя механически продолжать.

#### D-R4 — Стенограмма AI Journey, 26.11.2026
- **Источник:** http://special.kremlin.ru/events/president/transcripts/81358
- **Дата:** 26.11.2026.
- **Используемые положения:** президент **предложил** обновить Национальную стратегию ИИ, рассчитанную до **2036**, утвердить Национальный план действий; поручил Комиссии заняться вопросом. Отдельно предложено определить пределы полномочий ИИ-агентов (действия без контроля/участия человека), механизмы сделок, страхование ответственности разработчика/сервиса и правовые нормы для multi-agent systems; подготовка кадров вынесена на предстоящее декабрьское заседание Совета.
- **Ограничения/статус:** **проверено по primary transcript chunks 0–2 полностью**. Это политические предложения/поручения и риторика, не принятый закон, не выделенный бюджет и не empirical evidence о замещении junior. Утверждение выступающего о замещении работников младшего звена не используется как независимое измерение. Итоговые акты после выступления в пакете не установлены.

#### D-R5 — Правительство РФ, реализация нацплана, 06.10.2026
- **Источник:** http://government.ru/news/60100/
- **Дата:** 06.10.2026.
- **Используемые факты:** **проект национального плана будет рассмотрен Комиссией при Президенте**; мероприятия должны быть отражены в программах цифровой трансформации/цифровизации; планируется единый dashboard и ежегодный review. Упомянуты 509 ИИ-решений на портале «Цифровой регион».
- **Ограничения/статус:** **проверено по primary government release**. 509 — административный список self-reported решений, не 509 независимо оценённых кейсов и не доказательство эффекта. Более поздний D-R4 меняет стратегический контекст.

#### D-REG2 — предыдущие реестры репозитория
- **Источники:** `research/agentic-it-management/07_SOURCE_REGISTER.md` и `research/educational-organization-ai-transformation/13_SOURCE_REGISTER.md`.
- **Использование:** только объяснить, что в текущем пакете не собран репрезентативный реестр независимых РФ-кейсов для P15; посмотреть предыдущие атрибуции.
- **Ограничения/статус:** **контекст, не внешний и не независимый источник**. Старые статусы «18/18 живых ссылок», уровни A–E и прежние даты не наследуются автоматически; обнаруженные устаревшие атрибуции не считаются исправленными в тех файлах, потому что они вне текущего scope.

### 3.8 Wellingtone

#### D-WEL — State of Project Management Report 2026
- **Источники:** https://143758361.fs1.hubspotusercontent-eu1.net/hubfs/143758361/Wellingtone%20-%20The%20State%20of%20Project%20Management%20Report-1.pdf ; https://wellingtone.co.uk/publications/state-of-project-management-research/
- **Даты:** cover/title 2026; introduction говорит о insights into **2025**; текущая landing уже анонсирует 2027 report в February 2027. **March 2026 как точная дата публикации не подтверждена.**
- **Выборка:** hundreds project/portfolio professionals; PDF сообщает >150 организаций; self-selection; точное n и field dates в прочитанных chunks не подтверждены.
- **Используемые показатели с низким весом:** 72% spend ≥half a day/month collating reports; 44% somewhat/very dissatisfied с current project-management maturity; 67% see scope/responsibilities PMO increasing; landing также 36% organisations always/mostly complete projects on time.
- **Ограничения/статус:** **частично**. Vendor annual survey, не census; ожидания расширения PMO не факт. Числа не используются как baseline или для точного forecast; P8 имеет пониженную уверенность.

## 4. Дополнительные первичные источники, не являющиеся активной опорой док. 00–03

Эти ID сохранены чтобы исключить старый catch-all `D-DEL`/`D-GAR`; **они не цитируются как доказательства в док. 00–03**.

| ID | Первичный источник и проверенный контент | Почему не активен |
|---|---|---|
| **D-DEL-SCEN** | https://www.deloitte.com/us/en/insights/topics/technology-management/ai-agents-human-workplace.html, 10.09.2026: четыре plausible futures для human–agent workplace | Сценарии Deloitte не имеют статистических вероятностей и не являются нашими 25/50/25 |
| **D-DEL-TECH** | https://www.deloitte.com/us/en/insights/topics/technology-management/tech-trends/2026/agentic-ai-strategy.html, 10.12.2025: 30% exploring, 38% piloting, 14% ready, 11% production; 35% без formal strategy | Отдельный Tech Trends survey; не смешивать с январским State of AI n=3 235, октябрьским n=3 500 или readiness n=501; в текущих выводах не нужен |
| **D-DEL-HCT** | https://www.deloitte.com/us/en/insights/topics/talent/human-capital-trends/2026/decision-making-with-ai.html, 04.03.2026 + methodology https://www.deloitte.com/ch/en/services/consulting/perspectives/global-human-capital-trends.html: >3 000 leaders/15 стран, отдельно 6 000 workers/managers/executives и >50 интервью; в text 64% important и 5% leading | Точные 62% видны только как «similar number»; без figure не используются |
| **D-GARTNER-150K** | https://www.gartner.com/en/newsroom/press-releases/2026-04-28-gartner-identifies-six-steps-to-manage-artificial-intelligence-agent-sprawl, 28.04.2026: прогноз >150 000 agents в среднем глобальном Fortune 500 к 2028 против <15 в 2025; 13% считают governance адекватной | Аналитический прогноз/опросный self-report; не нужен для текущих P1–P15 и не смешивается с D-GAR cancellations |

## 5. Журнал исключённых и исправленных утверждений

| Прежнее утверждение/ID | Фактический статус и действие |
|---|---|
| **IDC 14%→70% continuous verification; 35% jurisdictional registries; kill switches → +25% страховки; 95,4%/11 workflows** | Не подтверждены прочитанными primary IDC pages в такой формулировке. Удалены из активной аргументации. Не путать с отдельными проверенными 60% change tracking, 45% lineage, 30% roles и 33% unified accountability, который в пакете не используется. Former N8/secondary Business Insider не является доказательством. |
| **Deloitte 93%/7% инвестиций technology/люди, якобы n=302** | Надёжной первичной атрибуции нет; удалено из фактов, сценариев и контрпоиска. |
| **Смешение Deloitte 3 235/24, 3 500/25 и readiness 501** | Исправлено разделением на **D-DEL-STATEAI** (январь, поле 2025), **D-DEL-STATEAI-OCT** (октябрь, поле май–июнь 2026) и **D-DEL-GOV** (readiness, n=501 US). Разница 34%/25% deeply transforming относится к разным волнам; не считается ошибкой внутри одного sample. |
| **Deloitte 21% как доля всех 3 235** | Исправлено: press release говорит **21% of those companies**, то есть планирующих deployment agentic AI в течение двух лет. Точный n подгруппы не раскрыт; число не обобщается на всю выборку. |
| **Microsoft WTI 2025: 28% найма specialized AI roles / 32% сокращения headcount** | Неверная атрибуция, удалена из активных прогнозов. Primary page содержит другие вопросы: 78% leaders considering AI-specific hiring, 33% leaders considering headcount reductions, 28% managers considering AI workforce managers; body 32% AI agent specialists расходится с endnote 30%. Из-за разных audiences и внутреннего расхождения числа не используются как baseline [D-MS-WTI2025]. DevFeed 42%/15% как факт рынка также удалено. |
| **Faros +64% review-задач** | Неверно. Primary PDF: **+91,1% median PR review time**, корреляционный vendor telemetry, не causal effect [D-FAROS]. |
| **Genpact «49% инициатив дают ценность»** | Уточнено: weighted average доли funded initiatives, доставивших ожидаемую ценность. Отдельные 49% Leaders для P&L integration не смешивать [D-GEN]. |
| **JPART «общий эффект всегда не значим» или «PBC доказанно работает»** | Обе упрощённые формулировки исключены. Пустая CRVE-модель не значима, наивный pooled estimate значим, adjusted model даёт другой результат; Table 4 N=739/37 clusters отличается от abstract 740/38 [D-JPART]. |
| **Anthropic 57% multi-stage и 80% measurable ROI через EnterpriseDNA** | 57% multi-stage не подтверждён в прочитанной primary chapter https://claude.com/resources/guides/the-2026-state-of-ai-agents-report/research-insights-part-iii-the-path-forward ; direct PDF failed. Secondary 80% ROI не используется. В primary chapter >500 US technical leaders late 2025; integration 46%, data 42%, cost 43%, но эти числа не являются активной опорой. |
| **DevFeed 74% enterprises имеют agentic AI в production** | Не подтверждено и конфликтует с primary CrewAI release: 65% currently using, 74% считают production priority [D-CREW]. DevFeed — aggregator, исключён. |
| **SoundHound 94%/96% и Techademy/M Cast как количественная опора** | Не перепроверены до необходимого первичного уровня в этой итерации; из активных численных аргументов удалены. |
| **WEF 53% AI literacy** | Не подтверждено; 53% в report относится к skill-erosion risk. AI literacy действительно первая среди core skills для 2027, а отдельный показатель increased use к 2032 — 82%; это разные метрики [D-WEF]. |
| **WEF n=1 250 как общий analysis sample** | Исправлено: общий dataset — 1 568 unique responses; n=1 250 относится только к регрессии skill disruption в главе 3 с полными relevant answers [D-WEF]. |
| **Deloitte GHCT 62%** | Не использовать до сверки figure; primary text подтверждает только 64% important и 5% leading [D-DEL-HCT, background]. |
| **Wellingtone точная дата March 2026 и точное n** | Не подтверждены; cover 2026 versus introduction insights into 2025 сохранён как ограничение [D-WEL]. |
| **Microsoft WTI 2026 единая дата окончания поля** | Methodology 07.04.2026 versus charts 20.04.2026; расхождение disclosed [D-MS-WTI2026]. |
| **OECD Türkiye: tutoring «сохранил положительный эффект» и TALIS без оговорки 36/37 или 53/57** | PNAS: GPT Tutor на unassisted exam статистически не отличался от контроля [D-PNAS]. OECD landing=37/57/72, PDF narrative/figure 1.4=36/53/72; underlying TALIS tables не сверены, поэтому числа используются только как контекст и не называются окончательным противоречием или точным baseline [D-OECD]. |
| **MIT 83% не могли процитировать** | Первичный источник не подтверждён; удалено. |
| **AI Act: документация исключения в 6(3), любой educational AI high-risk** | Исправлено: filter/derogation — 6(3), документация/registration — 6(4)/49(2); educational cases — только Annex III 3(a)–3(d) [D-EU-ART6, D-EU-ANNEX]. |
| **AI Act dates как окончательно независимо проверенные** | Даты приведены по official FAQ updated 02.12.2026; consolidated law/amendments остаются предметом юридической сверки [D-EU-FAQ]. |
| **РФ нацплан «окончательно одобрен» и старая стратегия до 2030 без изменений** | Primary government 30.09/06.10 говорит о проекте/будущем рассмотрении; 26.11 предложены стратегия до 2036 и новый план действий [D-R2, D-R4, D-R5]. Предложения, включая страхование ответственности и multi-agent norms, не выдаются за закон. |
| **22 вуза/15,5 тыс. выпускников и другие РФ targets** | Не используются без актуальной primary consolidated стратегии [D-R3]. |
| **Предыдущие исследования подтверждают матрицу/лестницу/веса** | Неверно: это не независимая валидация [D-REG2]. Матрица Б — принципы, В — гипотезы. |

## 6. Судьба legacy N1–N30 и generic ID

| Legacy | Итог в этой редакции |
|---|---|
| N1 | Secondary Anthropic пересказ исключён; primary chapter частично проверен, спорные 57%/80% не используются |
| N2 | Заменён на D-CREW primary release; 74% priority ≠ production |
| N3 | SoundHound не активен до primary verification |
| N4 | Aggregator выведен; отдельные primary D-GEN/D-WRI использованы с ограничениями |
| N5 | DevFeed исключён |
| N6 | D-DEL-SCEN только background; 93/7 исключено |
| N7 | Смешение Deloitte-изданий исправлено: D-DEL-STATEAI, D-DEL-STATEAI-OCT и D-DEL-GOV разделены |
| N8 | Заменён на D-IDC-WORKFORCE/CHANGE/LINEAGE/AIFIRST; неподтверждённые числа исключены |
| N9 | Заменён на D-GAR primary Gartner |
| N10 | D-MS-WTI2025 оставлен только как background с исправленной атрибуцией; активный навыковой показатель — D-MS-WTI2026 |
| N11–N12 | Techademy/M Cast — экспертные мнения, не активные численные источники |
| N13–N15 | PM/IPMA/ServiceNow не перепроверены в этой итерации и не используются как активная опора |
| N16 | D-WEL, частичная проверка |
| N17 | Stack Overflow blog не активен |
| N18–N19 | D-FAS и D-JPART primary |
| N20–N22 | Дополнительные OBC источники не активны; не считаются перепроверенными |
| N23–N24 | D-OECD + отдельный primary experiment D-PNAS |
| N25 | Secondary разбор стратегии заменён на D-R3 официальные акты |
| N26 | Коммерсантъ о 22 вузах не активен без primary targets |
| N27 | Заменён на primary D-R2/D-R5 и более поздний D-R4 |
| N28 | Т-Адвисер не активен |
| N29–N30 | IT Brief/DoITify secondary выведены; D-DEL-GOV/D-MS-specific primary использованы |
| `D-IDC`, `D-MS`, `D-DEL`, `D-ACT`, `D-FAR` | Generic catch-all удалены из док. 00–03; использовать только конкретные ID из §3–4 |

**Итоговый статус реестра:** все ID, фактически встречающиеся в док. 00–03, перечислены в §3; background-only и excluded claims явно помечены. Неподтверждённые числа не «повышены» до фактов через повторное цитирование; открытые ограничения перенесены в `06_AUDIT_RECHECK_2026-12-21.md`.
