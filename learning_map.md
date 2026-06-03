# Learning map

A per-section study guide for the F2P Economy Lab. Read alongside `PROJECT_PLAN.md`: same phases, but here each one lists what to learn, the library, the single best resource, and what to skip because you already have it.

Cross-cutting tools you already use (no learning needed): pandas, numpy, Git, scipy.

What to skip entirely, because your background covers it:
- SQL fundamentals (your 700-table thesis pipeline is past this).
- The ggplot grammar (plotnine is ggplot2 in Python; an hour to port).
- Quarto (you build Quarto sites already).
- Monte Carlo and the bootstrap (Stock-Watson work).
- Discrete choice / logit theory (you implement it, you don't relearn it).
- Causal inference foundations and DiD (your thesis). The new causal material is the ML layer (uplift), not the theory.
- Time series and forecasting (Kalman, nowcasting), if you do the optional DAU forecast.

---

## Phase 0: Repo and project structure

- Learn: an opinionated, reusable project layout; modern environment and dependency management; reproducibility hygiene (pinned deps, seeds, a clean README); pre-commit hooks.
- Tools: `uv` (fast dependency and venv manager, now the standard), Cookiecutter Data Science v2 (project template), `ruff` (linter and formatter), `pre-commit`.
- Resource: Cookiecutter Data Science v2 at cookiecutter-data-science.drivendata.org for the structure, and Patrick Mineault's "The Good Research Code Handbook" (goodresearch.dev) for the reproducibility practices, which is written for researchers like you.
- Note: you already wire Git submodules for the portfolio site, so linking this repo into it is known territory.

## Phase 1: Data contract (schema and parameters)

- Learn: event-level (long) data schema design, and typed config validation so bad parameters fail loudly.
- Tools: `PyYAML` for the params file; `pydantic` to validate the params and the event schema as typed models.
- Resource: the pydantic docs, "Models" section only. The schema itself you derive from the metrics you need downstream, so there is no textbook here. Look at how product analytics events are modeled (an event name plus a properties payload per row) if you want a reference point.

## Phase 2: Simulator (agent-based modeling)

This is the genuinely new skill, so it gets the most attention.

- Learn: ABM concepts (agents, a scheduler, a step function, emergent population behavior); stochastic simulation; sampling player traits from distributions; calibrating the simulation to real benchmarks.
- Tools: Mesa (to learn the ABM structure); numpy (for the vectorized production simulation); `scipy.stats` (distributions, and the $P(\text{pay}) = \sigma(\cdot)$ logit you already know).
- Resource: the free Complexity Explorer course "Agent-Based Models with Python: An Introduction to Mesa" (21 Colab lessons by the Mesa team), plus the Mesa docs, starting with the Boltzmann Wealth Model intro tutorial. For conceptual depth only, Railsback and Grimm, "Agent-Based and Individual-Based Modeling: A Practical Introduction" (NetLogo-based, so read it for ideas, not code).
- Engineering note: your players barely interact with each other, so once you understand ABM, implement the production simulator as vectorized numpy Monte Carlo rather than Mesa's per-agent objects. It is far faster at 50k to 100k players. Keep Mesa only if you add real player interaction later (leaderboards, guilds, social pressure).
- Calibrate against the GameAnalytics free benchmark reports so your retention and ARPDAU land at realistic per-genre values.

## Phase 3: Warehouse and SQL metrics (DuckDB)

- Learn: the analytics-SQL idioms you have not needed before: window functions for retention cohorts, funnel queries, and running source-versus-sink balances. DuckDB specifics.
- Tools: DuckDB and its Python API (you know it from the thesis).
- Resource: the DuckDB docs (SQL and Python guides), and Cathy Tanimura's "SQL for Data Analysis" (O'Reilly) for the cohort, retention, and funnel query patterns specifically.

## Phase 4: Analytics (Python)

### 4.1 Descriptive and plotting
- Tools: plotnine (ggplot for Python) or matplotlib.
- Resource: plotnine docs. Coming from ggplot2 this is a quick port, not a new skill.

### 4.2 A/B testing
- Learn: the operational practice you do not get from econometrics theory: the OEC and guardrail metrics, sample ratio mismatch, A/A tests, peeking, and CUPED.
- Tools: `statsmodels` (tests, and `statsmodels.stats.power` for power and minimum detectable effect), scipy.
- Resource: Kohavi, Tang, and Xu, "Trustworthy Online Controlled Experiments" (Cambridge); the original CUPED paper (Deng, Xu, Kohavi, Walker, 2013); and Alex Deng's free online book "Causal Inference and its Applications in Online Industry" for the practitioner view.

### 4.3 Validation loop
- No new resource. This is your Monte Carlo robustness logic: recover the injected true effect, then break identification and show the bias.

### 4.4 Churn model and interpretation
- Tools: scikit-learn, xgboost (you have these), and SHAP for interpretation.
- Resource: the SHAP docs, and Christoph Molnar's "Interpretable Machine Learning" (free online) for SHAP and feature importance read as product levers.

### Uplift / heterogeneous effects (the differentiated extension)
- Tools: EconML (Microsoft) and CausalML (Uber).
- Resource: Matheus Facure's "Causal Inference for the Brave and True", Part II (free, matheusfacure.github.io/python-causality-handbook), for meta-learners (S, T, X) and uplift / Qini curves. Then the EconML and CausalML example notebooks.

### Predictive LTV (the pLTV extension)
- Tools: PyMC-Marketing's CLV module (the maintained successor to the now-archived `lifetimes`).
- Resource: the PyMC-Marketing CLV notebooks (BG/NBD and Gamma-Gamma). For the pragmatic version, model pLTV as the probability of paying times expected spend conditional on paying, reusing your XGBoost for the first part.

## Phase 5: Tableau

- Learn: dashboard building, connecting to a data source, and publishing.
- Tools: Tableau Public (free), fed by a CSV or Parquet export of your variant-split aggregates (or a direct DuckDB connection).
- Resource: Tableau's official free "Get Started" training videos, plus the Tableau Public gallery and the Makeover Monday community for practice and inspiration.

## Phase 6: Write-up and replication

- Learn: reproducible reporting (you have Quarto) and replication-package conventions.
- Tools: Quarto (known).
- Resource: the Quarto docs for anything you have not used, and for replication standards the AEA Data Editor guidance or the TIER Protocol, which is the economics field norm and a credibility signal. Mineault's handbook (Phase 0) also covers this.

---

## Suggested learning sequence

Front-load Phase 0 and the Phase 2 ABM course, since structure and the simulator gate everything else. Phases 3 and the descriptive parts of 4 lean on skills you already hold, so they go fast. Spend real study time on the Kohavi and Deng experimentation material and on the Facure uplift chapters, because that pairing (rigorous experimentation plus causal ML) is the differentiator and the part a generic candidate skips.