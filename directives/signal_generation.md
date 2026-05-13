# Signal Generation — SOP

## Philosophy
Signals must be interpretable. Every signal should have a clear economic or behavioral rationale.
No black-box ML. Signals are evaluated in the training period only — no look-ahead into backtest period.

## Signal Taxonomy

### 1. Momentum Signals
**Economic rationale**: Trend-following; underreaction to news; institutional herding; carry trades (FX).

| Signal | Description | Works best for |
|--------|-------------|----------------|
| `momentum(lookback)` | Price return over N periods | Equities, ETFs, Crypto |
| `rsi(period)` | RSI used as trend (>50 = bullish) | All asset classes |
| `macd_signal(fast, slow, signal)` | MACD minus signal line | Equities, ETFs |
| `rate_of_change(n)` | % price change over N periods | All |
| `price_vs_ma(window)` | Price / N-day MA - 1 | All |
| `ma_crossover(fast, slow)` | Fast MA / Slow MA - 1 | All |

### 2. Mean Reversion Signals
**Economic rationale**: Overreaction to news; market microstructure (bid-ask bounce); pairs/statistical arbitrage.

| Signal | Description | Works best for |
|--------|-------------|----------------|
| `z_score(window)` | Deviation from rolling mean (sign inverted → fade) | All |
| `bollinger_pct_b(window, num_std)` | Position within Bollinger Bands (< 0.2 → buy) | Equities, FX |
| `rsi_mean_reversion(period)` | RSI < 30 → buy, > 70 → sell | Equities, ETFs |

### 3. Volume / Microstructure Signals
**Economic rationale**: Volume confirms price moves; OBV divergence signals smart money.
**Skip for FX** (no volume reported).

| Signal | Description | Works best for |
|--------|-------------|----------------|
| `volume_ratio(window)` | Volume / N-day avg volume | Equities, ETFs, Crypto |
| `obv_momentum(lookback)` | OBV trend over N periods | Equities, ETFs |
| `price_volume_trend()` | Cumulative PVT momentum | Equities |
| `price_vs_vwap()` | Price relative to same-session VWAP | Intraday equities, ETFs, crypto |
| `vwap_reversion()` | Fade deviations from same-session VWAP | Intraday equities, ETFs, crypto |

### 4. Volatility / Regime Signals
**Economic rationale**: Vol clustering; low-vol anomaly; regime-dependent signal effectiveness.

| Signal | Description | Works best for |
|--------|-------------|----------------|
| `realized_vol(window)` | Rolling annualized vol (inverse → low vol outperforms) | All |
| `vol_ratio(short, long)` | Vol expansion indicator | All |
| `atr_normalized(period)` | ATR as % of price (regime filter) | All |

### 5. Cross-Sectional Signals (multi-asset only)
**Economic rationale**: Relative value; sector rotation; momentum vs mean reversion across assets.
**Requires minimum 3 assets in universe.**

| Signal | Description | Works best for |
|--------|-------------|----------------|
| `cross_sectional_momentum(lookback)` | Rank by return, long top quintile | Equity universe |
| `cross_sectional_mean_reversion(lookback)` | Inverse rank, fade prior winners | FX basket |

## ML Feature Notes (shared pipeline)
The shared ML signal generator currently uses a compact equity feature set built from this taxonomy:
- Baseline Ridge features: `mom1m`, `mom3m`, `mom6m`, `mom12m`, `vol_21d`, `vol_63d`, `rsi_14`, `price_to_200ma`
- Optional equity features: `mom1w`, `pct_from_52wk_high`, `vol_ratio_21d`, `obv_mom_63d`, `idio_mom6m`
- Mean-reversion additions implemented 2026-03-27:
  - `rsi_mean_reversion_14`
  - `cross_sectional_mean_reversion_21`
- For Nifty research, prefer a compact Ridge core plus at most one compact mean-reversion family or sleeve.

## Default Parameter Grid
```python
SIGNAL_GRID = {
    "momentum":               {"lookback": [5, 10, 21, 63, 126, 252]},
    "rsi":                    {"period": [7, 14, 21]},
    "macd_signal":            {"fast": [8, 12], "slow": [21, 26], "signal": [9]},
    "z_score":                {"window": [10, 20, 60]},
    "bollinger_pct_b":        {"window": [20], "num_std": [1.5, 2.0, 2.5]},
    "ma_crossover":           {"fast": [5, 10, 20], "slow": [50, 100, 200]},
    "rsi_mean_reversion":     {"period": [7, 14]},
    "volume_ratio":           {"window": [5, 10, 20]},
    "vol_ratio":              {"short": [5, 10], "long": [21, 63]},
    "realized_vol":           {"window": [21, 63]},
    "price_vs_ma":            {"window": [50, 100, 200]},
    "rate_of_change":         {"n": [5, 10, 21, 63]},
    "obv_momentum":           {"lookback": [10, 21, 63]},
}
```
This generates approximately 60-80 signal combinations per asset. For a universe of 5 assets, expect ~300-400 signal columns.

## Signal Normalization
All raw signals are z-scored within a rolling 252-day window before screening:
`signal_z = (signal - signal.rolling(252).mean()) / signal.rolling(252).std()`

This makes IC values comparable across different signal scales.

## Asset-Class Signal Filtering
```
FX assets:    SKIP volume_ratio, obv_momentum, price_volume_trend
              USE  momentum, rsi, z_score, bollinger_pct_b, ma_crossover, realized_vol
Crypto:       USE  all signals (volume is available)
              NOTE realized_vol uses 365-day annualization
Equities/ETF: USE  all signals
Intraday VWAP: USE  only on intraday bars; skip on daily/weekly data
```

## IC Screening (done in screen_signals.py)
- **IC (Information Coefficient)**: Spearman rank correlation between signal at T and forward return at T+N
- **ICIR**: IC / std(IC) — measures signal consistency (prefer > 0.2)
- **Forward horizon N**: Default 5 days. Can try 1, 5, 10, 21 days.
- **Hit rate**: % of days where signal direction matches forward return sign

## Handling Iteration Parameter Changes
When the agent decides to expand the parameter grid (iteration action):
- Run `generate_signals.py` with a modified `--signal-overrides` JSON argument
- Example: `--signal-overrides '{"momentum": {"lookback": [1, 2, 3, 504]}}'`
- The overrides merge with (and override) the default grid
- New run gets new `run_id` (e.g., `run_002`)

## Updating This Directive
When you discover that a signal consistently fails for a specific asset class, or a parameter range proves useless, document it here under a "Known Ineffective Combinations" section.
