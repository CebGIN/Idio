# Idio

**Idio** is a memory card-matching game built with vanilla HTML, CSS and JavaScript. Flip cards to find all matching emoji pairs in as few moves and as little time as possible.

**Live demo:** https://idio-five.vercel.app

## How to play

1. Enter your name and choose a difficulty:
   - **Easy** — 4×4 board (8 pairs)
   - **Intermediate** — 6×6 board (18 pairs)
   - **Hard** — 8×8 board (32 pairs)
2. Click a card to flip it. Two cards are revealed per move.
3. If both cards show the same emoji they stay face up.
4. If they differ, an error message appears and the board locks briefly (~1.2 s) before both cards flip back.
5. Clear the board to open the victory dialog with your move count and time. **Reiniciar** returns to the start menu; **Jugar de Nuevo** resets the game.

The HUD shows the player name, move count and an `MM:SS` timer. Interface labels are in Spanish.

> Note: the leaderboard shown on the start screen is static sample data; scores are not persisted yet.

## Stack

- HTML5, CSS3 and vanilla JavaScript, no dependencies and no build step.
- CSS Grid board whose column count is derived from the chosen difficulty.
- Emoji card set, pair shuffling, timer and game state live in `script.js`.

## Run locally

Open `index.html` directly, or serve the folder and visit http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Structure

```text
Idio/
├── index.html   # Setup screen, game screen, error message and victory modal
├── style.css    # Layout, card flip styling and responsive board
└── script.js    # Game state, card matching, timer and modal logic
```
