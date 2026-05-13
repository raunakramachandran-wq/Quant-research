# Nifty 50 Quant Research — SOP

## Objective
Build a long-only equity strategy on Nifty 50 stocks that beats the Nifty index with:
- **Target CAGR**: ≥ 20%
- **Max Drawdown**: ≤ 20%
- **Benchmark**: Nifty 50 (^NSEI)

## Parameters
| Parameter | Value |
|-----------|-------|
| Universe | 50 current Nifty 50 constituents |
| Benchmark | ^NSEI (Yahoo Finance ticker) |
| Train period | 2010-01-01 → 2019-12-31 |
| Backtest period | 2020-01-01 → 2026-03-30 |
| Mode | Long only |
| Transaction costs | 30 bps round-trip (NSE: STT + brokerage) |
| Risk-free rate | 6% (Indian 10-year bond) |
| Rebalance | Monthly for champion; weekly for decoded, hybrid, and TPI challengers |

## Nifty 50 Tickers (Yahoo Finance .NS format)
```
ADANIENT.NS,ADANIPORTS.NS,APOLLOHOSP.NS,ASIANPAINT.NS,AXISBANK.NS,
BAJAJ-AUTO.NS,BAJFINANCE.NS,BAJAJFINSV.NS,BEL.NS,BPCL.NS,
BHARTIARTL.NS,BRITANNIA.NS,CIPLA.NS,COALINDIA.NS,DIVISLAB.NS,
DRREDDY.NS,EICHERMOT.NS,GRASIM.NS,HCLTECH.NS,HDFCBANK.NS,
HDFCLIFE.NS,HEROMOTOCO.NS,HINDALCO.NS,HINDUNILVR.NS,ICICIBANK.NS,
INDUSINDBK.NS,INFY.NS,ITC.NS,JSWSTEEL.NS,KOTAKBANK.NS,
LT.NS,M&M.NS,MARUTI.NS,NESTLEIND.NS,NTPC.NS,
ONGC.NS,POWERGRID.NS,RELIANCE.NS,SBILIFE.NS,SBIN.NS,
SHRIRAMFIN.NS,SUNPHARMA.NS,TATACONSUM.NS,TATAMOTORS.NS,TATASTEEL.NS,
TCS.NS,TECHM.NS,TITAN.NS,ULTRACEMCO.NS,WIPRO.NS
```
**Note**: HDFCLIFE.NS and SBILIFE.NS listed ~2017; BEL.NS added to Nifty recently.
Data before listing dates will be NaN — handled by the portfolio backtester.
**Survivorship bias**: Using current constituents only. Pre-2020 backtest performance
may be overstated. Out-of-sample (2020-2026) results are more reliable.

## Running the Pipeline (2026+)

The Nifty 50 strategy now runs via the shared modular orchestrator. Use this instead of the individual steps below for production runs:

```bash
uv run --with-requirements requirements.txt --with scikit-learn \
  execution/run_pipeline.py \
  --universe nifty50 \
  --email --recipient raunakramachandran@gmail.com
```

Universe config: `universes/nifty50.py`. The individual steps below are retained for reference and one-off research.

### Advanced Research Extensions (implemented 2026-03-27)
The shared pipeline now supports the current Nifty research workflow directly:

```bash
uv run --with-requirements requirements.txt --with scikit-learn \
  execution/run_pipeline.py \
  --universe nifty50 \
  --model-type ridge \
  --alpha-grid 0.3,1,3,10 \
  --retrain-grid 1,3,6 \
  --time-decay-half-life-months 24 \
  --extra-ridge-features idio_mom6m,rsi_mean_reversion_14,cross_sectional_mean_reversion_21
```

New pipeline flags relevant to Nifty research:
- `--model-type {ridge,hgbr}` for linear vs non-linear challengers
- `--alpha-grid` and `--retrain-grid` for past-only walk-forward tuning
- `--time-decay-half-life-months` for recency weighting
- `--label-horizon-days` to compare 21d vs 42d targets
- `--blend-mode {rank,zscore}` plus `--blend-weights` or `--mr-sleeve-weight`
- `--extra-ridge-features` to override the optional feature allowlist

Defaults remain backward compatible: omitting these flags reproduces the legacy 8-feature Ridge workflow.

## Execution Flow

### Step 1: Fetch Data
```bash
./run.sh execution/fetch_data.py \
  --assets "[ALL 50 TICKERS + ^NSEI]" \
  --start 2010-01-01 \
  --end 2026-03-14 \
  --interval day \
  --output .tmp/data/
```
- Some tickers may fail (ticker name changes, suspensions) — continue with others
- ^NSEI is the benchmark (Nifty 50 index)

### Step 2: Portfolio Backtest (Iteration 1)
Try the composite signal (momentum + MA trend + RSI) with top-15 stocks:
```bash
./run.sh execution/run_portfolio_backtest.py \
  --data-dir .tmp/data/ \
  --assets "[ALL 50 TICKERS]" \
  --backtest-start 2020-01-01 \
  --backtest-end 2026-03-14 \
  --signal composite \
  --top-n 15 \
  --rebalance-frequency monthly \
  --transaction-cost-bps 30 \
  --drawdown-stop 0.15 \
  --benchmark ^NSEI \
  --run-id nifty50_001 \
  --output .tmp/backtests/
```

### Step 3: Iteration Strategy
If targets not met (CAGR < 20% or MaxDD > 20%), try these levers in order:

| Iteration | Change | Rationale |
|-----------|--------|-----------|
| 2 | Reduce top-n from 15 to 10 | More concentrated = higher return potential |
| 3 | Switch to pure momentum signal | Momentum strongest in Indian markets |
| 4 | Increase drawdown-stop to 0.18 | Less protective = more time in market |
| 5 | Add signal_score weighting | Overweight strongest momentum stocks |
| 6 | Change rebalance to quarterly | Less friction, let winners run |

### Step 4: Report Best Result
Always report the best CAGR/MaxDD result regardless of whether targets are met.

## Known Constraints
- M&M.NS: ticker with ampersand — yfinance should handle but check if fetch fails
- BAJAJ-AUTO.NS: hyphen in ticker — yfinance handles via .NS suffix
- SHRIRAMFIN.NS: formerly Shriram Transport, ticker changed — data from ~2022
- HDFCBANK.NS: HDFC-HDFC Bank merger completed July 2023 — price continuity maintained
- COVID crash March 2020: Nifty fell 38% in 6 weeks. Drawdown stop at 15% will trigger.
  After stop, re-entry should happen at drawdown recovery < 8%. This will miss the
  March-June 2020 recovery but protects capital during crash.

## Target Thresholds
```json
{
  "min_cagr": 0.20,
  "max_drawdown": -0.20,
  "min_sharpe": 1.0,
  "benchmark": "^NSEI"
}
```

## Winning Strategy — Run nifty50_ridge_gold
**Signal**: 50% Ridge ML signal + 50% 6-month momentum (rank-based ensemble)
  - Ridge features: mom1m, mom3m, mom6m, mom12m, vol_21d, vol_63d, rsi_14, price_to_200ma
  - Walk-forward training: expanding window, retrain every 6 months
  - 6m momentum: `prices.shift(21).pct_change(105)` (t-126 to t-21)
**Filter**: Nifty 200-day MA trend filter — move to GOLDBEES.NS (gold ETF) when ^NSEI < 200d MA
**Portfolio**: Top-15 stocks equity (or 100% gold during risk-off), equal-weighted, monthly rebalance
**Costs**: 30bps round-trip (applies on equity↔gold rotation too)
**Results**: CAGR 34.78%, MaxDD -15.49%, Sharpe 1.44, Calmar 2.25, Alpha 22.30%, IR 1.10

```bash
# Step 1: Generate Ridge ML signals (only needed once or when data is refreshed)
python execution/generate_ml_signals.py \
  --data-dir .tmp/data/ --assets "[49 NIFTY STOCKS]" \
  --train-start 2010-01-01 --predict-start 2019-06-01 --predict-end 2026-03-14 \
  --forward-return-days 21 --min-train-months 36 --retrain-every 6 \
  --ridge-alpha 1.0 --compute-ic --run-id ridge_001 --output .tmp/signals/

# Step 2: Run portfolio backtest with gold as cash alternative
python execution/run_portfolio_backtest.py \
  --data-dir .tmp/data/ --assets "[49 NIFTY STOCKS]" \
  --backtest-start 2020-01-01 --backtest-end 2026-03-14 \
  --signal-file .tmp/signals/ml_signal_ridge_001.parquet \
  --blend-weight 0.5 \
  --signal momentum --momentum-long 126 --momentum-skip 21 \
  --top-n 15 --rebalance-frequency monthly \
  --transaction-cost-bps 30 --drawdown-stop 0.99 \
  --benchmark-trend-filter --benchmark-ma-window 200 \
  --cash-alternative GOLDBEES.NS \
  --benchmark "^NSEI" --run-id nifty50_ridge_gold --output .tmp/backtests/
```

## Strategy Evolution (all runs)
| Run | Signal | Risk-off | CAGR | MaxDD | Sharpe | IC | ICIR | Hit Rate |
|-----|--------|----------|------|-------|--------|----|------|----------|
| nifty50_007_6mom | 6m momentum | Cash | 21.53% | -17.96% | 0.94 | — | — | — |
| nifty50_ridge_blend50 | Ridge 50% + mom 50% | Cash | 24.04% | -15.23% | 1.09 | — | — | — |
| nifty50_ridge_gold | Ridge 50% + mom 50% (8 features) | GOLDBEES.NS | 34.78% | -15.49% | 1.44 | 0.047 | 0.21 | 58.8% |
| **nifty50_ridge_gold_v2** | **Ridge 50% + mom 50% (13 features)** | **GOLDBEES.NS** | **31.60%** | **-19.95%** | **1.28** | **0.045** | **0.22** | **62.5%** |

Note: v2 run on 2026-03-27 data (market further into drawdown than original 2026-03-14 run). CAGR difference partly reflects additional down months in 2025-2026. Hit rate jump (+3.7pp) is meaningful.

## ML Signal Notes
- Ridge IC: mean=0.047, ICIR=0.21, hit_rate=58.8% — 8-feature baseline (2026-03-14)
- Ridge IC: mean=0.045, ICIR=0.22, hit_rate=62.5% — 13-feature v2 (2026-03-27)
- Ridge alone (18.85% CAGR) underperforms 6m momentum (21.53%) because it overweights 12m momentum
- 50/50 rank-blend outperforms both: Ridge brings complementary multi-factor information that 6m momentum misses

### Feature coefficients — 8 features (stable across retraining periods)
- mom12m dominant (+0.05), mom6m negative (-0.02), vol_63d positive (+0.03), rsi_14 negative (-0.02)
- Interpretation: Ridge discovers 12m-vs-6m momentum divergence

### Feature coefficients — 13 features (Tier 1 additions, 2026-03-27)
New features added: `mom1w`, `pct_from_52wk_high`, `vol_ratio_21d`, `obv_mom_63d`, `idio_mom6m`

| Feature | Coefficient (range) | Signal direction | Works? |
|---------|---------------------|-----------------|--------|
| `idio_mom6m` | +0.048 → +0.111 (growing) | Positive, strengthening | **Yes — best new feature** |
| `obv_mom_63d` | +0.022 to +0.047 | Positive | **Yes — institutional accumulation signal** |
| `mom1w` | -0.011 to -0.034 | Negative (reversal) | **Yes — as expected** |
| `pct_from_52wk_high` | -0.052 to -0.066 | **Negative** | Yes but contrarian — stocks far from highs outperform in Nifty 50. George & Hwang continuation effect does NOT hold here. |
| `vol_ratio_21d` | ~0.001 | ~Zero | **No — no cross-sectional signal** |

### Key insight (2026-03-27)
- `idio_mom6m` (market-adjusted momentum) is the most informative new feature. Its coefficient has grown from 0.006 → 0.111 as more data confirms the signal. Stripping out Nifty's contribution isolates stock-specific alpha better than raw momentum.
- `pct_from_52wk_high` negative coefficient: In Nifty 50, beaten-down large-caps bounce back — mean reversion dominates continuation near 52wk highs. Opposite of US markets.
- `vol_ratio_21d` worthless: volume ratio alone is not cross-sectionally informative after controlling for price momentum.
- `obv_mom_63d` adds modest signal: directional volume accumulation (OBV trend) does carry information beyond price.

### Next steps
- Try `idio_mom6m` as a standalone signal blended 50/50 with 6m momentum (replacing Ridge) — its coefficient is now larger than all other features
- Try removing `pct_from_52wk_high` and `vol_ratio_21d` from the feature set since they add noise
- Try LightGBM to capture non-linear interactions (especially between `idio_mom6m` and `vol_63d`)

### 2026-03-27 research update
- Cached factor research in `.tmp/factor_research/nifty50/` shows the strongest standalone factors are mean-reversion, not raw momentum:
  - `rsi_mean_reversion_14`: 21d ICIR 0.1866, 63d ICIR 0.3361, spread Sharpe 0.4507
  - `cross_sectional_mean_reversion_21`: 21d ICIR 0.1491, 63d ICIR 0.3167, spread Sharpe 0.3718
- The table is highly redundant:
  - `rsi_14` vs `rsi_mean_reversion_14` correlation = -1.0
  - `momentum_21` vs `cross_sectional_mean_reversion_21` correlation ≈ -0.96
  - many MA / price-vs-MA variants cluster above 0.8 correlation
- Implemented capabilities in the shared scripts:
  - new optional Ridge features: `rsi_mean_reversion_14`, `cross_sectional_mean_reversion_21`
  - advanced model controls: alpha tuning, retrain-grid tuning, time-decay weighting, feature/label winsorization
  - challenger model: `--model-type hgbr`
  - ensemble controls: `--blend-mode`, `--blend-weights`, `--mr-sleeve-weight`, `--label-horizon-days`, `--extra-ridge-features`
- Champion remains unchanged: 8-feature Ridge + 6m momentum 50/50 + GOLDBEES risk-off.
- Smoke test result for the new 3-sleeve path on cached `nifty50_ridge_20260327`:
  - `40% Ridge + 40% 6m momentum + 20% mean-reversion`
  - CAGR 32.29%, Sharpe 1.32, MaxDD -19.95%
- Recommended experiment order now:
  - tuned 8-feature Ridge
  - tuned 9-feature Ridge with `idio_mom6m`
  - tuned Ridge with `idio_mom6m + rsi_mean_reversion_14`
  - tuned Ridge with `idio_mom6m + rsi_mean_reversion_14 + cross_sectional_mean_reversion_21`
  - 3-sleeve ensemble with a 20% mean-reversion sleeve
  - `--label-horizon-days 42` only after the tuned 21d baseline is established

## 2026-03-31 challenger update: TPI and hybrid extensions

### New isolated TPI workflow

Added a separate topology / statistical-physics / information-theory challenger workflow:
- `execution/build_topology_physics_info_features.py`
- `execution/score_topology_physics_info_strategy.py`
- `execution/run_topology_physics_info_backtest.py`
- `execution/analyze_topology_physics_info.py`
- `execution/generate_score_paper_portfolio.py`

Current preferred TPI configuration is `TPI v2`:
- core score: `0.40 residual_momentum_20d + 0.35 net_info_flow - 0.25 market_loading`
- `beta_market` removed from the score
- `local_sign_entropy` used only as a regime-specific overlay, not a global penalty

Nifty 50 result on the matched `2020-01-01` to `2026-03-30` window:
- `TPI v2 (Weekly)`: CAGR `25.54%`, Sharpe `1.13`, MaxDD `-14.83%`

Interpretation:
- better than the decoded-simple challenger
- still below the existing weekly hybrid and the monthly champion
- promising as a diversifying sleeve rather than a replacement for the core strategy

### Hybrid + TPI blends tested

Two Nifty 50 blend variants were tested on the same `2020-01-01` to `2026-03-30` window:

| Blend | Definition | CAGR | Sharpe | MaxDD |
|------|------------|------|--------|-------|
| `hybrid_tpi_50_30_20` | `50% champion + 30% TPI v2 + 20% decoded` | `27.80%` | `1.15` | `-14.84%` |
| `hybrid_tpi_60_30_10` | `60% champion + 30% TPI v2 + 10% decoded` | `27.08%` | `1.09` | `-14.93%` |

Readout:
- the `50/30/20` version is the better TPI blend so far
- neither tested TPI blend beats the existing baseline hybrid (`29.77% CAGR`, `1.18 Sharpe`, `-14.83% MaxDD`)
- decoded still appears to help stabilize the mix; cutting it to `10%` hurt the result

### Reusable weight optimizer

Added:
- `execution/optimize_weighted_strategy.py`

Purpose:
- grid-search weights across any future set of precomputed score files
- enforce constraints such as `CAGR >= 25%` and `Sharpe >= 1.0`
- optimize for minimum drawdown, maximum Sharpe, maximum CAGR, or maximum Calmar

Constraint-based optimization should be preferred over ad hoc sleeve guessing when comparing multiple challengers.

### Generic paper-portfolio reporting for challengers

Added:
- `execution/generate_score_paper_portfolio.py`

Use it for any score-based challenger or blend that does not justify its own dedicated paper-portfolio script.

Current generated research artifacts:
- `.tmp/reports/nifty50_tpi_v2_paper_portfolio_20260331.xlsx`
- `.tmp/reports/nifty50_hybrid_tpi_50_30_20_paper_portfolio_20260331.xlsx`
- `.tmp/reports/nifty50_hybrid_tpi_50_30_20_strategy_guide_20260331.docx`

Current paper-portfolio state as of `2026-03-27`:
- both TPI v2 and the `50/30/20` hybrid-TPI blend are in `CASH`
- drawdown stop triggered on `2026-03-19`
- Nifty is also below its 200-day moving average, so the equity regime is risk-off

## Tier-1 Flow Features (added 2026-03-14)

### Data Fetching
```bash
# Step 0 (new): Fetch NSE FII/DII daily + AMFI monthly flow data
python execution/fetch_mf_flows.py \
  --start 2010-01-01 \
  --end   2026-03-14 \
  --output .tmp/data/

# Outputs:
#   .tmp/data/flows_fii_dii.parquet       — daily FII/DII buy/sell/net (₹ Crores)
#   .tmp/data/flows_amfi_monthly.parquet  — monthly equity/SIP inflows (₹ Crores)
```

### Flow Features Added to Ridge
**From NSE FII/DII daily** (2-day lag):
| Feature | Description |
|---|---|
| `fii_net_21d_z` | Rolling 21d FII net buy, time-series z-scored |
| `fii_momentum_z` | 21d FII flow vs 63d trend — is buying accelerating? |
| `dii_net_21d_z` | Rolling 21d DII net buy — domestic institutional buying |
| `fii_dii_ratio_z` | FII / DII flow ratio — who is dominating? |

**From AMFI monthly** (10-day lag):
| Feature | Description |
|---|---|
| `equity_net_flow_z` | 3m rolling equity net inflow, z-scored |
| `equity_flow_yoy_z` | Equity inflows vs same month last year |
| `equity_flow_share_z` | Equity net / total net — risk appetite indicator |
| `sip_growth_z` | MoM SIP contribution growth |

### Running with Proxy Flow Features (current implementation)
```bash
# Fetch proxy instruments (only needed once — run alongside fetch_data.py)
# Proxies: USDINR=X, ^INDIAVIX, ^NSMIDCP (already done 2026-03-14)
python execution/fetch_data.py \
  --assets "USDINR=X,^INDIAVIX,^NSMIDCP" \
  --start 2010-01-01 --end 2026-03-14 --interval day --output .tmp/data/

# Generate Ridge signals with proxy flow features
python execution/generate_ml_signals.py \
  --data-dir .tmp/data/ --assets "[49 NIFTY STOCKS]" \
  --train-start 2010-01-01 --predict-start 2019-06-01 --predict-end 2026-03-14 \
  --forward-return-days 21 --min-train-months 36 --retrain-every 6 \
  --ridge-alpha 1.0 --compute-ic --proxy-flows \
  --run-id ridge_flow_001 --output .tmp/signals/
```

### Result: Tier-1 Proxy Flow Features Added Zero Signal (tested 2026-03-14)
| Metric | Baseline (ridge_001) | + Proxy Flows (ridge_flow_001) |
|---|---|---|
| Mean IC | 0.0470 | 0.0469 |
| ICIR | 0.210 | 0.209 |
| Hit rate | 58.8% | 58.8% |
| Months improved | — | **0 / 80** |

**Why**: Market-level flow proxies (USD/INR, VIX, midcap breadth, equity/gold ratio) are the same value
for all 49 stocks on a given date. Ridge correctly shrinks their coefficients to ~0 because they provide
no information about *which stocks* will outperform cross-sectionally. They might help with market timing,
but the 200-day MA trend filter already handles that.

**Ridge coefficients for flow proxies** (stable across all retrainings, representative sample):
```
usdinr_fii_proxy_z: -0.002 to -0.004   # tiny — already captured by price_to_200ma
vix_regime_z:       ~0.000              # no cross-sectional signal
vix_change_z:       ~0.000              # no cross-sectional signal
midcap_breadth_z:   +0.000 to +0.001   # negligible
risk_appetite_z:    +0.001 to +0.003   # tiny
```

**Conclusion**: Do NOT include proxy flow features in the Ridge for stock selection.
The winning strategy (nifty50_ridge_gold) is unchanged as the best configuration.

### Data Access Issues (NSE + AMFI, as of 2026-03-14)
- **NSE FII/DII API** (`/api/fiidiiTradeReact`): Returns only today's 2 rows regardless of date parameters.
  No historical API exists on NSE's public site. NSE's own page says "refer to NSDL for final FPI data."
- **AMFI website**: Completely rebuilt as Next.js SPA. Old URLs (industry-trends, sip-data) return 404.
  New URL is `amfiindia.com/otherdata/industry-data-analysis` but has no accessible API endpoint.
- **fetch_mf_flows.py**: Script exists but cannot fetch data from either source programmatically.
  Left in place for future use if APIs become accessible.

### Next Steps for Flow Signals (if pursuing further)
- **Tier 2 (stock-level MF holdings)**: Parse SEBI monthly disclosure PDFs — different funds hold
  different stocks, so ownership changes would vary by stock and give the Ridge cross-sectional signal.
  This is the most promising path but requires PDF parsing.
- **LightGBM**: Non-linear model might use the proxy features better via interaction terms
  (e.g., "high VIX AND high momentum stock → avoid" vs "high VIX AND low momentum → buy dip").
  Try replacing Ridge with LGBM as next experiment.

## Lessons Learned

1. **6-month momentum beats 12-month for Indian Nifty 50 stocks** (21.5% vs ~15% CAGR). Indian markets have shorter momentum cycles than US markets.

2. **Nifty 200-day MA trend filter is critical**: prevents being invested during COVID crash (Feb-Jun 2020) and 2022 bear market (Feb-Jun 2022). This alone limits max drawdown to ~18%.

3. **Composite signal underperforms pure 6-month momentum**: The RSI and MA-trend components dilute the momentum signal. Keep it simple.

4. **Portfolio drawdown stop (15% threshold) hurts CAGR**: By exiting and missing recoveries 3× over 6 years, CAGR drops from ~19% to ~15%. The benchmark trend filter is a better exit signal.

5. **Top-15 stocks (30% of universe)** balances concentration vs diversification. Top-10 is too concentrated (more stops triggered), top-20 is too diluted.

6. **Most frequently held stocks (2020-2026)**: BEL.NS (50%), SHRIRAMFIN.NS (45%), ADANIENT.NS (41%), HINDALCO.NS (38%). Defense, NBFC, metals, energy PSUs drove returns.

7. **TATAMOTORS.NS unavailable in yfinance** as of March 2026 — transient API issue. Strategy runs fine with 49 stocks.

8. **Survivorship bias**: Using current Nifty 50 constituents overstates historical backtest returns slightly. Out-of-sample (2020-2026) results are more reliable.

9. **Cash periods**: Currently in cash since Dec 2024 (Nifty correction in 2025). This is correct behavior — protect capital during market downtrend.

10. **File naming quirk**: `fetch_data.py` → `save_df` with `path.with_suffix(".parquet")` on `ADANIENT.NS_..._day` strips the `.NS_dates_day` suffix (since `.` in `.NS` becomes the "suffix" to replace) → saved as `ADANIENT.parquet`. Benchmark `^NSEI` has no dot → saved as `IDX_NSEI_2010-01-01_2026-03-14_day.parquet`.

11. **Benchmark NaN bug (shared script — fixed 2026-03-23)**: `bench_prices.reindex(...).ffill()` leaves the first row as NaN when the equity curve starts on an NSE holiday. Fix: add `.bfill()` after `.ffill()`. Applied in `generate_paper_portfolio.py:172` and `run_portfolio_backtest.py:676`. Affects all universes using shared scripts. See `backtesting.md` → "Known Edge Cases" for full details.

12. **Regime override bug (shared script — fixed 2026-03-23)**: `resample("ME")` drops the current month's rebalance if data ends mid-month, causing stale EQUITIES allocation to persist even when benchmark is below 200-day MA. Fix: current regime override block in `generate_paper_portfolio.py` independently checks latest benchmark price vs 200-day MA. See `backtesting.md` → "Known Edge Cases" for full details.
