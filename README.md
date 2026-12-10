# makefun-token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/sqc4293298sqc/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/sqc4293298sqc/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: it reads a sealed DefiLlama snapshot, ranks pre-token protocols by implied value from their own TVL, growth and age, and renders a sortable dashboard with a farm plan for each protocol.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input snapshot.json
```

`snapshot.json` is the sealed DefiLlama snapshot from the make.fun kit (not shipped in this repository). The program needs Node 22.18 or later and writes `board.json`, `data.js`, `dashboard/` and `screenshots/` plus `dossier.json` into the output directory.

## How it scores

Model `radar-2`: each pre-token protocol is priced the way the market prices its live peers — the median market-cap / TVL of the snapshot's live-token protocols in the same category, shrunk toward the global median where a category has few live names — times TVL, a seven-day growth multiplier, a maturity multiplier for how long it has run with no token, and a small premium for running on more chains. The board covers all 40 watchlist protocols plus every other rankable pre-token protocol in the snapshot. Nothing is hand-picked and no protocol name is special-cased.

---

<sub>Entered on [make.fun](https://make.fun/?ref=1sbbgnpy&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
