# Challenger 2.1 Event Alert — CoreWeave US-EAST-15A: прерывание GPU-мощности из-за охлаждения

**Cutoff / assessment:** 2026-12-05T11:34:00Z (13:34:00 Asia/Jerusalem).  
**Event:** EVT-20261126-EF104D36D601; canonical key `COREWEAVE-US-EAST-15A-GPU-COOLING-CAPACITY-INTERRUPTION-20261126`.  
**Status:** BACKFILL / QUALIFIED R6 DETERIORATION / UNCALIBRATED / NO_TRADE.

## Наблюдаемый результат

[Официальная status page CoreWeave Cloud](https://status.coreweave.com/) фиксирует сбой охлаждения в одном data hall US-EAST-15A: liquid-cooled GPU nodes стали недоступны **26 ноября 2026 в 13:29 UTC**. Восстановление шло поэтапно; в **04:11 UTC 27 ноября** оператор сообщил, что GPU services в затронутом зале operational. Финальное обновление **3 декабря в 19:45 UTC** подтвердило, что вся затронутая customer capacity восстановлена и новых alarms не было.

[Официальная страница цен CoreWeave](https://coreweave.com/pricing) показывает почасовую коммерческую тарификацию GPU instances. Поэтому узкий доказанный результат — реализованное прерывание платной клиентской GPU-мощности приблизительно на **14 ч 42 мин**, а не план, proposed capacity или предположение об occupancy.

По `OBSERVABLE_EVENT_QUALIFICATION_V2_1`: R6 DETERIORATION, `SINGLE_VERIFIED_CHANGE`, confidence MEDIUM, ступень **+0,5 × cap 4 = +2** до EVENT freshness decay. Полная ступень не применяется: отдельного подтверждающего HTTPS-источника и количественной оценки масштаба нет.

## Хронология, публикация и BACKFILL

- `occurred_at` **2026-11-26T13:29:00Z**; GPU services operational **2026-11-27T04:11:00Z**, интервал приблизительно **14 ч 42 мин**.
- PIT использует консервативный `known_public_by_at` **2026-11-26T13:29:00Z** по операторской status page; это не утверждение о независимо доказанном earliest-public времени.
- Финальное подтверждение полного восстановления customer capacity опубликовано **2026-12-03T19:45:00Z**.
- BACKFILL discovery/verification checkpoint **2026-12-05T11:33:16Z / 13:33:16 IL**; append-only review **11:34:00Z**.
- В предыдущем Forge review US-EAST-15A упоминался только как отдельный hardware incident. Канонического ключа, EVT-карточки, review и числового эффекта для него в 57-событийном реестре, открытом PR и рабочей странице не было.

## Самостоятельность и ограничения

Это отдельный физический site, cooling causal root, набор GPU nodes и интервал. Он не совпадает с CoreWeave Forge Serverless Inference outage 1 декабря, Core Scientific billed MW, AWS Middle East, финансированием или проектными отменами. Экономический эффект учитывается один раз только под R6.

Существенный контраргумент: затронут один data hall, число и модели узлов, количество клиентов, billed hours, потеря выручки, refunds, service credits, SLA payments и cash impact не раскрыты. Часть узлов вернулась раньше финального восстановления, а новых alarms после remediation не наблюдалось. Событие не доказывает region-wide outage, устойчивый дефицит мощности, отмену клиента или project impairment.

EVENT `expires_at` **2027-03-26T13:29:00Z**; R6 half-life — 60 дней. Reopen only on: первичная количественная информация о nodes/клиентах/billed hours/выручке/refunds/service credits/SLA, исправление site/duration/commercial status/chronology, отдельная HTTPS-корроборация для полной ступени либо доказанная ошибка PIT/дедупликации.

## Обязательный пересчёт — выполнен

Штатный `challenger_v2_event_register.py --register`, затем `--assess` вызвали `evaluate_challenger_v2` на cutoff 11:34:00Z, frozen cohort `CHALLENGER_V2_RESEARCH_APPROVED_2026-11-04`.

- Новый R6 EVENT: базовая ступень **+2**; после freshness decay самостоятельный вклад около **+1,80**.
- Совокупный R6 уже находился около cap из-за других независимых событий: после clipping R6 изменился только с **+3,92 до +4,00**. Это не повторный счёт Forge/AWS и не перенос полной ступени на новый инцидент.
- R5 **+1,50**, R6 **+4,00**, R7 **+2,00**, R3 **0**; общая signed event adjustment **+7,50**.
- Core coverage **92,73%**, core interval **[46,36;53,64]**; итоговый интервал **[53,86;61,14]**, exact score `null`, `BOUNDED_RESEARCH_WITH_UNCERTAINTY`.
- `UNCALIBRATED`; category=`null`; trading_signal=`false`; `NO_TRADE`. Champion не меняется.

[Датированный JSON](../../challenger/calculations/EVT-20261126-EF104D36D601_20261205T113400Z_029e0300.json).

## Проверки, сохранение и охват

Реестр изменён append-only: добавлены новый ID и review; старые события и расчёты не переписаны. Штатный `--check`, append-only comparison и exact-head CI выполняются для обновлённой ветки. Merge автоматически не выполняется.

Проход начат от предыдущего завершённого cutoff **2026-12-05T07:13:00Z** с перекрытием от 06:43Z. Свежие официальные IR/SEC/status публикации не дали другого независимого нового QUALIFIED R3/R5/R6/R7 результата.

**Persistence:** `SAVED_IN_PR / PENDING_MERGE` после обновления существующего PR; human review обязателен. No automatic merge.
