# F2P Economy Lab: build plan

A simulated free-to-play mobile game economy, analyzed end to end in Python, SQL, and Tableau, with A/B testing as the spine. 

Repo Name: `f2p-economy-lab` 
Link: 

Stack: Python, DuckDB, Tableau Public, Quarto. Reuses the warehouse pattern from the thesis pipeline, the XGBoost work from UNC, and the Monte Carlo robustness logic from Stock-Watson.

---

## Target folder structure

```
f2p-economy-lab/
├── README.md
├── PROJECT_PLAN.md
├── pyproject.toml            # or requirements.txt
├── .gitignore               # ignores data/ and *.duckdb
├── config/
│   └── params.yaml          # all economy, population, and experiment parameters
├── src/
│   ├── simulator/
│   │   ├── economy.py       # currencies, faucets, sinks
│   │   ├── players.py       # population, behavior, pay/grind/churn choice
│   │   ├── events.py        # event schema and emitters
│   │   ├── experiment.py    # variant assignment, injected true effect
│   │   └── run.py           # orchestration / CLI entry point
│   ├── etl/
│   │   └── load_duckdb.py
│   └── analysis/
│       ├── retention.py
│       ├── ltv.py
│       ├── ab_test.py
│       └── churn_model.py
├── sql/
│   ├── 01_staging.sql
│   ├── 02_metrics_daily.sql
│   ├── 03_cohorts.sql
│   └── 04_monetization.sql
├── data/                    # gitignored
│   ├── raw/                 # generated event logs
│   └── warehouse.duckdb
├── tests/
│   └── test_invariants.py
├── reports/                 # Quarto
│   ├── 01_economy_health.qmd
│   ├── 02_ab_analysis.qmd
│   ├── 03_validation.qmd
│   ├── 04_cookie_cats.qmd
│   └── writeup.qmd          # the narrative one-pager
└── tableau/
    └── dashboard.twbx       # plus the public link in README
```

---

## 0. Repo and scaffolding

- Create the repo, init Git, add it as a submodule of the portfolio site (mirror your existing class-repo pattern).
- Pin the environment: `numpy`, `pandas`, `duckdb`, `scipy`, `statsmodels`, `scikit-learn`, `xgboost`, `pyyaml`, `plotnine` or `matplotlib`, plus Quarto.
- Lay out the folder structure above. Add `.gitignore` for `data/` and `*.duckdb`.
- Write a one-paragraph README stub stating the goal and the eventual deliverables, so the repo reads as intentional from the first commit.

## 1. Data contract (before the simulator)

This is the interface the simulator produces and SQL consumes. Freeze it first so you never regenerate data over a missing field.

- Define the event schema, one row per player-event:
  `player_id`, `install_date`, `ts`, `day_n`, `event_type` (`session_start`, `reward`, `purchase`, `sink_spend`, `churn`), `currency` (`soft` / `hard`), `delta`, `balance_after`, `level`, `variant`, `revenue_usd`.
- Write `config/params.yaml` with every tunable:
  - economy: faucet rates, sink prices, gem-to-coin conversion rate.
  - monetization: IAP price tiers and pack sizes.
  - progression: level difficulty curve.
  - population: size, segment mix, spend distribution (lognormal or Pareto so the top few percent dominate revenue).
  - churn: hazard inputs (frustration, satisfaction, days since install).
  - experiment: variant split, primary metric, guardrail metrics, and the true effect to inject.
- Write down the invariants you will later test: balances never go negative, every currency change has a matching source or sink, total revenue equals the sum of purchases.

## 2. Simulator

Build it incrementally. Do not scale up until each stage holds.

1. Single player, deterministic. One player, fixed seed, N days. Verify the ledger reconciles and events emit in the schema shape.
2. Behavior and the choice model. At a difficulty wall, model the decision as a logit where pay probability rises with how blocked the player is and falls with price: $P(\text{pay}) = \sigma(\beta_0 + \beta_1\,\text{blocked} - \beta_2\,\text{price})$. Grind consumes coins and time; churn ends the player. Calibrate so aggregate metrics land near published F2P benchmarks (D1 retention roughly 30 to 40 percent, D7 roughly 10 to 15 percent, payer conversion 2 to 5 percent).
3. Heterogeneous population. Draw skill, engagement, and spend propensity per player; segment into non-payers, minnows, dolphins, whales; confirm the revenue concentration curve is realistically skewed (top few percent drive most revenue).
4. Experiment hooks. Assign each player to control or treatment at install, apply the configured true effect (for example a retention lift from softening the level-30 spike), and stamp `variant` on every row. Build this now: the analytics and the validation loop both depend on it.
5. Unit tests and scale-up. Put the Phase 1 invariants into `tests/`, run them on a small population, and only then generate the full dataset (roughly 50k to 100k players over 60 to 90 simulated days).

## 3. Warehouse and SQL metrics

- Load the event log into DuckDB via `etl/load_duckdb.py`.
- Build the metrics as ordered SQL models so analytics reads clean tables instead of re-deriving:
  1. staging: typed, deduped events.
  2. daily metrics: DAU, MAU, stickiness, ARPDAU, ARPPU.
  3. cohorts: D1 / D7 / D30 retention by install cohort.
  4. economy health: daily sources vs sinks per currency (the inflation check) and net float over time.
  5. monetization: install-to-first-purchase funnel, free-to-payer conversion, revenue by spender decile.
- Split every query by `variant` so the experiment cuts are available downstream.

## 4. Analytics (Python)

1. Descriptive. Retention curves by cohort; LTV curve (cumulative ARPU by days-since-install with a fitted projection); economy-health plots showing whether sinks keep pace with faucets.
2. A/B analysis (the centerpiece).
   - State the hypothesis, the primary success metric, and guardrail metrics.
   - Power calculation and minimum detectable effect, with the implied sample and duration.
   - Estimate the treatment effect on D7 retention and ARPU with confidence intervals.
   - CUPED variance reduction using pre-experiment behavior as a covariate.
   - Heterogeneous treatment effects by segment (new players vs whales).
   - Frame the headline as the retention-versus-monetization tradeoff, not a single win.
3. Validation loop (only possible because you control the data-generating process).
   - Show the analysis recovers the true effect you injected.
   - Then break identification on purpose (peek and stop early, or assign non-randomly) and show the bias appear. Same Monte Carlo logic as the Stock-Watson robustness work.
4. Predictive model. Churn or payer-conversion model (logistic baseline, then XGBoost), with feature importance read for product levers, not just accuracy.
5. Real-data anchor. Replicate the Cookie Cats gate-30-vs-40 retention result (search Kaggle for "Mobile Games A/B Testing Cookie Cats"), then extend it: bootstrap the retention difference and add the economic interpretation of gating. This rebuts the "synthetic data, invented answer" critique.

## 5. Visualization (Tableau)

- Connect Tableau to DuckDB, or export the variant-split aggregates.
- Build the live-ops board: headline KPIs, a cohort-retention heatmap, the faucet-vs-sink balance over time, spender segmentation, and an A/B panel showing the effect with its interval.
- Publish to Tableau Public; put the link in the README and on the CV.

## 6. Write-up and replication

- `reports/writeup.qmd` in Quarto, framed as economics: the two-currency system, faucets and drains and inflation control, tiered packs as price discrimination over heterogeneous willingness to pay, difficulty as the retention-monetization lever, the A/B test as its causal estimate, and the validation loop as identification evidence. Render to HTML for the site (PDF if you want a portable copy).
- README as a replication package: one command to install, one to generate data, one to build the warehouse, one to render the report. State the seeds so results reproduce.
- Wire the rendered report into the portfolio site as a submodule; add the Tableau link.
- Studio theming: if you are aiming at a specific employer, retheme the economy before publishing (match-3 saga for King, dice-and-board live-ops for Scopely) so it reads as built for them.

---

## Suggested order of attack

Phases 0 and 1 are one short sitting. Phase 2 is the real work and where the A/B hooks go in. Phases 3 and 4 are where the project earns its keep, so do not rush the A/B and validation steps. Phase 5 is a day. Phase 6 is what makes a hiring manager see an economist. The Cookie Cats anchor (4.5) can run in parallel any time after Phase 0, since it does not depend on the simulator.