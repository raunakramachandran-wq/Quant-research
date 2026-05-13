# Topology + Physics + Information MVP - SOP

## Purpose

Research an isolated challenger strategy that uses:
- topological structure of the `n`-asset universe
- collective-state observables from statistical physics
- information-flow proxies from information theory

This workflow is intentionally separate from the production Ridge + momentum pipeline.
Borrow shared data loading and portfolio backtesting where useful, but do not modify or
overwrite existing outputs.

## MVP design

The first version stays compact and deterministic.
No external TDA library is required.

### Market-level features
- `topo_components`: connected components in a correlation-distance graph
- `topo_cycle_rank`: simple loop count proxy at a fixed threshold
- `topo_persistent_entropy`: 0D persistence proxy from MST edge lengths
- `topo_mst_mean_edge`: average MST edge length
- `physics_order_parameter`: absolute average sign alignment across assets
- `physics_susceptibility`: variance of aggregate sign alignment
- `physics_largest_eigenvalue`: strength of the market mode
- `physics_participation_ratio`: breadth of the leading eigenvector
- `physics_mean_correlation`: average pairwise correlation
- `info_sign_entropy`: entropy of cross-sectional sign states
- `info_avg_mutual_information`: average pairwise mutual information
- `info_avg_lagged_mi`: average lagged mutual information

### Asset-level features
- `residual_momentum_20d`: asset return after removing the market mode
- `net_info_flow`: lagged mutual-information inflow minus outflow
- `local_sign_entropy`: per-asset sign entropy
- `market_loading`: loading on the leading eigenvector
- `beta_market`: rolling beta to the equal-weight market

## Regime labels

The feature builder assigns a simple market-state label:
- `COHERENT_TREND`
- `CROWDED_STRESS`
- `ROTATION`
- `DISORDER`
- `NEUTRAL`

These are derived from rolling z-scores of:
- largest eigenvalue
- order parameter
- sign entropy
- persistent entropy

This is a research heuristic, not a production ontology.

## Scripts

| Script | Purpose |
|--------|---------|
| `execution/build_topology_physics_info_features.py` | build market-level and asset-level feature tables |
| `execution/score_topology_physics_info_strategy.py` | convert asset features into a daily cross-sectional score matrix |
| `execution/run_topology_physics_info_backtest.py` | run a top-k long-only backtest on those scores |
| `execution/analyze_topology_physics_info.py` | run IC, standalone, ablation, and correlation diagnostics |
| `execution/generate_score_paper_portfolio.py` | build a live-style paper-portfolio workbook from any score matrix |
| `execution/utils/topology_physics_info.py` | shared helpers for distance graphs, persistence proxy, MI, and loading data |

## Standard run

### 1. Build features
```bash
uv run --with-requirements requirements.txt \
  execution/build_topology_physics_info_features.py \
  --data-dir .tmp/data/ \
  --assets "ADANIENT.NS,INFY.NS,TCS.NS,HDFCBANK.NS,RELIANCE.NS,ITC.NS,LT.NS,SBIN.NS" \
  --start 2015-01-01 \
  --end 2026-03-30 \
  --window 63 \
  --min-assets 8 \
  --run-id tpi_nifty_mvp_001
```

### 2. Build scores
```bash
uv run --with-requirements requirements.txt \
  execution/score_topology_physics_info_strategy.py \
  --asset-features-file .tmp/topology_info/tpi_asset_features_tpi_nifty_mvp_001.parquet \
  --run-id tpi_nifty_mvp_001
```

### 3. Backtest
```bash
uv run --with-requirements requirements.txt \
  execution/run_topology_physics_info_backtest.py \
  --data-dir .tmp/data/ \
  --assets "ADANIENT.NS,INFY.NS,TCS.NS,HDFCBANK.NS,RELIANCE.NS,ITC.NS,LT.NS,SBIN.NS" \
  --benchmark ^NSEI \
  --signal-file .tmp/topology_info/tpi_scores_tpi_nifty_mvp_001.parquet \
  --backtest-start 2022-01-01 \
  --backtest-end 2026-03-30 \
  --top-n 4 \
  --rebalance-frequency weekly \
  --transaction-cost-bps 30 \
  --cash-alternative GOLDBEES.NS \
  --run-id tpi_nifty_mvp_001
```

## Score construction

### MVP v1

The original cross-sectional score was:

```text
score =
  0.35 * residual_momentum_20d_z
  0.25 * net_info_flow_z
  -0.15 * local_sign_entropy_z
  -0.15 * market_loading_z
  -0.10 * beta_market_z
```

Then apply regime-aware overlays:
- `CROWDED_STRESS`: penalize market loading and beta
- `ROTATION`: add a small bonus to net information flow
- `COHERENT_TREND`: add a small bonus to residual momentum

### Diagnostics result

Nifty 50 diagnostics showed:
- `net_info_flow`, `market_loading`, and `residual_momentum_20d` drive most of the useful combined edge
- `beta_market` is mostly redundant with `market_loading`
- `local_sign_entropy` is valuable as a standalone diagnostic, but hurts the blend when used globally

### Current score: TPI v2

The current Nifty 50 TPI v2 score is:

```text
score =
  0.40 * residual_momentum_20d_z
  0.35 * net_info_flow_z
  -0.25 * market_loading_z
  0.00 * beta_market_z
  0.00 * local_sign_entropy_z
```

Then apply regime-aware overlays:
- `CROWDED_STRESS`: stronger crowding penalty plus `-0.20 * local_sign_entropy_z`
- `DISORDER`: `-0.10 * local_sign_entropy_z`
- `ROTATION`: add a small bonus to net information flow
- `COHERENT_TREND`: add a small bonus to residual momentum

This v2 specification is the preferred research baseline as of `2026-03-31`.

## Current Nifty 50 result snapshot

Using the same out-of-sample window as the other Nifty challengers:
- context starts `2010-01-01`
- evaluation window is `2020-01-01` to `2026-03-30`

Results:
- `TPI MVP (Weekly)` v1: CAGR `23.61%`, Sharpe `1.04`, MaxDD `-14.84%`
- `TPI v2 (Weekly)`: CAGR `25.54%`, Sharpe `1.13`, MaxDD `-14.83%`

Interpretation:
- v2 improved materially over the original MVP
- TPI v2 beat the decoded-simple challenger on this window
- TPI v2 still trails the existing hybrid challenger on CAGR and Sharpe

## Paper portfolio workflow

Use the shared generic score-paper generator:

```bash
uv run --with-requirements requirements.txt \
  execution/generate_score_paper_portfolio.py \
  --data-dir .tmp/data \
  --score-file .tmp/topology_info/tpi_scores_nifty50_tpi_v2_20260331.parquet \
  --features-file .tmp/topology_info/tpi_asset_features_nifty50_tpi_20260330.parquet \
  --feature-columns residual_momentum_20d,net_info_flow,market_loading,local_sign_entropy,beta_market \
  --universe nifty50 \
  --portfolio-name "TPI v2 Challenger" \
  --signal-label "TPI v2 score" \
  --strategy-description "Topology + statistical physics + information-theory score  |  Weekly rebalance  |  Nifty 200-Day MA filter  |  GOLDBEES on risk-off  |  Drawdown stop 15%" \
  --start-date 2026-01-01 \
  --output .tmp/reports/nifty50_tpi_v2_paper_portfolio_20260331.xlsx
```

## Weight / blend optimization

For future blends involving TPI or any other score matrix, use:
- `execution/optimize_weighted_strategy.py`

It grid-searches weights across precomputed score files under shared backtest rules and supports:
- minimum CAGR constraints
- minimum Sharpe constraints
- minimum-drawdown optimization
- maximum Sharpe / CAGR / Calmar objectives

## Why this MVP is useful

- It tests whether advanced structure features add value without a large dependency footprint.
- It keeps direct alpha generation interpretable.
- It lets topology / physics / information mostly improve timing, selection, and risk control rather than replacing all base signal logic.

## Guardrails

- No look-ahead: feature date `T` drives positions from `T+1`
- Keep this workflow isolated from champion and decoded outputs
- Do not tune graph thresholds or regime cutoffs directly on backtest Sharpe
- Compare against a plain momentum or decoded challenger baseline before judging success

## Next extensions if the MVP shows promise

1. Replace lagged mutual information with transfer entropy
2. Add proper persistent homology via `ripser` or `gudhi`
3. Add a residualized cross-sectional mean-reversion sleeve
4. Blend the MVP score with Ridge or decoded scores as a challenger hybrid
