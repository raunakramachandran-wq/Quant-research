# Nifty 50 Overnight Strategy — Research Directive

## Overview

A pure overnight momentum strategy on the Nifty 50 universe. Each day, hold the top-10 highest-liquidity stocks from market close to the next morning's open. No intraday exposure. Rebalance the stock selection monthly based on 3-month average daily turnover.

The strategy is motivated by the overnight return anomaly documented in Indian markets — informed institutional participants tend to accumulate at close, with price discovery continuing into the next morning's open.

## Parameters

| Parameter | Value | Notes |
|-----------|-------|-------|
| Universe | Nifty 50 current constituents | Survivorship bias caveat (see below) |
| Top-N stocks | 10 | Top by 3-month avg daily turnover |
| Lookback for ranking | 3 months | Rolling window ending at formation month-end |
| Rebalance frequency | Monthly | First trading day of each month |
| One-way transaction cost | 0.10% | Brokerage + STT + slippage |
| Round-trip cost per day | 0.20% | Applied every day (buy close + sell open) |
| Risk-free rate | 6.5% | Indian 91-day T-bill proxy |
| Backtest start | 2015-01-01 | |
| Backtest end | 2026-04-25 | |

All parameters are constants at the top of `execution/nifty50_overnight_backtest.py`.

## Strategy Logic

### Turnover Ranking

At the end of each calendar month M:
1. Compute the daily **turnover rate** = `volume / shares_outstanding` for each stock
2. Average the daily turnover rate over the prior 3 months (months M-2, M-1, M)
3. Rank all 50 stocks and select the top 10
4. This portfolio is held for all trading days in month M+1

For any ticker where `shares_outstanding` is unavailable from yfinance, the script falls back to normalised dollar volume (`volume × close / mean(volume × close)`), which produces near-identical rankings for large-caps.

**No lookahead bias**: the selection at end of month M uses only data available up to and including month M. The portfolio is applied to month M+1 forward.

### Overnight Return

```
overnight_return(stock i, day d) = Open(i, d) / Close(i, d-1) - 1
```

- Monday's open uses Friday's close — this is correct and expected (the weekend gap is part of the overnight return)
- Portfolio return on day d = equal-weighted average of the 10 selected stocks' overnight returns
- Gross return minus 0.20% round-trip cost = net return for that day

### First Month

The first portfolio is formed at the end of month 1 (January 2015) using only that month's volume data (less than 3 months available). This portfolio is held in February 2015. From month 3 onward, the full 3-month lookback is used.

## Running the Backtest

```bash
uv run --with-requirements requirements.txt \
    execution/nifty50_overnight_backtest.py
```

Run from the project root. The script:
1. Loads OHLCV from `.tmp/data/` cache (no re-download needed)
2. Fetches current shares outstanding from yfinance (49 API calls, ~30s, one-time)
3. Builds monthly portfolios, computes overnight returns, runs backtest
4. Saves 7 charts to `output/` and prints a full console summary

## Output Files

All charts saved to `output/`:

| File | Description |
|------|-------------|
| `01_equity_curve.png` | Cumulative returns on log scale vs Nifty B&H and naive overnight-all-50 |
| `02_monthly_heatmap.png` | Monthly returns heatmap (years × months), RdYlGn colour scale |
| `03_rolling_sharpe.png` | Rolling 12-month Sharpe ratio with fill bands |
| `04_stock_frequency.png` | Which Nifty 50 stocks appear most often in the top-10 volume bucket |
| `05_dow_effect.png` | Average overnight return by day of week (gross and net) |
| `06_monthly_turnover.png` | Monthly portfolio turnover (% of top-10 stocks changed) |
| `07_summary_table.png` | Full performance metrics table |

## Backtest Results (2015-01-01 → 2026-04-25)

### Full Period

| Metric | Strategy (net) | Nifty 50 B&H | Naive O/N All-50 (net) |
|--------|---------------|--------------|------------------------|
| Annualised Return | −4.42% | +10.06% | −13.12% |
| Annualised Volatility | 13.63% | 16.32% | 9.77% |
| Sharpe (6.5% Rf) | −0.80 | +0.22 | −2.01 |
| Max Drawdown | −56.06% | −38.44% | −80.32% |
| Win Rate | 51.5% | 53.6% | 47.8% |
| Avg Daily Gross Return | +0.1857% | +0.2434% | +0.1461% |
| Avg Daily Net Return | −0.0143% | — | −0.0539% |
| Trading Days | 2,790 | 2,781 | 2,790 |

### Subperiod Breakdown

| Period | Ann. Return | Sharpe | Max DD |
|--------|------------|--------|--------|
| 2015–2018 | −1.58% | −0.53 | −27.06% |
| 2019–2026 YTD | −5.94% | −0.98 | −42.79% |

### Day-of-Week Effect

| Day | Gross | Net | n |
|-----|-------|-----|---|
| Monday | +0.116% | −0.084% | 556 |
| **Tuesday** | **+0.270%** | **+0.070%** | **559** |
| Wednesday | +0.228% | +0.028% | 561 |
| Thursday | +0.172% | −0.028% | 561 |
| Friday | +0.140% | −0.060% | 550 |

Tuesday is the strongest day (consistent with the academic finding). Wednesday is second.

## Key Findings

### The Cost Problem

The strategy has a genuine gross alpha: **+0.186%/day** average gross overnight return vs **+0.146%/day** for the naive all-50 benchmark. The volume-based selection does add value.

However, **the 0.20% daily round-trip cost wipes out the alpha entirely**. Net return is −0.014%/day, producing −4.42% annualised over the full period.

The breakeven one-way cost is approximately **0.09%**. To make this strategy profitable at current gross return levels:
- Need one-way costs ≤ 0.09% (zero-brokerage + very tight spreads + low STT)
- Or gross overnight return must improve (e.g. tighter stock selection, alternative ranking signal)

### Volume Selection Adds Alpha

Comparing the top-10 strategy (gross +0.186%/day) to the naive all-50 (gross +0.146%/day):
- The volume-ranking filter adds ~4bps/day of gross alpha
- Over 252 trading days, that is ~10% annualised gross outperformance vs the naive benchmark
- The selection signal is real — high-turnover stocks do have higher overnight returns in this universe

### The Naive Strategy Is Worse

The naive overnight all-50 (gross +0.146%/day) is dragged down by less-liquid stocks with weaker overnight gaps. The top-10 volume selection correctly concentrates into the most actively traded names.

### Day-of-Week Pattern

Tuesday and Wednesday are the only profitable days net of costs. Monday and Friday are the weakest, consistent with the academic literature on the Monday overnight effect.

### Performance Is Deteriorating

Subperiod comparison shows the strategy weakened from 2019 onward (−5.94% vs −1.58% annualised). This may reflect:
- Tighter spreads and lower STT reducing the gross overnight premium over time
- More efficient price discovery as algorithmic participation increases
- Increased competition from HFT internalising the overnight gap

## Limitations and Caveats

1. **Survivorship bias**: The backtest uses current Nifty 50 constituents only. Stocks that were in the index during 2015–2020 but have since been replaced are excluded. Pre-2020 performance may be overstated.

2. **Shares outstanding is static**: Current shares outstanding is used as the denominator for the entire backtest period. This introduces mild look-ahead bias for corporate events (QIPs, buybacks, rights issues).

3. **TATAMOTORS.NS missing**: Absent from the yfinance cache as of the last data refresh (transient API issue). The strategy runs with 49 stocks.

4. **Late-listed stocks**: HDFCLIFE.NS (~2017), SBILIFE.NS (~2017) and BEL.NS (recently added) have NaN data before their listing dates. The backtest handles this by excluding them from rankings and averages until valid data is available.

5. **Open price quality**: Open prices from yfinance represent the first trade of the day. On high-volatility days, actual execution at open may differ significantly (gap + impact). The 0.10% one-way cost attempts to account for this but may understate slippage on volatile opens.

6. **Transaction cost sensitivity**: The strategy is unprofitable at 0.10% one-way. If actual costs are lower (discount brokers with zero brokerage, STT optimisation), the economics change significantly.

## Potential Improvements

| Idea | Rationale |
|------|-----------|
| Reduce universe to the top-5 stocks | Higher concentration → higher gross return; test whether vol increases proportionally |
| Use Tuesday/Wednesday only | These are the only net-positive days; skip Mon/Thu/Fri trades |
| Filter by VIX regime | Skip trading when India VIX > 20 (overnight gaps tend to be adverse during stress) |
| Use intraday volume (last hour) as signal | Better predictor of informed overnight accumulation than full-day volume |
| Extend to midcap universe | Wider spreads but potentially higher overnight alpha in less efficient names |
| Alternative ranking: recent OBV momentum | OBV trend captures directional accumulation better than raw turnover |

## Data Dependencies

| Source | File(s) | Notes |
|--------|---------|-------|
| OHLCV (equity) | `.tmp/data/{TICKER}.parquet` | From `fetch_data.py` with `auto_adjust=True` |
| OHLCV (benchmark) | `.tmp/data/IDX_NSEI_*_day.parquet` | Most recent file used automatically |
| Shares outstanding | yfinance live API | Fetched at runtime; cached implicitly by Python process |

The script selects the most recently dated `IDX_NSEI_*_day.parquet` automatically so no manual path changes are needed after a data refresh.

## Script Reference

**Script**: `execution/nifty50_overnight_backtest.py`

**Key functions**:
| Function | Purpose |
|----------|---------|
| `load_from_cache()` | Reads OHLCV from `.tmp/data/` parquet files |
| `fetch_shares_outstanding()` | Gets shares outstanding from yfinance fast_info |
| `compute_daily_turnover()` | `volume / shares_out` with dollar-volume fallback |
| `build_monthly_portfolios()` | No-lookahead monthly top-N selection |
| `compute_overnight_returns_matrix()` | `open[d] / close[d-1] - 1` for all stocks |
| `run_backtest()` | Applies portfolio, computes net returns |
| `build_benchmarks()` | Nifty B&H + naive overnight-all-50 |
| `compute_metrics()` | Sharpe, CAGR, max drawdown, win rate, etc. |
| `plot_*()` | 7 chart functions, save to `output/` |
| `print_summary()` | Full console output including subperiods + DoW |
