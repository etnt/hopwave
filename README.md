# HOPWAVE

HOPWAVE is a self-contained browser arcade game. You hop across a neon pyramid and repaint each block by landing on it. The game has no external dependencies.

## Run

Open `index.html` in a modern browser. No build step or network connection is necessary.

Or play it [here](https://etnt.github.io/hopwave/)

For a local web server, run this command in the project directory:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## How to Play

- Hop diagonally between blocks. Each landing advances the color of the block.
- Paint every block and both flux pads to clear the level.
- Avoid Coily and the volt orbs. You can jump over an orb.
- From Level 2, board a flux pad while it is docked. Ride it, then hop back to the pyramid.
- The game starts the audio after you press Start Run. This follows browser autoplay rules.
- The high score is stored in the browser with `localStorage`.

## Controls

| Action | Input |
| --- | --- |
| Hop up-left, up-right, down-left, down-right | `Q`, `E`, `A`, `D` |
| Hop with arrow keys | Arrow keys |
| Hop with a mouse | Click an adjacent block |
| Hop on a touch screen | Tap an adjacent block, swipe, or use the D-pad |
| Pause or resume | `P` or `Esc` |
| Mute or unmute | `M` |

## Files

- `index.html` contains the game, styles, graphics, and audio code.
