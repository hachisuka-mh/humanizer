# Gemini Profile

Patterns over-represented in Google Gemini output (Gemini 1.5 Pro/Flash, Gemini 2 Pro/Flash, and successor models). Apply these with elevated weight when scrubbing text known to come from Gemini.

Gemini's training pulls heavily from web-encyclopedic corpora, and the fingerprint shows: passive voice over active, Wikipedia-style register, multi-clause introductory dependent phrases, and a strong preference for bulleted lists as the default response shape regardless of content.

---

## Elevated-weight patterns

### Pattern 5: Vague attributions and weasel words (HIGHEST priority)

Gemini over-uses encyclopedic attribution patterns: "It is widely recognized that", "Multiple studies have shown", "Researchers have found that", "Experts agree that", "It is generally accepted that", "Many sources indicate". These are stronger than the patterns Claude or GPT use, and they often appear without specific citations to back them up.

Strip aggressively. Replace with either a concrete attribution (named source + date) or a direct assertion.

### Pattern 1: Significance inflation

Gemini's encyclopedic training makes it especially prone to "stands as a testament to", "marks a pivotal moment in", "represents a significant development in the broader context of", "plays a key role in shaping". The frequency is higher than Claude or GPT.

### Pattern 14, 15: Boldface and inline-header lists — Gemini-specific bullet density

Gemini defaults to bulleted lists more aggressively than any other model. A simple definitional question becomes a 7-point bulleted list with bold lead-ins. The structural tell isn't just "lists exist"; it's "lists exist where prose would obviously be better."

### Passive voice (Gemini-specific structural pattern)

Not in the universal catalog because Claude and GPT do this less, but Gemini reaches for passive voice constantly: "The decision was made by the committee" rather than "The committee decided", "It has been observed that" rather than "We saw", "The product is considered to be" rather than "The product is".

Convert to active voice unless passive is genuinely needed for emphasis.

### Pattern 27: Meta-framing — Gemini variants

Gemini specifically favors "It is important to consider that", "It should be noted that", "It is worth observing", "One must consider", "It bears mentioning". The impersonal "one" / "it is" framing is Gemini-diagnostic.

---

## Gemini-specific phrase fingerprints

Strip on sight:

- "It is widely recognized that"
- "It is generally accepted that"
- "Multiple studies have shown"
- "Researchers have found that"
- "Experts agree that"
- "Many sources indicate that"
- "It bears mentioning that"
- "One must consider"
- "It should be noted that"
- "From a [adjective] perspective"
- "In terms of"
- "When it comes to"
- "With respect to"
- "Owing to the fact that"
- "Despite the fact that"
- "In light of"
- "By virtue of"
- "It can be argued that"
- "Such as", "including but not limited to"
- "Notable among these is"

## Gemini-specific structural fingerprints

- **Multi-clause dependent introductions.** Gemini opens sentences with long dependent clauses: "Given the increasing complexity of modern software systems and the corresponding rise in user expectations, organizations are finding that..." Restructure to lead with the subject.
- **Passive voice as default.** Active-voice rewrites usually shorten the sentence by 15-25% and clarify the actor.
- **Wikipedia register.** Encyclopedic neutrality, no first-person, no opinions, evenly-weighted "on the one hand / on the other hand" structure regardless of whether the topic actually has competing views.
- **Bulleted everything.** Even when prose would be clearer. If the input is mostly bulleted lists, consider whether the entire piece should be rewritten as connected prose.
- **Definition-list structure.** Gemini tends to define terms before discussing them ("X, which refers to Y, is..."), even when the term is well-known.
- **Multiple introductions.** Gemini sometimes effectively starts the answer twice — once with a high-level intro and once with a more specific lead-in. Cut the redundant first opening.

---

## Vocabulary skew

Gemini over-indexes on:

- "comprehensive" / "comprehensively"
- "various" / "numerous" / "myriad"
- "notably" (as filler adverb)
- "particularly" (especially "particularly notable")
- "primarily"
- "essentially" (used as filler)
- "fundamentally" (used as filler)
- "consequently"
- "subsequently"
- "accordingly"
- "thereby"
- "wherein" / "whereby"
- "encompass" / "encompasses"
- "constitute" / "constitutes"
- "facilitate" / "facilitates"
- "implement" / "implementation"
- "utilize" / "utilization" (where "use" would do)

The Latinate-formal cluster runs deeper in Gemini than in GPT or Claude. Replace with shorter, more specific words.

---

## Application

When Gemini is identified as the source:

1. Run the universal pattern pass first
2. Then re-scan specifically for:
   - Any "It is widely recognized" / "Multiple studies have shown" / "Experts agree" → strip or replace with specific attribution
   - Any passive-voice construction where active would work → convert to active
   - Any multi-clause dependent introduction → restructure to lead with the subject
   - Any "utilize" / "facilitate" / "implement" / "encompass" → replace with simpler verbs
   - Any bulleted list that should be prose → restructure
3. Add +2 to detection risk score for any pattern from the elevated list that survives
