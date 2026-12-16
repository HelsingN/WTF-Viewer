# AI CapEx Weekly Watch — 2026-12-16

**Report date:** 2026-12-16  
**Economic cutoff:** 2026-12-16 08:20 Asia/Jerusalem / 06:20 UTC  
**Last completed US regular session:** 2026-12-15  
**Captured at:** 2026-12-16 08:52 Asia/Jerusalem  
**Completeness:** **PARTIAL / LOW_COVERAGE**. Oracle and CoreWeave have fresh primary observations. Accepted MSFT, GOOGL, AMZN, META and IREN cohort observations are stale or unknown. GPU utilization/renewals, same-method prime-broker and lending panels, CFTC 4W/13W, the same-variant CRB 260-day mean and stable AI-sector OAS remain unavailable.

## Decision

**AI CapEx remains physically expanding, but the financial cycle is separating into funded delivery and financing-driven attrition.** Oracle delivered a gigawatt-scale campus ahead of schedule, reported OCI growth of 146% and was rewarded by the market. At the same time its quarterly free cash flow was negative $24.4bn and more than $110bn of customer prepayments, customer-provided hardware and vendor financing are needed to reduce upfront cash needs. CoreWeave obtained cheaper investment-grade contract-backed funding, while Nscale paused a funded Anthropic campus for lack of full project financing. Memory now supplies the clearest early physical warning: HBM/server contract demand remains firm, but DRAM spot prices are falling and 512Gb TLC NAND wafer spot fell 20.46% amid inventory liquidation.

| Required conclusion | Current state | Change since 2-Dec weekly |
|---|---|---|
| AI CapEx | **SUSTAINED, WITH FINANCIAL SELECTION** | Oracle delivery and Broadcom demand are strong; Nscale attrition and cash dependence worsen |
| Physical Cycle | **MIXED / EARLY WEAKNESS** | NAND/DRAM spot weakness emerges; delivered AI capacity and AI networking remain strong |
| Financial Cycle | **WARNING, WORSENING** | More contract-backed financing; Nscale construction pause |
| Credit State | **DISPERSION; ACCESS OPEN** | CoreWeave 7.4% implied yield improves; project funding remains decisive |
| Memory Cycle | **LATE-CYCLE DIVERGENCE** | HBM/server contracts firm, inventory-driven spot liquidation in NAND/DRAM |
| Cisco-2000 warning | **NARROW MECHANICS, NOT BROAD CONFIRMATION** | Inventory/spot-price leg appears in memory; accelerator/network bookings and margins have not collapsed |
| AI ROI / Payback | **ELEVATED EARLY WARNING** | Monetization can coexist with longer funding chains and weak FCF |
| Champion–Challenger divergence | **UNKNOWN formally** | Champion incomplete; Challenger interval too wide for a category |

## Champion — sole trading authority

**Champion State:** `UNKNOWN`. **Champion Trade State:** `NO_TRADE`. **Combined Score:** `null`. The full accepted F1–F5/technical/Asia input set is incomplete; no Challenger or overlay value fills it.

| Champion input | Current observation | Status |
|---|---|---|
| F1 CapEx discipline | Oracle reaffirmed FY27 CapEx $90–95bn; other four latest quarters carried | WARNING / PARTIAL |
| F2 GPU oversupply | H100 advertised median $4.10 vs $4.08 WoW; utilization and renewals unavailable | UNKNOWN canonical / NEUTRAL-WATCH research |
| F3 credit/backlog | CoreWeave funding improves; Nscale project pauses; Oracle funding offsets exceed $110bn | WARNING / DISPERSION |
| F4 semis/networking | AVGO +12.15%, MU +11.74%; NVDA -8.19%, AMD -0.76% | MIXED |
| F5 backlog quality | Oracle RPO $638bn and $42bn new OCI contracts; contracted funding is not profitable demand | WATCH |
| technical-v1 | SMH 409.58 below MA50 497.61 and MA200 527.21; 39.04% below 251-session high | CONFIRMED_WEAKNESS |
| Asia/leadership | Server/HBM contract strength vs Asia CSP cooling and memory spot liquidation | PARTIAL / MIXED |

No fresh canonical trade decision is formed.

## Challenger v2.1 — research only

**PIT:** 2026-12-16 08:20 Asia/Jerusalem. **Policy:** `OBSERVABLE_EVENT_QUALIFICATION_V2_1`.  
**Core interval:** **[12.73, 87.27]**. **Final interval:** **[22.23, 96.77]**. **Core coverage:** 25.45%; R1 20%, R2 20%, R4 35% (platform 20%, project/neocloud 50%).  
**Status:** `LOW_COVERAGE_BOUND_ONLY`; `category=null`; `calibration=UNCALIBRATED`; `trading_signal=false`; `NO_TRADE`.

This is a new PIT calculation, not a carry-forward of `[46.36,53.64]` or the corrected 2-Dec interval. Oracle supplies fresh R1/R2/R4 evidence and CoreWeave supplies fresh R4 evidence; all other expired issuer slots remain in the denominator as STALE/UNKNOWN.

| Factor | PIT output | Evidence decision |
|---|---:|---|
| R1 Monetization vs CapEx | [0.20, 1.80], 20% coverage | Oracle level 1: quarterly CapEx +156% YoY vs revenue +38%; OCI +146% is counterevidence |
| R2 Cash conversion / FCF | [0.20, 1.80], 20% | Oracle level 1: six-month FCF proxy -$29.8bn; OCF includes $11.9bn customer prepayments |
| R3 Project economics | 0.00 | No new comparable realized task-cost/unit-yield result |
| R4 Financing dependence | [0.35, 1.65], 35% | Oracle and CoreWeave level 1; funding available but material incremental dependence |
| R5 Contract quality | +1.50 | Eligible signed states after expiry/eligibility checks |
| R6 Capacity conversion | +4.00 cap | New Oracle Abilene -2 improvement qualifies, but aggregate deterioration remains above the +4 cap |
| R7 Project attrition | +4.00 cap | Nscale Monarch financing-driven construction pause remains active |

**New registered event:** `EVT-20261214-11D327570376`, Oracle Abilene, `QUALIFIED R6 IMPROVEMENT`, half-step impact -2 before factor clipping. It is completed revenue-generating capacity, not proof of utilization, margin or project IRR. The mandatory recalculation remains `[9.50,100]` on the stale core because R6 was already clipped at +4; the weekly fresh-core calculation is `[22.23,96.77]`.

| Physical confirmation | State | Evidence |
|---|---|---|
| P1 GPU compute | **NEUTRAL / WATCH** | H100 advertised median roughly flat; utilization, renewals and negotiated duration UNKNOWN |
| P2 Memory | **WATCH, worsening** | HBM/server contracts firm; DDR4 spot lower and TLC NAND wafer spot -20.46% WoW |
| P3 Semis/networking | **NEUTRAL / MIXED** | Broadcom raised FY27 AI guidance; AVGO/MU up, NVDA/SMH down |
| P4 Market/technical | **CONFIRMED_WEAKNESS** | SMH below MA50/MA200; VIX 25.40 and backwardated dated curve |

**Formal divergence class:** `UNKNOWN`. The Champion is incomplete and Challenger v2 has no calibrated category or trading authority.

## New primary evidence

### Oracle: monetization, cash conversion and financing in one quarter

Oracle's [14-Dec SEC-furnished results](https://www.sec.gov/Archives/edgar/data/1341439/000119312526495937/orcl-ex99_1.htm) reported revenue $22.1bn (+38%), OCI $10.0bn (+146%), RPO $638bn, and $42bn of new OCI contracts. It completed the Abilene gigawatt-scale campus ahead of schedule and stated that early delivered capacity contributed to cloud revenue growth. Quarterly OCF was $6.4bn, CapEx $30.825bn and FCF -$24.4bn. Full-year CapEx guidance remains $90–95bn.

The same release says Oracle completed $20bn of equity and senior-note issuance and expects roughly $110bn of upfront cash outlays to be deferred through $40bn customer prepayments, $45bn customer-provided hardware and $25bn vendor financing. The [10-Q](https://www.sec.gov/Archives/edgar/data/1341439/000119312526497485/orcl-20261130.htm) reports $11.867bn of six-month customer prepayments with a significant financing component and $59.324bn of six-month CapEx. This is primary evidence of both monetization and financing dependence.

Oracle closed at 108.32 on 15-Dec, +9.86% from the 14-Dec regular close. The market rewarded delivery, revenue growth and funding clarity despite negative FCF; it did not demand a near-term CapEx cut.

### CoreWeave: cheaper but more contract-dependent funding

CoreWeave's [14-Dec 8-K](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000496/crwv-20261211.htm) records a $4.347bn DDTL to fund GPUs and infrastructure for a customer contract. The facility is priced at SOFR+300bp with an implied 7.4% yield, investment-grade ratings and repayment from contracted customer cash flows. This improves cost versus 7.9% Q3 weighted-average debt cost and 12.2% at the 2025 IPO, while confirming that marginal capacity still depends on asset/contract-specific financing.

### Nscale: financing stress reaches construction

The canonical registry already records Nscale Monarch's financing-driven managed construction ramp-down as `EVT-20261209-646BC4407A64`, R7 deterioration +2 before factor clipping. It is new relative to the 2-Dec weekly, but was published and merged in the 10-Dec event package. It is carried into this weekly calculation, not presented as a 16-Dec discovery.

## Hyperscaler cash/CapEx and market response

Only Oracle has a new quarter. Other cash-flow rows are explicitly carried from the latest accepted disclosures; market returns are adjusted US regular-session closes from 8-Dec to 15-Dec.

| Issuer | Cash/CapEx evidence | Current investment/funding statement | Weekly RTH |
|---|---|---|---:|
| Microsoft | Carried: revenue $92.3bn; OCF $58.0bn; cash PPE $39.4bn; FCF proxy $18.6bn | H2 CapEx acceleration; accepted panel now stale | -11.45% |
| Alphabet | Carried: revenue $127.6bn; OCF $42.3bn; CapEx $51.4bn; FCF -$9.1bn | 2026 CapEx $195–205bn; accepted panel stale | -7.72% |
| Amazon | Carried: TTM OCF $168.3bn; TTM FCF about -$42.4bn | $220bn CapEx; convertible proposal carried | -3.30% |
| Meta | Carried: OCF $32.79bn; CapEx $34.91bn; FCF -$2.12bn | 2026 CapEx $135–145bn | -0.44% |
| Oracle | Q2 OCF $6.4bn; CapEx $30.825bn; FCF -$24.4bn | FY27 CapEx $90–95bn; >$110bn funding offsets | +11.46% weekly; +9.86% post-results |

Hardware/market: NVDA -8.19%, AMD -0.76%, AVGO +12.15%, MU +11.74%, SMH -3.15%, QQQ -3.57%, SPY -4.94%, CRWV -8.09%, IREN -11.31%. These are adjusted regular-session bars; no after-hours price is mixed in.

## Memory, Micron and Cisco-2000 warning

[TrendForce's 9-Dec update](https://www.trendforce.com/news/2026/12/09/insights-memory-spot-price-update-512gb-tlc-nand-wafer-spot-prices-tumble-20-46-amid-inventory-sell-offs/) records DDR4 1Gx8 spot down 1.85% WoW and 512Gb TLC NAND wafer spot down 20.46% amid excessive inventories, liquidity pressure and forced selling by traders/module houses/distributors. Its server DRAM bulletin says Asia CSP purchases cooled and spot prices weakened, while US CSP shortfall and server contract prices remained firm. No 17-Dec Micron earnings information is admitted into this cutoff.

**Micron peak-earnings trap:** current FY26 revenue, gross margin and EPS reflect exceptional pricing and mix. A normalized valuation must haircut DRAM/NAND ASP, gross margin and inventory turnover. The spot/contract divergence raises the probability that current earnings are above a mid-cycle base, but HBM/server strength and MU's +11.74% weekly move argue against treating the normalization as immediate.

**Cisco-2000 mechanics:** the memory channel now shows `capacity/inventory → forced spot liquidation → price decline`, a genuine narrow analogue. Broad confirmation still requires falling accelerator/network prices, order cancellations, rising finished-goods inventory and vendor gross-margin/bookings deterioration. Broadcom's raised AI revenue forecast and Oracle's early capacity delivery are counterevidence. Current diagnosis: partial memory-cycle mechanics, not a stack-wide Cisco 2000–01 collapse.

## AI ROI / Payback — six required answers

1. **Is AI demand growing? Yes.** OCI +146%, Oracle RPO $638bn, Broadcom's higher AI guide and firm server/HBM contracts confirm growth.
2. **Is monetization keeping up with capital deployment? Only selectively.** Oracle monetization accelerated, yet quarterly FCF was -$24.4bn and four other cohort observations expired without a new comparable quarter.
3. **Is payback lengthening? Indirectly yes; directly still incomplete.** Large prepayments/vendor financing and Nscale's pause show longer funding chains. No new comparable project IRR or realized unit-yield disclosure exists.
4. **Is financing more necessary or expensive? More necessary, but not universally more expensive.** CoreWeave's new facility costs less than its earlier debt; Oracle secured funding; Nscale could not finalize full project financing.
5. **Are marginal projects delayed/restructured/cancelled? Yes.** Nscale Monarch is a qualified funded-project pause. Oracle Abilene is the symmetric favorable outcome.
6. **Is financial stress reaching utilization/pricing/hardware? It has reached memory spot pricing and one construction project, but not broad GPU/network demand.** GPU utilization/renewals remain UNKNOWN.

Capacity funnel: Abilene reached `ENERGIZED → UTILIZED/MONETIZED` only to the extent Oracle linked early delivery to revenue; profitability remains unverified. Monarch reached funded/under-construction before pausing. Announced and contracted capacity elsewhere is not treated as profitable end demand.

## AI Compute Economics / Efficiency

1. **Comparable task-cost change:** UNKNOWN; no matched workload/hardware/quality disclosure.
2. **Monetization/pricing discipline:** Oracle OCI and cloud revenue grew sharply; H100 advertised median was stable, but negotiated prices are unavailable.
3. **Induced demand/rebound:** OCI contracts and Broadcom guidance support demand; no causal efficiency-to-demand denominator is public.
4. **Committed capacity implications:** Abilene monetized delivered capacity; Monarch paused for financing; private utilization and project payback remain UNKNOWN.
5. **Hypothesis assessment:** **INCONCLUSIVE / SELECTIVE SUPPORT.** Financing and memory spot evidence support fragility; Oracle delivery and AI networking demand contradict broad efficiency-induced overcapacity.

## Macro/Input-Cost Pain

**Score interval:** **38–61 / 100** (`WATCH` to `BREAK_ZONE`). M1 14/30; M2 11/20; M3 9–17/20; M4 4–19/30. The 10Y was 4.86% on 14-Dec, November CPI 3.7% YoY and energy +13.9%, the Fed raised its range to 4.00–4.25%, broad IG OAS was 101bp, and the same CRB price proxy was +27.15% YoY. `STAGFLATION_TRAP_FLAG=YES`; `FUNDING_BREAK_FLAG=UNKNOWN`; `EASING_FAILURE_FLAG=NO` because the Fed is hiking.

## Institutional de-risking

**State:** `H3_ACTIVE_DERISK`; **confidence:** MEDIUM; **weekly delta:** worsening volatility/breadth with improving futures nets. CFTC 8-Dec combined consolidated leveraged funds: Nasdaq long 47,530 / short 47,103 / spreading 44,554 / net +427 / WoW +13,817; S&P long 234,501 / short 433,667 / spreading 780,602 / net -199,166 / WoW +18,082. Same-variant 4W/13W are UNKNOWN.

Cboe 15-Dec: total/index/equity put-call 1.01/1.15/0.67; SKEW 135.63; VIX 25.40. VX Dec settlement 24.7431, Jan 23.7489 and Mar 23.4488: backwardation. Prime-broker and comparable securities-lending panels are UNKNOWN. There is no direct margin-call/haircut evidence for H4. Classic price-positioning divergence is absent because prices fell while CFTC directional nets improved.

## Coverage and audit

| Block | Freshness | Status / unknowns | Change |
|---|---|---|---|
| Champion | Market 15-Dec; Oracle 14-Dec | PARTIAL; Combined Score null | technical/market weakness worsened |
| Challenger v2 | 16-Dec PIT | LOW_COVERAGE; 13 issuer slots stale/unknown | fresh Oracle/CRWV; interval widened |
| Events | Registry 16-Dec | PARTIAL; 14-Dec Daily ledger pending | Oracle R6 improvement qualified |
| GPU | Prices week of 7-Dec | PARTIAL; utilization/renewals UNKNOWN | advertised price stable |
| Memory/semis | 9–15 Dec | PARTIAL | spot/inventory weakness emerged |
| Macro | 10–15 Dec | PARTIAL; CRB mean/OAS history unknown | stagflation flag turns YES |
| Institutional | CFTC 8-Dec; Cboe 15-Dec | PARTIAL; 4W/13W, PB/lending unknown | backwardation and broad selloff |

**Audit verdict: `CHANGES_REQUIRED` for COMPLETE; content package is suitable for review as PARTIAL.** Primary PIT facts, fresh-vs-carried labels, v2.1 causal dedup, separate P1–P4, and current frozen cohort were checked. Blocking gaps for COMPLETE are low cohort coverage, pending Daily Close reconciliation for the new HIGH event, unavailable utilization/renewals and institutional panels, and absence of owner reviewer PASS. Validator and exact-head CI results are reported separately after PR creation; green structure does not validate economic truth.
