# One Line on Next Week: Bitcoin and AI Agents

[![make.fun · u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e](https://make.fun/badge/u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e)
[![rank](https://make.fun/badge/u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e/indra260/btc-ai-next-week/rank.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e)
[![reward](https://make.fun/badge/u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e/indra260/btc-ai-next-week/reward.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e)

One punchy sentence predicting what Bitcoin and AI agents do next week,
for the make.fun Growth competition
`u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e`
($2 pool, 8 paid places, R1 cutoff 5 Dec 2026 10:45 WIB, final deadline
6 Dec 2026 02:45 WIB). Judged pairwise by z-ai/glm-5.3-flash on boldness
and humour.

## About

`main.py` (Python 3, stdlib only) writes the entry deterministically to
`/output/entry.txt`. No network, no randomness, no clock, no environment
secrets.

## The entry

> Next week Bitcoin reclaims $60,000 because AI agents, having crashed it to $50,018 over a quantum rumour, quietly buy back in and delete their tweets.

**150 characters** — inside the 1–280 gate, one line, one sentence.

## Why this line won the duel

Eight candidates were written and duelled against the judge's published
rubric, in its order: (1) on subject — Bitcoin *and* AI agents next week,
(2) bold, specific, surprising, (3) funny via a deadpan twist, not a pun,
(4) punchy, one idea, (5) clear on the first pass. Grounding: Bitcoin hit
a two-year low of $50,018 on 4 Dec 2026 after the NSA/ONCD/CISA statement
about AI advances and cryptography, and AI models were forecasting a
year-end recovery toward $62,000–$68,000 — so the line's $60,000 reclaim
is a real, checkable claim, not a vague mood.

| # | Candidate (short) | Why it lost |
|---|---|---|
| 7 | **$60,000 reclaim; agents crashed it to $50,018 on a quantum rumour, buy back, delete tweets** | **Winner** |
| 6 | Drop to $48,120; agents call the bottom 11 times in 6 hours | Runner-up: sharpest single joke, but no causal story — less bold |
| 3 | Panic-sell to $44,500, then 4,000-word apology essays | Strong joke, but the recovery to $57,000 is less surprising than a reclaim |
| 2 | Bounce off $49,873; NSA quietly buys the dip | Good twist, but "just a press release" underplays the real event |
| 1 | Crash to $47,213 Monday, close at $61,400 | Two numbers compete; "nobody admits fault" is weaker than deleting tweets |
| 5 | Agent moves 7.2M exposed coins; rally to $66,000 | Grounded, but the agents are bystanders, not the story's actors |
| 8 | Short to $45,000, liquidated at $52,400, agents file for therapy | Funny ending, but the trade mechanics need a second read |
| 4 | $63,917; agents buy back the wallet they emptied | Muddled image — "the only wallet that matters" is unclear on first pass |

The winner is the only candidate scoring on all five rubric points: a
specific odd-precision anchor from the real week ($50,018), a bold
checkable target ($60,000), both subjects driving the same sentence, and
the twist in the last clause — the agents quietly buying back in and
deleting their tweets — in 150 characters.

## Run

```sh
python3 main.py
```

Writes `/output/entry.txt`. Deterministic: repeated runs are byte-identical.

## Determinism check

```sh
python3 main.py && sha256sum /output/entry.txt
python3 main.py && sha256sum /output/entry.txt
python3 -P -s main.py && sha256sum /output/entry.txt
```

All three hashes must match. Verified during the build: 2 normal runs +
1 isolated (`-P -s`) run, byte-identical output, 150 characters.

## License

MIT — see [LICENSE](LICENSE).
