# BESS California ROI Calculator
### Interactive Investment Analysis Tool for C&I Battery Energy Storage Systems

**Live Demo:** [simen-zhu.github.io/bess-california-roi](https://simen-zhu.github.io/bess-california-roi/)

---

## What This Is

A browser-based financial modeling tool that calculates the return on investment for battery energy storage systems (BESS) at California commercial & industrial (C&I) facilities — an illustrative case based on a real commercial bill, with figures adjusted for confidentiality.

Users adjust system parameters with interactive sliders and toggles to instantly see IRR, NPV, payback period, and monthly savings across multiple revenue streams.

---

## Background

This tool is modeled on a California industrial facility with an electricity bill of roughly $50K–60K per month, operating under the **B19S Bus Med-High Use** rate schedule with **Ava Community Energy** as the CCA provider.

Rate inputs follow the PG&E B19S and Ava rates that applied in late 2025. Facility-specific figures, such as peak demand and bill size, have been rounded and adjusted so the underlying customer cannot be identified:

| Rate Component | Value |
|---|---|
| Non-coincident demand charge | $39.22 / kW·month |
| Coincident peak demand charge (PG&E + Ava) | $6.40 / kW·month |
| Blended peak energy rate | ¢34.36 / kWh |
| Blended off-peak energy rate | ¢22.81 / kWh |
| Peak/off-peak arbitrage spread | ¢11.55 / kWh |
| Facility peak demand | ~300 kW |

---

## Revenue Streams Modeled

**1. Non-Coincident Demand Charge Reduction**
The largest value driver for C&I behind-the-meter storage in California. Battery dispatches during peak demand intervals to reduce the monthly maximum demand reading ($39.22/kW).

**2. Coincident Peak Demand Reduction**
Combined PG&E + Ava Community Energy peak demand charge ($3.20 + $3.20 = $6.40/kW), billed against the highest demand during PG&E peak hours (4–9 PM daily).

**3. Peak-Valley Energy Arbitrage**
Charges during off-peak hours (¢22.81/kWh) and discharges during peak hours (¢34.36/kWh), capturing the ¢11.55/kWh spread — adjusted for round-trip efficiency.

**4. Demand Response — Capacity Bidding Program (CBP)**
Optional PG&E demand response revenue modeled at ~$60,000/MW-year for enrolled systems.

---

## Incentive Programs

| Program | Benefit |
|---|---|
| SGIP (CA Self-Generation Incentive Program) | $200/kWh, capped at 90% of gross cost |
| Federal ITC (IRA 2022) | 30% of net cost after SGIP — with correct basis reduction applied |
| PG&E Option S Rate | Daily peak demand billing — storage-friendly alternative to standard B19S |

> **Note on ITC basis reduction:** When SGIP and ITC are stacked, the ITC is calculated on the net cost after SGIP — not gross cost. This model correctly accounts for this interaction, which is a common source of error in simplified analyses.

---

## Base Case Results (400 kWh / 150 kW LFP System)

| Metric | Value |
|---|---|
| Gross installed cost | ~$112,000 |
| Net cost after SGIP + ITC | ~$33,600 |
| Estimated monthly savings | ~$4,900 |
| Simple payback | ~2.3 years |
| 10-year NPV (5% discount rate) | ~$390,000 |
| IRR | ~140% |

---

## Features

- **Interactive sliders** — adjust battery capacity (kWh), power rating (kW), installed cost ($/kWh), efficiency, demand reduction, and daily arbitrage volume
- **Toggle switches** — enable/disable SGIP, ITC, Option S rate, and Demand Response independently
- **Three scenario presets** — Conservative (200 kWh, ITC only), Base (400 kWh, SGIP + ITC + DR), Aggressive (600 kWh, all incentives + Option S)
- **Revenue breakdown** — pie chart and progress bars showing contribution from each revenue stream
- **10-year cash flow table** — annual projections with electricity escalation (configurable, default 3.5%/yr)
- **Implementation guide** — step-by-step roadmap from Green Button data download to CBP enrollment

---

## Tech Stack

- Vanilla JavaScript (no frameworks)
- Chart.js for visualizations
- HTML / CSS — single-file, no build step required
- Deployed via Netlify

---

## How to Run Locally

```bash
# No dependencies required — open directly in browser
open index.html
```

Or visit the live deployment: [simen-zhu.github.io/bess-california-roi](https://simen-zhu.github.io/bess-california-roi/)

---

## Data Sources

| Input | Source |
|---|---|
| Demand charge rates | PG&E B19S rate schedule, late 2025 |
| Ava Community Energy rates | B19S Bright Choice rate schedule, late 2025 |
| SGIP rebate ($200/kWh) | SGIP Program Administrator, 2025 commercial allocation |
| Federal ITC (30%) | IRA 2022, applicable through 2032 |
| CBP demand response ($60K/MW-yr) | PG&E Capacity Bidding Program published rates |
| LFP degradation (~0.5%/yr) | Industry standard for LFP chemistry, 6,000-cycle rated systems |

---

## Disclaimer

> Built for educational and analytical purposes.
> All client-identifying information has been removed, and facility figures have been rounded and adjusted.
> Financial projections are estimates based on modeled assumptions and should not be used as the sole basis for investment decisions.
> Actual results depend on real facility load profiles, Green Button interval data, site conditions, and contractor quotes.

---

*Part of a broader C&I BESS analysis project — see also:*
- [bess_market_analysis](https://github.com/simen-zhu/bess_market_analysis) — Market screener: 192 U.S. building × market combinations

**Author:** Simen Zhu
**LinkedIn:** [linkedin.com/in/simen-zhu](https://linkedin.com/in/simen-zhu)
