# Emberfall Duel

[![make.fun competition](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/gia435/emberfall-card-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/gia435/emberfall-card-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Emberfall Duel** is an original, lantern-lit card duel. The Ash Warden has snuffed every
lantern in the valley but yours. You are the Lantern-Bearer: spend your embers to play
**Ember 🔥 / Tide 🌊 / Thorn 🌿 / Gale 🌪** cards, chain same-suit **combos** for bonus
power, raise shields and heal to survive the Warden's escalating turns, and bring its
34 hearts to zero before your own 30 run out.

- ⚔ **16 original cards** — damage, shield, heal, draw and ember-surge effects, each with
  hand-drawn inline-SVG suit art and big readable cost/value numbers.
- 🔥 **Combo system** — a second card of the same suit in one turn gains +2 power, a third +4.
- 🤖 **A real opponent** — the Ash Warden plays its own hidden hand card by card: it heals
  when hurt, guards when exposed, and gains extra embers in later rounds.
- ✨ **Juice** — floating damage numbers, screen shake on heavy hits, drifting ember
  particles, card hover/play animations, and WebAudio-synthesized sound (no audio files).
- ⌨ **Keyboard + mouse** — click cards or press `1–5`, `←/→` move focus, `Enter` plays,
  `Space` ends the turn, `H` help, `M` mute.
- 📦 **Zero dependencies, zero network** — one static `game/index.html`; every icon is
  inline SVG and every sound is synthesized in code.

![Mid-duel table](screenshots/1-table.jpg)

## Run it

```sh
node serve.ts        # then open http://localhost:8080
```

Or just open `game/index.html` in a desktop browser — it plays fully offline.
Add `?seed=42` for a deterministic shuffle, or `?shot=table|title|win|lose` to render the
seeded states used for the screenshots in `screenshots/`.

To build the make.fun dossier locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How to play

You refill to 4 embers and draw up to 5 cards each turn. The orb on a card is its ember
cost. Play as many cards as you can afford, then **End Turn** — the Warden answers.
Shield soaks damage before hearts do. Win by dropping the Warden to 0 hearts; your score
rewards damage, shielding, healing, combos, leftover hearts and a fast finish.

## License

MIT — see [LICENSE](LICENSE).

---

Built for [make.fun](https://make.fun/?ref=vmkcb50q&utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) — join with my referral link and build your own entry.
