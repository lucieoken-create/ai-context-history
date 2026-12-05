# ai-context-history

A Claude skill for explaining AI to people who use it at work: what it is and isn't, how we got here, why it fails, and how to judge an AI opportunity. Every idea is credited and every current claim is dated.

Built by Lucie Oken at [hijinx](https://hijinx.studio), from Michael Wooldridge's writing and lectures, her Kellogg coursework and the reading behind it.

## What it does
- **Build fluency:** explains how AI works (tokens, training, context, why it hallucinates) with what each concept means for everyday use.
- **Explain:** answers questions like "why does it make things up?" with the idea behind the answer and who said it.
- **Build a module:** outlines slides, handouts or a talk segment from ten core ideas, a framework and a case.
- **Check a claim:** tests a hype claim against Melanie Mitchell's four fallacies and current evidence.

## What you can ask it
Six example questions with a short version of what comes back. Real answers name their sources and put a date on anything current.

> Why does ChatGPT make things up?

A language model writes the most likely next words. It doesn't look facts up, so a right answer and a wrong one sound equally sure. What that means for you: paste in the source material, ask it to say where each claim came from, and check names, numbers and quotes yourself.

> A client says AI will replace their copywriters in two years. Is that right?

It runs the claim through Melanie Mitchell's four fallacies. The big one here: progress on a narrow task, like drafting copy, doesn't mean general ability is close. Then it looks at the evidence. The often-quoted Frey and Osborne figure (2013, 47% of US jobs) counted jobs at high risk of automation, not jobs lost. Current numbers come from the dated notes. It ends by saying what's still unknown.

> Give me a 20-minute AI history opener for a marketing team.

You get a timed outline. Herbert Simon's 1958 predictions and the 1973 Lighthill report show how hype cycles start and end. ELIZA (1966) shows why people read minds into machines. AlphaGo's move 37 shows why even the builders can't always explain the output. ChatGPT brings it to today. Every beat gets a credit, a line to say in the room, and one exercise.

> What's a context window, and why should my team care?

It's how much text the model can take into account at once. Very long threads drift because earlier material gets lost or diluted, so start a new chat for a new task and restate what matters.

> We want AI to pick which sales leads to call first. Good idea?

It walks the AI Canvas (Agrawal, Gans and Goldfarb): what's being predicted (which leads convert), what judgment is left to people (what a missed lead costs compared with a wasted call), and what data trains it. If past data only shows the leads reps chose to call, the model learns their habits, which is a known bias source (Suresh and Guttag). It also asks whether anything changes downstream: a score nobody routes on is a point solution. The advice is to test on a small sample before building.

> Does it understand what I'm saying?

There's no settled answer, and it says so. It explains the ELIZA effect, the philosophers' side (Nagel, Chalmers), and why fluent language isn't proof of understanding. Then the practical part: treat it as a strong pattern-matcher and check its work.

It doesn't recommend specific AI products, and anything on regulation is flagged as general information, not legal advice.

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
