# Challenger 2.1 Event Alert — AWS Middle East: терминальная потеря платной региональной мощности

**Cutoff / assessment:** 2026-12-05T05:32:00Z (07:32:00 Asia/Jerusalem).  
**Event:** EVT-20260915-77F2AF287A3B; canonical key `AWS-MIDDLE-EAST-BAHRAIN-REGION-UAE-AZ-PAID-CAPACITY-TERMINAL-LOSS-20260915`.  
**Status:** BACKFILL / QUALIFIED R6 DETERIORATION / UNCALIBRATED / NO_TRADE.

## Наблюдаемый результат

[AWS Health Dashboard](https://health.aws.amazon.com/health/status?eventID=arn%3Aaws%3Ahealth%3Aus-east-1%3A%3Aevent%2FMULTIPLE_SERVICES%2FAWS_MULTIPLE_SERVICES_OPERATIONAL_ISSUE%2FAWS_MULTIPLE_SERVICES_OPERATIONAL_ISSUE_7EB95_9ACD11D39CE) фиксирует последовательный реализованный эффект: после физического повреждения инфраструктуры в марте платные сервисы Bahrain/UAE были нарушены; к 30 апреля Bahrain Region был недоступен, операции биллинга приостановлены, а клиентам предписано восстанавливаться из удалённых резервных копий и мигрировать. В обновлении **15 сентября 2026 03:22 PDT / 10:22 UTC** AWS сообщил, что не может восстановить доступ к ресурсам и данным, размещённым исключительно в Bahrain Region; аналогичный терминальный результат относится к UAE `mec1-az2`. [Amazon](https://www.aboutamazon.com/news/aws-bahrain-region-middle-east-conflict) подтверждает коммерческий региональный сервис и миграцию клиентов.

[Reuters от 15 сентября](https://wsau.com/2026/09/15/amazons-aws-is-unable-to-restore-access-to-bahrain-one-uae-cloud-data-zone-after-war-damage/) независимо подтверждает, что AWS исчерпал варианты восстановления и переводил клиентов в другие регионы. Это устойчивый `PAID_CAPACITY_INTERRUPTION`, а не план, backlog или неподтверждённая задержка.

По `OBSERVABLE_EVENT_QUALIFICATION_V2_1`: R6 DETERIORATION, `REPEATED_OR_TERMINAL_CONFIRMED`, confidence HIGH, ступень **+1 × cap 4 = +4**. Полная ступень основана на повторных нарушениях, приостановке биллинга, терминальном решении оператора и независимом подтверждении.

## Хронология, публикация и BACKFILL

- Первичные нарушения: март 2026; Bahrain Region стал недоступен после второго AZ-сбоя в апреле. Они служат историей одного причинного эффекта и не регистрируются отдельно.
- Дата экономического события для карточки: **15.09.2026**, терминальное решение оператора; точная отметка AWS **2026-09-15T03:22:00-07:00 / 10:22:00Z**, `FIRST_PUBLIC_VERIFIED`.
- BACKFILL discovery/verification checkpoint: **2026-12-05T05:28:11Z / 07:28:11 IL**; точный первый поисковый hit отдельно не журналировался. Регистрация 05:28:11Z, append-only review 05:32:00Z.
- Событие отсутствовало в текущем 55-событийном WTF-Viewer registry, открытых PR и на рабочей странице. Поэтому это впервые выявленное после подключения, новое для реестра восстановление подтверждённого пропуска.

## Самостоятельность и ограничения

Событие имеет отдельные оператора, географию, физический causal root и эффект потери платной мощности. Оно не совпадает с CoreWeave/Core Scientific billed MW, CoreWeave Forge, Cerebras, WhiteFiber/Nscale или Datasection. Замороженное R1 по Amazon измеряет enterprise capex/revenue intensity и не включает этот операционный эффект. Итог войны и повреждений учитывается **один раз только под R6**: приостановка биллинга не создаёт второй R5, повреждение площадок не добавляется повторно как R7, макро/геополитический контекст не получает числовую дельту.

Существенный контраргумент: эффект географически ограничен; большинство клиентов мигрировали в другие AWS Regions, часть UAE-нагрузок продолжала работать. AWS не раскрыла долю AI-нагрузки, число клиентов, потерю выручки, refunds/service credits или сегментный cash impact. Причина экзогенная — военные действия, поэтому результат не доказывает ухудшение AWS-wide AI ROI.

STATE `review_by` **2027-01-31T23:59:59Z**: требуется сверка обещанного обновления AWS в начале 2027 года. Reopen only on: восстановление/замена/окончательное списание мощности; первичная информация о возобновлении биллинга, refunds/service credits, потерях клиентов/выручки; исправление географии, хронологии или терминального решения; доказанная ошибка PIT/дедупликации.

## Обязательный пересчёт — выполнен

Штатный `challenger_v2_event_register.py --register`, затем `--assess` вызвали `evaluate_challenger_v2` на cutoff 05:32:00Z с frozen cohort `CHALLENGER_V2_RESEARCH_APPROVED_2026-11-04` и последним допустимым weekly snapshot.

- Новый AWS R6 STATE: **+4**; совокупный R6 после всех независимых действующих событий **+3,92**.
- R7 **+2**, R5 **0**, R3 **0**; общая signed event adjustment **+5,92**.
- Core coverage **92,73%**, core interval **[46,36;53,64]**; итог **[52,28;59,55]**, exact score `null`, `BOUNDED_RESEARCH_WITH_UNCERTAINTY`.
- Galaxy и Anthropic исключены как `STALE_STATE`; остальные допустимые независимые события учтены без повторного счёта.
- `UNCALIBRATED`; category=`null`; trading_signal=`false`; `NO_TRADE`. Champion не меняется.

[Датированный JSON](../../challenger/calculations/EVT-20260915-77F2AF287A3B_20261205T053200Z_049c26a2.json). Старый балл не переносился.

## Проверки, сохранение и охват

Реестр изменён append-only: новый ID и review добавлены, прежние события и расчёты не переписаны. Штатный `--check`, append-only base comparison, reader checks и exact-head CI должны пройти на обновлённой ветке; human research review остаётся обязательным. Merge автоматически не выполняется.

Текущий проход использовал предыдущий завершённый cutoff 2026-12-04T21:28:00Z с перекрытием от 20:58Z, актуальный реестр и открытые PR. Прочие свежие публикации и макро-контекст не дали отдельного нового QUALIFIED R3/R5/R6/R7 результата.

**Persistence:** `SAVED_IN_PR / PENDING_MERGE` после обновления PR #16; до подтверждения push — `PERSISTENCE_PENDING`. No automatic merge.
