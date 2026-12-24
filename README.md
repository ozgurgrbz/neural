# NEURAL: AI Build Battle

A browser card game where you race an AI opponent to assemble a complete AI system while disrupting theirs.

**[Play NEURAL](https://ozgurgrbz.github.io/neural/)**

## Screenshots
*Game states staged for illustration.*

![Game board](screenshots/board.png)
![Card details](screenshots/card-details.png)
![Victory screen](screenshots/victory.png)

## How to play
1. Each turn you take 2 actions: draw, build or attack. Then press **End Turn**.
2. **Build** cards go in the slot with the matching suit: Foundation ♠, Intelligence ♥, Deployment ♦, Alignment ♣. A stronger card can replace a weaker one.
3. Fill all four slots and reach **16 Power**, then survive your opponent's next turn.
4. Or hold all four Kings in your slots to win instantly.
5. When attacked, you may play a defense card, spend 2 tokens or take the hit.
6. With 9 cards, select one and press Draw to swap it.

Some card pairs form combos with bonuses. Breakthrough adds +2 Power to one card.

## Features
54 cards with short AI definitions, computer opponent, tutorial, sound, restart, win/loss record and phone layout.

## How it works
Everything is in `index.html` (HTML, CSS, JavaScript; no build step).

| Part | Where |
|---|---|
| Cards and combos | `CARDS` and `COMBOS` arrays |
| Game state | the `G` object: deck, hands, slots, tokens, turn |
| Turns | `doAction`, `endTurnSwitch`, `doAITurn` |
| Attack and defense | `resolveAttack` |
| Scoring and winning | `getPowerScore`, `checkWin`, `checkFinalWin` |
| Interface | `renderAll` redraws the board from `G` |

The win/loss record is stored in your browser.

## Run locally
Download the repository and open `index.html`.

## Ideas for later
Two-player mode, smarter AI, difficulty levels.

© 2026 Ozgur Gurbuz. All rights reserved.
