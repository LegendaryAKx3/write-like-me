# Personalized Humanization Skill

## Project goal

Build a Claude skill that combines two capabilities:

* removing common AI-writing patterns
* adapting writing to a specific user’s voice

The skill should work from a very small number of writing samples, ideally ten or fewer. It should rely heavily on existing open-source prompts, skill files, schemas, and lightweight code rather than introducing new research methods.

The core value is integration. The project should combine the strongest existing ideas into one practical workflow.

## Desired behavior

Given a task, source draft, and a small set of user writing samples, the skill should:

* preserve the original meaning and factual content
* resemble the user’s writing style
* avoid generic Claude or LLM writing habits
* avoid over-polishing the text
* use the most relevant user samples rather than every available sample
* improve from later user corrections
* remain understandable and editable as prompts, Markdown, YAML, or simple scripts

The design should remain useful with only one to ten samples.

## Main open-source sources

The coding agent should inspect these repositories directly, review their licenses, and decide what should be reused, adapted, or referenced.

### blader/humanizer

https://github.com/blader/humanizer

Primary source for general humanization.

Potentially useful material:

* AI-writing pattern taxonomy
* rewrite instructions
* audit workflow
* Claude skill structure
* examples of generic AI language
* rules around unnecessary framing, conclusions, vague claims, inflated language, and repetitive structures

This should likely provide the base humanization layer.

### Aboudjem/humanizer-skill

https://github.com/Aboudjem/humanizer-skill

Potentially useful for:

* named writing-pattern checks
* detect, rewrite, and edit modes
* explainable issue reporting
* lightweight scoring
* fallback voice presets
* deterministic checks or CLI structure

Any score should be treated as a writing-pattern score, not as proof that text is AI-generated.

### snowmays/style-alchemy

https://github.com/snowmays/style-alchemy

Potentially useful for:

* extracting a profile from writing samples
* storing a voice profile in YAML
* producing both detailed and compact style descriptions
* compiling a profile into a Claude skill
* separating writing contexts or domains
* connecting inferred style rules to sample evidence

This is a likely structural base for the voice-profile side of the project.

### gncll/voice-cloner-skill

https://github.com/gncll/voice-cloner-skill

Potentially useful for low-sample calibration.

Relevant ideas include:

* asking the user targeted questions
* capturing banned words and phrases
* identifying preferred openings and endings
* punctuation preferences
* humor and formality preferences
* examples of writing that does not sound like the user
* generating a reusable user-specific skill

The interview should probably supplement the available samples rather than always running in full.

### wdzhwsh4067/ghostwriter-skills

https://github.com/wdzhwsh4067/ghostwriter-skills

Potentially useful for:

* compact voice cards
* do and do-not rules
* recurring structural habits
* authenticity checks
* avoiding invented personal experiences
* separating personal voice from output format
* calibration questions

The full content-production system is probably unnecessary, but the voice-capture structure may be useful.

### houtini-ai/voice-analyser-mcp

https://github.com/houtini-ai/voice-analyser-mcp

Potentially useful for:

* example-first generation
* keeping real samples in the drafting context
* sample processing
* skill generation
* avoiding dependence on abstract style labels alone

The MCP or sitemap-specific parts do not need to be retained unless they are useful to the final implementation.

## Core design direction

The skill should probably have four conceptual stages:

```text
user samples and preferences
        ↓
voice profile and anti-voice rules
        ↓
generation using relevant real examples
        ↓
voice, humanization, and factual-preservation review
```

The exact architecture is open-ended.

A prompt-only implementation may be sufficient for the first version. Lightweight scripts can be added where they remove repetitive manual work.

## Low-sample constraints

The system must avoid pretending that a small sample set provides a complete model of the user’s voice.

Possible behavior:

* one or two samples produce a provisional profile
* repeated traits across several samples receive higher confidence
* explicit user statements can override uncertain inferences
* inferred rules retain references to the samples they came from
* different contexts can eventually have separate profiles
* the system avoids making personality claims from writing style

The coding agent should decide how confidence is represented.

## Voice profile

A useful profile may contain categories such as:

```yaml
voice:
  directness:
  formality:
  sentence_rhythm:
  paragraph_style:
  punctuation:
  vocabulary:
  formatting:

structure:
  openings:
  transitions:
  endings:

anti_voice:
  words_to_avoid:
  structures_to_avoid:
  tones_to_avoid:

generation:
  preserve_irregularities:
  copy_distinctive_phrases:
  invent_personal_details:
```

This schema is only a starting point.

The final profile should stay compact enough to include in prompts without overwhelming the actual writing samples.

## Positive and negative examples

The system should use both:

* examples that genuinely sound like the user
* examples or patterns that clearly do not sound like the user

Negative examples may be especially helpful with very few positive samples.

Useful calibration questions could include:

```text
Which sample sounds most like you?

What kind of wording never sounds like you?

What do AI-written drafts usually get wrong?

Are there phrases, structures, or punctuation styles you avoid?
```

The exact interview format is open-ended.

## Sample selection

The skill should not automatically insert every sample into every task.

It should select examples relevant to the current:

* writing type
* audience
* purpose
* level of formality
* length

With ten or fewer samples, simple metadata or rule-based ranking may be enough. Embeddings are optional rather than required.

## Generation approach

The generation prompt should prioritize:

```text
1. factual and semantic preservation
2. relevant real user examples
3. explicit voice rules
4. humanization rules
```

Real examples should be treated as stylistic evidence, not as factual sources.

The skill should avoid:

* copying distinctive phrases unnecessarily
* inventing experiences or personal details
* adding introductions or conclusions the user did not request
* forcing random sentence variation
* rewriting text that already matches the target voice
* applying generic humanization rules when they conflict with the user’s real style

The coding agent should derive the actual prompt from the source repositories where possible.

## Review passes

The final workflow should include some combination of the following reviews.

### Voice review

Check whether the output matches the selected samples and profile.

Possible dimensions:

* directness
* formality
* sentence rhythm
* paragraph density
* vocabulary
* punctuation
* structure
* anti-voice violations

### Humanization review

Use adapted rules from the humanizer repositories to detect common LLM patterns.

Possible checks:

* generic setup
* unnecessary summaries
* stock transitions
* inflated importance
* vague authority claims
* artificial balance
* repetitive sentence templates
* excessive headings
* overly polished phrasing

### Factual-preservation review

Check that the rewrite has not changed:

* names
* numbers
* technical details
* qualifications
* negations
* accomplishments
* scope of claims

For resumes, technical work, and academic writing, factual preservation should override stylistic improvements.

The exact number and ordering of review passes are open-ended.

## Learning from edits

The system should retain useful information when the user edits generated text.

Possible stored data:

```text
original draft
user-edited version
task context
diff
possible style preference
confidence
```

Repeated corrections may be promoted into profile rules.

One correction should not automatically become a permanent rule unless the user explicitly states it as a preference.

The implementation can remain prompt-based. A simple diff plus a summarization prompt may be enough.

## Possible modes

The skill may expose modes such as:

* profile
* draft
* rewrite
* light edit
* audit

The exact command structure is open-ended.

## Likely repository structure

```text
personal-humanizer/
  skills/
    personal-humanizer/
      SKILL.md
      references/

  profiles/
    default/
      voice-profile.yaml
      samples/
      edits/

  scripts/
    ingest_samples.py
    select_samples.py
    capture_edit.py
    update_profile.py

  templates/
```

This is only a suggested structure.

The implementation should avoid unnecessary infrastructure.

## Things that probably do not need to be built

Unless they become clearly useful, avoid:

* neural authorship models
* fine-tuning
* AI-detector optimization
* large vector databases
* complex stylometric dashboards
* research-grade authorship attribution
* heavy dependency chains

The project should remain mainly a Claude skill with lightweight supporting code.

## What should be reused

Prefer adapting existing material for:

* humanization prompts
* AI-pattern taxonomies
* voice-profile schemas
* calibration questions
* negative-style rules
* audit prompts
* skill packaging
* sample-to-profile workflows
* edit-analysis prompts

Where possible, preserve attribution and license information in a dedicated file.

## What will likely still need custom integration

Some glue work will probably be required for:

* combining the profile and humanizer prompts
* deciding which samples to include
* handling low-confidence profiles
* maintaining separate user profiles
* storing and applying edit feedback
* coordinating review passes
* resolving conflicts between generic humanization rules and the user’s actual style

This integration should remain straightforward rather than novel.

## Suggested first milestone

Build a prompt-first prototype that:

* accepts one to ten samples
* generates a provisional voice profile
* allows a small calibration step
* selects relevant samples
* drafts or rewrites text
* runs a restrained humanization review
* verifies factual preservation
* produces an audit explaining major changes

The prototype should be evaluated primarily by how little the user needs to edit the result and whether the user recognizes the output as closer to their own writing.

## Success criteria

A strong first version should:

* produce useful output from very few samples
* avoid overstating confidence in the profile
* preserve factual content
* avoid generic AI language
* follow explicit user preferences
* retain some natural irregularity
* explain why it changed text when asked
* improve from repeated user edits
* remain easy to inspect and modify
* rely substantially on existing open-source work rather than custom invention
