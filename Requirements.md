# DIG Score Reporting — Execution Plan (v0.9)

Repo: jaybee312/goldrush  
Path (new): analytics/drill_success/

---------------------------------------------------------------------

## 0) Objective
Create a weekly, cross-commodity drill-results report with a standardized **DIG Score** at the hole, program, and company levels, plus a leaderboard and “Top Hits” section.

Success = one weekly HTML report + CSV exports, fed by simple CSV inputs (no scrapers in v0.9).

---------------------------------------------------------------------

## 1) Directory Layout
analytics/
  drill_success/
    data/
      input/            # you paste new releases here as CSVs
      processed/
    config/
      cutoff_config.yaml
      scoring_config.yaml
    output/
      tables/
      plots/
      reports/
    docs/
      requirements.md
      README.md

---------------------------------------------------------------------

## 2) Inputs (CSV Schemas)

### 2.1 releases.csv (one row per press release)
columns:
- release_id (string; unique)
- company (string)
- ticker (string; e.g., TSX-V:ABC)
- project (string)
- release_date (YYYY-MM-DD)
- url (string)
- notes (string)

example row:
- HR25-113-PR, High Ridge Mining, TSX-V:HRM, High Ridge, 2025-09-18, https://..., Step-out 150m NE

### 2.2 intercepts.csv (one row per reported interval)
columns:
- release_id (string; FK to releases.csv)
- hole_name (string)
- from_m (numeric)
- to_m (numeric)
- thickness_m (numeric)    # if blank, compute to_m - from_m
- apparent_true (A/T/Unknown)
- commodity_grades_json (string JSON)  # e.g., {"Au_gpt":2.4,"Ag_gpt":18,"Cu_pct":0.12}
- cutoff_basis (string)    # as stated by company if any
- notes (string)

example row:
- HR25-113-PR, HR-25-113, 120.5, 160.5, 40.0, A, {"Au_gpt":2.4,"Ag_gpt":18,"Cu_pct":0.12}, OP Au cutoff 0.4 g/t, Step-out

> Minimal weekly workflow = paste new rows into these two CSVs. Everything else is computed.

---------------------------------------------------------------------

## 3) Config (edit in plain text)

### 3.1 config/cutoff_config.yaml
    defaults:
      Au:
        open_pit_gpt: [0.3, 0.5]
        underground_gpt: [2.0, 3.0]
      Ag:
        open_pit_gpt: [20, 40]
      Cu:
        open_pit_pct: [0.2, 0.4]
        underground_pct: [0.6, 0.8]
      U3O8:
        athabasca_pct: [0.1, 0.3]
        isr_pct: [0.03, 0.1]
      Li2O:
        pegmatite_pct: [0.5, 0.8]
      Ni:
        sulfide_pct: [0.3, 0.6]
    overrides:
      # optional per-project or per-company overrides
      # "High Ridge": { Au: { open_pit_gpt: [0.4, 0.6] } }

### 3.2 config/scoring_config.yaml
    alpha: 1.0
    continuity_bins:
      - {min_m: 0,  factor: 1.0}
      - {min_m: 5,  factor: 1.2}
      - {min_m: 20, factor: 1.5}
      - {min_m: 50, factor: 2.0}
    multimetal_bonus_per_metal: 0.1
    multimetal_bonus_cap: 0.3
    time_decay_days: 180
    iqi_topN_per_program: 5

---------------------------------------------------------------------

## 4) DIG Metrics (transparent math)

**4.1 Normalize per interval**
- Choose the *payable* metal or compute a simple **Metal-Equivalent** using 30–90d reference prices (MVP: price × grade; V1 adds recoveries/penalties).
- Compute **NormGrade** = (grade or metal-eq) ÷ (relevant cutoff from config).

**4.2 Intercept Quality Index (IQI)**
- IQI = (NormGrade × Thickness_m)^alpha × ContinuityFactor × MultimetalBonus
- ContinuityFactor by thickness bins (see config).
- MultimetalBonus = 1 + min(cap, metals_above_cutoff × bonus_per_metal).

**4.3 Program Success Score (PSS)**
- PSS = weighted sum of **top N IQIs** in a program (+extension flags if available).
- Optional flags: +X for step-outs >100m; +Y for “new zone” language in notes.

**4.4 Drill Success Score (DSS) — company level**
- DSS_t = Σ(PSS_i × exp(-days_since_i/ time_decay_days)) over last 12 months.
- Normalize to 0–100 by peer percentile each week.

---------------------------------------------------------------------

## 5) Weekly Outputs

### 5.1 Tables (CSV)
- output/tables/intercepts_scored.csv   # per interval: IQI & components
- output/tables/programs_scored.csv     # per release/program: PSS
- output/tables/companies_leaderboard.csv  # weekly DSS 0–100
- output/tables/top_hits.csv            # p90+ IQI intervals this week

### 5.2 Plots
- Top Hits bar (IQI)
- Company Leaderboard (DSS with 12-week sparkline)
- Program Waterfall (contribution of top-N holes)

### 5.3 Report (HTML)
- “This Week’s Top Hits” (table + quick blurbs)
- “Programs to Watch” (PSS>threshold)
- “Company Leaderboard” (top 20 DSS)
- Appendix: raw intervals (auditable)

---------------------------------------------------------------------

## 6) Operating Procedure (no code)

1) **Update inputs**
   - Append new **releases.csv** and **intercepts.csv** rows for the week.
2) **Review configs**
   - If deposit-type/cutoffs differ, add an override in cutoff_config.yaml.
3) **Run weekly build**
   - Use your existing pattern: 01_ingest → 02_score → 03_report (names TBD).
4) **QA**
   - Sanity: thickness_m = to_m − from_m; no negative/zero.
   - At least one payable metal or metal-eq per row.
   - Leaderboard refreshes; Top Hits not empty if you added intercepts.
5) **Ship**
   - Commit CSVs, plots, and HTML report.

---------------------------------------------------------------------

## 7) QA Checklist
- Intervals: 100% have positive thickness and a normalized grade.
- Units: g/t for precious; % for base/energy; ppm/percent consistent after normalization.
- Scores: IQI rises with either higher NormGrade or Thickness (monotonicity spot-check).
- Traceability: every scored interval links back to release_id and original note/url.

---------------------------------------------------------------------

## 8) Roadmap to v1.0 (post-MVP)
- Price-driven metal-eq from your GoldRush price loaders (30/90d).
- Step-out distance auto-calc (if collar coords available).
- Alerts: Slack webhook when IQI exceeds p90 by deposit type.
- Backtests: DSS decile vs. 60-day performance (company-holdout).

---------------------------------------------------------------------

## 9) Next Actions (you do now)
- Create the folder skeleton in the repo.
- Drop **releases.csv** and **intercepts.csv** with last 2–3 weeks.
- Fill the two YAML config files with your defaults (copy from Section 3).
- Ping me when those files are in — I’ll generate the first report wiring **without pushing any code until you explicitly ask**.

