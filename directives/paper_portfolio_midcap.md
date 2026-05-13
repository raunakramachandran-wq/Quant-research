# Nifty Midcap 150 — Paper Portfolio SOP

> **Rule #1**: Read ALL directives in `directives/` before making any changes to this pipeline.
> Never modify scripts before reading the directives. This is the #1 operating rule for the Quant research pipeline.

## Goal
Maintain and update a live paper portfolio tracking the Nifty Midcap 150 universe using the
same winning Ridge ML + 6-month momentum strategy proven on Nifty 50. Portfolio runs from
2026-01-01 with ₹10,00,000 starting capital. Delivers a formatted Excel report via email.

## Universe Config
- **File**: `universes/nifty_midcap_150.py`
- **Tickers**: 137 of 150 Nifty Midcap 150 constituents available in yfinance (4 not found; 6 with partial data — see Edge Cases)
- **Benchmark**: `^NSMIDCP` (Nifty Midcap 150 index)
- **Cash alternative (risk-off)**: `GOLDBEES.NS` (gold ETF — same as Nifty 50 strategy)

## Parameters
| Parameter | Value |
|-----------|-------|
| Universe | Nifty Midcap 150 constituents |
| Benchmark | ^NSMIDCP |
| Train period | 2010-01-01 → first prediction - 3yr |
| Signal period | 2019-06-01 → today |
| Portfolio start | 2026-01-01 |
| Mode | Long only |
| Transaction costs | 30 bps round-trip |
| Risk-free rate | 6% |
| Rebalance | Monthly |
| Signal | Ridge ML 50% + 6-month momentum 50% |
| Risk-off trigger | ^NSMIDCP below 200-day MA → GOLDBEES.NS |
| Top-N holdings | 15 stocks (equal-weighted) |
| Portfolio name | "paper portfolio with mid cap" |

## How to Run

### Standard daily/weekly update (full pipeline)
```bash
uv run --with-requirements requirements.txt --with scikit-learn \
  execution/run_pipeline.py \
  --universe nifty_midcap_150 \
  --email --recipient raunakramachandran@gmail.com
```

### Skip expensive steps if signals are already fresh
```bash
# Re-use yesterday's signals, only regenerate paper portfolio + email
uv run --with-requirements requirements.txt --with scikit-learn \
  execution/run_pipeline.py \
  --universe nifty_midcap_150 \
  --skip-steps fetch,signals \
  --run-id nifty_midcap_150_ridge_YYYYMMDD \
  --email --recipient raunakramachandran@gmail.com
```

### Dry run (generate Excel without emailing)
```bash
uv run --with-requirements requirements.txt --with scikit-learn \
  execution/run_pipeline.py \
  --universe nifty_midcap_150 \
  --dry-run --email
```

### First-time setup (fetch all historical data)
The first run fetches 15+ years of price data for ~135 tickers. This may take
5-10 minutes. Subsequent runs use the cache and are much faster.

## Output
- **Excel**: `.tmp/reports/nifty_midcap_150_paper_portfolio_YYYYMMDD.xlsx`
  - Sheet 1: Summary — P&L, mode (equities/gold), benchmark comparison
  - Sheet 2: Current Holdings — live positions with entry price and P&L
  - Sheet 3: Rebalance Log — every monthly rebalance decision
  - Sheet 4: Signal Scores — all stocks ranked by blended signal
  - Sheet 5: Daily P&L — equity curve vs benchmark
- **Email**: Subject `paper portfolio with mid cap — YYYY-MM-DD` with Excel attached
  - Recipient: raunakramachandran@gmail.com
  - Credentials: `GMAIL_ADDRESS` + `GMAIL_APP_PASSWORD` in `.env`

## Shared Pipeline Architecture
This workflow uses the **same scripts** as the Nifty 50 and S&P 500 pipelines.
Only the universe config changes. See `CLAUDE.md` for the full architecture table.

Key shared scripts (do NOT duplicate logic here):
- `execution/fetch_data.py` — data fetching with caching
- `execution/generate_ml_signals.py` — Ridge ML walk-forward signals
- `execution/run_portfolio_backtest.py` — backtesting engine and metrics
- `execution/generate_paper_portfolio.py` — Excel generation

## Rebalancing Cadence
- Monthly rebalance on month-end dates (same as Nifty 50)
- Benchmark trend filter: if `^NSMIDCP < 200-day MA` → allocate 100% to GOLDBEES.NS
- When trend filter clears: re-enter top-15 midcap stocks by blended signal

## Edge Cases

| Issue | Handling |
|-------|----------|
| Missing tickers | Fetch continues; backtest skips NaN stocks |
| Data gaps (short suspensions) | Forward-fill up to 3 days (per data_fetching.md) |
| Illiquid midcap stocks | 30bps cost is conservative; signals use rank-based scoring which handles thin data |
| Ticker too short (<3yr history) | `generate_ml_signals.py` skips stocks with insufficient data for cross-sectional scoring |
| HEXAWARE.NS data gap | Delisted 2020, relisted 2025 — treat as separate listing; expect NaN before 2025 |
| BEL.NS in both universes | Intentional — it graduated to Nifty 50 but is retained in midcap config for completeness |
| ^NSMIDCP benchmark | Available from 2006 in yfinance — sufficient for full training window |
| IRFC.NS, KALYANKJIL.NS, DEVYANI.NS, MAXHEALTH.NS, SUMICHEM.NS, BAJAJHFL.NS | Partial data only (listed after 2019 or data gaps) — included in universe but skipped by `generate_ml_signals.py` if insufficient history for cross-sectional scoring |

## Signal Notes
The Ridge ML signal is retrained every 6 months using a walk-forward expanding window.
Features: `mom1m`, `mom3m`, `mom6m`, `mom12m`, `vol_21d`, `vol_63d`, `rsi_14`, `price_to_200ma`.
Blended 50/50 with 6-month momentum rank. See `directives/signal_generation.md` for full taxonomy.

**Expected Ridge IC for midcap**: Midcap stocks are less efficiently priced than Nifty 50 large-caps.
Expect IC ≈ 0.04-0.07 (vs 0.047 for Nifty 50), ICIR ≈ 0.2-0.3. If ICIR < 0.15, investigate.

## Known Constraints
- The `generate_paper_portfolio.py` Excel sheets contain some "Nifty" label text
  (e.g., "Nifty Level" in the Rebalance Log header). This is cosmetic only — the data
  reflects the correct benchmark. TODO: make these labels config-driven in a future update.
- `run_midcap_paper_portfolio.py` is DEPRECATED. It uses a different HMM-based signal approach
  and is a self-contained monolith that doesn't use the shared pipeline. Do not use or extend it.

## Benchmark Comparison
Target thresholds (same as Nifty 50 research, adapted for midcap):
```json
{
  "min_cagr":      0.20,
  "max_drawdown":  -0.25,
  "min_sharpe":    0.8,
  "benchmark":     "^NSMIDCP"
}
```
Midcap allows slightly higher drawdown tolerance (0.25 vs 0.20 for Nifty 50)
because midcap indices are inherently more volatile than large-cap.

## First Run Results (2026-03-22)

**Signal quality** (Ridge ML on 133 midcap stocks, 2019-06-01 to 2026-03-22):
- Mean IC: **0.053** (better than Nifty 50's 0.047)
- ICIR: **0.34** (better than Nifty 50's 0.21)
- Hit rate: **70.0%**
- Interpretation: Midcap stocks are less efficiently priced → stronger cross-sectional signal

**Backtest** (2020-01-01 to 2026-03-22, Ridge 50% + 6m momentum 50% + gold risk-off):
| Metric | Value | vs. Nifty 50 strategy |
|--------|-------|----------------------|
| CAGR | **59.40%** | vs. 34.78% |
| Max Drawdown | **-20.75%** | vs. -15.49% |
| Sharpe | **1.92** | vs. 1.44 |
| Calmar | **2.86** | vs. 2.25 |
| Alpha | **37.23%** | vs. 22.30% |
| Info Ratio | **1.75** | vs. 1.10 |

Risk-off periods triggered: COVID (Feb-Jun 2020), market corrections (2022-02 to 2022-03,
2022-05 to 2022-06), midcap bear (2023-01 to 2023-04), current correction (Dec 2024–present).

**Paper portfolio** (2026-01-01 to 2026-03-22):
- Value: ₹9,52,114 (started ₹10,00,000) — -4.79% since inception
- Mode: GOLD ETF (corrected on 2026-03-23 — see regime display bug fix below)
- 4 tickers unavailable: UJJIVANSF.NS, HEXAWARE.NS, MAHINDCIE.NS, GMRINFRA.NS → 133/137 fetched

**Known data issues from first run (now fixed):**
- ~~Benchmark CAGR shows NaN~~ — **Fixed 2026-03-23.** Root cause: `bench_prices.reindex(equity.index).ffill()`
  left the first date as NaN when the equity curve's first trading day wasn't in the benchmark's
  trading calendar (NSE holiday mismatch). `.ffill()` can't fill backward, so `.iloc[0]` was NaN.
  Fix: added `.bfill()` after `.ffill()` in both `generate_paper_portfolio.py` (line 172) and
  `run_portfolio_backtest.py` (line 676), plus a `dropna()` guard in `compute_metrics`. Same fix
  applies to the Nifty 50 pipeline (shared script). Benchmark CAGR now correctly shows 14.08%
  and paper portfolio benchmark return shows -9.31% since inception (2026-01-02 to 2026-03-20).
- HEXAWARE.NS: relisted 2025, yfinance returns no data — expected. Will populate once listed >3yr.
- UJJIVANSF.NS, MAHINDCIE.NS, GMRINFRA.NS: currently unavailable in yfinance — track and re-add when data returns.

## Lessons Learned

1. **Midcap IC is stronger than large-cap**: ICIR 0.34 vs 0.21 for Nifty 50. Midcap stocks
   have more pricing inefficiency that the Ridge model can exploit cross-sectionally.

2. **Midcap CAGR is much higher but drawdown is larger**: 59% CAGR vs 35% for Nifty 50,
   but MaxDD -20.75% vs -15.49%. Accept higher drawdown as the cost of midcap premium.

3. **Survivorship bias applies strongly here**: Using current Nifty Midcap 150 constituents.
   Pre-2020 backtest numbers (especially the extraordinary CAGR) should be treated with caution.
   Out-of-sample from Jan 2026 is the real test.

4. **Midcap liquidity**: Rebalancing 15 midcap stocks at 30bps is realistic for a ₹10L portfolio.
   For larger capital, increase cost assumption to 40-50bps.

5. **Benchmark data**: ^NSMIDCP uses different base date than ^NSEI — relative performance
   comparisons are valid from 2006 onwards but may look different in visual charts.

## Directive Update Log
- 2026-03-22: Directive created. Pipeline refactored from monolith to modular architecture.
  `run_midcap_paper_portfolio.py` deprecated in favour of `run_pipeline.py --universe nifty_midcap_150`.
- 2026-03-22: First run completed. Signals generated (ICIR=0.34), backtest run (CAGR 59.40%),
  paper portfolio Excel generated and emailed to raunakramachandran@gmail.com.
- 2026-03-23: Fixed benchmark NaN bug. `.bfill()` added after `.ffill()` in generate_paper_portfolio.py
  and run_portfolio_backtest.py to handle NSE holiday mismatch on first equity curve date.
  Benchmark CAGR (2020-2026): 14.08%. Paper portfolio benchmark return (since 2026-01-02): -9.31%.
- 2026-03-23: Fixed regime display bug. Root cause: `get_rebalance_dates` uses `resample("ME")` which
  includes the last available trading day as a rebalance date (e.g. March 20 is the "March rebalance").
  But in `run_portfolio_backtest`, when `entry_loc >= len(bt_prices)` (i.e. the rebalance date IS the
  last trading day), the loop hits `continue` and the new weights are never written. The regime IS
  computed correctly (GOLD: 63,862 < MA 68,269) but is silently dropped; the previous month's
  EQUITIES weights stay in effect. Fix: added a "current regime override" block in `build_paper_portfolio`
  (generate_paper_portfolio.py) that independently checks the latest benchmark price vs its 200-day MA
  and overrides the mode + live_holdings if the regime has flipped since the last applied rebalance.
  Also added "Trend Signal" row to the Excel Summary sheet showing live benchmark vs MA with color coding.
  On 2026-03-23: ^NSMIDCP = 63,862 vs 200-day MA = 68,246 (-6.42%) → GOLD ETF mode. Email re-sent.
