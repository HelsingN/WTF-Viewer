# Challenger 2.1 Event Alert — CoreWeave Forge: сбой платного Serverless Inference

**Cutoff / assessment:** 2026-12-04T21:28:00Z (23:28:00 Asia/Jerusalem).  
**Event:** EVT-20261201-CDA67D2F383B; canonical key `COREWEAVE-FORGE-SERVERLESS-INFERENCE-GLM53-DEEPSEEK-V4-PARTIAL-OUTAGE-20261201`.  
**Status:** BACKFILL / QUALIFIED R6 DETERIORATION / UNCALIBRATED / NO_TRADE.

## Наблюдаемый результат

[Официальная status page CoreWeave Forge](https://status.forge.coreweave.com/) сообщает, что запросы к GLM-5.3, GLM-5.3-Flash и DeepSeek-V4-Pro-0813 через Serverless Inference API не выполнялись после потери serving capacity. Частичный сбой длился приблизительно с 14:26 до 18:19 UTC 1 декабря — около **3 ч 53 мин**; затем все три модели были восстановлены в других регионах.

[Каталог Serverless Inference](https://coreweave.com/products/coreweave-forge/serverless-inference) и [официальная тарифная таблица](https://coreweave.com/forge-pricing/inference-agents) подтверждают коммерческий pay-per-token сервис и цены затронутых моделей. Это реализованный `PAID_CAPACITY_INTERRUPTION`, а не план или сообщение о будущей мощности.

По OBSERVABLE_EVENT_QUALIFICATION_V2_1: R6 DETERIORATION, `SINGLE_VERIFIED_CHANGE`, confidence MEDIUM, ступень **+0,5 × cap 4 = +2** до временного затухания EVENT. Полная ступень не заявляется.

## Хронология, публикация и BACKFILL

- `occurred_at` **2026-12-01T14:26:00Z**, приблизительно до минуты по сообщению оператора; восстановление около **18:19Z**.
- Status page помечает первое сообщение как **1-Dec 10:11 PST**. Для PIT используется консервативный `known_public_by_at` **2026-12-01T18:11:00Z**, не утверждение о точном earliest-public времени.
- BACKFILL discovery/verification checkpoint **2026-12-04T21:24:29Z / 23:24:29 IL**; первый поисковый hit отдельно не журналировался. Регистрация 21:24:29Z, append-only review 21:28:00Z.
- Событие отсутствовало в текущем 54-событийном WTF-Viewer registry, открытых PR и на рабочей странице. Поэтому это восстановление пропущенного нового для реестра результата.

## Самостоятельность и ограничения

Эффект относится к отдельному платному API, конкретной потере serving capacity и наблюдаемому отказу запросов. Он не совпадает с Core Scientific/CoreWeave billed MW, Cerebras/OpenAI service credits, US-EAST-15A hardware incident, Datasection или frozen core R1/R2/R4. Учитывается один раз только под R6.

Существенный контраргумент: затронуты лишь три модели примерно на 3 ч 53 мин; остальные модели оставались доступны, а сервис восстановили через другие регионы. CoreWeave не раскрыла число запросов и клиентов, потерю выручки, refund, service credit, SLA payment или cash impact. Событие не доказывает широкий или устойчивый дефицит мощности, отмену клиента, GPU underutilization либо ухудшение project IRR.

EVENT `expires_at` **2027-03-31T14:26:00Z**; встроенное R6-затухание — 60-дневный half-life. Reopen only on: первичная количественная информация о платных запросах/клиентах/выручке/refund/service credits/SLA либо исправление состава моделей, длительности или коммерческого статуса; доказанная ошибка PIT/дедупликации.

## Обязательный пересчёт — выполнен

Штатный `challenger_v2_event_register.py --register`, затем `--assess` вызвали `evaluate_challenger_v2` на cutoff 21:28:00Z, frozen cohort `CHALLENGER_V2_RESEARCH_APPROVED_2026-11-04`.

- Новый R6 EVENT: базовая ступень **+2**; после PIT freshness decay вклад на cutoff **+1,93**.
- Совокупный R6 после независимых действующих событий: **−0,07**; R5 **0**, R7 **+2**, R3 **0**.
- Общая signed event adjustment **+1,93**; Galaxy и Anthropic исключены как `STALE_STATE`.
- Core R1/R2/R4 coverage **0%**, core interval **[0;100]**; итог **[1,93;100]**, exact score `null`, `LOW_COVERAGE_BOUND_ONLY`.
- `UNCALIBRATED`; category=`null`; trading_signal=`false`; `NO_TRADE`. Champion не меняется.

[Датированный JSON](../../challenger/calculations/EVT-20261201-CDA67D2F383B_20261204T212800Z_fd1903cf.json). Старое weekly число не переносилось.

## Проверки, сохранение и охват

Реестр изменён append-only: новый ID и review добавлены, прежние события и расчёты не переписаны. Штатный `--check`, append-only comparison и exact-head CI выполняются для обновлённой ветки. Merge автоматически не выполняется.

Текущий проход использовал предыдущий завершённый cutoff 2026-12-04T20:35:51Z с перекрытием от 20:05Z и ограниченный поиск подтверждённых пропусков. Прочие свежие публикации и макро-контекст не дали отдельного нового QUALIFIED R3/R5/R6/R7 результата.

**Persistence:** `SAVED_IN_PR / PENDING_MERGE` после обновления существующего исследовательского PR; до подтверждения push — `PERSISTENCE_PENDING`. No automatic merge.
