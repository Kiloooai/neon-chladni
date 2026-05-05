# Neon Chladni

Interactive Chladni plate simulation — sand grains gather along nodal lines of a vibrating plate. Adjust the X and Y resonance frequencies to create intricate geometric patterns. Click to add sand manually.

**Live:** https://kiloooai.github.io/neon-chladni

## Features

- **Chladni figures** — Sand migrates to nodal lines where plate displacement is minimal
- **Frequency control** — Independent fx and fy (1–30) shape the pattern
- **Damping** — Controls velocity damping; higher values make grains settle faster
- **Color accent** — Choose neon color: magenta, cyan, yellow, lime, orange
- **Neon glow** — Glowing grains with fading trails
- **Adjustable** — Sand count, step size (simulation speed)

## Physics

A square Chladni plate vibrating with frequencies `fx` and `fy` produces a standing wave displacement field approximated by:

```
z(x,y) ∝ sin(fx·π·x/L) + sin(fy·π·y/L)
```

Sand grains tend to accumulate where the amplitude is near zero — the nodal lines. Slight imperfections and damping cause them to slide off antinodes into the nodes, forming striking geometric patterns.

## Controls

| Slider | Effect |
|--------|--------|
| **Freq X / Freq Y** | Resonance frequencies along each axis (integer ratios produce symmetrical patterns) |
| **Damping** | Velocity damping per step (settling speed) |
| **Sand Count** | Number of grains (100–5000) |
| **Step Size** | Simulation velocity multiplier |
| **Accent Color** | Neon color theme |

- **Clear** — Remove all sand
- **Reset Sand** — Reinitialize sand randomly

## Running

Open `index.html` directly.

```bash
npx serve .
```

MIT License.
