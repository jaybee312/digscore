# Drill Success Tracker (DST) - Requirements

## 1. Objective & Scope
**Goal:** Standardize ingestion, normalization, scoring, and visualization of drill results across gold, silver, copper, uranium, lithium, nickel, and polymetallic projects.

**Primary Outcomes:**
- Normalized **Drill Success Score (DSS)** at hole, program, and company level.
- Dashboard for intercepts vs. cutoffs, resource growth, and market response.
- Backtests linking drill campaigns to price performance and resource upgrades.

**Out of Scope (MVP):**
- Automated scraping of every explorer worldwide.
- Metallurgy/process modeling beyond placeholders.

---

## 2. Data Sources & Ingestion
**Tier-1 (structured):**
- Company press releases (drill results/assays).
- NI 43-101 / JORC technical reports.

**Tier-2 (semi-structured):**
- Aggregators (Junior Mining Network, MiningDataOnline, S&P MI).
- Community forums (CEO.ca) for early signals only.

**Approach:**
- MVP: Manual CSV/JSON upload + regex parser.
- V1: PR feeds, semi-automated parsing.
- V2: Company-specific scrapers with validation queue.

---

## 3. Canonical Data Model
- **companies:** company_id, name, ticker, exchange, stage  
- **projects:** project_id, company_id, deposit_type, location, mining_method  
- **releases:** release_id, project_id, date, title, url, raw_text  
- **holes:** hole_id, release_id, hole_name, azimuth, dip, hole_type  
- **intercepts:** interval_id, hole_id, from_m, to_m, thickness, grades_json, cutoff_basis  
- **programs:** program_id, project_id, budget_usd, meters_drilled, start/end dates  
- **resources:** resource_id, project_id, date, category, tonnes, grades_json, contained_metal  
- **markets:** date, ticker, close, volume, market_cap, metal_prices_json  

---

## 4. Parsing & Validation
- Regex for intercepts: thickness + grade (e.g. "20m @ 2.5 g/t Au").  
- Normalize grades to standard units (g/t, %, ppm).  
- Validation: to_m > from_m, thickness checks, unit coercion.  
- Store both original and normalized values for auditability.  

---

## 5. Normalization & Scoring
**Commodity Cutoff Benchmarks (configurable):**
- Gold: OP 0.3–0.5 g/t, UG 2.0 g/t  
- Silver: OP 20–40 g/t  
- Copper: OP 0.2–0.4%, UG 0.6–0.8%  
- Uranium: Athabasca 0.1–0.3% U3O8; ISR 0.03–0.1%  
- Lithium: 0.5–0.8% Li2O  
- Nickel: 0.3–0.6% Ni  

**Intercept Quality Index (IQI):**  
IQI = (NormGrade × Thickness)^α × ContinuityFactor × MultimetalBonus  

- NormGrade = Grade ÷ Cutoff  
- ContinuityFactor: 1.0 (<5m), 1.2 (5–20m), 1.5 (20–50m), 2.0 (50m+)  
- MultimetalBonus = +0.1 per payable metal above cutoff (cap +0.3)  
- α = 1.0 (tunable)  

**Aggregation:**  
- **PSS (Program Success Score):** Weighted sum of top-N IQIs + extension flags  
- **DSS (Drill Success Score):** Time-decayed PSS (last 12 months), normalized 0–100  

---

## 6. Additional Success Signals
- Resource conversion (Inferred → Indicated → Measured)  
- Strike/Depth extensions beyond resource wireframes  
- Metallurgy placeholders (recovery factors)  
- Permitting/logistics binary flags  

---

## 7. Backtesting
- Link release date to 3d/5d/20d/60d stock performance  
- Grid-search α, continuity bins, decay to optimize precision@K  
- Validate DSS top-decile outperformance vs. peers  

---

## 8. Dashboard (MVP)
**Pages:**
1. **Today’s Hits:** New intercepts with IQI, metalEq, cutoff multiple  
2. **Programs View:** PSS waterfall + static collar map  
3. **Leaderboard:** DSS with sparkline and 60-day stock performance  
4. **Resource Impact:** Contained metal change vs. last program  

**Filters:** Commodity, deposit type, stage, region, thickness bins, cutoff multiple, date  
**Exports:** CSV of intercepts + scores, PNG of charts  

---

## 9. Alerts (V1)
- **Tier-1:** IQI above 90th percentile  
- **Tier-2:** ≥3 holes per release above 2× cutoff with ≥10m thickness  
- **Momentum:** PSS rising across consecutive releases  

Delivery: Email + Slack webhook  

---

## 10. Architecture
- **Data:** Postgres/DuckDB (JSONB for flexible grades)  
- **ETL:** Python (pandas + regex) or R (tidyverse)  
- **Scoring:** Shared functions in `drill_scoreR` (parse, compute IQI, aggregate)  
- **Dashboard:** Streamlit/Shiny (MVP), scalable to Next.js  

---

## 11. Config Files (examples)
**cutoff_config.yaml**  
    defaults:
      Au: {open_pit_gpt: [0.3, 0.5], underground_gpt: [2.0, 3.0]}
      Ag: {open_pit_gpt: [20, 40]}
      Cu: {open_pit_pct: [0.2, 0.4], underground_pct: [0.6, 0.8]}
      U3O8: {athabasca_pct: [0.1, 0.3], isr_pct: [0.03, 0.1]}
      Li2O: {pegmatite_pct: [0.5, 0.8]}
    overrides: {}

**scoring_config.yaml**  
    alpha: 1.0
    continuity_bins:
      - {min_m: 0, factor: 1.0}
      - {min_m: 5, factor: 1.2}
      - {min_m: 20, factor: 1.5}
      - {min_m: 50, factor: 2.0}
    multimetal_bonus_per_metal: 0.1
    multimetal_bonus_cap: 0.3
    time_decay_days: 180
    iqi_topN_per_program: 5

---

## 12. Milestones & Acceptance Criteria
- **M0 (2 weeks):** Data model + manual upload. Parser extracts ≥90% intercepts correctly. IQI computed  
- **M1 (4 weeks):** PSS and DSS live. Leaderboards and filters  
- **M2 (8 weeks):** Alerts and backtests. DSS predictive power validated  
- **M3 (12 weeks):** Semi-auto ingestion + static maps  

---

## 13. KPIs
- Coverage (# companies/projects tracked)  
- Latency (<24h from PR to score)  
- Parsing accuracy ≥90%  
- DSS top-decile → higher 60-day returns  
- Internal adoption (alerts/actioned)  

---

## 14. Risks & Mitigations
- **Inconsistent reporting:** store raw text + manual review  
- **Metal-eq distortions:** use rolling averages, add sensitivity panel  
- **Overfitting:** hold-out by company, keep scoring simple  
- **Survivorship bias:** include failed/delisted explorers in backtests  

---

## 15. Extensions (Post-MVP)
- Geospatial collar maps and cross-sections  
- QA/QC (standards, blanks, duplicates)  
- Permitting, infra, ESG overlay  
- LLM-assisted text-to-intercepts with human verification  
