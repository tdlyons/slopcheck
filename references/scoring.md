# The Human Score

A repeatable 0–100 number for how much a draft reads as AI-written. Higher is more human. It's a heuristic, not a law — use it to compare drafts and track edits, not to gatekeep.

## How to compute it

1. **Read the draft against `tics.md`.** Flag every instance of a tic. Record the tic number, the exact offending phrase, and the line.

2. **Count words.** Get the total word count of the draft.

3. **Weight the flags.** Not all tics are equal:
   - Weight **3**: mic-drop closer (#4), false-antithesis reframe (#1), "isn't just X" escalation (#11). These are the loudest tells.
   - Weight **2**: meta-labeling (#2), load-bearing vocabulary (#3), coaching filler (#8), fake-humble uncertainty (#5).
   - Weight **1**: everything else (#6, #7, #9, #10, #12).

4. **Density penalty.** Sum the weights, divide by word count, multiply by 1000. This gives penalty points per 1000 words, so a short slop-dense paragraph scores like a long slop-dense essay.

   `penalty = (sum of weights / word count) * 1000`

5. **Score.** `human_score = max(0, 100 - penalty)`, rounded.

## Reading the score

| Score | Read |
|-------|------|
| 90–100 | Clean. Sounds like a person. |
| 75–89 | Mostly human, a few tics to trim. |
| 50–74 | Noticeably AI. Rewrite the flagged lines. |
| Below 50 | Slop. Rewrite from scratch in plain voice. |

## Worked example

Draft (28 words):
> "Worth naming: this isn't just a pricing change, it's a philosophy. The honest shape of it is simple. That's the whole thing."

Flags:
- "Worth naming:" — meta-labeling (#2), weight 2
- "isn't just a pricing change, it's a philosophy" — escalation (#11), weight 3
- "The honest shape of it" — load-bearing vocab (#3), weight 2
- "That's the whole thing." — mic-drop closer (#4), weight 3

Sum of weights = 10. Penalty = (10 / 28) * 1000 = 357. Score = max(0, 100 − 357) = **0**. Slop. Rewrite.

Plain rewrite (12 words):
> "This is a pricing change. Same product, new tiers. Details below."

Flags: none. Penalty 0. Score **100**.

## Note for the model running the detector

Be strict but honest. Don't flag a plain word just because it appears on a list — flag it only when it's doing the tic's job. "Genuinely" in "she genuinely apologized" is a real report of sincerity, not padding. "Genuinely useful" is padding. Judge the use, not the token.
