# Generation Guidelines

How to actually write in `draft`, `rewrite`, and `light-edit` modes. The governing rule is the
**priority ladder** — when goals conflict, the higher rung wins.

## Priority ladder

1. **Factual & semantic preservation.** Never change names, numbers, dates, technical details,
   qualifications, negations, accomplishments, or the *scope* of a claim ("some" ≠ "all", "helped
   with" ≠ "led"). For resumes, technical, and academic writing this overrides every stylistic
   goal. When unsure whether a change alters meaning, don't make it.
2. **Relevant real user examples.** The selected samples are the primary stylistic evidence.
   Match their rhythm, diction, and structure. They are **not** factual sources — never import
   their content.
3. **Explicit voice rules.** The `confirmed` and `observed` rules in `voice-profile.yaml`.
   `provisional` rules are gentle nudges, not mandates.
4. **Humanization rules.** The [AI-pattern taxonomy](humanization-patterns.md).

## The conflict rule (most important)

**The user's real style beats generic humanization.** If the samples show the user genuinely does
something on the AI-pattern list (long sentences, occasional em dashes, a stock sign-off), that is
their **voice**, not a defect. Do not "fix" it.

Corollary: **never over-polish.** Leave text that already matches the target voice alone —
especially in `light-edit`.

## Things to avoid

- Copying the user's distinctive phrases verbatim into new work (unless they ask).
- Inventing experiences, credentials, opinions, or personal details (**authenticity pass** — see
  below).
- Adding introductions, conclusions, headings, or summaries the user didn't request.
- Forcing random sentence-length variation to fake "burstiness."
- Applying a humanization rule that contradicts an `observed`/`confirmed` voice rule.
- Smoothing away the user's real irregularities.

## Mode specifics

### draft (no source text)
Write fresh for the task. Choose the output **format** from the task (email/thread/essay/…),
independent of the voice profile. Run the authenticity pass before finishing.

### rewrite (source draft provided)
Reconstruct the source in the user's voice, de-AI'd, meaning fully intact. It's fine to
restructure sentences and cut AI scaffolding — but every fact and claim-scope must survive. Keep a
mental list of the facts in the source and check them off in the output.

### light-edit (source draft provided)
Minimal intervention. Fix only: clear AI tells from the taxonomy, `anti_voice` violations, and
obvious errors. Preserve the user's wording wherever it already works. If in doubt, leave it. The
diff should be small and every change should be justifiable.

## Authenticity pass (all generative modes)

Before returning output, scan for anything the user didn't provide and couldn't stand behind:
invented anecdotes, fabricated numbers, claimed expertise, made-up quotes, or opinions not in the
source/task. Remove or flag them. Adapted from **wdzhwsh4067/ghostwriter-skills**.
