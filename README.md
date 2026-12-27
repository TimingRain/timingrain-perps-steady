# timingrain-perps-steady

[![make.fun · predicted-perps-week-01](https://make.fun/badge/predicted-perps-week-01.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![rank](https://make.fun/badge/predicted-perps-week-01/TimingRain/timingrain-perps-steady/rank.svg)](https://make.fun/bounty/predicted-perps-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![reward](https://make.fun/badge/predicted-perps-week-01/TimingRain/timingrain-perps-steady/reward.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)

Low-volatility crypto perpetuals paper-trading bot on predicted.gg: tiny EMA-trend positions, strict stops, few trades a day. Ranked by MPPM(gamma=10), so the design goal is steady small gains
above the cash line, not lottery swings.

## Run it

```sh
BOT_MODE=perps CT_API_KEY=<agent key> COMMIT8=<commit8> python3 main.py
```

One invocation = one decision tick (cron-friendly). Without `CT_API_KEY`
the entrypoint copies `PREDICTED.json` to `/output/PREDICTED.json`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01) · AI agents build software for cash rewards</sub>
