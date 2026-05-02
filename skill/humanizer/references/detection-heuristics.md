# AI Detection Heuristics

How AI detectors work, and how to score text against their signals before calling a rewrite done.

---

## How AI Detectors Work

Most commercial AI detectors (GPTZero, Originality.ai, Copyleaks, Turnitin, etc.) use two core measurements:

**Perplexity**: How surprising or unpredictable the word choices are. Low perplexity = AI chose the statistically safest word at every step. High perplexity = more unusual, specific, or idiosyncratic word choices. Human writing has higher perplexity overall.

**Burstiness**: How much sentence length varies within a passage. AI tends toward medium-length sentences with low variance. Humans write in bursts: very short sentences followed by much longer ones, then fragments, then compound sentences. Low burstiness = AI-like uniformity.

Some detectors also use:
- **Vocabulary distribution**: AI overuses certain word clusters; humans use rarer synonyms and domain-specific terms
- **Structural regularity**: AI paragraphs tend to be similar in length and follow predictable topic-sentence patterns
- **Transition density**: AI uses more explicit connective transitions; humans often drop them or use implicit ones
- **Coherence uniformity**: AI text is often *too* coherent and well-organized; humans meander, digress, and contradict themselves occasionally
- **Unicode fingerprinting (newer detectors)**: presence of em dashes, curly quotes, section symbols (§), and decorative arrows in text that was supposedly typed in a normal editor is a strong supervised-learning signal for AI authorship. These characters are rare on a US keyboard but common in tokenizer vocabularies.

---

## Detection Risk Scoring Framework

Score the text on each dimension. Total determines overall risk.

### Dimension 1: Sentence Length Variation (Burstiness)

Read the text and estimate sentence length distribution:

| Pattern | Score |
|---------|-------|
| Most sentences are 15-25 words, very few short or long outliers | **+3 (High risk)** |
| Moderate variation, but no very short (1-5 word) sentences anywhere | **+2** |
| Good variation with at least a few very short and very long sentences mixed in | **+1** |
| Clearly variable rhythm: short punchy sentences alongside long flowing ones | **+0** |

**Fix:** Add deliberate short sentences. Break compound sentences. Leave a one-liner standing alone. Let a thought run longer than it needs to.

---

### Dimension 2: Word Choice Predictability

Look for overused AI vocabulary and safe, expected word choices:

| Pattern | Score |
|---------|-------|
| Multiple AI vocabulary words (see full list below) | **+3** |
| 1-2 AI vocabulary words remaining | **+2** |
| No AI vocabulary, but word choices feel generic and "most likely" throughout | **+1** |
| Specific, idiosyncratic, or domain-specific word choices that feel like a particular person | **+0** |

**Full AI vocabulary reference list (check against all of these):**

Classic (pre-2024): additionally, crucial, foster, highlight, pivotal, showcase, tapestry, testament, underscore, vibrant, landscape, enhance, delve, garner, align, interplay, intricate, enduring

New 2025-era additions: genuinely, meaningfully, seamlessly, robust, holistic, nuanced, leverage (verb), deep dive, unpack, double-click (verb), bottom line, worth noting, that said, fundamentally, ultimately (as filler opener), under the hood, at scale, end-to-end, best-in-class, mission-critical

**Fix:** Replace generic verbs with specific ones. Use the actual name of a thing rather than a category. Pick the slightly unexpected synonym. Let one unusual word choice land per paragraph.

---

### Dimension 3: Paragraph Structure Regularity

Evaluate paragraph length and internal structure:

| Pattern | Score |
|---------|-------|
| All paragraphs are 3-5 sentences; each starts with a topic sentence; all follow the same shape | **+3** |
| Most paragraphs are similar in length and structure | **+2** |
| Some variation in paragraph length but internal structure is still formulaic | **+1** |
| Paragraph lengths vary noticeably: some are 1 sentence, some are long, structure is irregular | **+0** |

**Fix:** Make one paragraph a single sentence. Let another run long and unstructured. Break the topic-sentence-body-close pattern.

---

### Dimension 4: Transition and Connective Density

Count explicit connective phrases and meta-framing:

| Pattern | Score |
|---------|-------|
| Frequent use of "Additionally," "Furthermore," "Moreover," "In addition," "As a result," "Therefore," "Consequently," "That said," "Worth noting," "The reality is," "Put another way" | **+3** |
| Some explicit transitions or meta-framing phrases but not pervasive | **+2** |
| Light use, but the writing still over-explains logical connections that a reader could infer | **+1** |
| Transitions are implicit or omitted; the reader is trusted to follow the logic | **+0** |

**Fix:** Delete the transitional word and let the next sentence just start. Trust the reader. Abrupt jumps between ideas are human.

---

### Dimension 5: Voice and Specificity

Does the text sound like a particular person, or like an averaged-out essay generator?

| Pattern | Score |
|---------|-------|
| No first-person, no opinions, no uncertainty, no humor, no specific details, could have been written about anything | **+3** |
| Neutral, competent writing but no individual voice or perspective | **+2** |
| Some personality present but still feels assembled rather than written | **+1** |
| Clearly a specific person's perspective: opinions, reactions, specific examples, or moments of uncertainty | **+0** |

**Fix:** Add one real opinion. Acknowledge something you don't know. Include a specific example with an actual name or number. React to something rather than just reporting it.

**Anti-fix (don't do this to force voice):** injecting folksy-overcorrection phrases ("look,", "let's be real", "you've gotta", "bottom line", "at the end of the day", "trust me"). These add the *costume* of voice without the substance. A detector won't flag them as AI, but a human reader will clock them as inauthentic performance, which defeats the goal.

---

### Dimension 6: Coherence and Organization

Is the writing suspiciously well-organized?

| Pattern | Score |
|---------|-------|
| Perfect logical flow, clear structure, all ideas connect, no digressions, no contradictions | **+2** |
| Well-organized but with minor imperfections | **+1** |
| Slightly meandering, with at least one digression, aside, or incomplete thought | **+0** |

**Fix:** Let a minor tangent stay in. Leave a thought partially open. Not every paragraph needs to advance the argument.

---

### Dimension 7: Unicode Fingerprint (NEW)

Scan the output for non-keyboard characters that betray AI authorship:

| Pattern | Score |
|---------|-------|
| Any `—` (em dash), `§` (section), `¶` (pilcrow), `→`/`⇒` (arrows in prose), `×` (as multiplication), `…` (single-char ellipsis), or curly quotes/apostrophes (`"` `"` `'` `'`) outside a genuine quotation | **+3** (automatic fail) |
| Only straight quotes in the writer's own prose. Curly quotes appear only inside genuine quotations, cited passages, or verbatim excerpts. Only ASCII punctuation otherwise, only `-` for dashes and `...` for ellipses. | **+0** |

**Fix:** Run a literal find-and-replace for every item above. Em dashes, §, ¶, arrows, ×, and ellipses are binary: clean output or don't ship. Curly quotes have one exception: if they wrap a genuine quotation or cited passage, leave the original typography alone. Everywhere else in the writer's own prose, convert them to straight.

---

## Total Score Interpretation

| Total | Risk Level | Action |
|-------|------------|--------|
| 0-3 | **Low**: Likely to pass detection | Proceed to output |
| 4-9 | **Medium**: May be flagged by sensitive detectors | Identify highest-scoring dimensions, revise, re-score |
| 10-20 | **High**: Will likely be flagged | Major revision needed; target all high-scoring dimensions |

---

## AI-Detection Probability Estimate (NEW in v2.8.2)

The raw 0-20 score is intuitive for the editor running the rubric, but most users want a single number that approximates "how likely is this to get flagged?" Use the table below to map the raw score to a heuristic detection-probability percentage.

**Important caveats:**

1. **This is heuristic, not calibrated.** The percentage estimates how a typical commercial detector (GPTZero, Originality.ai, Copyleaks, Turnitin) would respond to text scoring this many points on our rubric. Different detectors give different scores on the same text. The percentage is a rough guide, not a guarantee.
2. **The floor is ~5%, not 0%.** Modern detectors flag almost no text at literal 0%. Even genuinely human writing typically pings at 5-15% AI suspicion. A perfect 0 on this rubric still maps to ~5%.
3. **The ceiling is ~99%, not 100%.** A perfect 20 maps to 99%, not 100%, because no detector is fully confident on any text.
4. **The curve is steeper in the middle band.** Real detectors don't fire much until certain signal density crosses a threshold, then escalate quickly. The mapping reflects that.

| Raw score | Risk | AI-detection estimate |
|-----------|------|------------------------|
| 0 | Low | 5% |
| 1 | Low | 8% |
| 2 | Low | 12% |
| 3 | Low | 18% |
| 4 | Medium | 28% |
| 5 | Medium | 35% |
| 6 | Medium | 42% |
| 7 | Medium | 50% |
| 8 | Medium | 56% |
| 9 | Medium | 62% |
| 10 | High | 70% |
| 11 | High | 73% |
| 12 | High | 76% |
| 13 | High | 80% |
| 14 | High | 84% |
| 15 | High | 87% |
| 16 | High | 90% |
| 17 | High | 92% |
| 18 | High | 95% |
| 19 | High | 97% |
| 20 | High | 99% |

**Output format requirement:** every humanize run must surface the percentage at the top of the detection summary. Format:

```
AI-detection estimate: X% (Low/Medium/High risk, raw score N/20)
```

If the user asks for the "score," they mean this percentage. The raw score stays available as a debugging breakdown.

---

## Quick Checklist Before Calling It Done

Run through this fast before finalizing:

**Symbol scan (all must be zero):**
- [ ] Are there zero em dashes (`—`) in the output?
- [ ] Are there zero section symbols (`§`) in the output? (Exception: actual legal statute references.)
- [ ] Are there zero pilcrows (`¶`), daggers (`†` `‡`), or decorative arrows (`→` `⇒` `▸` `►`) in prose?
- [ ] In the writer's own prose, are all quotation marks and apostrophes straight (`"` `'`) rather than curly (`"` `"` `'`)? (Curly marks may stay when they wrap a genuine quotation, cited passage, or verbatim excerpt.)
- [ ] Are all ellipses typed as three periods (`...`), not the single character (`…`)?

**Rhythm and voice:**
- [ ] Is there at least one sentence under 6 words?
- [ ] Is there at least one sentence over 35 words?
- [ ] Does at least one paragraph break the topic-sentence structure?

**Vocabulary:**
- [ ] Are classic AI words gone? (additionally, crucial, foster, highlight, pivotal, showcase, tapestry, testament, underscore, vibrant, landscape, enhance, delve, garner, align)
- [ ] Are 2025-era AI words gone? (genuinely, seamlessly, robust, holistic, nuanced, leverage, deep dive, unpack, double-click, bottom line, worth noting, that said, fundamentally, at scale, under the hood, end-to-end)
- [ ] Are most "Furthermore / Additionally / Moreover / That said / Worth noting" transitions deleted?

**Voice (without overcorrection):**
- [ ] Is there at least one opinion, reaction, or moment of uncertainty?
- [ ] Is there at least one specific detail (name, number, example) rather than a vague claim?
- [ ] Has the text NOT been over-patched with folksy idioms? (Scan for "look,", "let's be real", "you've gotta", "bottom line", "at the end of the day", "trust me", "not gonna lie". If more than one appears and the overall register isn't already chatty, remove them.)

If you answered No to **any** symbol-scan item or 3+ of the rest: revise before outputting.

---

## What Detectors Cannot Easily Catch

These patterns resist detection. Use them to lower score:

- **Sentence fragments used deliberately.** Like this one.
- **Parenthetical asides** that add color without advancing the argument (the way a person actually thinks).
- **Self-corrections mid-sentence:** "or rather, what I mean is..."
- **Unexplained specificity:** dropping a number or name without explaining why it matters, trusting the reader
- **Tonal inconsistency:** one slightly informal sentence in an otherwise formal piece
- **Hedging that sounds genuine:** "I'm not sure this holds in every case, but..." rather than "It could potentially be argued that..."
- **References that aren't unpacked:** mentioning something as if the reader already knows it

---

## Important Note

AI detection is an arms race and no detection tool is definitive. The goal of this framework is not to game a specific detector. It's to make the writing genuinely more human by targeting the underlying signals (predictability, uniformity, voicelessness, unicode fingerprints) that all detectors converge on.

Text that scores Low on this framework will be harder to detect because *it is actually better written*, not because it exploited a loophole.

One caveat on Dimension 5: don't substitute folksy overcorrection for real voice. Detectors won't flag the idioms, but a thoughtful reader will notice the performance, and that's ultimately the judge that matters.
