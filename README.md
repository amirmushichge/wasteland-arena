# Wasteland Arena

A Quake III–style isometric arena shooter, reskinned in early-Y2K Fallout aesthetics.
Single HTML file. Zero dependencies. Runs in any browser.

**[▶ Play it live](#)** *(update this link once GitHub Pages is enabled)*

![screenshot](#) *(add a screenshot or the screencast GIF here)*

---

## What this is

One-vs-one arena combat against an AI bot. Rocket launcher only, unlimited ammo.
First to 5 frags wins. Built as an experiment in how far a single HTML file —
canvas rendering, WebAudio, no libraries — can go toward Quake-grade combat feel
wrapped in a ROBCO-terminal / Pip-Boy visual language.

**Stack:** vanilla JavaScript, Canvas 2D, WebAudio API. No build step, no npm,
no frameworks. Open `index.html` and it runs.

## Features

- Isometric arena with a Quake III–style sunken lava pit and bridge crossing
- Jump (spacebar) with reduced air control — rocket jumping works
- Splash damage with knockback, self-damage scaling, and a full armor system
- Yellow Armor (+50, absorbs 66% of damage) and Quad Damage (x3 for 10s) pickups
  on timed respawns
- An AI opponent that strafes, dodges incoming rockets, leads its shots,
  and prioritizes pickups based on its own HP/armor state
- Kill streak announcer, hitmarkers, floating damage numbers, gibs, dynamic
  rocket lighting, CRT scanline overlay that pulses with combat
- Fully synthesized audio (explosions, pickups, taunts) — no audio files

## Controls

| Input | Action |
|---|---|
| `W A S D` | Move |
| `Mouse` | Aim |
| `Left Click` | Fire rocket |
| `Space` | Jump |
| `R` | Restart (after a match ends) |

## Running locally

Just open `index.html` in a browser. No server required.

For GitHub Pages: enable Pages in repo settings (source: `main`, root),
and it's playable at `https://<username>.github.io/wasteland-arena/`.

## Design notes

The whole thing runs on a single `requestAnimationFrame` loop: iso projection,
depth-sorted draw calls, and a simple z-axis (jump height) layered on top of
2D grid movement. AI behavior is a reactive steering model — no pathfinding,
just vector blending (seek, strafe, dodge, retreat) recalculated every frame.

Built iteratively with Claude — from base mechanics through visual polish
(dynamic lighting, particle systems, HUD micro-animations) in a handful of
scoped batches rather than one long generation pass.

## License

MIT — do whatever you want with it.
