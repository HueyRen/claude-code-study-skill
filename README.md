# /study — Guided Learning Skill for Claude Code

A Claude Code skill that turns any material into an interactive learning session. Reads your files, URLs, or pasted text first, then teaches through guided discovery — not lectures.

## What It Does

Feed it anything (PDF, markdown, code, URL, pasted text) and it becomes your tutor:

| Mode | Command | How It Works |
|------|---------|-------------|
| **Socratic** | `/study socratic` | Pure questioning — guides you to discover answers yourself |
| **Quiz** | `/study quiz` | Mixed-format quizzes (MC, T/F, fill-in, scenario-based) |
| **Feynman** | `/study feynman` | You explain concepts back simply — exposes real gaps |
| **Walkthrough** | `/study walk` | Guided tour through material, chunk by chunk |
| **Drill** | `/study drill` | Spaced recall testing on previously covered material |

## Quick Start

```bash
# 1. Copy the skill file
mkdir -p ~/.claude/skills/study
cp SKILL.md ~/.claude/skills/study/SKILL.md

# 2. Use it
# In Claude Code:
/study ~/path/to/material.pdf
/study https://some-article-url.com
```

## Key Features

- **Material-grounded** — every question and explanation traces back to your loaded material, never fabricated
- **Session state** — drop off and come back with `/study resume`, picks up where you left off
- **Concept mapping** — auto-identifies core concepts, dependencies, and difficulty gradient
- **Learning flow** — short cycles, progress visibility, auto mode-switching when stuck
- **Bilingual** — mirrors your language (English or Chinese)
- **Cortex integration** — auto-saves study notes to `~/cortex/learn/study-notes/` (optional)

## Design Philosophy

> The user already has the capacity to understand. Your job is midwifery — draw the understanding out, don't pour it in.

The skill never dumps information. It reads your material, builds an internal concept map, assesses your starting point, then picks the right teaching mode. If you're stuck for 3+ exchanges, it offers to switch modes instead of grinding.

## License

MIT
