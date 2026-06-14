# SOLSTICE — A Game of Light & Time

**Play now:** [https://longphanquangminh.github.io/SOLSTICE-jump/](https://longphanquangminh.github.io/SOLSTICE-jump/)

A browser-based 2D puzzle-platformer built for the **[DEV June Solstice Game Jam 2026](https://dev.to/challenges/june-2026-solstice)**. You are the **Sunkeeper**. On the longest day of the year, time has stalled between day and night. Use **SHIFT TIME** (Day ↔ Night) to reshape the world, collect sun motes, and light the **Solstice Shrines** to restore the cycle.

## Demo

[![Watch SOLSTICE gameplay on YouTube](https://img.youtube.com/vi/u7lJvqdN9Y8/maxresdefault.jpg)](https://www.youtube.com/watch?v=u7lJvqdN9Y8)

▶ **[YouTube — SOLSTICE gameplay](https://www.youtube.com/watch?v=u7lJvqdN9Y8)**

Original video file in the repo: [`jump.wmv`](jump.wmv)

## How to Play

Press **SHIFT** to flip time — the physical world changes with the light/dark phase:

| Tile | Day | Night |
|------|-----|-------|
| `S` Sun-block | Solid | Vanishes |
| `M` Moon-block | Invisible / not standable | Solid (hidden stairs — SHIFT to reveal) |
| `W` Water / Ice | Deadly water | Walkable ice |
| `#` Stone | Solid in both phases | Solid in both phases |
| `^` Spikes | Always deadly | Always deadly |
| `o` Sun mote | Collectible | Collectible |
| `E` Solstice Shrine | Level exit | Level exit |

Motes demand skill: a 2-tile jump, a staircase climb, or a SHIFT-to-reveal moon-stair. The game denies a shift that would trap you inside a block — you can always shift back.

## Controls

| Key | Action |
|-----|--------|
| `←` / `→` or `A` / `D` | Move |
| `Space` / `W` / `↑` | Jump (hold for higher jump) |
| `Shift` / `J` / `F` | Shift time Day ↔ Night |
| `Enter` | Start / continue |
| `E` | Endless Mode (from title screen) |
| `R` | Restart current level |
| `M` | Mute / unmute |
| `Esc` | Return to title |

> Click the game canvas once if keys don't respond (the canvas needs focus).

## Game Modes

### Campaign — 5 levels

1. **I · First Light** — learn SHIFT and the moon-bridge  
2. **II · Meltwater** — deadly water by day, frozen ice by night  
3. **III · Twilight Rhythm** — alternating sun-stone and moon-stone  
4. **IV · Frostfall** — every mechanic combined  
5. **V · The Longest Day** — the finale; light the great Shrine  

Beating the campaign unlocks **Endless Solstice**.

### Endless Mode

After the campaign (or press `E` on the title screen), the game generates new realms in priority order:

1. **Google Gemini AI** — if enabled with an API key (optional)  
2. **Built-in realm pool** — 8 verified, solvable sample levels  
3. **Random reuse** — safe fallback; you never get stuck on a loading screen  

Every AI/sample level passes a **reachability validator** (BFS) before play — the Shrine must be reachable; unreachable motes are stripped.

### Gemini AI (optional)

Tap the **✦ AI** button (top-left) to enter a Gemini API key (stored locally in your browser), pick a model, and enable generation. No key? Endless Mode still runs forever on the built-in pool.

## Tech

- Single self-contained file: [`index.html`](index.html) — Canvas 2D, no external assets  
- Fixed-timestep physics (120 Hz), coyote time + jump buffer  
- Tile-based levels with auto-padded rows  
- WebAudio synth SFX  
- Level validator + greedy bot verify solvability  
- Gemini REST client (`generateContent`, timeout, schema validation)

## Run Locally

```bash
# Open directly
start index.html          # Windows
open index.html           # macOS
xdg-open index.html       # Linux

# Or serve statically (recommended)
npx serve .
# Visit http://localhost:3000
```

## Deploy on GitHub Pages

Repo: [longphanquangminh/SOLSTICE-jump](https://github.com/longphanquangminh/SOLSTICE-jump)

1. Push the repo (at minimum `index.html`; include `jump.wmv` if you want a direct download link).  
2. Go to **Settings → Pages**.  
3. **Build and deployment → Source:** Deploy from a branch.  
4. **Branch:** `main` (or `master`) / folder **`/ (root)`**.  
5. Save — after a minute or two the site goes live at:

   **https://longphanquangminh.github.io/SOLSTICE-jump/**

No build step required. `index.html` at the repo root is enough.

## Repo Structure

```
SOLSTICE-jump/
├── index.html      # The entire game (HTML + CSS + JS)
├── jump.wmv        # Gameplay demo video
├── README.md
└── working-doc.md  # Internal dev notes
```

## License

Game jam entry — see the repo for license details if added.

---

*Built for DEV June Solstice Game Jam 2026 — theme: light, darkness, and the turning of time.*
