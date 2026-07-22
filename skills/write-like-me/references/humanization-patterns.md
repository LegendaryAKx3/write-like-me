# AI-Writing Pattern Taxonomy

Patterns that make text read as generic LLM output. Adapted from **blader/humanizer** (the base
33-pattern set, 4 categories) with a few additions from **Aboudjem/humanizer-skill**. See
[ATTRIBUTION.md](../../../ATTRIBUTION.md).

**How to use this.** These are *defaults for generic AI prose*, not universal laws. The
[generation ladder](generation-guidelines.md) puts the user's real style **above** these rules —
if the user's samples genuinely do a thing on this list, it is their voice, not a defect. Flag,
don't reflexively "fix." Prefer removing a pattern to adding new scaffolding.

---

## 1. Content patterns

- **Significance inflation** — calling things "crucial," "essential," "vital," "game-changing,"
  "in today's fast-paced world." Fix: state the thing plainly; let importance be implicit.
- **Name-dropping / authority padding** — gratuitous references to famous names, studies, or
  frameworks that add nothing. Fix: cut unless load-bearing.
- **Superficial analysis** — restating the obvious as insight ("this highlights the importance
  of…"). Fix: cut or replace with a concrete claim.
- **Promotional language** — brochure tone, "seamless," "robust," "powerful," "cutting-edge."
  Fix: describe what it does, not how great it is.
- **Vague attribution** — "experts say," "studies show," "it is widely believed," "many argue."
  Fix: name the source or drop the claim.
- **Formulaic challenges/limitations** — a tacked-on "however, challenges remain" paragraph.
  Fix: keep only real, specific caveats.

## 2. Language patterns

- **AI vocabulary** — delve, leverage, utilize, foster, navigate, realm, landscape, tapestry,
  underscore, testament, boasts, elevate, unlock, embark, harness. Fix: plainer verbs/nouns.
- **Copula avoidance** — over-nominalized "serves as / functions as / acts as" instead of "is."
- **Negative parallelism** — "It's not just X, it's Y" / "not only… but also." Fix: say Y.
- **Rule of three** — reflexive triples ("fast, reliable, and scalable"). Fix: one or two, or a
  real list.
- **Synonym cycling / elegant variation** — swapping words to avoid repetition ("the model… the
  system… the framework… the tool" for one thing). Fix: repeat the plain word.
- **False ranges** — "from X to Y" pairs that aren't a real spectrum. Fix: name the actual items.
- **Passive voice overuse** — hiding the actor. Fix: name who does what, where it reads naturally.

## 3. Style patterns

- **Em/en-dash overuse** — dashes as an all-purpose connector. Fix: commas, periods, or restructure.
- **Boldface overuse** — bolding phrases mid-sentence for emphasis. Fix: let word choice carry it.
- **Inline headers / fragmented headers** — turning every idea into a mini-heading. Fix: prose.
- **Title Case Everywhere** — Fix: sentence case.
- **Emoji decoration** — Fix: remove unless the user's voice uses them.
- **Curly-quote / typographic tics** — mixed smart/straight quotes, unusual glyphs. Fix: normalize.
- **Hyphenated-pair adjectives** — "next-level, high-impact, results-driven" stacking. Fix: cut.
- **Persuasive tropes** — "Imagine a world where…," "Let's dive in." Fix: start with substance.
- **Signposting** — "Firstly, secondly, in conclusion," "As mentioned above." Fix: let structure
  show itself.
- **Excessive headings / bulletization** — chopping short prose into headers and bullets. Fix:
  paragraphs when the content is prose.

## 4. Communication patterns

- **Chatbot artifacts** — "Certainly!," "I hope this helps," "As an AI…," "Great question."
- **Unprompted disclaimers** — "It's important to note," "Please consult a professional" when not
  asked. Fix: remove unless genuinely warranted.
- **Sycophantic tone** — "That's a fantastic point." Fix: neutral.
- **Filler phrases** — "at the end of the day," "when it comes to," "in order to," "the fact
  that." Fix: cut.
- **Hedging pile-up** — "may, might, could, perhaps, generally, typically" stacked. Fix: keep at
  most one hedge where genuine.
- **Generic conclusions** — "In conclusion, X is a powerful tool that…" Fix: end on the last real
  point, or don't add a conclusion the user didn't ask for.
- **Manufactured punchlines / aphorisms** — a neat closing one-liner ("And that changes
  everything."). Fix: cut.
- **Rhetorical openers** — "Have you ever wondered…?" Fix: state the point.
- **Artificial balance** — forcing "on the one hand / on the other" symmetry. Fix: take a position
  if the user's voice does.

## 5. Additional / forensic (from Aboudjem)

- **Uniform sentence length (low burstiness)** — human writing varies sentence length; AI clusters
  around ~18 words. Fix: only if the *user's* samples are varied — don't force variation otherwise.
- **Treadmill / restating transitions** — each paragraph re-summarizing the last. Fix: cut.
- **Unicode obfuscation / stray artifacts** — non-breaking spaces, zero-width chars, placeholder
  text ("[insert X]"), leftover reasoning. Fix: strip.
- **False agency** — attributing intent to abstractions ("the data wants to tell us"). Fix: rephrase.

---

## Anti-over-correction guardrails

- Do **not** add random typos, slang, or fake imperfection to "sound human."
- Do **not** shorten everything; some voices are long-winded.
- Do **not** remove a pattern that the user's own samples clearly and repeatedly use.
- When a humanization rule and an `observed`/`confirmed` voice rule conflict, the voice rule wins.
