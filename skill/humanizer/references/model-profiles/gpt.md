# GPT Profile

Patterns over-represented in OpenAI model output (GPT-4-turbo, GPT-4o, GPT-4.5, GPT-5, o-series reasoning models). Apply these with elevated weight when scrubbing text known to come from a GPT model.

GPT models lean toward formal, latinate vocabulary, heavy explicit transitions, and a default response shape that's heavier on structure (numbered lists, bold lead-ins, em-dash appositives). The fingerprint is "well-organized essay generator" rather than "helpful explainer."

---

## Elevated-weight patterns

### Pattern 7: AI vocabulary — GPT-specific clusters (HIGHEST priority)

GPT over-indexes hard on these: "delve into", "embark on", "navigate the complexities of", "tapestry", "landscape", "realm", "sphere", "underscore", "highlight" (as verb), "foster", "garner", "cultivate", "interplay", "intricate", "robust", "comprehensive", "multifaceted".

The "delve into" tell is so reliable it became a meme. Strip on sight.

### Pattern 13: Em dash overuse — GPT-specific appositive style

GPT particularly favors em-dashed appositive constructions: "The strategy — which has been in development for two years — relies on..." Multiple appositives per paragraph is almost diagnostic of GPT. The universal Rule 1 already strips em dashes; for GPT specifically, watch for the appositive *shape* surviving even after the em dash is replaced (parenthetical-feeling clauses dropped into the middle of sentences). Restructure the sentences, don't just swap punctuation.

### Pattern 14, 15: Boldface and inline-header lists

GPT defaults to numbered lists with bold lead-ins (`**1. Foo:** explanation`) for almost any structured answer. This is GPT's most distinctive structural tell. If the input came from GPT and contains 3+ such items, restructure as prose unless the content is genuinely list-shaped.

### Pattern 4: Promotional / advertisement-like language

GPT slips into marketing register more readily than other models, especially when discussing companies, products, places, or anything "cultural." Watch for: "stands as a testament to", "boasts", "vibrant", "rich heritage", "renowned", "world-class", "cutting-edge", "groundbreaking", "in the heart of".

### Pattern 19: Chatbot artifacts — GPT-specific openers

"Certainly!", "Of course!", "Absolutely!", "I'd be happy to help with that.", "Sure thing!" — these are GPT's signature openers. Claude prefers different openers; Gemini barely opens at all. If the input starts with one of these, GPT is highly likely.

### Pattern 35: Sign-off CTA — GPT variants

GPT's specific sign-offs: "I hope this helps!", "I hope this overview is useful.", "Let me know if you have any questions!", "Feel free to ask if you'd like me to elaborate on any of this."

---

## GPT-specific phrase fingerprints

Strip on sight:

- "delve into" / "delving into" (the meme tell)
- "embark on a journey" / "embark on this exploration"
- "navigate the complexities of"
- "in today's [adjective] landscape" / "in today's fast-paced world"
- "ever-evolving" / "rapidly evolving"
- "It's important to note that..."
- "It's worth highlighting that..."
- "Furthermore," / "Moreover," / "Additionally," / "In addition,"
- "Consequently," / "As a result," / "Therefore,"
- "tapestry" (always a tell, especially "rich tapestry")
- "in the realm of" / "in the sphere of"
- "play a pivotal role" / "play a crucial role"
- "underscore the importance of"
- "stands as a testament to"
- "shed light on" (figurative)
- "hone in on" (often misused for "home in on")

## GPT-specific structural fingerprints

- **Numbered list as default response shape.** Even a one-sentence answer gets converted into a 5-item enumerated list with bold lead-ins.
- **Five-point structure.** GPT particularly favors lists of five (sometimes seven). Three-item lists are more universal; five-item lists with subordinate explanations under each is GPT-shaped.
- **Em-dash appositive density.** Multiple "subject — clause — verb" constructions per paragraph.
- **Latinate hedging.** GPT hedges with longer Latin-derived constructions ("It could potentially be argued that..."). Claude hedges with shorter Anglo-Saxon constructions ("I'm not sure this holds..."). Both should be cut, but the formal-Latinate version is GPT-diagnostic.
- **Conclusion paragraph that includes the word "conclusion".** "In conclusion," / "To conclude," / "In summary," appearing as the literal first word of the final paragraph.

---

## Vocabulary skew

GPT over-indexes on:

- "delve" / "delving"
- "tapestry" / "rich tapestry"
- "landscape" (figurative — "the AI landscape", "the regulatory landscape")
- "realm" / "sphere"
- "foster" / "fostering"
- "garner" / "garnered"
- "underscore" / "underscored"
- "intricate" / "intricacies"
- "robust" (especially "robust framework", "robust solution")
- "multifaceted"
- "holistic" / "holistically"
- "comprehensive"
- "exemplify" / "exemplifies"
- "epitomize" / "epitomizes"
- "navigate" / "navigating" (figurative)
- "harness" / "harnessing"

Replace these with simple, specific words.

---

## Application

When GPT is identified as the source:

1. Run the universal pattern pass first
2. Then re-scan specifically for:
   - Any "delve" / "tapestry" / "landscape" / "realm" / "sphere" → strip
   - Any "Furthermore" / "Moreover" / "Additionally" / "Consequently" / "In conclusion" → delete
   - Any "Certainly!" / "Of course!" / "I'd be happy to" opener → strip
   - Any em-dash appositive structure → restructure the sentence rather than just swapping punctuation
   - Any 5-point bulleted list with bold lead-ins → consider whether it should be prose
3. Add +2 to detection risk score for any pattern from the elevated list that survives
