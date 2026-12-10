# Challenger 2.1 Event Alert — ChronoScale contract repricing and Nebius Token Factory capacity degradation

**Cutoff / assessment:** 2026-12-10T08:25:02Z (10:25:02 Asia/Jerusalem).  
**Events:** EVT-20261203-F9034F26513A and EVT-20261125-934C6992A957.  
**Status:** two QUALIFIED observations / UNCALIBRATED / NO_TRADE.

## EVT-20261203-F9034F26513A — ChronoScale / Together AI: executed 72% price increase

### Наблюдаемый результат

[Signed Addendum 7 filed with the SEC](https://www.sec.gov/Archives/edgar/data/1549084/000149315226055766/ex10-1.htm) establishes that ChronoScale and Together AI executed an amendment on **2026-12-03** covering **3,072 NVIDIA H100 GPUs** that are already deployed and in service. The amendment immediately supersedes Addenda 1–6, provides an **18-month** extension beginning 2027-03-01 and bars convenience termination during that term, subject to specified exceptions. The [dated issuer release](https://ir.chronoscale.com/press-releases) states that pricing for the same capacity rises **72%** versus the prior contract.

This is an executed, enforceable change in customer/provider obligations with a same-capacity price baseline, not backlog or proposed capacity. Under `OBSERVABLE_EVENT_QUALIFICATION_V2_1`: `EXECUTED_CONTRACT_AMENDMENT`, R5 IMPROVEMENT, `SINGLE_VERIFIED_CHANGE`, confidence MEDIUM, **−0.5 × cap 3 = −1.5**.

### Publication, independence and limitations

- Event date: **2026-12-03**, day precision from the executed agreement.
- Exact first-public timestamp: **2026-12-07 08:00 EST / 13:00 UTC / 15:00 Israel**, proven by the issuer IR release list. The [SEC 8-K index](https://www.sec.gov/Archives/edgar/data/1549084/000149315226055766/0001493152-26-055766-index.htm) was accepted later, on 2026-12-08 07:30:26 ET.
- Detection / registration checkpoint: **2026-12-10 08:23:16 UTC / 10:23:16 Israel**; exact first search-hit instant was not separately clocked.
- Independent effect: distinct issuer, counterparty, signed addendum and price/term effect; counted once under R5, not again as R3 revenue, R6 commissioning or R7 timing.

Material counterargument: the extended service term starts only on 2027-03-01 and depends on site network upgrades. If an upgrade remains incomplete after the contractual window, Together AI may terminate the affected site or reduce price. Absolute hourly rate, total contract value, sites, margin, cash timing and recognized revenue are redacted. The 72% comparison is issuer-disclosed without an independent confirming source, so a full tier is not allowed.

STATE `review_by`: **2027-03-31T23:59:59Z**. Reopen on commencement, amendment, termination, repricing, upgrade failure, absolute realized economics or a verified PIT/scope correction.

## EVT-20261125-934C6992A957 — BACKFILL: Nebius Token Factory reduced paid GPU capacity

### Наблюдаемый результат

The [Nebius incident record](https://status.nebius.com/incidents/mkpn0850yzck) states that Token Factory in **tf-us1** had reduced GPU capacity from no later than **2026-11-25 18:22 UTC**, and some workloads might not receive expected capacity. On **2026-12-08 17:43 UTC** Nebius added that the issue had been identified and a fix was being implemented; the incident still has no Resolved update at this cutoff.

The official [Token Factory product page](https://nebius.com/models/openai/gpt-oss-120b) establishes paid per-token service and reserved dedicated GPU endpoints charged per minute. Nebius' [Q3 shareholder letter](https://assets.nebius.com/assets/5bc733ff-bed7-415c-af10-74ce7881a764/Nebius-SHL-2026-Q3.pdf) describes production workloads and a multi-hundred-million revenue run rate. The incident therefore documents an interruption of paid commercial capacity, not a generic software warning. Policy result: `PAID_CAPACITY_INTERRUPTION`, R6 DETERIORATION, `SINGLE_VERIFIED_CHANGE`, confidence MEDIUM, **+0.5 × cap 4 = +2**.

### BACKFILL, independence and limitations

- Event/publication time: **2026-11-25 18:22 UTC / 20:22 Israel**, operator-status post to minute; earlier exact onset is unknown.
- Original detection checkpoint: **2026-12-05 19:58:57 UTC / 21:58:57 Israel**. This run recovers an unfinished finding that was neither registered in PR #16 nor published on the Page.
- Current registration/review: 2026-12-10 08:23:16Z / 08:25:02Z, after the new December 8 Identified update.
- Independent effect: distinct issuer, product and service region from CoreWeave, AWS and other registered capacity events; counted once under R6 only.

Material counterargument: the status text says only that *some* workloads may not receive expected capacity. It discloses no affected GPU count, customers, billed minutes, service credits, refunds, SLA payments, revenue or cash effect. The component remains generally operational, other regions are unaffected, and the fix is in progress. These limits require the half-step tier.

STATE `review_by`: **2026-12-17T23:59:59Z**. Reopen on resolved/wider-impact/cause/capacity/remedy details or a verified PIT/scope correction.

## Mandatory recalculation — completed

The native `challenger_v2_event_register.py --register` and `--assess` path invoked `evaluate_challenger_v2` at cutoff **2026-12-10T08:25:02Z**, using frozen cohort `CHALLENGER_V2_RESEARCH_APPROVED_2026-11-04` and every still-admissible independent event.

- New R5 state: **−1.5**; aggregate R5 becomes **+1.5** after other active events.
- New R6 state: **+2.0**; aggregate R6 remains clipped at its **+4.0** cap.
- R3 **0.0**, R7 **+2.0**; total signed event adjustment **+7.5**.
- Core R1/R2/R4 observations from the 2026-12-02 frozen snapshot have expired at this cutoff. Core coverage is **0.00%**, core interval **[0,100]**.
- Final result is therefore only **[7.50,100.00]**, exact score `null`, status `LOW_COVERAGE_BOUND_ONLY`; no old exact score was carried forward.
- `UNCALIBRATED`; category=`null`; trading_signal=`false`; `NO_TRADE`. Champion is unchanged.

[ChronoScale dated recalculation](../../challenger/calculations/EVT-20261203-F9034F26513A_20261210T082502Z_6f2f384c.json) and [Nebius/latest aggregate recalculation](../../challenger/calculations/EVT-20261125-934C6992A957_20261210T082502Z_6f2f384c.json).

## Coverage, validation and persistence

The bounded pass starts from the previous completed cutoff **2026-12-05T18:50:58Z** with overlap from 18:30Z and checks delayed official IR/SEC/status disclosures through 2026-12-10T08:25:02Z. The CoreWeave offering disclosed new short-dated contracts and pricing, but not realized comparable R3 revenue/cost or a separate R5 payment/default outcome; it was not registered as another signal.

Registry changes are append-only. Native `--check`, append-only base comparison, reader checks and exact-head CI are required on the updated PR branch; human research review remains required. No automatic merge.

**Persistence:** `SAVED_IN_PR / PENDING_MERGE` after updating existing PR #16.

