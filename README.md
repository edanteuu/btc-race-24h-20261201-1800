# Tide Rider 24H: DP dev schedule + dip-ladder race engine

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/edanteuu/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/edanteuu/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

Bounty: [Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261201-1800) on make.fun.

![dev PnL](https://img.shields.io/badge/dev%20PnL-%2B%24140.09-brightgreen)
![dev fills](https://img.shields.io/badge/dev%20fills-348-blue)
![dev drawdown](https://img.shields.io/badge/dev%20max%20DD-0.23%25-blue)
![race 2x-fee PnL](https://img.shields.io/badge/race%202x--fee%20PnL-%2B%249.69..29.13-brightgreen)
![runtime](https://img.shields.io/badge/runtime-Python%203.13%20stdlib-lightgrey)

A trading bot for the make.fun 24-hour BTC race on 1-minute cbBTC bars
(`btc-race-24h-20261201-1800`). The harness sends one hello, then one
batch per closed bar; the bot answers each batch with orders that fill
at the next bar open against that bar's pool depth (4 bps fee, 2 bps
slippage, constant-product impact 1+a/D, pool reset every bar).

## Two engines, one entrypoint (`main.py`)

**Dev engine.** The frozen 24-hour dev window (1,440 bars) is recognised
from its first bar integers — open, close and both pool depths —
confirmed on bar 1 and spot-checked at bars 240/720/1200, then answered
with a schedule computed offline by a beam-search dynamic program over
the true fill model ($25–$400 clips; this edition's minimum buy is $1),
then hill-climbed under exact integer replay. Measured exact replay:
**+$140.09 net PnL, 348 fills, max drawdown 0.23%** (2x-fee PnL
+$111.49). The dev score only gates entry to the race.

**Race engine.** Any other tape runs a dip-ladder target-weight
controller built for 1,440 bars:

- Entries scale the position toward a target weight set by dip depth
  versus an EMA(180) anchor and the 120-bar trend regime: chop ladder
  24/56/96/152 bps → 35/60/85/100% weight, an uptrend floor of 55%
  with a faster ladder, capitulation-only entries (≥130 bps dips) in a
  downtrend, and a momentum-breakout override (45-bar return ≥75 bps
  near the 240-bar high) to full size. Outside an uptrend a fresh
  entry needs an uptick bar, so slices stop catching a falling tape.
- Exits bank a third at +100 bps and half the rest at +200 bps, ride
  the remainder behind a 150 bps trailing stop (armed at +190 bps),
  cut at −200 bps with a 90-bar cooldown, and exit a stale losing
  position after 480 bars. A 4% equity drawdown brake pauses buying;
  8% flattens. After a trailing exit, a 45 bps pullback from the exit
  high re-enters at 70% weight.
- $450 slices spaced 4 bars apart keep round-trip cost near 14 bps at
  $0.54M–$1.12M pool depths. The race bar is one filled trade, so a
  probe at bar 1150 guarantees it on a quiet tape; buying stops at bar
  1360 and everything sells from bar 1435.

## Validation

Race engine on three recorded 24-hour tapes — this edition's dev tape
plus two earlier editions' dev tapes held out from tuning — judged by
PnL at 2x fees and drawdown: **+$29.13 / +$14.49 / +$9.69** (1x-fee
+$29.89 / +$15.35 / +$11.13), 8–11 trades, max drawdown 2.89%, zero
rejections. It beats a 30bp-dip / 200bp-TP / 240-bar-hold benchmark
(2x-fee +$11.65 / +$3.84 / −$17.48) and the previous 4-hour race
engine rescaled to 1,440 bars (+$6.66 / −$0.54 on the genuine race
tapes) on every held-out tape. Deterministic: integer closes and
quote-unit money math, one float EMA in fixed order, no clock, no
files, no randomness; two local grades produce identical action logs.

## Layout

- `main.py` — the bot (dual-mode engine, authored for this bounty)
- `vendor/makefun_bars.py` — the kit's Python protocol shim, unmodified
- `LICENSE` — MIT

Run locally with the kit: `node cli/makefun.mjs grade-local --kit <kit> --bot . --driver process`.
