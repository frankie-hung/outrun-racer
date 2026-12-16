# Sunset Runner

An 80s-style arcade road racer for desktop and mobile browsers. Race against the
clock along a sunny coast and pick your route at every fork in the road. There are
15 stages in a pyramid and 5 different goals.

The whole game is one file, `index.html`. It has no dependencies and no build step.
All graphics, music and sound effects are generated in code.

## Play

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000. To play on a phone, host the folder on any static
web server (for example GitHub Pages) and open the URL.

## How it plays

- **Branching routes:** each stage ends at a fork with a sign naming both next
  stages. Stay on the left or right road to choose. The mini-map in the corner shows
  the pyramid of 15 stages and the route you took. Each of the five final stages
  ends at a different goal (A to E).
- **Checkpoints:** reaching the next stage adds time. If the timer hits zero, the
  run is over.
- **Hazards:** grass slows you down. Hitting palm trees, signs, rocks or other
  roadside objects at speed spins you out. Traffic can be bumped at low speed but
  causes a crash at high speed.
- **Radio:** choose one of three original synth tracks (or engine only) before
  each run. Press **N** in a race to change the song.
- **High scores:** the top 10 are kept in the browser (`localStorage`), with
  arcade-style three-letter initials.

## Controls

| | Keyboard | Touch | Gamepad |
|---|---|---|---|
| Steer | ← → or A D | ◀ ▶ buttons | Left stick or d-pad |
| Accelerate | ↑, W or Space | GAS | A or RT |
| Brake | ↓ or S | BRAKE | B or LT |
| Pause | Esc or P | II button | Start |
| Sound on/off | M | ♫ button | |

On phones, landscape gives the biggest view. In portrait the controls sit below the
game screen.

## Technical notes

- Pseudo-3D road renderer (projected road segments with curves, hills and fog) on
  an HTML canvas. The internal resolution adapts to the screen, and the game drops
  to a lower quality level if the frame rate falls.
- A fork is two road branches that slowly drift apart until the route is decided.
  After that the camera smoothly turns to follow the chosen branch, and the next
  stage is built onto the end of that branch.
- Music and sound effects are synthesized with the Web Audio API.
