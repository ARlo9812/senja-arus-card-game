# senja-arus-card-game

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/ARlo9812/senja-arus-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/ARlo9812/senja-arus-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**SENJA ARUS** — an original tide-flipping card duel, entry for the make.fun
bounty **“Make the best card game”** (`best-card-game-20261218-0000`).

Every card you play flips the tide. On **Arus Naik** (rising tide) the higher
card wins the trick; on **Arus Surut** (falling tide) the lower card wins — so
timing beats raw strength, and a humble 2 can sink a King.

## How to play

- **48 cards**, 4 suits (Ombak 🌊, Bara 🔥, Daun 🍃, Petir ⚡), values 1–12,
  each suit with a **power on every win**: Bara burns +2, Daun heals 2,
  Petir strikes +2, Ombak recharges your ⚓ anchor.
- **12 harbor rivals** in Campaign, from Kucing Dermaga to Ratu Pasang, the
  Tide Queen — **each with its own power** (Nine Lives, Coral Armor,
  Parrot Mimic, Moon Reader…); **3 modes** (Campaign, Quick Duel,
  Arus Ekstrem) and bronze/silver/gold medals.
- Win a campaign duel and **draft 1 of 3 relics from a pool of 18**
  (Lodestone Compass, Drowned Crown, Storm Bottle, Tide Oracle…) that
  stack for the rest of the run.
- The rival commits a card face-up; you answer from a hand of 5. Green
  **WINS NOW** tags show which of your cards beat it under the current
  tide, and a **3-step tide forecast** lets you plan two tricks ahead.
- Chain wins into a **combo streak** for bonus damage. The **trump suit
  counts +3** — a blessing on a rising tide, a curse on a falling one.
  In Arus Ekstrem the trump rotates every trick.
- **⚓ Anchor** (2 per duel) locks the tide so it does not flip; one free
  **redraw** per duel. Damage grows with the winning margin; first hull to
  zero sinks.
- Mouse, or keys **1–5** to play, **A** to anchor, **R** to redraw.

## Run it

Fully offline — no network requests, no external assets, no dependencies.
One HTML file is the whole game.

```sh
node main.ts        # builds out/ (game/ + screenshots/ + dossier.json + build-info.json)
# then open out/game/index.html (or game/index.html) in a desktop browser
```

## Files

- `main.ts` — Node 22 entrypoint; writes `out/` (incl. `dossier.json` via `buildDossier`)
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged
- `game/index.html` — the whole game: tide engine, 12 rivals, 3 modes, medals
- `screenshots/` — real renders captured from the running game
- `LICENSE` — MIT

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
