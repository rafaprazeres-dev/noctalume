# Noctalume — The Glowing Forest

A 2D platformer about three siblings who carry their own light. Play it in your browser, in English or Portuguese.

![Rootwood Grove](docs/media/level-rootwood.webp)

**Play:** https://www.rafaelprazeres.com/lab/noctalume/game/
**Case study:** https://www.rafaelprazeres.com/lab/noctalume/

## About the project

I designed and directed Noctalume: references, characters, levels, interface and game feel.
Claude, by Anthropic, wrote all of the code, drew the art in code and composed the music in code.
The whole game is one HTML file with no dependencies. Graphics are drawn on a canvas and the music is generated live with the Web Audio API.

- 3 chapters, 13 levels and 3 bosses
- Longer levels with two checkpoints, cracked walls that hide a Star Seed in every level, and high alcoves only Nox or Faísca can reach
- Chapter 3 adds spitting plants, diving bats, spiked shell beetles and a dark level where you light lanterns to see
- 3 playable heroes: Pipo, Nox and Faísca, each with their own power
- The Backpack: 7 items with a live preview on the hero
- A short story with dialogue between levels
- Fullscreen touch controls on phones, keyboard on desktop
- English and Portuguese
- Controller support, a pause menu and settings (music and effects volume, language, fullscreen, vibration, assist mode)
- Installable on a phone and playable offline

| | |
|---|---|
| ![Ash Trail](docs/media/level-ash-trail.webp) | ![The Blight Mother](docs/media/boss-blight-mother.webp) |
| ![Lightless Wood](docs/media/level-lightless-wood.webp) | ![The Shadow Herald](docs/media/boss-shadow-herald.webp) |
| ![The Backpack](docs/media/backpack.webp) | ![Choose your hero](docs/media/hero-select.webp) |

## Controls

| Action | Keyboard | Phone |
|---|---|---|
| Move | ← → or A / D (hold to run) | ← → buttons, slide between them |
| Jump | Space or ↑ | Jump |
| Attack | X or K | Attack |
| Power | C or J | Power |
| Pause (settings, back to map) | Esc or P | |
| Music / language / fullscreen | M / L / F | Buttons above the game |

Game controllers (Xbox, PlayStation, Steam Deck) work too: A jumps, B attacks, Y uses the power, triggers or bumpers run, Start pauses. Button hints switch to controller glyphs while a controller is in use.

## Run it locally

Open `index.html` in a browser. To test the installable version, serve the folder over HTTP:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Files

- `index.html`: the whole game
- `manifest.webmanifest`, `sw.js`, `icons/`: the installable app and offline support
- `fonts/`: Fredoka, Marcellus and Quicksand (SIL Open Font License, see `fonts/LICENSE-*.txt`)

## Credits

Design and direction by [Rafael Prazeres](https://www.rafaelprazeres.com). Code, art and music by Claude.

## License

All rights reserved. You can read the code and play the game, but please ask before reusing any of it. See [LICENSE](LICENSE). The fonts are under the SIL Open Font License.
