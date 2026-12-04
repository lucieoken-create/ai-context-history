# How AI works: fluency, not engineering

Enough about how these systems are made to explain why you get the outputs you get, and how to work with them better. Each term has a plain definition and a "when you use it" line. That line is the point; lead with it in a room.

Stable concepts only. Product names and features (projects, connectors, specific models) change too fast and belong on the current-state page.

## 1. How it's built

**Machine learning.** Software that learns patterns from examples instead of following rules someone wrote. *When you use it:* it does what its examples taught it, which is why good examples beat long instructions.

**Neural network.** Layers of connected units, loosely inspired by the brain. Training adjusts the strength of the connections until the network's outputs match the patterns in the data. *When you use it:* there's no rulebook inside to inspect, so it can't truly tell you why it answered the way it did (idea 7). (Wooldridge, ch. 5)

**Deep learning.** Neural networks with many layers. Early layers spot simple patterns; deeper layers combine them into more abstract ones. *When you use it:* this is why models handle nuance like tone and style, and also why their mistakes are hard to trace.

**Parameters.** The adjustable numbers inside a model: billions of them in today's large models. *When you use it:* bigger isn't automatically better for your task; the right model is the one that does your job well.

**Training data.** The text, images or other material a model learns from. For language models, a large share of the public web plus books and code. *When you use it:* it reflects the internet's knowledge and its biases, and it skews toward what's written about most (idea 9).

**Pretraining.** The first, most expensive phase: the model reads enormous amounts of text and learns to predict what comes next. *When you use it:* this is where its general knowledge comes from, and why it knows a little about almost everything.

**Ways of learning.**
- *Supervised:* learning from labeled examples (this email is spam, this one isn't).
- *Unsupervised:* finding structure in unlabeled data, like clustering customers.
- *Self-supervised:* the data supplies its own labels, like hiding the next word and predicting it. This is how language models learn.

*When you use it:* language models were never told what's true; they learned what usually comes next.

**Compute.** The processing power (mostly specialized chips called GPUs) needed to train and run models. *When you use it:* it's why the best models cost money to use, and why "thinking" modes are slower and pricier.

**The data flywheel.** More users bring more data, which improves the product, which brings more users. *When you use it:* it's why AI companies want your usage, and why it's worth knowing whether your inputs are used for training.

## 2. How it answers

**Token.** The small chunks a model reads and writes: a word, part of a word, or punctuation. *When you use it:* length limits and pricing are counted in tokens, and it's part of why long chats lose track of the beginning.

**Next-token prediction.** A language model writes by repeatedly picking a likely next token given everything before it. *When you use it:* it produces what's plausible, which is usually but not always what's true. That's the root of hallucination.

**Context window.** Everything the model can "see" while answering: your messages, instructions, files and its own earlier replies. *When you use it:* it only knows about you and your business what's in the window (or what a tool lets it look up), so context is the biggest lever you have.

**Temperature.** How much randomness goes into picking each next token. *When you use it:* the same prompt can give different answers. Keep a version you like; ask again for one you don't.

**Reasoning models.** Models trained to work through a problem step by step before answering (sometimes called chain of thought). *When you use it:* better on hard, multi-step problems; slower and more expensive, and overkill for simple tasks. (Wooldridge, 2026)

## 3. How it's shaped

**Fine-tuning.** Extra training on narrower data to specialize a model. *When you use it:* rarely needed for most teams; good context and examples get you most of the way.

**Reinforcement learning from human feedback (RLHF).** People rate responses, and the model is tuned toward the kinds people prefer. *When you use it:* it's why models are polite, helpful and agreeable, and why they can drift into telling you what you want to hear.

**System prompt and instructions.** Standing directions the model reads before your message, set by the tool maker and by you. *When you use it:* a short, specific set of standing instructions changes every answer; a long, vague one gets diluted.

## 4. Why you get what you get

**Hallucination.** Fluent, confident output that's false: an invented fact, quote or source. It comes from predicting plausible text rather than looking things up. *When you use it:* verify anything that will ship, especially names, numbers, quotes and links.

**Sycophancy.** The tendency to agree with you or praise your work. A side effect of tuning on human approval. *When you use it:* ask it to argue the other side or find the weaknesses; don't take agreement as validation.

**Knowledge cutoff.** The point where a model's training data ends. It knows nothing after that unless a tool searches for it. *When you use it:* check anything recent, and notice when it confidently describes "the latest" something that's old.

**No unlearning.** Once trained, a model can't easily forget or update what it learned; new facts come from the context window or search. *When you use it:* correcting it in one chat doesn't fix the model, so keep corrections in your instructions or reference docs. (Wooldridge, 2026)

**Jagged ability.** Strong on some hard tasks, weak on some easy ones, unpredictably. *When you use it:* test it on your real work before trusting it with a category of task. (Mitchell, 2026)

## 5. What this changes about how you work

- **Show, don't just tell.** Examples of good work teach it faster than rules (machine learning, idea 4).
- **Give it the context.** It only knows what's in the window (context window).
- **Verify what matters.** It predicts; it doesn't look up (next-token prediction, hallucination).
- **Ask twice, and ask it to push back.** Answers vary, and it leans toward agreeing (temperature, sycophancy).
- **Keep your judgment.** It's good at estimating, not at deciding what's good for your brand (idea 5).

Sources: Wooldridge, *The Road to Conscious Machines* (2020) and Faraday Prize Lecture (2026); Mitchell (2021, 2026); Lucie Oken's Kellogg course notes (MORS 950, 2024) and her "Words you'll hear" guide for the E List series (2026).
