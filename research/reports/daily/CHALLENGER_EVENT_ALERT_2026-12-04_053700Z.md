# Challenger 2.1 Event Alert — Datasection Australia: расторжение площадки AI‑ЦОД

**Cutoff / assessment:** 2026-12-04T05:37:00Z (07:37:00 Asia/Jerusalem).  
**Event:** EVT-20261116-59F7E9A2268D; canonical key `DATASECTION-AUSTRALIA-AI-DATACENTRE-FACILITY-TERMINATION-20261116`.  
**Status:** BACKFILL / QUALIFIED R7 DETERIORATION / UNCALIBRATED / NO_TRADE.

## Наблюдаемый результат

[Официальное уведомление Datasection от 16 ноября](https://www.datasection.co.jp/en-financial-report/en-ir-20261116004.pdf) подтверждает, что переговоры с заказчиком об изменении серверной спецификации NVIDIA B200 на B300 существенно задержали запуск одного зарубежного AI‑ЦОД. Владелец площадки уведомил о намерении расторгнуть facility-use agreement 31 августа; 16 ноября советы директоров Datasection и Datasection Australia Pty. Ltd. приняли расторжение.

Компания уже признала **JPY 2,751 млрд** убытка по расторжению аренды и **JPY 314 млн** резерва по расторжению долгосрочных контрактов связи — **JPY 3,065 млрд** совокупного прямого последствия. [Полугодовой securities report](https://www.datasection.co.jp/en-financial-report/en-ir-20261116002.pdf) отдельно отражает JPY 2,751 млрд lease-cancellation loss в денежных потоках. Это не план и не отменяемое право, а исполненное прекращение обязательств по площадке с признанным экономическим результатом.

По OBSERVABLE_EVENT_QUALIFICATION_V2_1 это узкий `FUNDED_SITE_CANCELLATION`: R7 DETERIORATION **+0,5 × cap 4 = +2**, `SINGLE_VERIFIED_CHANGE`, confidence MEDIUM. Полная ступень не заявляется.

## Хронология, публикация и BACKFILL

- `event_date` **2026-11-16** — день принятия расторжения советами директоров; точное время решения не раскрыто. Уведомление владельца площадки было получено 31 августа.
- Официальная [IR-лента](https://www.datasection.co.jp/en/ir) датирует публикацию 16 ноября. Для PIT используется консервативный `known_public_by_at` **2026-11-16T14:59:59Z** — конец календарного дня JST, а не выдуманное точное время первой публикации.
- BACKFILL discovery/verification checkpoint **2026-12-04T05:36:50Z / 07:36:50 IL**; первый поисковый hit отдельно не журналировался. Регистрация 05:36:50Z, append-only review 05:37:00Z.
- До подключения мониторинга факт был публичен, но отсутствовал в 53-событийном WTF-Viewer registry, архивном реестре, открытых PR/ветках и на рабочей странице. Поэтому это восстановление нового для реестра QUALIFIED, а не сигнал, пойманный 16 ноября.

## Самостоятельность, сопоставление и ограничения

Существующие lease и long-term telecom commitments вместе с признанными потерями подтверждают, что проект был дальше раннего предложения. Это самостоятельный issuer/site/customer-order outcome вне frozen core R1/R2/R4 и не совпадает с Nscale Loughton, WhiteFiber NC-1, Core Scientific/CoreWeave, Cerebras/OpenAI или другими зарегистрированными causal roots/effects.

Одно расторжение учитывается только под R7. Оно не получает второй балл R5; не заявляются R6 paid-capacity outage, R3 ROI и отдельная числовая дельта от отмены другого additional GPU-resource order или от снижения прогноза выручки.

Существенный контраргумент: Datasection ведёт переговоры об альтернативной площадке или денежной компенсации, поэтому более широкая клиентская программа может быть перенесена, а не окончательно прекращена. Компания не раскрыла клиента, официальное имя площадки, MW, долю финансирования и точный construction sunk cost. JPY 3,065 млрд не включает возможный последующий damages claim и не доказывает уничтожение спроса, private IRR или простой оплачиваемого сервиса. Независимая [отраслевая проверка](https://www.mingtiandi.com/real-estate/data-centres/japan-data-centre-operator-sinks-43-after-tencent-linked-contracts-fizzle/) согласуется с фактом потери площадки, но не повышает событие до полной ступени.

STATE `review_by` **2026-12-16T14:59:59Z**, от исходной публикации. Календарный срок сам по себе не создаёт повторного аудита. Reopen only on: исполненное замещение площадки/компенсация/коммерческий restart этого проекта; первичная коррекция расторжения, суммы, хронологии или причины; доказанная ошибка PIT/дедупликации.

## Обязательный пересчёт — выполнен

Штатный `challenger_v2_event_register.py --register`, затем `--assess` вызвали `evaluate_challenger_v2` на cutoff 05:37:00Z, frozen cohort `CHALLENGER_V2_RESEARCH_APPROVED_2026-11-04`.

- R7: Datasection **+2**.
- R5: WhiteFiber collection −1,5 и Nscale Loughton +1,5 дают **0**.
- R6: Core Scientific −2, WhiteFiber NC-1 −2 и Cerebras +2 дают **−2**.
- Общая signed event adjustment **0**; Galaxy и Anthropic исключены как `STALE_STATE`.
- Core R1/R2/R4 coverage **0%**, core interval **[0;100]**; итог **[0;100]**, exact score `null`, `LOW_COVERAGE_BOUND_ONLY`.
- `UNCALIBRATED`; category=`null`; trading_signal=`false`; `NO_TRADE`. Champion не меняется.

[Датированный JSON](../../challenger/calculations/EVT-20261116-59F7E9A2268D_20261204T053700Z_26f7ca61.json). Старое weekly число не переносилось.

## Проверки, сохранение и охват

Локальный штатный `--check` прошёл для 54 событий и всех сохранённых QUALIFIED-триггеров. Реестр изменён append-only: новый ID и review добавлены, прежние события и расчёты не переписаны. Exact-head CI, append-only base comparison и human review проверяются в отдельном PR; merge автоматически не выполняется.

Окно текущего мониторинга: предыдущий завершённый cutoff 2026-12-04T04:35:28Z, перекрытие с 04:05Z. Дополнительно выполнен этот ограниченный BACKFILL. Новые публикации о заявках/финансировании CoreWeave, TeraWulf, Nscale и proposed Meta capacity не дали нового независимого R3/R5/R6/R7 результата. Макро-контекст не смешивался с событием.

**Persistence:** `SAVED_IN_PR / PENDING_MERGE` после подтверждённого создания PR; до этого `PERSISTENCE_PENDING`. No automatic merge.
