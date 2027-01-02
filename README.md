<div align="center">

# De-Slop

### Design rules that stop your AI coding agent shipping the same website as everyone else.

[**Try the Slop Scorer →**](https://usagineko7865-debug.github.io/deslop/scorer.html) · [**Get the rules**](#quick-start) · [**★ Star to follow**](https://github.com/usagineko7865-debug/deslop)

![MIT License](https://img.shields.io/badge/license-MIT-black) ![Works with Claude Code · Cursor · Copilot](https://img.shields.io/badge/works%20with-Claude%20Code%20·%20Cursor%20·%20Copilot-0071e3)

![before and after](before-after.png)

*Same prompt. One followed the rules.*

</div>

---

## What is this?

AI coding agents are great at logic and terrible at taste. Ask one for a landing page and you get the same thing every time: a purple→blue gradient hero, three emoji cards, "Supercharge your workflow," a shadow on everything.

**De-Slop is one file you drop in your repo.** Your agent reads it and ships something a designer would sign instead of the default. It's guidance, not a compiler — but it kills the 12 most common AI tells on the next prompt.

## Quick start

```bash
# add the rules to your project
curl -o CLAUDE.md https://raw.githubusercontent.com/usagineko7865-debug/deslop/main/RULES.md
```

Or just copy [`RULES.md`](RULES.md) into your repo as `CLAUDE.md` (Claude Code) or `.cursorrules` (Cursor). Then tell your agent:

> *"Follow the de-slop rules. Pick a direction and state it."*

Reject the first output if it still hits a tell — and cite the number.

## The 12 tells it catches

1. The purple→blue gradient hero
2. Centered headline + two buttons + three cards in a row
3. Emoji as section headers or bullet icons
4. `rounded-2xl` everything, a shadow on every card
5. System font, no type scale
6. Fake-cheery copy ("Supercharge your workflow!")
7. Equal weight everywhere, no focal point
8. Glassmorphism + neon glow as the whole identity
9. A rainbow of accent colors
10. Over-rounded pill buttons with gradient fills
11. Center-aligned body text
12. Animations on everything

Each one ships with the rule that replaces it. [Read the full file →](RULES.md) · [The field guide: why AI sites look the same →](https://usagineko7865-debug.github.io/deslop/guide.html)

## Is my UI already slop?

Paste your code into the **[Slop Scorer](https://usagineko7865-debug.github.io/deslop/scorer.html)** — it scores your UI 0–100 and tells you exactly which tells to fix. Runs entirely in your browser, then hands you a card to share.

![Slop Scorer result card](slop-card.png)

**[Score your UI →](https://usagineko7865-debug.github.io/deslop/scorer.html)**

## Is my *writing* already slop?

The same problem hits text. Paste an email, post, or docs into the **[Writing Slop Scorer](https://usagineko7865-debug.github.io/deslop/writing-scorer.html)** (beta) — it flags the writing tells (*delve*, *not just X but Y*, em-dash overuse, hype verbs, "in today's fast-paced world") and scores you 0–100. Also fully in-browser.

De-Slop is growing from UI into every place AI leaves a tell — writing now, images and video next. See the field guides: [why AI sites look the same](https://usagineko7865-debug.github.io/deslop/guide.html) · [how to spot AI images & video](https://usagineko7865-debug.github.io/deslop/ai-media-tells.html).

## Free vs Pro

| | Free core | Pro pack — *coming soon* |
|---|---|---|
| The rules file | ✓ | ✓ |
| The 12 tells + fixes | ✓ | ✓ |
| Slop Scorer | ✓ | ✓ |
| Framework rule files (Next · Tailwind · shadcn · SwiftUI) | | ✓ |
| Ready-to-paste components built to the rules | | ✓ |
| Six finished directions | | ✓ |
| A prompt that audits any page for slop | | ✓ |

## Roadmap

A **slop check** for CI that flags AI-default UI in your pull requests. [Star the repo](https://github.com/usagineko7865-debug/deslop) to follow along.

## License

MIT. Use it anywhere, including commercially.

---

<div align="center">
Built by <a href="https://x.com/pgpg399">@pgpg399</a> · どんぐりラボ
</div>
