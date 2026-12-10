# Challenger 2.1 Event Alert — Exascale / Dimension AI: прекращение GPU-compute договора

**Cutoff / assessment:** 2026-12-05T07:13:00Z (09:13:00 Asia/Jerusalem).  
**Event:** EVT-20261130-7B40EC63A941; canonical key `EXASCALE-DIMENSION-AI-3931-PFLOPS-COMPUTE-AGREEMENT-TERMINATION-20261130`.  
**Status:** BACKFILL / QUALIFIED R5 DETERIORATION / UNCALIBRATED / NO_TRADE.

## Наблюдаемый результат

[Exascale Q3 Form 10-Q](https://www.sec.gov/Archives/edgar/data/2109869/000182912626012515/exascalelabs_10q.htm) и повторяющий тот же факт [SEC prospectus](https://www.sec.gov/Archives/edgar/data/2109869/000182912626012527/exascalelabs_424b3.htm) подтверждают: подписанный 15 июля 2026 договор с Dimension AI на **3 931 PFLOPS FP16** B200-class-or-higher GPU compute сроком на три года и разовым service fee **$71,43 млн** автоматически прекратился **30 ноября 2026**. Мощность не была принята, сервис не начинался, плата не возникла и early-termination penalty отсутствует.

[Подписанный договор](https://www.sec.gov/Archives/edgar/data/2109869/000182912626012515/exascalelabs_ex10-1.htm) фиксирует исходную обязательную конструкцию, ожидаемое начало 15 августа, объём и цену; [датированное сообщение Dimension AI от 16 июля](https://dimension-ai.co/news/exascale-labs-dimension-ai-compute-services-agreement) подтверждает исходную коммерческую программу со стороны контрагента. Сопоставимая база — один и тот же договор до и после прекращения, а не оценочный backlog.

По `OBSERVABLE_EVENT_QUALIFICATION_V2_1` это узкий `ENFORCED_CONTRACT_CANCELLATION`: R5 DETERIORATION, `SINGLE_VERIFIED_CHANGE`, confidence MEDIUM, ступень **+0,5 × cap 3 = +1,5**. Договор не учитывается дополнительно как R6, потому что сервис не начинался, и не как R7, поскольку финансированный проектный ущерб не установлен.

## Хронология, публикация и BACKFILL

- Договор подписан 15.07.2026; ожидаемое начало было 15.08.2026.
- 13.11.2026 стороны подтвердили, что сервис не начнётся до outside date и договор прекратится автоматически 30.11.2026.
- Дата экономического события: **30.11.2026**, точность до дня по условию договора.
- Консервативный `known_public_by_at`: **16.11.2026 17:00:09 EST / 22:00:09 UTC**, подтверждён [SEC filing index](https://www.sec.gov/Archives/edgar/data/2109869/000182912626012527/0001829126-26-012527-index.htm). Это не заявление о более ранней первой минуте распространения.
- BACKFILL discovery/verification checkpoint: **2026-12-05T07:10:47Z / 09:10:47 IL**; точный первый поисковый hit отдельно не журналировался. Регистрация 07:10:47Z, append-only review 07:13:00Z.
- Ключ, URLs, causal root и effect отсутствовали в текущем 56-событийном реестре, открытых PR и на рабочей странице; это впервые выявленный после подключения подтверждённый пропуск.

## Самостоятельность и ограничения

Событие относится к отдельным Exascale/Dimension AI, одному customer procurement contract и конкретному эффекту удаления 3 931 PFLOPS / $71,43 млн из подписанной программы. Оно не совпадает с Nscale/Microsoft Loughton, Cerebras/OpenAI service credits, CoreWeave/Forge, AWS или Datasection и не пересекается с approved R1/R2/R4 core.

Существенный контраргумент: мощность никогда не была принята, плата не возникла, а Exascale прямо пишет, что договор не являлся фактическим accounting commitment. Поэтому нет реализованного денежного убытка, paid-service interruption или booked revenue reversal. Exascale одновременно заказала 16 GPU servers, заключила меньший Sunon contract на 96 B300 GPUs с оплатой до примерно $11,5 млн и подписала customer agreement с Fluxion примерно на $13 млн. Это частично компенсирует сокращение и не позволяет выводить широкий AI-demand collapse или ущерб проекту Dimension AI.

STATE `review_by` **2027-01-31T23:59:59Z**. Reopen only on: восстановление или сопоставимая замена договора; исправление объёма, цены, даты или payment status; первичный факт penalty/refund/реализованного project consequence; доказанная ошибка PIT/дедупликации.

## Обязательный пересчёт — выполнен

Штатный `challenger_v2_event_register.py --register`, затем `--assess` вызвали `evaluate_challenger_v2` на cutoff 07:13:00Z с frozen cohort `CHALLENGER_V2_RESEARCH_APPROVED_2026-11-04` и последним допустимым weekly snapshot.

- Новый R5 STATE: **+1,5**; совокупный R5 после всех независимых действующих событий **+1,5**.
- R6 **+3,92**, R7 **+2**, R3 **0**; общая signed event adjustment **+7,42**.
- Core coverage **92,73%**, core interval **[46,36;53,64]**; итог **[53,78;61,05]**, exact score `null`, `BOUNDED_RESEARCH_WITH_UNCERTAINTY`.
- Galaxy и Anthropic исключены как `STALE_STATE`; остальные допустимые независимые события учтены без повторного счёта.
- `UNCALIBRATED`; category=`null`; trading_signal=`false`; `NO_TRADE`. Champion не меняется.

[Датированный JSON](../../challenger/calculations/EVT-20261130-7B40EC63A941_20261205T071300Z_c82709b4.json). Старый балл не переносился.

## Проверки, сохранение и охват

Реестр изменён append-only: новый ID и review добавлены, прежние события и расчёты не переписаны. Штатный `--check`, append-only base comparison, reader checks и exact-head CI должны пройти на обновлённой ветке; human research review остаётся обязательным. Merge автоматически не выполняется.

Текущий проход использовал предыдущий завершённый cutoff 2026-12-05T05:32:00Z с перекрытием от 05:02Z, актуальный реестр, рабочую страницу и открытые PR обоих репозиториев. CoreWeave Denmark сообщила о большей части 22,5 MW online, но не раскрыла отдельную оплачиваемую/выручечную базу; Hut 8 сообщила подписанный lease и будущий build-out. Они не создают отдельного QUALIFIED в этом проходе.

**Persistence:** `SAVED_IN_PR / PENDING_MERGE` после обновления PR #16; до подтверждения push — `PERSISTENCE_PENDING`. No automatic merge.
