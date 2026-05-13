# Performance Analysis — SOP

## Acceptability Thresholds (defaults)
These can be overridden by the user at session start.

| Metric | Threshold | Hard/Soft | Notes |
|--------|-----------|-----------|-------|
| Sharpe Ratio | ≥ 0.8 | Hard | Risk-free rate adjusted; annualized |
| Sortino Ratio | ≥ 1.0 | Hard | Downside deviation only |
| Max Drawdown | ≥ -0.25 | Hard | Maximum peak-to-trough decline |
| CAGR | ≥ 0.08 | Soft | 8% annualized; can relax for market-neutral |
| Calmar Ratio | ≥ 0.5 | Soft | CAGR / abs(max_drawdown) |
| Information Ratio | ≥ 0.3 | Soft | Alpha consistency vs benchmark |
| Win Rate | ≥ 0.45 | Soft | % of trades profitable |

**Hard limits**: Must pass. Strategy rejected if any hard limit fails.
**Soft targets**: Inform iteration decisions but don't automatically reject.

## Metric Definitions

### Return Metrics
- **Total Return**: `(end_value / start_value) - 1`
- **CAGR**: `(end_value / start_value)^(1/years) - 1`
- **Annualized Return**: `mean(daily_returns) * 252` (or 365 for crypto)

### Risk Metrics
- **Annualized Volatility**: `std(daily_returns) * sqrt(252)`
- **Max Drawdown**: `min((equity_curve / equity_curve.cummax()) - 1)`
- **Max Drawdown Duration**: Days from peak to recovery (or end of period if unrecovered)
- **VaR (95%)**: 5th percentile of daily return distribution
- **CVaR (95%)**: Mean of returns below VaR threshold (expected shortfall)

### Risk-Adjusted Metrics
- **Sharpe Ratio**: `(annualized_return - risk_free_rate) / annualized_vol`
- **Sortino Ratio**: `(annualized_return - risk_free_rate) / downside_vol`
  - `downside_vol = std(min(daily_returns, 0)) * sqrt(252)`
- **Calmar Ratio**: `CAGR / abs(max_drawdown)`

### Benchmark-Relative Metrics
- **Beta**: `cov(strategy_returns, benchmark_returns) / var(benchmark_returns)`
- **Alpha (Jensen's)**: `strategy_return - (risk_free + beta * (benchmark_return - risk_free))`; annualized
- **Information Ratio**: `mean(excess_returns) / std(excess_returns) * sqrt(252)`
  - `excess_returns = strategy_returns - benchmark_returns`
- **Tracking Error**: `std(excess_returns) * sqrt(252)`
- **Correlation**: `corr(strategy_returns, benchmark_returns)`

### Trading Metrics
- **Num Trades**: Count of complete entry-exit pairs
- **Win Rate**: `count(profitable_trades) / total_trades`
- **Avg Trade P&L (bps)**: Mean P&L per trade in basis points
- **Profit Factor**: `sum(winning_pnl) / abs(sum(losing_pnl))`
- **Avg Holding Period**: Mean days from entry to exit

## Interpreting Results

### High Sharpe but High Correlation to Benchmark
- Strategy is mostly capturing beta, not alpha
- IR will be low; alpha will be small
- Action: try market-neutral version, or use different asset class

### Good ICIR in Training but Low Sharpe in Backtest
- Signal decay: alpha eroded over time (crowded trade, changed regime)
- Check if signals from later in training period have better forward IC
- Action: try shorter lookback, or regime-filtered version

### High Win Rate but Low Sharpe
- Small wins, appropriate losses — may be strategy with good hit rate but poor risk/reward
- Check profit factor: if < 1.0, wins don't outweigh losses in size
- Action: adjust exit rules to let winners run; add trailing stop

### Good Sharpe but Max Drawdown Fails
- Strategy has volatility clustering or fat-tail risk
- Check if drawdown coincides with a specific regime (COVID crash, rate hikes)
- Action: add volatility scaling or drawdown stop overlay

## Sub-Period Regime Analysis
Break the backtest into sub-periods and report metrics for each:
- Bull market (benchmark up > 10% over 6 months)
- Bear market (benchmark down > 10% over 6 months)
- Sideways (< 10% move over 6 months)

This reveals if the strategy only works in one regime — a red flag for robustness.

## Risk-Free Rate
- Default: 5% (0.05) — approximate to 2024 US T-bill rate
- For historical backtests, ideally use the actual T-bill rate at the time
- For simplicity, use a constant unless user requests otherwise

## Updating This Directive
Document any threshold adjustments made during sessions, and the rationale (e.g., "lowered min_sharpe to 0.6 for long-short crypto strategies because the benchmark is harder to beat").
