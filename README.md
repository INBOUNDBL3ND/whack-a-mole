# Whack A Mole — Browser Game

Kid-friendly whack-a-mole game built for whackamolestl.com (mole removal, St. Louis).
Marketing tie-in: the Game Over screen promotes the business with a link to the website.

## What it is
- One self-contained file: `index.html` (no build step, no dependencies, all art embedded)
- Mobile-first, works on desktop too
- 12-level campaign in 3 worlds, boss fight every 4th level
- Beginner and Expert modes

## How to edit (things you might want to change)
Open `index.html` and search for these:

- `https://whackamolestl.com` — the Visit Whack A Mole button link on the Game Over screen
- `const MODES` — difficulty knobs (time multiplier, targets, boss HP for Beginner/Expert)
- `const LEVELS` — every level: name, description, time, target score, mole mix, speed,
  background (bg: 0-9), color filter/tint, and hole layout
- `const LAYOUTS` — hole positions per layout (percent coordinates)
- Mole scoring — search `c.hp =` (hits per mole type) and `score+=` (points)

## Scoring (current)
- Regular mole: 1 bop, 10 pts
- Red (tough) mole: 2 bops, 15 pts
- Golden mole: 3 bops, 20 pts
- The Foreman (boss): 20 pts per bop; HP scales by mode and level

## Deploying
Netlify serves this as a static site. Root directory, no build command,
publish directory: `.` — every push to main auto-deploys.
