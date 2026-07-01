<p align="center">
  <img src="assets/banner.svg" alt="ASPECT — the window is the controller" width="100%">
</p>

<p align="center">
  <a href="https://aspect-lovat.vercel.app"><img alt="Live demo" src="https://img.shields.io/badge/play-live_demo-E5240E?style=flat-square"></a>
  <img alt="License" src="https://img.shields.io/badge/license-MIT-0A0A0A?style=flat-square">
  <img alt="Dependencies" src="https://img.shields.io/badge/dependencies-0-0A0A0A?style=flat-square">
  <img alt="Single file" src="https://img.shields.io/badge/build-none_·_single_file-0A0A0A?style=flat-square">
</p>

# Aspect

**The browser window is the controller.** No keys, no buttons — you play by *reshaping the window*.

Reshaping the viewport tilts gravity inside a Swiss-typographic box. A square window sits perfectly
level; make it **wide and short** and the floor tilts **right**; **tall and narrow** and it tilts
**left**. Read the shape, roll the pieces into the goal — and do it with as little reshaping as you can.

The title screen teaches it with zero text: the letters of **ASPECT** are themselves physics bodies,
so the moment you resize the window they tip and slide. The window *is* the level.

<p align="center">
  <img src="assets/how-it-works.svg" alt="Square sits level; wide tilts right; tall tilts left" width="100%">
</p>

## Play

▶ **[aspect-lovat.vercel.app](https://aspect-lovat.vercel.app)** — or clone and open `index.html`. That's it.

## How it works

- **Reshape → tilt.** The window's aspect ratio maps to a gravity angle, log-symmetric about 1:1 (so a square is always dead level). Each level sets its own sensitivity.
- **Land it.** Guide the target(s) into the red goal and hold briefly to lock it in.
- **Be economical.** Fewer total reshapes earns more stars (3 / 2 / 1).
- **Mind the spikes.** Touching a hazard resets the level.
- **Two input modes, auto-selected:** *window* (desktop — drag the real window edges) and *frame* (touch / fullscreen — drag an on-screen frame), so it works everywhere.
- `ESC` / **MENU** = pause, level select, sound + music toggles. `R` = reset level.

A run of escalating, hand-tuned rounds — from a single tilt, through ramps, slaloms and cargo, to
hazards and multi-body puzzles — building to the **ASPECT** finale.

## Under the hood

- **One self-contained `index.html`.** Inline CSS + a vanilla-JS IIFE. No frameworks, no bundler, no dependencies, no build step.
- **A small custom 2D rigid-body engine** — circles + convex polygons + moving walls, **SAT** collision with clipped contact manifolds, a **sequential-impulse** solver with Baumgarte position correction, friction and restitution — in a few hundred lines.
- Everything renders on a single `<canvas>`; the field is drawn rotated to match the live tilt.
- **Sound is synthesized at runtime** with the WebAudio API — the reshape groan, collision thuds, rolling, win chord and UI blips are all oscillators + noise + envelopes. No audio files.
- Honors `prefers-reduced-motion`; progress + best scores persist in `localStorage`. The only remote request is one optional web font (Archivo), with a system-grotesque fallback.

## Deploy

It's a static site — deploy the folder as-is to any static host (or GitHub Pages). Vercel: no
framework preset, no build command, output = the directory.

## License

MIT © RARcodes
