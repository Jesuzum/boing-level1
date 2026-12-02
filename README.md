# BOING!

The digital version of my Activity 02 paper level (`paperDesign.png`), built with **Phaser 3**.
One mechanic: **jump** (Level 2 adds a bounce pad — still one action, launched automatically by
landing on it). No text during the levels; the design teaches the player.

Two levels: **Level 1** is the original Activity 03 prototype, tuned after a digital playtest.
**Level 2** is new for Activity 04 — it answers the playtest's "too short" and "uneven pace"
findings by spreading the challenge across a second level built around the bounce pad.

**Controls:** `←` `→` (or `A` `D`) move · `SPACE` (or `↑` / `W`) jump · `R` restart from the last checkpoint.

## How to run

- **Online:** open the GitHub Pages link (see the repo's About section).
- **Locally:** double-click `index.html`. Nothing to install, and it works offline (Phaser is in `lib/`).

## Where to edit

| What | File | Where |
|---|---|---|
| A level's map | `level.js` | `LEVEL_MAP_1` / `LEVEL_MAP_2`: one character = one 32px tile, legend at the top of the file |
| Section ranges / sky colours | `level.js` | `SECTIONS_1` / `SECTIONS_2` |
| Which levels exist, and in what order | `level.js` | `LEVELS` array at the bottom — add a `{map, sections, title}` entry for a third level |
| Gravity, jump strength, speed, coyote time, camera, bounce pad power… | `game.js` | constants block at the very top |

Save the file and reload the browser to see the change.

### Live-change examples (for the presentation)
- Higher jump: `JUMP_VELOCITY = 700` → `820` in `game.js`.
- Moon gravity: `GRAVITY = 1500` → `700`.
- Stronger bounce pad: `BOUNCE_PAD_VELOCITY = 1000` → `1300`.
- Move a bat: in `level.js` move a `b` to another column on the same row.
- Add spikes: replace a `.` on the row just above the ground with `^`.

### Useful URLs
- `index.html?level=2`: jump straight to Level 2 (skips Level 1 and the title screen's "Level 1" label).
- `index.html?start=2`: start at the 1st checkpoint of the current level; `?start=3` for the 2nd.
- `index.html?view=all`, `?view=1`, `?view=2`, `?view=3`: frozen view of the whole level or one section (used for screenshots) — combine with `&level=2` for Level 2's sections.
- `index.html?debug`: show hitboxes.

## Files
```
index.html        page that loads everything
level.js          THE LEVELS (text maps + sections + the LEVELS list)
game.js           game logic; physics constants at the top
lib/phaser.min.js Phaser 3.80.1 (local copy)
screenshots/      overview + one close-up per section, both levels
docs/             design rationale, playtest notes, Activity 04 analysis
paperDesign.png   the Activity 02 paper prototype
```
