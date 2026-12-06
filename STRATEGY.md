# Strategy

## Idea

The score is `final BTC × (1 − worst drawdown)`, so a trade must earn more than the drawdown it risks.
In the practice window the three BTC-quoted ratios (ETH, SOL, RAY) move in short trends with a lot of
15-minute noise: flipping position on every candle (the kit's momentum baseline) whipsaws, pays the 0.3%
fee on every flip, and ends far below 1 BTC. This bot therefore trades rarely and lets winners run:

1. **Enter on strength.** When a candle closes up (`close > open`) and the bot holds none of that asset,
   buy **33% of total holdings**. One up-candle is the whole entry signal — no multi-candle confirmation,
   because every extra confirmation step is a fill a step later at a worse open.
2. **Exit on a trailing stop, not on a down candle.** While holding, track the highest close since entry
   (the peak starts at the fill candle's open). Sell **100%** when the close falls **4%** below that peak.
   A single down candle never exits a position; only a real give-back does.
3. **Otherwise hold.** No other signal exists: no cross-asset allocation, no leverage, no re-entry timer.
   At most three positions (one per asset); the three buys of one step total 99% of holdings, inside the
   BTC balance, so no buy is rejected for insufficient funds.

## Why these numbers

Tuned only on the kit's practice window (1–4 Dec 2026, 288 steps), then checked for stability:

| variant | practice score | final BTC | worst drawdown | trades |
| --- | --- | --- | --- | --- |
| hold (never trades) | 1.000000 | 1.000000 | 0.00% | 0 |
| kit momentum baseline (buy 20% on up, sell all on down) | 0.620892 | 0.787967 | 21.20% | 440 |
| this bot: trail 4%, buy 33% | **1.061163** | 1.086226 | 2.31% | 5 |

The grid around it is flat, not a sharp peak: trail 3–5% × buy 25–33% all score 1.037–1.061, and the
strategy stays sane on each half of the practice window separately (first half 0.982, second half 1.027,
each from a fresh 1 BTC). The 4% / 33% point is the middle of that plateau, chosen for robustness rather
than for being the single best cell. The final window (11–14 Dec 2026) is different data, so no practice
number is a promise — the design goal is simply: few trades, small drawdown, no blow-up mode.

## Mechanics the bot tracks

- It never sees balances. It infers its own position from its own decisions: an order decided on an
  asset's line fills at the open of that asset's next candle, so when the next line closes exactly 15
  minutes later the order filled (a buy leaves it holding, with entry = that candle's open; a sell of
  100% leaves it holding none). A later line means the order was rejected (no candle) and nothing changed.
- Prices are compared as exact integers (pBTC strings parsed to Python `int`); no float ever touches a price.
- A line it cannot parse is answered `hold`, so it stays in lockstep whatever arrives.
- Deterministic: no randomness, no clock, no network. Two runs on the same candles give the same decision
  on every line.
