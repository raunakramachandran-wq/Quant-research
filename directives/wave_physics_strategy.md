# Wave & Sound Physics Strategy — SOP

## Purpose

Research a challenger strategy on Nifty 50 that treats stock price series as physical wave phenomena:

- **Option A — Fourier decomposition**: Identify the dominant oscillation cycles in each stock's return series and measure how clean (low spectral entropy) those cycles are
- **Option B — Hilbert transform**: Extract instantaneous amplitude and phase of each stock's "wave" and measure its phase coherence with the broad market
- **Option C — Wave interference portfolio**: Select stocks whose current phases are maximally spread (constructive interference), avoiding portfolios where all stocks crash together at the same wave phase

This is an isolated challenger workflow. Do not modify or overwrite champion, decoded, hybrid, or TPI outputs.

---

## Physics Analogy

| Sound physics concept | Market interpretation |
|----------------------|----------------------|
| Frequency / period | Dominant oscillation cycle of a stock's returns |
| Amplitude | Intensity (volatility envelope) of the current oscillation |
| Phase | Where in the cycle the stock sits right now |
| Spectral entropy | How "noisy" vs "tonal" the stock's dynamics are |
| Phase synchrony | Whether all stocks are at the same phase (crowding risk) |
| Constructive interference | Portfolio of stocks at different phases — they don't all fall together |
| Resonance | Dates where a stock's dominant cycle has elevated vol — avoid |

---

## Scripts

| Script | Purpose |
|--------|---------|
| `execution/utils/wave_physics.py` | Core helpers: FFT, Hilbert, phase coherence, phase-diversity selection |
| `execution/build_wave_physics_features.py` | Build FFT + Hilbert features per asset per rebalance date |
| `execution/score_wave_physics_strategy.py` | Combine features into cross-sectional score + output phase matrix |
| `execution/run_wave_physics_backtest.py` | Backtest with phase-diversity portfolio construction |

Shared infrastructure reused without modification:
- `execution/utils/topology_physics_info.py` — `load_price_panel`
- `execution/run_portfolio_backtest.py` — backtest engine, benchmark filter, drawdown stop, metrics
- `execution/generate_score_paper_portfolio.py` — paper portfolio reporting

---

## Feature Definitions

### Asset-level (per stock, per rolling window)

| Feature | Source | Interpretation |
|---------|--------|----------------|
| `spectral_entropy` | FFT | Normalized Shannon entropy of power spectrum. 0 = one clean cycle; 1 = white noise |
| `spectral_power_ratio` | FFT | Fraction of total power in the top-3 dominant cycles |
| `dominant_period` | FFT | Period (in days) of the strongest frequency component |
| `dominant_phase_fft` | FFT | Phase angle of the dominant frequency |
| `instantaneous_amplitude` | Hilbert | Envelope of return series at latest observation |
| `instantaneous_phase` | Hilbert | Current phase angle in [−π, π] |
| `rising_phase` | Hilbert | cos(phase): positive = rising half of cycle |
| `amplitude_trend` | Hilbert | (current amplitude − mean amplitude) / mean amplitude |
| `phase_coherence_market` | Hilbert | Mean resultant vector length of phase differences vs market; [0,1] |
| `phase_lead_lag` | Hilbert | Mean phase difference vs market; positive = stock leads |
| `regime` | Market aggregation | Inherited from market-level regime label |

### Market-level (per date)

| Feature | Interpretation |
|---------|----------------|
| `wave_phase_synchrony` | Kuramoto order parameter across all asset phases; 1 = fully in sync (crowding risk) |
| `wave_market_spectral_entropy` | Mean spectral entropy across assets; high = market-wide noise |
| `wave_mean_rising_phase` | Mean cos(phase) across assets; positive = market generally rising |

### Regime labels

| Label | Condition | Implication |
|-------|-----------|-------------|
| `SYNCHRONIZED_RISING` | sync > 0.55 AND mean_rising > 0.1 | Trend; boost rising-phase signal |
| `SYNCHRONIZED_FALLING` | sync > 0.55 AND mean_rising ≤ 0.1 | Crowded drawdown; use trend filter |
| `DIVERGING` | sync < 0.30 | Stocks decoupled; reward phase-coherent names |
| `NOISY` | market entropy > 0.85 | Cycles unreliable; halve all scores |
| `NEUTRAL` | everything else | Standard weights apply |

---

## Score Construction (v1)

```
base_score =
  0.35 * spectral_clarity_z      # (1 - spectral_entropy_z): clean cycles score higher
  0.30 * rising_phase_z          # stocks in the rising half of their dominant cycle
  0.20 * spectral_power_ratio_z  # stronger cycle dominance = more predictable
  0.15 * amplitude_trend_z       # rising envelope = building wave

Regime overlays:
  SYNCHRONIZED_RISING  → +0.15 * rising_phase_z (trust the phase signal more)
  NOISY                → score × 0.5 (penalise all — no reliable cycles)
  DIVERGING            → +0.10 * phase_coherence_market_z (reward market-coherent names)
```

All z-scores are computed cross-sectionally (per date, across assets).

---

## Portfolio Construction (Option C — Wave Interference)

On each rebalance date:
1. Pre-filter to the top `prefilter_k` candidates by wave score (default: 3 × top_n)
2. Greedy phase-diversity selection from those candidates:
   - Pick the highest-score candidate first
   - Each subsequent pick maximises: `(1 − w) × score_rank + w × phase_diversity`
   - `phase_diversity` = mean angular distance (in [0,1]) from already-selected phases
   - Default `w = 0.5` (balanced between score quality and phase spread)
3. Hold the selected top-n equal-weight

This avoids portfolios where all stocks are at the same wave phase — analogous to selecting waves that won't all arrive at the same trough simultaneously.

---

## Standard Run

### 1. Fetch data
```bash
uv run --with-requirements requirements.txt \
  execution/fetch_data.py \
  --assets "ADANIENT.NS,ADANIPORTS.NS,APOLLOHOSP.NS,ASIANPAINT.NS,AXISBANK.NS,BAJAJ-AUTO.NS,BAJFINANCE.NS,BAJAJFINSV.NS,BEL.NS,BPCL.NS,BHARTIARTL.NS,BRITANNIA.NS,CIPLA.NS,COALINDIA.NS,DIVISLAB.NS,DRREDDY.NS,EICHERMOT.NS,GRASIM.NS,HCLTECH.NS,HDFCBANK.NS,HDFCLIFE.NS,HEROMOTOCO.NS,HINDALCO.NS,HINDUNILVR.NS,ICICIBANK.NS,INDUSINDBK.NS,INFY.NS,ITC.NS,JSWSTEEL.NS,KOTAKBANK.NS,LT.NS,M&M.NS,MARUTI.NS,NESTLEIND.NS,NTPC.NS,ONGC.NS,POWERGRID.NS,RELIANCE.NS,SBILIFE.NS,SBIN.NS,SHRIRAMFIN.NS,SUNPHARMA.NS,TATACONSUM.NS,TATAMOTORS.NS,TATASTEEL.NS,TCS.NS,TECHM.NS,TITAN.NS,ULTRACEMCO.NS,WIPRO.NS,^NSEI,GOLDBEES.NS" \
  --start 2010-01-01 \
  --end 2026-04-27 \
  --interval day \
  --output .tmp/data/
```
(Skip if data is already cached from another Nifty 50 run.)

### 2. Build features
```bash
uv run --with-requirements requirements.txt \
  execution/build_wave_physics_features.py \
  --data-dir .tmp/data/ \
  --assets "ADANIENT.NS,ADANIPORTS.NS,APOLLOHOSP.NS,ASIANPAINT.NS,AXISBANK.NS,BAJAJ-AUTO.NS,BAJFINANCE.NS,BAJAJFINSV.NS,BEL.NS,BPCL.NS,BHARTIARTL.NS,BRITANNIA.NS,CIPLA.NS,COALINDIA.NS,DIVISLAB.NS,DRREDDY.NS,EICHERMOT.NS,GRASIM.NS,HCLTECH.NS,HDFCBANK.NS,HDFCLIFE.NS,HEROMOTOCO.NS,HINDALCO.NS,HINDUNILVR.NS,ICICIBANK.NS,INDUSINDBK.NS,INFY.NS,ITC.NS,JSWSTEEL.NS,KOTAKBANK.NS,LT.NS,M&M.NS,MARUTI.NS,NESTLEIND.NS,NTPC.NS,ONGC.NS,POWERGRID.NS,RELIANCE.NS,SBILIFE.NS,SBIN.NS,SHRIRAMFIN.NS,SUNPHARMA.NS,TATACONSUM.NS,TATAMOTORS.NS,TATASTEEL.NS,TCS.NS,TECHM.NS,TITAN.NS,ULTRACEMCO.NS,WIPRO.NS" \
  --start 2010-01-01 \
  --end 2026-04-27 \
  --window 126 \
  --min-assets 10 \
  --feature-frequency weekly \
  --min-period 5 \
  --max-period 63 \
  --run-id wave_nifty50_v1 \
  --output .tmp/wave_physics/
```

### 3. Build scores
```bash
uv run --with-requirements requirements.txt \
  execution/score_wave_physics_strategy.py \
  --asset-features-file .tmp/wave_physics/wave_asset_features_wave_nifty50_v1.parquet \
  --run-id wave_nifty50_v1 \
  --output .tmp/wave_physics/
```

### 4. Backtest
```bash
uv run --with-requirements requirements.txt \
  execution/run_wave_physics_backtest.py \
  --data-dir .tmp/data/ \
  --assets "ADANIENT.NS,ADANIPORTS.NS,APOLLOHOSP.NS,ASIANPAINT.NS,AXISBANK.NS,BAJAJ-AUTO.NS,BAJFINANCE.NS,BAJAJFINSV.NS,BEL.NS,BPCL.NS,BHARTIARTL.NS,BRITANNIA.NS,CIPLA.NS,COALINDIA.NS,DIVISLAB.NS,DRREDDY.NS,EICHERMOT.NS,GRASIM.NS,HCLTECH.NS,HDFCBANK.NS,HDFCLIFE.NS,HEROMOTOCO.NS,HINDALCO.NS,HINDUNILVR.NS,ICICIBANK.NS,INDUSINDBK.NS,INFY.NS,ITC.NS,JSWSTEEL.NS,KOTAKBANK.NS,LT.NS,M&M.NS,MARUTI.NS,NESTLEIND.NS,NTPC.NS,ONGC.NS,POWERGRID.NS,RELIANCE.NS,SBILIFE.NS,SBIN.NS,SHRIRAMFIN.NS,SUNPHARMA.NS,TATACONSUM.NS,TATAMOTORS.NS,TATASTEEL.NS,TCS.NS,TECHM.NS,TITAN.NS,ULTRACEMCO.NS,WIPRO.NS" \
  --benchmark ^NSEI \
  --score-file .tmp/wave_physics/wave_scores_wave_nifty50_v1.parquet \
  --phase-file .tmp/wave_physics/wave_phases_wave_nifty50_v1.parquet \
  --backtest-start 2020-01-01 \
  --backtest-end 2026-04-27 \
  --top-n 15 \
  --prefilter-k 0 \
  --diversity-weight 0.5 \
  --rebalance-frequency weekly \
  --transaction-cost-bps 30 \
  --drawdown-stop 0.15 \
  --drawdown-recovery 0.08 \
  --benchmark-trend-filter \
  --benchmark-ma-window 200 \
  --cash-alternative GOLDBEES.NS \
  --risk-free-rate 0.06 \
  --run-id wave_nifty50_v1 \
  --output .tmp/backtests/
```

---

## Evaluation

Always compare against:
1. **Nifty 50 champion** (Ridge 50% + 6m momentum 50%, GOLDBEES risk-off, monthly rebalance)
2. **TPI v2** (topology/physics/info challenger, weekly rebalance)
3. **Baseline hybrid** (70% champion + 30% decoded, weekly rebalance)

Matched out-of-sample window: `2020-01-01` to current date.

Target thresholds (challenger bar):
- CAGR ≥ 20%
- Sharpe ≥ 1.0
- Max Drawdown ≤ −20%

---

## Iteration Guidance

### If CAGR < 15% or Sharpe < 0.7

- Check spectral entropy distribution: if most assets have entropy > 0.8, cycles may not exist at this frequency band — try wider `max_period` (e.g. 126 days)
- Try `--diversity-weight 0.0` to see if the spectral score alone has edge (disable phase diversity)
- Check regime distribution: if > 70% of dates are NEUTRAL, phase synchrony thresholds may need recalibration for the target market

### If score has edge but drawdown is high

- Tighten `--drawdown-stop 0.12`
- Reduce `--top-n 10` (more concentrated, faster to exit laggards)
- Check if `SYNCHRONIZED_FALLING` regimes are being handled — the 200-day MA filter should trigger

### If drawdown is fine but CAGR is low

- Try `--diversity-weight 0.3` (more score-driven, less phase diversity)
- Try `--max-period 42` (shorter cycles, faster-moving signals)
- Try `--window 63` (half-year window instead of full-year)

### If strategy shows edge, next steps

1. Test `--diversity-weight` from 0.0 to 1.0 in 0.1 steps to find optimal blend
2. Try `max_period=42` vs `max_period=126` to find the most predictable cycle band
3. Blend with the champion: `execute/optimize_weighted_strategy.py` across wave + champion score files
4. Add a paper portfolio: `execution/generate_score_paper_portfolio.py`
5. Apply to other universes with the same scripts — only tickers, benchmark, cash-alt, and risk-free rate change. See S&P 500 run below.

---

## Current Results

### Wave Physics v1 (run 2026-04-27)
- Out-of-sample window: `2020-01-01` to `2026-04-23`
- `wave_nifty50_v1`: CAGR `25.14%`, Sharpe `1.063`, MaxDD `-15.08%`, Sortino `1.275`, Calmar `1.667`

**Interpretation:**
- Passes challenger thresholds (CAGR ≥ 20%, Sharpe ≥ 1.0, MaxDD ≤ -20%)
- Competitive with TPI v2 (25.54%, 1.13, -14.83%) — same tier
- Currently stopped out since 2026-03-23 (drawdown -22.1%) + benchmark below 200MA → GOLDBEES

**Regime distribution (2010–2026):**
- NEUTRAL: 391 dates (47%)
- DIVERGING: 213 dates (26%)
- SYNCHRONIZED_FALLING: 126 dates (15%)
- SYNCHRONIZED_RISING: 95 dates (12%)

### Self-annealing: entropy calibration (2026-04-27)
Spectral entropy on daily Nifty 50 returns concentrates tightly around 0.88 (std 0.034, 99th pct = 0.898).
An absolute NOISY threshold of 0.85 caught 100% of all dates.
Fix: removed the absolute entropy threshold from `wave_regime_label`. Regime classification now uses only phase synchrony. Spectral entropy remains as `spectral_clarity_z` in the score formula, where cross-sectional z-scoring correctly differentiates stocks on a given date.

---

## Guardrails

- No look-ahead: features at close of day `T` drive positions from `T+1`
- Do not tune score weights or regime thresholds directly on backtest Sharpe
- Do not overwrite champion, decoded, hybrid, or TPI outputs
- Compare to plain cross-sectional momentum before claiming wave physics adds value
- FFT on non-stationary data is inherently noisy — `spectral_entropy` is the safeguard: high-entropy stocks are down-weighted automatically
- Hilbert transform edge effects at the end of the window can distort `instantaneous_phase` — the 126-day window mitigates this but treat phase near window boundaries with caution

---

## Known Constraints

- `scipy` is required for `hilbert()` — already in `requirements.txt`
- FFT requires at least ~3× the longest cycle period to reliably detect it: with `max_period=63`, the 126-day window is the minimum recommended
- Nifty 50 stocks with sparse early data (HDFCLIFE.NS, SBILIFE.NS, BEL.NS) will produce NaN features until they have enough history — handled by the 90% non-NaN filter
- Phase synchrony (Kuramoto parameter) is sensitive to the number of assets; keep `min-assets ≥ 10`
- Absolute spectral entropy thresholds are unreliable across markets (entropy concentrates near 0.88 on daily data). Never use absolute entropy in regime classification; only use it cross-sectionally inside the score.

---

## S&P 500 Extension

All scripts are reused unchanged. Only assets, benchmark, cash-alt, risk-free rate, and run-id differ.

Universe: top 50 S&P 500 stocks by market cap (Yahoo Finance tickers)
Benchmark: `^GSPC`
Cash alternative: `GLD` (SPDR Gold ETF — US equivalent of GOLDBEES)
Risk-free rate: `0.04` (4%, reflects 2020–2026 US T-bill environment)
Run-id: `wave_sp500_v1`
Backtest window: `2020-01-01` to `2026-04-27`

### S&P 500 Standard Run

#### 1. Fetch data
```bash
uv run --with-requirements requirements.txt \
  execution/fetch_data.py \
  --assets "AAPL,MSFT,NVDA,AMZN,GOOGL,META,BRK-B,LLY,AVGO,TSLA,JPM,WMT,UNH,XOM,V,MA,ORCL,COST,HD,NFLX,PG,JNJ,BAC,KO,ABBV,CVX,CRM,AMD,TMO,MRK,PEP,ACN,CSCO,LIN,ADBE,TXN,MCD,PM,NKE,DHR,QCOM,NEE,CAT,AMGN,HON,GE,LOW,SPGI,ISRG,IBM,^GSPC,GLD" \
  --start 2010-01-01 \
  --end 2026-04-27 \
  --interval day \
  --output .tmp/data/
```

#### 2. Build features
```bash
uv run --with-requirements requirements.txt \
  execution/build_wave_physics_features.py \
  --data-dir .tmp/data/ \
  --assets "AAPL,MSFT,NVDA,AMZN,GOOGL,META,BRK-B,LLY,AVGO,TSLA,JPM,WMT,UNH,XOM,V,MA,ORCL,COST,HD,NFLX,PG,JNJ,BAC,KO,ABBV,CVX,CRM,AMD,TMO,MRK,PEP,ACN,CSCO,LIN,ADBE,TXN,MCD,PM,NKE,DHR,QCOM,NEE,CAT,AMGN,HON,GE,LOW,SPGI,ISRG,IBM" \
  --start 2010-01-01 \
  --end 2026-04-27 \
  --window 126 \
  --min-assets 10 \
  --feature-frequency weekly \
  --min-period 5 \
  --max-period 63 \
  --run-id wave_sp500_v1 \
  --output .tmp/wave_physics/
```

#### 3. Build scores
```bash
uv run --with-requirements requirements.txt \
  execution/score_wave_physics_strategy.py \
  --asset-features-file .tmp/wave_physics/wave_asset_features_wave_sp500_v1.parquet \
  --run-id wave_sp500_v1 \
  --output .tmp/wave_physics/
```

#### 4. Backtest
```bash
uv run --with-requirements requirements.txt \
  execution/run_wave_physics_backtest.py \
  --data-dir .tmp/data/ \
  --assets "AAPL,MSFT,NVDA,AMZN,GOOGL,META,BRK-B,LLY,AVGO,TSLA,JPM,WMT,UNH,XOM,V,MA,ORCL,COST,HD,NFLX,PG,JNJ,BAC,KO,ABBV,CVX,CRM,AMD,TMO,MRK,PEP,ACN,CSCO,LIN,ADBE,TXN,MCD,PM,NKE,DHR,QCOM,NEE,CAT,AMGN,HON,GE,LOW,SPGI,ISRG,IBM" \
  --benchmark ^GSPC \
  --score-file .tmp/wave_physics/wave_scores_wave_sp500_v1.parquet \
  --phase-file .tmp/wave_physics/wave_phases_wave_sp500_v1.parquet \
  --backtest-start 2020-01-01 \
  --backtest-end 2026-04-27 \
  --top-n 15 \
  --prefilter-k 0 \
  --diversity-weight 0.5 \
  --rebalance-frequency weekly \
  --transaction-cost-bps 30 \
  --drawdown-stop 0.15 \
  --drawdown-recovery 0.08 \
  --benchmark-trend-filter \
  --benchmark-ma-window 200 \
  --cash-alternative GLD \
  --risk-free-rate 0.04 \
  --run-id wave_sp500_v1 \
  --output .tmp/backtests/
```

### S&P 500 Calibration Notes

- Entropy calibration: same issue expected — expect entropy near 0.88 regardless of threshold. Cross-sectional z-scoring handles this. No changes to code needed.
- Regime thresholds (sync > 0.55 / < 0.30) were calibrated on Nifty 50. They should transfer reasonably but check regime distribution: if > 70% NEUTRAL, reconsider thresholds.
- US market is more liquid and efficient — cycles may be shorter or weaker. If results disappoint, first try `--max-period 42` (shorter cycles, 3–8 week band).
- GLD as risk-off: correlates ~0 to equities in most regimes, slightly positive in crisis. Acceptable substitute for a bond ETF; could also try IEF (7–10yr Treasuries) if GLD shows positive beta in drawdowns.

### S&P 500 Results

**Wave Physics v1 — S&P 500 (run 2026-04-27)**
- Out-of-sample window: `2020-01-01` to `2026-04-27`
- `wave_sp500_v1`: CAGR `26.30%`, Sharpe `1.282`, MaxDD `-18.32%`, Sortino `1.641`, Calmar `1.436`
- Passes challenger thresholds (CAGR ≥ 20%, Sharpe ≥ 1.0, MaxDD ≤ -20%)

**Calendar year returns vs S&P 500:**
| Year | Portfolio | S&P 500 | Alpha |
|------|-----------|---------|-------|
| 2020 | +27.9%    | +15.3%  | +12.6% |
| 2021 | +44.6%    | +28.8%  | +15.8% |
| 2022 | −15.0%    | −20.0%  | +5.0%  |
| 2023 | +38.5%    | +24.7%  | +13.8% |
| 2024 | +51.5%    | +24.0%  | +27.5% |
| 2025 | +26.4%    | +16.6%  | +9.8%  |
| 2026 | +4.0%     | +4.5%   | −0.5%  |

Positive alpha every full calendar year (2020–2025). Strategy outperformed even in the 2022 bear year.

**Regime distribution (2010–2026):**
- NEUTRAL: 307 dates (37%)
- SYNCHRONIZED_FALLING: 192 dates (23%)
- DIVERGING: 165 dates (20%)
- SYNCHRONIZED_RISING: 161 dates (20%)

Note: US large caps are more synchronized than Nifty 50 (43% SYNCHRONIZED vs 27%). Regime thresholds calibrated on Nifty 50 transferred cleanly with no adjustment needed.

**Risk-off log (key periods):**
- Mar–Jun 2020 (COVID crash): benchmark below 200MA → GLD
- Jan 2022–Feb 2023 (rate hike bear market): benchmark below 200MA → GLD; drawdown stop triggered May 2022, lifted Feb 2023
- Oct 2023: brief dip below 200MA, 2 weeks in GLD
- Mar–May 2025 (tariff shock): benchmark below 200MA → GLD
- Mar–Apr 2026: benchmark below 200MA → GLD
