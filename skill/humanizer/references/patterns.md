# AI Writing Patterns Reference

38 AI writing patterns with before/after examples. The pattern catalog was originally built on [blader/humanizer](https://github.com/blader/humanizer) and Wikipedia's "Signs of AI writing" guide (maintained by WikiProject AI Cleanup), then extended with patterns observed in 2025-era model outputs (patterns 25-28), 2026-era patterns from chat-tuned models like Claude 4+, GPT-5, and Gemini 2+ (patterns 29-36), and LinkedIn-genre AI tells (patterns 37-38).

---

## CONTENT PATTERNS

### 1. Undue Emphasis on Significance, Legacy, and Broader Trends

**Words to watch:** stands/serves as, is a testament/reminder, a vital/significant/crucial/pivotal/key role/moment, underscores/highlights its importance/significance, reflects broader, symbolizing its ongoing/enduring/lasting, contributing to the, setting the stage for, marking/shaping the, represents/marks a shift, key turning point, evolving landscape, focal point, indelible mark, deeply rooted

**Problem:** LLM writing puffs up importance by adding statements about how arbitrary aspects represent or contribute to a broader topic.

**Before:**
> The Statistical Institute of Catalonia was officially established in 1989, marking a pivotal moment in the evolution of regional statistics in Spain. This initiative was part of a broader movement across Spain to decentralize administrative functions and enhance regional governance.

**After:**
> The Statistical Institute of Catalonia was established in 1989 to collect and publish regional statistics independently from Spain's national statistics office.

---

### 2. Undue Emphasis on Notability and Media Coverage

**Words to watch:** independent coverage, local/regional/national media outlets, written by a leading expert, active social media presence

**Problem:** LLMs hit readers over the head with claims of notability, often listing sources without context.

**Before:**
> Her views have been cited in The New York Times, BBC, Financial Times, and The Hindu. She maintains an active social media presence with over 500,000 followers.

**After:**
> In a 2024 New York Times interview, she argued that AI regulation should focus on outcomes rather than methods.

---

### 3. Superficial Analyses with -ing Endings

**Words to watch:** highlighting/underscoring/emphasizing..., ensuring..., reflecting/symbolizing..., contributing to..., cultivating/fostering..., encompassing..., showcasing...

**Problem:** AI chatbots tack present participle ("-ing") phrases onto sentences to add fake depth.

**Before:**
> The temple's color palette of blue, green, and gold resonates with the region's natural beauty, symbolizing Texas bluebonnets, the Gulf of Mexico, and the diverse Texan landscapes, reflecting the community's deep connection to the land.

**After:**
> The temple uses blue, green, and gold colors. The architect said these were chosen to reference local bluebonnets and the Gulf coast.

---

### 4. Promotional and Advertisement-like Language

**Words to watch:** boasts a, vibrant, rich (figurative), profound, enhancing its, showcasing, exemplifies, commitment to, natural beauty, nestled, in the heart of, groundbreaking (figurative), renowned, breathtaking, must-visit, stunning

**Problem:** LLMs have serious problems keeping a neutral tone, especially for "cultural heritage" topics.

**Before:**
> Nestled within the breathtaking region of Gonder in Ethiopia, Alamata Raya Kobo stands as a vibrant town with a rich cultural heritage and stunning natural beauty.

**After:**
> Alamata Raya Kobo is a town in the Gonder region of Ethiopia, known for its weekly market and 18th-century church.

---

### 5. Vague Attributions and Weasel Words

**Words to watch:** Industry reports, Observers have cited, Experts argue, Some critics argue, several sources/publications (when few cited)

**Problem:** AI chatbots attribute opinions to vague authorities without specific sources.

**Before:**
> Due to its unique characteristics, the Haolai River is of interest to researchers and conservationists. Experts believe it plays a crucial role in the regional ecosystem.

**After:**
> The Haolai River supports several endemic fish species, according to a 2019 survey by the Chinese Academy of Sciences.

---

### 6. Outline-like "Challenges and Future Prospects" Sections

**Words to watch:** Despite its... faces several challenges..., Despite these challenges, Challenges and Legacy, Future Outlook

**Problem:** Many LLM-generated articles include formulaic "Challenges" sections.

**Before:**
> Despite its industrial prosperity, Korattur faces challenges typical of urban areas, including traffic congestion and water scarcity. Despite these challenges, with its strategic location and ongoing initiatives, Korattur continues to thrive as an integral part of Chennai's growth.

**After:**
> Traffic congestion increased after 2015 when three new IT parks opened. The municipal corporation began a stormwater drainage project in 2022 to address recurring floods.

---

## LANGUAGE AND GRAMMAR PATTERNS

### 7. Overused "AI Vocabulary" Words

**High-frequency AI words (classic set):** additionally, align with, crucial, delve, emphasizing, enduring, enhance, fostering, garner, highlight (verb), interplay, intricate/intricacies, key (adjective), landscape (abstract noun), pivotal, showcase, tapestry (abstract noun), testament, underscore (verb), valuable, vibrant

**New 2025-era additions (now heavily overused):** genuinely, meaningfully, seamlessly, robust, holistic, nuanced (as filler), under the hood, at scale, end-to-end, best-in-class, mission-critical, leverage (verb), deep dive, unpack, double-click (as verb), bottom line, worth noting, that said, fundamentally, ultimately (as filler opener)

**Problem:** These words appear far more frequently in post-2023 text. They often co-occur in clusters.

**Before:**
> Additionally, a distinctive feature of Somali cuisine is the incorporation of camel meat. An enduring testament to Italian colonial influence is the widespread adoption of pasta in the local culinary landscape, showcasing how these dishes have integrated into the traditional diet.

**After:**
> Somali cuisine also includes camel meat, which is considered a delicacy. Pasta dishes, introduced during Italian colonization, remain common, especially in the south.

---

### 8. Avoidance of "is"/"are" (Copula Avoidance)

**Words to watch:** serves as/stands as/marks/represents [a], boasts/features/offers [a]

**Problem:** LLMs substitute elaborate constructions for simple copulas.

**Before:**
> Gallery 825 serves as LAAA's exhibition space for contemporary art. The gallery features four separate spaces and boasts over 3,000 square feet.

**After:**
> Gallery 825 is LAAA's exhibition space for contemporary art. The gallery has four rooms totaling 3,000 square feet.

---

### 9. Negative Parallelisms (HARDENED in v2.8.1)

**Problem:** Constructions like "Not only X, but Y", "It's not just X, it's Y", "X isn't Y, it's Z", "She didn't X, she did Y" are overused. They are the single most distinctive AI rhetorical move in modern model output, and they leak into rewrites even when the universal pattern catalog is applied. **Default: zero instances per piece.**

**Density rule (v2.8.1):** rewrites must contain ZERO "X. Y." negative-parallelism constructions by default. Maximum ONE is allowed only when the contrast is the literal thesis of the piece, and the antithesis cannot be re-expressed as a single non-parallel sentence without losing the argument. If you find yourself preserving more than one "It wasn't X, it was Y" or "She didn't X, she did Y" construction, you are not enforcing this rule. Restructure all but the single most argumentatively essential one.

**How to restructure** (in order of preference):

1. State Y directly. Drop X entirely. ("Her pitch wasn't HR transformation. It was a P&L number." → "She framed it as a P&L number.")
2. Subordinate X into a single sentence as a relative clause or prepositional phrase. ("She didn't X, she Y'd." → "She Y'd, rather than the X most people in her seat would have done.")
3. Move X earlier in the piece as standalone context, then assert Y later without referring back. The antithesis dissolves into normal exposition.

**Self-check:** after rewriting, scan the output for the literal patterns "didn't ... [verb]ed", "wasn't ... was", "isn't ... it's", "not just ... but", "more than just ...", "it's not X, it's Y". Count occurrences. If the count is greater than 1, return to step 1.

**Before:**
> It's not just about the beat riding under the vocals; it's part of the aggression and atmosphere. It's not merely a song, it's a statement.

**After:**
> The heavy beat adds to the aggressive tone.

**Before (modern variant):**
> Her budget asks weren't for more headcount or new systems. They were for the AI team. Her pitch wasn't HR transformation. It was a P&L number.

**After:**
> She used her HR budget to fund AI hires. She framed the work as a P&L number.

---

### 10. Rule of Three Overuse

**Problem:** LLMs force ideas into groups of three to appear comprehensive.

**Before:**
> The event features keynote sessions, panel discussions, and networking opportunities. Attendees can expect innovation, inspiration, and industry insights.

**After:**
> The event includes talks and panels. There's also time for informal networking between sessions.

---

### 11. Elegant Variation (Synonym Cycling)

**Problem:** AI has repetition-penalty code causing excessive synonym substitution.

**Before:**
> The protagonist faces many challenges. The main character must overcome obstacles. The central figure eventually triumphs. The hero returns home.

**After:**
> The protagonist faces many challenges but eventually triumphs and returns home.

---

### 12. False Ranges

**Problem:** LLMs use "from X to Y" constructions where X and Y aren't on a meaningful scale.

**Before:**
> Our journey through the universe has taken us from the singularity of the Big Bang to the grand cosmic web, from the birth and death of stars to the enigmatic dance of dark matter.

**After:**
> The book covers the Big Bang, star formation, and current theories about dark matter.

---

## STYLE PATTERNS

### 13. Em Dash Overuse

**Problem:** LLMs use em dashes (—) more than humans, mimicking "punchy" sales writing.

**Before:**
> The term is primarily promoted by Dutch institutions—not by the people themselves. You don't say "Netherlands, Europe" as an address—yet this mislabeling continues—even in official documents.

**After:**
> The term is primarily promoted by Dutch institutions, not by the people themselves. You don't say "Netherlands, Europe" as an address, yet this mislabeling continues in official documents.

---

### 14. Overuse of Boldface

**Problem:** AI chatbots emphasize phrases in boldface mechanically.

**Before:**
> It blends **OKRs (Objectives and Key Results)**, **KPIs (Key Performance Indicators)**, and visual strategy tools such as the **Business Model Canvas (BMC)** and **Balanced Scorecard (BSC)**.

**After:**
> It blends OKRs, KPIs, and visual strategy tools like the Business Model Canvas and Balanced Scorecard.

---

### 15. Inline-Header Vertical Lists

**Problem:** AI outputs lists where items start with bolded headers followed by colons.

**Before:**
> - **User Experience:** The user experience has been significantly improved with a new interface.
> - **Performance:** Performance has been enhanced through optimized algorithms.
> - **Security:** Security has been strengthened with end-to-end encryption.

**After:**
> The update improves the interface, speeds up load times through optimized algorithms, and adds end-to-end encryption.

---

### 16. Title Case in Headings

**Problem:** AI chatbots capitalize all main words in headings.

**Before:**
> ## Strategic Negotiations And Global Partnerships

**After:**
> ## Strategic negotiations and global partnerships

---

### 17. Emojis

**Problem:** AI chatbots often decorate headings or bullet points with emojis.

**Before:**
> LAUNCH **Launch Phase:** The product launches in Q3
> IDEA **Key Insight:** Users prefer simplicity
> CHECK **Next Steps:** Schedule follow-up meeting

**After:**
> The product launches in Q3. User research showed a preference for simplicity. Next step: schedule a follow-up meeting.

---

### 18. Curly Quotation Marks and Curly Apostrophes

**Problem:** ChatGPT and Claude both default to curly quotes ("..." and '...') and curly apostrophes (') instead of straight versions ("...", "'"). Curly marks are the default in typeset publications but rare in everyday typed text. Their presence in informal content (emails, Slack, social posts) is a strong AI tell.

**Exception:** When a curly quote is wrapping a genuine quotation — attributed dialogue, a cited passage, a verbatim excerpt from a book, speech, or article — leave the original typography alone. The AI tell is curly punctuation scattered through the writer's own prose (around emphasized words, contractions, buzzwords). Curly marks that wrap real quoted material are fine and often typographically correct. If you're unsure, keep curly marks when they wrap a full attributed quote and convert them when they're decorating a single word or short phrase.

**Before:**
> He said "the project is on track" but others disagreed. It's Tim's turn.

**After:**
> He said "the project is on track" but others disagreed. It's Tim's turn.

**Keep (genuine quotation, curly is fine):**
> As Feynman put it: "The first principle is that you must not fool yourself, and you are the easiest person to fool."

---

## COMMUNICATION PATTERNS

### 19. Collaborative Communication Artifacts

**Words to watch:** I hope this helps, Of course!, Certainly!, You're absolutely right!, Would you like..., let me know, here is a...

**Problem:** Text meant as chatbot correspondence gets pasted as content.

**Before:**
> Here is an overview of the French Revolution. I hope this helps! Let me know if you'd like me to expand on any section.

**After:**
> The French Revolution began in 1789 when financial crisis and food shortages led to widespread unrest.

---

### 20. Knowledge-Cutoff Disclaimers

**Words to watch:** as of [date], Up to my last training update, While specific details are limited/scarce..., based on available information...

**Problem:** AI disclaimers about incomplete information get left in text.

**Before:**
> While specific details about the company's founding are not extensively documented in readily available sources, it appears to have been established sometime in the 1990s.

**After:**
> The company was founded in 1994, according to its registration documents.

---

### 21. Sycophantic/Servile Tone

**Problem:** Overly positive, people-pleasing language.

**Before:**
> Great question! You're absolutely right that this is a complex topic. That's an excellent point about the economic factors.

**After:**
> The economic factors you mentioned are relevant here.

---

## FILLER AND HEDGING

### 22. Filler Phrases

Replace these immediately:

| Before | After |
|--------|-------|
| "In order to achieve this goal" | "To achieve this" |
| "Due to the fact that it was raining" | "Because it was raining" |
| "At this point in time" | "Now" |
| "In the event that you need help" | "If you need help" |
| "The system has the ability to process" | "The system can process" |
| "It is important to note that the data shows" | "The data shows" |

---

### 23. Excessive Hedging

**Problem:** Over-qualifying statements.

**Before:**
> It could potentially possibly be argued that the policy might have some effect on outcomes.

**After:**
> The policy may affect outcomes.

---

### 24. Generic Positive Conclusions

**Problem:** Vague upbeat endings.

**Before:**
> The future looks bright for the company. Exciting times lie ahead as they continue their journey toward excellence. This represents a major step in the right direction.

**After:**
> The company plans to open two more locations next year.

---

## EMERGING PATTERNS (2025 model generation)

These patterns became prominent in GPT-4-turbo, Claude 3.5+, Gemini 1.5+, and later models. They were less common in earlier AI output and are now dominant tells.

### 25. Section Symbols and Decorative Unicode

**Characters to watch:** `§`, `¶`, `†`, `‡`, `→`, `⇒`, `↦`, `▸`, `►`, `×` (as multiplication), `…` (single-character ellipsis), `"`, `"`, `'`, `'` (curly quotes), `•` (mid-prose bullet character)

**Problem:** Recent models have started inserting `§` into prose as an emphasis marker, pseudo-header, or decorative glyph. This is almost never something a human types. `→` also appears in natural-language sentences ("input → output") where a human would write "then" or use a dash. The pilcrow `¶`, daggers `†‡`, and curly quotes/apostrophes are also disproportionately present in AI output compared to human-typed text.

The model doesn't use `§` because it means "section." It uses it because these characters were tokenized in training as visual structure markers, and the model reaches for them to add perceived formality or hierarchy.

**Before:**
> § The three tradeoffs § are cost, latency, and accuracy. Each affects the others → you can't optimize all three. Data ingest → model → downstream services.

**After:**
> The three tradeoffs are cost, latency, and accuracy. Each one affects the others, so you can't optimize all three. Data is ingested, fed to the model, then sent downstream.

**Exception:** If the text is a legal document and `§` legitimately refers to a statute section (e.g., "17 U.S.C. § 107"), keep it. Everywhere else, delete.

---

### 26. Folksy Overcorrection / Performative Casualness

**Phrases to watch:** "you've got to have", "you gotta", "let's be real", "let's be honest", "look,", "here's the thing:", "trust me,", "no joke", "not gonna lie", "NGL", "lowkey", "highkey", "straight up", "kinda", "sorta", "y'know", "actually really", "genuinely just", "bottom line:", "at the end of the day", stray "Right?" tacked onto sentences

**Problem:** This is the flip-side failure mode of the sterile AI voice. When writers (or models told to "humanize") try to inject personality, they often overshoot into hype-bro/your-buddy-at-the-bar register. The idioms feel like voice but they're just a different kind of template. A thoughtful piece with one "Look, at the end of the day..." tacked in reads as performance, not person.

Folksy phrases also cluster. Once one appears, more tend to follow, and the piece drifts from its native register.

**Before:**
> Look, if you want your AI rollout to actually work, you've gotta have visibility into what's happening. Let's be real: teams without dashboards are flying blind. Bottom line, at the end of the day you need metrics.

**After:**
> AI rollouts fail quietly when no one is watching the metrics. Teams without dashboards discover problems three months in, after the budget is already spent. You need visibility before you scale, not after.

**Rule of thumb:** When in doubt, prefer one specific detail over one casual idiom. Specificity reads as authentic. Idioms read as performance.

**Note:** If the author's native voice actually uses these phrases (e.g., a personal blog with an established chatty register), leave them. The test is whether they are *consistent* with the rest of the piece or *inserted to perform voice*.

---

### 27. Meta-Framing and Signposting Phrases

**Phrases to watch:** "That said,", "Worth noting:", "It's worth noting that", "It's important to note", "Quick note:", "Quick aside:", "One thing worth highlighting", "Just to be clear:", "It's worth pointing out", "The honest answer is", "The reality is", "The truth is", "Here's what's interesting:", "The key insight:", "What's happening here is", "Let me explain:", "To put it simply:", "In other words,", "Put another way,"

**Problem:** Models love meta-commentary that tells you what's about to be said rather than just saying it. This is a 2025-era evolution of the older "Additionally/Furthermore" transition overuse. It sounds more natural but does the same job: padding structure where structure isn't needed.

A human writing about a real observation usually just states it. Signposting every pivot ("That said...", "Worth noting...", "The reality is...") is a sign the text was generated sentence-by-sentence without a concrete point in mind.

**Before:**
> The pricing model seems strong. That said, it's worth noting that customer acquisition costs have risen. The reality is, what's happening here is a squeeze on margins. Put another way, the unit economics are under pressure.

**After:**
> The pricing model looks strong, but customer acquisition costs have risen and margins are under pressure.

---

### 28. Colon-Setup Emphasis and Staccato Fragments

**Patterns to watch:**
- Setup lines ending in a colon followed by a short punchy fragment: "The answer: simple." / "The problem: nobody knew." / "The result: chaos."
- Repeated one-word or two-word "impact" sentences in sequence: "Fast. Reliable. Cheap." / "It works. It scales. It's clean."
- Sentence-initial "And." / "But." / "Because." used as rhetorical fragments stacked three or more deep

**Problem:** This mimics the cadence of punchy marketing copy (David Ogilvy, tech-VC Twitter), but models apply it reflexively to any prose. One punchy fragment is fine. Three in a row is a tell. A whole paragraph of "The key: X. The win: Y. The risk: Z." is almost always AI.

The cadence is seductive because it *feels* confident, but humans writing at length don't naturally maintain staccato rhythm. They vary.

**Before:**
> The pitch is simple. The product: AI observability. The customer: engineering leaders. The moat: data. Fast. Defensible. Ready to scale.

**After:**
> The product is an AI observability platform for engineering leaders, and the moat is the proprietary data we accumulate as customers run it. It's defensible and ready to scale.

**When the pattern is OK:** genuine copywriting (ad headlines, slide taglines, one-liners designed to punch). When it's a tell: paragraphs of prose trying to sound decisive by chaining fragments.

---

## EMERGING PATTERNS (2026 model generation)

These patterns became dominant in chat-tuned 2026 models (Claude 4+, GPT-5, Gemini 2+). Many overlap with earlier patterns but the modern variants are distinct enough to warrant their own catalog entries with current examples.

### 29. Aspirational Antithesis ("Not Just X, But Y" / "More Than X") (HARDENED in v2.8.1)

**Patterns to watch:** "It's not just X, it's Y", "More than just a [noun], it's a [bigger noun]", "This isn't a [thing], it's a [movement/revolution/transformation]", "Not just faster, smarter", "Beyond X lies Y", "X is just the beginning", "X is more than Y. It is Z."

**Problem:** This is the dominant 2026 rhetorical construction across Claude, GPT-5, and Gemini output. It's an extension of the older negative parallelism (pattern 9), but the modern aspirational form is so pervasive it deserves its own pattern. The model takes a normal description and bolts an inflationary "but really it's bigger" clause onto it. The result reads as marketing copy.

A human writer asserts the bigger thing or the smaller thing. They don't pair them.

**Density rule (v2.8.1):** ZERO instances by default. Maximum ONE per piece, only when the antithesis IS the thesis and cannot be expressed as a single assertion. The rule applies to any construction matching the shape "X [negation marker] Y. [Positive assertion of Z]" — including the modern variants where the negation is implicit ("She used her budget for AI, not for headcount" still counts; consider whether even the implicit "not" is necessary).

**How to restructure:** see pattern 9. Same techniques apply.

**Before:**
> Our platform isn't just a productivity tool, it's a force multiplier for engineering teams. It's more than just code review. It's a new way of working.

**After:**
> Our platform changes how engineering teams ship code. Reviewers catch issues earlier and the feedback loop is shorter than it used to be.

**Before (the LinkedIn-essay variant):**
> She didn't ask for a bigger budget. She asked for the AI team. She didn't pitch HR transformation. She pitched a P&L number.

**After:**
> She used her HR budget to fund AI hires. She framed the work to her CEO in P&L terms.

**When the pattern is OK:** never by default. ONE instance is permissible if and only if (a) the contrast is the literal thesis, (b) restructuring loses the argument, and (c) it's the only such construction in the entire piece. If two appear in a 500-word piece, the second one must be cut regardless of how good it sounds.

---

### 30. Tricolon Density / Rule-of-Three Saturation

**Patterns to watch:** "Clear, concise, and compelling," "Faster, smarter, cheaper," "Build, measure, learn," "X, Y, and Z" lists used as decoration rather than enumeration. Extends pattern 10 with an explicit density rule.

**Problem:** One tricolon per 300-500 words is fine and often elegant. Three or more in a single piece is a tell. Models reach for tricolons reflexively because they sound rhythmic and complete, but humans writing at length naturally vary list length: pairs, singles, fours, abandoned lists. A piece where every list resolves to exactly three items was generated.

**Before:**
> The strategy is clear, focused, and ambitious. We need to ship faster, learn quicker, and iterate harder. Our customers want products that are reliable, intuitive, and powerful.

**After:**
> The strategy is focused: ship the smallest version that customers can actually use, then iterate on what they tell us. Customers want it to work and not surprise them.

**Density rule:** if a piece has three or more tricolons within 500 words, cut at least half. Replace with pairs, singles, or specific examples. Vary list length deliberately.

---

### 31. Hedge-Pivot Construction ("While X, Y")

**Patterns to watch:** "While X is generally true, in this case Y", "Although X, Y", "Despite X, Y", "Even though X, the reality is Y", "Sure, X. However, Y", "X. But Y." (when X exists only to set up Y)

**Problem:** Models do this constantly: set up a hedge or concession, then pivot to the "real" answer. It sounds nuanced without committing to a position, and it's now so common it reads as algorithmic. Humans usually just assert Y and skip the X-then-pivot dance, or assert X and take the consequences.

The hedge-pivot is also structurally suspicious because the X clause often adds nothing. The model didn't believe X; it manufactured X to make the pivot to Y feel earned.

**Before:**
> While AI coding assistants are often described as productivity tools, the reality is they function more as judgment amplifiers. Although early adopters worried about quality, in practice the bigger risk is overconfidence. Despite concerns about job displacement, the pattern we're seeing is closer to role evolution.

**After:**
> AI coding assistants amplify judgment more than they boost productivity. The real risk isn't quality, it's overconfidence in engineers who stop checking the output. The job-displacement frame keeps missing what's actually happening, which is that the role is changing.

**Rule of thumb:** if you can delete the "While X" clause and the sentence is still true and clearer, delete it.

---

### 32. Agentic Narration in Non-Agent Contexts

**Phrases to watch:** "Let me walk you through", "Here's what I found:", "I'll break this down", "Let me explain:", "Allow me to clarify", "Let me start by", "I want to dive into", "Here's the thing:", "Let's unpack this", "I'll begin with", "Before we get into the details", "Let's take a step back"

**Problem:** Modern chat-tuned models narrate their own process even in contexts where there's no user-agent relationship. A blog post, an essay, a memo: none of these need a narrator announcing what it's about to do. This pattern is especially common in Claude output, which was RLHF'd to be a helpful explainer.

When this narration leaks into prose meant to stand on its own (a published essay, a doc, ad copy), it's a strong tell. The author of an essay doesn't need to introduce themselves and announce their plan.

**Before:**
> Let me walk you through what we learned from the last quarter. I'll start with the high-level numbers, then break down what's driving them. Let me first explain why this matters.
>
> Here's what I found: revenue grew 18%. Now let me unpack the components.

**After:**
> Revenue grew 18% last quarter, driven mostly by expansion within existing accounts rather than new logos. The expansion was concentrated in the largest customers. The bottom half of the book was flat.

**When the pattern is OK:** explicit how-to content, walkthroughs, training material where the narrator-audience frame is intentional. When it's a tell: published prose, essays, memos, marketing copy, anywhere the author is not literally guiding someone through a sequence.

---

### 33. Triple-Paragraph Default / Structural Over-Elaboration

**Pattern to watch:** Every answer gets exactly three paragraphs. A short, punchy intro paragraph. A meaty middle paragraph that does the work. A wrap-up paragraph that synthesizes or extends the thought. This shape is so consistent across modern model output that it's become a structural fingerprint.

**Problem:** A real human responding to a real question varies enormously in answer length. Some answers are one sentence. Some are five paragraphs. Some are a list. Models, especially when prompted conversationally, almost always produce three balanced paragraphs regardless of whether the content needs them.

The intro and outro paragraphs are usually the giveaways. The intro repeats the question in different words; the outro restates the conclusion. The middle paragraph is often the only one with real content.

**Before (three-paragraph default):**
> The question of whether AI coding tools improve productivity is more complex than it appears. There are real benefits, but also real costs, and the balance depends heavily on context.
>
> In practice, the productivity gains tend to concentrate in repetitive, low-judgment work. Boilerplate, test scaffolding, refactors with clear targets are where the speedups are real. Higher-judgment work like architecture and debugging novel issues gets less help and sometimes gets actively misled by suggestions that look right.
>
> Ultimately, the answer depends on what work the team is doing. For some teams, the productivity boost is substantial. For others, the cost of reviewing wrong-looking code outweighs the savings.

**After (one paragraph, no preamble or wrap-up):**
> AI coding tools speed up repetitive work like boilerplate, test scaffolding, and mechanical refactors, and they slow down or actively mislead higher-judgment work like architecture and novel debugging. Whether they're net-positive depends almost entirely on what your team spends most of its time doing.

**Rule of thumb:** if the first paragraph rephrases the question and the last paragraph restates the conclusion, the answer is one paragraph wearing a costume. Cut both bookends.

---

### 34. Inappropriate Markdown Headers in Conversational Prose

**Pattern to watch:** `## Headers`, `### Subheaders`, and bold lead-ins (`**The Approach:**`) used in conversational writing, short answers, emails, Slack messages, blog posts under 800 words, or any prose where headers serve no navigational purpose.

**Problem:** Models trained for documentation reflexively impose document structure on prose that doesn't need it. A two-paragraph answer with a `## Overview` header at the top and a `## Conclusion` header at the bottom is almost always AI. Real writing reserves headers for documents long enough that a reader actually needs to navigate them.

The bold lead-in variant (`**The Approach:**`) is even more telling because it does the same job as a header but pretends to be inline emphasis.

**Before:**
> ## Overview
>
> The product launched on Tuesday with strong early signal.
>
> ## Key Numbers
>
> 1,200 signups in the first 24 hours. **Conversion:** 4.1%, slightly above target. **Churn:** still too early to measure meaningfully.
>
> ## Takeaway
>
> Early indicators are positive. We'll have a clearer picture by end of week.

**After:**
> The product launched Tuesday and pulled 1,200 signups in the first 24 hours. Conversion sat at 4.1%, a hair above target. Churn is too early to measure meaningfully. Early read is positive but we'll have a real picture by Friday.

**When headers are appropriate:** technical documentation, long-form articles (1,500+ words), reference material, anything a reader will scan rather than read linearly. When they're a tell: short answers, emails, Slack, conversational replies, blog posts that flow as a single argument.

---

### 35. Closing Verbal Handshake / Sign-Off CTA

**Phrases to watch:** "Hope this helps!", "Hope that's useful!", "Let me know if you have any questions", "Does that make sense?", "Happy to dive deeper", "Feel free to ask follow-ups", "Let me know what you think", "Thanks for reading!", "I'd love your thoughts", "Curious what you think"

**Problem:** This is the close-of-conversation analog to the chatbot artifact (pattern 19). It's specifically about the *trailing* handshake. The model wraps up by inviting more conversation. Even when the rest of the text reads natural, a sign-off CTA at the bottom of an essay, blog post, memo, or document is a dead giveaway. Authors of standalone content don't usually invite the reader to ping them at the end.

The "Does that make sense?" variant is especially common in Claude output and reads as performance of helpfulness rather than actual writing.

**Before:**
> The pricing page should lead with the outcome, not the price points. The current version buries the value proposition behind a feature comparison table.
>
> Hope that's useful! Happy to dive deeper into any of this. Let me know what you think.

**After:**
> The pricing page should lead with the outcome, not the price points. The current version buries the value proposition behind a feature comparison table.

**When the pattern is OK:** actual emails or messages where a sign-off is conversationally appropriate. When it's a tell: any standalone content (essay, doc, memo, article, blog post) where the closing handshake is appended out of habit.

---

### 36. Stacked Parenthetical Clarifications

**Pattern to watch:** Three or more parenthetical asides clustered within a paragraph or short section. "(which is important here)", "(as discussed above)", "(more on this below)", "(see footnote)", "(for our purposes)", "(in this context)", "(somewhat surprisingly)"

**Problem:** A single parenthetical is a useful aside. Three in a paragraph means the model is hedging, qualifying, and over-clarifying because it doesn't trust the reader to follow without scaffolding. Humans use parentheticals more selectively, usually for genuine asides or specific examples, rarely for self-clarifications.

The stacked-parenthetical pattern is also a structural relative of excessive hedging (pattern 23): both come from the model's reluctance to make a clean assertion.

**Before:**
> The new pricing model (which we rolled out last quarter) increased ARPU by 22% (slightly above forecast). The biggest driver (somewhat surprisingly) was expansion within existing accounts (rather than new acquisitions, which we'd expected to lead).

**After:**
> The new pricing model rolled out last quarter and lifted ARPU by 22%, slightly above forecast. The biggest driver was expansion within existing accounts. We'd expected new acquisitions to lead, but they didn't.

**Rule of thumb:** if a paragraph has more than one parenthetical aside, at least one is removable. If it has three or more, restructure the whole paragraph.

---

## LINKEDIN-GENRE PATTERNS

LinkedIn culture has produced a distinctive "thought leader" prose genre. Models trained heavily on LinkedIn corpora (and humans imitating that genre) reproduce the same recognizable shapes: formulaic openers, dichotomous framings, hot-take headers, vertical formatting, engagement-bait closers. These tells leak into other contexts (essays, blog posts, memos) where the LinkedIn cadence has no business.

### 37. LinkedIn-Style Post Patterns

**Formulaic openers:**
- "I just learned something..."
- "After [N] years of [X], here's what I know:"
- "Last week, [event happened]. Here's what I learned:"
- "I never thought I'd say this, but..."
- "Yesterday I had a conversation that changed how I think about [X]."
- "I used to think [X]. Then [Y] happened."

**Dichotomous framings (HARDENED in v2.8.1 — default ZERO):**
- "You don't need [X]. You need [Y]."
- "Most people think [X]. The truth is [Y]."
- "Most founders/operators/leaders do [X]. The best ones do [Y]."
- "Average teams [X]. Great teams [Y]."
- "The ones who [X] are getting [Y]. The ones who [A] are getting [B]."
- "Some companies [X]. Others [Y]."
- "[Person] didn't [X]. [Person] [Y'd]." (the third-person biographical variant — extremely common in LinkedIn case-study posts about CEOs, founders, athletes, etc.)

**Density rule (v2.8.1):** ZERO dichotomous framings by default. MAXIMUM one per piece, only when the contrast is the central argument and cannot be expressed as a single non-parallel sentence. Do not stack two or more of these in the same piece even when each one feels argumentatively essential — pick one, restructure the rest.

**How to restructure dichotomous framings:**

1. Subordinate the contrast into one sentence using a relative clause or "rather than": "Most CHROs defend the function. Gherson rebuilt the company." → "Gherson spent her capital rebuilding the company, which made her unusual in a role most CHROs use to defend the function's existence."
2. Drop the comparison entirely and just describe one side: "The ones running AI are getting board seats. The ones who aren't are getting replaced." → "CHROs who haven't moved on AI are running out of runway."
3. Move one side of the contrast to a different paragraph as standalone context, so the parallelism never literally appears.

**Hot-take prefaces:**
- "Hot take:"
- "Unpopular opinion:"
- "This might trigger some people, but..."
- "Controversial: [statement]"

**Stand-alone "wisdom" closers (one short line, often on its own line):**
- "Read that again."
- "Let that sink in."
- "Trust me on this one."
- "Mark my words."
- **Time-stamped wisdom drops (HARDENED in v2.8.1)**: "Gherson saw it 12 years ago." / "She figured this out in 2013." / "Bezos was writing this memo in 1997." / "The signal was there a decade ago." — single-sentence factual statements deployed as mic-drop closers, anchoring the implicit argument "they were ahead" without making it explicit. Default: ZERO. The fact can stay; what gets cut is the standalone-sentence delivery. Embed the time anchor inside a substantive sentence in the body of the piece, not as a closer.

**Warning-with-deadline closers (HARDENED in v2.8.1 — default ZERO):**
- "If you're a [role] in [year] and you can't [X], you have a [Y] problem."
- "If you don't [X] now, you'll be [Y] in [time period]."
- "By [year], the [people who haven't done X] will be [bad outcome]."
- "The window on [X] is closing."
- "[Time period] from now, you'll wish you had [done X]."

These are LinkedIn's signature urgency-and-warning move: a conditional addressed to the reader, naming their role, predicting their failure on a deadline. The formula is so consistent that any sentence matching the pattern "If you're [role] and [condition], [warning]" is almost certainly AI-generated or AI-imitative. Cut entirely. If the piece needs forward-looking material, replace with a specific observation about the current state of the field rather than a personalized warning to the reader.

**Engagement-bait closers:**
- "What's your take?"
- "What would you add?"
- "Curious what others think."
- "Drop a 💯 if you agree."
- "Comment 'YES' if this resonates."
- Hard CTA: "DM me 'GROWTH' for the framework." / "Save this post for later."

**Numerical claims without specificity:**
- "I read 50 books last year. Here's what stuck."
- "After 10,000 cold emails, here are the 3 things that worked."
- "I've talked to 200+ founders this year. They all say the same thing."

**Buzzword cluster:**
- "compound effect", "10x", "second-order thinking", "growth mindset", "systems over goals", "first principles", "high-leverage", "asymmetric upside", "playing the long game", "the game changes", "moving the needle"

**Vertical formatting tell:**
- Every sentence on its own line, padded with line breaks, even when the content would read fine as a paragraph. The visual whitespace is signature LinkedIn.

**Problem:** LinkedIn's algorithm rewards engagement, and the format that maximizes engagement is a story → lesson → CTA template with hot-take headers and one-thought-per-line whitespace. Models trained on this corpus reproduce the genre wholesale, including when the content is genuinely good. The *shape* itself becomes the tell.

A piece that follows the LinkedIn formula precisely (formulaic opener, dichotomous frames, "Read that again," engagement-bait closer) is recognized within seconds by anyone who scrolls LinkedIn regularly. The cadence is also platform-specific: when LinkedIn cadences appear in essays, memos, blog posts, or articles, the mismatch between content and form is itself the AI tell.

**Before:**
> After 10 years building startups, here's what I've learned:
>
> You don't need more ideas.
> You need more execution.
>
> Most founders chase the next shiny thing.
> The best founders just ship.
>
> Read that again.
>
> I used to think strategy was the hard part.
> Then I realized:
>
> Strategy without execution is fantasy.
> Execution without strategy is chaos.
>
> The best operators do both.
>
> What's your take?

**After:**
> The hardest thing about building startups is that strategy and execution constantly trade off against each other. I spent years optimizing one, then the other, before figuring out they're really the same problem at different timescales. The teams that ship best pick a direction confidently enough to commit, but loosely enough to adjust when the data comes back ugly.

**When LinkedIn formatting is OK:** the user is actually writing a LinkedIn post and wants the platform-native style. In that case, the AI tells specifically to strip are:

- Formulaic openers (replace with a specific concrete observation from the author's actual experience)
- Buzzword cluster (replace with specific names, numbers, examples)
- Stand-alone "Read that again" closers (delete)
- Engagement-bait questions (delete unless the author genuinely wants comment input)
- Hot-take prefaces (delete and just make the claim)
- Dichotomous framings stacked 3+ deep (vary or cut)

You can keep vertical formatting and short paragraphs (those are platform conventions, not AI tells per se). What you're stripping is the specific cadences models reach for when they're imitating thought-leader voice.

**When it's a tell:** any LinkedIn cadence appearing in essays, blog posts, memos, emails, articles, or any context where the platform isn't LinkedIn.

---

### 38. LinkedIn-Style Comment Patterns

**Generic-agreement openers:**
- "Great post, [Name]!"
- "This resonates so much."
- "Couldn't agree more."
- "100%" / "1000%"
- "Spot on."
- "Such a good reminder."
- "Love this!" / "Love this take."
- "This is gold." / "This is fire."
- "So much truth here."
- "Nailed it."

**Post-echoing patterns:**
- The comment restates the post's main point in slightly different words and adds nothing.
- Quoting one line from the post and just affirming it.
- "Have you also found that...?" (a question that echoes the post)
- "In my experience, this is so true." (no specific experience cited)

**Closers:**
- "Thanks for sharing!"
- "Keep it up!"
- "Looking forward to more."
- Triple-punctuation enthusiasm: "So good!!!"

**Self-promotional plugs:**
- "I wrote about this here: [link]"
- "This pairs well with my recent post on [topic]: [link]"
- "Building [X] in this space — happy to chat."

**Tag spam:**
- "@SoAndSo this is for you"
- "Thinking of you, @AnotherPerson"
- Tagging 3+ unrelated connections to drive notifications.

**Numbered lists in short comments:**
- A 50-word comment formatted as a numbered list with bold lead-ins. Real comments don't need bullet structure; the formatting itself is the tell.

**Problem:** AI-generated LinkedIn comments hit a small set of formulaic shapes: short generic agreement, echoing the post's main point, one-liner praise, or self-promotional plug. They lack actual engagement with the specific content of the post they're replying to.

A genuine human comment usually does at least one of:

1. Cite something specific from the post (a phrase, a number, a claim)
2. Add a fact, counterexample, or related anecdote with concrete detail
3. Push back, qualify, or extend
4. Ask a real question that doesn't already have an obvious answer
5. Share a concrete experience that isn't just "yes, agreed"

If a comment could be left under any post in the feed without modification, it's AI.

**Before:**
> Great post, [Name]! This resonates so much. I love how you broke down the difference between strategy and execution. Couldn't agree more — most founders miss this. Such a good reminder for those of us in the trenches. Thanks for sharing!

**After:**
> The strategy/execution split tracks for me, but I'd push on the "operators do both" framing. In practice, most teams I've seen are good at one and bad at the other, and the rare teams that actually do both don't get there by trying. They get there by hiring or merging. Curious if you've seen integrated operators show up organically or whether they're always assembled.

(Specific reference, mild pushback, real question, concrete observation.)

**When the pattern is OK:** very short genuine reactions to a friend's personal news where you don't have substantive engagement to add. "Congrats!" on a job announcement. "Sorry to hear that" on a layoff post. Brief, sincere, contextual. The AI tell is when this generic-reaction register shows up under a substantive analytical post that invites real engagement.

**Rule of thumb for comments:** strip openers like "Great post!" / "Spot on" / "Couldn't agree more" entirely. If the comment after stripping has nothing left, the comment shouldn't be posted in the first place.

---

## Full Example (Reference)

**Before (AI-sounding):**

> Great question! Here is an essay on this topic. I hope this helps!
>
> AI-assisted coding serves as an enduring testament to the transformative potential of large language models, marking a pivotal moment in the evolution of software development. In today's rapidly evolving technological landscape, these groundbreaking tools—nestled at the intersection of research and practice—are reshaping how engineers ideate, iterate, and deliver, underscoring their vital role in modern workflows.
>
> § At its core, the value proposition is clear: streamlining processes, enhancing collaboration, and fostering alignment. It's not just about autocomplete; it's about unlocking creativity at scale, ensuring that organizations can remain agile while delivering seamless, intuitive, and powerful experiences to users. The tool serves as a catalyst. The assistant functions as a partner. The system stands as a foundation for innovation.
>
> Industry observers have noted that adoption has accelerated from hobbyist experiments to enterprise-wide rollouts, from solo developers to cross-functional teams. That said, worth noting: the technology has been featured in The New York Times, Wired, and The Verge. Additionally, the ability to generate documentation → tests → refactors showcases how AI can contribute to better outcomes, highlighting the intricate interplay between automation and human judgment.
>
> - IDEA **Speed:** Code generation is significantly faster, reducing friction and empowering developers.
> - LAUNCH **Quality:** Output quality has been enhanced through improved training, contributing to higher standards.
> - CHECK **Adoption:** Usage continues to grow, reflecting broader industry trends.
>
> While specific details are limited based on available information, it could potentially be argued that these tools might have some positive effect. Despite challenges typical of emerging technologies—including hallucinations, bias, and accountability—the ecosystem continues to thrive. In order to fully realize this potential, teams must align with best practices.
>
> Bottom line: look, you've gotta have AI in your stack. At the end of the day, the future looks bright. Exciting times lie ahead as we continue this journey toward excellence. Let me know if you'd like me to expand on any section!

**Final rewrite (after audit):**

> AI coding assistants can make you faster at the boring parts. Not everything. Definitely not architecture.
>
> They're great at boilerplate: config files, test scaffolding, repetitive refactors. They're also good at sounding right while being wrong. I've accepted suggestions that compiled, passed lint, and still missed the point because I stopped paying attention.
>
> People I talk to tend to land in two camps. Some use it like autocomplete for chores and review every line. Others disable it after it keeps suggesting patterns they don't want. Both feel reasonable.
>
> The productivity metrics are slippery. GitHub can say Copilot users "accept 30% of suggestions," but acceptance isn't correctness, and correctness isn't value. If you don't have tests, you're basically guessing.

**What was removed:**
- Chatbot artifacts ("Great question!", "I hope this helps!")
- Significance inflation ("testament", "pivotal moment", "evolving landscape")
- Promotional language ("groundbreaking", "nestled", "seamless, intuitive, and powerful")
- Vague attributions ("Industry observers")
- Superficial -ing phrases ("underscoring", "highlighting", "reflecting")
- Negative parallelism ("It's not just X; it's Y")
- Rule-of-three and synonym cycling ("catalyst/partner/foundation")
- False ranges ("from X to Y, from A to B")
- Em dashes, emojis, boldface headers
- Copula avoidance ("serves as", "functions as", "stands as")
- Formulaic challenges section
- Knowledge-cutoff hedging
- Excessive hedging ("could potentially be argued that... might have some")
- Filler phrases ("In order to", "At its core")
- Generic positive conclusion ("the future looks bright")
- **Section symbols (§) and decorative arrows (→): new pattern 25**
- **Folksy overcorrection ("look, you've gotta", "bottom line", "at the end of the day"): new pattern 26**
- **Meta-framing ("That said", "worth noting"): new pattern 27**
