# Challenger 2.1 BACKFILL — XMax / DSH / kt cloud 480-GPU B300 service enters billing

**Cutoff / assessment:** 2026-12-10T12:24:20Z (14:24:20 Asia/Jerusalem).  
**Event:** EVT-20261029-F7056FAA2F97.  
**Status:** QUALIFIED R6 IMPROVEMENT / UNCALIBRATED / NO_TRADE.

## Наблюдаемый результат

The [executed B300 GPUaaS agreement filed with the SEC](https://www.sec.gov/Archives/edgar/data/1473334/000149315226049569/ex10-1.htm) fixes service and billing commencement on **2026-10-29** for an initial configuration of **60 nodes / 480 NVIDIA B300 GPUs / 300 TB storage**. Charges accrue from that date without a separate acceptance-testing period; the same agreement states that no recurring service charges accrue before October 29. The [November 2 Form 8-K](https://www.sec.gov/Archives/edgar/data/1473334/000149315226049569/form8-k.htm) reports scheduled five-year charges of about **KRW 162.3bn / US$122.5m**, subject to delivery, credits and other adjustments.

The [November 17 guarantee disclosure](https://www.sec.gov/Archives/edgar/data/1473334/000149315226053780/form8-k.htm) supplies later support that XMax's board executed a corporate guarantee covering monthly billable service obligations. This is introduced paid capacity, not proposed GPUs, backlog or an expected future commissioning. Under `OBSERVABLE_EVENT_QUALIFICATION_V2_1`: `REVENUE_GENERATING_CAPACITY`, R6 IMPROVEMENT, `SINGLE_VERIFIED_CHANGE`, confidence MEDIUM, **−0.5 × cap 4 = −2.0**.

## Publication, BACKFILL and independence

- Event date: **2026-10-29**, day precision from the fixed service-and-billing commencement clause.
- First public: **2026-11-02 08:15:39 EST / 13:15:39 UTC / 15:15:39 Israel**, exact SEC acceptance timestamp proven by the [EDGAR submission header](https://www.sec.gov/Archives/edgar/data/1473334/000149315226049569/0001493152-26-049569-index-headers.html).
- BACKFILL detection / registration checkpoint: **2026-12-10 12:22:00 UTC / 14:22:00 Israel**. The exact first search-hit instant within this run was not separately logged.
- Deduplication: no matching XMax/DSH/KT event key, accession, source URL, causal root or effect existed in the WTF-Viewer or legacy registry, open PRs or active Page.
- Independent effect: a distinct issuer, provider, upstream operator and 480-GPU Korean service configuration. Counted once under R6; the same contract and guarantee are not counted again as R5, R3 or R7.

Material counterargument: no primary source quantifies utilization, external end-customer workloads, provider revenue recognition, cash collection or project return. The **$122.5m** is scheduled five-year charges, not realized revenue. The first **$2.1m** setup fee was due November 6 but payment is not expressly confirmed. The corporate guarantee was executed, but the standby letter of credit remained in process in the November 23 filing. Only the initial **480 GPUs** qualify; the 32-GPU expansion remains conditional on delivery and acceptance. These limits require the half-step tier.

STATE `review_by`: **2027-02-28T23:59:59Z**. Reopen on recognized revenue/cash/utilization, acceptance of the remaining 32 GPUs, SBLC issuance, service credit/suspension/default/amendment/termination, or a verified PIT/scope correction.

## Mandatory recalculation — completed

The native `challenger_v2_event_register.py --register` and `--assess` path invoked `evaluate_challenger_v2` at cutoff **2026-12-10T12:24:20Z**, using frozen cohort `CHALLENGER_V2_RESEARCH_APPROVED_2026-11-04` and every still-admissible independent event.

- New XMax R6 state: **−2.0**.
- Aggregate R6 remains clipped at **+4.0**: the new improvement replaces the same-sized WhiteFiber NC-1 improvement after that older STATE crossed its `review_by` at 11:50:56Z, while the remaining deterioration still exceeds the cap.
- Aggregate R5 becomes **+3.0** because the older CoreWeave termination-fee improvement independently crossed its `review_by` at 11:50:56Z; this +1.5 change is time-expiry, not an XMax effect.
- R3 **0.0**, R7 **+2.0**; total signed event adjustment **+9.0**.
- Frozen-core R1/R2/R4 coverage remains **0.00%**, core interval **[0,100]**.
- Final result: **[9.00,100.00]**, exact score `null`, `LOW_COVERAGE_BOUND_ONLY`; no stale exact score was carried forward.
- `UNCALIBRATED`; category=`null`; trading_signal=`false`; `NO_TRADE`. Champion unchanged.

[Dated recalculation](../../challenger/calculations/EVT-20261029-F7056FAA2F97_20261210T122420Z_42a8d17a.json).

## Coverage, validation and persistence

The bounded pass starts from the previous completed cutoff **2026-12-10T08:25:02Z** with overlap from 08:00Z and checks delayed official SEC/IR/operator disclosures through 12:24:20Z. Nebius tf-us1 remains `Identified` with no Resolved update; CoreWeave's scheduled US-EAST-18A power maintenance states that no customer impact is expected. Neither creates another QUALIFIED revision at this cutoff.

Registry changes are append-only. Native `--check`, append-only base comparison, reader checks and exact-head CI are required on PR #16; human research review remains required. No automatic merge.

**Persistence:** `SAVED_IN_PR / PENDING_MERGE` after updating existing PR #16.
