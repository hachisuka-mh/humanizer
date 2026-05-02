# Voice Fingerprint Schema

The voice fingerprint is a structured profile of the user's actual writing habits, derived from samples they supply. It calibrates rewrites to match their *quantitative* style — sentence length distribution, punctuation density, hedging rate, vocabulary preferences — without copying their specific phrases (which produces performative imitation).

## Storage location

The fingerprint lives at `${HOME}/.humanizer/voice-fingerprint.md`. The `/humanize-setup` command creates the directory if it doesn't exist. The skill checks this path on every run; if absent, the calibration step is skipped.

## File format

The fingerprint is a single markdown file with YAML frontmatter for state and structured sections for metrics. Markdown keeps it human-readable so the user can inspect or edit it manually.

## Schema

```markdown
---
fingerprint_version: 1
created: 2026-05-02
last_updated: 2026-05-02
sample_count: 5
total_humanize_runs: 0
runs_since_last_refresh: 0
refresh_interval: 10
---

# Voice Fingerprint

## Sample inventory

1. Investor update email — 2026-04-12 — 312 words
2. Internal Slack message — 2026-04-15 — 87 words
3. Blog post draft — 2026-04-20 — 728 words
4. Product PRD — 2026-04-25 — 1,140 words
5. LinkedIn post — 2026-04-28 — 156 words

Total: 5 samples, 2,423 words.

## Sentence length distribution

- Mean: 14.2 words
- Median: 12 words
- Stddev: 8.6 words
- Min: 2 words
- Max: 47 words
- Sentences ≤5 words: 14% (high — author uses short sentences deliberately)
- Sentences 6–15 words: 49%
- Sentences 16–25 words: 26%
- Sentences ≥26 words: 11% (moderate — author allows long sentences when content warrants)

Burstiness signal: HIGH. The author varies sentence length significantly.

## Punctuation density (per 1,000 words)

- Periods: 71
- Commas: 92
- Semicolons: 4 (rare — author avoids semicolons)
- Colons: 8
- Em dashes: 0 (author does not use em dashes)
- Parentheses: 14 (moderate — used for asides)
- Ellipses (...): 2 (rare)
- Exclamation marks: 1 (rare — author rarely uses)
- Question marks: 6

## Paragraph structure

- Mean paragraph length: 3.1 sentences
- Single-sentence paragraphs: 22% (high — author uses one-liners)
- 5+ sentence paragraphs: 8% (low — author keeps paragraphs tight)

## Hedging and assertion patterns (per 1,000 words)

- Soft hedges ("I think", "probably", "maybe", "sort of", "kind of"): 6
- Confident assertions (no hedging, declarative): dominant
- "I" frequency: 18 per 1,000 words (moderate first-person use)
- "We" frequency: 9 per 1,000 words

Voice signal: ASSERTIVE with selective hedging. Author typically asserts first, hedges when actually uncertain.

## Opening patterns

- Sentences starting with subject pronoun (I/We/They): 31%
- Sentences starting with conjunction (And/But/Because/So): 12%
- Sentences starting with prepositional phrase: 14%
- Sentences starting with subject noun: 35%
- Other: 8%
- Lowercase sentence starts: never
- Fragment / one-word sentence openers: occasionally (3 instances across samples)

## Closing patterns

- Sentences ending with period: 92%
- Sentences ending with question mark: 6%
- Sentences ending with exclamation: <1%
- Trail-off endings (...): rare
- Sign-off habits (in email samples): "—Mark" / no sign-off (varies)

## Vocabulary

### Top 25 content words (excluding stop words)

team, product, customer, build, ship, user, problem, work, way, time, data, code, AI, value, growth, model, approach, point, real, fast, good, simple, just, need, want

### Words conspicuously absent (vs. baseline AI vocabulary)

delve, tapestry, landscape, realm, sphere, robust, comprehensive, holistic, multifaceted, leverage, foster, garner, navigate (figurative), seamless, robust, intricate

### Domain-specific vocabulary

ARR, MRR, retention, churn, ICP, PMF, runway, burn, ARR-per-employee, pipeline, ramp, attribution, instrumentation

### Contractions

Yes, frequent. don't / can't / won't / I'm / we're / it's all common.

## Voice quirks

- Sentence fragments used deliberately: yes (occasional, for emphasis)
- First-person frequency: moderate (uses "I" but not exclusively)
- Italics for emphasis: occasional
- Parentheticals: used selectively, rarely stacked
- Profanity/slang: mild, occasional ("damn", "bullshit", "weird")
- Tonal shifts: comfortable mixing technical detail with conversational asides

## Register

- Default tone: direct, conversational-professional
- Formality (1=lowest, 10=highest): 4
- Will become more formal in: investor communications, board materials
- Will become more casual in: Slack, internal docs, LinkedIn posts

## Calibration rules for rewrites

When humanizing text for this user:

1. Target sentence-length burstiness HIGH. Keep ≥10% of sentences under 6 words.
2. Cap em dash count at 0. Cap semicolon count at ≤4 per 1,000 words.
3. Use contractions freely.
4. Default to ASSERTIVE register; hedge only when content is genuinely uncertain.
5. Never use the absent-vocabulary list above.
6. Allow occasional sentence fragments for emphasis.
7. Single-sentence paragraphs are welcome. Don't pad to 3+ sentences per paragraph.
8. First-person "I" is fine and natural for this author.
9. Sign-offs and verbal handshakes are not part of this author's standalone-content style.
```

## How to compute the metrics

When `/humanize-setup` runs, for each sample:

1. **Tokenize sentences** by `.!?` followed by whitespace + capital letter (or end of file). Count words per sentence.
2. **Tokenize words** by whitespace, strip punctuation. Compute total word count, top words (after stop-word removal), check for vocabulary in known AI clusters.
3. **Count punctuation** per 1,000 words for each character class.
4. **Compute paragraph stats** by splitting on blank lines, counting sentences per paragraph.
5. **Detect hedging** by counting matches against a hedge-phrase list.
6. **Detect opening patterns** by looking at the first word of each sentence.
7. **Detect closing patterns** by looking at the last character + last word of each sentence.

Aggregate across all samples weighted by sample word count.

## Merging vs. replacing

When `/humanize-setup` is re-run with new samples:

- **Add** new samples to the inventory list (don't drop old ones unless the user asks to)
- **Recompute** all aggregate metrics across the full sample corpus
- **Reset** `runs_since_last_refresh` to 0
- **Increment** `sample_count`
- **Update** `last_updated`
- Keep `created` unchanged
- Keep `total_humanize_runs` unchanged

The user can also explicitly say "replace samples" or "drop sample N" during setup. The skill should handle both flows.

## Why metrics-only and not prose imitation

A common failure mode: the skill tries to learn the user's specific phrases ("Mark says 'shipping fast' a lot") and inserts them into rewrites. This produces performance, not voice. The user notices their own phrases used in contexts they wouldn't have used them, and the rewrite reads as parody.

Metrics-only calibration avoids this by matching *structural* habits (sentence length variance, punctuation density, paragraph shape, hedging rate) without copying *specific* content. The resulting rewrite sounds like the user not because it uses their words, but because it has their rhythm.
