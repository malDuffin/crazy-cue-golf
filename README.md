# Crazy Cue Golf

Low-poly tabletop golf. Cue, club, or trebuchet. Stroke play and Trick Chain.
40 holes across Easy, Medium, Hard, and Expert. Star every sink.

First prototype video (26 August 2026): [watch on X](https://x.com/FaceForGames/status/2092709310069366923)

Inspired by [Crazy Cue Golf on Face For Games](https://www.faceforgames.com). Built with React Three Fiber, Box3D, and Liquid Glass UI.

Face For Games card copy: wild mini-golf on a tabletop course full of windmills, loops and ramps. Pick a pool cue (the default), a golf club for a lofted shot, or an Angry Birds-style catapult to lob the ball over obstacles. The site lists hand tracking as the intended input. This repository currently plays with mouse or touch by default; webcam tracking is optional.

## Documentation

- [docs/GAME_DESIGN.md](docs/GAME_DESIGN.md): concept, controls, mechanics, current state versus intended design, open questions
- [AGENTS.md](AGENTS.md): instructions for any AI coding agent
- [roadmap.md](roadmap.md): done, next, later
- [CLAUDE.md](CLAUDE.md): short pointer to AGENTS.md

## Current source status

The README tour text above is the intended 40-hole structure. On `main`, `src/lib/game/holes.ts` currently holds tour types only. The hole list, `getHole`, and course colliders that the rest of the game imports are missing, so typecheck and production build fail until that file is restored. The last complete playable course in git history is three holes on one table. Store, HUD, and cup sensors still follow that three-hole run. See [docs/GAME_DESIGN.md](docs/GAME_DESIGN.md) for the full comparison.

## Tours

- **Easy**: wide cups, open greens, generous kits
- **Medium**: ramps, banks, the mill
- **Hard**: gates and chicanes
- **Expert**: tiny cups, stingy kits

Ten named holes each, with their own green, theme, and cup size. Pick a tee from the menu grid. Ace = 3 stars, par or under = 2, finish = 1. Stars stay in the browser.

These tour rules are described here. They are not implemented in the current TypeScript.

## Modes

- **Stroke Play**: hit the ball, then hit it again from where it stops.
- **Trick Chain**: lock shots at each predicted rest, press **Hit ball**, and the combo replays after a 1s settle. Tap a shot number or landing ghost to go back and retune that shot. Later shots are cleared because their landings moved.

## Determinism

Every locked shot stores `{ origin, velocity, rest, path }`. Preview and live share the same Box3D solver. Playback calls `launch(origin, velocity)`: a full body reset plus the frozen vector, so the ghost you aimed is the ball you watch. The windmill is frozen during a flying shot. After a chain shot sleeps, the body snaps to the stored rest and waits 1s before the next hit.

## Edit previous shots

In Trick Chain, tap a shot number or a landing ghost to jump back. Uses for that shot and every later shot are refunded, later landings are dropped, and the ball parks on the edited shot's origin with its old aim/power loaded. Set shot to lock the retune, then Hit ball to replay the chain exactly.

## Run

```bash
npm install
npm run dev
```

The dev server listens on http://localhost:5173.

## Build and test

```bash
npm run typecheck
npm run build
npm run preview
```

`npm run build` runs the TypeScript check, then writes a static site to `dist/`. There is no automated test suite. After a successful build, play a hole in the browser: select the ball, aim, lock, and strike.

`npm install` is meant to copy Box3D into `src/vendor` (`postinstall`). There is no lockfile; use `npm install` rather than `npm ci`. A vendored copy is already committed. On current `main`, that postinstall step can fail because `scripts/vendor-box3d.mjs` resolves `box3d.js/package.json`, which the package does not export.

On current `main`, typecheck and build fail until `holes.ts` exports the hole helpers again.

## Controls

- Click the ball to focus
- Drag around the ball to aim, pull away for power
- Drag empty space to orbit
- **Hit now** / **Set shot** / **Hit ball**
- Keys `1` `2` `3` switch weapons (when uses remain)
- Tap a chain number or landing ghost to edit that shot

Also implemented:

- A/D or arrow keys to rotate aim; hold Space to charge; H or Enter to hit
- R to redo the hole; Esc to deselect the ball or pause
- Gamepad sticks, triggers, and face buttons
- Optional webcam tracking via the **Track** button (pinch to charge; video stays on the device)
- Optional **XR** button when the browser supports immersive VR or AR

## Physics

Box3D WASM is vendored at `src/vendor/box3d.inline.mjs` (box3d.js 0.0.2, MIT). The engine loads from that file: no CDN and no Vite `node_modules/.vite/deps` fetch.

## Privacy

Webcam tracking is optional. Frames are processed in the browser and are not uploaded. Starting tracking does download MediaPipe model files from public CDNs. Mouse and touch remain available if the camera is off or blocked.
