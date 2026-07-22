# write-like-me

A Claude skill that does two things at once:

1. **Humanizes** text — removes generic AI-writing patterns without over-polishing.
2. **Adapts** writing to *your* voice, learned from as few as one to ten writing samples.

It is built by **integrating** the strongest ideas from several open-source humanizer and
voice-cloning projects into one inspectable workflow (see [`ATTRIBUTION.md`](ATTRIBUTION.md)).
Everything is prompts, Markdown, and YAML — no build step, no dependencies.

## Core idea

Real samples beat abstract rules. The skill keeps a small set of your **actual writing** in
context while drafting, backed by a compact voice profile and a restrained humanization pass.
It never pretends that a few samples fully capture your voice — inferred rules carry a
confidence level and point back to the samples they came from.

## How it flows

```
your samples + preferences
        ↓  (profile mode)
voice profile + anti-voice rules   ← compact YAML, evidence-linked
        ↓  (draft / rewrite / light-edit)
generation using your most relevant real examples
        ↓  (review passes)
voice review · humanization review · factual-preservation review
        ↓
output + an audit explaining major changes
```

## Modes

| Mode | Use it to |
|---|---|
| `profile` | Turn your samples (+ optional calibration answers) into `voice-profile.yaml`. |
| `draft` | Write new text for a task, in your voice. |
| `rewrite` | Fully rewrite a source draft into your voice and de-AI it. |
| `light-edit` | Minimally fix clear AI tells / anti-voice slips; leave matching text alone. |
| `audit` | Report AI patterns and voice mismatches, and explain them — no rewrite. |

## Quickstart

1. Put 1–10 writing samples in `profiles/default/samples/` (one file each; plain text or
   Markdown). Optionally add front-matter metadata — see `templates/sample-metadata.template.yaml`.
2. Ask Claude to run the skill in **`profile`** mode. It builds
   `profiles/default/voice-profile.yaml`, asking a few calibration questions only if samples are
   sparse or a trait is uncertain.
3. Ask for a **`draft`** or **`rewrite`**, giving the task and (for rewrite) the source draft.
4. Edit the result. If you want, have Claude **capture** your edits so the profile can improve
   over time (see [`edit-learning`](skills/write-like-me/references/edit-learning.md)).

## Layout

```
skills/write-like-me/SKILL.md   ← the skill entry point (modes + generation ladder)
skills/write-like-me/references/ ← taxonomy, schema, calibration, selection, reviews, edits
profiles/<name>/                 ← voice-profile.yaml + samples/ + edits/
templates/                       ← starter YAML for a profile and per-sample metadata
```

Multiple people (or contexts) can each have a `profiles/<name>/` directory; `default` is the
one used when none is named.

## What this is not

Not an AI detector, not fine-tuning, not stylometry. A writing-pattern score here flags
*patterns*; it is never proof that text is or isn't AI-generated. See `ATTRIBUTION.md` for the
sources adapted and their licenses.
