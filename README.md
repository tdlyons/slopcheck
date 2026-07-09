# SlopCheck

**Catch the AI in your writing.**

There's a specific way AI writes that no person ever does: fake-profound, self-narrating, allergic to a plain sentence. The "not X — it's Y" reframe. The mic-drop closing line. "Worth naming." Calling everything "load-bearing." Once you see it, you can't unsee it, and it's showing up in emails, posts, and blogs everywhere.

SlopCheck names those patterns and strips them out. It's a writing skill you can install, and a set of rules you can paste into any tool.

## What it does

Three modes:

- **Guide** — the model loads the rules before it writes, so the slop never shows up.
- **Detect** — paste a draft, get every tic flagged by name and a 0–100 "human score."
- **Rewrite** — get a plain-English version back, with a one-line note on what was cut.

The patterns it catches are defined in [`references/tics.md`](references/tics.md). The scoring method is in [`references/scoring.md`](references/scoring.md).

## Install as a skill

SlopCheck is packaged as an Agent Skill (the `SKILL.md` format used by Claude Code and Claude apps).

```bash
git clone https://github.com/tdlyons/slopcheck.git
```

Then drop the `slopcheck/` folder into your skills directory (for Claude Code: `~/.claude/skills/`). Ask your assistant to "run slopcheck on this draft," "score this for AI slop," or "de-slop this."

## Use it in any other tool

No skill support? Use the paste-in copies in [`portable/`](portable/):

- [`portable/rules.md`](portable/rules.md) — any system prompt or agent config
- [`portable/cursor.md`](portable/cursor.md) — `.cursorrules`
- [`portable/chatgpt.md`](portable/chatgpt.md) — ChatGPT custom instructions

## See it work

[`examples/before-after.md`](examples/before-after.md) has slop-to-plain rewrites with scores, so you can see exactly what gets cut and what stays.

## The one rule behind all of it

Say the thing, give the reason, stop. Plain doesn't mean lifeless — keep your humor, rhythm, and voice. Cut only the machine tells.

---

Built by [Tom Lyons](https://realmarkai.com) at **RealMarkAI**, where we build AI tools for people who'd rather sound like themselves. If this saved you from shipping one more "that's the whole thing" ending, [come say hi](https://realmarkai.com).

MIT licensed. Fork it, sell it, ship it.
