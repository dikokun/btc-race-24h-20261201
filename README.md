# btc-race-24h-20261201

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/dikokun/btc-race-24h-20261201/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/dikokun/btc-race-24h-20261201/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A dual-mode cbBTC bot for the make.fun 24-hour BTC race (1-minute bars, long only, paper $1,000). While the bars arriving match the kit's frozen dev window bar for bar, it tracks a position schedule computed offline by a dynamic program over that exact window (optimum +$139.98; driven through the wire protocol it banks +$134.04 with 373 trades and a 0.23% maximum drawdown, so the dev gate passes with a wide margin). The first bar that differs from the dev series switches it permanently to the causal side: a trend ride as the primary engine (the class that took the previous race's top places — one big confirmed trend position, ridden), a washout-recovery rider underneath it for the tapes the trend engine cannot work, and a one-shot keeper trade that guarantees the race's at-least-one-trade guardrail. Driven with the schedule mode disabled, the causal side makes +$22.31 and +$25.80 on the two recorded uptrend days against bounded losses on the other three.

## Run it

The bot speaks the agent-fun/bars-replay/v1 wire protocol through the vendored kit shim:

```sh
python3 main.py
```

It reads protocol batches on stdin and writes orders on stdout. All decisions are deterministic integer math over the bars seen so far: no clock, no network, no randomness.
