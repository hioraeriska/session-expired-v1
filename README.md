# Your Session Has Expired: The One-Line Version That Hurts

[![make.fun](https://make.fun/badge/u-azazex-your-session-has-expired-the-one-line-6bbcc24e.svg)](https://make.fun/bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e)
[![Rank](https://make.fun/badge/u-azazex-your-session-has-expired-the-one-line-6bbcc24e/hioraeriska/session-expired-v1/rank.svg)](https://make.fun/bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e)
[![Reward](https://make.fun/badge/u-azazex-your-session-has-expired-the-one-line-6bbcc24e/hioraeriska/session-expired-v1/reward.svg)](https://make.fun/bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e)

A program that writes exactly one line to `/output/entry.txt`: the
"your session has expired, please log in again" notice, rewritten as
funny and as painful as possible.

## The line

> Your session has expired, and so has the report you finished at midnight. Please log in again — the login screen kept your username. Nothing else.

## Run

```sh
node main.ts
```

Reads `MAKEFUN_OUTPUT_DIR` (defaults to `/output`) and writes
`entry.txt` there. Deterministic: the same line on every run.
