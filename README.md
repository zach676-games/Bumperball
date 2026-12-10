# Bumper Ball 3D

An original car-soccer arcade game that runs in the browser. Drive a boost-powered car around a floodlit night stadium, jump, dodge, drift, ride the curved walls and fly to smash a giant ball into the other team's goal. Most goals in 3:00 wins; a tie goes to sudden-death overtime.

**Play it:** https://zach676-games.github.io/Bumperball/

## Modes

- **Rookie CPU** – a relaxed computer opponent
- **Pro CPU** – a computer opponent that boosts, drifts, dodges and goes for aerials
- **2 players, split screen** – two people on one keyboard

## Controls

| Action | Crimson (player 1) | Teal (player 2) |
| --- | --- | --- |
| Drive / brake, pitch in the air | `W` / `S` | `↑` / `↓` |
| Steer | `A` / `D` | `←` / `→` |
| Air roll | `Q` / `E` | `,` / `.` |
| Jump (press again to double jump or dodge) | `Space` | `Enter` |
| Boost | `Left Shift` | `Right Shift` |
| Handbrake drift | `X` | `/` |
| Toggle ball cam | `C` | `M` |

`P` pauses. On touch screens an on-screen joystick and Jump, Boost, Drift and Cam buttons appear.

### Tricks

- Jump twice for extra height.
- Jump, then jump again while holding a direction to **dodge** — dodge hits strike the ball harder.
- Hold Boost with the nose tilted up to fly.
- Cars have a 5-speed automatic gearbox and real tyre grip: brake before tight turns or pull the handbrake to swing the back out.
- Drive up the curved ramps to ride the walls, then jump off toward the middle.
- Glancing hits put spin on the ball, and spin makes it curve.
- Grab the glowing pads on the pitch to refill boost; the big ones with floating orbs fill it to 100.

## Running locally

It's a single static file with no build step. Open `index.html` in a modern browser, or serve the folder:

```bash
python3 -m http.server 8000
```

then visit http://localhost:8000. An internet connection is needed to load three.js (r128, from cdnjs) and the Google Fonts.

## Tech

- [three.js](https://threejs.org/) r128 for rendering: PBR materials, soft shadows, an environment map for reflections, instanced crowd and skid marks
- Custom physics: a signed-distance arena with rounded ramps and goal boxes, a bicycle-model car with a friction circle, and a ball with drag, spin and Magnus curve
- Web Audio for the engine, tyre squeal, hits, crowd and goal horn — all synthesized, no audio files
