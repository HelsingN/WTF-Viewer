# Challenger 2.1 BACKFILL — Nscale Monarch construction pause on financing delay

**Cutoff / assessment:** 2026-12-10T15:23:28Z (17:23:28 Asia/Jerusalem).  
**Event:** EVT-20261209-646BC4407A64.  
**Status:** QUALIFIED R7 DETERIORATION / UNCALIBRATED / NO_TRADE.

## Observable economic result

Nscale's [December 9 corporate statement reproduced verbatim by WSAZ](https://www.wsaz.com/2026/12/09/work-temporarily-pausing-stages-data-center-site/) says that it began a managed ramp-down of construction at the Monarch Compute Campus and expects work to pause in stages while it addresses project financing. Critical safety and compliance crews remain active, but ordinary construction is being reduced rather than continuing on the prior trajectory.

The same-project economic base is independently documented in Nscale's [November 12 SEC S-1/A](https://www.sec.gov/Archives/edgar/data/2110365/000119312526458722/ck0002110365-20261112.htm): Nscale acquired Monarch in March 2026; approximately **$1.0bn** of Building 1 data-center and power capex had been incurred by 2026-09-30; four Anthropic service agreements provide aggregate payments of up to approximately **$44.6bn**; and Nscale had not obtained binding commitments for the required data-center and GPU financings. The filing also states that Anthropic may terminate an affected tranche without liability after specified delivery-delay thresholds. Nscale's [March acquisition announcement](https://www.nscale.com/press-releases/nscale-acquires-american-intelligence-power-corporation) independently fixes the acquired project identity and scope.

This is an observed financing-driven deferral of an acquired, materially funded and customer-contracted site, not merely a forecast or proposed MW. Under `OBSERVABLE_EVENT_QUALIFICATION_V2_1`: `FUNDED_SITE_ECONOMIC_DEFERRAL`, R7 DETERIORATION, `SINGLE_VERIFIED_CHANGE`, confidence MEDIUM, **+0.5 × cap 4 = +2.0**.

## Publication, BACKFILL and independence

- Event date: **2026-12-09**, day precision from Nscale's “as of today” statement; exact ramp-down start time is not disclosed.
- Public availability: known public by **2026-12-09 17:45 EST / 22:45 UTC / 2026-12-10 00:45 Israel**, from the timestamped WSAZ publication carrying the full corporate statement. This is a conservative public-by bound, not an invented first-post minute.
- BACKFILL detection / registration checkpoint: **2026-12-10 15:21:37 UTC / 17:21:37 Israel**. The exact first search-hit instant within the run was not separately logged.
- Deduplication: no matching Monarch financing-pause key, source URL, causal root or effect existed in the WTF-Viewer or legacy registry, open PRs or active Page.
- Independent effect: distinct West Virginia campus, Anthropic contracts, financing causal root and construction-delay effect from the registered Nscale/Microsoft Loughton termination and WhiteFiber/Nscale NC-1 billable-capacity event. Counted once under R7 only; no R5, R6 or R3 duplicate.

Material counterargument: the pause is staged rather than an immediate sitewide stop; critical crews remain, a holiday shutdown had already been planned, and Nscale expects financing to close and construction to resume in Q1 2027. No revised delivery date, Anthropic termination, booked impairment, lender default, incremental cash loss or contractor liability is disclosed. These limits require the half-step tier.

STATE `review_by`: **2027-01-31T23:59:59Z**. Reopen on financing close and material construction resumption; revised delivery timing; further delay, impairment, contract amendment or Anthropic tranche termination; quantified cash loss or contractor liabilities; or a verified duplicate/PIT/scope correction.

## Mandatory recalculation — completed

The native `challenger_v2_event_register.py --register` and `--assess` path invoked `evaluate_challenger_v2` at cutoff **2026-12-10T15:23:28Z**, using frozen cohort `CHALLENGER_V2_RESEARCH_APPROVED_2026-11-04` and every still-admissible independent event.

- New Monarch R7 state: **+2.0**.
- Aggregate R7 rises from **+2.0 to the +4.0 cap**.
- R3 **0.0**, R5 **+3.0**, R6 **+4.0**; total signed event adjustment **+11.0**.
- Frozen-core R1/R2/R4 coverage remains **0.00%**, core interval **[0,100]**.
- Final result: **[11.00,100.00]**, exact score `null`, `LOW_COVERAGE_BOUND_ONLY`; no stale exact score was carried forward.
- `UNCALIBRATED`; category=`null`; trading_signal=`false`; `NO_TRADE`. Champion unchanged.

[Dated recalculation](../../challenger/calculations/EVT-20261209-646BC4407A64_20261210T152328Z_7848fc5a.json).

## Coverage, validation and persistence

The bounded pass starts from the previous completed cutoff **2026-12-10T12:24:20Z**, overlaps the December 9 statement and checks official SEC/IR/operator publications through 15:23:28Z. Nebius tf-us1 remains `Identified` with no Resolved update. CoreWeave's current scheduled maintenance states that no customer impact is expected. No other new independently evidenced R3/R5/R6/R7 result qualified in this pass.

Registry changes are append-only. Native `--check`, append-only base comparison, package checks and exact-head CI are required on PR #16; human research review remains required. No automatic merge.

**Persistence:** `SAVED_IN_PR / PENDING_MERGE` after updating existing PR #16.
