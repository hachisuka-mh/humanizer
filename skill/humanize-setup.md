---
description: Build or refresh the user's voice fingerprint from writing samples
allowed-tools: Read, Write, Edit, Grep, Glob, AskUserQuestion, Bash
argument-hint: [optional file paths or sample text]
---

Build or refresh the user's voice fingerprint at `${HOME}/.humanizer/voice-fingerprint.md`. The fingerprint calibrates future humanize runs to match the user's actual writing habits.

This command can run in three modes:

**FIRST-TIME SETUP**: No fingerprint exists yet. Ingest 3-5 samples, compute metrics, write the file.

**REFRESH**: A fingerprint exists and the user wants to add new samples (or the run counter triggered a refresh prompt). Add samples to inventory, recompute metrics, reset run counter.

**REPLACE / EDIT**: The user wants to drop existing samples or restart. Confirm and rewrite the fingerprint.

---

## Process

### Step 1: Detect existing fingerprint

Check `${HOME}/.humanizer/voice-fingerprint.md`.

- If absent → first-time setup mode.
- If present → read it, summarize current state to user (sample count, last_updated, total_humanize_runs), and ask whether to refresh (add) or replace (start over).

### Step 2: Collect samples

If `$ARGUMENTS` already contains file paths or sample text, use those.

Otherwise, ask the user via AskUserQuestion to provide 3-5 samples of their actual writing. Good sample sources:

- Recent emails they sent (especially substantive ones, not one-liners)
- Blog posts, LinkedIn posts, or essays they've written
- Slack/Teams messages (longer ones, not "ok 👍")
- PRDs, decision docs, internal memos
- Investor updates, board materials, customer-facing notes

Bad sample sources (skip these):

- Things ghostwritten for them by another person or LLM
- Heavily-edited copy they didn't write themselves
- Forms or templated content
- Short messages under 50 words (not enough signal)

Ideal: a mix of registers (one casual, one professional, one long-form). 3 samples minimum, 5 ideal, more is fine.

### Step 3: Compute metrics for each sample

For each sample, compute the metrics defined in `${CLAUDE_PLUGIN_ROOT}/skills/humanizer/references/voice-fingerprint-schema.md`. Specifically:

1. **Sentence length distribution**: tokenize by `.!?` followed by whitespace+capital. Count words per sentence. Compute mean, median, stddev, min, max. Compute %-bucketed distribution (≤5 words, 6-15, 16-25, ≥26).
2. **Punctuation density**: count each punctuation class per 1,000 words.
3. **Paragraph structure**: split on blank lines, count sentences per paragraph, compute mean and % single-sentence and ≥5-sentence paragraphs.
4. **Hedging frequency**: count matches against the hedge phrase list (see below).
5. **Opening word patterns**: classify the first word of each sentence (subject pronoun / conjunction / prepositional phrase / subject noun / other).
6. **Closing patterns**: classify the last character + check trail-off habits.
7. **Top vocabulary**: extract top 25 content words after stop-word removal.
8. **Absent AI vocabulary**: check whether the AI vocabulary cluster (delve, tapestry, landscape, realm, robust, holistic, leverage, foster, etc.) is present or absent.
9. **Contractions**: count occurrences of don't / can't / won't / I'm / we're / it's / etc. Flag whether the author uses them.
10. **Voice quirks**: detect sentence fragments (sentences <4 words ending in period), italics use, parenthetical density, lowercase sentence starts.

### Step 4: Aggregate across samples

Weight by sample word count. The fingerprint is a corpus-level summary, not a per-sample one.

### Step 5: Write or update the fingerprint file

If first-time setup or replace mode: create the file fresh per the schema.

If refresh mode: read existing file, append new samples to the inventory, recompute aggregate metrics across the full corpus, reset `runs_since_last_refresh` to 0, increment `sample_count`, update `last_updated`. Preserve `created` and `total_humanize_runs`.

The directory `${HOME}/.humanizer/` may need to be created. Use bash `mkdir -p ${HOME}/.humanizer` first.

### Step 6: Report back

Tell the user:

- How many samples are now in the corpus
- Total word count
- 3-5 most distinctive metrics (e.g., "your average sentence is 12 words", "you use em dashes less than 1 per 1k words", "you start 12% of sentences with a conjunction")
- A note that the fingerprint will now be applied to future `/humanize` runs

---

## Hedge phrase list (for hedging frequency calculation)

Match these case-insensitively as substrings:

- "I think"
- "I believe"
- "in my view"
- "in my opinion"
- "probably"
- "maybe"
- "perhaps"
- "possibly"
- "I'm not sure"
- "kind of"
- "sort of"
- "could be"
- "might be"
- "tends to"
- "seems to"
- "appears to"

---

## Stop-word list (for top-vocabulary extraction)

Skip the following when extracting top content words:

the, a, an, and, or, but, of, in, on, at, to, for, with, from, by, as, is, are, was, were, be, been, being, have, has, had, do, does, did, will, would, could, should, may, might, can, this, that, these, those, I, you, he, she, it, we, they, my, your, his, her, its, our, their, me, him, them, us, what, who, whom, which, where, when, why, how, all, some, any, no, not, only, just, also, very, too, so, if, then, than, because, while, although, though, since, until, before, after, during, about, into, through, between, among, against, without, within, upon, under, over, more, most, less, least, much, many, few, several, each, every, both, either, neither, one, two, three, first, last, next

---

## Argument handling

If `$ARGUMENTS` is empty, run interactive mode (Step 1 → ask user for samples).

If `$ARGUMENTS` contains one or more file paths (e.g., `@samples/email1.txt @blog-post.md`), read those files and use them as samples.

If `$ARGUMENTS` contains pasted text directly, treat the entire argument string as a single sample.

If `$ARGUMENTS` is "replace" or "reset", run replace mode (drop existing fingerprint, prompt for fresh samples).

If `$ARGUMENTS` is "show" or "status", just print the current fingerprint summary and exit.

---

## Output

After running, output:

```
Voice fingerprint updated.

Location: ~/.humanizer/voice-fingerprint.md
Samples: X total (X new)
Word count: X total
Last updated: <date>

Most distinctive markers in your voice:
- <metric 1>
- <metric 2>
- <metric 3>

Future /humanize runs will calibrate to this fingerprint.
```
