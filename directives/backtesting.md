# Backtesting — SOP

## Core Rules
1. **Strict out-of-sample**: Backtest period must not overlap with training period. No exceptions.
2. **No look-ahead bias**: Signal computed at close of day T → position entered at open of day T+1
3. **Minimum length**: 252 trading days for statistical validity. Warn user if shorter; proceed with caution.
4. **No parameter tuning on backtest results**: If a strategy fails backtest, parameter changes must be justified by economic logic (see `iteration_strategy.md`), not by optimizing on the backtest results.

For intraday backtests, apply the same rule at the bar level: signal on bar `T`, position active from bar `T+1`.
Use `run_backtest.py --execution-lag-bars 1` unless there is a specific reason to model slower execution.

## Transaction Cost Assumptions
| Asset Class | Default Round-Trip Cost | Notes |
|-------------|------------------------|-------|
| US Equities | 5 bps | Large-cap, liquid |
| ETFs | 3 bps | Very liquid |
| Crypto | 30 bps | Exchange fees + slippage |
| FX | 5 bps | Spread-based cost |
| Small-cap | 20 bps | Higher slippage |

Costs are deducted on each trade (entry + exit). Applied in `run_backtest.py` via `--transaction-cost-bps`.

## Position Sizing Modes
| Mode | Description | When to use |
|------|-------------|-------------|
| `equal` | 100% capital in/out on signal | Simple baseline; good for single-asset |
| `vol_scaled` | Position size = target_vol / realized_vol | Reduces drawdown; use if max_drawdown is the failing metric |
| `signal_scaled` | Position size proportional to z-scored signal | Smooths entry/exit; good for mean reversion |

Default target volatility for `vol_scaled`: 10% annualized.

## Entry/Exit Logic (default)
```
Long-only mode:
  - Enter long when signal crosses above entry_threshold (default: 0.0 for directional signals)
  - Exit when signal crosses below exit_threshold (default: 0.0)
  - No short positions

Long-short mode:
  - Long when signal > entry_threshold
  - Short when signal < -entry_threshold
  - Flat when |signal| < exit_threshold
```

For z-scored signals:
- Entry threshold: 0.5 standard deviations
- Exit threshold: 0.0

For RSI:
- Mean reversion: entry long < 30, exit > 50; entry short > 70, exit < 50
- Trend: entry long > 55, exit < 45

## Rebalance Frequency
| Signal Type | Recommended Frequency |
|-------------|----------------------|
| Momentum (long lookback ≥ 63d) | Weekly or monthly |
| Momentum (short lookback ≤ 21d) | Daily |
| Mean reversion | Daily |
| MA crossover | Daily (check for signal) |
| Cross-sectional | Weekly |

Default: Daily check, position changes only when signal crosses threshold.

## Portfolio-Level Risk Overlays (apply when drawdown is failing)
1. **Drawdown stop**: If portfolio drawdown exceeds 15% from peak, move to cash until drawdown recovers to 10%
2. **Volatility cap**: If 21-day realized vol exceeds 2x target, halve position size
3. **Regime filter**: Use `vol_ratio` signal — if short-term vol > 1.5x long-term vol, reduce position by 50%

Add these via flags in `run_backtest.py`:
```
--drawdown-stop 0.15
--vol-cap-multiplier 2.0
--regime-filter vol_ratio
```

## Output Files
- `.tmp/backtests/backtest_{run_id}_{signal_id}.parquet`
  - Columns: `date, portfolio_value, position, daily_return, signal_value`
- `.tmp/backtests/trades_{run_id}_{signal_id}.parquet`
  - Columns: `entry_date, exit_date, direction, entry_price, exit_price, pnl_bps, holding_days`

## Benchmark Handling
- Benchmark is fetched once in Step 1 along with the asset universe
- Benchmark returns used in metrics computation (beta, alpha, IR, tracking error)
- Benchmark is NOT tradeable in the strategy (it's a comparison only)
- Buy-and-hold benchmark equity curve: starting value = 1.0, compounded daily from backtest_start

## Common Mistakes to Avoid
- **Survivorship bias**: If using a universe of individual stocks, do not only include stocks that exist today. Use point-in-time membership. For ETFs and indices, this is not an issue.
- **Split/dividend distortion**: Always use adjusted prices for equities.
- **Weekend/holiday mismatch**: Crypto is 24/7; when comparing crypto strategy to equity benchmark, align on the union of trading days (crypto has data on equity holidays).

## Known Edge Cases (Production Pipeline)

### 1. Benchmark NaN on first row (reindex + ffill)
**Symptom**: Benchmark CAGR shows NaN; `bench_prices.iloc[0]` is NaN after reindex.
**Root cause**: `bench_prices.reindex(equity_curve.index).ffill()` — if the equity curve's first date falls on a non-trading day (NSE holiday), the benchmark has no entry for that date and `ffill()` cannot fill backward, leaving `iloc[0]` as NaN.
**Fix**: Add `.bfill()` after `.ffill()`:
```python
bench_aligned = bench_prices.reindex(equity_curve.index).ffill().bfill()
```
Applied in `generate_paper_portfolio.py:172` and `run_portfolio_backtest.py:676` and lines 498-501.
This is a shared script — fix applies to all universes (Nifty 50 and Midcap 150).

### 2. Regime override dropped by resample("ME") mid-month
**Symptom**: Strategy shows EQUITIES allocation even though benchmark is below 200-day MA.
**Root cause**: `get_rebalance_dates` uses `resample("ME")` which includes the last available trading day as the month's rebalance date (e.g., March 20 = "March rebalance"). In `run_portfolio_backtest.py`, when `entry_loc >= len(bt_prices)`, the loop hits `continue` and new weights are never written — so the previous month's EQUITIES weights stay in effect even when the regime has flipped.
**Fix**: Added a "current regime override" block in `build_paper_portfolio` (`generate_paper_portfolio.py`) that independently checks the latest benchmark price vs its 200-day MA and overrides `mode` + `live_holdings` if the regime has flipped since the last applied rebalance.
Also added a "Trend Signal" row to the Excel Summary sheet showing live benchmark vs MA with color coding.

### 3. Benchmark label hardcoded as "Nifty 50"
**Symptom**: Excel shows "Nifty 50" as the benchmark label regardless of the universe.
**Fix**: Benchmark label is now driven from `universe.BENCHMARK_LABEL` throughout the pipeline. Each universe config must define this field.

## Updating This Directive
Document any discovered edge cases, particularly around calendar handling, data gaps, or unusual backtest behavior.
