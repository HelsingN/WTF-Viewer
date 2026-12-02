# Challenger 2.1 Event Alert — WhiteFiber: сбор комиссии за расторжение

**Cutoff / revision:** 2026-12-02T02:25:27Z (04:25:27 Asia/Jerusalem).
**Event:** EVT-20260930-EE2D871423E4; canonical key WHITEFIBER-INITIAL-CUSTOMER-TERMINATION-FEE-COLLECTED-Q3-2026.
**Status:** BACKFILL / QUALIFIED R5 IMPROVEMENT / UNCALIBRATED / NO_TRADE.

## Наблюдаемый результат

[Q2 10-Q](https://www.sec.gov/Archives/edgar/data/2042022/000121390026088026/ea0300877-10q_whitefiber.htm) показывал изменённую комиссию Initial Customer за расторжение **$15,7 млн непогашенной**. [Q3 10-Q, Selected Customer Agreements](https://www.sec.gov/Archives/edgar/data/2042022/000121390026117728/ea0310427-10q_whitefiber.htm) подтверждает полный сбор к 30 сентября: дебиторская задолженность по этой комиссии снизилась с $15,7 млн до нуля, 100% recovery. Масштаб сопоставим с 65,4% квартальной выручки WhiteFiber $24,0 млн; это контекст существенности, не дополнительная выручка.

Узкий эффект — REALIZED_COLLECTION_OR_SHORTFALL по OBSERVABLE_EVENT_QUALIFICATION_V2_1, R5 IMPROVEMENT **−0,5 × cap 3 = −1,5**, SINGLE_VERIFIED_CHANGE, MEDIUM. Это самостоятельный расчёт с Initial Customer; Nscale NC-1 и её 40 МВт здесь не учитываются. Более сильная ступень не заявляется.

## Хронология, ограничения и дедупликация

- event_date **2026-09-30** — квартальный срез полностью собранной комиссии, не точный день получения денег.
- Публикация 10 ноября 2026; known_public_by_at **11:50:56 UTC / 06:50:56 EST**, по [SEC Accepted](https://www.sec.gov/Archives/edgar/data/2042022/000121390026117728/0001213900-26-117728-index.htm). Точная первая публикация не установлена.
- BACKFILL discovery checkpoint **2026-12-02T02:24:55Z / 04:24:55 IL**; первый поисковый hit отдельно не журналировался. Регистрация 2026-12-02T02:25:20Z, оценка 2026-12-02T02:25:27Z. Сигнал не представлен как пойманный в ноябре.
- Контраргументы: прежний договор прекращён; сбор не восстанавливает регулярную выручку. $12,5 млн сохранённых торговых требований уже собраны в Q2, $2,2 млн списаны, депозиты зачтены. В Q3 признано лишь $3,4 млн дополнительного дохода от комиссии; полные $15,7 млн не прибавляются повторно к выручке. GPU перераспределены, отдельный R6 restart не подписывается.
- DNA Fund — другой контрагент: остаются $5,1 млн неоплаты, сбор $2,2 млн не изменился относительно Q2; отдельной дельты на этом проходе нет.
- Проверены 51 запись latest PR #12, история и открытые ветки/PR обоих репозиториев. Совпадений event_key / causal_root / effect нет. Core roster R1/R2/R4 не содержит этого расчёта с WhiteFiber; эффект независим от NC-1, Core Scientific, Cerebras и Loughton. Один ID объединяет расчёт по этому прекращённому договору; ссылки не создают новые события.
- STATE review_by **2026-12-10T11:50:56Z** привязан к свежести первоисточника. Повторное исследование только при исправлении суммы/сбора, clawback, материальном новом независимом факте либо доказанной ошибке PIT/дедупликации.

## Штатный пересчёт

**Пересчёт требуется — выполнен** через challenger_v2_event_register.py --assess / evaluate_challenger_v2 на 2026-12-02T02:25:27Z; frozen core и все допустимые независимые события переоценены.

WhiteFiber collection −1,5 R5 и Nscale Loughton +1,5 дают R5 0; R6 Core Scientific −2, WhiteFiber NC-1 −2 и Cerebras +2 дают −2. Общая поправка **−2,0**. Galaxy/Anthropic исключены как STALE_STATE. Core R1/R2/R4 coverage **0%**, core [0;100], итог **[0;98], exact=null**, LOW_COVERAGE_BOUND_ONLY. Калибровка UNCALIBRATED, category=null, trading_signal=false, NO_TRADE; Champion не меняется.

Baseline — прежняя reviewed one-off панель 4 ноября, не новые данные эмитентов: последняя сохранённая weekly v2 не проходит capture validation, используется штатный fallback. Старые источники core просрочены/UNKNOWN; их числа не переносятся в текущий балл. [Датированный JSON](../../challenger/calculations/EVT-20260930-EE2D871423E4_20261202T022527Z_ebacffb4.json).

## Сохранение и проверки

Отдельная ветка от PR #12, накопленная зависимость PR #10/#11/#12, target develop; SAVED_IN_PR / PENDING_MERGE после подтверждённого создания PR, без автоматического merge. Регистрация, review inputs, реестр 52 события, dated JSON, daily index и report-index сохраняются вместе.

Локально --check --base-registry (51-event parent): PASS, 52 события; прежние шесть JSON расчёта восстановлены byte-for-byte после штатного sync и проходят повторную проверку. Реальные exact-head CI и human review — в PR; до наблюдения CI не заявляется PASS. Исходные отчёты и решения не переписаны. Исторический индекс 30 сентября остаётся PENDING_DAILY_REPORT, не заявляется полнота Daily Close.

Охват текущего запуска: после 2026-12-02T01:07:47Z с перекрытием с 00:37:47Z; дополнительно этот ограниченный BACKFILL. Новых сопоставимых экономических последствий по остальным проверенным кандидатам нет. Восстановление ChatGPT не превращается в R6 restart без ранее QUALIFIED перебоя; BIS FAQ 1 декабря — регуляторный контекст без доказанного самостоятельного результата R3/R5/R6/R7.

