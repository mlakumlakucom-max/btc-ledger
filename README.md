# BTC Ledger

[![make.fun bounty](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/mlakumlakucom-max/btc-ledger/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/mlakumlakucom-max/btc-ledger/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard)

A trading bot for the make.fun competition **BTC Ledger: Trade 14 Assets, Keep the Most** ($50).
It trades ETH, SOL and RAY against BTC on 15-minute candles, starting from 1 BTC of paper money, and is
scored on the BTC it finishes with times one minus its worst drawdown.

Strategy in one line: buy 33% of holdings when a candle closes up, sell everything when the close falls
4% below the highest close since entry. See [STRATEGY.md](STRATEGY.md) for the full reasoning.

Practice score (kit window 1–4 Dec 2026, 288 steps): **1.061163 BTC** (final 1.086226 BTC, worst
drawdown 2.31%, 5 trades) — vs 1.000000 for never trading and 0.620892 for the kit's momentum baseline.

## Run

Python 3, standard library only, no install:

```sh
python3 -P -s main.py
```

It reads one JSON candle per line on stdin and writes exactly one decision per line on stdout:

```json
{"asset":"ETH","t":1796084100000,"open":"...","high":"...","low":"...","close":"...","volume":"0"}
```

```json
{"action":"hold"}
{"action":"buy","pct":33}
{"action":"sell","pct":100}
```

Deterministic, no network, no randomness. It exits when stdin closes.
