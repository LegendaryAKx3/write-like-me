---
name: write-like-me
description: >-
  Rewrite, draft, humanize, or audit text so it sounds like a specific person and not like
  generic AI. Use when the user wants writing in their own voice, wants AI-writing patterns
  removed, wants to build or update a voice profile from their samples, or wants an explanation
  of what makes a draft sound AI-generated. Works from as few as one to ten writing samples.
---

# write-like-me

Two jobs at once: make text sound like **this specific person**, and strip **generic
AI-writing patterns** — without over-polishing, and without changing the facts.

The engine is **real samples, not abstract rules**. Keep a few of the user's actual writing
samples in context while working. A voice profile summarizes tendencies, but the samples are the
ground truth. Never claim a small sample set fully captures someone's voice.

## Profiles

A profile lives at `profiles/<name>/`:
- `voice-profile.yaml` — the compact, evidence-linked voice card (schema:
  [references/voice-profile-schema.md](references/voice-profile-schema.md))
- `samples/` — the user's real writing, one file each, optional front-matter metadata
- `edits/` — captured original→edited pairs used to improve the profile over time

Use `profiles/default/` unless the user names another profile. If a needed profile or its
`voice-profile.yaml` doesn't exist yet, run **profile mode** first (or say so and offer to).

## Modes

Pick the mode from what the user asks; if ambiguous, ask once.

| Mode | Trigger | Output |
|---|---|---|
| **profile** | "build/update my voice", new samples added | `voice-profile.yaml` |
| **draft** | "write X for me" (no source text) | new text in-voice |
| **rewrite** | "rewrite this / make this sound like me" | rewritten text + audit |
| **light-edit** | "just clean this up / light touch" | minimally edited text + audit |
| **audit** | "what makes this sound like AI / not like me?" | report only, no rewrite |

### profile
1. Read every file in `profiles/<name>/samples/`. Note each sample's id (filename) and any
   front-matter metadata (type, audience, purpose, formality, length).
2. Infer voice tendencies and anti-voice patterns. For **each** inferred rule, record a
   `confidence` (`provisional` for 1–2 samples, `observed` when repeated across several,
   `confirmed` when the user stated it explicitly) and an `evidence:` list of sample ids.
   Follow [references/voice-profile-schema.md](references/voice-profile-schema.md).
3. Run calibration **only** when samples are sparse (≤3) or a trait is low-confidence. Ask a
   small, targeted subset from [references/calibration-questions.md](references/calibration-questions.md)
   — do not run the full interview by default. Explicit answers become `confirmed` and override
   inferences.
4. Write `voice-profile.yaml`. Keep it compact — it must not outweigh the samples in later
   prompts. State plainly how provisional it is given the sample count. Do not infer personality
   or demographics from writing style.

### draft / rewrite / light-edit
1. **Select samples.** Rank samples against the task (type, audience, purpose, formality,
   length) and pull only the ~3–5 most relevant into context. See
   [references/sample-selection.md](references/sample-selection.md). Keep their text visible while
   writing — match cadence, don't paraphrase them.
2. **Generate** following the priority ladder below and
   [references/generation-guidelines.md](references/generation-guidelines.md).
   - *rewrite*: reconstruct the source draft in-voice, de-AI'd, meaning intact.
   - *light-edit*: change as little as possible — fix only clear AI tells and anti-voice slips;
     leave anything that already sounds like the user untouched.
   - *draft*: write fresh; invent no personal facts or experiences (authenticity pass).
3. **Review** with the passes in [references/review-passes.md](references/review-passes.md):
   factual-preservation, then humanization, then voice. Revise once based on findings.
4. **Audit.** Briefly explain the major changes and why (which pattern, which voice rule). For
   rewrite/light-edit, note anything you deliberately left alone because it already matched.

### audit
Report only. Name specific AI-writing patterns from
[references/humanization-patterns.md](references/humanization-patterns.md) and specific voice
mismatches against the profile, quoting the offending spans. Do not rewrite unless asked. If you
give a score, frame it per [references/review-passes.md](references/review-passes.md): it flags
*patterns*, it is **not** proof text is AI-generated.

## Generation priority ladder (applies to every generative mode)

1. **Factual & semantic preservation** — never change names, numbers, technical details,
   qualifications, negations, accomplishments, or the scope of a claim. For resumes, technical,
   and academic writing this overrides all stylistic goals.
2. **Relevant real user examples** — the selected samples are the primary stylistic evidence.
   They are *not* factual sources; don't import their content.
3. **Explicit voice rules** — the `confirmed` and `observed` rules in the profile.
4. **Humanization rules** — the AI-pattern taxonomy.

**Conflict rule:** the user's real style wins over generic humanization. Never "fix" text that
already matches the target voice. Don't force sentence-length variation, don't strip a habit the
samples show the user actually has, and don't add intros/conclusions/headings they didn't ask for.

## Learning from edits (optional)

When the user edits your output, you may capture it per
[references/edit-learning.md](references/edit-learning.md): write a record to
`profiles/<name>/edits/`. A single edit never becomes a permanent rule on its own — promote to
the profile only on repeated consistent edits (≥2) or an explicit user preference statement.
