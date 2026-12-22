# Повторная проверка исследовательского пакета (21.12.2026)

**Статус:** адресная документальная повторная проверка выполнена; **пакет остаётся рабочим черновиком и не считается полностью валидированным, принятым или готовым к переносу в методологию**. PR #1 остаётся открытым; автоматическое слияние не выполняется.

**Дата отсечения источников:** 21.12.2026. **Связь:** `00` — резюме; `01` — исследование; `02` — P1–P15; `03` — образовательные матрицы; `04` — источники и исключения; `05` — исходный аудит, сохранённый без изменений.

## 1. Область и метод проверки

### 1.1 Что изменялось

- Адресно переработаны `00`–`04`: атрибуция, знаменатели, ограничения, формулировки прогнозов, редакционные дефекты и связность.
- Создан настоящий файл `06`.
- `05_AUDIT_2026-12-21.md` **не изменялся**. Его прежние отметки не считаются подтверждением текущей полноты проверки.
- `docs/00_TOP1_WORK_CONTEXT.md`, `docs/01_TOP1_ANASTASIA_COMMERCIAL_ENTRY.md`, `docs/02_TOP1_CONVERSATION_RECORD_2026-12-21.md` **не изменялись** и не используются как внешние доказательства.
- `research/agentic-it-management/` и `research/educational-organization-ai-transformation/` вне scope этой итерации; их прежние статусы заново не валидировались.
- Root `README.md` и body PR #1 синхронизированы с составом `00`–`06`, экспертными весами и открытыми ограничениями. Публикационная синхронизация не повышает научный статус пакета.

### 1.2 Что фактически делалось

1. Первичные страницы/PDF открывались через `fetch_page` по chunks; сверялись формулировка, publication date, field dates, sample, metric/denominator и ограничения.
2. Правки вносились exact-match заменами с проверкой числа вхождений. Слепая глобальная замена ID не использовалась.
3. Выполнен построчный числовой inventory `00`–`03`, включая отдельную проверку полей P1–P15, и сопоставление с `04`.
4. Автоматически проверены ID, структура прогнозов и матриц, запрещённые старые токены, посторонние письменности, trailing whitespace и `git diff --check`.
5. Журнал исключённых утверждений ведётся отдельно в `04` §5; неподтверждённое число не становится фактом от повторного цитирования.

### 1.3 Чего эта проверка не делает

- Не читает построчно каждый полный PDF/appendix и не подтверждает «все ссылки живы».
- Не реплицирует regression, telemetry или опросы независимо.
- Не превращает vendor survey в репрезентативное измерение рынка.
- Не является юридическим заключением по consolidated AI Act, amendments или российским актам.
- Не валидирует экспертные веса, образовательную методологию, матрицу компетенций или рубрику уровней 1–7 эмпирически.

## 2. Статус пунктов исходного аудита после текущей доработки

| Пункт `05` | Фактический статус в `00`–`04` | Что останется открытым |
|---|---|---|
| **2.2.1 WEF** | Исправлено: 217 млн created / 128 млн displaced / **+89 млн net** относятся к пяти макротрендам и 2032; отдельный AI component +0,4 млн не подменяет общий net. Dataset — 1 568 unique responses; **n=1 250 только для chapter-3 regression**. | Это ожидания крупных работодателей и modelled estimates, не наблюдённые jobs. Проверены cited report/methodology chunks, не каждая глава. |
| **WEF 53% в `05`** | Прежняя отметка `05` ошибочна: **53% относится к risk of skill erosion, не к AI literacy**. AI literacy — отдельный #1 core skill для 2027; increased use к 2032 — отдельный показатель 82%. | Не восстанавливать «53% AI literacy» ни как факт, ни как исправленную метрику. |
| **2.2.2 Stanford/P1** | Численный прогноз 10–20% к 2029 удалён. 19% — descriptive **kept-pace shortfall** на June 2026; 15% — July 2025 data vintage. Отдельно levels: около −11% в двух most-exposed quintiles и +10% в трёх least-exposed. Канал преимущественно reduced hiring. | Descriptive, не causal; authors не делают forecast. Остаются pre-trends, education attenuation, missing codes, balanced-panel и external-validity limits; chunks 4–7/Online Appendix не читаны построчно. |
| **2.2.3 Microsoft** | WTI 2026 50%/46% — perceived importance навыков, не вакансии. Дополнительно исправлена неверная атрибуция WTI 2025 28%/32%; WTI 2025 оставлен background-only. | WTI 2026 methodology 07.04.2026 versus charts 20.04.2026 не разрешено. В WTI 2025 body 32% versus endnote 30% для AI Agent Specialist также не разрешено. |
| **2.2.4 Deloitte** | Разделены три источника: **D-DEL-STATEAI** (January, n=3 235), **D-DEL-STATEAI-OCT** (October, n=3 500), **D-DEL-GOV** (readiness, n=501 US). January 34%/30%/37%, отдельно 25% transformative effect и 25% ≥40% pilots в production; 74% — plans; 21% — только подгруппа, планирующая deployment. October 25% deeply transforming прямо сравнивается PDF с January 34%, но это другая волна. | Полный January PDF и точный n подгруппы для 21% не получены. October chunks 2–4 и полная methodology не читаны. Readiness all-piloting screening versus 42% tested/deployed остаётся disclosed. |
| **2.2.5 Gartner/P5** | Точно: Gartner **predicts >40% agentic AI projects canceled by end-2027** из-за costs, unclear value или inadequate controls. Это прогноз, не measured share и не «projects именно 2026 года». Авторский вес 55% отделён. | Метод логического вывода прогноза на press release не раскрыт как выборочное измерение. |
| **2.2.6 P3/P6 и Faros** | Roles ≠ tasks ≠ профессия; порог ≥10 агентов удалён. Faros: **+91,1% median PR review time**, не +64% review-задач; association, не causal bottleneck или company productivity. | Точное общее число компаний и qualitative enablers не превращаются в regression estimates; vendor telemetry остаётся ограничением. |
| **2.2.7 Регулирование** | EU: educational high-risk только конкретные Annex III 3(a)–3(d); filter — Article 6(3), документация/registration — 6(4)/49(2). РФ: 243-ФЗ о больших фундаментальных моделях, не всех агентах. Нацплан и предложения 26.11 не выданы за окончательные акты. | Даты EU цитируются по official FAQ updated 02.12.2026; consolidated law/OJ/amendments требуют юридической сверки. Итоговые РФ strategy/plan/бюджет после 26.11 не установлены. |
| **2.2.8 OECD/PNAS** | Task performance ≠ learning. PNAS main Table 1: GPT Base +48% practice и −0,054/−17% unaided exam; GPT Tutor +127% practice, но −0,004 и n.s. на exam. Обязательная закрытая работа — только гипотеза В1. | Один предмет/школа/страна/короткий near-transfer; нет основания для универсального правила или positive Tutor exam effect. |
| **OECD TALIS числа** | OECD landing приводит **37/57/72**; PDF narrative/figure 1.4 — **36/53/72**. Оба набора disclosed как разные опубликованные формулировки/выгрузки. | Underlying TALIS Tables 1.59/1.61/1.62 не сверены; числа не используются как точный baseline или доказанное противоречие. |
| **2.3 Три типа выводов** | `03` содержит А1–А11 внешних наблюдений/вопросов, Б1–Б10 авторских принципов и В1–В13 гипотез. Б7 требует индивидуальных свидетельств, но не выбирает обязательный формат; закрытая работа — В1, добавочная связь проекта и проверки — В2. | Структурное разделение не является эмпирической валидацией принципов или гипотез. |
| **2.4 Калибровка прогнозов** | P1–P15 сохранены, у каждого 10 полей. Произвольные пороги удалены или явно маркированы как гипотезы. Сценарии 25/50/25 и веса P — экспертные суждения, не статистические вероятности; сценарии сосуществуют. | Сами веса не калиброваны на независимой выборке и не переносятся автоматически в методологию. |
| **2.5 Реестр источников** | Все 34 ID, встречающиеся в `00`–`03`, определены в `04`; всего 38 определений включая 4 background-only. Добавлены `D-STAN` и `D-DEL-STATEAI-OCT`; generic catch-all не используются. Есть excluded-claims journal. | **Не все источники проверены полностью.** Частичные статусы и непрочитанные chunks перечислены в §5 ниже. |
| **2.6–2.7 PR и связность** | README и PR описывают `00`–`06`, отделяют TOP-1 и не содержат прежнего «выполнены все пункты». `00`–`04` ссылаются на фактический `06`. | PR остаётся OPEN и не merge. Commit/push и сверка remote HEAD — отдельные git-операции, не доказательство качества источников. |

### Предупреждение о преждевременных отметках `05`

Файл `05` сохранён намеренно, но его blanket ✅ нельзя цитировать как текущий вердикт. В частности:

- строка WEF в `05` ошибочно использовала 53% как AI literacy;
- строка Deloitte смешивала показатели разных изданий и не закрывала denominator для 21%;
- формулировка о перепроверке «критических ссылок», включая Kommersant, не подтверждена: `kommersant.ru/doc/8165123` дал unrelated/captcha, поэтому использованы primary government/Kremlin sources;
- юридические даты и статусы не стали независимо проверенным consolidated law только от отметки ✅;
- последующая primary сверка выявила дополнительные ошибки WTI 2025, JPART, PNAS/OECD и знаменателей, которых нет в исходном `05`.

## 3. Числовой inventory активных утверждений

Повторы в `00`–`03` сверены с `04`. Ниже — контрольная сводка групп внешних чисел; авторские веса, номера документов/разделов и идентификаторы P/А/Б/В не являются внешними измерениями. Полные URL, даты и ограничения — в соответствующих записях `04`.

| ID / группа | Сверенные числа и denominator | Статус использования |
|---|---|---|
| **D-LANG** | n=1 340; 57,3% production; 89% observability; 52,4% offline / 37,3% online evals; 63% technology, 49% <100 сотрудников, 9% 10 000+. Field 18.11–02.12.2025, публикация 12.06.2026. | Self-selected professionals; не все организации. |
| **D-GEN** | n=2 005; 79% production = 27% isolated + 32% some functions + 20% broadly/consistently; weighted average 49% funded initiatives delivered expected value; отдельно 15% full P&L; governance 51%/17%, RAI 49%/21%, named owner 20%. Figure 10 sample range 1 584–2 005 с question-specific exclusion. | Vendor self-report; 49% expected value не смешивать с 49% Leaders P&L. Точные field dates не подтверждены. |
| **D-DEL-STATEAI** | January: n=3 235/24 страны; 34% deeply transform, 30% redesign key processes, 37% surface-level; отдельно 25% transformative effect, 25% moved ≥40% pilots, ~74% plans, 21% mature governance **в подгруппе plans**. Field Aug–Sep 2025, release 21.01.2026. | Primary press release; показатели не складывать. Полный PDF/subgroup n открыты. |
| **D-DEL-STATEAI-OCT** | October: n=3 500/25 стран; 25% deeply transforming, PDF says down from 34% in January. Field May–Jun 2026; все companies имеют working AI implementation. | Отдельная волна, не ошибка внутри January sample и не объединяемая выборка. Проверка PDF выборочная. |
| **D-DEL-GOV** | Readiness n=501 US/+20 интервью: 70% trust/governance, 72% data, 67% integration, 21% process readiness, отдельно 5% highly prepared; 74% nearly half процессов за 4 года, 31% majority за 2 года; 61% autonomous with oversight, 75% collaboration value; release также 42% tested/deployed. | Ожидания и специальный screening; 16% prepared не добавлять. All-piloting versus 42% disclosed. |
| **D-WRI** | 2 400 = 1 200 C-suite + 1 200 employees, пять стран; 23% companies видят significant ROI from AI agents; 97% employees лично benefit from AI. | Primary landing проверен; полный PDF/questionnaire и field dates открыты. Vendor sample. |
| **D-FAROS** | 1 255 teams/>10 000 developers; +21,4% task throughput, +97,8% PR merges, **+91,1% median PR review time**, +154,7% PR size, +9,1% bugs/dev. | Spearman/within-company standardized vendor telemetry; не causal и не company-wide productivity. |
| **D-MS-WTI2026** | n=20 000 AI-using knowledge workers/10 markets; 50% quality control и 46% critical thinking как perceived importance. Отдельные samples 16 971/19 854 и People Science n=1 800 не смешивать. | Field-end discrepancy 07.04 versus 20.04.2026; не вакансии и не behaviour. |
| **D-MS-WTI2025** | n=31 000/31 markets, US n=4 500; primary page содержит 78% leaders considering AI-specific hiring, 33% considering headcount reductions, 28% managers considering AI workforce managers; body 32% versus endnote 30% для agent specialist. | **Background-only.** Прежние 28%/32% как specialized hiring/headcount reduction исключены; числа не используются в прогнозах. |
| **D-STAN** | Balanced panel 3,5–5 млн workers/month, US, Jan 2021–Jun 2026; 19% kept-pace shortfall June 2026 versus 15% July 2025; levels около −11%/+10% в указанных quintiles. ADP full client base >26 млн — не analysis denominator. | Descriptive working paper; не causal, не forecast. Missing titles ~30%, imputation, survivorship и representativeness limits disclosed. |
| **D-NACE** | 185 respondents = 142 members + 43 nonmembers; 19,9% eligible member response; >1/3 entry-level jobs требуют AI skills по оценке employers; 28% seek early-career AI users; контрсигнал — 11% обсуждают замену позиций. Field 12.02–17.03.2026. | Ограниченный employer perceptions sample; не census вакансий и не доказательство замещения или его отсутствия. |
| **D-WEF** | Dataset 1 568; chapter-3 regression n=1 250; 217/128/+89 млн к 2032 от пяти макротрендов; AI component +0,4 млн; 40% core skills; 64/100 training; 79% ролей с some AI deployment; 53% skill-erosion risk; отдельно 82% expected increased AI-literacy use. | Employer expectations/modelled estimates крупных работодателей, горизонт до 2032; n=1 250 не распространять на весь report. |
| **D-IDC-*** | 30% entry/mid execution roles G2000 к 2029; 60% global enterprises formal change tracking к 2027; 45% G2000 lineage к 2028; 60% enterprises AI-first к 2029 versus 13% в 2026. Отдельный production survey n=465 не является denominator для 30% forecast. | Четыре отдельных прогноза IDC; методы/выборки на pages не раскрыты. AI-first = majority процессов, без выдуманного numeric threshold. |
| **D-GAR** | >40% agentic AI projects canceled by end-2027. Отдельный poll n=3 412 webinar attendees не является методологической основой этого прогноза. | Аналитический прогноз, не observed cancellation rate. |
| **D-JPART** | Abstract 38 studies/740 observations/10 areas; Table 4 N=739/37 clusters. Empty CRVE 0,008, p=0,303; наивный pooled DL 0,03 значим, но не recommended для inference; adjusted constant 0,1187; process/output −0,0382 относительно outcome/impact. | Модель-зависимый результат; нельзя упрощать до «PBC всегда не работает» или «PBC доказанно работает». Public outsourcing ≠ школьный проект. |
| **D-PNAS** | Почти 1 000 students/~50 classes/одна школа; 2 848 student-session observations; practice +48% Base/+127% Tutor; exam Base −0,054 = −17%, Tutor −0,004 n.s. | Main Table 1 и methods сверены; один контекст и immediate near-transfer, не universal/delayed effect. |
| **D-OECD** | Landing TALIS **37/57/72**; PDF narrative/figure 1.4 **36/53/72** для use/lesson plans/academic integrity с различающимися формулировками. | Только контекст с оговоркой; underlying tables открыты, точный baseline не назначен. |
| **D-UMB** | 15 meta-analyses, опубликованных 2018–2025; 351 unique primary studies из 13 reviews с identifiable lists; CCA=0,28%; все 15 AMSTAR 2 Critically Low. | Direction positive, magnitude uncertain; полный text за paywall, точные pooled effect sizes не используются. PjBL ≠ problem-based PBL. |
| **D-WEL** | 67% ожидают расширения PMO; 72% ≥half a day/month на reports; 44% dissatisfied с maturity; hundreds participants/>150 организаций. | Низкий вес; точные n, field dates и March 2026 не подтверждены, не baseline. |
| **D-CREW / DevFeed** | Primary CrewAI n=500: 65% currently using, 74% считают production priority; DevFeed пересказ 74% как production не подтверждён. | Используется только в excluded-claims journal, не как активная опора прогноза. |
| **EU / РФ primary texts** | EU dates по FAQ: 02.02.2025, 02.08.2025, 02.08.2026, 02.12.2027, 02.08.2028; Digital Omnibus 27.07.2026 по FAQ. РФ: 243-ФЗ threshold ≥1 млрд параметров; government >170 indicators/16 отраслей/32 ведомства/>100 методик; 509 решений — administrative list, не independent evaluations. | Официальные тексты/FAQ с явными legal и status limits; proposals не enacted law, administrative counts не outcomes. |

**Авторские числа вне внешнего inventory:** сценарии 25/50/25 с диапазонами, веса P1–P15, гипотетические 1–2 обновления в год, PDSA в семестр, ≥3 кейса в P15 и рубрика 1–7. Они оставлены только как явно маркированные экспертные веса или проверяемые гипотезы, не как source facts.

## 4. Структурный и редакционный QA

После правок повторно проверено:

- **ID:** 34 уникальных ID в `00`–`03`; missing definitions = 0. В `04` 38 определений; `D-DEL-HCT`, `D-DEL-SCEN`, `D-DEL-TECH`, `D-GARTNER-150K` явно background-only. Generic catch-all и дублирования ID в итоговых файлах нет.
- **Прогнозы:** P1–P15 идут последовательно; у каждого ровно поля 1–10.
- **Образовательные матрицы:** А1–А11, Б1–Б10, В1–В13 последовательны; внешние наблюдения, принципы и гипотезы разделены.
- **Сценарии:** 25/50/25 сохранены только как экспертные веса с оговоркой о невзаимоисключаемости.
- **Редакция:** исправлены ранее зафиксированные опечатки, смешение языков и trailing whitespace; посторонние CJK/Thai/Devanagari символы в итоговых файлах не обнаружены.
- **Git:** `git diff --check` проходит; diff для `05` и трёх TOP-1 documents пустой.

Это documentary QA, а не тест эмпирической истинности или приёмка методологии.

## 5. Открытые ограничения и непрочитанные части

| Источник/вопрос | Что не закрыто | Последствие для пакета |
|---|---|---|
| **Wellingtone** | Точные n, field dates и March 2026; cover 2026 versus insights into 2025. | P8 остаётся низкой уверенности; числа не baseline. |
| **Microsoft WTI 2026** | Methodology до 07.04 versus charts до 20.04.2026. | Единая дата окончания поля не утверждается. |
| **Microsoft WTI 2025** | Разные audiences/questions; body 32% versus endnote 30%. | Background-only; не использовать как числовой baseline. |
| **WRITER** | Полный PDF/questionnaire, field dates, response rate/weights. | 23% ROI остаётся vendor landing metric с низким весом. |
| **Deloitte January** | Полный PDF и точный unweighted n/figure для subgroup 21%. | 21% только с subset caveat; не обобщать на 3 235. |
| **Deloitte October** | Chunks 2–4 и полная methodology не читаны построчно. | Не добавлять новые October metrics без повторной сверки. |
| **Deloitte readiness** | All-piloting methodology versus 42% tested/deployed в release. | Screening/adoption rate не выводится. |
| **Genpact** | Точные field dates и полная methodology в доступном parsed text. | Не утверждать дату опроса или единый n для всех questions. |
| **Stanford** | PDF chunks 4–7 и Online Appendix не читаны построчно; external validity и causal identification открыты сами авторами. | Только cited descriptive facts; никакого численного прогноза на 2029. |
| **OECD** | Underlying TALIS tables и причина landing/PDF 37/57/72 versus 36/53/72. | Нет точного baseline; качественный output используется осторожно. |
| **PjBL umbrella review** | Полный text за paywall; section snippets/abstract только. | Нет точных pooled effect sizes или обязательного формата. |
| **JPART** | Не все manuscript chunks/appendices прочитаны; abstract/table denominators различаются. | Результат всегда с model/specification caveat. |
| **PNAS** | Не все последующие chunks/SI прочитаны; один предмет/школа и short-term design. | Нет generalized или delayed learning claim. |
| **Faros** | Полное число компаний и qualitative barriers/enablers не равны regression sample. | Нет causal/company-wide productivity claim. |
| **WEF** | Проверены cited main/methodology chunks, не каждая глава и не все partner datasets. | Только перечисленные metrics; expectations не observations. |
| **EU AI Act** | Consolidated regulation, OJ dates, amendments и regulation number не сверены построчно. | Даты только «по official FAQ updated 02.12.2026»; нужна юридическая проверка перед решением. |
| **РФ strategy/plan** | Итоговые акты, состав, бюджет и методики после предложений 26.11.2026 не установлены. | P14/P13 остаются открытыми по форме; предложения не закон. |
| **Secondary/excluded** | DevFeed, SoundHound, Techademy, M Cast и прежние aggregator claims не доведены до required primary level. Kommersant `8165123` unrelated/captcha. | Оставлены исключёнными; не цитировать как факты. |

### Уже разрешённые вопросы, которые не нужно снова открывать без новых доказательств

- WEF `n=1 250` — только chapter-3 regression sample, не весь dataset.
- Deloitte 34% и 25% — разные editions/field dates; это не подтверждённое противоречие внутри одной выборки.
- WEF 53% — skill erosion, не AI literacy.
- Faros +91,1% — median PR review time, не 64% review-задач.
- JPART phrase и таблицы найдены в primary UCL text; прежний статус «фраза не найдена» не восстанавливать.
- PNAS GPT Tutor largely mitigates harm в этом design, но не дал statistically significant positive exam coefficient.
- IDC AI-first включает majority бизнес-процессов по определению, но page не задаёт numeric threshold/process list.

## 6. Итоговый вердикт

**Выполнено:** адресные фактические и редакционные исправления; разделение источников и типов выводов; ID/числовой/структурный inventory; обновление README и PR; сохранение `05` и TOP-1 без изменений.

**Не выполнено и не должно выдаваться за выполненное:** полная построчная проверка всех источников, независимая репликация, разрешение всех знаменателей и дат, юридическая экспертиза, эмпирическая валидация экспертных весов и образовательных гипотез.

**Рекомендация:** использовать `00`–`06` только как рабочий исследовательский черновик с указанными ограничениями. Не merge PR автоматически, не переносить прогнозы в методологию и не превращать сценарии в план действий до отдельной содержательной приёмки и закрытия критических открытых пунктов.
