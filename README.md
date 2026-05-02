# Humanizer

Remove AI writing patterns from text. Makes posts, comments, emails, and essays sound like a specific person wrote them — not a language model.

Detects and rewrites 38 documented AI writing patterns: em dashes, decorative unicode, AI vocabulary clusters, antithesis constructions, hedge-pivots, LinkedIn formulae, chatbot artifacts, and more. Adds voice: opinions, rhythm variation, specificity. Guards against the overcorrection failure mode of swinging into hype-bro casual register.

Two versions, same rules:

| Version | Best for |
|---------|----------|
| **[`chat/`](#chat-session-no-install)** | Any Claude chat — paste and go |
| **[`skill/`](#claude-code-skill)** | Claude Code (cowork) — full automation |

---

## Chat session (no install)

Open any Claude chat. Paste the contents of [`chat/humanizer.md`](chat/humanizer.md) into the system prompt or at the top of your conversation, then paste the text you want rewritten.

That's it. No setup required.

**What it does in a chat session:**

1. Hard removes — em dashes, decorative unicode, chatbot artifacts, antithesis constructions
2. Pattern fixes — AI vocabulary, copula avoidance, hedge-pivots, sign-off CTAs, LinkedIn formulae
3. Voice check — verifies rhythm variation, specificity, no folksy overcorrection
4. Returns rewritten text + a one-line AI-detection estimate (Low / Medium / High)

---

## Claude Code skill

The full version for [Claude Code](https://claude.ai/code) (the CLI). Adds voice fingerprinting, per-model profiles, detection scoring with numeric estimates, and a 10-run refresh loop.

### Install

Copy the skill and commands into your global Claude Code config:

```bash
# Clone the repo
git clone https://github.com/hachisuka-mh/humanizer.git
cd humanizer

# Install skill
mkdir -p ~/.claude/skills/humanizer/references/model-profiles
cp skill/humanizer/SKILL.md ~/.claude/skills/humanizer/
cp skill/humanizer/references/patterns.md ~/.claude/skills/humanizer/references/
cp skill/humanizer/references/detection-heuristics.md ~/.claude/skills/humanizer/references/
cp skill/humanizer/references/voice-fingerprint-schema.md ~/.claude/skills/humanizer/references/
cp skill/humanizer/references/model-profiles/*.md ~/.claude/skills/humanizer/references/model-profiles/

# Install commands
mkdir -p ~/.claude/commands
cp skill/humanize.md ~/.claude/commands/
cp skill/humanize-setup.md ~/.claude/commands/
```

Reload Claude Code and the `/humanize` and `/humanize-setup` commands will be available.

### Usage

**Humanize text:**
```
/humanize This is the text I want to clean up...
/humanize @path/to/draft.md
/humanize @draft.md --from claude     # apply Claude-specific profile
/humanize @draft.md --from gpt        # apply GPT-specific profile
```

**Or just ask naturally** — the skill triggers on phrases like "humanize this", "this sounds like ChatGPT, fix it", "make this less robotic", "de-AI this".

**Set up your voice fingerprint** (recommended, run once):
```
/humanize-setup @sample1.md @sample2.md @sample3.md
/humanize-setup         # interactive — paste samples when prompted
/humanize-setup show    # display current fingerprint summary
```

Provide 3-5 samples of your actual writing (emails you sent, posts you wrote, docs you authored). The fingerprint calibrates all future rewrites to your structural habits — sentence length distribution, punctuation density, hedging rate, contraction use — without copying your specific phrases.

Re-run anytime to add new samples. Every 10 humanize runs, the skill prompts you to refresh.

---

## What it removes

**Zero-tolerance (hard removes before anything else):**
- `—` em dashes — every single one
- Decorative unicode: `§` `¶` `→` `×` `…` and curly quotes in the writer's own prose
- Chatbot artifacts: "I hope this helps", "Of course!", "Great question!", etc.
- Antithesis constructions: "X wasn't Y. It was Z." / "Not just X, but Y." / "Most people X. She Y'd." (default: zero per piece)
- LinkedIn warning-with-deadline closers: "If you're a [role] in [year] and you can't X..."

**Pattern rewrites:**
- AI vocabulary (40+ words): additionally, crucial, pivotal, tapestry, testament, seamlessly, robust, holistic, leverage, deep dive, that said, worth noting, fundamentally, at scale, and more
- Copula avoidance: "serves as" / "stands as" / "boasts" → just say what it is
- Filler transitions: "Additionally," / "Furthermore," / "That said," / "Worth noting:"
- Hedge-pivot constructions: "While X, the reality is Y" → just assert Y
- Agentic narration in prose: "Let me walk you through..." / "Here's what I found:"
- Structural bookends: intro that rephrases the question + outro that restates the conclusion
- Sign-off CTAs: "Hope this helps!" / "Happy to dive deeper" / "Let me know what you think"
- LinkedIn post patterns: formulaic openers, dichotomous framings, "Read that again.", engagement bait
- LinkedIn comment patterns: "Great post!" / "This resonates!" / "Couldn't agree more." / post-echoing

**What it adds:**
- At least one opinion or reaction
- At least one specific detail (name, number, example)
- Varied sentence rhythm (short punchy sentences alongside longer ones)
- First person where appropriate

---

## What it does NOT do

- Overcorrect into hype-bro casual register ("look,", "you've gotta", "let's be real", "at the end of the day") — these are just a different kind of AI tell
- Copy the user's specific phrases from their writing samples — it matches structural habits, not content
- Guarantee passing any specific commercial AI detector — the estimate is a heuristic rubric, not a calibrated score against GPTZero or Originality.ai

---

## Detection estimate

Both versions return a risk level:

| Level | What it means |
|-------|--------------|
| Low | Passed all checks, good rhythm and voice. Likely fine. |
| Medium | A few residual patterns or uniform sentence structure. Worth another pass. |
| High | Major patterns remain. Needs revision. |

The full Claude Code skill returns a numeric score (raw 0-20) and a calibrated percentage estimate mapped to commercial detector behavior.

---

## Changelog

Built on [blader/humanizer](https://github.com/blader/humanizer) and Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide (WikiProject AI Cleanup). Extended substantially with 2025-era and 2026-era model patterns, LinkedIn-genre tells, per-model profiles, voice fingerprinting, and detection scoring.

Current version: **2.8.2**

See [`skill/humanizer/SKILL.md`](skill/humanizer/SKILL.md) for the full changelog.
