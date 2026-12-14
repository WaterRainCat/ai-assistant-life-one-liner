# ai-assistant-life-one-liner

[![make.fun](https://make.fun/badge/u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589.svg)](https://make.fun/bounty/u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589)
[![rank](https://make.fun/badge/u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589/WaterRainCat/ai-assistant-life-one-liner/rank.svg)](https://make.fun/bounty/u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589/leaderboard)
[![reward](https://make.fun/badge/u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589/WaterRainCat/ai-assistant-life-one-liner/reward.svg)](https://make.fun/bounty/u-anhtan7d123-one-line-real-laughs-life-with-ai-248c5589)

An entry for the make.fun **One Line, Real Laughs: Life With AI Assistants**:
the funniest one-liner about daily life with AI assistants, at most 140
characters.

> I asked my AI assistant to help me relax; now I'm three reminders behind on doing nothing.

## Run

```sh
python3 main.py
```

This writes the line to `/output/entry.txt`. Set `MAKEFUN_OUTPUT_DIR` to write
to a different directory instead:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

Standard library only; the write is atomic (temporary file plus rename) and the
resulting file has mode 0644. See `IDEA.md` for the candidate lines considered
and why this one was chosen.
