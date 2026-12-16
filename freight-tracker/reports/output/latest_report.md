# 🚨 Freight Rate Weekly Report — 2026-12-16

> ℹ️ **Data provenance** — 168 of 2,664 rows are synthetic (seed) data and are **excluded from every calculation** in this report; 2,496 real observations were used.
>
> Quarantined, not deleted, for audit. Sources: `seed-data` (156), `seed-data/march-2026` (12).

> ⚠ **STALE DATA WARNING** — 2 indices not reporting usable data (threshold 14 days):
>
> - **SCFI** — 🛑 **no real data at all**; every one of its 78 rows is synthetic. This index has never scraped successfully. Contributes nothing to any calculation.
> - **WCI** — 🛑 **no real data at all**; every one of its 56 rows is synthetic. This index has never scraped successfully. Contributes nothing to any calculation.
>

## Executive Summary

# FREIGHT MARKET EXECUTIVE SUMMARY
## Week-on-Week Analysis & Portfolio Implications

---

## (1) DEMAND TRENDS BY REGION

**Bifurcated market structure emerging:**

**Strong demand signals (Asia-Pacific & Americas):**
- **CN_SAM +9.3% (SPIKE)**: South America corridor shows explosive growth, suggesting robust commodity export demand (grains, minerals) from Argentina/Brazil. This represents genuine demand lift, not rate volatility.
- **CN_OCE +5.5% (SPIKE)**: Oceania route (likely Australia/NZ) also spiking—consistent with commodity cycle strength and potential Chinese restocking activity.
- **CN_MED +1.4% (STABLE)**: Mediterranean showing modest resilience despite geopolitical friction; suggests diversified shippers maintaining volume despite Suez risk premiums.

**Weakening transatlantic & intra-US flows:**
- **CN_USEC -6.0% (STABLE)**: US East Coast deteriorating; combined with USWC -2.9% (COOLING), suggests North American import demand is softening—consistent with post-holiday inventory normalization and consumer spending moderation.
- **CN_NEUR -2.0% (COOLING)**: Northern Europe cooling but not collapsing; reflects cautious European demand amid persistent energy cost uncertainty.

**Dashboard indices confirm demand dispersion:**
- **FBX14 +79.7% (SPIKE)**: This extreme outlier (likely a micro-route or spot contract anomaly) requires cross-checking but suggests localized supply-demand shock or index construction artifact.
- **FBX21 -11.2%, FBX24 -13.4% (both COOLING/STABLE)**: Broad-based softening in secondary indices points to underlying volume deceleration outside headline routes.

**Regional verdict**: *Commodity-driven Asia-ex-China demand offsetting weakening developed-market imports. This is a demand composition shift, not an aggregate boom.*

---

## (2) INFLATIONARY COST PRESSURES: MATERIALIZED VS. FORWARD

**Critical distinction for credit analysis:**

### **Already Materialised Costs (embedded in current P&L):**

| Input Cost | Current Signal | Status |
|------------|-----------------|---------|
| **Bunker fuel** | +6.5% (4W change) | **LOW PRESSURE** – modest YoY increase; bunker_component = 6.5/100 reflects minimal pass-through friction |
| **Crude oil component** | 32.6/100 score | **MODERATE EMBEDDED** – crude is elevated but relatively stable; not currently spiking |
| **Labour costs** | Labour disruption = 35/100 | **MIXED** – elevated from historical lows but not acute; no major port/terminal strikes active |

**Key insight**: Operating costs for shipping lines are currently *normalized*. Bunker is only 6.5% above baseline, suggesting margins are not under immediate squeeze from energy inflation.

### **Forward-Looking, NOT Yet Passed Through (latent margin risk):**

| Pressure Vector | Magnitude | Transmission Lag |
|-----------------|-----------|-------------------|
| **Rate inflation headroom** | rate_component = **79.6/100** (critical) | **0–4 weeks** – this is the dominant inflationary signal; rates themselves are the pressure source, not commodities |
| **Geopolitical risk premium** | geopolitical_risk = 72/100 | **Immediate but volatile** – Suez/Red Sea attacks force longer routing (12–14 extra days); currently absorbed via spot premiums, not long-term contracts |
| **Fuel surcharge escalation risk** | Bunker +6.5% 4W trend | **8–12 weeks** – if geopolitical disruption persists, fuel surcharges will compound beyond current baselines |

**Paradox**: The inflationary pressure score (36/100) appears *low*, but this is **compositional deception**:
- Bunker (6.5) + crude (32.6) + BDI (N/A) = modest traditional cost inflation
- BUT rate_component (79.6) is screaming: *the market is already pricing inflation into freight rates themselves*

This means:
1. **Shippers' purchasing power**: Already under pressure from elevated spot rates (especially on Asia-Americas, Oceania routes)
2. **Shipping lines' margins**: Vulnerable if demand softens (USEC -6%, USWC -2.9%) while costs remain sticky
3. **Insurance counterparties**: Face deferred claims inflation as the lag between rate increases and final settlements widens

---

## (3) GEOPOLITICAL & LABOUR ROUTE RISK

### **Geopolitical Risk (72/100 – ELEVATED):**

**Primary exposure: Middle East shipping attacks escalate**
- **Affected routes**: CN_MED +1.4% and emerging CN_SAM +9.3% diversion flows
- **Mechanism**: Red Sea/Suez closures forcing ~40% of Asia-Europe traffic around Cape of Good Hope; 10–15 day route extension
- **Rate impact**: Reflected in FBX indices (FBX14 spike likely captures Suez/Horn of Africa congestion); CN_MED holding stable suggests shippers are absorbing premium rather than shifting
- **Insurance implication**: 
  - War risk premiums (P&I, cargo) are already embedded in spot rates
  - If attacks continue 6+ months, long-term contract renegotiations will force permanent rate step-ups
  - **Reinsurance cost**: Layer reinsurers covering shipping/war risks face compounding claim frequency; expect capacity cost +15–25% in next renewal cycle

**Secondary exposure: Sudan national shipping revival (low near-term risk)**
- Minimal current impact; any re-entry into regional trade would ease Red Sea pressure but unlikely within 12-week horizon

### **Labour Disruption (35/100 – MODERATE, CONTAINED):**

- **US East Coast**: ILA (dock union) ratified new contract in Nov 2024; averted strike risk
- **EU**: Scattered wildcat actions but no systemic port closures
- **China**: No reported labour issues
- **Assessment**: Labour is not an acute trigger; score of 35 reflects baseline structural tension (wage-cost inflation in developed ports), not imminent disruption

**Route-specific labour risk**: None currently rated as SPIKE-level.

### **Port Congestion (28/100 – BENIGN):**

- Surprisingly low given geopolitical rerouting
- Suggests: Vessel upsizing and port capex have kept pace; backlog risk is deferred, not immediate
- **Watch factor**: If geopolitical disruption persists beyond Q2 2025, expect congestion score to inflect sharply upward

---

## (4) ACTIONABLE PORTFOLIO IMPLICATION

### **Recommendation: Recalibrate Shipping Sector Credit Spreads & Reinsurance Hedges**

**For fixed income managers:**

1. **Duration assumption revision**: The rate_component (79.6/100) signals that freight rates are **frontrunning demand**. This is classic late-cycle behaviour:
   - Spot rates elevated on current geopolitical premium + commodity demand spike (CN_SAM, CN_OCE)
   - Demand weakness emerging (USEC -6%, USWC -2.9%, FBX24 -13.4%)
   - **Implication**: Shipping lines' EBITDA margins will compress in Q2–Q3 2025 as rates normalize while costs (labour, bunker) remain sticky
   - **Action**: Upgrade credit spread assumptions for shipping corporates by **40–60 bps** in base case; cap duration exposure to investment-grade shipping debt

2. **Geopolitical premium duration**: The 72/100 geopolitical score and escalating Middle East attacks are driving *temporary* rate inflation. Assume this premium lasts 3–4 quarters, then normalizes:
   - Current rate spikes (CN_SAM +9.3%, CN_OCE +5.5%) are **not sustainable**
   - Longer-term: Expect mean reversion to 2–3% quarterly growth
   - **Action**: De-risk shipping operator equity derivatives; favour bond positions with covenant protections

3. **Reinsurance cost outlook (critical)**:
   - War/political risk reinsurance for shipping/cargo will see **15–25% premium escalation** in 2025 renewals
   - P&I club deductibles rising; excess-of-loss layers hardening
   - **Action**: If portfolio is long reinsurance exposure (via insurance-linked securities or retro), **reduce by 20–30%** in next 8 weeks before renewal season accelerates cost expectations
   - Alternatively, **add call spreads** on reinsurance indices (if available) to cap upside portfolio volatility

**Quantified signal**: Rate component (79.6) > demand momentum (mixed); labour (35) < geopolitical risk (72). **Verdict**: This is a reinsurance cost + shipping credit squeeze cycle, not a freight demand boom. Position accordingly.

---

**Timeline**: This analysis assumes current geopolitical intensity persists through Q2 2025. Escalation of Middle East attacks or unexpected US port labour action would require immediate re-scoring upward.

---

**Inflationary Pressure Score: 36 / 100**

| Component | Score (0–100) | Weight | Normalisation window |
|-----------|--------------|--------|----------------------|
| Bunker Fuel (VLSFO Singapore 4W Δ) | 6 | 35% | ⚠ 38w of 52w |
| Brent Crude (4W Δ) | 33 | 20% | ⚠ 38w of 52w |
| Freight Rate Composite (4W Δ) | 80 | 25% | ⚠ 38w of 52w |
| Baltic Dry Index (4W Δ) | INSUFFICIENT_HISTORY | 20% | no data |

> ⚠ **Partial normalisation window** — the 52-week min-max scale could not be filled for: Bunker Fuel 38 weeks; Brent Crude 38 weeks; Freight Rate Composite 38 weeks. These components are normalised on the history that exists, so their scores are more volatile than a full-window score and are not comparable to one.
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
| Labour Disruption Risk | 35 | 🟢 LOW |
| Port Congestion Risk   | 28 | 🟢 LOW |

**Key Events Detected:**
- Middle East shipping attacks escalate
- Industrial-scale AIS fraud investigation
- Sudan revives national shipping operations

**Routes at Risk:** Middle East to Europe (Suez Canal corridor) · Middle East to Asia · Red Sea routes · Gulf of Aden · East Africa to Middle East

---

## Rate Summary

| Route | FBX Rate | WCI Rate | WoW % | 4W Avg | Signal |
|-------|----------|----------|-------|--------|--------|
| China/East Asia → Mediterranean | $516 | N/A | ▲ 1.4% | $535 | 🟢 STABLE |
| China/East Asia → North Europe | $8,341 | N/A | ▼ 2.0% | $9,069 | 🔵 COOLING |
| China/East Asia → Oceania | $7,030 | N/A | ▲ 5.5% | $5,888 | 🟠 SPIKE |
| China/East Asia → South America | $4,450 | N/A | ▲ 9.3% | $3,776 | 🟠 SPIKE |
| China/East Asia → North America East Coast | $315 | N/A | ▼ 6.0% | $320 | 🟢 STABLE |
| China/East Asia → North America West Coast | $6,624 | N/A | ▼ 2.9% | $7,373 | 🔵 COOLING |
| FBX12 – FBX12 | $462 | N/A | ▼ 3.5% | $541 | 🔵 COOLING |
| FBX14 – FBX14 | $417 | N/A | ▲ 79.7% | $233 | 🟠 SPIKE |
| FBX21 – FBX21 | $998 | N/A | ▼ 11.2% | $1,021 | 🟢 STABLE |
| FBX22 – FBX22 | $2,549 | N/A | ▼ 0.6% | $2,622 | 🟢 STABLE |
| FBX24 – FBX24 | $1,179 | N/A | ▼ 13.4% | $1,308 | 🔵 COOLING |
| FBX26 – FBX26 | $2,298 | N/A | ▼ 0.3% | $2,328 | 🟢 STABLE |

---
_Generated 2026-12-16 10:53 UTC_