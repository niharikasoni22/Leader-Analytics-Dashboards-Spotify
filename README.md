# Leader-Analytics-Dashboards-Spotify

## Overview

Spotify is a BI analytics project built for three leadership groups — Growth & Strategy, Value (Revenue) and Operations — to track how Spotify's freemium model balances Premium subscriptions, ad-supported users and a growing cost base.

## Objective

Define stakeholder-specific KPIs, clean and validate quarterly financial and user data (Q1 2017 – Q1 2023), and deliver three interactive Tableau dashboards with actionable insights.

---

## Project Stages

### 1. Business Understanding
- Defined goals and KPIs for each stakeholder: **Growth & Strategy**, **Value** and **Operations**
- Designed every dashboard around YoY and QoQ comparisons

### 2. Dashboard Mock-Up
- Designed initial layouts in **Draw.io** (V1) and revised them after review (V2)
- Planned the KPIs, chart types and filters for each dashboard

### 3. Data Refinement & Validation
- Removed the 31-12-2016 row, as most of its values were unavailable
- Recalculated **Total Revenue** = Premium Revenue + Ad Revenue
- Recalculated **MAUs** = Premium MAUs + Ad MAUs
- Recalculated **Premium ARPU** = ((Premium Revenue / 90) × 30) / Premium MAUs — revenue is quarterly, MAU is a 30-day measure
- Recalculated **Total Cost** = Sales & Marketing + R&D + General & Administrative + Cost of Revenue (Premium + Ad)

### 4. Tableau Dashboards
- Built calculated KPI fields driven by **Select Period** (YoY / QoQ), **Select Year** and **Select Quarter** parameters
- Assembled three dashboards:
  - **Growth & Strategy Dashboard** — Gross Margin %, MAUs, Premium Penetration %, Conversion Efficiency; User Momentum Forecast (Premium vs. Ad-supported MAUs), MAU Composition, Unit Economics (Paid vs. Ad-supported profit)
  - **Value Dashboard** — Premium Revenue, Ad Revenue, Premium ARPU; ARPU Trend, Revenue Mix, Profitability per user vs. Premium user, Annual Yield Analysis
  - **Operations Dashboard** — Total Cost, Cost/MAU, Revenue/Cost, OPEX Ratio; CAC Payback Trend, Profitability vs. Cost Trend, Direct User Experience Cost, Cost Mix

### 5. Analysis & Insights
- Extracted top 3 insights per stakeholder from the dashboards
---

## Deliverables

| Artifact |
|---|
| Dashboard Mock-Ups (V1, V2) |
| Design Plans (V1, V2) |
| Excel (cleaned data) |
| Tableau Dashboards (Growth & Strategy, Value, Operations) |
| Closing Report |

---

## Key Insights

> Use **Select Period**, **Select Year** and **Select Quarter** to switch views. Figures below are the **YoY view for 2020 vs. 2019**; financials and MAUs are in millions.

### Growth & Strategy Leadership
1. **Margin Holding While Premium Scales** — Gross margin held at **25.57%** (+0.11 pp YoY) while Premium MAUs grew **27.42%**, so growth is not coming at the expense of margin.
2. **Premium Penetration Slipping** — Premium users made up **44.16%** of MAUs, down **0.74 pp** from 2019: the paid base is growing, but the ad-supported base is growing faster.
3. **Ad-Supported Growth Outpacing Premium** — The user-momentum forecast projects **~452** ad-supported vs. **~256** Premium MAUs by Q1 2025. Unless conversion improves, the gap keeps widening and Premium penetration keeps falling.

### Value & Revenue Leadership
1. **Volume-Driven Revenue Growth** — Premium revenue grew **17.24%** to **7,135** while Premium ARPU fell **7.96%** YoY — growth comes from more subscribers, not higher revenue per subscriber. ARPU warrants further analysis (pricing mix, family/student plans, regional expansion).
2. **Premium Users Carry Profitability** — Gross profit per Premium user is consistently **~2.2–2.5×** the all-user average (Q1 2023: **3.70** vs. **1.45**), confirming Premium conversion as the key profit lever.
3. **Premium Yield Doubled, Then Plateaued** — Premium yield rose from **14.3%** (Q1 2017) to **~28–29%** per quarter since 2021 (Q1 2023: **28.6%**), suggesting margin gains from scale have levelled off.

### Operations & Finance Leadership
1. **Costs Outpacing Revenue** — Total cost rose **19.54%** to **8,173**, and Revenue/Cost fell **2.54%** to **96.42%** — Spotify spent more than it earned in 2020.
2. **Scale Efficiency per User** — Cost per MAU fell **7.74%** to **6.37**, showing unit costs improving as the user base grows.
3. **Rising Operating Expense** — OPEX (Sales & Marketing, R&D, G&A) rose to **29.29%** of revenue from 26.54% in 2019, the main driver of the cost gap.
---

## Tools/ Platforms Used

- **Draw.io** — Dashboard mock-ups
- **Google Sheets / Excel** — Data cleaning and validation
- **Tableau** — Calculated KPIs, forecasting and interactive dashboards
