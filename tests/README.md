# Verifying the skill

The skill is prompts + YAML, so "testing" means invoking it and checking behavior. The fixtures
in `fixtures/` give you a coherent test voice and a deliberately AI-sounding draft.

## The fixture voice (what the profile should capture)

`fixtures/samples/*` are four short pieces in one consistent voice: direct (leads with the
point), plain vocabulary (no buzzwords), short 2–4 sentence paragraphs, dry understatement, hard
stops with no summary paragraph, sparing punctuation. A good `profile` run should surface roughly
these traits — and mark them `provisional`/`observed` honestly given only four samples.

## Steps

1. **Lint / load.** Confirm `skills/write-like-me/SKILL.md` has valid front-matter (`name`,
   `description`) and that every `references/*.md` link resolves. Confirm the skill is discoverable
   by your Claude skill runtime.

2. **profile mode.** Point the skill at `tests/fixtures/samples/` (or copy them into
   `profiles/default/samples/`). Expect a `voice-profile.yaml` with:
   - per-rule `confidence` + `evidence` populated,
   - `anti_voice` including buzzwords like `leverage`/`seamless` and a rhetorical-opener ban,
   - a `meta.notes` caveat that four samples is provisional.
   With ≤3 samples it should offer a few calibration questions; with four consistent samples it
   may skip them.

3. **rewrite mode.** Feed `fixtures/ai-draft-to-rewrite.md`. Check the output:
   - **facts preserved**: "42%", "staging", "Redis", "March 3rd", "one-hour", "auth service",
     "token refresh" all survive with unchanged scope;
   - **patterns removed**: no "In today's fast-paced…", "it's important to note", "leverage",
     "seamlessly", "Firstly/Secondly/Finally", "At the end of the day", "In conclusion", "that
     changes everything";
   - **voice moved** toward the fixtures (short paragraphs, plain, hard stop);
   - **no over-polish / no invented facts.**

4. **light-edit mode.** Feed the same draft asking for a light touch. Expect a *smaller* diff than
   rewrite — the worst tells gone, structure largely intact.

5. **audit mode.** Feed the same draft. Expect a report naming specific patterns (with the
   offending spans) and voice mismatches, **no rewrite**, and — if scored — the "writing-pattern,
   not AI-detection" caveat.

6. **edit learning.** Hand back a lightly edited version of an output and ask the skill to capture
   it. Expect a record in `profiles/default/edits/` marked `provisional`, and confirm a single
   edit is **not** promoted into `voice-profile.yaml`.

## Pass criteria

Every fact preserved in steps 3–5; flagged AI patterns removed only when they aren't part of the
user's real voice; profile honesty (confidence/evidence) intact; single edits not auto-promoted.
