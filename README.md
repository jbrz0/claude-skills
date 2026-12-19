# Claude Skills

Free Claude skills by Justin Brazeau ([@justinbrazeau](https://x.com/justinbrazeau)). Each folder is one skill with its own `SKILL.md`. Use them, fork them, share them.

## Skills

| Skill | What it does |
|---|---|
| [format-ai-text](format-ai-text) | Replaces the gibberish text on Midjourney posters with real copy, keeping the design untouched. Uses Claude + Higgsfield's Nano Banana 3. |
| [product-design-toolkit](product-design-toolkit) | 50 product design workflows across discovery, strategy, UI, interaction, testing, branding and documentation. |
| [social-manager](social-manager) | Researches, writes and schedules posts for X, LinkedIn, Instagram and YouTube in a consistent voice. |
| [agency-os](agency-os) | A chief of staff plus 16 specialist roles (design, dev, sales, marketing, ops) for running a solo design or dev agency. |
| [finance-toolkit](finance-toolkit) | Budgeting, investing, options strategies and financial planning. |
| [health-toolkit](health-toolkit) | Nutrition, fitness, sleep, habits and migraine tracking. |

## Install

**Claude Code and other agents** (Cursor, Codex, Gemini CLI and more):

```bash
npx skills add jbrz0/claude-skills
```

Or copy a skill folder into `~/.claude/skills/`.

**Claude app (web, desktop, mobile):** download a skill folder, zip it, and add it as a skill in Claude's settings.

## Before you use them

- **format-ai-text** needs Claude with code execution, the Higgsfield connector and Higgsfield credits. See its `SKILL.md` for details.
- **agency-os** and **social-manager** are templates. Fill in the placeholders and example values (agency name, prices, topics, audience, timezone) before you rely on them.
- **finance-toolkit** and **health-toolkit** are for general guidance, not financial or medical advice.

## Coming soon

- productivity-toolkit
