# Quant Research Pipeline — Master SOP

## Purpose
End-to-end iterative alpha discovery and backtesting pipeline. Discovers signals in a training period, validates out-of-sample in a backtest period, and iterates until an acceptable risk-adjusted strategy is found.

> **Note on production running**: This SOP describes the research/discovery workflow.
> For running live paper portfolios on established universes, use the modular orchestrator:
> ```bash
> uv run --with-requirements requirements.txt --with scikit-learn \
>   execution/run_pipeline.py --universe {name} --email --recipient raunakramachandran@gmail.com
> ```
> Universe configs live in `universes/{name}.py`. Adding a new universe = one config file.
> See `CLAUDE.md` in this folder for the full architecture table and Rule #1.

> **Advanced model-research flags (implemented 2026-03-27)**:
> `run_pipeline.py` now also supports:
> `--model-type {ridge,hgbr}`,
> `--alpha-grid`,
> `--retrain-grid`,
> `--time-decay-half-life-months`,
> `--label-horizon-days`,
> `--blend-mode {rank,zscore}`,
> `--blend-weights ridge,momentum,mean_reversion`,
> `--mr-sleeve-weight`,
> `--extra-ridge-features`.
> These are intended for challenger experiments while keeping the default universe workflow backward compatible.

## Required Inputs (collect from user before starting)
| Parameter | Example | Notes |
|-----------|---------|-------|
| `assets` | `SPY,QQQ,BTC-USD,EURUSD=X` | Comma-separated tickers |
| `train_start` | `2018-01-01` | Signal discovery period start |
| `train_end` | `2021-12-31` | Signal discovery period end |
| `backtest_start` | `2022-01-01` | Out-of-sample test start |
| `backtest_end` | `2024-12-31` | Out-of-sample test end |
| `benchmark` | `SPY` | Single ticker used as benchmark |
| `mode` | `long_only` or `long_short` | Position direction |

Optional overrides (defaults shown):
- `min_sharpe`: 0.8
- `min_sortino`: 1.0
- `max_drawdown`: -0.25
- `min_cagr`: 0.08
- `min_information_ratio`: 0.3
- `transaction_cost_bps`: 10 (equities/ETFs), 30 (crypto), 5 (FX)

## Session Setup
1. Generate `session_id = session_{YYYYMMDD}_{NNN}` (e.g., `session_20240315_001`)
2. Create `.tmp/iterations/iteration_log_{session_id}.json` with empty array `[]`
3. Print session summary to user and confirm before proceeding

## Execution Flow

### Step 1: Fetch Data
```
python execution/fetch_data.py \
  --assets "{all assets + benchmark}" \
  --start {train_start} \
  --end {backtest_end} \
  --interval day \
  --output .tmp/data/
```
- Fetches the full date range (training + backtest combined) in one call
- Caches per-asset parquet files; skips re-fetch if cache is fresh
- See `directives/data_fetching.md` for source priority and validation rules

### Step 2: Generate Signals (Training Period)
```
python execution/generate_signals.py \
  --data-dir .tmp/data/ \
  --assets "{assets}" \
  --run-id {run_id} \
  --period-start {train_start} \
  --period-end {train_end} \
  --output .tmp/signals/
```
- Applies full signal parameter grid to training period only
- See `directives/signal_generation.md` for signal taxonomy and asset-class filtering

### Step 3: Screen Signals
```
python execution/screen_signals.py \
  --signals-file .tmp/signals/signals_{run_id}.parquet \
  --data-dir .tmp/data/ \
  --forward-return-horizon 5 \
  --top-n 20 \
  --min-icir 0.2 \
  --output .tmp/signals/screened_{run_id}.json
```
- Ranks signals by IC, ICIR, and hit rate on training period
- Outputs top-20 candidates for backtesting

### Step 4: Backtest Each Candidate
For each signal in `screened_{run_id}.json`:
```
python execution/run_backtest.py \
  --data-dir .tmp/data/ \
  --signals-file .tmp/signals/signals_{run_id}.parquet \
  --signal-id {signal_id} \
  --asset {asset} \
  --backtest-start {backtest_start} \
  --backtest-end {backtest_end} \
  --mode {mode} \
  --transaction-cost-bps {cost} \
  --output .tmp/backtests/
```

### Step 5: Compute Metrics
For each completed backtest:
```
python execution/compute_metrics.py \
  --backtest-file .tmp/backtests/backtest_{run_id}_{signal_id}.parquet \
  --benchmark-file .tmp/data/{benchmark}_*.parquet \
  --risk-free-rate 0.05 \
  --output .tmp/backtests/metrics_{run_id}_{signal_id}.json
```

### Step 6: Compare to Benchmark
```
python execution/compare_to_benchmark.py \
  --metrics-dir .tmp/backtests/ \
  --run-id {run_id} \
  --benchmark {benchmark} \
  --thresholds '{"min_sharpe": 0.8, "max_drawdown": -0.25, ...}' \
  --output .tmp/backtests/comparison_{run_id}.json
```

### Step 7: Iteration Decision (Agent Makes This Call)
Read `comparison_{run_id}.json` and `directives/iteration_strategy.md`.

**If any strategy passes all thresholds** → go to Step 8 (generate report)

**If no strategy passes** → diagnose failures, determine next action, append to iteration log, increment iteration counter
- If iteration < 5: modify approach and return to Step 2 or 3
- If iteration >= 5: go to Step 8 with best result found (report it as suboptimal)

### Step 8: Generate Report
```
python execution/generate_report.py \
  --session-id {session_id} \
  --iteration-log .tmp/iterations/iteration_log_{session_id}.json \
  --winning-signal-id {best_signal_id} \
  --run-id {winning_run_id} \
  --output .tmp/reports/
```

## Stop Conditions
1. **Success**: A strategy meets all acceptability thresholds
2. **Iteration limit**: 5 rounds completed — report best found with note that thresholds weren't met
3. **Exhausted options**: All signal families tested on all assets with no improvement
4. **User stops**: User explicitly says stop

## Error Handling
| Error | Action |
|-------|--------|
| `fetch_data` fails for a ticker | Check format (use `EURUSD=X` not `EUR/USD`); try alternate source; skip asset and continue with others |
| No signals pass screening (`min-icir 0.2`) | Lower to 0.15, log in directive, re-run screen |
| Backtest period too short (<252 days) | Warn user; proceed but flag low statistical confidence |
| All metrics below threshold after 5 iterations | Report best found; suggest expanding asset universe or adjusting thresholds |

## Iteration Log Schema
Append to `.tmp/iterations/iteration_log_{session_id}.json` after each round:
```json
{
  "iteration": 1,
  "run_id": "run_001",
  "signals_tested": ["SPY_momentum_63", "QQQ_rsi_14"],
  "best_sharpe": 0.62,
  "best_signal_id": "SPY_momentum_63",
  "threshold_failures": ["min_sharpe: 0.62 < 0.8", "max_drawdown: -0.31 < -0.25"],
  "decision_rationale": "ICIR was high (0.45) but drawdown too large",
  "next_action": "Apply vol-scaled position sizing and add drawdown stop"
}
```
