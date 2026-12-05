# Challenger 2.1 Event Alert — Hut 8 / American Bitcoin: 200 MW colocation buyout

**Cutoff / assessment:** 2026-12-05T13:18:00Z (15:18:00 Asia/Jerusalem).  
**Event:** EVT-20261127-ABD0C77AF22F; canonical key `HUT8-AMERICAN-BITCOIN-200MW-COLOCATION-BUYOUT-20261127`.  
**Status:** BACKFILL / QUALIFIED R5 DETERIORATION / UNCALIBRATED / NO_TRADE.

## Наблюдаемый результат

[American Bitcoin Form 8-K](https://www.sec.gov/Archives/edgar/data/1755953/000119312526482829/abtc-20261127.htm), [подписанный Master Buyout Agreement](https://www.sec.gov/Archives/edgar/data/1755953/000119312526482829/abtc-ex10_1.htm) и [Hut 8 Form 8-K](https://www.sec.gov/Archives/edgar/data/1964789/000110465926133026/tm2630922d1_8k.htm) подтверждают исполненную 27 ноября 2026 договорную реструктуризацию:

- Hut 8 service providers приняли безусловное обязательство заплатить American Bitcoin **$25 млн**;
- 27 ноября был выдан removal notice примерно на **200 MW** действующей colocation capacity;
- после выполнения ABTC удаления оборудования соответствующие service orders прекращаются, а относящееся к уведомленным площадкам возмещение составляет около **$243,4 млн**, включая removal-date и 36 ежемесячных платежей;
- эксклюзивность Hut 8 как поставщика hosting/colocation была прекращена немедленно.

Сопоставимая база — те же эксклюзивные colocation/management arrangements от марта 2025 года до и после подписанного buyout, а не оценочный backlog. По `OBSERVABLE_EVENT_QUALIFICATION_V2_1` это узкий `EXECUTED_CONTRACT_AMENDMENT`: R5 DETERIORATION, `SINGLE_VERIFIED_CHANGE`, confidence MEDIUM, ступень **+0,5 × cap 3 = +1,5**. Выбран меньший уровень: только $25 млн безусловны, miner removal и большая часть возмещения ещё зависят от исполнения.

## Хронология, публикация и BACKFILL

- Экономическое событие и дата вступления договора в силу: **27.11.2026**, точность до дня по подписанному соглашению.
- Консервативный `known_public_by_at`: **01.12.2026 06:30:16 EST / 11:30:16 UTC / 13:30:16 IL**, подтверждён [SEC filing index American Bitcoin](https://www.sec.gov/Archives/edgar/data/1755953/000119312526482829/0001193125-26-482829-index.htm). Это точное время принятия filing SEC, но не утверждение о более ранней первой минуте распространения.
- Контрольная публикация Hut 8 принята SEC в **06:35:26 EST**, что подтверждает отдельный [filing index](https://www.sec.gov/Archives/edgar/data/1964789/000110465926133026/0001104659-26-133026-index.htm).
- BACKFILL discovery/verification checkpoint: **05.12.2026 15:12:51 IL / 13:12:51 UTC**; точный первый поисковый hit отдельно не журналировался. Регистрация 13:12:51Z, append-only review 13:18:00Z.
- Предыдущий cutoff отметил будущий AI lease Hut 8, но не зарегистрировал самостоятельные buyout, removal notice, безусловный платёж и прекращение договорных прав. Ключ, источники, causal root и effect отсутствовали в 58-событийном реестре, открытых PR и рабочей странице.

## Самостоятельность и ограничения

Событие относится к отдельным Hut 8/ABTC договорам, площадкам, обязательству заплатить и эффекту освобождения 200 MW. Оно не совпадает с Exascale/Dimension AI, CoreWeave, AWS, Nscale или Datasection и не пересекается с approved R1/R2/R4 core. Тот же переход не учитывается повторно как R6 или R7: оплачиваемая AI-мощность не введена, build-out не завершён, lease не начался и самостоятельный реализованный проектный результат ещё отсутствует.

Существенный контраргумент: Hut 8 контролирует American Bitcoin, хотя сделку одобрили независимые special committees. Только $25 млн безусловны; около $243,4 млн по уведомленным 200 MW зависят от завершения удаления, а остальные площадки могут не перейти. Одновременно Hut 8 подписала [18-летний AI lease на $7,2 млрд](https://www.sec.gov/Archives/edgar/data/1964789/000110465926133026/tm2630922d1_ex99-1.htm), поэтому buyout — стоимость стратегической конверсии, а не доказательство провала AI-спроса. Строительство, lease commencement, ожидаемые $400 млн annual NOI и большинство платежей остаются будущими или условными; реализованной AI-выручки и project return нет.

STATE `review_by` **2027-02-15T23:59:59Z**. Reopen only on: подтверждение завершённого удаления и возникновения/платежа transition consideration; изменение или начало replacement AI lease; исправление суммы, capacity, chronology или contract status; доказанная ошибка PIT/дедупликации.

## Обязательный пересчёт — выполнен

Штатный `challenger_v2_event_register.py --register`, затем `--assess` вызвали `evaluate_challenger_v2` на cutoff 13:18:00Z с frozen cohort `CHALLENGER_V2_RESEARCH_APPROVED_2026-11-04` и последним допустимым weekly snapshot.

- Новый R5 STATE: **+1,5**; вместе с независимым Exascale/Dimension AI событием совокупный R5 достигает cap **+3,0**.
- R6 **+4,0**, R7 **+2,0**, R3 **0**; общая signed event adjustment **+9,0**.
- Core coverage **92,73%**, core interval **[46,36;53,64]**; итог **[55,36;62,64]**, exact score `null`, `BOUNDED_RESEARCH_WITH_UNCERTAINTY`.
- Galaxy и Anthropic исключены как `STALE_STATE`; остальные допустимые независимые события учтены без повторного счёта.
- `UNCALIBRATED`; category=`null`; trading_signal=`false`; `NO_TRADE`. Champion не меняется.

[Датированный JSON](../../challenger/calculations/EVT-20261127-ABD0C77AF22F_20261205T131800Z_a14e322f.json). Старый балл не переносился.

## Проверки, сохранение и охват

Реестр изменён append-only: новый ID и review добавлены, прежние события и расчёты не переписаны. Штатный `--check`, append-only base comparison, reader checks и exact-head CI выполняются для обновлённой ветки; human research review обязателен. Merge автоматически не выполняется.

Проход начат от предыдущего завершённого cutoff **2026-12-05T11:34:00Z** с перекрытием от 11:04Z. Дополнительно проверены свежие официальные status/IR/SEC публикации; другого независимого нового QUALIFIED R3/R5/R6/R7 результата не выявлено.

**Persistence:** `SAVED_IN_PR / PENDING_MERGE` после обновления существующего PR #16. No automatic merge.
