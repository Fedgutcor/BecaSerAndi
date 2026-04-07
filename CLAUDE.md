# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the project

No build step or dependencies. Open `index.html` directly in a browser:

```bash
open index.html
# or serve locally:
python3 -m http.server
```

## Architecture

This is a single-page vanilla web animation — no frameworks, no bundler, no npm.

**Three files, three responsibilities:**

- [index.html](index.html) — static HTML structure with three milestone `div`s (`#m1`, `#m2`, `#m3`) and a `#character` element inside `#road`. Button calls `startJourney()` directly via `onclick`.
- [style.css](style.css) — CSS variables-free but uses `@keyframes` for `bounce`, `spin`, and `fall` (confetti). The `#character` moves via `left` transitions; milestone activation uses `.active` class toggling opacity and scale.
- [script.js](script.js) — Promise-based animation sequencer. `startJourney()` is `async`, using `moveTo(index)` (returns a Promise that resolves after 1800ms) and `pause(ms)` helpers. Character position is calculated as a percentage of `#road`'s pixel width (`stops` array × `offsetWidth`). Confetti pieces are created and removed dynamically via `animationend`.

**Key design pattern:** CSS transitions drive the visual motion; JS Promises synchronize the sequence by waiting fixed durations that match the transition lengths.

## Extending the project

The README lists open challenges: Web Audio API sounds, `localStorage` progress, mini-quizzes per stage, replacing the emoji character with a CSS sprite, and deploying to GitHub Pages.
