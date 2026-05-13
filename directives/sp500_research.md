# S&P 500 Top 50 Quant Research — SOP

## Objective
Build a long-only equity strategy on the top 50 S&P 500 stocks (by market cap) that beats the S&P 500 index with:
- **Target CAGR**: ≥ 15%
- **Max Drawdown**: ≤ 20%
- **Benchmark**: S&P 500 (^GSPC)

## Parameters
| Parameter | Value |
|-----------|-------|
| Universe | Top 50 S&P 500 constituents by market cap |
| Benchmark | ^GSPC (Yahoo Finance ticker) |
| Train period | 2010-01-01 → 2019-12-31 |
| Backtest period | 2020-01-01 → 2026-03-14 |
| Mode | Long only |
| Transaction costs | 10 bps round-trip (US: SEC fee + brokerage) |
| Risk-free rate | 4.5% (US 10-year bond) |
| Rebalance | Monthly |
| Cash alternative | GLD (SPDR Gold Shares ETF) during risk-off |

## Top 50 S&P 500 Tickers (Yahoo Finance format)
```
AAPL,MSFT,NVDA,AMZN,GOOGL,META,TSLA,BRK-B,AVGO,JPM,
LLY,V,XOM,UNH,COST,MA,HD,WMT,NFLX,PG,
JNJ,BAC,ABBV,CRM,AMD,ORCL,GS,WFC,MRK,CVX,
MS,TMO,ACN,LIN,ADBE,IBM,QCOM,GE,CAT,INTU,
PM,TXN,ISRG,NOW,DHR,PFE,AMGN,HON,SPGI,RTX
```
**Note**: Using current top-50 constituents by market cap (survivorship bias applies — pre-2020 backtest may be overstated; 2020-2026 OOS is more reliable).

Special tickers:
- `BRK-B`: Berkshire Hathaway Class B — yfinance handles hyphens in US tickers
- `GOOGL`: Alphabet Class A (not GOOG Class C)
- `GE`: GE Aerospace (post-2024 restructuring; prior data is legacy GE conglomerate — treated as continuous for backtest purposes)

## Execution Flow

### Step 0: Fetch Cash Alternative + Benchmark
```bash
./run.sh execution/fetch_data.py \
  --assets "GLD,^GSPC" \
  --start 2010-01-01 \
  --end 2026-03-14 \
  --interval day \
  --output .tmp/data/
```

### Step 1: Fetch S&P 500 Universe Data
```bash
./run.sh execution/fetch_data.py \
  --assets "AAPL,MSFT,NVDA,AMZN,GOOGL,META,TSLA,BRK-B,AVGO,JPM,LLY,V,XOM,UNH,COST,MA,HD,WMT,NFLX,PG,JNJ,BAC,ABBV,CRM,AMD,ORCL,GS,WFC,MRK,CVX,MS,TMO,ACN,LIN,ADBE,IBM,QCOM,GE,CAT,INTU,PM,TXN,ISRG,NOW,DHR,PFE,AMGN,HON,SPGI,RTX" \
  --start 2010-01-01 \
  --end 2026-03-14 \
  --interval day \
  --output .tmp/data/
```
- Some tickers (NVDA pre-2016, NOW pre-2013) may have sparse data — handled by portfolio backtester
- BRK-B uses hyphen format — yfinance supports it

### Step 2: Generate Ridge ML Signals
```bash
python execution/generate_ml_signals.py \
  --data-dir .tmp/data/ \
  --assets "AAPL,MSFT,NVDA,AMZN,GOOGL,META,TSLA,BRK-B,AVGO,JPM,LLY,V,XOM,UNH,COST,MA,HD,WMT,NFLX,PG,JNJ,BAC,ABBV,CRM,AMD,ORCL,GS,WFC,MRK,CVX,MS,TMO,ACN,LIN,ADBE,IBM,QCOM,GE,CAT,INTU,PM,TXN,ISRG,NOW,DHR,PFE,AMGN,HON,SPGI,RTX" \
  --train-start 2010-01-01 --predict-start 2019-06-01 --predict-end 2026-03-14 \
  --forward-return-days 21 --min-train-months 36 --retrain-every 6 \
  --ridge-alpha 1.0 --compute-ic \
  --run-id sp500_ridge_001 --output .tmp/signals/
```

### Step 3: Portfolio Backtest — Ridge 50% + 6m Momentum 50% + GLD Risk-Off
```bash
python execution/run_portfolio_backtest.py \
  --data-dir .tmp/data/ \
  --assets "AAPL,MSFT,NVDA,AMZN,GOOGL,META,TSLA,BRK-B,AVGO,JPM,LLY,V,XOM,UNH,COST,MA,HD,WMT,NFLX,PG,JNJ,BAC,ABBV,CRM,AMD,ORCL,GS,WFC,MRK,CVX,MS,TMO,ACN,LIN,ADBE,IBM,QCOM,GE,CAT,INTU,PM,TXN,ISRG,NOW,DHR,PFE,AMGN,HON,SPGI,RTX" \
  --backtest-start 2020-01-01 --backtest-end 2026-03-14 \
  --signal-file .tmp/signals/ml_signal_sp500_ridge_001.parquet \
  --blend-weight 0.5 \
  --signal momentum --momentum-long 126 --momentum-skip 21 \
  --top-n 15 --rebalance-frequency monthly \
  --transaction-cost-bps 10 --drawdown-stop 0.99 \
  --benchmark-trend-filter --benchmark-ma-window 200 \
  --cash-alternative GLD \
  --benchmark "^GSPC" --run-id sp500_ridge_gold --output .tmp/backtests/
```

### Step 4: Iteration Strategy
If targets not met (CAGR < 15% or MaxDD > 20%), try:

| Iteration | Change | Rationale |
|-----------|--------|-----------|
| 2 | Pure 6m momentum (no Ridge blend) | 12m momentum historically stronger for US large-caps |
| 3 | Pure 12m momentum | Classic Jegadeesh-Titman momentum |
| 4 | Reduce top-n from 15 to 10 | More concentrated = higher return |
| 5 | Try 12m momentum + Ridge blend | US has longer momentum cycles than India |

## Key Differences vs Nifty 50
| Factor | Nifty 50 | S&P 500 Top 50 |
|--------|----------|----------------|
| Transaction cost | 30 bps | 10 bps |
| Momentum cycle | 6 months (shorter) | 12 months (longer, per academic literature) |
| Risk-free rate | 6% | 4.5% |
| Cash alternative | GOLDBEES.NS | GLD |
| Benchmark | ^NSEI | ^GSPC |

## Target Thresholds
```json
{
  "min_cagr": 0.15,
  "max_drawdown": -0.20,
  "min_sharpe": 1.0,
  "benchmark": "^GSPC"
}
```

## Known Constraints
- **BRK-B**: No dividends adjusted (Berkshire doesn't pay dividends — adj_close = close). Safe.
- **NVDA**: Had a 10:1 stock split in June 2024. yfinance auto-adjusts historical prices.
- **TSLA**: High volatility stock — may dominate portfolio if not rank-constrained.
- **NOW (ServiceNow)**: Listed November 2012 — first ~2 years of data unavailable.
- **US momentum**: Academic literature (Jegadeesh-Titman 1993) uses 12-month minus 1-month lookback. Try `--momentum-long 252 --momentum-skip 21` as alternative to 6m.
- **Sector concentration**: Top 50 S&P 500 is heavily tech-weighted (~40% tech). May see high correlation and sector-specific drawdowns.

## Winning Strategy — Run sp500_ridge_6mom_gold
**Signal**: 50% Ridge ML signal + 50% 6-month momentum (rank-based ensemble)
- Ridge features: mom1m, mom3m, mom6m, mom12m, vol_21d, vol_63d, rsi_14, price_to_200ma
- Walk-forward training: expanding window, retrain every 6 months
- 6m momentum: `prices.shift(21).pct_change(105)` (t-126 to t-21)
**Filter**: S&P 500 200-day MA trend filter — move to GLD when ^GSPC < 200d MA
**Portfolio**: Top-15 stocks equity (or 100% GLD during risk-off), equal-weighted, monthly rebalance
**Results**: CAGR 19.22%, MaxDD -34.08%, Sharpe 0.65, Alpha 9.53%, IR 0.31, Beta 0.56
**Note**: Targets NOT met (target MaxDD ≤ -20%). MaxDD structural limitation of this universe.

```bash
# Step 1: Generate Ridge ML signals (already done)
# Signal file: .tmp/signals/ml_signal_sp500_ridge_001.parquet

# Step 2: Run best portfolio backtest
python execution/run_portfolio_backtest.py \
  --data-dir .tmp/data/ --assets "[50 SP500 TICKERS]" \
  --backtest-start 2020-01-01 --backtest-end 2026-03-14 \
  --signal-file .tmp/signals/ml_signal_sp500_ridge_001.parquet \
  --blend-weight 0.5 \
  --signal momentum --momentum-long 126 --momentum-skip 21 \
  --top-n 15 --rebalance-frequency monthly \
  --transaction-cost-bps 10 --drawdown-stop 0.99 \
  --benchmark-trend-filter --benchmark-ma-window 200 \
  --cash-alternative GLD \
  --benchmark "^GSPC" --run-id sp500_ridge_6mom_gold --output .tmp/backtests/
```

## Strategy Evolution (all runs)
| Run | Signal | Risk-off | CAGR | MaxDD | Sharpe | Alpha |
|-----|--------|----------|------|-------|--------|-------|
| sp500_ridge_6mom_gold | Ridge 50% + 6m mom 50% | GLD | **19.22%** | -34.08% | **0.65** | **9.53%** |
| sp500_12mom_50ma_gold | 12m mom + 50d MA | GLD | 18.59% | -29.41% | 0.66 | 9.61% |
| sp500_mom_mafilter_gold | mom + stock MA filter | GLD | 18.11% | -29.62% | 0.62 | 8.73% |
| sp500_12mom_gold | 12m mom | GLD | 17.75% | -31.39% | 0.61 | 8.42% |
| sp500_12mom_top25_gold | 12m mom top-25 | GLD | 15.12% | -29.25% | 0.54 | 6.01% |
| sp500_mom_mafilter_cash | mom + stock MA filter | cash | 14.93% | -24.80% | 0.52 | 6.05% |
| sp500_12mom_cash | 12m mom | cash | 14.58% | -26.94% | 0.50 | 5.74% |
| sp500_12mom_50ma_cash | 12m mom + 50d MA | cash | 12.67% | -24.17% | 0.44 | 4.25% |
| sp500_12mom_ddstop20_gold | 12m mom + 20% DD stop | GLD | 12.48% | -24.40% | 0.40 | 4.23% |

**Benchmark (^GSPC)**: CAGR 12.19%, all strategies beat it

## Ridge ML Signal Notes (S&P 500 vs Nifty 50)
- S&P 500 Ridge IC: mean=0.015, ICIR=0.06, hit_rate=52.5% — **very weak**
- Nifty 50 Ridge IC: mean=0.047, ICIR=0.21, hit_rate=58.8% — strong
- US large-caps are more efficiently priced → less cross-sectional predictability
- Ridge coefficients (stable across retrainings): mom12m dominant (+0.04-0.07), vol_63d positive (+0.09), mom6m negative (-0.03 to -0.04), rsi_14 negative (-0.02), price_to_200ma positive (+0.02-0.04)
- Interpretation: 12m momentum is the primary predictor; 6m momentum negatively predicts (reversal within 12m window); volatility expansion predicts returns
- Ridge alone adds modest value beyond pure 12m momentum — blending at 50/50 is worthwhile

## Lessons Learned

1. **S&P 500 top-50 is dominated by high-beta tech** (NVDA, TSLA, AMD, META). Momentum naturally selects the most volatile stocks, which crash together during bear markets.

2. **GLD is a POOR safe haven for S&P 500 risk-off in rising-rate environments**: In 2022, rising interest rates caused both equities AND gold to fall simultaneously (-17% for GLD Mar-Sep 2022). This compounded the drawdown vs going to pure cash. However, for short-term crashes (2020 COVID), GLD held up better than cash due to flight-to-safety. The net effect: GLD wins vs cash on CAGR (higher), loses vs cash on MaxDD.

3. **The max drawdown (-31%) is dominated by 2022**: Jan-Apr 2022 the portfolio was in high-momentum tech stocks that fell 15-20% before the 200d MA triggered. Then May-Sep 2022 in GLD, which also fell -17%. Unlike India, the US rate hike cycle created simultaneous losses across all asset classes (TINA reversal).

4. **Monthly rebalance is too slow for the S&P 500**: In 2022, the most damaging losses happened intra-month (e.g., April 2022 NVDA fell 30% in a single month). By the time the May rebalance moved to cash, the damage was done.

5. **The 12m-minus-1m Jegadeesh-Titman momentum (252 days) does NOT outperform 6m momentum for the S&P 500 top-50** in this backtest period. The 6m+Ridge blend has higher CAGR (19.22% vs 17.75%). Possible reasons: the 2020-2026 period had unusual momentum dynamics (COVID recovery, AI boom).

6. **CAGR vs MaxDD tradeoff is unfavorable**: You can get CAGR ≥ 15% OR MaxDD ≤ -25%, but not both simultaneously with the current toolset. Getting MaxDD to -20% requires accepting CAGR ≈ 12% (near benchmark level).

7. **What would actually fix the MaxDD**: (a) Intra-month stop-loss (daily monitoring, not monthly rebalance); (b) Volatility-scaled position sizing (smaller positions in high-volatility stocks); (c) Different universe — exclude stocks with trailing 21d vol > median (removes NVDA, TSLA, AMD from portfolio); (d) Short-term Treasury ETF (BIL/SHY) as cash alternative in rising-rate environments vs GLD in falling-rate environments (rate-regime conditional risk-off).

8. **Survivorship bias is material here**: Top-50 S&P 500 by 2025 market cap is heavily AI-era winners (NVDA, META post-2022 recovery). Pre-2022 backtest performance is overstated.

## Known Constraints Update
- **GLD as cash alternative**: Works well for short-term crashes (2020) but fails in rising-rate environments (2022). Consider rate-regime-conditional cash alternative for future work.
- **TATAMOTORS.NS equivalent**: No failures in US fetching — all 50 tickers successfully fetched.
- **File naming**: US tickers without dots (e.g., AAPL, MSFT) save as `AAPL_2010-01-01_2026-03-14_day.parquet` (no truncation issue, unlike .NS tickers in India).
- **BRK-B**: Hyphen handled by yfinance, saves as `BRK-B_2010-01-01_2026-03-14_day.parquet`.
