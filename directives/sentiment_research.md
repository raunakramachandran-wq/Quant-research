# Sentiment Research SOP

## Purpose

Test whether company-level news sentiment adds an orthogonal cross-sectional alpha source for the Nifty 50 pipeline before introducing it into production ML signals.

Phase 1 is research only.
Do not enable sentiment in the production Ridge workflow unless it clears the normal factor gate:
- ICIR `>= 0.20` at at least one forward horizon
- low redundancy versus the existing feature set
- preferably positive long-short quintile spread Sharpe

## Free data source

### Historical backtest source
**GDELT GKG** public archive
- Public archive URLs are currently exposed as **15-minute** `.gkg.csv.zip` files listed in `http://data.gdeltproject.org/gdeltv2/masterfilelist.txt`
- The public archive is not exposed as a single daily snapshot per date, so backfills must enumerate the matching GKG files from the master list and aggregate them locally
- Relevant fields in the archive rows:
  - file timestamp / `DATE`
  - organization names
  - `V2Tone`
  - `SourceURL`

### Current implementation note
The fetcher uses the real public archive layout above, not the hypothetical `gkgv2` daily URL pattern. This was verified during implementation on 2026-03-27.

## Phase 1 workflow

### 1. Fetch and aggregate GDELT sentiment
```bash
uv run --with-requirements requirements.txt \
  execution/fetch_sentiment_gdelt.py \
  --start 2023-01-01 \
  --end 2023-12-31
```

Output:
- `.tmp/sentiment/gdelt/gdelt_raw_YYYYMMDD_YYYYMMDD.parquet`

Stored fields:
- `date`
- `ticker`
- `n_articles`
- `avg_tone`
- `pct_positive`
- `pct_negative`

Implementation details:
- Company matching uses a curated alias map for the Nifty 50
- Raw archives are streamed and discarded after filtering
- Cache is self-annealing at the **local trading-date aggregate** level: reruns skip dates already present in the parquet
- Local trading day is assigned using **4:00pm IST** cutoff:
  - rows from GDELT batches after 4:00pm IST roll into the next trading date

### 2. Build rolling sentiment features
```bash
uv run --with-requirements requirements.txt \
  execution/compute_sentiment_features.py \
  --raw-file .tmp/sentiment/gdelt/gdelt_raw_20230101_20231231.parquet \
  --start 2023-01-01 \
  --end 2023-12-31
```

Output:
- `.tmp/sentiment/sentiment_features_YYYYMMDD_YYYYMMDD.parquet`

Feature set:
- `sentiment_5d`
- `sentiment_21d`
- `sentiment_chg_5d`
- `n_articles_21d`

Construction rules:
- Reindex to the Nifty trading calendar using `^NSEI`
- Fill missing `n_articles` with `0`
- Keep missing daily tone as neutral `0` when rolling the features
- Coverage filter:
  - if `n_articles_21d < 2`, set the sentiment level / change features to `0`
  - interpretation: silence = no view, not missing alpha
- Time-series z-score all features with a rolling 252-day window

### 3. Run factor research with extra sentiment signals
```bash
uv run --with-requirements requirements.txt \
  execution/run_factor_research.py \
  --universe nifty50 \
  --skip-steps fetch,signals \
  --extra-signals-file .tmp/sentiment/sentiment_features_20230101_20231231.parquet
```

This merges the sentiment columns into the existing price-signal matrix before decay, correlation, and quintile analysis.

## Recommended starting point

Start with a 1-year pilot:
- `2023-01-01` to `2023-12-31`

Reason:
- verifies GDELT coverage and company alias quality quickly
- keeps the archive request count manageable
- surfaces whether sentiment has any detectable IC before attempting a long backfill

## Interpretation guide

### Strong enough to continue
- ICIR `>= 0.20` at 5d, 10d, or 21d

### Borderline
- ICIR `0.15` to `0.20`
- only continue if the factor-correlation matrix shows low overlap with the existing momentum / RSI / MA features

### Stop
- ICIR `< 0.15`
- document result in the universe research directive and do not wire into production

## Known constraints

1. The public GDELT archive is operationally expensive because it is exposed as many intraday files, not daily snapshots.
2. Organization matching is heuristic and depends on a curated alias map.
3. GDELT tone is general article tone, not explicitly finance-trained sentiment.
4. Smaller Nifty names may have sparse coverage; the 21-day article-count filter is intended to neutralize those cases.

## Phase 2 status

Not enabled by default.
Only proceed to live RSS ingestion / Ridge integration after Phase 1 clears the standard factor gate.
