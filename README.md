# Orbit Courier · The Vesper Run

**A one-button orbital mail game about timing, momentum, and keeping the route alive.**

Built by [Daniel Dornelles Avramidis](https://github.com/danielzoa), an independent developer from Brazil.

[How to play](#how-to-play) · [Run locally](#run-locally) · [Code map](#code-map) · [Contributing](CONTRIBUTING.md) · [Português](#em-português)

![The Vesper Post introduction with the illustrated stamp and play button](docs/vesper-introduction.webp)

## The idea

Deliver mail around Vesper with a single action: tap at the right moment to dock and reverse direction. A narrow timing window turns a small control scheme into a game of rhythm and precision.

The home page introduces the route and links to [the flight deck](play.html). The game lives in one `play.html`: HTML Canvas rendering, vanilla JavaScript, an embedded planet image, and synthesized Web Audio. There is no package installation or build step.

## How to play

| Action | Control |
|---|---|
| Launch, deliver, or retry | Tap, left click, Space, Enter, or Arrow Up |

1. Launch a run.
2. Trigger a delivery while the courier is inside the mint docking arc.
3. Aim for the gold center to build a perfect-delivery combo.
4. Each action reverses direction. Successful deliveries increase the pace.
5. Protect your three hull points: missed docks and expired debris timers cause damage.

Your best score is stored in this browser when local storage is available. Sound starts after the first interaction.

## Run locally

Clone the repository and open `index.html` in a modern browser:

```bash
git clone https://github.com/danielzoa/orbit-courier.git
cd orbit-courier
```

For a consistent local origin, optionally serve the folder with Python 3:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/ for the introduction or http://127.0.0.1:8000/play.html to launch directly. The game uses a portrait 480 × 800 canvas scaled to the viewport.

## Code map

| Location in `play.html` | Responsibility |
|---|---|
| HTML and CSS | Portrait stage, focus target, canvas, and live status text |
| `act()` | Input, delivery timing, direction changes, scoring |
| `tick(dt)` | Movement, debris timer, trail, and particles |
| `draw()` | Flight deck, planet, docking arc, and results |
| `tone()` | Synthesized sound effects |
| `localStorage` | Best score under `orbitCourierV4` |

## Current scope

The repository contains the playable game source. It does not require accounts or API keys. Local best scores do not provide a shared leaderboard.

The stage includes keyboard controls and live status text; the visual Canvas gameplay still needs broader accessibility testing. Device compatibility and playability should be checked on actual browsers before claiming support.

## Next improvements

- Add real gameplay screenshots and a short capture.
- Record a browser/device playtest matrix.
- Improve accessibility based on playtesting.
- Document releases and asset provenance.
- Choose and publish a license with the author's approval.

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md) for a short playtest checklist and change guidelines.

No project license file is currently included. Public source visibility does not itself grant an open-source license.

## Em português

Orbit Courier é um jogo de entregas orbitais controlado por um único botão. Toque no arco verde para entregar e inverter a direção; acerte o centro dourado para aumentar o combo. O recorde fica salvo no navegador.

Abra `index.html` para conhecer o jogo e toque em **Jogar agora** para abrir a partida. Para entrar direto no painel de voo, abra `play.html`. O projeto reúne desenho em Canvas, controles por toque e teclado, efeitos sonoros e pontuação em um único arquivo.
