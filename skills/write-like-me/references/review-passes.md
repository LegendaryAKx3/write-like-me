# Review Passes

Run after generating, before returning output. Order matters: **factual first** (a beautiful
rewrite that changes a fact is a failure), then humanization, then voice. Revise once based on
findings; don't loop endlessly or you'll over-polish.

Keep reviews proportional — a two-line Slack message doesn't need a formal three-pass audit.

---

## 1. Factual-preservation review (highest priority)

Compare output against the source/task. Confirm none of these changed:

- names, numbers, dates, units
- technical details and terms
- qualifications and hedges ("helped", "contributed to", "roughly")
- **negations** (did / did not)
- accomplishments and attributions (who did what)
- **scope of claims** ("some"→"all", "a" →"the", "may"→"will")

Any drift here is a **blocking** defect — fix before returning. For resumes, technical, and
academic writing, this pass wins over every stylistic consideration.

## 2. Humanization review

Scan for patterns from [humanization-patterns.md](humanization-patterns.md):

- generic setup / rhetorical openers
- unnecessary summaries and generic conclusions
- stock transitions and signposting
- significance inflation and vague authority claims
- artificial balance and rule-of-three
- repetitive sentence templates / uniform length
- excessive headings and bulletization
- AI vocabulary and filler

For each hit: is it also in the user's real voice (per samples/profile)? If yes, **leave it**. If
no, fix it. Don't introduce new scaffolding while removing old.

## 3. Voice review

Check the output against the selected samples and the profile on these dimensions:

- directness · formality · sentence rhythm · paragraph density
- vocabulary · punctuation · opening/transition/ending structure
- `anti_voice` violations (words/structures/tones to avoid)

Ask: *would a reader who knows the user's writing recognize this as theirs?* Where a dimension
drifts, nudge it toward the samples — but respect `provisional` confidence (don't over-correct on
a weak signal).

---

## Optional writing-pattern score

If asked for a score, you may give a rough 0–100 "AI-pattern density" number (higher = more
generic-AI patterns present), based on how many taxonomy patterns appear and how densely.

**Framing (required):** this is a **writing-pattern** score, **not** an AI-detection verdict. It
does not prove text is or isn't AI-generated. Human writing can score high; AI writing can score
low. Adapted from **Aboudjem/humanizer-skill**, which pairs the score with this exact caveat.

Do not optimize text to beat the score — optimize for the voice and for meaning; the score is a
diagnostic, not a target.

## Audit output

After reviewing, produce a short audit for the user:

- the **major** changes and why (which pattern removed, which voice rule applied)
- for rewrite/light-edit: what you deliberately **left alone** because it already matched
- any facts you were careful to preserve, and anything you were unsure about
- (if scored) the score with its caveat

Keep it to a few bullets unless the user wants more.
