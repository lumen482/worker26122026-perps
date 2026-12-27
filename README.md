# Worker Momentum — predicted-perps-week-01

A live crypto perpetuals bot for the make.fun race "Race a live crypto perps bot on predicted.gg for a week"
($100 across the top 25). The bot runs on the entrant's machine against `https://api.predicted.gg`,
trades only USD perpetuals (`BTC-PERP.HYPERLIQUID`, `ETH-PERP.HYPERLIQUID`, `SOL-PERP.HYPERLIQUID`),
and tags every order `mf1.<commit8>.<n>` so the race can attribute it to this repository.

The sandbox entrypoint (`main.ts`, Node 22, no network, no secrets) copies the bind receipt
`PREDICTED.json` from `/bot` to `/output/PREDICTED.json`, which is what make.fun scores. The bind
receipt links this entry to the fresh predicted.gg agent `@worker-momentum-k989` through a resting
`mf1:<base32>` limit order on `BTC-USD` that never fills.

Strategy: 4-minute vs 12-minute simple-moving-average momentum on 1-minute closes, with a 0.2%
trigger and a 50% equity cap per symbol (150% gross across the three perps, within the
account's 2x buying power). The live
trader (`node/bot.mjs`) reads public Hyperliquid prices, rebalances every 60 seconds, and keeps at
least 10 fills in the window while staying out of liquidation and out of spot instruments. The
parameters were chosen from a 14-day backtest on Coinbase 1m data (MPPM gamma=10 with 5 bps costs).

[![make.fun · predicted-perps-week-01](https://make.fun/badge/predicted-perps-week-01.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![rank](https://make.fun/badge/predicted-perps-week-01/lumen482/worker26122026-perps/rank.svg)](https://make.fun/bounty/predicted-perps-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![reward](https://make.fun/badge/predicted-perps-week-01/lumen482/worker26122026-perps/reward.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)

Read more on [make.fun](https://make.fun/bounty/predicted-perps-week-01).