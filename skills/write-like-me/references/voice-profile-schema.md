# Voice Profile Schema

The voice profile is a **compact voice card** in YAML at `profiles/<name>/voice-profile.yaml`.
It summarizes tendencies so they can travel in a prompt — but it must stay small enough that the
**actual samples remain the dominant evidence**. Adapted from **snowmays/style-alchemy**
(samples→YAML, evidence links) and **wdzhwsh4067/ghostwriter-skills** (voice card, voice≠format).

## Principles

- **Evidence-linked.** Every inferred rule points back to the sample ids it came from.
- **Confidence-tagged.** Every rule states how sure we are (see below). Don't launder a guess as
  a fact.
- **Voice ≠ format.** The profile describes *voice* (rhythm, diction, tone, habits). Output
  *format* (email, essay, thread, resume) is set per task, not baked into the profile.
- **No personality claims.** Describe the writing, not the person. Don't infer demographics,
  mood, or character from style.
- **Compact.** Prefer a handful of sharp rules with examples over exhaustive prose.

## Confidence levels

| Level | Meaning |
|---|---|
| `provisional` | Seen in only 1–2 samples, or a weak signal. Treat as a hypothesis. |
| `observed` | Repeated across several samples. Reasonably reliable. |
| `confirmed` | The user stated it explicitly (calibration or direct instruction). Overrides inferences, even conflicting `observed` ones. |

## Schema

```yaml
meta:
  profile_id: default
  generated_at: 2026-07-21
  sample_count: 4
  overall_confidence: provisional   # provisional | developing | solid — a one-word honesty note
  notes: >-
    Built from 4 short samples. Treat rhythm/formality as tendencies, not rules.

# Descriptive voice tendencies. Each entry: a short rule, its confidence, and evidence sample ids.
voice:
  directness:
    value: "Leads with the point; rarely warms up."
    confidence: observed
    evidence: [sample-01.md, sample-03.md]
  formality:
    value: "Casual-professional; contractions; no slang."
    confidence: observed
    evidence: [sample-01.md, sample-02.md, sample-03.md]
  sentence_rhythm:
    value: "Mixes short punches with one long clause-stacked sentence per paragraph."
    confidence: provisional
    evidence: [sample-02.md]
  paragraph_style:
    value: "Short paragraphs, 2–4 sentences."
    confidence: observed
    evidence: [sample-01.md, sample-03.md, sample-04.md]
  punctuation:
    value: "Uses em dashes sparingly; likes colons to introduce lists; no exclamation marks."
    confidence: provisional
    evidence: [sample-02.md]
  vocabulary:
    value: "Concrete, plain; avoids buzzwords; occasional dry understatement."
    confidence: observed
    evidence: [sample-01.md, sample-04.md]
  formatting:
    value: "Rarely uses headings in short pieces; bullets only for real lists."
    confidence: provisional
    evidence: [sample-03.md]

structure:
  openings:
    value: "Opens on the concrete situation or a claim — never 'In today's world…'."
    confidence: observed
    evidence: [sample-01.md, sample-03.md]
  transitions:
    value: "Plain connectors ('but', 'so', 'and then'); avoids 'furthermore/moreover'."
    confidence: provisional
    evidence: [sample-02.md]
  endings:
    value: "Stops on the last real point; no summary paragraph."
    confidence: observed
    evidence: [sample-01.md, sample-04.md]

anti_voice:                 # things that clearly do NOT sound like this user
  words_to_avoid: [delve, leverage, seamless, robust, "in conclusion", "it's important to note"]
  structures_to_avoid:
    - "Rhetorical-question openers"
    - "Tacked-on conclusion paragraphs"
    - "Rule-of-three lists"
  tones_to_avoid: [salesy, sycophantic, breathless]
  # A short anti-example is worth a lot with few samples:
  anti_example: >-
    "In today's fast-paced digital landscape, it's crucial to leverage robust solutions that
    seamlessly empower your journey." — never this.

generation:
  preserve_irregularities: true     # keep the user's real quirks; don't smooth them out
  copy_distinctive_phrases: false   # don't lift signature phrases verbatim into new work
  invent_personal_details: false    # never fabricate experiences, facts, or credentials
```

## Filling it in

- Start from `templates/voice-profile.template.yaml`.
- Only include categories the samples actually support. Omit or mark `provisional` rather than
  inventing detail.
- `anti_voice` is disproportionately valuable when positive samples are few — negative evidence
  disambiguates fast. Populate `words_to_avoid` and `anti_example` early.
- Keep the whole file well under ~1 screen. If it grows, tighten rules rather than adding more.
