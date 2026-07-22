# Attribution & Licenses

`write-like-me` is an **integration** project. It does not vendor any upstream repository
wholesale. Instead it adapts ideas, taxonomies, schemas, and prompt patterns from the
open-source projects below into fresh, trimmed files. This document credits each source and
records its license. All sources are under permissive licenses (MIT or Apache-2.0), which allow
adaptation with attribution.

If you copy larger verbatim chunks from any of these into your own fork, retain the upstream
license text alongside the copied material.

---

## Sources

### blader/humanizer — MIT
- URL: https://github.com/blader/humanizer
- Adapted here: the AI-writing pattern taxonomy (used as the base for
  `skills/write-like-me/references/humanization-patterns.md`) and the single-`SKILL.md` shape.

### Aboudjem/humanizer-skill — MIT
- URL: https://github.com/Aboudjem/humanizer-skill
- Adapted here: the detect / rewrite / light-edit / audit **mode split**, a few additional
  patterns folded into the taxonomy, and the framing that a writing-pattern score is **not**
  proof that text is AI-generated (see `references/review-passes.md`).

### snowmays/style-alchemy — MIT
- URL: https://github.com/snowmays/style-alchemy
- Adapted here: the samples → YAML voice-profile workflow and the practice of linking inferred
  style rules back to the sample evidence they came from (see `references/voice-profile-schema.md`).

### gncll/voice-cloner-skill — MIT
- URL: https://github.com/gncll/voice-cloner-skill
- Adapted here: the low-sample calibration interview — banned words/phrases, preferred openings
  and endings, punctuation preferences, and the anti-example question
  (see `references/calibration-questions.md`).

### wdzhwsh4067/ghostwriter-skills — MIT
- URL: https://github.com/wdzhwsh4067/ghostwriter-skills
- Adapted here: the compact "voice card" idea, do / do-not rule lists, the authenticity pass
  (no invented experiences), and the separation of personal voice from output format.

### houtini-ai/voice-analyser-mcp — Apache-2.0
- URL: https://github.com/houtini-ai/voice-analyser-mcp
- Adapted here: the **exemplar-first** principle — keep real user samples in the drafting
  context and only assert style rules where sample evidence supports them. The MCP server and
  sitemap crawler are intentionally not used.

---

## License of this project

This project's original glue (the integration prompts, schema, and workflow) is available under
the MIT License. Adaptations from Apache-2.0 material (houtini-ai/voice-analyser-mcp) are concept
level, not code; if you reuse Apache-2.0 code directly, include its `NOTICE` as required.
