[中文](README.zh-CN.md) | English

# AI Personal Manual

Tell AI who you are — once. Use it everywhere.

## The Problem

Every time you start a new AI session, it knows nothing about you — your role, how you work, what you care about, how you want it to behave. You re-explain yourself from scratch, every time.

## The Solution

Create a **personal manual** — a structured document that captures who you are, how you work, and how you want AI to collaborate with you. Then wire it into your AI tools so it's always available.

This project gives you:

1. **An interview protocol** — a prompt you give to an AI, and it interviews *you* to generate your manual
2. **An integration guide** — how to wire the manual into your AI tools (Claude Code, ChatGPT, Cursor, etc.)
3. **A real example** — a filled-out manual to see what good looks like

## Why Interview, Not Templates?

Most personal context tools give you blank templates to fill in. The problem: people don't know what to write about themselves. Ask someone "what's your communication style?" and you'll get a blank stare or a generic answer.

An AI interviewer can **ask follow-up questions, give examples, and draw out specifics** that templates never capture. It turns a chore into a 20-minute conversation.

## Quick Start

### 1. Run the interview

Copy the contents of [`interview/system-prompt.md`](interview/system-prompt.md) into a new conversation with any AI assistant (Claude, ChatGPT, etc.), then follow the interviewer's lead.

The interview takes about 15-30 minutes. At the end, you'll have a complete personal manual.

### 2. Wire it into your tools

See [`guide/integration.md`](guide/integration.md) for detailed setup instructions for various AI tools.

### 3. Keep it alive

Your manual should evolve with you. Review it when your role changes, when you discover a new preference, or when AI keeps getting something wrong about you.

## Project Structure

```
├── interview/
│   └── system-prompt.md       # The interview protocol — copy this to start
├── examples/
│   └── software-engineer.md   # A filled-out example manual
├── guide/
│   └── integration.md         # How to wire your manual into AI tools
└── README.md
```

## How It Compares

| | Templates (fill-in-the-blank) | This project (interview-based) |
|---|---|---|
| **Creation** | You write from scratch | AI interviews you and generates a draft |
| **Output** | 10 separate files | 1 cohesive document |
| **Quality** | Generic, surface-level | Specific, with real examples |
| **Time** | 1-2 hours of writing | 15-30 minutes of conversation |
| **Maintenance** | 10 files to keep updated | 1 file to maintain |

## Credits

Inspired by [nlwhittemore/personal-context-portfolio](https://github.com/nlwhittemore/personal-context-portfolio), which pioneered the idea of structured personal context for AI. This project takes a different approach (interview over templates, single document over many files) and adds integration guidance for popular AI tools.

## License

MIT
