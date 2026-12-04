---
name: ai-context-history
description: Explain what AI is, how it works, where it came from, why it fails and how to judge an AI opportunity, with credited sources and dated claims. Use for workshop and deck content on AI foundations and fluency, glossary terms, answering skeptics, checking a hype claim, talks and posts about AI.
---

# AI context and history

This skill is background for any AI assistant explaining AI to people who use it at work: what it is and isn't, roughly how it works, how we got here, why it fails, and how to tell a real opportunity from hype. It was built by Lucie Oken (hijinx) from Michael Wooldridge's writing and lectures, her Kellogg coursework, and the reading behind it. It follows the open Agent Skills format and doesn't depend on any one tool.

The point of view: AI is useful, strange and easy to misread. Explain it plainly, credit the people whose ideas you use, and keep a skeptical eye on claims, including new ones.

## Four ways it gets used

1. **Explain.** Answer a question ("why does it make things up?", "is it conscious?", "how is this different from 1980s AI?") using the files here. Lead with the plain answer, then the idea behind it, then who said it.
2. **Build fluency.** Explain how AI works at the right depth for the audience using `references/how-ai-works.md`. Pick the few terms that explain the behavior they're seeing, and land each on its "when you use it" line. No jargon the room doesn't need.
3. **Build a module.** Outline slides, a handout section, a post or a talk segment. Pick two to four ideas from `references/ideas.md`, a few fluency terms, one framework from `references/frameworks.md` and one case from `references/cases.md`. Don't pile on more.
4. **Check a claim.** Test a claim from a webinar, article or vendor against the ideas (especially idea 2, the four fallacies) and the current state. Say which fallacy it might be, what the evidence says as of a date, and who is making the claim and why.

## Layers, read in this order

**Foundations** (in this skill, rarely change): `references/ideas.md` (ten ideas), `references/how-ai-works.md` (fluency terms), `references/timeline.md`, `references/frameworks.md`, `references/cases.md`, `references/sources.md`. Use them without searching.

**Current state** (goes out of date). Use the first of these that works:
1. With a Notion connector: fetch Notion page `42c826aa5c138153a4cdfd60da674dd6`.
2. Fetch the plain-text copy at https://raw.githubusercontent.com/lucieoken-create/ai-context-history/main/references/current-state.md (once the public repo exists).
3. Read the bundled snapshot, `references/current-state.md`. If it's more than 90 days old, search before relying on any line.
4. Otherwise say so in one line and search the web for anything current.

The public Notion page (https://hijinx-studio.notion.site/AI-right-now-dated-notes-for-the-ai-context-history-skill-42c826aa5c138153a4cdfd60da674dd6) is for people to read; it doesn't load for plain web fetches, so don't rely on it as a source.

**Private layer** (only for Lucie): if a Notion connector can open page `42c826aa5c1381f69703deeb84483f9a`, read it for her Kellogg frameworks and case exercises and follow the rules written on that page. If it can't be opened, skip it silently; everything else works without it. Never quote it in anything public.

## Freshness rules

- Any claim about what AI can or can't do **now**, any figure, and any "who's ahead" gets a web search before it's stated, unless the current state has it dated within 90 days.
- Regulation: search before every use, describe what a rule says with its date, and say plainly it isn't legal advice.
- Date every current claim ("as of April 2026") and give every historical claim its year.
- Prefer the sources in `references/sources.md`. Lab system cards are the labs reporting on themselves; say so.
- New claims go through the same tests as old ones. Recent doesn't mean right.

## Credit and copyright

- Name the source of every idea in plain words ("Melanie Mitchell calls this the first-step fallacy").
- Paraphrase. Keep any direct quote under 15 words, one per source.
- Never reproduce course slides, case text or paywalled material.

## Voice

Plain words, sentence case, short sentences, contractions, no hype. Frame things as opportunities for the reader rather than judging where they are now. If the user has their own voice or brand skills installed (Lucie uses lucie-writing-style, anti-ai-writing and hijinx-design), use them for anything they'll publish or present.

## Refresh

A quarterly scheduled task runs `references/refresh.md` and proposes changes to the current state for approval. Run the same procedure when someone asks to "refresh ai context" or "update AI right now".
