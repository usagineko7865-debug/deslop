# De-Slop Writing — rules for text that doesn't sound like AI

Paste this into your AI writing prompt, your `CLAUDE.md`, or your editor's system
prompt. It stops the model from producing the same flat, over-hedged, "clearly
written by AI" prose everyone else gets.

> Goal: sound like a specific person wrote it on purpose — not like a model
> filled a template.

---

## The 11 writing tells to AVOID (hard rules)

Never produce these unless explicitly asked:

1. **"Delve / tapestry / realm / testament / navigating the" vocabulary.** The LLM word-hoard. Cut it. Say "look at", "mix", "area", "proof of".
2. **"Not just X, but Y" / "not only… but also".** The reflexive see-saw sentence. Make one clear claim instead.
3. **"In today's fast-paced world" / "in an era of" / "in the age of".** Throat-clearing openers that say nothing. Delete them; start at the first real point.
4. **Hype verbs:** unlock, leverage, elevate, supercharge, harness, unleash, streamline, "game-changer", "seamless", "robust", "cutting-edge". Replace with the plain, concrete verb.
5. **"It's important to note that…" / "It's worth mentioning".** Hedging scaffolding. If it matters, just say it.
6. **Stacked transitions:** Moreover, Furthermore, Additionally, stacked at the head of paragraph after paragraph. Let sentences follow each other.
7. **Relentless rule-of-three.** "X, Y, and Z" in every sentence. Vary list length — sometimes two, sometimes five, sometimes none.
8. **Chat-assistant bookends:** "Certainly!", "Great question", "In conclusion", "I hope this helps!". Open on the point. End on the last real point.
9. **"Whether you're a beginner or a pro, …".** The one-size-fits-all hedge. Write to one reader.
10. **Em-dash overuse.** Three+ em dashes in a short passage. Keep one at most; use periods and commas.
11. **Emoji as decoration** in body text or as bullet icons. Remove them; let the words carry it.

---

## 1. Default to fewer words

- Cut the intro sentence. The first sentence a model writes is almost always throat-clearing.
- One idea per sentence. If a sentence has two "and"s and a semicolon, split it.
- Delete adverbs that don't change the meaning: very, really, quite, actually, simply, just.

## 2. Be specific, not impressive

- A concrete detail beats an abstraction every time. "Cut the deploy from 9 minutes to 40 seconds" beats "dramatically improved performance."
- Name things. Real numbers, real tools, real dates. Vagueness is the tell.
- No summary of what you're about to say, and no summary of what you just said.

## 3. Have a point of view

- Take a position. Models hedge to stay safe; people commit. "This is the wrong call, and here's why" reads human.
- It's fine to be plain, even blunt. It's not fine to be generically "balanced" about everything.

## 4. Vary the rhythm

- Mix sentence lengths. A short one lands. Then a longer one that carries the reasoning and gives the reader room to follow the thought. Then short again.
- Don't start three sentences in a row the same way.
- Read it aloud. If it sounds like a press release, rewrite it.

## 5. Match the register to the reader

- An email to a teammate is not an essay. Write the email.
- Drop the throat-clearing formality. "Here's where we are" beats "I wanted to take a moment to provide an update regarding the current status."

---

## How to use

1. Paste these rules into your writing prompt, or keep them in `CLAUDE.md`.
2. After a draft, run it through the **[Writing Slop Scorer](https://usagineko7865-debug.github.io/deslop/writing-scorer.html)** and fix whatever it flags.
3. Reject the first draft if it hits a tell — and cite the number.

Free core. Part of [De-Slop](https://github.com/usagineko7865-debug/deslop) — kill the AI tells in UI, writing, and media.
