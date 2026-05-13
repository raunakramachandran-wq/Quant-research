# Iteration Strategy — SOP

## Purpose
Defines how the agent decides what to try next when a backtest fails to meet thresholds. All parameter changes must be justified by economic logic, not by optimizing on backtest results directly.

## Decision Tree

### Case 1: High ICIR in training, but Sharpe fails in backtest
Signal has genuine predictive power in training but failed to translate.

**Diagnose by checking:**
- Did the signal IC hold in the FIRST HALF of the training period? If it collapsed in the second half, the alpha may be decaying (crowded trade).
- Are transaction costs eating the returns? Check `avg_trade_pnl_bps` vs cost_bps.

**Actions to try (in order):**
1. Reduce transaction cost assumption (maybe market is more liquid than assumed) — but only if defensible
2. Switch to `vol_scaled` position sizing (reduces position during volatile periods)
3. Reduce rebalance frequency (weekly instead of daily) — cuts costs, smooths positions
4. Tighten entry threshold (only trade on strong signals, e.g., z-score > 1.0 instead of 0.5)

---

### Case 2: Low ICIR in training AND low Sharpe in backtest
Signal has no predictive power. Do not try to fix parameters on this signal family.

**Actions to try (in order):**
1. Try a different signal family:
   - If tested momentum → try mean reversion
   - If tested mean reversion → try momentum or MA crossover
   - If tested single-asset → try cross-sectional (requires ≥ 3 assets)
2. Try a different asset in the universe
3. Try longer forward return horizon in screening (10 days instead of 5)
4. Try different assets entirely — recommend user expand universe

---

### Case 3: Sharpe passes, but Max Drawdown fails
Strategy makes money but has large losses during specific periods.

**Actions to try (in order):**
1. Add drawdown stop: `--drawdown-stop 0.15` — exits to cash if portfolio drops 15% from peak
2. Switch to `vol_scaled` sizing — cuts position size during high-vol regimes
3. Add regime filter: only trade when `vol_ratio(5, 21) < 1.5` (avoid high-vol-expansion periods)
4. Reduce `max_position_size` from 1.0 to 0.5 (never fully invested)

---

### Case 4: Negative Alpha despite acceptable Sharpe
Strategy generates returns but they're explained by market beta, not genuine alpha.

**Actions to try (in order):**
1. Switch to long-short mode (if currently long-only) — removes beta exposure
2. Test the signal on a market-neutral basis: long signal asset, short benchmark
3. Test signal on sector ETFs instead of broad index (more dispersion, more alpha opportunity)
4. Look for signals with low `correlation_to_benchmark` — focus on those candidates

---

### Case 5: Win Rate too low (< 0.45)
Many small losing trades with few large winning trades.

**Actions to try:**
- Check signal type: momentum signals naturally have lower win rates (cut losers, let winners run)
- If low win rate is unexpected (e.g., for a mean reversion signal), check exit logic
- Try mean reversion signals — these tend to have higher hit rates (> 0.5) but smaller per-trade PnL
- Tighten entry threshold — only enter on stronger signals to improve precision

---

### Case 6: Good metrics in first half of backtest, degrades in second half
Regime change or signal decay mid-backtest.

**Actions to try:**
1. Apply regime detection: split backtest on VIX or benchmark vol regime; test signal only in favorable regime
2. Reduce signal lookback — shorter-lookback signals adapt faster to changing conditions
3. Try a signal ensemble: average 2-3 signals with low correlation to each other (improves robustness)

---

## Iteration Log Requirements
After each round, append to `.tmp/iterations/iteration_log_{session_id}.json`:
```json
{
  "iteration": 2,
  "run_id": "run_002",
  "signals_tested": ["SPY_z_score_20", "QQQ_bollinger_pct_b_20_2.0"],
  "best_sharpe": 0.71,
  "best_signal_id": "SPY_z_score_20",
  "threshold_failures": ["max_drawdown: -0.28 < -0.25"],
  "decision_rationale": "Case 3: Sharpe acceptable but drawdown too large. Adding vol-scaled sizing.",
  "next_action": "Re-run run_backtest with --position-sizing vol_scaled --drawdown-stop 0.15"
}
```

## Hard Stop Conditions
1. **5 iterations completed**: Report best result found, note thresholds not met, suggest expanding universe or adjusting thresholds
2. **All signal families exhausted**: All 5 signal families tested on all assets in universe with no improvement trend
3. **No improvement over 3 consecutive iterations**: Same or worse metrics — signal universe may be insufficient for this asset/period combination
4. **User says stop**: Always honour immediately

## What NOT to Do
- Do NOT tune parameters (lookback, thresholds) directly on backtest results to maximize Sharpe — this is overfitting
- Do NOT relax thresholds without user approval
- Do NOT test the same signal/parameter combination twice in the same session
- Do NOT skip updating the iteration log

## Signal Ensemble (use after iteration 3 if single signals are not passing)
If no single signal meets all thresholds after 3 iterations, consider combining the top 2-3 signals:
- Average their z-scored signal values (equal weight)
- Re-run backtest with the combined signal
- The combined signal often has lower drawdown and smoother equity curve
- Use `--signal-combo "SPY_momentum_63,SPY_z_score_20"` flag in `run_backtest.py`

## Updating This Directive
When an iteration produces an insight not covered above (a new failure mode, a new fix that worked), add it as a new Case here. Over time this document becomes a playbook of what works in practice.
