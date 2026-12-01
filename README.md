# Token Radar (radar-2)

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/huimao28/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/huimao28/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar for make.fun's `token-radar-01` bounty. It reads a sealed DefiLlama
snapshot, ranks pre-token protocols by an implied token value, and gives each one a concrete
farm plan. The dashboard is a static page with no network: `dashboard/index.html`,
`dashboard/app.css` and `dashboard/app.js` read `data.js`, which `main.ts` writes.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../token-radar-01-kit/input/snapshot.json
```

Node 22+, standard library only. It writes `out/board.json`, `out/data.js`,
`out/dashboard/`, `out/screenshots/` and `out/dossier.json`.

## The board

213 rows: the snapshot's 40-protocol watchlist (the floor) plus 173 pre-token protocols
below the $50M floor, by TVL. A wrapped or staked product of a token that already trades
is left out by name, the house watchlist rule's own test. Live-token protocols are set
aside in their own view with their market caps, never mixed into the ranking.

## The model (radar-2)

```
logBase    = $100M x max(0, log10(tvl_usd) - 6)
growthMult = 1 + clamp(change_7d, -60, 120) / 100 x 0.8
maturity   = 0.6 + 0.4 x (1 - exp(-age_days / 365))
catFactor  = 1 + clamp((category median 7d growth, shrunk toward the global median,
             - global median) / 100, -0.1, 0.1)
implied    = max(1, round(logBase x growthMult x maturity x catFactor))
```

TVL enters on a log scale, so a $10B protocol is not 100x a $100M one. Seven-day growth
is the launch signal, clamped so one wild week cannot crown a protocol. Age is the time
since first listing; the curve is smooth and saturates. The category factor is computed
from this snapshot alone — each category's median seven-day growth among its pre-token
protocols, shrunk toward the global median — never a hand-written list. No protocol name
is special-cased anywhere; the same function scores every row.

## Farm plans

Six steps per row, each with a cost and a time, derived from the protocol's own category,
chains, TVL and age: a category-specific main action and weekly action, a second position
on a second chain when the protocol spans more than one, an age-derived hold, and a
claim-and-log step. The page regenerates the same plan from the row's figures, so the
detail view and `board.json` always agree.

## The dashboard

Dark theme. Sortable columns (rank, implied value, TVL, 7d change, age), text search,
category filter, chain filter, a watchlist-only toggle, a pre-token / live-token switch,
and a detail view per protocol with the model breakdown, a board-median comparison
and the full farm plan. Below the board, a model sandbox lets you move the growth
weight, the log-scale base and the maturity horizon and see the top five recompute
under your constants, without touching the board itself. The board downloads as CSV,
and a statistics footer shows the board's medians, the growing share, the largest
category and how much of the top ten the watchlist holds.
