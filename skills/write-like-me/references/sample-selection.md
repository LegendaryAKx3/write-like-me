# Sample Selection

Don't dump every sample into every task. Pull the **~3–5 most relevant** samples into the
drafting context and keep their text visible while writing — match cadence, don't paraphrase.
Exemplar-first, adapted from **houtini-ai/voice-analyser-mcp** ("voice is an exemplar problem").
With ≤10 samples, simple rule-based ranking is enough — **no embeddings needed**.

## Signals to rank on

Compare each sample to the current task along these axes (use front-matter metadata when present;
otherwise infer from the sample text):

| Axis | Example values |
|---|---|
| **writing type** | email, essay, thread, docs, resume, message, note, review |
| **audience** | self, teammate, manager, customer, public, academic |
| **purpose** | inform, persuade, explain, vent, announce, apologize, sell |
| **formality** | casual · casual-professional · formal |
| **length** | one-liner · short · medium · long |

## Ranking heuristic

1. **Type match** is the strongest signal — a sample of the same writing type outranks others.
2. Then **formality**, then **audience/purpose**, then **length** proximity.
3. Break ties toward samples the user marked as most representative (calibration Q1) and toward
   higher-confidence coverage.
4. Aim for 3–5 samples. If fewer than 3 are a decent match, include the closest available and
   **say so** — note that voice-matching is weaker for this task type.
5. Ensure at least one selected sample is close in **length** to the target, so rhythm transfers.

## Using the selected samples

- Keep them in context as **stylistic evidence only** — never import their facts, names, or
  claims into the new text.
- Read them for cadence, diction, punctuation, and structure; then write. Don't stitch sentences
  from them.
- If the profile and the selected samples disagree, trust the **samples** (they're primary; the
  profile is a summary).

## No-metadata fallback

If samples have no front-matter, skim each and tag it mentally on the axes above before ranking.
A one-line note per sample ("sample-02: casual teammate Slack message, short") is enough. This
keeps selection fast and inspectable without any tooling.
