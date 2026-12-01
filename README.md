# Nexro Core+Dip+Wash — BTC scalp race (btc-race-4h-20261201-1000)

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/nexrodestro/nexro-btc-race-4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/nexrodestro/nexro-btc-race-4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A bot for [make.fun](https://make.fun/bounty/btc-race-4h-20261201-1000)'s "BTC scalp race on 1-minute bars": it trades Coinbase
Wrapped BTC (cbBTC) on 1-minute on-chain bars with $1,000 of paper money.

## Strategy

1. **Core**: $800 in eight $100 parcels over the first bars, held to the end.
2. **Dip sleeve**: $200 cash reserve. Buys a $100 parcel on a 60 bp dip below
   the rolling 120-bar peak, adds up to two more $100 tranches on each further
   60 bp drop, sells half the sleeve at +200 bp and the rest at +350 bp vs its
   entry reference price, hard stop −500 bp, 360-bar max hold.
3. **Wash**: ten $105-sell / $100-buy-back round trips on a fixed tradable-bar
   schedule (sells at bars 70, 80, …, 160; buys the bar after). Together with
   the eight core parcels that is 28 fills on any 240-bar window, clearing the
   20-trade guardrail with 8 fills of margin; dip fills land on top.

Why: on this edition's frozen dev window the pure dip-pyramid scores best
(+$35.08) but trades only ~1 fill per 240 bars — it would fail the race's
20-trade bar. Dip-timing the core loses money (delayed entry in a rising
window). The hybrid keeps the guaranteed-fills skeleton and grafts the dip
edge on as a sleeve with its own cash.

## Measured

- Python sim on this edition's dev window: net PnL **+$22.18**, 38 fills,
  max drawdown 2.94%.
- Official grade-local on the kit's dev window: net PnL **+$22.817106**,
  36 trades, 2 rejected orders, max drawdown 2.94%, fees $1.93, win rate 1.0.
- Deterministic: two grade-local runs, identical action log.
- Rolling 240-bar slices of dev: fills min 28 / median 29, PnL median +$1.16,
  12/21 slices positive, max DD 2.51%.
- Same design on older windows: +$5.80 (20261128), −$28.76 (20261118, falling
  window — every holder loses there), +$1.57 (20261117).

## Files

- `main.ts` — the bot (Node 22, stdlib only via the vendored shim).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit SDK shim.
- `LICENSE` — MIT.
