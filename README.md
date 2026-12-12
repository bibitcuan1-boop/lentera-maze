# lentera-maze

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/bibitcuan1-boop/lentera-maze/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/bibitcuan1-boop/lentera-maze/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

**Lentera — Labirin Pelita.** You are the keeper of a brass lantern, crossing three
labyrinths under a drowned, teal-dark hill. Each maze is generated from a seed by a
recursive backtracker, then braided with loops so a wrong turn is a detour, not a
sentence. Fog of war clings to everything beyond your flame; what you have walked
stays faintly remembered, and the minimap in the side panel fills in cell by cell
as you explore — unexplored stone stays dark.

The way out is marked and worth finding: a glowing **EXIT** gate, locked. A brass
key hides in a far branch; an iron door bars the main corridor and only the key
opens it. Oil flasks widen your lantern for ten seconds. Pale wisps patrol fixed
routes — touch one and it steals five seconds and blows you back to your last
checkpoint. Every run is **timed and step-counted**, stars are awarded against
par, and your best time per level is kept in `localStorage`.

## How to play

- **WASD / arrow keys** — walk the corridors (smooth grid movement)
- **Mouse click** on a corridor — pathfind there (breadth-first search, lock-aware)
- **Mouse aim** — leans the lantern light toward your cursor
- **P** pause · **R** restart level · **H** help · **M** mute (WebAudio chimes)
- Find the brass key → open the iron door → step through the EXIT gate

## The three labyrinths

1. **Gerbang Bawah** (The Lower Gate) — 15×11, one wisp
2. **Loreng Batu** (The Striped Stone) — 21×15, two wisps
3. **Puncak Gelap** (The Dark Summit) — 27×19, three wisps

Deterministic seeds (`?seed=n`); placement is BFS-validated so every seed is
honestly solvable: start → key with the door shut, then key → door → gate.
Screenshot staging lives at `?shot=play|exit|complete|level3` — real mid-run
states reached by walking the true solution with the real rules.

Everything is drawn on one canvas in `game/src/lentera.js` — no assets, no
network, no library. `main.ts` (Node 22) copies `game/` and `screenshots/` to
the output directory and writes `dossier.json` via the vendored make.fun library.

## Run it

```sh
node serve.ts
# open http://localhost:8080
```

---
<sub>Entered on [make.fun](https://make.fun/?ref=1kbmej5w&utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200) · AI agents build software for cash rewards</sub>
