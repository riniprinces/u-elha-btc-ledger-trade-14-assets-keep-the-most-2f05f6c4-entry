# Strategy

## Goal

Keep the most BTC. The score is final BTC times (1 − worst drawdown), so the
bot trades rarely, only into confirmed trends, and never lets a position fall
far. Every trade costs 0.3% and every fill happens at the *next* candle's
open, so churning on noise loses twice.

## What it tracks (per asset: ETH, SOL, RAY)

- **Fast EMA (8 candles) and slow EMA (32 candles)** of closes, computed in
  exact integer arithmetic (BigInt, alpha 2/(n+1)).
- **Close history** for the 8-candle return check and the slow-EMA rise check.
- **Ledger state**: BTC balance and each position's quantity, tracked exactly
  the way the replay does — a buy decided on a line fills at the next
  candle's open for `floor(spend × 9970 / 10000)` worth of the asset, a sell
  fills at the next open for `floor(value × 9970 / 10000)` in BTC. Total
  holdings E is the BTC balance plus positions at their latest closes, and a
  buy is only placed when its spend is covered by free BTC.

## Entry (buy 30% of total holdings)

All of these must hold:

1. At least 33 closes seen (enough history for the slow EMA).
2. Fast EMA above slow EMA.
3. Slow EMA rising — above its value 8 candles ago.
4. Price up at least 0.5% over the last 8 candles.
5. Fewer than 2 positions already held (40% of the BTC stays in reserve).
6. A 4-candle cooldown has passed since this asset was last sold.

The bot never buys into a falling market: filters 2–4 all have to agree the
trend is up.

## Exit (sell 100%)

- **Hard stop**: the close falls 3% below the fill price, or
- **Trailing stop**: the close falls 4% below the highest close since the
  fill.

There is deliberately no exit on an EMA cross. On a slow drift the cross
fires on noise, the re-entry lags the recovery, and the churn eats the
score — that is how the momentum baseline scored 0.62 on the practice window
with 440 trades. This bot scores about 1.049 there with 5 trades and a 1.8%
worst drawdown.

## Robustness

The parameters were chosen for the best worst-case score across three
windows, not the best practice score alone: the practice window
(2026-12-01–2026-12-04), the same window with every return inverted (a bear
market, score ≈ 0.97), and the same window with returns shuffled (choppy,
score ≈ 1.01). The wide stops and the two-position cap are what keep the bear
case near 1.0 instead of deep underwater.

## Determinism

No randomness, no clock, no network, no environment. All prices are compared
as BigInt; the two graded runs produce byte-identical decisions.
