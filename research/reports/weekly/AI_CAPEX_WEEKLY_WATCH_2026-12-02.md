# AI CapEx Weekly Watch — 2026-12-02

> **Review revision r2 — 2026-12-04T02:33:27+00:00.** Corrects the omitted registry states in r1 at the unchanged 2-Dec 06:30 UTC economic cutoff. Official `evaluate_challenger_v2` gives core [46.36,53.64], signed adjustment -2.00, final **[44.36,51.64]**; exact=null, research only, UNCALIBRATED, NO_TRADE. [Original report r1](../attachments/revisions/AI_CAPEX_WEEKLY_WATCH_2026-12-02_r1.md), original r1 JSON and all earlier event calculations remain preserved. [Corrected capture r2](../attachments/data/research/weekly/weekly_challenger_v2_2026-12-02_r2.json) · [Dated reconciliation](../../challenger/calculations/WEEKLY_2026-12-02_r2_RECONCILIATION.json). No post-cutoff issuer evidence is added.

**Report date:** 2026-12-02  
**Economic cutoff:** 2026-12-02 08:30 Israel / 06:30 UTC  
**Last completed US regular session:** 2026-12-01  
**Original captured at:** 2026-12-02 08:55 Israel  
**Completeness:** **PARTIAL**. R4/MSFT and R4/GOOGL remain UNKNOWN. Current GPU utilization/renewals, current Cboe put/call and dated futures curve, same-variant CRB, a stable public AI-sector OAS, prime-broker and lending panels are unavailable. No 2-Dec US session is admitted.

## Decision

**AI CapEx remains physically resilient, while the financing cycle is deteriorating and spreading from neoclouds toward hyperscaler funding choices.** Amazon's proposed $13bn convertible issue is the week's primary new issuer fact. It does not prove funding stress because the transaction was proposed, access remained open and Amazon shares rose. It does show that negative free cash flow and the investment run-rate now require broader financing channels. Independent credit-market reporting adds sharper evidence: Oracle's median bond spreads widened 178bp over three months; CoreWeave's widened 557bp and yields reached about 17.5%. Against that, DRAM/HBM pricing and semiconductor equities rebounded strongly.

| Required conclusion | Current state | Weekly change |
|---|---|---|
| Physical Cycle | **RESILIENT / MIXED** | Semiconductor and memory evidence strengthened; no utilization confirmation |
| Financial Cycle | **WARNING, WORSENING** | Amazon proposed convertible; Oracle/CoreWeave spreads widened |
| Credit State | **ELEVATED DISPERSION; FUNDING OPEN** | High-quality issuers retain access, leveraged infrastructure reprices sharply |
| Memory Cycle | **TIGHT / LATE-CYCLE WATCH** | DRAM revenue and contract prices rise; capacity and customer affordability risks increase |
| Cisco-2000 warning | **NO BROAD MECHANICAL CONFIRMATION** | Capacity acceleration is visible; bookings/pricing/margins collapse is not |
| AI ROI / Payback | **ELEVATED EARLY WARNING** | Financing dependence and required yield rise faster than observed physical weakness |
| Champion–Challenger divergence | **UNKNOWN formally** | Champion incomplete; research Challenger stays elevated while hardware rebounds |

## Champion — sole trading authority

**Champion State:** `UNKNOWN`. **Champion Trade State:** `NO_TRADE`. **Combined Score:** `null`. The mandatory accepted input set is incomplete; Challenger and overlays do not fill it.

| Input | Current observation | Status |
|---|---|---|
| F1 CapEx discipline | No new hyperscaler quarter; all five retain high spending plans | CARRIED_RECHECKED |
| F2 GPU oversupply | No fresh matched rental/utilization/renewal series | UNKNOWN canonical / WATCH research |
| F3 credit/backlog | Amazon financing expands; Oracle/CoreWeave spreads widen | WARNING |
| F4 semis/networking | NVDA +0.83%, AMD +12.20%, AVGO +13.54%, MU +16.16%; no new guidance cut | ANTI_REVERSAL / MIXED |
| F5 backlog quality | Existing Cerebras service credits persist; no new executed cancellation | WARNING, unchanged |
| technical-v1 | SMH 467.13 below MA50 533.65 and MA200 526.29, despite +9.46% weekly | CONFIRMED_WEAKNESS, improving |
| Asia/leadership | HBM4/DRAM price evidence strong; full comparable Asia panel unavailable | PARTIAL |

No fresh canonical trading decision is formed.

## Challenger v2.1 — research only

**PIT:** 2026-12-02 08:30 Israel. **Policy:** `OBSERVABLE_EVENT_QUALIFICATION_V2_1`.  
**Core interval:** **[46.36,53.64]**. **Final interval:** **[44.36,51.64]**. **Coverage:** 92.73%; R4 80%, platform stratum 60%, project/neocloud 100%.  
**Status:** `BOUNDED_RESEARCH_WITH_UNCERTAINTY`; `category=null`; `calibration=UNCALIBRATED`; `trading_signal=false`; `NO_TRADE`.

The fixed R1/R2 sources were reopened and remain comparable; there was no new issuer quarter. Amazon's proposed convertible replaces its prior R4 observation source while leaving its reviewed level at 1: incremental dependence, accessible funding, no failure. R4/MSFT and R4/GOOGL remain UNKNOWN. Registry reconciliation includes five eligible independent QUALIFIED states at the original cutoff: Core Scientific -2 R6; Nscale Loughton +1.5 R5; WhiteFiber NC-1 -2 R6; WhiteFiber settlement collection -1.5 R5; Cerebras +2 R6. R5 nets to 0, R6 to -2, total -2.00. The four backfills were already registered before the cutoff; this revision restores their omitted contributions and does not create new qualifications or infer new deployments in December.

| Factor | PIT result | Decision |
|---|---:|---|
| R1 Monetization vs CapEx | [1.00,1.00] | Five-issuer enterprise panel rechecked; no new quarter |
| R2 Cash conversion / FCF | [1.00,1.00] | Same-basis cash panel rechecked; negative/weak conversion persists |
| R3 Project economics | 0.00 | No new comparable realized task-cost or unit-yield outcome |
| R4 Financing dependence | [0.80,1.20] | Amazon new financing proposal; MSFT/GOOGL UNKNOWN |
| R5 Contract quality | 0.00 | Nscale cancellation +1.5 and WhiteFiber collection -1.5 offset |
| R6 Capacity conversion | -2.00 | Core Scientific -2, WhiteFiber NC-1 -2, Cerebras +2; independent scopes |
| R7 Project attrition | 0.00 | No new funded-project economic defer/cancel/restart |

Amazon's HIGH event is registered as `EVT-20261201-9952CF654DC2` and decided `CORE_ONLY / R4`. It does not trigger a signed-event recalculation.

| Physical confirmation | State | Evidence |
|---|---|---|
| P1 GPU compute | **WATCH** | Utilization/renewals UNKNOWN; prior rental-price pressure remains, hardware equities recovered |
| P2 Memory | **WATCH** | DRAM/HBM prices and revenue strong; capacity additions and LTA/customer absorption limits rise |
| P3 Semis/networking | **ANTI_REVERSAL** | Strong weekly rebound and no new supplier guidance cut |
| P4 Market/technical | **CONFIRMED_WEAKNESS, improving** | SMH remains below MA50/MA200 and 30.17% below high despite +9.46% rebound |

**Formal divergence class:** `UNKNOWN`, because Champion is incomplete. Challenger is not a trading signal.

## New evidence and counterevidence

### PRIMARY FACT — Amazon broadens funding channels

At 07:01 EST on 1-Dec, Amazon announced a proposed private placement of $13bn convertible senior notes due 2030 and an option for an additional $2bn. Proceeds may include debt repayment and CapEx. Terms and closing were not yet primary-verified. This follows the latest quarterly baseline: TTM OCF $168.3bn, TTM FCF about -$42.4bn, 2026 cash CapEx guidance about $220bn and a Q3-disclosed $17.5bn delayed-draw loan actually drawn. The Dec-1 regular-session stock rose 1.46%, so the market did not reward a CapEx cut or punish the financing at the close.

### INDEPENDENT CONFIRMATION — credit dispersion

Reuters reported before the cutoff that Oracle's median bond spreads widened 178bp over three months versus 15bp for Alphabet, Amazon, Meta and Microsoft; CoreWeave's four unsecured bonds widened a median 557bp, with yields around 17.5%. CoreWeave's planned GPU-backed facility was expected to yield 7–7.5% and cover more than 90% of associated CapEx. This is strong evidence of lender discrimination and refinancing dependence, but the comparison is not a stable public sector OAS basket and therefore is not substituted into Macro Pain M4.

### INDEPENDENT CONFIRMATION — memory remains physically strong

TrendForce reported 3Q26 DRAM industry revenue +24.5% QoQ. North American CSP RDIMM orders drove pricing; conventional DRAM contract prices were projected +10–15% QoQ and overall prices including HBM +15–20%. Samsung HBM4 shipments lifted ASP, SK hynix revenue rose 43.4% QoQ and Micron revenue 10.4%. Counterevidence to an unlimited cycle: bit shipments are expanding, almost half of procurement volumes have LTA price ceilings, and PC/smartphone customers are near their ability to absorb increases.

## Hyperscaler cash/CapEx baseline and market response

No hyperscaler reported a new quarter. Cash-flow periods are carried and rechecked; market returns are matched 24-Nov to 1-Dec regular sessions.

| Issuer | Latest cash/CapEx fact | Current guidance/financing | Weekly RTH |
|---|---|---|---:|
| Microsoft | Revenue $92.3bn; OCF $58.0bn; cash PPE $39.4bn; FCF proxy $18.6bn | H2 CapEx acceleration | -4.17% |
| Alphabet | Revenue $127.6bn; OCF $42.3bn; CapEx $51.4bn; FCF -$9.1bn | 2026 CapEx $195–205bn | +7.50% |
| Amazon | Sales $201.9bn; TTM OCF $168.3bn; TTM FCF -$42.4bn | $220bn CapEx; proposed $13bn convertible + $2bn option | +4.04% |
| Meta | OCF $32.79bn; CapEx $34.91bn; FCF -$2.12bn | 2026 CapEx $135–145bn | +9.86% |
| Oracle | OCF $23.10bn; CapEx $28.50bn; FCF -$5.40bn | $20bn equity/notes; widening spreads | -0.25% |

Hardware/market: NVDA +0.83%, AMD +12.20%, AVGO +13.54%, MU +16.16%, SMH +9.46%, QQQ +5.00%, SPY +2.82%. These are adjusted regular-session bars. No after-hours quote is mixed into the comparison.

## Memory, Micron and Cisco-2000 warning

**HBM/DRAM:** contract pricing, CSP orders and HBM4 mix remain anti-reversal. Capacity and bit shipments are expanding, and LTA ceilings plus customer affordability create a later-cycle margin risk.  
**NAND/eSSD:** the prior oversupply warning remains; no fresh comparable reversal of that warning was retrieved.  
**Micron peak-earnings trap:** MU rose 16.16% this week and current P/E remains tied to exceptional ASP/margin conditions. A normalized valuation must haircut DRAM/NAND ASPs and gross margin through the cycle. Strong HBM does not remove the trap; it delays the earnings normalization trigger.

**Cisco-2000 mechanics:** broad confirmation is absent. The sequence has reached capacity acceleration and financing dependence, but not a system-wide transition to excess finished inventory, collapsing bookings, falling accelerator/network prices and gross-margin compression. Current state is valuation/credit/cycle risk with narrow earlier warning, not Cisco 2000–01 mechanics across the stack.

## AI ROI / Payback — six required answers

1. **Is AI demand growing? Yes.** CSP memory orders, DRAM/HBM pricing and semiconductor performance confirm demand.
2. **Is monetization keeping up with capital deployment? Not consistently.** Amazon, Meta, Alphabet and Oracle cash conversion remains weak relative to CapEx; Amazon added a new funding channel.
3. **Is payback lengthening? Indirect evidence strengthened, direct project evidence remains incomplete.** Rising Oracle/CoreWeave spreads and required yields raise hurdle rates, but no new matched realized payback disclosure appeared.
4. **Is financing more necessary or expensive? Yes.** Amazon proposed convertibles; Oracle/CoreWeave credit spreads widened sharply; CoreWeave relies on DDTLs, prepayments and asset backing.
5. **Are marginal projects delayed/restructured/cancelled? No new qualified funded-project event.** Existing Cerebras service credits persist; no new R7 outcome was verified.
6. **Is financial stress reaching utilization/pricing/hardware? Not broadly.** Credit stress is clear, but semis and memory strengthened; matched utilization and renewals remain UNKNOWN.

Capacity funnel discipline is unchanged: ANNOUNCED and CONTRACTED are not equivalent to FUNDED, ENERGIZED, UTILIZED, MONETIZED or ECONOMICALLY_PROFITABLE. China property is only a causal analogy for leverage and pre-funding; compute is fungible, redeployable and depreciates much faster.

## Macro / Input-Cost Pain

**Score interval: 14–61/100 (`NORMAL` to `BREAK_ZONE`).** M1=11–17/30; M2=1–17/20; M3=0–20/20; M4=2–7/30.

- US 10Y was 4.93% on 30-Nov, +18bp from 31-Aug.
- Broad IG OAS remains the dated 23-Nov 97bp observation, +16bp over three months; the latest value was not retrievable.
- Current CPI YoY and same-variant CRB history remain UNKNOWN; no zero fill.
- `FUNDING_BREAK_FLAG=UNKNOWN`: severe AI debt repricing is observed, but the required debt-below-95 plus difficult syndication pair was not fully verified.
- `STAGFLATION_TRAP_FLAG=UNKNOWN`; `EASING_FAILURE_FLAG=UNKNOWN`.

## Institutional de-risking

**H-state:** `H3_ACTIVE_DERISK`; confidence MEDIUM; weekly delta **improving market stress with persistent hedging**. No direct margin-call, haircut or forced-liquidation evidence supports H4.

| Input | Current observation | Weekly read |
|---|---:|---|
| CFTC Nasdaq 20974+ leveraged | L 58,087 / S 60,393 / spread 53,903 / net -2,306 | WoW +10,306; 4W/13W UNKNOWN same variant |
| CFTC S&P 13874+ leveraged | L 229,791 / S 426,829 / spread 825,727 / net -197,038 | WoW +13,593; 4W/13W UNKNOWN same variant |
| Put/call | 19-Nov total 1.01 / index 1.20 / equity 0.62 | Stale; current UNKNOWN |
| SKEW / VIX | 140.37 on 23-Nov / 21.96 on 30-Nov | VIX improved; current SKEW stale |
| VIX futures curve | UNKNOWN for 30-Nov | No shape inferred |
| Prime broker / lending | UNKNOWN / UNKNOWN | No public comparable current panels |
| Forced deleveraging | NO direct evidence | H3, not H4 |
| Price-positioning divergence | YES | Equities rebounded while leveraged nets remained short |

CFTC uses TFF futures-and-options combined, consolidated codes and leveraged-fund category, positions Tuesday 24-Nov. Missing 4W/13W is explicitly unresolved rather than mixed with another variant.

## AI Compute Economics / Efficiency

1. **Comparable efficiency/task-cost change:** UNKNOWN; no matched useful-task denominator.
2. **Monetization/pricing discipline:** Financing discipline tightened; no new matched GPU pricing series.
3. **Induced demand/rebound:** Supported by CSP memory orders and hardware recovery; end-customer ROI remains incomplete.
4. **Committed-capacity implications:** Higher funding yields lengthen required payback before physical oversupply; no new utilization/renewal observation.
5. **Hypothesis assessment:** **Supported financially, inconclusive physically.** Counterevidence is rising HBM/DRAM pricing and hardware strength. Next check is whether credit repricing causes executed contract/project changes or hardware/rental weakness.

## Coverage and change

| Block | Freshness | Status | Change vs 25-Nov |
|---|---|---|---|
| Champion | market through 1-Dec | PARTIAL | Hardware rebound; score withheld |
| Challenger v2.1 | PIT 2-Dec 08:30 Israel | PARTIAL; [44.36,51.64] | Amazon enters R4 evidence; r2 reconciles all five eligible signed states |
| Hyperscaler cash/CapEx | latest quarters rechecked 2-Dec | CARRIED_RECHECKED | No new quarter |
| GPU compute | no new comparable utilization series | PARTIAL | No valid matched weekly update |
| Memory/semis/networking | 1-Dec | PARTIAL | DRAM/HBM strength; capacity/affordability risk |
| Macro | 10Y 30-Nov; IG OAS 23-Nov | PARTIAL; 14–61 | Term yield stable; sector credit dispersion worsened |
| Institutional | CFTC 24-Nov; VIX 30-Nov | PARTIAL / H3 | Positioning improved but remained defensive |
| Event registry | 2-Dec review | PARTIAL | Amazon HIGH registered CORE_ONLY; daily reconciliation pending |

Unknowns: R4/MSFT and R4/GOOGL; GPU utilization/renewals/contract duration; CFTC 4W/13W; current put/call/SKEW/futures curve; same-variant CRB; current broad IG and stable AI-sector OAS; prime-broker/lending panels; HBM sell-through/double ordering; Amazon final pricing/closing; full Asia panel. Each remains UNKNOWN for the stated data-access or comparability reason and will reopen only on a new comparable source.

## Audit verdict

**CHANGES_REQUIRED for COMPLETE; PASS as a PARTIAL research package, subject to exact-head CI and owner review.** The material new issuer event is correctly routed to R4/CORE_ONLY; it is not a signed R3/R5/R6/R7 event. PIT cutoff, frozen cohort, counterevidence, separate P1–P4, `category=null`, `UNCALIBRATED`, `trading_signal=false` and `NO_TRADE` are preserved. Required unknowns prevent COMPLETE. This content verdict does not replace owner reviewer PASS.

## Source ledger

| Availability / observation | Class | Source |
|---|---|---|
| Amazon proposed financing, primary release 1-Dec; known public by 12:01 UTC | PRIMARY FACT | [Amazon](https://press.aboutamazon.com/2026/12/amazon-com-inc-announces-proposed-offering-of-13-billion-convertible-senior-notes) |
| AI debt spreads, published 2-Dec 05:03 UTC | INDEPENDENT CONFIRMATION | [Reuters](https://www.reuters.com/legal/transactional/ai-debt-selloff-exposes-growing-divide-financing-its-growth-2026-12-02/) |
| DRAM revenue/pricing, published 1-Dec | INDEPENDENT CONFIRMATION | [TrendForce](https://www.trendforce.com/presscenter/news/20261201-13333.html) |
| CFTC TFF combined positions 24-Nov, published 27-Nov | PRIMARY_POSITIONING_DATA | [CFTC](https://www.cftc.gov/dea/options/financial_lof.htm) |
| VIX 21.96 observed 30-Nov | PRIMARY_MARKET_DATA | [Cboe](https://www.cboe.com/tradable-products/vix) |
| Treasury yield 30-Nov | PRIMARY_MARKET_DATA | [FRED DGS10](https://fred.stlouisfed.org/series/DGS10) |
| Regular-session equity bars 24-Nov and 1-Dec | PRIMARY MARKET PROVIDER | Massive adjusted daily aggregates |


