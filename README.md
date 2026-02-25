# Interviewer Skill for Claude Code

A guided discovery interview that helps you think through anything — projects, decisions, plans, creative ideas, career moves, or whatever's on your mind. Claude asks questions instead of giving answers, helping you figure out what you actually want before you start building.

Works for anyone. No coding experience needed.

---

## Install

Open Claude Code and paste this:

> Install the interviewer skill from https://github.com/emersonmccuin-pixel/interviewer-skill — read the README for file locations, then download and install the skill files.

Claude will handle the rest.

### Manual install

Copy the `interviewer/` folder (including `references/`) into your Claude Code skills directory:

- **Windows:** `C:\Users\[you]\.claude\skills\interviewer\`
- **Mac/Linux:** `~/.claude/skills/interviewer/`

---

## Use

Type `/interviewer` in Claude Code. Or say things like "help me think through," "interview me about," or "I need to figure out."

Claude will ask you to pick:
- **Style** — Exploratory, Structured, or Rapid-fire
- **Depth** — Quick (5 min), Standard (10 min), or Deep (20 min)
- **Output type** — App, document, plan, or something else

Then it interviews you. At the end, you get a structured summary with key insights, decisions, open questions, and next steps.

---

## What's in here

```
interviewer/
  SKILL.md                         # The skill (Claude reads this)
  references/
    question-framework.md          # Question patterns by interview style
```

These files are instructions for Claude, not documentation for you. You don't need to read them.

---

## Requirements

- [VS Code](https://code.visualstudio.com) with the [Claude Code extension](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)
- Claude Pro subscription ($20/month) — [sign up here](https://console.anthropic.com)

---

*Built by Emerson for the AI @ Work Pittsburgh meetup, February 2026.*
