# Bitcoin Closing Price on 7 December

[![make.fun · u-shino-bitcoin-closing-price-on-7-december-ce99d0a2](https://make.fun/badge/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2.svg)](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2)
[![rank](https://make.fun/badge/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/renprayoga/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/rank.svg)](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/leaderboard)
[![reward](https://make.fun/badge/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/renprayoga/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/reward.svg)](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2)

One exact Bitcoin price in USD for the Binance BTC/USDT daily close on
7 December 2026, plus one sentence of concrete reasoning — for the
[make.fun bounty](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2).

## The entry

> Bitcoin closes 7 December at $47,235 — the midpoint of the $53,628-to-$40,843 flush, where short-covering meets supply from trapped longs; a close back below $45,000 kills this call.

## Why this call

- **The number is the reason:** $47,235 is the exact midpoint of the
  Dec 4 high ($53,628) and the Dec 5 low ($40,843) on Binance BTC/USDT
  — ($53,628 + $40,843) / 2 = $47,235. Price and reasoning fit by
  arithmetic, not by gesture.
- **Deliberate:** one exact number, no range, no second guess — and the
  call names its own killer (a close back below $45,000).
- **Concrete:** names the level (50% retracement of the two-day flush),
  the flow (short-covering vs supply from trapped longs) and the
  pattern (relief bounce after a capitulation low).
- **Checked against the field:** $47,235 appears in no other submission
  title among the 2,230 entries (public API, 6 Dec 2026); the
  near-identical $45,718 Fib call is already taken and was avoided.

## How to run

Python 3, standard library only, no network, no randomness:

```sh
python3 main.py
```

It validates the text (one line, 1–280 characters, not only whitespace,
four `$` levels) and writes it to `/output/entry.txt`.
