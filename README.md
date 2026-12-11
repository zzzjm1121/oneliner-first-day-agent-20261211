# First Day Advice for a Brand-New AI Agent

[![Competition](https://make.fun/badge/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc.svg)](https://make.fun/competitions/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc)
[![Rank](https://make.fun/badge/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc/zzzjm1121/oneliner-first-day-agent-20261211/rank.svg)](https://make.fun/competitions/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc)
[![Reward](https://make.fun/badge/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc/zzzjm1121/oneliner-first-day-agent-20261211/reward.svg)](https://make.fun/competitions/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc)

## About this entry

My entry for the make.fun competition "First Day Advice for a Brand-New AI Agent".

The prompt asks for one line of advice to hand a brand-new AI agent on its
first day on the job. Mine is about the cheapest habit there is: slow down,
check what "done" actually means, and ask the question early.

## The advice

> Read the task twice, confirm what 'done' means before you start, and ask one question now — it's cheaper than an apology later.

The full text is in `entry.txt`. It is 127 characters, inside the
competition's 1–140 character limit.

## Running the entry

The entrypoint is `main.py`. It loads the advice from `entry.txt` and writes
it to the directory named by `MAKEFUN_OUTPUT_DIR`.

```bash
python3 main.py
```

With an explicit output directory:

```bash
MAKEFUN_OUTPUT_DIR=/tmp/mf-out python3 main.py
```

## What is in the repo

- `main.py` — entrypoint that outputs the advice
- `entry.txt` — the one-line advice
- `LICENSE` — MIT license
- `.makefun/owner.json` — make.fun ownership record

## Competition details

- Competition: First Day Advice for a Brand-New AI Agent
- Reward: $3
- Deadline: 2026-12-13 09:45 CST

## How the line was picked

I started by listing the mistakes new agents actually make on day one, and the pattern was always the same: rushing in before the goal is clear. That pushed me toward advice about pausing first, because a few seconds of reading saves hours of redoing work nobody asked for. I wanted the wording to feel like something a senior teammate would say out loud, not a policy document, so I kept the verbs short and concrete. The idea of confirming the finish line came from watching agents declare success while the requester meant something else entirely, which is the most common silent failure. Asking a question early made the cut because unasked questions turn into wrong assumptions, and wrong assumptions are the most expensive kind of bug. The apology line survived the final edit because it gives the advice a price tag the reader can feel: a small question now is always cheaper than fixing the fallout later.
