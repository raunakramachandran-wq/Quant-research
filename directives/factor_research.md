# Factor Research SOP

## Purpose

Systematically discover which stock characteristics (factors) predict future returns within a universe.
This is the upstream research step that informs strategy design — run this before modifying ML features
or blending signals in the main pipeline.

## When to run factor research

- Before adding a new universe (to understand which factors work in that market)
- When backtest performance degrades — identify if the active factors have lost IC
- When exploring new signal families (e.g. adding quality, analyst revision, or flow factors)
- Periodically (e.g. yearly) to verify that the signal landscape hasn't shifted

## Tools

| Script | Purpose |
|--------|---------|
| `execution/generate_signals.py` | Compute all signals from the signal grid across the universe |
| `execution/analyze_factor_decay.py` | IC at multiple horizons (factor half-life) |
| `execution/run_factor_portfolio.py` | Long-short quintile portfolios (does the factor make money?) |
| `execution/compute_factor_correlations.py` | Factor-factor correlation (redundancy check) |
| `execution/run_factor_research.py` | **Orchestrator — runs all steps in order** |

## Standard workflow

### Option A: Full run from scratch (recommended)
```bash
uv run --with-requirements requirements.txt \
  execution/run_factor_research.py --universe nifty50
```

### Option B: Skip fetch + signal generation (data already cached)
```bash
uv run execution/run_factor_research.py \
  --universe nifty50 \
  --skip-steps fetch,signals \
  --signals-file .tmp/signals/signals_nifty50_factor_20260327.parquet
```

### Option C: Only decay + correlations (skip slow quintile portfolios)
```bash
uv run execution/run_factor_research.py \
  --universe nifty50 \
  --skip-steps portfolios
```

### Option D: Run individual steps
```bash
# 1. Generate signals
uv run execution/generate_signals.py \
  --data-dir .tmp/data/ \
  --assets "ADANIENT.NS,HDFCBANK.NS,..." \
  --run-id nifty50_001 \
  --period-start 2019-06-01 \
  --period-end 2026-03-27 \
  --output .tmp/signals/

# 2. Factor decay
uv run execution/analyze_factor_decay.py \
  --universe nifty50 \
  --signals-file .tmp/signals/signals_nifty50_001.parquet

# 3. Factor correlations
uv run execution/compute_factor_correlations.py \
  --universe nifty50 \
  --signals-file .tmp/signals/signals_nifty50_001.parquet \
  --top-n 30 --plot

# 4. Quintile portfolios (top 20 factors from decay)
uv run execution/run_factor_portfolio.py \
  --universe nifty50 \
  --signals-file .tmp/signals/signals_nifty50_001.parquet \
  --top-n 20
```

## Outputs and how to read them

### `factor_decay.csv`
Full table: one row per (factor × horizon). Columns: `factor`, `horizon_days`, `ic`, `icir`, `hit_rate`, `n_dates`.

**How to read**: For factor X, find the horizon where `|icir|` peaks — that is its optimal holding period.

| icir value | Interpretation |
|-----------|----------------|
| > 0.3     | Strong factor — worth including |
| 0.2 – 0.3 | Moderate — good candidate for blending |
| 0.1 – 0.2 | Weak — test further before using |
| < 0.1     | No predictive power in this universe |

### `factor_decay_summary.json`
One row per factor, at its best horizon. Sorted by `|icir|` descending.
**Start here** — this is your ranked list of factor candidates.

### `factor_correlations.csv`
Symmetric matrix of cross-sectional Spearman correlation between factors.

**How to use**:
- `|r| > 0.7` → redundant pair; keep only the stronger one (by ICIR)
- `|r| < 0.2` → orthogonal; excellent candidates to blend (uncorrelated alphas)
- 6m and 12m momentum will typically show `r ≈ 0.7–0.8` (partially overlapping)
- Momentum and mean-reversion factors should show `r ≈ −0.5` to `−0.7` (opposing signals)

### `factor_portfolio_summary.json`
For each factor: Sharpe, CAGR, MaxDD, Sortino for each quintile (Q1–Q5) and the spread (Q1−Q5).

**How to read the Spread**:
- Spread = Q1 − Q5 = "long best stocks, short worst stocks" — this is the pure factor return
- Spread Sharpe > 0.5 → factor earns a premium in this universe
- Spread Sharpe < 0 → factor is negatively priced (need to flip sign when using it)
- CAGR of Spread is the annualized pure factor premium

### `quintiles_{factor}.csv`
Monthly quintile returns for a specific factor. Use this to visualize quintile spread over time.

## Decision criteria

### Factor is worth adding to the model IF:
1. ICIR ≥ 0.20 at some horizon (decay summary)
2. Cross-sectional correlation with existing features < 0.60 (correlation matrix)
3. Q1−Q5 Spread Sharpe > 0.40 (portfolio summary)

### Factor is redundant IF:
- Correlation with an existing feature > 0.70 AND doesn't have materially higher ICIR

### Recommended blending:
- Combine factors with low mutual correlation (|r| < 0.3)
- At most 3–5 factors before adding Ridge ML (which learns optimal weights anyway)
- The Ridge model will automatically suppress correlated/weak features via regularization

## Key learnings from prior research

**Nifty 50 / Midcap 150 (India):**
- 6m momentum (lookback=126, skip=21) is the dominant factor — ICIR ≈ 0.21, IC ≈ 0.047
- Idiosyncratic 6m momentum (`idio_mom6m` = market-adjusted) adds independent signal
- vol_ratio_21d has near-zero Ridge coefficient — does not add cross-sectional information
- 200d MA filter is a *regime* overlay, not a cross-sectional factor; keep it separate
- Best holding period for India: 21d (momentum factors peak around 21d horizon)

**Nifty 50 mean-reversion update (2026-03-27):**
- Cached factor research shows medium-horizon mean reversion is also real:
  - `rsi_mean_reversion_14`: 21d ICIR 0.1866, 63d ICIR 0.3361, spread Sharpe 0.4507
  - `cross_sectional_mean_reversion_21`: 21d ICIR 0.1491, 63d ICIR 0.3167, spread Sharpe 0.3718
- These factors are highly redundant with their mirrors:
  - `rsi_14` vs `rsi_mean_reversion_14` correlation = -1.0
  - `momentum_21` vs `cross_sectional_mean_reversion_21` correlation â‰ˆ -0.96
- Practical rule for Nifty: prefer adding one compact mean-reversion family or a separate mean-reversion sleeve rather than importing many top-ranked factors into Ridge.

**S&P 500 Top 50 (US large-cap):**
- Cross-sectional IC is much weaker than India (IC ≈ 0.015 vs 0.047)
- US mega-caps are efficiently priced — factor signals degrade quickly
- 12m momentum has historically been stronger than 6m for US markets, but both were weak in 2020–2026

## Adding a new factor to the production strategy

1. Run factor decay — confirm ICIR ≥ 0.20 at some horizon
2. Check correlation matrix — confirm |r| < 0.60 with existing features
3. Add the feature to `generate_ml_signals.py`'s feature list (or the `EXTRA_RIDGE_FEATURES` list in the universe config)
4. Retrain: run `run_pipeline.py` with `--skip-steps fetch` (data already cached)
5. Compare backtest metrics before/after — confirm improvement
6. Update `directives/nifty50_research.md` (or the relevant universe directive) with the new feature and IC stats

## Known constraints

- Cross-sectional IC requires ≥ 5 stocks with valid scores AND forward returns on the same date; fewer stocks → fewer IC observations
- Signals are z-score normalized (rolling 252-day window), which is fine for Spearman IC computation
- FX assets have no volume; volume-based signals (OBV, volume_ratio) are automatically skipped
- Crypto annualization uses 365 days/year (not 252); all factor scripts inherit this via the price data
- For universes with < 20 stocks, quintile portfolios have very few stocks per bucket (4 max); interpret spread metrics with caution
