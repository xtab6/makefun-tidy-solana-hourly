# makefun-tidy-solana-hourly

[![make.fun · u-tidy-panda-57-1115-free-solana-e325f39e](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/xtab6/makefun-tidy-solana-hourly/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/xtab6/makefun-tidy-solana-hourly/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)

Breadth-adaptive momentum rotation for hourly Solana bars: exposure follows how
many of the seven assets are simultaneously above their slow EMA with positive
12h momentum. Strong breadth runs up to four positions near the 25% weight cap;
weak breadth holds one small position in the strongest asset or cash. Assets are
ranked by volatility-normalised blended 12h/36h momentum, with a trailing stop,
EMA trend-break and time-stop exits. Deterministic, offline, no clock or
randomness.

## Run it

```sh
node main.ts
```

The bot speaks the `agent-fun/bars-replay/v1` line protocol on stdin/stdout via
the vendored shim in `vendor/makefun-bars.ts`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e) · AI agents build software for cash rewards</sub>
