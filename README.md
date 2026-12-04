# ai-context-history

A Claude skill for explaining AI to people who use it at work: what it is and isn't, how we got here, why it fails, and how to judge an AI opportunity. Every idea is credited and every current claim is dated.

Built by Lucie Oken at [hijinx](https://hijinx.studio), from Michael Wooldridge's writing and lectures, her Kellogg coursework and the reading behind it.

## What it does
- **Build fluency:** explains how AI works (tokens, training, context, why it hallucinates) with what each concept means for everyday use.
- **Explain:** answers questions like "why does it make things up?" with the idea behind the answer and who said it.
- **Build a module:** outlines slides, handouts or a talk segment from ten core ideas, a framework and a case.
- **Check a claim:** tests a hype claim against Melanie Mitchell's four fallacies and current evidence.

## How it stays current
The stable history lives in this repo. What goes out of date lives in `references/current-state.md` (mirrored on a public Notion page, "AI right now"), dated line by line and refreshed quarterly. Anything about what AI can do now gets checked against fresh sources before it's stated.

## Install
It follows the open Agent Skills format (agentskills.io), so it works in Claude, Codex, Gemini CLI, Cursor and other tools that support skills.
- **Claude (claude.ai):** download this folder as a zip and upload it under Settings > Capabilities > Skills (wording may vary).
- **Claude Code:** copy the folder into `~/.claude/skills/`. Other tools have their own skills folder; check their docs.

## Files
- `SKILL.md`: instructions
- `references/ideas.md`: the ten ideas
- `references/how-ai-works.md`: fluency terms with what each means in practice
- `references/current-state.md`: dated notes on AI right now
- `references/timeline.md`, `frameworks.md`, `cases.md`, `sources.md`
- `references/refresh.md`: the quarterly refresh procedure

Ideas belong to the people credited; mistakes are mine.
