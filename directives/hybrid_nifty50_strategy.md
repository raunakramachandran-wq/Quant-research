# Nifty 50 Hybrid Challenger - SOP

## Purpose
Track separate hybrid challengers that combine:
- the existing Nifty champion's stock-selection strength
- the decoded challenger's lower-beta / lower-noise behavior
- optional TPI sleeves for structure- and crowding-aware selection

This workflow must remain fully isolated from:
- the production Nifty champion pipeline
- the standalone decoded challenger pipeline

## Baseline hybrid logic

The baseline hybrid uses three layers:

1. **Ridge ML score**
   - from the existing Nifty champion signal file

2. **6-month momentum score**
   - same momentum sleeve used in the champion

3. **Decoded score**
   - from the market-decoding challenger

First build the champion-style cross-sectional score:
```text
champion_score = 0.5 * ridge_rank + 0.5 * momentum_rank
```

Then blend it with the decoded score:
```text
hybrid_score = 0.7 * champion_score + 0.3 * decoded_score
```

The champion sleeve remains dominant. The decoded sleeve acts as a risk-aware modifier.

## Extended hybrid: champion + TPI + decoded

The current research extension adds the TPI v2 sleeve:

```text
champion_score = 0.5 * ridge_rank + 0.5 * momentum_rank

hybrid_tpi_50_30_20 =
  0.50 * champion_score
  0.30 * tpi_v2_score
  0.20 * decoded_score
```

Implemented sleeve weights in the score file metadata:
- `ridge`: `0.25`
- `momentum`: `0.25`
- `tpi_v2`: `0.30`
- `decoded`: `0.20`

Natural-language interpretation:
- champion asks who is strongest
- decoded asks whose trend looks clean enough to trust
- TPI asks which strong names look like genuine leaders rather than crowded beta passengers

## Portfolio rules
- Universe: Nifty 50
- Top 15 names
- Equal weight
- Weekly rebalance
- Nifty 200-day MA filter
- GOLDBEES risk-off
- 15% drawdown stop, 8% recovery threshold

## Scripts
| Script | Purpose |
|--------|---------|
| `execution/score_hybrid_nifty50_strategy.py` | build hybrid score matrix from champion + decoded inputs |
| `execution/run_hybrid_nifty50_backtest.py` | backtest the hybrid score |
| `execution/generate_hybrid_paper_portfolio.py` | build hybrid paper-portfolio Excel |
| `execution/run_hybrid_nifty50_pipeline.py` | periodic hybrid refresh runner |
| `execution/generate_score_paper_portfolio.py` | build a generic paper-portfolio workbook for hybrid extensions such as TPI blends |
| `execution/optimize_weighted_strategy.py` | reusable weight search across any set of strategy score files |

## Standard run
```bash
uv run --with-requirements requirements.txt \
  execution/run_hybrid_nifty50_pipeline.py
```

## Design goal
The hybrid should try to:
- preserve more of the champion's CAGR than the decoded strategy alone
- reduce beta and correlation versus the champion
- improve stress behavior in difficult regimes

## Current Nifty 50 research status

Matched to the same `2020-01-01` to `2026-03-30` evaluation window:
- baseline hybrid (`70% champion + 30% decoded`): CAGR `29.77%`, Sharpe `1.18`, MaxDD `-14.83%`
- `50/30/20` hybrid + TPI blend: CAGR `27.80%`, Sharpe `1.15`, MaxDD `-14.84%`
- `60/30/10` hybrid + TPI blend: CAGR `27.08%`, Sharpe `1.09`, MaxDD `-14.93%`

Interpretation:
- the TPI sleeve is additive to decoded and to TPI alone
- the tested TPI blends did not beat the baseline hybrid
- `50/30/20` is currently the better TPI blend variant versus `60/30/10`

## Paper portfolio reporting

For the baseline hybrid, keep using:
- `execution/generate_hybrid_paper_portfolio.py`

For hybrid extensions with custom score files, use:
- `execution/generate_score_paper_portfolio.py`

Current generated research artifacts include:
- `.tmp/reports/nifty50_hybrid_tpi_50_30_20_paper_portfolio_20260331.xlsx`
- `.tmp/reports/nifty50_hybrid_tpi_50_30_20_strategy_guide_20260331.docx`

## Guardrail
Do not overwrite or reuse the champion or decoded outputs directly for reporting.
All hybrid artifacts should have their own filenames, reports, and metrics.
