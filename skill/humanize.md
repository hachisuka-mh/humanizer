---
description: Remove AI writing patterns from text
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, AskUserQuestion
argument-hint: [text or @file-path] [--from claude|gpt|gemini]
---

Apply the humanizer skill to the text provided in $ARGUMENTS.

If $ARGUMENTS contains a file path (e.g. @report.md or a plain path), read the file first, then humanize its contents.

If $ARGUMENTS is empty, ask the user to paste the text they want humanized or provide a file path.

Follow the full humanizer process:

0. **Pre-flight (NEW in v2.7.0):**
   - Try to `Read ~/.humanizer/voice-fingerprint.md`. If present, load it and note `total_humanize_runs`, `runs_since_last_refresh`, `refresh_interval`, and the calibration metrics. If absent, skip fingerprint-related steps.
   - Check whether $ARGUMENTS includes `--from claude`, `--from gpt`, or `--from gemini`. If yes, load the matching profile from `${CLAUDE_PLUGIN_ROOT}/skills/humanizer/references/model-profiles/<model>.md`. If not specified and the fingerprint doesn't have `skip_model_prompt: true`, ask once via AskUserQuestion: "Do you know which model produced this text? (Claude / GPT / Gemini / Unknown / Don't ask me again)"
1. Read `${CLAUDE_PLUGIN_ROOT}/skills/humanizer/references/patterns.md` to load the full pattern catalog (38 patterns as of v2.8.0+)
2. Read `${CLAUDE_PLUGIN_ROOT}/skills/humanizer/references/detection-heuristics.md` to load the detection scoring framework
3. **Zero-tolerance pre-pass (do this before anything else):**
   - Find every em dash (`—`) in the text and replace it. Use commas, colons, periods, or restructure the sentence. Zero em dashes are allowed in the output.
   - Find every section symbol (`§`) and delete it, unless it's a genuine legal statute citation (e.g., "17 U.S.C. § 107"). Replace with the word "section" only if it actually refers to one. Do not leave `§` as a decorative marker, pseudo-header, or emphasis device.
   - Find every pilcrow (`¶`), dagger (`†` `‡`), decorative arrow (`→` `⇒` `▸` `►`), mid-prose bullet (`•`), multiplication sign used as "times" (`×`), and single-character ellipsis (`…`). Replace per the table in SKILL.md.
   - Replace every curly quote (`"` `"`) with a straight quote (`"`). Replace every curly apostrophe (`'`) with a straight apostrophe (`'`). **Exception:** if the curly quote is wrapping a genuine quotation — attributed dialogue, a cited passage, or a verbatim excerpt where the original typography matters — leave it alone. Only convert curly marks that appear in the writer's own prose (decorating single words, contractions, emphasized phrases).
   - Remove all chatbot artifact phrases ("I hope this helps", "Let me know if you'd like", "Of course!", "Great question!", etc.)
4. Scan the input for all 38 AI writing patterns and rewrite
5. **Apply model profile (NEW in v2.7.0)** if loaded in step 0: re-scan with elevated weight for the patterns flagged in the profile. Strip the model-specific phrase fingerprints aggressively.
6. Run the anti-AI audit: "What makes the below so obviously AI generated?" List any remaining tells and revise.
7. **Voice check:** verify you haven't swapped AI register for folksy-overcorrection register (phrases like "look,", "let's be real", "you've gotta", "bottom line", "at the end of the day", "trust me", "not gonna lie"). Authentic voice is specific and direct, not hype-bro. Fix any overcorrection.
8. **Voice fingerprint calibration (NEW in v2.7.0)** if loaded in step 0: rewrite to match the user's quantitative habits — sentence length distribution, punctuation density, hedging rate, paragraph structure, contraction use, and voice quirks. Avoid words flagged as "conspicuously absent." DO NOT copy specific phrases from the user's samples.
9. **Final symbol scan:** Search the full output one more time for `—`, `§`, `¶`, `→`, `×`, `…`, and curly quotes. Remove any that remain.
10. Run the detection audit using the 7-dimension scoring framework:
    - Score the text on all 7 dimensions (sentence variation, word choice, paragraph structure, transitions, voice, coherence, unicode fingerprint)
    - Sum to a raw score 0-20
    - **Map the raw score to the AI-detection probability percentage** using the table in `references/detection-heuristics.md` (NEW in v2.8.2)
    - If Medium or High risk (raw 4+, ~28%+ estimate): identify the highest-scoring dimensions, revise to target them, re-score
    - Repeat until Low risk (raw 0-3, ~5-18% estimate)
11. **Update run counter (NEW in v2.7.0)** if fingerprint exists: increment `total_humanize_runs` and `runs_since_last_refresh` in `~/.humanizer/voice-fingerprint.md`. Use Bash + sed (see SKILL.md "Voice fingerprint update mechanics" for exact commands). After incrementing, check whether `runs_since_last_refresh >= refresh_interval` (default 10). If yes, surface a one-line refresh prompt above the final output.
12. Output the final rewrite with:
    - **AI-detection estimate** (NEW in v2.8.2): one-line headline `AI-detection estimate: X% (Low/Medium/High risk, raw score N/20)`
    - **Dimension breakdown**: one-line list showing each dimension's contribution
    - The 2-3 signals that were hardest to clear (if any revision rounds were needed)
    - A brief summary of the most significant changes made
    - The refresh prompt if the counter triggered it (e.g., "Heads up: you've run /humanize 10 times since the last fingerprint refresh. Run `/humanize-setup` with 1-2 recent samples to keep your fingerprint current.")
    - Caveat line if estimate ≥ 30%: "Heuristic estimate. Real commercial detectors vary; this number reflects our 7-dimension rubric, not any specific detector's output."
