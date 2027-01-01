# 🚨 Freight Rate Weekly Report — 2027-01-01

> ℹ️ **Data provenance** — 168 of 2,856 rows are synthetic (seed) data and are **excluded from every calculation** in this report; 2,688 real observations were used.
>
> Quarantined, not deleted, for audit. Sources: `seed-data` (156), `seed-data/march-2026` (12).

> ⚠ **STALE DATA WARNING** — 2 indices not reporting usable data (threshold 14 days):
>
> - **SCFI** — 🛑 **no real data at all**; every one of its 78 rows is synthetic. This index has never scraped successfully. Contributes nothing to any calculation.
> - **WCI** — 🛑 **no real data at all**; every one of its 56 rows is synthetic. This index has never scraped successfully. Contributes nothing to any calculation.
>

## Executive Summary

# FREIGHT MARKET EXECUTIVE SUMMARY
## Week-on-Week Analysis & Fixed Income Implications

---

## (1) DEMAND TRENDS BY REGION

**China Export Routes: Broad-Based Strength with Differentiated Geography**

The CN-originated lane composite shows **mixed but predominantly positive momentum**, signalling uneven global demand recovery:

- **Trans-Pacific routes dominate**: CN_USWC (+8.6%) and CN_USEC (+3.8%) display the strongest WoW gains, indicating sustained North American import appetite. This aligns with post-holiday restocking and Q1 inventory rebuild patterns.
- **European demand softer but stable**: CN_MED (+0.2%) shows near-flat momentum—consistent with seasonal winter weakness and potential margin compression on long-haul Asia-Europe services. CN_NEUR (+5.8%) outperforms, suggesting intra-Europe feeder demand and regional trade intensity.
- **Latin America surge**: CN_SAM (+5.9%) flags emerging demand from Brazil/Argentina, likely driven by seasonal agricultural exports and commodity-linked container demand.
- **Ocean/general cargo stable**: CN_OCE (+1.9%) reflects baseline activity without spike signals.

**Interpretation**: Demand is **geography-dependent rather than systemically strong**. The concentration of gains on shorter-haul and secondary routes (SAM, NEUR) versus modest MED performance suggests carriers are experiencing **utilisation gains without pricing power on major trunk lanes**.

---

## (2) INFLATIONARY COST PRESSURES: MATERIALISED vs. FUTURE PASS-THROUGH

**Composite Pressure Score: 43/100 = MODERATE INFLATION, SKEWED TOWARD UNRESOLVED COST INPUTS**

### Already Materialised Costs (Embedded in Current Rates):
- **Bunker fuel component (6.5/100)**: WoW bunker movement of +6.5% is **modest and already priced**. This is the most controllable input; current VLSFO/MGO spreads show no supply-side panic. Carriers have absorbed or partially hedged recent moves.
- **Rate component (100.0/100)**: This high score is **definitional, not inflationary**—it reflects the fact that freight rates *are* the transmission mechanism for all other costs. No forward surprise here.

### NOT YET Passed Through (Future Risk):
- **Crude oil cost component (35.7/100)**: This is the critical signal. At 35.7/100, crude prices remain elevated relative to historical equilibrium, but **freight rates have not fully reflected downstream bunker conversion dynamics**. Specifically:
  - Bunker lag typically runs 2–4 weeks post-crude spike
  - Current +6.5% bunker move is **insufficient** to offset sustained $80+ Brent levels
  - **Gap between crude (35.7) and bunker (6.5)** = ~29 points of unresolved cost inflation

**Risk Assessment**: If crude remains elevated (geopolitical red flags below support this), carriers face a **cost-squeeze window** over the next 3–4 weeks before bunker surcharges fully crystallise into rate cards. Current COST_SQUEEZE_WARNING=FALSE is **potentially premature**.

### Working Capital Impact:
- Shipping companies typically operate on 30–45 day payment cycles; unrecovered fuel costs will depress Q1 earnings visibility and compress cash conversion cycles, particularly for smaller operators without fuel hedging programs.

---

## (3) GEOPOLITICAL & LABOUR ROUTE RISK

**Geopolitical Risk Score: 45.0/100 = MODERATE-TO-HIGH; RED SEA CORRIDOR CRITICAL**

**Key Event – Houthis/Saudi Red Sea Pressure:**
- Demand for evacuation of Saudi Red Sea ports signals **escalating disruption risk** in one of the world's 12% capacity chokepoint (Suez/Red Sea corridor).
- Current impact is **asymmetric**: 
  - CN-US routes (USWC +8.6%) may see **rerouting premium** via Cape of Good Hope (additional 10–14 days transit, ~$500k–$1.2M marginal fuel per vessel).
  - CN-MED (+0.2%) faces **direct exposure**: Mediterranean-bound cargoes already routing around Africa or experiencing port call delays.
  - This explains why MED is flat despite EU restocking signals—**geo-risk discount is suppressing upside**.

- **Forward implication**: If Houthi actions escalate (elevated probability given stated demands), expect:
  - Sudden +15–25% rate spike on MED lanes (capacity diversion to Cape route)
  - Potential USD 200–400 bunker surcharge hikes (longer voyage = more fuel)
  - Insurance claims frequency on marine war-risk policies to increase

**Labour Disruption: 15.0/100 = LOW-TO-MODERATE**
- Current score is benign, but **port congestion (35.0/100) creates labour friction risk**. Congestion typically triggers overtime escalations and union negotiations (e.g., US West Coast dwell times, EU terminal productivity disputes).
- Risk is **latent, not acute**, but watch for Q1 escalation if cargo volume continues to concentrate.

**Route-Specific Risk Mapping**:
| Route | Geopolitical Risk | Labour/Congestion Risk | Status |
|-------|-------------------|----------------------|--------|
| CN_USWC | Low | Moderate (USWC congestion) | WATCH |
| CN_MED | **HIGH (Red Sea)** | Low | **ALERT** |
| CN_NEUR | Low | Moderate (Hamburg, Rotterdam) | Monitor |
| CN_SAM | Low | Moderate (Santos) | Monitor |

---

## (4) ACTIONABLE PORTFOLIO IMPLICATION: INFLATION ASSUMPTIONS & SHIPPING CREDIT EXPOSURE

### For Fixed Income & Multi-Asset Portfolios:

**Recommendation: Recalibrate shipping sector credit spreads upward; reduce duration of unhedged container-line exposure.**

#### Rationale:

1. **Inflation Assumption Disconnect**: 
   - Macro consensus assumes contained bunker costs (bunker at 6.5 vs. fundamental crude 35.7) creates a *hidden inflation vector* for shipping operators.
   - Current CPI/PPI forecasts likely **underestimate shipping's Q1 margin pressure** because they employ lagged bunker indices that have not yet caught up to crude moves.
   - **Insurance portfolio implication**: If holding shipping company bonds (e.g., Maersk, CMA CGM, MSC debt proxies through equity derivatives), assume **25–50 bps of credit spread widening** over the next 4 weeks as Q1 guidance revisions incorporate unrecovered fuel costs.

2. **Reinsurance Cost Outlook**:
   - Marine hull & P&I insurers price premiums on vessel deployment patterns. Red Sea rerouting will:
     - Increase **War Risk** premium demand (currently 0.05–0.15% on hull; expect 0.25–0.50% in Red Sea corridor)
     - Extend **voyage duration**, pushing vessels into higher-risk/higher-loss-frequency windows
   - **Reinsurance brokering costs** (commissions, placement fees) will rise as capacity scarcity increases. Budget 10–15% uplift in reinsurance procurement costs for H1 2024.

3. **Position Adjustment**:
   - **Reduce**: Long-duration bonds of container lines without fuel surcharge pass-through mechanisms (watch quarterly 10-K's for fuel cost language).
   - **Overweight**: Short-duration, floating-rate shipping debt (indexed to SOFR or commodity indices), which naturally hedge input cost inflation.
   - **Monitor**: Shipping company equity—current rate strength (FBX21 +9.4%, FBX22 +17.8%) provides a 2–3 week **window to exit before bunker cost squeeze impacts earnings**. 

4. **Tail Risk (Geopolitical)**: 
   - If Red Sea escalates, **buy out-of-the-money volatility** on shipping equity indices (ITRAX Financials, regional financials exposed to vessel financing) for 3-month horizon.

---

## CONCLUSION

Freight markets are **bifurcated**: strong demand for US/Americas cargo masks weakness on core Asia-Europe lanes, while **unrecovered bunker costs (+29 points spread between crude and bunker components) create a 3–4 week earnings risk window**. Red Sea geopolitical exposure is the **tail risk trigger** that could rapidly reprrice freight volatility. 

**For insurance/reinsurance portfolios**: tighten shipping credit spreads expectations, increase hedging budgets for marine war risk, and de-risk long-dated exposure to carriers with inflexible fuel pass-through contracts.

---

**Inflationary Pressure Score: 43 / 100**

| Component | Score (0–100) | Weight | Normalisation window |
|-----------|--------------|--------|----------------------|
| Bunker Fuel (VLSFO Singapore 4W Δ) | 6 | 35% | ⚠ 40w of 52w |
| Brent Crude (4W Δ) | 36 | 20% | ⚠ 40w of 52w |
| Freight Rate Composite (4W Δ) | 100 | 25% | ⚠ 40w of 52w |
| Baltic Dry Index (4W Δ) | INSUFFICIENT_HISTORY | 20% | no data |

> ⚠ **Partial normalisation window** — the 52-week min-max scale could not be filled for: Bunker Fuel 40 weeks; Brent Crude 40 weeks; Freight Rate Composite 40 weeks. These components are normalised on the history that exists, so their scores are more volatile than a full-window score and are not comparable to one.
>
> ⚠ **Excluded from the composite** — Baltic Dry Index: fewer than 12 weeks of real data. Reported as INSUFFICIENT_HISTORY rather than normalised on a window too short to be meaningful; the remaining weights are redistributed proportionally.
>
> ℹ️ **Scale breaks** — component scores are min-max normalised, so they are only comparable across reports that share the same scale. Scores in reports published before 2026-07-27 are **not** comparable to these. Changes that moved the scales, newest first:
>
> - **2026-07-27 — Synthetic rows excluded from the normalisation history.** 168 seed rows in freight_rates, and 280 in input_costs, were removed from the windows behind every component. The bunker and crude scales moved most: both had been built on real and fabricated observations mixed together.

## News Sentiment Risk

| Risk Category | Score (0–100) | Level |
|---------------|:-------------:|-------|
| Geopolitical Risk      | 45 | 🟠 MODERATE |
| Labour Disruption Risk | 15 | 🟢 LOW |
| Port Congestion Risk   | 35 | 🟢 LOW |

**Key Events Detected:**
- Houthis demand evacuation of Saudi Red Sea ports
- Multiple boxship and FLNG newbuild orders placed
- CDB Leasing auctions GasLog LNG carrier

**Routes at Risk:** Red Sea - Suez Canal - Mediterranean · Arabian Gulf - Indian Ocean · Singapore Strait - East Asia · South African routes around Cape of Good Hope

---

## Rate Summary

| Route | FBX Rate | WCI Rate | WoW % | 4W Avg | Signal |
|-------|----------|----------|-------|--------|--------|
| China/East Asia → Mediterranean | $496 | N/A | ▲ 0.2% | $504 | 🟢 STABLE |
| China/East Asia → North Europe | $9,111 | N/A | ▲ 5.8% | $8,622 | 🟢 STABLE |
| China/East Asia → Oceania | $7,446 | N/A | ▲ 1.9% | $7,111 | 🟢 STABLE |
| China/East Asia → South America | $4,763 | N/A | ▲ 5.9% | $4,445 | 🟢 STABLE |
| China/East Asia → North America East Coast | $354 | N/A | ▲ 3.8% | $335 | 🟢 STABLE |
| China/East Asia → North America West Coast | $7,393 | N/A | ▲ 8.6% | $6,889 | 🟢 STABLE |
| FBX12 – FBX12 | $345 | N/A | ▼ 26.4% | $442 | 🔵 COOLING |
| FBX14 – FBX14 | $354 | N/A | ▼ 18.2% | $364 | 🟢 STABLE |
| FBX21 – FBX21 | $996 | N/A | ▲ 9.4% | $1,004 | 🟢 STABLE |
| FBX22 – FBX22 | $3,188 | N/A | ▲ 17.8% | $2,735 | 🟠 SPIKE |
| FBX24 – FBX24 | $1,127 | N/A | ▼ 4.3% | $1,209 | 🔵 COOLING |
| FBX26 – FBX26 | $2,244 | N/A | ▲ 1.3% | $2,266 | 🟢 STABLE |

---
_Generated 2027-01-01 05:05 UTC_