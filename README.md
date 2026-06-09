# 🧬 Zero-Knowledge Life — Conway's Game of Life, But It's a Cyber War

> 🕹️ **[Play it live →](https://nwfella.github.io/zero-knowledge-life/)**

A **Conway's Game of Life** variant where **Secure Nodes (green)** and **Viruses (red)** battle for dominance on a toroidal grid. Watch two cellular factions compete under B3/S23 rules — with a twist: cells can **mutate** and **convert** enemy territory when outnumbered.

## Features

- ⚔️ **Two-faction combat** — Secure Nodes vs. Viruses compete in the same grid
- 🧬 **Faction mutation** — Cells can flip allegiance when surrounded by 3+ enemy neighbors
- 🌀 **Toroidal (wrapping) grid** — No edges, no escape
- 🎯 **Click to deploy** — Place nodes, viruses, gliders, or firewall pulsars
- ⏯️ **Pause/Step** — Hone your strategy generation-by-generation
- 🟢🔴 **Live stats** — Track generation count, node count, and virus load
- 🌙 **Cyberpunk aesthetic** — Neon green on dark grid, terminal-style UI
- 🚀 **Performance-tuned** — Double-buffered grid with 100ms tick interval

## How to Play

| Action | Control |
|--------|---------|
| **Pause/Resume** | Click Pause button |
| **Step forward** | Click "Next Gen" (while paused) |
| **Purge grid** | Click "Purge Grid" |
| **Deploy cells** | Select a tool, then click anywhere on the grid |
| **Watch the war** | Let the simulation run and see who dominates |

### Deployment Tools

| Tool | What It Does |
|------|-------------|
| **🔵 Secure Node** | Place a single green node |
| **🔴 Outbreak (Virus Core)** | Place a single red virus |
| **🟢 Patch Stream (Glider)** | Deploy a glider pattern — Secure Nodes that travel diagonally |
| **🟢 Firewall (Pulsar)** | Deploy a pulsar oscillator — Secure Nodes in a defensive cross pattern |

### The Rules

Standard **B3/S23** (Conway's original), with a faction twist:

- **Birth (B3):** A dead cell with exactly 3 neighbors is born — it becomes the **majority faction** of its neighbors
- **Survival (S2/S3):** A live cell with 2 or 3 neighbors survives — but if 3+ neighbors are the *enemy faction*, it **mutates** to the enemy team
- **Death:** Underpopulation (< 2 neighbors) or overpopulation (> 3 neighbors) kills any cell

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Rendering** | Canvas 2D API — all cells drawn programmatically |
| **Grid** | 2D array (80×50), double-buffered for thread-safe simulation |
| **Wrapping** | Toroidal topology — modulo arithmetic for seamless edges |
| **UI** | Vanilla HTML + CSS — no frameworks, no dependencies |
| **Deployment** | GitHub Pages — static hosting |

## What This Demonstrates

- **Canvas 2D rendering** — efficient grid-based rendering with per-cell color
- **Cellular automata** — B3/S23 rule engine with multi-faction extension
- **Double-buffered simulation** — read from one grid, write to the next, swap
- **Toroidal topology** — seamless modulo-based edge wrapping
- **Pattern spawning** — click-to-deploy gliders and pulsars at any position
- **Game loop architecture** — fixed-timestep `requestAnimationFrame` loop
- **Zero dependencies** — pure vanilla HTML/CSS/JS, under 300 lines

## About

Built by [@nwfella](https://github.com/nwfella) as a portfolio project. Inspired by Conway's Game of Life and the endless cyber-drama of red team vs. blue team.

> *"In a zero-knowledge world, you can only trust what you can verify — and on this grid, every cell proves its allegiance."*

## License

MIT — see [LICENSE](./LICENSE)
