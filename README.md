# F2P Economy Lab

A simulated free-to-play mobile game economy, analyzed end to end. An agent-based simulator generates player event logs, a DuckDB warehouse turns them into metrics, and an A/B test with a known injected effect anchors the analysis. Built to read as an economist's project: faucets and sinks, price discrimination over heterogeneous willingness to pay, and a causal estimate of a live-ops change.

**[Live dashboard on Tableau Public](LINK_HERE)** · **[Full write-up](reports/writeup.html)**

![dashboard screenshot](docs/dashboard.png)

---

## What this demonstrates

- **Data engineering.** A typed event-schema data contract, a tested ingestion pipeline, and ordered SQL models in DuckDB.
- **Analytics.** Cohort retention, LTV curves, funnel and monetization metrics, and a live-ops dashboard.
- **Causal analysis.** An A/B test with power analysis, CUPED variance reduction, and heterogeneous effects by player segment, validated by recovering a known true effect and then breaking identification on purpose.

## The headline result

> _Pending simulation. 

## How it works

The simulator generates per-player event logs from a parameterized economy. The ETL step loads those logs into DuckDB, where ordered SQL models build the metric tables. Python reads those tables for the A/B and predictive analysis, and the results render to a Quarto report and a Tableau board.

```
simulator (Python)  ->  event logs  ->  DuckDB warehouse  ->  SQL metrics  ->  analysis + dashboard
```

## Repository structure

```
src/simulator/   agent-based economy simulator
src/etl/         load event logs into DuckDB
src/analysis/    retention, LTV, A/B test, churn model
sql/             staging, daily metrics, cohorts, monetization
reports/         Quarto reports and the narrative write-up
tableau/         dashboard workbook
config/          all economy and experiment parameters
tests/           data invariants
Makefile         pipeline commands (data, warehouse, report)
```

## Reproduce it

```bash
# 1. install
uv sync                  # or: pip install -r requirements.txt

# 2. generate data, build the warehouse, render the report
make data
make warehouse
make report

# or run the whole pipeline at once
make all
```

All seeds are fixed in `config/params.yaml`, so results reproduce exactly.

## Methods and references

The simulator is an agent-based model of a heterogeneous player population, with the pay decision at a difficulty wall modeled as *(pending model specification)*. The experiment follows online controlled experiment practice (power analysis, guardrail metrics, CUPED), and the heterogeneous-effects extension uses uplift modeling. Full reading list and per-phase resources are in [`REFERENCES.md`](REFERENCES.md).

## About

I'm Michael! I hold an MSc in Economics from the Barcelona School of Economics and enjoy working with data and applying economic theory to my work. You can find my learning journey and work examples at my [portfolio](https://mtfehl.github.io/econ_portfolio/) and keep up with me on [LinkedIn](https://www.linkedin.com/in/michael-t-fehl/).