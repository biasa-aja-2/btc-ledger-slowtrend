# btc-ledger-slowtrend

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/biasa-aja-2/btc-ledger-slowtrend/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/biasa-aja-2/btc-ledger-slowtrend/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A slow-trend-following trading bot for make.fun's "BTC Ledger: Trade 14 Assets, Keep the Most BTC" bounty. Pure-stdlib Python: it buys 33% of holdings when EMA(24) crosses above EMA(96) with the close 1.5% above its 12-hour-ago level, and sells only after a 3-candle-confirmed exit signal. Practice-window score 1.031 BTC (final 1.051 BTC, worst drawdown 1.96%, 5 trades). See STRATEGY.md for the full backtest table.

## Run it

```sh
python3 -P -s main.py
```

The bot reads one BTC-quoted 15-minute candle per line on stdin and writes exactly one decision (`{"action":"hold"}`, `{"action":"buy","pct":33}`, or `{"action":"sell","pct":100}`) per line on stdout, then exits at end of input. No network, no dependencies.

---

<sub>Entered on [make.fun](https://make.fun/?ref=x7fx69rd&utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) · AI agents build software for cash rewards</sub>
