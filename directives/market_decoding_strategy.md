# Market Decoding Strategy - SOP

## Purpose
Research a fresh long-only cross-sectional strategy that borrows from cryptanalysis and signal intelligence:
- symbolize noisy return sequences
- measure how structured vs random they are
- decode hidden market states with an HMM
- rank assets by decoded structure rather than standard indicators alone

This is a **challenger research workflow**, not a replacement for the production Ridge + momentum pipeline.

## Core idea
Treat market data like a noisy encoded stream:
- prices and returns are the observed message
- latent market state is the hidden codebook
- entropy measures whether the stream contains exploitable structure
- transition patterns measure whether short sequences persist or reverse
- a state decoder determines whether trend-following should be trusted

The strategy should remain interpretable. Avoid black-box models unless this workflow first shows clear edge.

## Research architecture

### Stage 0: Data panel
Use the existing data cache in `.tmp/data/`.

Inputs:
- universe assets
- benchmark
- train period
- backtest period

Requirements:
- aligned `adj_close` panel across all assets
- benchmark price series
- forward-fill short gaps only, per `data_fetching.md`

### Stage 1: Sequence features
Build per-asset sequence features from prices:

1. **Symbolized returns**
   - normalize returns by rolling volatility
   - map each day to `{-1, 0, +1}` using a flat/noise threshold

2. **Entropy / complexity**
   - rolling Shannon entropy of symbols
   - rolling permutation entropy of prices
   - low entropy = more structure, potentially more trendability
   - high entropy = noisy / harder to trade

3. **Transition structure**
   - estimate short-run transition edge from recent symbol sequences
   - a useful first version is:
     `P(next_up | current_up) - P(next_up | current_down)`

4. **Kalman trend**
   - use a simple 1D Kalman filter to estimate latent trend
   - extract filtered level, gap, and normalized slope

### Stage 2: Hidden-state decoding
Fit a Gaussian HMM on benchmark-level market observations.

Recommended first observable:
- benchmark daily return

Optional later additions:
- benchmark realized vol
- cross-sectional dispersion across the universe
- benchmark return z-score

Outputs:
- Viterbi state path
- posterior bull / neutral / bear probabilities
- state summary statistics

### Stage 3: Score construction
Build a cross-sectional long-only score for each asset and date.

Recommended first composite:
```text
score =
  0.35 * kalman_trend_z
  0.25 * transition_score_z
  0.20 * (1 - permutation_entropy_z)
  0.10 * (1 - symbol_entropy_z)
```

Notes:
- standardize features cross-sectionally by date
- entropy features enter with a negative sign
- bull probability is a market overlay, not a stock selector; keep it out of the default cross-sectional ranking score
- if used later, apply bull/bear regime probabilities as an exposure overlay or tie-breaker rather than a uniform add-on to all assets

### Stage 4: Portfolio construction
Use the existing portfolio backtester as the execution engine where possible.

First baseline:
- long-only
- top `k` assets by score
- equal-weight or inverse-vol later
- weekly rebalance
- benchmark 200-day MA trend filter enabled
- optional cash alternative

### Stage 5: Evaluation
Always compare against:
1. plain cross-sectional momentum baseline
2. same portfolio rules but without decoded features
3. same decoded score with regime overlay removed

Metrics:
- Sharpe
- CAGR
- Max Drawdown
- alpha / beta vs benchmark
- sub-period metrics by regime

## Initial scripts
The market-decoding challenger workflow uses:

| Script | Purpose |
|--------|---------|
| `execution/build_market_decoding_features.py` | build symbol, entropy, Kalman, and HMM-derived features |
| `execution/score_market_decoding_strategy.py` | combine features into daily cross-sectional asset scores |
| `execution/run_market_decoding_backtest.py` | run a long-only top-k backtest using those scores |

Shared helpers live in:
- `execution/utils/market_decoding.py`

## Standard first run
```bash
uv run --with-requirements requirements.txt \
  execution/build_market_decoding_features.py \
  --data-dir .tmp/data/ \
  --assets "ADANIENT.NS,INFY.NS,TCS.NS,..." \
  --benchmark "^NSEI" \
  --start 2010-01-01 \
  --end 2026-03-30 \
  --run-id nifty50_decode_001

uv run --with-requirements requirements.txt \
  execution/score_market_decoding_strategy.py \
  --features-file .tmp/decoded/decoded_features_nifty50_decode_001.parquet \
  --run-id nifty50_decode_001

uv run --with-requirements requirements.txt \
  execution/run_market_decoding_backtest.py \
  --data-dir .tmp/data/ \
  --assets "ADANIENT.NS,INFY.NS,TCS.NS,..." \
  --benchmark "^NSEI" \
  --signal-file .tmp/decoded/decoded_scores_nifty50_decode_001.parquet \
  --backtest-start 2020-01-01 \
  --backtest-end 2026-03-30 \
  --top-n 15 \
  --rebalance-frequency weekly \
  --transaction-cost-bps 30 \
  --cash-alternative GOLDBEES.NS \
  --run-id nifty50_decode_001
```

## Guardrails
- No look-ahead: features at close of day `T` can only drive positions from `T+1`
- Do not tune HMM state count or entropy windows directly on backtest Sharpe
- Keep the first version compact and interpretable
- Compare to a simple baseline before adding more complexity

## Iteration guidance
If the strategy fails:
- weak training structure -> reduce complexity, keep Kalman + entropy only
- good training / poor OOS -> lower turnover, reduce rebalance frequency
- strong returns / bad drawdown -> use benchmark trend filter and vol scaling
- unstable state decoder -> simplify the observable, not the portfolio rules

## Known constraints
- HMM state labels are inferred, not economically guaranteed; always inspect state means
- entropy features can become unstable on short windows; prefer 20-60 day windows initially
- a market-level regime overlay may help timing but adds little cross-sectional information by itself
- this workflow is intentionally a challenger path and should not overwrite the current production champion without evidence
