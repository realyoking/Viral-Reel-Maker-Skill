# Viral Reel Maker

**Make Reels, Shorts and TikToks people can't scroll past.**

A skill for AI agents (Muse, Claude, Codex and friends) that writes short-form video scripts as chained curiosity loops: every line answers the question the last line opened, and opens the next one. Viewers stay because there is always one exact thing they still need to know.

> **Author: Realyoking** · Version 1.0 · 2026-12-30
> GitHub: [Realyoking](https://github.com/Realyoking) · X: [@realyoking](https://x.com/realyoking) · Web: [realyoking.bond](https://realyoking.bond)

## The idea

Most short videos lose people in the gaps: a greeting, a recap, a feature list, a pause after the interesting part. This skill removes the gaps.

1. **Hook in 1–3 seconds** — a concrete oddity, not a topic announcement.
2. **Every line does two jobs** — it closes the last question and opens a new, more specific one.
3. **A loop ledger** — while drafting, each line is checked: what does it answer, what does it open? A line with an empty side gets rewritten or cut.
4. **Pacing by length** — roughly one loop turn every 3–6 seconds (15s ≈ 3 turns, 30s ≈ 5–7, 60s ≈ 10–14).
5. **Payoff + CTA** — the biggest loop closes last, at the size the hook promised, then one short call to action.

The open-and-close-loops framing comes from a retention tip by [@seo.bros](https://www.instagram.com/reel/Dgv6I7KR4gw/) on Instagram. The skill also keeps it honest: pay off every promise, never invent fake stakes, and never dress the technique up as science.

## Install

```bash
npx skills add Realyoking/Viral-Reel-Maker-Skill
```

Or clone it and drop the folder into your agent's skills directory:

```bash
git clone https://github.com/Realyoking/Viral-Reel-Maker-Skill.git
```

## Usage

Ask your agent for a short-form script and give it a topic. For example:

- "Make me a 30 second Reel script about my new game update."
- "Rewrite this Short so people don't scroll away in the first 3 seconds."
- "Turn this tutorial into a TikTok with a hook and a payoff."

You get back hook options, a line-by-line script with time windows, a loop note beside each line (what it closes, what it opens), the on-screen text for each line, and the payoff plus call to action.

Works for stories, tutorials and showcases, product and game demos, AI-generated videos, and two-person podcast clips.

## Files

- `SKILL.md` — the skill itself: method, pacing, on-screen support, format adaptations, honesty rules, audit checklist and a worked example.
- `skill.yaml` — skill metadata for Muse.
- `CHANGELOG.md` — version history.
- `LICENSE` — MIT.

## License

MIT © Realyoking
