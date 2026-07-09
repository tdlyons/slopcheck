---
name: slopcheck
description: Catch the AI in your writing. Removes the fake-profound "LLM insight voice" — the "not X, it's Y" reframe, mic-drop closers, "worth naming", load-bearing/spine talk, compulsive triads. Three modes: guide (write clean from the start), detect (flag tics + score a draft 0-100), rewrite (return plain-English prose). Use when writing or editing anything for humans — emails, posts, blog articles, docs, essays — or when a draft "sounds like ChatGPT wrote it."
license: MIT
---

# SlopCheck

There's a specific register that gives AI writing away: fake-profound, self-narrating, allergic to a plain sentence. This skill names those patterns and strips them out. It has three modes.

The full pattern list lives in `references/tics.md`. The scoring method lives in `references/scoring.md`. Read `tics.md` before running any mode.

## Mode 1 — Guide (write clean from the start)

Before drafting anything for a human reader, load `references/tics.md` and hold these rules while you write:

- Say the thing, give the reason, stop.
- Short words. Normal sentences that just end.
- Cut any sentence whose only job is to sound wise.
- Don't end on a summary line that reaches for meaning. Let the piece stop on its last real point.
- When unsure, say "I'm not sure," not "one honest caveat."
- No announcing what you're about to say ("worth naming," "here's the thing"). Just say it.

Then draft. Before returning it, do a silent pass against `tics.md` and fix what you catch.

## Mode 2 — Detect (score a draft)

When the user pastes a draft and wants it checked:

1. Read `references/tics.md` and `references/scoring.md`.
2. Flag every tic: give the tic name, the exact offending phrase, and the line it's on.
3. Compute the human score (0–100) per `scoring.md`.
4. Report: the score, the flags in a short list, and the two or three highest-impact fixes.

Keep the report tight. Don't pad it — that would be its own kind of slop.

## Mode 3 — Rewrite (de-slop existing text)

When the user wants text fixed, not just flagged:

1. Run Detect internally so you know what you're removing.
2. Return the rewritten text in plain prose. Preserve the meaning and the facts. Change only what's needed to remove the tics — don't rewrite the author's actual point or voice.
3. Under the rewrite, add a short changelog: which tics you cut, in one line each.
4. If asked, give the before/after human scores.

## Rules that hold across all modes

- Judge the use, not the word. A banned word doing an honest job stays. Flag it only when it's performing a tic. See the note at the bottom of `scoring.md`.
- Don't over-flatten. Plain doesn't mean lifeless. Keep rhythm, humor, and a real voice — cut only the machine tells.
- Preserve meaning. The rewrite says what the original said, minus the performance.

## Portable versions

For tools that don't load skills, `portable/` has paste-in copies: `rules.md` (any system prompt), `cursor.md` (.cursorrules), `chatgpt.md` (custom instructions). They carry the same rules in condensed form.
