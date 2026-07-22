# Calibration Questions

A short interview that **supplements** samples — it does not replace them. Adapted from
**gncll/voice-cloner-skill** (the 10-question set) and **wdzhwsh4067/ghostwriter-skills**
(calibration framing). See [ATTRIBUTION.md](../../../ATTRIBUTION.md).

## When to run

- **Sparse samples** (≤3): ask a small subset (3–5 questions), prioritizing the negative-signal
  ones — they disambiguate fastest.
- **Low-confidence trait**: ask the one or two questions that resolve it.
- **Never run the full interview by default.** If samples are plentiful and consistent, skip it.

Answers become `confirmed` rules in the profile and override conflicting inferences.

## Highest-value questions (ask these first with few samples)

1. **Which sample sounds most like you?** (If several samples exist, learn which to weight.)
2. **What wording never sounds like you?** Words, phrases, or punctuation you avoid.
3. **What do AI drafts usually get wrong about your writing?**
4. **Give one short anti-example** — a sentence in a style you'd never write.

These four map directly to `anti_voice` in the profile and are the most useful low-sample signal.

## Supplementary questions (ask as needed)

5. **Typical sentence length / rhythm** — short and punchy, long and flowing, or mixed?
6. **How do you usually open a piece?** Straight to the point, a hook, context first?
7. **How do you usually end?** Hard stop, a wrap-up, a kicker line?
8. **Punctuation habits** — em dashes, semicolons, exclamation marks, parentheses, ellipses?
9. **Humor / tone** — dry, warm, blunt, playful, none?
10. **Formality** — where do you sit between casual and formal, and does it change by audience?
11. **Filler phrases you dislike** seeing in your own writing.
12. **Writers you admire** and what specifically you'd emulate (borrow the trait, not the person).

## How to ask

- Batch a few at once; keep it light. Accept "skip" for any.
- Prefer concrete asks ("paste a sentence you'd never write") over abstract ones ("describe your
  tone").
- Record answers verbatim where short; translate into profile rules with `confidence: confirmed`
  and, where the user pasted text, keep it as an `evidence` snippet or an `anti_example`.
- Don't over-ask. Two good negative examples plus three samples is often enough for a usable
  provisional profile.
