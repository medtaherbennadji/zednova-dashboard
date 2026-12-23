# ZEDNOVA — Unbreakable Executive Distribution Dashboard (V2)

An interactive, single-file desktop Business Intelligence (BI) dashboard built for operational and financial visibility across distribution networks.

**Author:** Mohamed Tahar Bennadji — Operations Manager | BI Analyst

---

## Live Demo
Hosted via GitHub Pages:
`https://medtaherbennadji.github.io/zednova-dashboard/`

---

## Key Modules & Capabilities

### 1. Executive Summary & Margin vs. Volume
- **Core KPIs:** Real-time tracking of Monthly Volume (10,000 cartons), Target Turnover (92.4M DZD), Gross Margin (6.91M DZD / 7.48%), Target Net Profit (2.38M DZD), Break-Even Point (6,554 cartons), and Numeric Distribution (80% across 3,120 stores).
- **Margin vs. Volume Divergence:** Visualizes the structural gap between volume share (e.g., Milk) and gross margin contribution (e.g., Coffee generating 31% of gross margin on just 18% of volume) to prevent chasing low-margin volume.
- **Interactive Stress Test Simulator:** Real-time sliders to simulate drops in volume (e.g., -20%) or gross margin compression (e.g., -1%) and immediately observe the impact on net profit and break-even thresholds.

### 2. Financial Model Assumptions
The financial engine inside the dashboard is calibrated around the following monthly baseline assumptions:
- **Target Monthly Volume:** $10,000$ cartons
- **Target Monthly Turnover:** $92.4\text{M DZD}$ (average selling price of $9,240\text{ DZD}$ per carton)
- **Gross Margin:** $6.91\text{M DZD}$ ($7.48\%$ of turnover, or $691\text{ DZD}$ average gross margin per carton)
- **Fixed Operating Costs ($4.53\text{M DZD}$ total):**
  - Fleet & Logistics Operations
  - Sales Team & Field Execution
  - Central Warehouse & Storage
  - Financing & Working Capital Costs
- **Break-Even Point:** $\approx 6,554$ cartons per month
  $$\text{Break-Even Volume} = \frac{\text{Total Fixed Costs}}{\text{Gross Margin per Carton}}$$
- **Target Net Profit:** $2.38\text{M DZD}$ per month (after covering all fixed operating costs)

### 3. Territory Mapping (13 Sectors)
- **Zone Structure:** Schematic territory map across **Zone A**, **Zone B**, and **Zone C**, centered around **Central Depot D**.
- **Coverage & Cadence:** 13 operational sectors serving 2,496 active retail outlets (out of 3,120 total) running on the 5-stage *"Order Today, Deliver Tomorrow"* daily operating cycle.
- **Backup Ownership Rules:** Clear continuity protocols to eliminate route blind spots.

### 4. Portfolio Management (24 SKUs)
- Filterable monthly targets and performance tracking across 4 product families: **Milk**, **Coffee**, **Margarine**, and **Smen**.

### 5. KPIs, Bonus Engine & Governance
- **Balanced Scorecard:** Weighted KPI structure balancing volume, margin, coverage, and collection.
- **Interactive Sales Rep Bonus Calculator:** Enforces a strict **95% collection gate** to protect working capital before bonus tiers unlock.
- **Performance Ladder:** 4 objective stages for field advancement without rushing scale.
- **5 Mandatory Alarms & 5 Weekly System Locks:** Weekly governance across ownership, rhythm, presence, margin, and reaction to stop operational leaks early.

---

## Repository Structure
- `index.html` — Complete self-contained desktop dashboard (HTML, Tailwind CSS, Chart.js, and interactive simulation logic).
- `README.md` — Project overview, financial model assumptions, and deployment documentation.

---

## How to Run & Deploy on GitHub Pages
1. Open `index.html` in any modern desktop browser for local use.
2. To host live via GitHub Pages:
   - Ensure the main file is named `index.html` in the root of your public repository.
   - Go to **Settings** → **Pages**.
   - Under **Source**, select the `main` branch and click **Save**.
   - Share your live URL (`https://medtaherbennadji.github.io/zednova-dashboard/`).