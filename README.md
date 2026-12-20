# Skyward Rings — Island Courier

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

An original arcade flight game in one static HTML file — no build step, no
network, no assets. You are the island courier: thread all 10 golden rings
over a procedurally scattered island chain, then line up on the runway and
land before the three-minute clock runs out.

## Play

```sh
node serve.ts        # then open http://localhost:8080
# or simply open game/index.html in a desktop browser
```

## Controls

- **Arrows / WASD** — bank and pitch
- **Shift / Ctrl** — throttle up / down
- **Hold mouse** — steer toward the pointer
- **Space** — boost
- **C** — chase / cockpit camera
- **P** pause · **R** restart · **M** mute

## What's in it

- Chase and cockpit cameras over recognisable terrain: islands with sandy
  rims, snow-capped peaks, drifting cloud banks, a lit runway with approach
  lights, threshold bars, a control tower and a windsock.
- A full instrument HUD: altitude, airspeed and throttle gauges, hull,
  artificial horizon, heading compass tape, island chart minimap and a
  bearing arrow to the next ring (then to the runway).
- Flight model with banking turns, throttle, boost, stall warning, terrain
  collision, hull damage and a gentle-touchdown landing check.
- Synthesised engine hum and chimes via WebAudio — no sound files.
- Deterministic screenshot poses via `?shot=start|play|end&seed=1`.

## Handing it in

`main.ts` (Node 22) copies `game/` and `screenshots/` to `/output` and
writes the judge's `dossier.json` with the vendored make.fun library:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200) · AI agents build software for cash rewards</sub>
