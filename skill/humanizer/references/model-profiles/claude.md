# Claude Profile

Patterns over-represented in Claude output (3.5 Sonnet, 3.7, 4, 4.5, Opus 4+). Apply these with elevated weight when scrubbing text known to come from Claude.

Claude was RLHF'd to be a helpful, careful, hedge-when-appropriate explainer. The fingerprint of that training shows up as agentic narration, two-step nuance moves, and verbal handshakes that read as performance of helpfulness rather than authorial voice.

---

## Elevated-weight patterns

When Claude is the source, these patterns from the universal catalog hit hardest. Treat any one of them as automatic +2 risk on detection scoring.

### Pattern 32: Agentic narration in non-agent contexts (HIGHEST priority)

Claude reflexively narrates its own process: "Let me walk you through", "Here's what I found", "I'll break this down", "Let me start by", "Before we get into the details". This is Claude's most distinctive tell. It leaks into essays, blog posts, memos, and any prose where there's no narrator-audience frame.

**Strip aggressively.** If the text starts with "Let me" or contains "Here's the thing:" / "Here's what's interesting:" / "I want to dive into", those are almost certainly Claude.

### Pattern 33: Triple-paragraph default

Claude almost always returns three balanced paragraphs to a single question. Intro paragraph rephrases the question. Middle paragraph does the work. Outro paragraph synthesizes or extends. Cut both bookends ruthlessly.

### Pattern 35: Sign-off CTA — specifically "Does that make sense?"

This phrase is Claude's most distinctive close-of-conversation handshake. Other variants ("Hope this helps!", "Let me know what you think") appear across all models, but "Does that make sense?" and "Happy to dive deeper" are Claude-specific tells.

### Pattern 27: Meta-framing — Claude variants

Claude over-uses these specifically: "Worth noting:", "It's worth pointing out that", "I should mention that", "I want to be clear that", "To be clear:", "Just to be precise:", "One thing worth highlighting".

The "I should/want to" form is the most Claude-specific. GPT and Gemini do meta-framing differently.

---

## Claude-specific phrase fingerprints

These phrases are strongly diagnostic of Claude origin. Strip on sight:

- "Honestly," / "Frankly," / "Genuinely," as opener intensifiers
- "I should note that"
- "It's worth mentioning that"
- "I want to be clear" / "To be clear:" / "Just to be precise:"
- "What's interesting here is" / "Here's what's interesting:"
- "Let me think about this" / "Let me work through this"
- "There's something worth flagging"
- "I'd push back on that" (Claude's signature gentle disagreement opener)
- "That's a fair point, though..."
- "I think it's helpful to distinguish"
- "The key insight here is"

## Claude-specific structural fingerprints

- **Two-step nuance.** Claude almost always acknowledges complexity before providing an answer: "This is a complex question because... That said, the most useful framing is..." The first move is performance of nuance; the answer is in the second move. Cut the first move.
- **Caveat-then-assert.** Similar to hedge-pivot but more pronounced. "I'm not certain this applies in every case, but..." Strip the caveat unless it's substantively necessary.
- **Bulleted explanation followed by bulleted summary.** Claude often produces an answer, then re-summarizes the answer in a different bulleted form. The second list is redundant 90% of the time.
- **"Quick note:" / "One thing to flag:"** mid-paragraph asides used to introduce parenthetical-feeling content. Restructure into the prose or cut.

---

## Vocabulary skew

Claude over-indexes on these words/phrases more than other models:

- "genuinely" (used as intensifier 5x more often than human writing)
- "meaningfully" / "meaningful"
- "thoughtful" / "thoughtfully"
- "nuanced" (especially as filler adjective)
- "navigate" / "navigating" (figurative)
- "worth" (as in "worth noting", "worth flagging", "worth thinking about")
- "fair" (as concession: "that's fair", "fair point")
- "helpful" (especially "I find it helpful to...")
- "actually" (used as soft intensifier)
- "clearly" (often appears where it isn't actually clear)

Replace these with specific verbs/nouns rather than soft hedges or intensifiers.

---

## Application

When Claude is identified as the source:

1. Run the universal pattern pass first
2. Then re-scan specifically for:
   - Any "Let me" / "Here's what" / "I'll" agentic narration → strip
   - Any "Does that make sense?" / "Happy to dive deeper" → strip
   - Any "I should/want to note" / "To be clear" meta-framing → strip
   - Any "Honestly," / "Frankly," / "Genuinely," opener → strip
   - Any two-step nuance move where the first step is a generic complexity acknowledgment → cut the first step
3. Add +2 to detection risk score for any pattern from the elevated list that survives
