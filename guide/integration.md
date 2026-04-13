# Integration Guide

How to wire your personal manual into AI tools so it's automatically available.

## Claude Code

Claude Code has a layered config system. The key insight: **put a concise summary where it's always loaded, and reference the full manual for on-demand reading.**

### Step 1: Store your manual

Put your full personal manual somewhere persistent:

```
# Examples — pick whatever fits your workflow:
~/.claude/context/personal-manual.md      # Claude Code's config directory
~/Documents/obsidian-vault/context/        # If you use Obsidian
~/personal-manual.md                       # Keep it simple
```

### Step 2: Add a summary to your global CLAUDE.md

Append a short summary (under 10 lines) to `~/.claude/CLAUDE.md`. This gets loaded into **every** conversation automatically.

```markdown
## Personal Manual (Summary)

Backend engineer, fintech startup, payments infrastructure.
Distributed systems background, primary languages Go and Python.
Communication: direct, written-over-verbal, asks lots of "why" questions.
Work style: data-model-first, design docs before code, reversible decisions fast.
AI output: concrete not hand-wavy, challenge my assumptions, boring readable code.

Full manual: `~/.claude/context/personal-manual.md` — read when you need deeper context.
```

**Why a summary?** Your full manual is ~2000 tokens. Loading that on every "fix this typo" conversation is wasteful. The summary (~100-200 tokens) gives AI enough to calibrate its behavior; it reads the full file only when deeper context would help.

### Step 3: Done

Every new Claude Code session now knows who you are at a glance, and can read the full manual when it needs to.

## Other AI Tools

The personal manual is a plain markdown file. You can use it with any AI tool:

- **ChatGPT / Claude Projects:** Paste the full manual as a project instruction or custom instruction
- **Cursor / Copilot:** Add it to your project's rules file or context
- **Custom agents:** Include it in your system prompt or as a retrievable document
- **API calls:** Attach it as a system message or user context

The two-layer approach (summary always loaded + full manual on demand) is specific to Claude Code's architecture, but the manual itself is universal.
