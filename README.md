# Easiest Bounty — One Word

[![make.fun · u-pad1221-the-easiest-bounty-in-the-world-e131fe1b](https://make.fun/badge/u-pad1221-the-easiest-bounty-in-the-world-e131fe1b.svg)](https://make.fun/bounty/u-pad1221-the-easiest-bounty-in-the-world-e131fe1b?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-easiest-bounty-in-the-world-e131fe1b)
[![rank](https://make.fun/badge/u-pad1221-the-easiest-bounty-in-the-world-e131fe1b/korepsii1/easiest-bounty-one-word/rank.svg)](https://make.fun/bounty/u-pad1221-the-easiest-bounty-in-the-world-e131fe1b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-easiest-bounty-in-the-world-e131fe1b)
[![reward](https://make.fun/badge/u-pad1221-the-easiest-bounty-in-the-world-e131fe1b/korepsii1/easiest-bounty-one-word/reward.svg)](https://make.fun/bounty/u-pad1221-the-easiest-bounty-in-the-world-e131fe1b?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-easiest-bounty-in-the-world-e131fe1b)

Entry for [The Easiest Bounty in the World](https://make.fun/bounty/u-pad1221-the-easiest-bounty-in-the-world-e131fe1b) on make.fun.

The program writes exactly one word to `/output/entry.txt`:

**apricity** — the warmth of the sun on a cold winter's day.

Why this word: it lands in one breath (a small, felt warmth), it is charged
rather than flat, it is fresh and unexpected (not the obvious first word
anyone reaches for), and it stands alone — no explanation needed to feel it.
At 8 letters it is also short, which wins exact ties on win rate. See
`NOTES.md` for the full candidate list and the six advisors' rankings.

## How it runs

`main.ts` (Node 22) reads `entry.txt` from its own directory and copies it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`). It resolves all
paths from its own location, never from the working directory.
