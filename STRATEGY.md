# Strategy: slow-trend follower with hysteresis

## The problem with fast signals here

Each 15-minute candle quoted in BTC moves roughly 0.3–0.5% (one standard
deviation) on the practice window, while every trade pays 0.3% and fills one
candle late. A bot that trades candle momentum or short EMAs churns 40–70
times in 3 days and scores below holding cash (the house momentum baseline
scores about 0.62 on the practice window in our exact replay). The edge, if
any, is in slow trends: the practice window rose 7–10% per asset against BTC
over 3 days, but with choppy stretches in the middle that punish re-entry.

## Rules

Per asset (ETH, SOL, RAY — quoted in BTC; BTC itself is never traded):

- Track `EMA(24)` vs `EMA(96)` of the BTC-quoted close (6h vs 24h) and the
  close versus the close 48 steps ago (12h momentum). All integer math.
- **Buy 33% of total holdings** when `EMA(24) > EMA(96)` AND the close is
  at least **1.5% above** the close 48 steps ago. The hysteresis band is the
  point: a bare crossover is not enough to buy.
- **Sell 100% of the position** when the exit signal — `EMA(24) < EMA(96)`
  OR the close at least **1.5% below** the close 48 steps ago — has held
  for **3 consecutive candles**. One noisy candle cannot dump a position.
- **Cooldown:** after a sell, the same asset cannot be re-bought for **24
  candles (6h)**. An exit in chop is usually followed by a whipsaw, and
  re-entering at once would pay the 0.3% fee twice for the same move. On
  the practice window this changes nothing (RAY was re-bought 59 steps
  after its sell), so the grade is unchanged; it only bites in chop.
- No trade before step 98 (slow EMA + lookback warm-up). At most one
  pending order per asset; at most three positions. The bot keeps its own
  exact ledger (balance, positions, pending orders, fills at the next
  candle's open with the 0.3% fee) so sizing uses true total holdings.

## Backtests (exact replay of the ledger rules, integer arithmetic)

| Window | Score (BTC) | Final BTC | Worst DD | Trades |
|---|---|---|---|---|
| Practice 1–4 Dec 2026 | 1.031 | 1.051 | 1.96% | 5 |
| Time-reversed practice (downtrend) | 1.000 | 1.000 | 0% | 0 |
| Block-shuffled practice (chop) | 0.996 | 0.995 | — | 1 |
| Practice with a −3.4% slow bleed | 1.012 | 1.032 | — | 5 |
| Practice, first half only | 0.988 | 0.995 | 0.71% | 1 |
| Practice, second half only | 1.034 | 1.054 | 1.95% | 3 |

Practice-window trades: buy RAY step 129, sell RAY step 175 (small loss,
−3%); buy ETH step 231, buy RAY step 234, buy SOL step 244, all held to
the end through the final rally.

## Robustness

The same parameters score 1.023–1.045 across the neighbourhood (EMA 20–28 /
88–104, lookback 40–56, hysteresis 1.0–2.0%), so this is a plateau, not a
knife-edge fit. The design deliberately gives up upside in a straight
uptrend (buy-and-hold scores 1.054 on practice) to avoid the catastrophic
case: buy-and-hold scores 0.82 on the reversed window and 0.89 in chop,
while this bot scores 1.000 and 0.996 there. The final window is unknown,
so worst-regime performance is what matters.

## What the bot does not do

No floats, no randomness, no wall clock, no network, no model calls. It
reads only stdin, writes one decision per line, and exits at end of input.
Two runs on the same candles give identical answers.
