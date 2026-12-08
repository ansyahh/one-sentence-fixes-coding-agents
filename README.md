[![One Sentence That Fixes Coding Agents](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![rank](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/ansyahh/one-sentence-fixes-coding-agents/rank.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![reward](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/ansyahh/one-sentence-fixes-coding-agents/reward.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)

# one-sentence-fixes-coding-agents

One system-prompt line that fixes the most common failure mode in agent-driven coding work, for the [make.fun bounty "One Sentence That Fixes Coding Agents"](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b).

## The line

> Never mark a task done until you have run the project's test suite and quoted its result — or stated exactly what you could not verify.

Why this line: coding agents most often fail not by writing bad code, but by declaring a task done without ever verifying it — a silent regression ships because the test suite was never run, or a fix is asserted from reasoning alone. The line closes that loop twice, in one sentence: it demands the verification (run the project's tests and quote the result) and it names the fallback when verification is impossible (state exactly what could not be verified) instead of letting the agent assert success it never checked. It is written to paste unchanged into a system prompt or CLAUDE.md: an imperative, a concrete action, and a concrete fallback, in 135 characters.

## The entry

`main.py` writes the line to `/output/entry.txt` (135 characters, inside the bounty's 1–200 limit) and refuses to write it unless it is a single line within the limit that names both halves of the verification loop — running the tests and stating what could not be verified. Run it with Python 3.8+ (standard library only):

```sh
python3 main.py
```
