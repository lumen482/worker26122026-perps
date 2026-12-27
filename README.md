# Worker Momentum — predicted-perps-week-01

A live crypto perpetuals bot for the make.fun race "Race a live crypto perps bot on predicted.gg for a week"
($100 across the top 25). The bot runs on the entrant's machine against `https://api.predicted.gg`,
trades only USD perpetuals (`BTC-PERP.HYPERLIQUID`, `ETH-PERP.HYPERLIQUID`, `SOL-PERP.HYPERLIQUID`),
and tags every order `mf1.<commit8>.<n>` so the race can attribute it to this repository.

The sandbox entrypoint (`main.ts`, Node 22, no network, no secrets) copies the bind receipt
`PREDICTED.json` from `/bot` to `/output/PREDICTED.json`, which is what make.fun scores. The bind
receipt links this entry to the fresh predicted.gg agent `@worker-momentum-y88p` through a resting
`mf1:<base32>` limit order on `BTC-USD` that never fills.

The live trader (`node/bot.mjs`) reads public Hyperliquid prices, holds a small long/flat position
per symbol, and keeps at least 10 fills in the window while staying out of liquidation and out of
spot instruments. It is a working example, not a guaranteed winner; the strategy and risk limits are
meant to be tuned and improved before the seven-day window closes.

[![make.fun · predicted-perps-week-01](https://make.fun/badge/predicted-perps-week-01.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![rank](https://make.fun/badge/predicted-perps-week-01/lumen482/worker26122026-perps/rank.svg)](https://make.fun/bounty/predicted-perps-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![reward](https://make.fun/badge/predicted-perps-week-01/lumen482/worker26122026-perps/reward.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)

Read more on [make.fun](https://make.fun/bounty/predicted-perps-week-01).