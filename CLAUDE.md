# AI Personal Manual — Project Instructions

## Project Overview

An open-source project that helps people create a "personal manual" for AI tools through an interview-based approach, with native integration guidance for Claude Code's layered architecture.

Inspired by [personal-context-portfolio](https://github.com/nlwhittemore/personal-context-portfolio), but with key differences: interview over templates, single document over many files, and specific integration with AI tool architectures.

## Repository Structure

```
├── README.md                          # Project description and quick start
├── CLAUDE.md                          # This file
├── interview/
│   └── system-prompt.md               # Interview protocol — the core deliverable
├── examples/
│   └── software-engineer.md           # Filled-out example manual
├── guide/
│   ├── integration.md                 # How to wire manual into AI tools
│   └── vs-auto-memory.md             # Personal manual vs. auto memory
├── docs/
│   └── design-decisions.md            # Architecture rationale and design log
└── LICENSE
```

## Design Principles

1. **Interview over templates** — AI asks you questions and generates the manual, rather than giving you blank forms to fill
2. **Single document** — one cohesive personal manual, not 10 scattered files
3. **Layered loading** — summary in CLAUDE.md (always loaded), full manual on demand
4. **Token-conscious** — the always-loaded summary should be under 200 tokens
5. **Tool-aware but not tool-locked** — integration guide focuses on Claude Code but the manual works with any AI tool

## Writing Style

- README and docs: English
- Examples: English
- Commit messages: English, imperative mood
