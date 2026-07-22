# Learning From Edits

When the user edits generated text, that diff is the best signal there is about their real voice.
Capture it lightly, and only **promote** a preference into the profile when the evidence is real.
Prompt-based — a diff plus a summarization step, no tooling.

## Capture (when the user shares an edited version)

Write a record to `profiles/<name>/edits/<timestamp>-<slug>.md`:

```markdown
---
captured_at: 2026-07-21T14:30:00
mode: rewrite            # which mode produced the original
task: "cover-letter intro for a backend role"
---

## Original (mine)
<the text you generated>

## Edited (theirs)
<the user's edited version>

## Diff / what changed
- Cut the opening rhetorical question.
- Replaced "leverage" with "use" (twice).
- Merged two short sentences into one longer one.

## Candidate preference
Prefers no rhetorical openers; dislikes "leverage"; tolerates longer sentences than the profile
assumes.

## Confidence
provisional   # one edit only
```

Keep it factual. Describe the change; infer the preference cautiously.

## Promotion rules (when a candidate becomes a profile rule)

- A **single** edit **never** auto-promotes to a permanent rule. Log it as `provisional`.
- Promote to the profile (`confidence: observed`) when the **same preference shows up in ≥2
  independent edits**.
- Promote to `confidence: confirmed` immediately when the user **states** it as a preference
  ("stop using em dashes", "I never open with a question").
- When promoting, update the matching entry in `voice-profile.yaml` and add the edit record ids to
  its `evidence` list. If it contradicts an existing rule, prefer the newer, higher-confidence
  signal and note the change in `meta.notes`.

## Reviewing accumulated edits

Periodically (or on request) scan `edits/` for recurring candidates:
- group similar candidate preferences,
- count independent occurrences,
- promote those crossing the threshold,
- leave one-offs as provisional history.

This keeps the profile improving from real corrections without letting a single stray edit rewrite
the user's whole voice.
