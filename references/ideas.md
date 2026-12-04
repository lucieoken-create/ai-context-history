# The ten ideas

Each idea has: the plain claim, where it comes from, an example, a line you can say in a room, how it gets misused, and where it fits. Paraphrase sources; never quote at length.

---

## 1. Nobody fully agrees what AI is

**Claim.** "AI" covers several different goals. The classic textbook split has two questions: should a machine think or act, and should it do so like a human or rationally? That gives four approaches: modelling human thought, passing as human (Turing's imitation game), the laws of logical thought, and the rational agent that acts for the best outcome.

**Source.** Stuart Russell and Peter Norvig, *Artificial Intelligence: A Modern Approach*. Wooldridge, *The Road to Conscious Machines* (2020), says the field doesn't agree on its own goal or understand the mechanisms it's trying to recreate.

**Example.** A chatbot that sounds human and a route planner that finds the cheapest path are both "AI", with almost nothing in common.

**In the room.** "When someone says AI, ask which kind they mean. Most of the confusion starts there."

**Misuse.** Treating "AI" as one thing that is either smart or not.

**Fits.** Deck 1 opener; glossary.

## 2. Hype cycles repeat

**Claim.** AI has gone through golden ages followed by "winters" when promises outran results and funding dried up. Mitchell names four fallacies that drive the cycle: (1) narrow success means general intelligence is near (the first-step fallacy); (2) easy things are easy and hard things are hard; (3) wishful mnemonics, describing machines with words like "learn" and "understand"; (4) intelligence lives only in the brain.

**Source.** Wooldridge, *Road to Conscious Machines*, ch. 2: Herb Simon predicted in 1958 that thinking machines would soon match the human mind across the board; the 1973 Lighthill Report in the UK helped trigger the first AI winter. Melanie Mitchell, "Why AI Is Harder Than We Think" (2021).

**Example.** Wooldridge notes Simon's 1958 claim could be posted today without anyone blinking.

**In the room.** "Every generation of AI researchers has believed the finish line was close. They weren't lying. They believed it."

**Misuse.** Using the fallacies to dismiss all progress. The point is to test claims, not to wave them away. Today's models do things 2016 systems couldn't.

**Fits.** Deck 1; the "check a claim" mode.

## 3. Easy things are hard

**Claim.** Machines can beat grandmasters but struggle with what a toddler does without thinking: perceiving a messy room, picking things up, common sense about space, time and cause. Intelligence is tied to having a body in a world.

**Source.** Moravec's paradox (Hans Moravec, 1980s); Mitchell (2021) on common sense and embodiment; Wooldridge on photo captioning: a system can name what's in a picture but has none of the experience, feeling or context a person brings, because it isn't in the world. In his 2026 Faraday lecture, he names robots that can clear a stranger's dinner table as the next hard frontier.

**Counterpoint (present it).** Arvind Narayanan argued in January 2026 that Moravec's paradox is neither true nor useful as a guide (normaltech.ai). Treat it as a debated observation.

**Example.** Language models write fluent essays in Latin; no robot can yet reliably load an unfamiliar dishwasher.

**In the room.** "What feels easy to us is often the hardest part to automate. That's a clue to where your team's judgment stays valuable."

**Misuse.** Claiming physical or social tasks are permanently safe from automation.

**Fits.** Deck 1; any "what will AI take over" conversation.

## 4. Experts can't always say what they know

**Claim.** In the expert-systems era (roughly 1975 to 1985), AI meant encoding expert knowledge as rules. It stalled on the knowledge elicitation problem: people who are good at something often can't explain how they do it, and some didn't want to.

**Source.** Wooldridge, *Road to Conscious Machines*, ch. 3.

**Example.** A senior designer "just knows" a layout is off. Writing that down as rules is hard.

**In the room.** "This is the same problem every team hits when it tries to teach AI its brand or its standards. The work is getting the unspoken judgment written down."

**Misuse.** Implying modern models need hand-written rules. They learn from examples, which is why good examples beat long instructions.

**Fits.** Bridge to brand context and "teach AI your business" sessions.

## 5. Prediction is cheap; judgment isn't

**Claim.** Modern AI makes prediction cheap. Decisions also need judgment (how you value different outcomes and errors), action and a definition of success. Those stay with people.

**Source.** Ajay Agrawal, Joshua Gans and Avi Goldfarb, *Prediction Machines* (2018) and their AI Canvas (prediction, judgment, action, outcome, input, training, feedback).

**Example.** A model can predict which subject line gets more opens; deciding whether a clickier subject line is worth sounding less like your brand is judgment.

**In the room.** "Let it estimate. Don't let it judge."

**Misuse.** Assuming judgment can't be supported by AI at all. AI can inform judgment; it shouldn't own it.

**Fits.** Deck 2 hand-off vs hold; opportunity sessions.

## 6. Point, application, system

**Claim.** When electricity arrived, factories first swapped steam engines one-for-one (point solutions), then redesigned single machines (application solutions). The big gains came decades later when factories were rebuilt around electricity (system solutions). AI is following the same path, which explains the gap between adoption and payoff.

**Source.** Agrawal, Gans and Goldfarb, *Power and Prediction* (2022), including their parable of three entrepreneurs.

**Where the analogy breaks (Lucie's note).** AI isn't uniform like electricity, isn't as predictable or reliable, isn't ethically neutral and isn't easy to understand.

**In the room.** "Most teams are at point solutions. The bigger opportunity is redesigning the workflow around what AI makes cheap."

**Misuse.** Telling a team they're "behind" for starting with point solutions. Everyone starts there.

**Fits.** Deck 4 roadmap; leadership sessions.

## 7. Black boxes can't explain themselves

**Claim.** Neural networks reach outputs through millions or billions of learned weights, not rules a person could read. When a model "explains" itself, the explanation is a separate output, not a window into how it decided.

**Source.** Wooldridge, *Road to Conscious Machines*, ch. 5: when AlphaGo (2016) made moves commentators found strange, looking for human motives was pointless; its skill was a long list of numbers it couldn't account for.

**In the room.** "Ask it why, and you'll get a plausible story. That's useful, but it isn't a confession."

**Misuse.** Saying AI is a total mystery. Researchers are making progress on interpretability; it's just far from solved.

**Fits.** Deck 1; trust and verification modules.

## 8. We read minds into machines

**Claim.** People project understanding, feelings and intent onto anything that talks fluently. Fluency isn't understanding, and there's no scientific test for consciousness.

**Source.** Joseph Weizenbaum's ELIZA (1966) and the "ELIZA effect"; Mitchell's wishful mnemonics; David Chalmers, "Could a Large Language Model Be Conscious?" (NeurIPS talk, 2022): self-report and seeming conscious aren't good evidence, current models are unlikely to be conscious, future ones deserve serious thought; Thomas Nagel, "What Is It Like to Be a Bat?" (1974) and Wooldridge on qualia. Wooldridge's 2026 Faraday lecture: millions of people already treat chatbots as rational minds, and he says no to sentience.

**In the room.** "It's built to sound like a person. That's the interface, not the inside."

**Misuse.** Mocking people for anthropomorphizing. Wooldridge admits he says please to chatbots.

**Fits.** Deck 1; responsible-use conversations.

## 9. Metrics get gamed and data carries bias

**Claim.** When a measure becomes a target it stops being a good measure. AI optimizes what you give it, literally. And systems trained on human data inherit human bias at every stage.

**Source.**
- Goodhart's law; Rachel Thomas and David Uminsky (2022) on why metrics get gamed, overweight the short term and are often collected in addictive environments. Fixes: a wider set of metrics, qualitative evidence alongside numbers, and the people most affected in the room.
- Harini Suresh and John Guttag (2021): six sources of bias across the ML pipeline: historical, representation, measurement, aggregation, evaluation, deployment.
- Emily Bender, Timnit Gebru and colleagues, "On the Dangers of Stochastic Parrots" (2021): costs, unauditable training data, and fluent text with nobody accountable for its meaning.
- Wooldridge, ch. 8: getting the right data is the most important issue, and black boxes plus too much trust make bias worse.
- Watson for oncology (public reporting, e.g. IEEE Spectrum, 2019): trained on synthetic cases from a few doctors, hard to update, sold on early hype.

**In the room.** "Decide what good looks like before you ask AI to optimize for it, and check who's missing from the data."

**Misuse.** Implying bias makes AI unusable. The work is knowing where it creeps in and checking for it.

**Fits.** Deck 2 do's and don'ts; deck 4 measurement.

## 10. What stays human, and who's arguing about it

**Claim.** Work involving creativity, social skill and rich perception has resisted automation longest, though AI is chipping at all three. The public debate has camps with different fears and interests.

**Source.**
- Carl Benedikt Frey and Michael Osborne, "The Future of Employment" (2013; journal version 2017), discussed in Wooldridge ch. 8.
- Matt Groh and colleagues (Kellogg Insight, Feb 2026): language models are surprisingly good at recognizing empathic communication and can help people improve it, a counterpoint on social skill.
- Bruce Schneier and Nathan Sanders, "The A.I. Wars Have Three Factions" (New York Times, Sep 2023): doomsayers (far-future risk), reformers (harms today: bias, labor, inequality) and warriors (national security and competition). The map has shifted since; check the current-state page.
- Wooldridge (2026): treat AI as a cognitive prosthesis that augments people.

**In the room.** "Look at where your team adds taste, relationships and judgment. That's where AI should support you, not replace you."

**Misuse.** Promising any role is safe. Frame it as where human value concentrates, as of now.

**Fits.** Deck 1 close; leadership and team-design sessions.
