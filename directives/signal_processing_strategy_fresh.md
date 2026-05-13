# Signal Processing for Optimal Trading Strategy — Strategic Framework

**Asset Universe:** Nifty 50  
**Mode:** Long-only  
**Objective:** Maximize Sharpe ratio with CAGR ≥ 15%  
**Historical Data:** 16+ years (2010-2026 YTD)  
**Training Period:** 2010-2021 (~12 years, signal discovery)  
**Out-of-Sample Period:** 2022-2026 YTD (~4.25 years, validation with live data)  
**Date Created:** 2026-03-30

---

## Philosophy

Traditional alpha search treats signals as independent predictions. This framework rethinks signal processing hierarchically:

1. **Layer 1: Regime Identification** — Identify market regime (trend vs mean reversion, bull vs bear)
2. **Layer 2: Orthogonal Signal Family Selection** — Select signal families that work in current regime
3. **Layer 3: Adaptive Signal Processing** — Use regime-appropriate feature engineering and normalization
4. **Layer 4: Portfolio Construction** — Combine signals with dynamic risk weighting for Sharpe maximization

The key insight: **Sharpe = (μ - r) / σ**. A signal that works in trending markets may destroy returns in mean-reverting regimes, and vice versa. We optimize for *regime-aware* alpha, not universal alpha.

---

## Architecture: 4-Layer Signal Processing Stack

### **LAYER 1: Regime Detection**

**Purpose:** Classify market regime before signal selection. Different regimes reward different signal families.

**Regime Definitions for Nifty 50:**

| Regime | Definition | Signal Indicator | Freq Update |
|--------|-----------|-----------------|------------|
| **High Volatility** | 21-day realized vol > μ(vol) + 1σ | σ_21d > percentile(σ_252d, 75) | Daily |
| **Uptrend** | Price > 200-MA AND momentum > 0 | price > MA_200 AND (price - price_5d) > 0 | Daily |
| **Downtrend** | Price < 200-MA OR momentum < 0 | price < MA_200 OR (price - price_5d) < 0 | Daily |
| **Mean Revert** | Price oscillates within ±2σ of MA_50 | |z_score_50| > 1.5 | Daily |
| **High Dispersion** | Cross-sectional return std > median | std(returns_n50) > median(std_252d) | Daily |
| **Low Dispersion** | Cross-sectional return std < median | std(returns_n50) < median(std_252d) | Daily |

**Regime State Machine:**
```
Default regime: NEUTRAL
- If volatility > threshold AND trend is present → TREND_REGIME
- If volatility > threshold AND no trend → WHIPSAW_REGIME
- If volatility normal AND price in bands → MEAN_REVERT_REGIME
- Cross-sectional dispersion high → ROTATION_REGIME
```

---

### **LAYER 2: Signal Family Selection by Regime**

Each regime has **primary** (high win rate) and **secondary** (lower win rate but decorrelating) signal families.

#### **TREND_REGIME** (Uptrend + High Vol)
**Primary signals** (momentum family):
- 12-month momentum: Long-only tilt to highest 13-week momentum assets
- 63-day MA crossover: Entry on bullish cross, momentum filter
- Price > 200-MA with rate-of-change > 0

**Secondary signals** (volatility regime confirmation):
- Realized vol mean reversion: Hedge by shorting vol-expanded assets (vol_scaled position sizing)
- ATR bands: Trail stop-loss as vol moves

**Rationale:** Trending markets reward trend-followers. Use momentum for entry, vol scaling for risk.

---

#### **MEAN_REVERT_REGIME** (Price oscillating within bands, normal vol)
**Primary signals** (mean reversion family):
- RSI(14) < 30 → Long; RSI > 70 → reduce
- Price 2σ below 50-MA → Long, rebalance on pullback
- Z-score < -1.0 (fade drops)
- Bollinger Band lower band touch

**Secondary signals** (velocity/stabilization):
- Rate-of-change approaching zero (stabilization confirmation)
- Volume contraction at lows (smart money buying)

**Rationale:** Mean reversion works when price oscillates. Fade bottoms, ride rebounds.

---

#### **WHIPSAW_REGIME** (High Vol, no clear trend)
**Primary signals** (volatility-adaptive):
- Reduce position size: vol_scaled with target_vol = 5% (conservative)
- Only trade on **very strong signals**: z-score < -2.0 or > +2.0 (tail events only)
- Bollinger Band 2.5σ (wider bands in high-vol regimes)

**Secondary signals** (mean reversion on extremes):
- Counter-trend trades only (fade 1-2% daily moves)

**Rationale:** High vol = flat Sharpe. Reduce position size, only entry on extreme dislocations.

---

#### **ROTATION_REGIME** (High cross-sectional dispersion, assets de-correlate)
**Primary signals** (cross-sectional family):
- Rank assets by 21-day momentum; long top quintile (equal-weight)
- Rank assets by RSI(14); long oversold (RSI < 40) quintile
- Sector rotation: relative momentum across Nifty 50 vs sector indices

**Secondary signals** (factor timing):
- Style factor performance (value vs growth within Nifty 50)

**Rationale:** When assets move independently, relative value matters. Long dispersion = long diversification.

---

### **LAYER 3: Adaptive Signal Processing**

**Normalization for Sharpe Maximization:**

Standard z-score normalization can hide signal strength differences. Use **percentile-based clipping + adaptive scaling**:

```
1. Compute signal raw value: s_t
2. Percentile clip: s_clipped = clip(s_t, percentile(s_t[lookback], 5), percentile(s_t[lookback], 95))
3. Adaptive normalization:
   - If regime is TREND: use 63-day rolling normalization (signals sticky)
   - If regime is MEAN_REVERT: use 21-day rolling normalization (signals revert quickly)
   - If regime is WHIPSAW: use 5-day rolling normalization (extreme sensitivity)
4. z_score_adaptive = (s_clipped - mean_lookback) / (std_lookback + epsilon)
5. Apply signal decay: weighted average of z_score_adaptive with 0.5x weight on 5-day historical z-score
   (smooths out noise, emphasizes recent regime)
```

**Feature Engineering by Regime:**

| Regime | Feature Creation | Why |
|--------|-----------------|-----|
| TREND | Add lagged momentum (t-1, t-5), rate_of_change ratio | Confirm trend persistence |
| MEAN_REVERT | Add mean deviation + mean deviation SD ratio | Identify extreme dislocations |
| WHIPSAW | Use only tail extremes (|z| > 2.0) + volume confirmation | Filter noise |
| ROTATION | Rank deltas + momentum delta (vs prior day) | Detect momentum shift |

---

### **LAYER 4: Portfolio Construction for Sharpe Maximization**

**Objective Function:**
```
Maximize: Sharpe = (μ_portfolio - r_f) / σ_portfolio

Where:
  μ_portfolio = weighted sum of signal-based returns
  σ_portfolio = volatility of portfolio
  r_f = risk-free rate (~6.5% for India in 2026)
```

**Position Sizing Across Nifty 50:**

1. **Signal Strength Aggregation** (per asset):
   - Combine all active signals for asset i via rank averaging
   - rank_signal_i = mean(rank(signal_1_i), rank(signal_2_i), ..., rank(signal_k_i))

2. **Cross-Sectional Weight Allocation**:
   - If in ROTATION_REGIME: equal-weight top quintile by signal
   - If in TREND_REGIME: weight by signal strength (stronger signal = larger position)
   - If in MEAN_REVERT_REGIME: equal-weight top tertile (less concentration)

3. **Volatility Scaling** (portfolio-level):
   ```
   Target portfolio volatility = 12% annualized
   Position size multiplier = target_vol / realized_vol_21d
   
   Constraint: max position size per asset = 5% (avoid concentration)
               min position size if long = 1%
   ```

4. **Rebalance Frequency**:
   - Trend regime: Weekly (capture sustained moves, reduce costs)
   - Mean reversion: Daily (capture reversals)
   - Whipsaw: Daily (catch extremes)
   - Rotation: Weekly (allow momentum to build)

5. **Exit Rules** (minimize drawdown):
   - Hard stop: position exited if asset declines 8% from entry (tight stop in volatile periods)
   - Trailing stop: position size halved if portfolio drawdown > 12% from peak
   - Regime exit: if regime classification flips, liquidate 50% and reassess

---

## Workflow: Signal Processing Discovery & Deployment

### **STAGE 0: Historical Regime Classification** (Offline)

Analyze past 16+ years (Nifty 50 daily, 2010-2026):
- Compute realized vol, trend indicator, dispersion
- Backfill regime labels for all historical dates
- Document: regime distribution over 16+ years (expected shifts over time, includes 2020 COVID crash, 2022 Fed taper, 2026 current regime)
- Compute signal family returns **by regime** in training period
  - Expected: +2% Sharpe for momentum family in TREND, +0.5% in MEAN_REVERT

### **STAGE 1: Signal Discovery in Training Period** (2010-2021, ~12 years)

**Goal:** Per asset, per regime, find best signals.

**Process:**
1. Classify each training day into regime using historical regime rules
2. For each regime subset:
   - Generate signals from that regime's primary family (e.g., momentum in TREND days)
   - Compute IC (correlation with next 5-day return) within that regime
   - Rank by IC; keep top 3-5 signals per family per regime
3. Output: `signal_performance_by_regime.json`
   ```json
   {
     "TREND": {
       "signals": [
         {"name": "momentum_252d", "ic": 0.15, "sample_size": 650},
         {"name": "ma_crossover_50_200", "ic": 0.12, "sample_size": 650}
       ]
     },
     "MEAN_REVERT": {...}
   }
   ```

### **STAGE 2: Regime-Adaptive Backtesting** (2022-2026 YTD, ~4.25 years)

**Goal:** Validate signals across regimes out-of-sample. No look-ahead bias. Target CAGR ≥ 15%.

**Process:**
1. For each day in backtest period (2022-2026 YTD):
   - Classify day into regime (live regime, NOT training regime)
   - Fetch that regime's active signals (from STAGE 1)
   - Compute today's signal values using data through yesterday
   - Generate position for tomorrow
2. Execute backtest with adaptive exit rules & vol scaling
3. Compute metrics:
   - Overall: Sharpe > 1.0, **CAGR ≥ 15%**, Sortino, max drawdown
   - By regime: return, Sharpe, win rate (understand regime-specific alpha)
4. Output: `backtest_results_regime_adaptive.parquet`

**Comparison backtest (control):**
- Same signals, but ignore regime (static position sizing)
- If regime-adaptive Sharpe >>> control Sharpe, then regime timing is adding value

### **STAGE 3: Signal Ensemble & Blending** (If needed)

If single best signal underperforms:
- Blend signals via **equal-weight rank averaging** across active regimes
- Test 2-3 signal combinations:
  - Momentum + volatility (trend + hedge)
  - Momentum + mean reversion + rotation (three regimes)
  - ML-based blend (Ridge regression on signal ensemble to predict next-day return in backtest period)

### **STAGE 4: Live Paper Portfolio** (2024-Present)

- Deploy best signal(s) on live Nifty 50 data
- Update Excel tracker daily with positions, signal values, PnL
- Monitor regime drift (if regime distribution changes, re-run STAGE 1)

---

## Decision Rules for Iteration (Sharpe Maximization Focus)

**If Sharpe < 0.8 (unacceptable):**
- Check IC by regime: where is signal breaking down?
  - If IC is negative in MEAN_REVERT regime, remove signal from that regime
  - If IC is positive but Sharpe misses, issue is position sizing or exit rules
- Try: reduce transaction costs → increase rebalance frequency → adapt vol scaling target

**If Sharpe > 0.8 but < 1.2 (acceptable but marginal):**
- Add secondary signal for that regime to decorrelate
- Test signal blending: does ensemble Sharpe exceed individual?
- Check: are there regime transitions where you're holding wrong side? Improve regime classification

**If Sharpe > 1.2 (excellent):**
- Document signal performance by regime
- Validate on new asset class (test signal on broader universe or different index)
- Check: is alpha regime-specific or universal? (if regime-specific, Sharpe may decay if regime distribution changes)

**If drawdown < -25% (unacceptable risk):**
- Problem is likely regime WHIPSAW (signal doesn't adapt)
- Solution: tighter vol scaling target (8% instead of 12%), or reduce position size in high-vol regimes

---

## Execution Roadmap

1. **Week 1:** Fetch 16+ years of Nifty 50 daily data (2010-2026 YTD); classify into regimes (STAGE 0)
2. **Week 2:** Generate signals by regime on training period (2010-2021); compute IC by regime (STAGE 1)
3. **Week 3:** Run backtest with regime-adaptive logic on OOS period (2022-2026 YTD); validate CAGR ≥ 15% & Sharpe (STAGE 2)
4. **Week 4:** If needed, blend signals or refine regime rules; re-test (STAGE 3)
5. **Week 5+:** Deploy live paper portfolio, monitor regime drift (STAGE 4)

---

## Key Differences from Standard Approach

| Standard | Regime-Aware (This Approach) |
|----------|-----|
| Single signal family per asset | Multiple signal families, active by regime |
| Static position sizing | Dynamic vol scaling + regime adjustment |
| Optimize metrics on backtest | Optimize metrics by regime, then validate across regimes |
| Signals evaluated globally | Signals evaluated within relevant regime (IC by regime) |
| No regime classification | Regime classification drives signal selection |
| IC/Sharpe misalignment common | IC strong in regime → Sharpe stronger (regime matching) |

---

## Success Metrics

- **Primary (Sharpe):** > 1.0 (long-only, Nifty 50)
- **Primary (CAGR):** ≥ 15% annualized (2022-present validation period)
- **Secondary (Sortino):** > 1.5
- **Secondary (Max Drawdown):** > -20%
- **Secondary (Stability):** Sharpe remains consistent across regimes (no degradation in specific regimes)
- **Secondary (Decorrelation):** Portfolio beta to Nifty 50 index < 0.7 (alpha, not beta)

