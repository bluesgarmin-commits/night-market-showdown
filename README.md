# Night Market Showdown — Roguelike Card Duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/bluesgarmin-commits/night-market-showdown/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/bluesgarmin-commits/night-market-showdown/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

A complete, original card game in one self-contained `game/index.html`
(no library, no build step, no network request; a desktop browser loads it
offline, keyboard + mouse).

You run a night-market food stall. Every night a rival stall challenges you
across the table — **both hands are face up**, and the rival's plan
(incoming damage / block) is shown, so you read its cards and counter them:

- 🍢 **Dish cards** win customers and cut the rival's ❤️ reputation (life).
- 🛡️ **Guard cards** give block points that absorb the rival's attacks.
- 🌶️ **Ingredient cards** buff your next dish; 📣 **hype cards** draw cards
  and gain energy (blue circle = energy cost, refilled to 3 each round).
- Win a night → **draft 1 of 3 cards** into your deck (roguelike growth);
  every second night also draft a permanent **relic**.
- Survive **7 nights** (the last rival is the Food Critic) to win;
  reputation at 0 closes your stall.

Four languages — English / 日本語 / 한국어 / 繁體中文 — default English,
with a hand-holding tutorial on the first run. Every number on a card
carries its unit and effect in plain words.

## Play locally

Open `game/index.html` in a desktop browser, or serve the folder:

    python3 -m http.server 8000
    # then open http://localhost:8000/game/

Keys: `1`–`9` play a card, `Space`/`Enter` ends the turn.
Screenshot states: `?shot=title|table|win|loss&seed=7`.
Balance self-test (greedy bot, 50 runs): `node selftest.cjs game/index.html`
— 22/50 full-run wins, losses mostly on nights 6–7.

## Entry layout (make.fun best-card-game)

- `game/index.html` — the whole game.
- `screenshots/` — 3–4 real renders (table / title / win / loss).
- `main.ts` + `vendor/makefun-game.ts` — hand-in program from the kit
  (copies `game/` + `screenshots/` to `/output`, writes `dossier.json`).
- `LICENSE` — MIT.
