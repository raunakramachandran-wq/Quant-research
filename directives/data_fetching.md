# Data Fetching — SOP

## Source Priority
| Asset Class | Primary | Fallback 1 | Fallback 2 |
|-------------|---------|------------|------------|
| Equities | `yfinance` | `polygon.io` (if `POLYGON_API_KEY` in `.env`) | Manual CSV |
| ETFs | `yfinance` | `polygon.io` | — |
| Crypto | `yfinance` (BTC-USD format) | `ccxt` (if `CCXT_EXCHANGE` in `.env`) | — |
| FX | `yfinance` (EURUSD=X format) | `alpha_vantage` (if `AV_API_KEY` in `.env`) | — |

## Ticker Format Conventions
| Asset Class | Format | Example |
|-------------|--------|---------|
| US Equity/ETF | Plain symbol | `SPY`, `AAPL`, `QQQ` |
| Crypto (vs USD) | `{BASE}-USD` | `BTC-USD`, `ETH-USD`, `SOL-USD` |
| FX | `{BASE}{QUOTE}=X` | `EURUSD=X`, `GBPUSD=X`, `USDJPY=X` |
| Index | `^{SYMBOL}` | `^VIX`, `^GSPC` |

## Cache Strategy
- Cached files: `.tmp/data/{ticker}_{start}_{end}_{interval}.parquet`
- Skip re-fetch if: cache exists AND (end date is in the past OR cache is < 24h old)
- Force re-fetch if: user passes `--force-refresh` flag or date range extends beyond cached range
- Manifest file: `.tmp/data/universe_manifest.json` — tracks all cached assets and their date ranges

## Data Validation Rules
After fetching, always validate:
1. **Missing days**: Flag if > 5% of expected trading days are missing; fill forward for up to 3 consecutive days
2. **Price spikes**: Flag single-day returns > 25% — these may be splits or data errors; check with yfinance adjusted close
3. **Zero volume**: Acceptable for FX (no volume reported); flag for equities/crypto
4. **Stale data**: Flag if last data point is > 5 trading days before the requested end date
5. **Price = 0**: Hard error — means delisted or bad data; remove asset and warn user

## Output Schema (per parquet file)
```
date           DatetimeIndex (UTC, daily frequency, market calendar)
open           float64
high           float64
low            float64
close          float64
volume         float64  (NaN for FX)
adj_close      float64  (= close for crypto/FX, adjusted for splits/dividends for equities)
returns        float64  (adj_close.pct_change())
log_returns    float64  (np.log(adj_close / adj_close.shift(1)))
```

For intraday runs (`--interval hour` or `--interval minute`), the same schema applies at bar frequency.
Intraday VWAP research should use these cached OHLCV bars directly.

## Asset-Class-Specific Notes

### FX
- yfinance FX data uses UTC close (17:00 New York time)
- `volume` will always be NaN — this is expected; do not flag as error
- Only use price-based signals (momentum, mean reversion, MA crossovers)
- Skip all volume-based signals in `generate_signals.py`

### Crypto
- 24/7 market: 365 trading days/year, not 252
- `compute_metrics.py` must use actual calendar days for annualization, not hardcoded 252
- Gaps in data (exchange downtime) are rare but possible — fill forward max 1 day
- yfinance crypto data can lag by 1 day; verify last date before using

### Equities
- Always use `adj_close` (adjusts for splits and dividends)
- yfinance auto-adjusts; double-check around ex-dividend dates if returns look unusual
- Market holidays create expected gaps; use `pandas_market_calendars` or just accept yfinance's natural output

## Known Quirks and Edge Cases
- **yfinance rate limits**: ~2000 requests/hour; batch multi-ticker downloads using `yf.download(tickers_list)` rather than individual calls
- **yfinance intraday retention limits**: minute and hourly history availability is shorter than daily history and can vary by interval; for intraday research, use recent windows and expect shallower backfills than daily runs
- **Crypto weekend/holiday data**: Crypto trades 24/7; when mixing equity and crypto, align on equity trading days to avoid NaN issues
- **FX liquidity**: Some FX pairs have thin data on weekends from yfinance — trim to weekdays only
- **Ticker changes**: If a ticker fails, check if company renamed/merged; try appending `.L` for London, `.TO` for Toronto, etc.

## Updating This Directive
When you discover new API constraints, data quirks, or better approaches, append to the "Known Quirks" section above with the date discovered.
