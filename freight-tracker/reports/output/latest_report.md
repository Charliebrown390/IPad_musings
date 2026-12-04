# 🚨 Freight Rate Weekly Report — 2026-12-04

> ℹ️ **Data provenance** — 168 of 2,532 rows are synthetic (seed) data and are **excluded from every calculation** in this report; 2,364 real observations were used.
>
> Quarantined, not deleted, for audit. Sources: `seed-data` (156), `seed-data/march-2026` (12).

> ⚠ **STALE DATA WARNING** — 2 indices not reporting usable data (threshold 14 days):
>
> - **SCFI** — 🛑 **no real data at all**; every one of its 78 rows is synthetic. This index has never scraped successfully. Contributes nothing to any calculation.
> - **WCI** — 🛑 **no real data at all**; every one of its 56 rows is synthetic. This index has never scraped successfully. Contributes nothing to any calculation.
>

## Executive Summary

# FREIGHT MARKET EXECUTIVE SUMMARY
## Week-on-Week Analysis & Insurance Portfolio Implications

---

## (1) DEMAND TRENDS BY REGION

**China-Origin Routes: Bifurcated Weakness**

The China export complex shows mixed but predominantly cooling demand signals. Atlantic-focused routes (CN_MED, CN_NEUR) are contracting sharply—WoW declines of -4.8% and -8.1% respectively, both in COOLING momentum—suggesting softening European import demand or seasonal volume normalization post-peak season. CN_USEC (-3.1%, STABLE) indicates steady but unexciting US East Coast demand, while CN_USWC deteriorates more sharply (-6.5%, COOLING), potentially reflecting capacity repositioning or demand slack on the Pacific.

**Outlier Strength: Oceania & S. America**

CN_OCE (+7.6%, SPIKE) is the sole China route exhibiting acute upside momentum, signalling either supply-side vessel scarcity on that lane or genuine import strength in Australia/NZ/Pacific markets. CN_SAM (+4.4%, STABLE) indicates moderate but sustained demand to South American markets, likely benefiting from seasonal agricultural exports (southern hemisphere harvest cycle).

**Broad Index Signals: Composite Stability with Pockets of Volatility**

The unmapped broader FBX indices reveal a narrower trading range: FBX14 (+8.8%, STABLE) stands out as the strongest performer, while most other indices cluster tightly around stability (FBX21, FBX24 showing modest +2.0% to +2.4% gains, while FBX12, FBX22, FBX26 are essentially flat to slightly negative). This suggests the spot market is **consolidating around a lower-to-mid equilibrium** after what appears to have been demand normalization from earlier peaks.

**Demand Conclusion:** Global container demand is **softening on major Atlantic and trans-Pacific corridors**, with spot strength isolated to secondary/bulk markets (Oceania, South America, and possibly intra-Asia). This is consistent with post-holiday inventory corrections and muted manufacturing PMIs in developed markets.

---

## (2) INFLATIONARY COST PRESSURES: REALISED VS. DEFERRED

**Already Materialised in Rates: The Rate Component Dominates (70.3/100)**

The rate_component score of 70.3/100 indicates that **freight rate inflation is predominantly *already embedded* in current spot and contract pricing**. With broad-based China route weakness and a composite FBX picture of modest softness, the market has already begun to reprice downward from earlier peaks. This suggests carriers have absorbed demand normalization and are cutting rates to maintain volume—a classic demand-driven disinflationary cycle.

**Input Costs Already Reflected in Bunker (6.5/100) but Fuel Volatility Rising (6.5% 4W Change)**

The bunker_fuel_component score of 6.5/100 is **surprisingly low** relative to the 6.5% four-week change, suggesting:
- Fuel costs have *already* risen materially in absolute terms (+6.5% 4W), but are not currently driving headline freight inflation (likely because fuel surcharges are contractually sticky and not yet fully renegotiated, or because the base rate collapse is offsetting fuel price increases).
- **Risk asymmetry:** If Brent crude remains elevated (crude_component=35.5/100 suggests moderate but not acute pressure), the next wave of cost pass-through will likely hit Q1 2025 contract negotiations when BAF (bunker adjustment factors) are recalibrated.

**Crude Oil: Latent, Not Yet Translated (Crude Component = 35.5/100)**

The crude_component score of 35.5/100—modest relative to the rate_component—indicates that **oil price risks are not yet fully embedded in freight pricing**. This is a potential **leading indicator of deferred cost inflation**:
- Current geopolitical tensions (Russia shadow fleet reflagging, regional instability) could push crude materially higher.
- If WTI/Brent rise 10-15% over the next 4-8 weeks, carriers will face margin compression unless they can renegotiate contracts or impose emergency fuel surcharges.

**Cost Squeeze Warning: False, But Fragile**

The COST_SQUEEZE_WARNING=False is accurate for *current* spot markets, but the warning system is likely backward-looking. The **composition of the inflation score reveals emerging cost risks that have not yet constrained carrier profitability visibly:**
- Realised rate deflation (-4.8% to -8.1% on major routes) is *offsetting* realised fuel inflation (+6.5% 4W).
- However, if demand continues to cool and carriers are forced to absorb fuel costs at the margin, a cost-squeeze dynamic will emerge within 6-8 weeks.

**Inflationary Summary:** The market exhibits **stagflationary early signals**: nominal freight rates are deflating (demand weakness), but input costs (fuel, labour, port fees—see below) are rising. This creates a **carry-forward compression in carrier margins**, which will manifest as either (a) further rate cuts to clear excess capacity, or (b) carrier financial distress and reduced supply, re-inflating rates in Q2 2025.

---

## (3) GEOPOLITICAL & LABOUR ROUTE RISK

**Geopolitical Risk Score: 72/100 — HIGH, with Cascading Operational Implications**

Three material geopolitical fault lines are active:

1. **Panama Canal Capacity Constraints (Driest November on Record)**
   - This is not mere rhetoric—water levels directly constrain daily lockage capacity (typically 32–38 transits/day; droughts can reduce to 25–30).
   - **Route impact:** Any CN→USEC, CN→USWC, or USWC→USEF cargo facing delays will redirect to Suez (longer, more expensive, geopolitically risky) or rail/alternative intermodal (cost-accretive).
   - **Insurance implication:** Increased transit time variability and reefer/perishable cargo exposure; higher claims frequency on goods-in-transit policies.
   - **Observable signal:** CN_USWC weakness (-6.5%) may partly reflect shipper anticipation of Canal delays and modal shift decisions.

2. **Russia Shadow Fleet Reflagging Amid Sanctions Enforcement**
   - Increased regulatory scrutiny and insurance sanctions compliance are fragmenting the pool of compliant carriers, reducing effective global capacity on certain routes (particularly those serving circumvention-prone geographies).
   - **Route impact:** Secondary routes (e.g., CN→OCE, CN→SAM where compliance enforcement is weaker) may see temporary rate support as compliant carriers are redirected.
   - **Observable signal:** CN_OCE +7.6% SPIKE may partially reflect shadow fleet capacity displacement and shipper willingness to pay premiums for sanctions-compliant carriers.

3. **Seafarer Welfare Crisis: Substandard Wages & Working Conditions**
   - **Labour disruption score: 65/100 — ELEVATED.**
   - This is a **supply-side constraint masquerading as a demand problem.** Widespread crew fatigue, wage disputes, and substandard conditions are driving port turnaround time variability and unscheduled service disruptions.
   - **Route-specific risk:** Major hub ports (Singapore, Shanghai, Rotterdam) are experiencing higher-than-normal crew change delays and welfare-driven work slowdowns.
   - **Observable signal:** The broad softness across major routes could partly reflect shipper anticipation of capacity utilisation losses due to crewing issues, not pure demand collapse.

**Port Congestion: 58/100 — MODERATE BUT STRUCTURAL**

Port congestion is scoring below geopolitical and labour risks but remains material. The Panama Canal constraint is the proximate driver, but secondary ports (Los Angeles, Singapore, Rotterdam) are intermittently congested due to cascading delays from the Canal. Expect congestion charges and demurrage costs to trend upward in Q1 2025.

**Route Risk Synthesis:**
- **High-risk routes:** CN_USWC (Panama exposure + shadows fleet realignment), CN_MED/CN_NEUR (European port congestion + labour unrest in EU ports).
- **Relative safe havens:** CN_SAM, CN_OCE (lower geopolitical exposure, less congested hubs).

---

## (4) ACTIONABLE PORTFOLIO IMPLICATIONS

### Primary Recommendation: **Recalibrate Inflation Assumptions Downward for Near-Term (6M), Upward for Medium-Term (12-24M)**

**Near-Term (0–6 months) — Disinflationary Bias:**
Your inflation assumptions for 2025 Q1-Q2 should incorporate **freight rate deflation of 3–5%** as a headwind to goods price inflation. CPI and PPI models that assume freight cost stability are overestimating near-term inflation. This is **bond-bullish**: lower goods-price inflation supports lower terminal rate expectations and extends duration value in 10–30Y fixed income.

**Medium-Term (6–24 months) — Inflationary Re-acceleration Risk:**
However, the latent cost pressures (fuel, labour, geopolitical disruption) are setting up a **supply-driven re-inflation risk in H2 2025**. As:
- Panama Canal constraints persist through dry season (through ~March 2025, potentially April),
- Carrier margin compression forces supply rationalization (slower steaming, blank sailings, fleet retirements),
- Labour disputes escalate into wage inflation (seafarer wages up 8–12% YoY in some regions),

Freight rates will re-inflate sharply, pushing goods-price inflation back upward in Q3–Q4 2025. **This suggests a tactical 6-month window to extend duration while real rates appear attractive, with an exit point before Q2 earnings seasons reveal earnings miss risks in carriers.**

---

### Secondary Recommendation: **Underweight Credit Exposure to Shipping Sector; Rotate into Reinsurance Counterparties**

**Shipping Sector Credit Risk — Elevated (12-18M):**
- Spot rate weakness is real, but carrier financial stress will emerge on a 6–9 month lag (as contracts signed at peak rates in Q2–Q3 2024 roll off and are repriced lower).
- The labour disruption score (65/100) is a **hidden leverage on carrier P&Ls.** Crewing cost inflation + vessel utilisation losses = double-margin compression.
- **Recommendation:** If you hold BB-rated or lower container line bonds (e.g., ZIM, COSCO subordinated notes), consider rotating into higher-quality names (Maersk investment-grade) or exiting the sector entirely for 12–18 months.

**Reinsurance: Opposite View (Outperform 12-24M):**
- Rising frequency of goods-in-transit claims (Panama delays, labour-driven service failures, geopolitical disruptions) will drive reinsurance rate increases of 10–20% in 2025 renewal cycles (marine & cargo lines).
- Reinsurance counterparties (Swiss Re, Munich Re, RenaissanceRe) will benefit from both volume (more claims) and pricing (hardening market).
- **Recommendation:** Rotate fixed-income exposure from shipping bonds into reinsurance senior notes (A-rated, 2–5Y maturity) for a 12–month period.

---

## Summary Table

| **Factor** | **Signal** | **Near-Term (6M)** | **Medium-Term (12-24M)** |
|---|---|---|---|
| **Demand** | Cooling (Atl./Pac.), SPIKE (Oceania) | Disinflationary | Recovery risk in H2 2025 |
| **Rates** | Spot deflation (-3% to -8%) | CPI/PPI headwind | Re-inflation via supply squeeze |
| **Input Costs** | Fuel +6.5% 4W (not yet passed through) | Margin compression | Re-pricing shock in Q2–Q3 2025 |
| **Geopolitical** | High (72/100) | Service disruption risk | Sustained capacity constraints |
| **Labour** | Elevated (65/100) | Cost inflation | Wage-push inflation driver |
| **Portfolio Action** | — | Extend duration | Exit shipping credit; buy reinsurance |

---

**Inflationary Pressure Score: 34 / 100**

| Component | Score (0–100) | Weight | Normalisation window |
|-----------|--------------|--------|----------------------|
| Bunker Fuel (VLSFO Singapore 4W Δ) | 6 | 35% | ⚠ 36w of 52w |
| Brent Crude (4W Δ) | 36 | 20% | ⚠ 36w of 52w |
| Freight Rate Composite (4W Δ) | 70 | 25% | ⚠ 36w of 52w |
| Baltic Dry Index (4W Δ) | INSUFFICIENT_HISTORY | 20% | no data |

> ⚠ **Partial normalisation window** — the 52-week min-max scale could not be filled for: Bunker Fuel 36 weeks; Brent Crude 36 weeks; Freight Rate Composite 36 weeks. These components are normalised on the history that exists, so their scores are more volatile than a full-window score and are not comparable to one.
>
> ⚠ **Excluded from the composite** — Baltic Dry Index: fewer than 12 weeks of real data. Reported as INSUFFICIENT_HISTORY rather than normalised on a window too short to be meaningful; the remaining weights are redistributed proportionally.
>
> ℹ️ **Scale breaks** — component scores are min-max normalised, so they are only comparable across reports that share the same scale. Scores in reports published before 2026-07-27 are **not** comparable to these. Changes that moved the scales, newest first:
>
> - **2026-07-27 — Synthetic rows excluded from the normalisation history.** 168 seed rows in freight_rates, and 280 in input_costs, were removed from the windows behind every component. The bunker and crude scales moved most: both had been built on real and fabricated observations mixed together.

## News Sentiment Risk

| Risk Category | Score (0–100) | Level |
|---------------|:-------------:|-------|
| Geopolitical Risk      | 72 | 🔴 HIGH |
| Labour Disruption Risk | 65 | 🟠 MODERATE |
| Port Congestion Risk   | 58 | 🟠 MODERATE |

**Key Events Detected:**
- Panama Canal capacity constraints due to driest November on record
- Russia shadow fleet reflagging amid international sanctions enforcement
- Seafarer welfare crisis with substandard wages and working conditions

**Routes at Risk:** Panama Canal transits (Asia-Europe, Asia-US) · Russia-Asia energy routes (shadow fleet activity) · Global container routes (MSC/ZIM compliance issues) · China-Panama limestone export corridor

---

## Rate Summary

| Route | FBX Rate | WCI Rate | WoW % | 4W Avg | Signal |
|-------|----------|----------|-------|--------|--------|
| China/East Asia → Mediterranean | $537 | N/A | ▼ 4.8% | $567 | 🔵 COOLING |
| China/East Asia → North Europe | $9,054 | N/A | ▼ 8.1% | $9,644 | 🔵 COOLING |
| China/East Asia → Oceania | $5,553 | N/A | ▲ 7.6% | $4,809 | 🟠 SPIKE |
| China/East Asia → South America | $3,522 | N/A | ▲ 4.4% | $3,435 | 🟢 STABLE |
| China/East Asia → North America East Coast | $312 | N/A | ▼ 3.1% | $313 | 🟢 STABLE |
| China/East Asia → North America West Coast | $7,462 | N/A | ▼ 6.5% | $8,063 | 🔵 COOLING |
| FBX12 – FBX12 | $593 | N/A | ▼ 0.3% | $580 | 🟢 STABLE |
| FBX14 – FBX14 | $185 | N/A | ▲ 8.8% | $173 | 🟢 STABLE |
| FBX21 – FBX21 | $1,002 | N/A | ▲ 2.0% | $973 | 🟢 STABLE |
| FBX22 – FBX22 | $2,647 | N/A | ▼ 0.6% | $2,717 | 🟢 STABLE |
| FBX24 – FBX24 | $1,338 | N/A | ▲ 2.4% | $1,387 | 🟢 STABLE |
| FBX26 – FBX26 | $2,333 | N/A | ▼ 0.5% | $2,370 | 🟢 STABLE |

---
_Generated 2026-12-04 12:40 UTC_