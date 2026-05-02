# Model Profiles

Per-model rule weights for targeted scrubbing. Each profile lists the patterns most over-represented in that model's output and the specific phrases that act as model fingerprints.

## When to use

If the user identifies the source model (e.g., "this came out of Claude" / "this is GPT-5 output"), load the matching profile in addition to the universal pattern catalog. Apply elevated weight to the patterns flagged in the profile.

If the source model is unknown, the universal catalog is enough. Skip the profile step.

## Files

- `claude.md` — Claude 3.5+ / Claude 4+ idiosyncrasies (RLHF-y helpful-explainer voice, agentic narration, "Does that make sense?")
- `gpt.md` — GPT-4-turbo / GPT-4o / GPT-5 idiosyncrasies (formal connectives, "delve" vocabulary, em-dash appositives, tapestry/landscape metaphors)
- `gemini.md` — Gemini 1.5+ / 2+ idiosyncrasies (passive voice, encyclopedic register, default-to-bulleted-lists)

## How to extend

When a new model develops distinct tells, add a new profile file (e.g., `gpt-6.md`) without modifying the universal pattern catalog. The catalog stays stable; profiles evolve.
