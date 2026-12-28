# Simon Says Game

A browser-based Simon Says memory game built with HTML, CSS, and vanilla JavaScript — watch the flashing sequence, then repeat it from memory as it grows each level.

**Live demo:** https://muhammadhilal072.github.io/Simon-Says-Game/

## Overview

The game shows four colored pads (red, yellow, green, and purple). Pressing any key starts the game at Level 1: one pad flashes, and the player clicks it. Each new level adds one more random color to the sequence, and the player must repeat the whole sequence in order. One wrong click ends the game, shows the level reached as the score, and pressing any key starts again.

## Features

- Four clickable colored pads with flash animations for both the game's cue and the player's click
- Level system — the sequence grows by one color every level, so difficulty increases as you play
- Live level display in the page heading
- Game-over detection with a red background flash and the level reached shown as the score
- Instant restart by pressing any key after game over
- No dependencies, build step, or installation required

## How to Play

1. Press any key on your keyboard to start the game.
2. Watch which pad flashes.
3. Click the pad(s) to repeat the full sequence in order.
4. Each level adds one new color to the sequence — keep repeating the whole sequence correctly to advance.
5. Click the wrong pad and the game ends, showing your score. Press any key to play again.

## Tech Stack

| Technology | Used for |
| --- | --- |
| HTML5 | Page structure (`index.html`) |
| CSS3 | Pad layout, colors, and flash animations (`style.css`) |
| JavaScript (vanilla) | Game logic: sequence generation, input checking, levels, and reset (`app.js`) |
| GitHub Pages | Hosting for the live demo |

## Project Structure

```text
Simon-Says-Game/
├── index.html   # Page markup: heading and the four colored pads
├── style.css    # Layout, pad colors, and flash styles
└── app.js       # Game logic: start, levels, sequence checking, game over
```

## Prerequisites

- A modern web browser (Chrome, Edge, Firefox, etc.)
- A physical keyboard — the game starts and restarts on a key press

## Getting Started

No installation or build step is needed.

**Option 1 — Play online:** open the [live demo](https://muhammadhilal072.github.io/Simon-Says-Game/).

**Option 2 — Run locally:**

1. Clone or download this repository.
2. Open `index.html` in your browser.
3. Press any key to start playing.

## Notes & Limitations

- This is a small practice project built while learning DOM manipulation and event handling in JavaScript.
- The game starts/restarts only via a keyboard key press, so it is not yet playable on touch-only devices.
- There is no sound, and the score is not saved between sessions.
- Known issue: the random color selection in `app.js` currently draws from the first three pads only, so the purple pad is clickable but is never chosen as part of the game's sequence.

## Future Improvements

- Fix the random selection so all four pads can appear in the sequence
- Add a start button so the game works on touch devices
- Add sound effects for each pad
- Save and display a best score using `localStorage`
- Make the pad layout responsive for small screens

## Author

**Muhammad Hilal**

- GitHub: https://github.com/MuhammadHilal072
- LinkedIn: https://www.linkedin.com/in/muhammad-hilal-376197359/
