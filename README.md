# Humanizer

Remove AI writing patterns from text. Makes posts, comments, emails, and essays sound like a specific person wrote them — not a language model.

---

## Pick your platform

| Platform | Install | Features |
|----------|---------|----------|
| **Claude Code** | [→ Install](#claude-code) | Full: /commands, voice fingerprint, model profiles, numeric detection score |
| **Claude.ai Projects** | [→ Install](#claudeai-projects) | Persistent across all chats in the project |
| **ChatGPT Custom GPT** | [→ Install](#chatgpt-custom-gpt) | Persistent via GPT Builder |
| **Cursor** | [→ Install](#cursor) | Per-project rule via `.cursor/rules/` |
| **Windsurf** | [→ Install](#windsurf) | Per-project rule via `.windsurfrules` |
| **GitHub Copilot** | [→ Install](#github-copilot) | Per-repo via `.github/copilot-instructions.md` |
| **Any chat session** | [→ Install](#any-chat-session) | Paste once, works immediately, no account needed |

All versions use the same rules. The only differences are how the instructions are loaded.

---

## Claude Code

The full version. Adds voice fingerprinting (calibrates rewrites to your writing habits), per-model profiles for Claude/GPT/Gemini, 7-dimension detection scoring with numeric estimates, and a 10-run refresh loop.

**Install:**

```bash
git clone https://github.com/hachisuka-mh/humanizer.git
cd humanizer

# Skill
mkdir -p ~/.claude/skills/humanizer/references/model-profiles
cp skill/humanizer/SKILL.md ~/.claude/skills/humanizer/
cp skill/humanizer/references/patterns.md ~/.claude/skills/humanizer/references/
cp skill/humanizer/references/detection-heuristics.md ~/.claude/skills/humanizer/references/
cp skill/humanizer/references/voice-fingerprint-schema.md ~/.claude/skills/humanizer/references/
cp skill/humanizer/references/model-profiles/*.md ~/.claude/skills/humanizer/references/model-profiles/

# Commands
mkdir -p ~/.claude/commands
cp skill/humanize.md ~/.claude/commands/
cp skill/humanize-setup.md ~/.claude/commands/
```

Restart Claude Code. The `/humanize` and `/humanize-setup` commands are now available.

**Usage:**

```
/humanize This is the text I want to clean up...
/humanize @path/to/draft.md
/humanize @draft.md --from claude
/humanize @draft.md --from gpt
```

Or ask naturally: "humanize this", "this sounds like ChatGPT, fix it", "make this less robotic".

**Voice fingerprint setup (recommended):**

```
/humanize-setup @sample1.md @sample2.md
/humanize-setup        # interactive — paste samples when prompted
/humanize-setup show   # display current fingerprint
```

Provide 3-5 samples of your own writing. Future rewrites will match your sentence length distribution, punctuation habits, hedging rate, and contraction use — without copying your phrases.

---

## Claude.ai Projects

Paste the instructions into the Project's custom instructions field. Every chat in that project will use them automatically.

1. Open [claude.ai](https://claude.ai) and go to the Project you want to use
2. Click **Project instructions** (or **Customize**) in the left panel
3. Copy the contents of [`platforms/claude-projects/instructions.md`](platforms/claude-projects/instructions.md) and paste them in
4. Save

**Usage:** Paste any text into a chat in that project. Say "humanize this" or just paste without instruction — the model will recognize the task.

> This version includes Claude-specific tells to watch for, since Claude itself is doing the rewriting and needs to police its own output patterns.

---

## ChatGPT Custom GPT

Create a Custom GPT with the humanizer as its system prompt.

1. Go to [chatgpt.com](https://chatgpt.com) → **Explore GPTs** → **Create**
2. Click the **Configure** tab
3. Copy the contents of [`platforms/chatgpt/system-prompt.md`](platforms/chatgpt/system-prompt.md) and paste into the **Instructions** field
4. Set a name (e.g. "Humanizer") and save

**Usage:** Open your GPT and paste the text you want rewritten.

Alternatively, paste the contents of [`chat/humanizer.md`](chat/humanizer.md) directly into any ChatGPT conversation as the opening message — no GPT setup needed.

> This version includes GPT-specific tells (overuse of "straightforward", "Certainly", numbered-list formatting, "In conclusion" headers).

---

## Cursor

Add as a project rule. Cursor loads `.mdc` files from `.cursor/rules/` and applies them to AI panel interactions.

```bash
# Run this in your project directory
mkdir -p .cursor/rules
curl -o .cursor/rules/humanizer.mdc \
  https://raw.githubusercontent.com/hachisuka-mh/humanizer/main/platforms/cursor/humanizer.mdc
```

Or download [`platforms/cursor/humanizer.mdc`](platforms/cursor/humanizer.mdc) manually and place it in `.cursor/rules/`.

**Usage:** Open the AI panel, paste the text, and ask "humanize this". With `alwaysApply: false`, the rule is "Agent Requested" — Cursor's AI pulls it in when it judges the description relevant. If you want it active for every AI interaction in the project, change `alwaysApply: false` to `alwaysApply: true` in the frontmatter of the `.mdc` file.

---

## Windsurf

Windsurf supports two rule formats. Use whichever matches your version.

**Option A — `.windsurfrules` (all versions):**

```bash
# Run this in your project directory
curl -o .windsurfrules \
  https://raw.githubusercontent.com/hachisuka-mh/humanizer/main/platforms/windsurf/humanizer.md
# Already have a .windsurfrules? Append instead:
curl https://raw.githubusercontent.com/hachisuka-mh/humanizer/main/platforms/windsurf/humanizer.md >> .windsurfrules
```

**Option B — `.windsurf/rules/` directory (Windsurf 1.x+, same format as Cursor):**

```bash
# Run this in your project directory
mkdir -p .windsurf/rules
curl -o .windsurf/rules/humanizer.md \
  https://raw.githubusercontent.com/hachisuka-mh/humanizer/main/platforms/windsurf/humanizer.md
```

**Global rule:** open Windsurf settings → **AI** → **Global Rules** → paste the contents of [`platforms/windsurf/humanizer.md`](platforms/windsurf/humanizer.md).

**Usage:** Ask "humanize this" in the AI panel and paste the text.

---

## GitHub Copilot

Add as repo-level instructions. Copilot loads `.github/copilot-instructions.md` automatically for all interactions in the repo.

```bash
# Run this in your project directory
mkdir -p .github
curl -o .github/copilot-instructions.md \
  https://raw.githubusercontent.com/hachisuka-mh/humanizer/main/platforms/copilot/instructions.md
```

Or download [`platforms/copilot/instructions.md`](platforms/copilot/instructions.md) manually and save it as `.github/copilot-instructions.md`.

**Usage:** Open Copilot Chat, paste the text, and say "humanize this".

Note: Copilot instructions apply to the whole repo. If you want them globally (all repos), add a `codeGeneration.instructions` entry in your VS Code user settings pointing at the file:

```json
// settings.json (User)
"github.copilot.chat.codeGeneration.instructions": [
  { "file": "/path/to/humanizer/platforms/copilot/instructions.md" }
]
```

---

## Any chat session

No install. Paste and go.

1. Open any chat (Claude, ChatGPT, Gemini, etc.)
2. Copy the contents of [`chat/humanizer.md`](chat/humanizer.md)
3. Paste it as your first message, then paste the text you want rewritten

Works in any model that follows instructions. The rules are model-agnostic.

---

## What it removes

**Zero-tolerance (hard removes, no exceptions):**
- `—` em dashes — every single one
- Decorative unicode: `§` `¶` `→` `×` `…` and curly quotes in the writer's own prose
- Chatbot artifacts: "I hope this helps", "Of course!", "Great question!", sign-off CTAs
- Antithesis constructions: "X wasn't Y. It was Z." / "Not just X, but Y." / "Most people X. She Y'd." (default: zero per piece)
- LinkedIn warning-with-deadline closers: "If you're a [role] in [year] and you can't X..."

**Pattern rewrites:**
- AI vocabulary (40+ words): additionally, crucial, pivotal, tapestry, testament, seamlessly, robust, holistic, leverage, deep dive, that said, worth noting, fundamentally, at scale, and more
- Copula avoidance: "serves as" / "stands as" / "boasts" → just say what it is
- Filler transitions: "Additionally," / "Furthermore," / "That said," / "Worth noting:"
- Hedge-pivot constructions: "While X, the reality is Y" → assert Y directly
- Agentic narration in prose: "Let me walk you through..." / "Here's what I found:"
- Structural bookends: preamble paragraphs and restatement closers
- LinkedIn post patterns: formulaic openers, dichotomous framings, "Read that again.", engagement bait
- LinkedIn comment patterns: "Great post!" / post-echoing / one-liner praise

**What it adds:**
- At least one opinion or reaction
- At least one specific detail (name, number, example)
- Varied sentence rhythm
- First person where appropriate

**What it does not do:**
- Swing into hype-bro casual register ("look,", "you've gotta", "let's be real") — those are a different kind of AI tell
- Copy your specific phrases from writing samples — it matches structural habits, not content
- Guarantee passing any specific commercial detector — the estimate is a heuristic rubric

---

## Credits

Built on [blader/humanizer](https://github.com/blader/humanizer) and Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide (WikiProject AI Cleanup). Extended with 2025-era and 2026-era model patterns, LinkedIn-genre tells, per-model profiles, voice fingerprinting, and detection scoring.

Current version: **2.8.2** — see [`skill/humanizer/SKILL.md`](skill/humanizer/SKILL.md) for full changelog.
