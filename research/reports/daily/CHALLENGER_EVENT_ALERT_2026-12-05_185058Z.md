# Challenger 2.1 Event Alert — Axe Compute: Georgia B300 cluster enters revenue service

**Cutoff / assessment:** 2026-12-05T18:50:58Z (20:50:58 Asia/Jerusalem).  
**Event:** EVT-20261202-AAF1BD9F8D70; canonical key `AXE-COMPUTE-GEORGIA-2304-B300-CUSTOMER-ACCEPTANCE-REVENUE-20261202`.  
**Status:** BACKFILL / QUALIFIED R6 IMPROVEMENT / UNCALIBRATED / NO_TRADE.

## Наблюдаемый результат

[Axe Compute investor release](https://investors.axecompute.com/news-releases/news-release-details/axe-computes-2304-gpu-nvidia-b300-ai-factory-georgia-live-and) сообщает, что принадлежащий компании Georgia AI Cluster в Columbus прошёл приёмку на production workloads заказчика, введён в сервис и начал приносить выручку:

- все **288 production nodes** работают;
- онлайн введены **2 304 NVIDIA B300 GPU**;
- обслуживание началось по пятилетнему контракту с заявленной общей стоимостью **$352,6 млн**;
- revenue recognition началось в Q4 2026.

Сопоставимая база — тот же кластер в [официальном отчёте Axe от 17 ноября](https://www.sec.gov/Archives/edgar/data/1446159/000117184326007509/exh_991.htm) и [Form 10-Q](https://www.sec.gov/Archives/edgar/data/1446159/000117184326007507/agpu20260930_10q.htm): он был energized and provisioned, но customer acceptance ещё шла, актив не был placed in service, а revenue Build-модели должна была начаться только после deployment. По `OBSERVABLE_EVENT_QUALIFICATION_V2_1` переход к принятой и приносящей выручку мощности — `REVENUE_GENERATING_CAPACITY`, R6 IMPROVEMENT, `SINGLE_VERIFIED_CHANGE`, confidence MEDIUM, ступень **−0,5 × cap 4 = −2**.

## Хронология, публикация и BACKFILL

- Экономический результат подтверждён как завершённый не позднее **02.12.2026**, точность до дня: точный момент customer acceptance не раскрыт.
- Консервативный `known_public_by_at`: **02.12.2026 08:30 EST / 13:30 UTC / 15:30 IL**, подтверждён [датированной дистрибуцией GlobeNewswire](https://www.globenewswire.com/news-release/2026/12/02/3413895/37244/en/axe-compute-s-2-304-gpu-nvidia-b300-ai-factory-in-georgia-is-live-and-generating-revenue-under-352-6-million-five-year-contract.html). Это время публикации дистрибуции, а не выдуманный момент более ранней приёмки.
- BACKFILL discovery/verification checkpoint: **05.12.2026 20:49:50 IL / 18:49:50 UTC**; точный первый поисковый hit отдельно не журналировался. Регистрация 18:49:50Z, append-only review 18:50:58Z.
- Событие отсутствовало в текущем 59-событийном реестре, открытых PR и рабочей странице: не было Axe/Duos Georgia event key, source URL, causal root или effect ID.

## Самостоятельность и ограничения

Это отдельный issuer/facility/customer-acceptance/revenue-start effect и не совпадает с Core Scientific/CoreWeave billed MW, Forge и US-EAST-15A outages, AWS Middle East capacity loss, Cerebras/OpenAI credits, Exascale cancellation, Hut 8/ABTC buyout или Datasection cancellation. Один переход Georgia cluster учитывается один раз под R6 и не дублируется в R3, R5 или R7.

Существенный контраргумент: конечный enterprise customer не назван. Axe продаёт capacity через Duos, которая владеет и управляет площадкой, несёт power/colocation costs, перепродаёт сервис и остаётся secured creditor Axe по кластеру. Axe заявляет начало выручки, но не раскрывает сумму уже признанной GAAP revenue, collections, utilization, margin или project return; **$352,6 млн** — contract value, а не реализованная выручка. [Duos 27 ноября](https://ir.duostechnologies.com/news-events/press-releases/detail/863/duos-technologies-group-to-ring-the-nasdaq-stock-market) отдельно сообщила, что 5 MW hosting capacity в Columbus была online с начала Q4 и должна приносить более $6,5 млн в месяц: это подтверждает коммерческую работу площадки, но оставляет неточными дату финальной customer acceptance и границу между Duos hosting revenue и Axe compute revenue. Поэтому применена меньшая ступень, без требования private utilization.

STATE `review_by` **2027-03-31T23:59:59Z**. Reopen only on: filed revenue/collections/margin/cash-flow data; default, outage, amendment, expansion or termination; correction of GPU scope, acceptance, in-service date or revenue commencement; verified duplicate/PIT/scope error.

## Обязательный пересчёт — выполнен

Штатный `challenger_v2_event_register.py --register`, затем `--assess` вызвали `evaluate_challenger_v2` на cutoff 18:50:58Z с frozen cohort `CHALLENGER_V2_RESEARCH_APPROVED_2026-11-04` и последним допустимым weekly snapshot.

- Новый R6 STATE: **−2,0**.
- Совокупный R6 остался на cap **+4,0**: независимые ещё допустимые ухудшения превышают cap даже после нового улучшения; это не означает отсутствия экономического эффекта и не даёт права повторно использовать его в будущем.
- R5 **+3,0**, R7 **+2,0**, R3 **0**; общая signed event adjustment остаётся **+9,0**.
- Core coverage **92,73%**, core interval **[46,36;53,64]**; итог **[55,36;62,64]**, exact score `null`, `BOUNDED_RESEARCH_WITH_UNCERTAINTY`.
- Все допустимые независимые события учтены без повторного счёта; старый балл не переносился.
- `UNCALIBRATED`; category=`null`; trading_signal=`false`; `NO_TRADE`. Champion не меняется.

[Датированный JSON](../../challenger/calculations/EVT-20261202-AAF1BD9F8D70_20261205T185058Z_96ed38bb.json).

## Проверки, сохранение и охват

Реестр изменён append-only: новый ID и review добавлены, прежние события и расчёты не переписаны. Штатный `--check`, append-only base comparison, reader checks и exact-head CI выполняются для обновлённой ветки; human research review обязателен. Merge автоматически не выполняется.

Проход начат от предыдущего завершённого cutoff **2026-12-05T13:18:00Z** с перекрытием от 12:48Z. Дополнительно проверены свежие официальные status/IR/SEC публикации; другого независимого нового QUALIFIED R3/R5/R6/R7 результата на cutoff не выявлено.

**Persistence:** `SAVED_IN_PR / PENDING_MERGE` после обновления существующего PR #16. No automatic merge.
