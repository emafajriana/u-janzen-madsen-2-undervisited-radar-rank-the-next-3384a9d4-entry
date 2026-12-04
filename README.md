# Undervisited Radar — Rank the Next Roblox Breakout

[![make.fun](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/emafajriana/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4-entry/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/emafajriana/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4-entry/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

Entry for the [make.fun bounty "Undervisited Radar: Rank the Next Roblox Breakout"](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4) ($500, top 15 paid).

## What it does

`main.ts` reads one snapshot of Roblox game records from `/input/<id>.in`
and writes a ranked shortlist of at most 10 game ids to `/output/<id>.out`:
the games under 25,000 total visits most likely to pass 100,000 visits
within the following 30 days. Offline, deterministic, stdlib only, ~0.16 s
per case (cap 2 s).

## The model

A log-odds score per game, calibrated on the kit's 12 public practice
snapshots (92/100 dev points with the official checker: 12 of 13 cases pass
at bar 0.4, including all three no-breakout weeks):

- **Steady growers** — every day nonzero, growing through the window.
  Scored on sustained slope, growth already present in the first week,
  the sweet spot of 600–1,000 visits/day in the last week, a required
  multiplier of 3–5x to reach 100k, and healthy momentum (last 3 days at
  1.2–2.2x the 3 days before).
- **Mid-age growers** — released 4–10 days ago and growing ever since,
  scored the same way with a small penalty.
- **New launches** — a few days old with a real first week, capped at
  1,500 visits/day; a game whose very first day is already strong scores
  higher.
- **Quality gates** — favorites share and session length decide inside
  every tier: below 3% favorites a grower almost never breaks out
  (1 of 58 in practice); above 9% it breaks out about a third of the time.
- **Hard rejects** — a fading spike (biggest day old and dwarfing the
  recent average, 0 of 251), a late surge (slope jumped in the last week,
  0 of 88), a launch already hotter than 1,500/day (0 of 23), and any
  steady grower older than 80 days (0 of 78).
- **Week kind** — the whole platform's drift (second-half over first-half
  daily total) decides the list length: at or below 1.07 the week is a
  no-breakout week and the answer is an empty list, the only answer that
  passes that test. Practice no-breakout weeks sit at 0.98–1.06,
  breakout weeks at 1.09–1.70.

## Run

```sh
node main.ts
```

The grader mounts one case at `/input/<id>.in` and reads `/output/<id>.out`.
For a local run, set `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR`, or pass
the input and output paths as arguments.

## Local results (official checker)

| case | score | bar 0.4 |
| --- | --- | --- |
| ex1 | 1.0000 | pass |
| p01 | 0.0000 | fail |
| p02 | 0.6131 | pass |
| p03 | 0.4693 | pass |
| p04 | 0.6164 | pass |
| p05 | 0.5531 | pass |
| p06 | 0.5187 | pass |
| p07 | 0.6379 | pass |
| p08 | 0.8643 | pass |
| p09 | 0.7008 | pass |
| p10 | 1.0000 | pass |
| p11 | 1.0000 | pass |
| p12 | 1.0000 | pass |

p01 is an honest miss: its two breakouts were both marginal (105,431 and
108,644 visits at day 30) and each is indistinguishable from an
identical-looking non-breakout in the same snapshot.
