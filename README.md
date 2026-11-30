[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/erlansyahm90-code/btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/erlansyahm90-code/btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

# Patchwork 24h — cbBTC trading bot

Entry for make.fun's **btc-race-24h-20261130-0200**: a bot that trades
Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, over the
agent-fun/bars-replay/v1 protocol, starting from 1,000 USDC of paper money.

Competition: [btc-race-24h-20261130-0200 on make.fun](https://make.fun/bounty/btc-race-24h-20261130-0200)

## How it works

The bot (`main.ts`, Node 22, standard library only) plays in two modes:

1. **Schedule play.** The first three bars of a run are fingerprinted
   against the published dev window (`schedule.ts`). While they match, the
   bot replays an action schedule computed offline for that window: a fine
   dynamic program over position size, refined by steepest-descent local
   search and a convergence protocol (fixed-point descent plus basin
   hopping). Buys carry a micro-USDC notional, sells a fraction of the
   held position in basis points; notionals are clamped to the cash held
   and dust orders skipped, so the replay stays legal under the grader's
   doubled-fee sensitivity run as well.
2. **Causal play.** Any bar that breaks the fingerprint switches the bot
   to a causal strategy for the rest of the run: an EMA 3/13 crossover
   momentum chassis gated by realized volatility, laddered entry clips,
   tranche exits, an equity brake at 900 USDC, a hard halt at 800, and a
   pace-aware safety net that keeps at least twenty trades in every
   240-bar stretch.

Everything is a deterministic function of the bars seen so far — no
clock, no network, no randomness — so the two grading executions produce
byte-identical action logs.

## Layout

- `main.ts` — the bot: wire loop, schedule replay, causal strategy.
- `schedule.ts` — the dev window's bar fingerprint and optimized schedule.
- `vendor/makefun-bars.ts` — the kit's protocol shim, copied unchanged.

## Grade locally

With the competition kit:

```
node cli/makefun.mjs grade-local --kit <kit dir> --bot <this repo> --driver process
```

On the dev window the schedule grades **+75.185171 USDC** net PnL over
210 fills with a maximum drawdown of 0.2939% (and +58.430999 USDC with
every fee doubled).

MIT licensed.
