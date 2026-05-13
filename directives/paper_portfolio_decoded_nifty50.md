# Nifty 50 Decoded Challenger - Paper Portfolio SOP

## Goal
Maintain a periodic paper portfolio for the Nifty 50 market-decoding challenger strategy starting from `2026-01-01`.

This is a **challenger tracking workflow**. It does not replace the current production Nifty champion.

## Strategy summary
- Universe: Nifty 50 equities
- Benchmark: `^NSEI`
- Risk-off asset: `GOLDBEES.NS`
- Start capital: `Rs 10,00,000`
- Paper portfolio start: `2026-01-01`
- Equity selection: top 15 names by decoded score
- Rebalance: weekly
- Risk overlays:
  - Nifty 200-day MA filter
  - drawdown stop at 15%
- HMM retraining:
  - default policy is `semiannual` expanding retraining
  - the runner uses the latest completed half-year end before `predict_end`
  - manual override is available with `--train-end YYYY-MM-DD`

## Scripts
| Script | Purpose |
|--------|---------|
| `execution/run_decoded_nifty50_pipeline.py` | Orchestrator for refresh -> decoded features -> scores -> paper portfolio -> optional email |
| `execution/generate_decoded_paper_portfolio.py` | Excel generator for decoded paper portfolio |

## Standard run
```bash
uv run --with-requirements requirements.txt \
  execution/run_decoded_nifty50_pipeline.py
```

## Fix the training cutoff manually
```bash
uv run --with-requirements requirements.txt \
  execution/run_decoded_nifty50_pipeline.py \
  --train-end 2023-12-31
```

## Dry run
```bash
uv run --with-requirements requirements.txt \
  execution/run_decoded_nifty50_pipeline.py \
  --dry-run --email
```

## Skip expensive steps if scores are already fresh
```bash
uv run --with-requirements requirements.txt \
  execution/run_decoded_nifty50_pipeline.py \
  --skip-steps fetch,features,scores
```

## Outputs
- Features: `.tmp/decoded/decoded_features_nifty50_decode_YYYYMMDD.parquet`
- Regimes: `.tmp/decoded/decoded_regimes_nifty50_decode_YYYYMMDD.parquet`
- Scores: `.tmp/decoded/decoded_scores_nifty50_decode_YYYYMMDD.parquet`
- Excel: `.tmp/reports/nifty50_decoded_paper_portfolio_YYYYMMDD.xlsx`

## Tracking interpretation
- This portfolio is expected to have lower beta than the champion strategy
- It may lag in strong bull phases
- It is valuable if it offers:
  - lower correlation to Nifty
  - smaller drawdowns in stressed regimes
  - decent positive return while the benchmark is weak

## Operating rule
Use this workflow as a challenger monitor. Compare periodically against the existing Nifty champion on:
- paper portfolio value
- drawdown
- beta / correlation to benchmark
- behavior in stressed months
