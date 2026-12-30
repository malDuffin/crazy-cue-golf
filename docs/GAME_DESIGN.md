# Crazy Cue Golf: game design

This document describes the concept, the intended design, and what the current source actually implements. Current-state claims are based on the code on `main`. Where Mal has not stated a direction, that is said plainly and listed as an open question.

Face For Games promo videos on https://FaceForGames.com are AI-generated concept art, not recordings of this build.

---

## Concept

Crazy Cue Golf is a low-poly tabletop mini-golf game. The same course can be played three ways:

1. **Pool cue** (the default): a flat strike, lined up like a pool shot
2. **Golf club**: a lofted swing
3. **Catapult / trebuchet**: a high lob over obstacles, in the spirit of an Angry Birds pull-back

The Face For Games card copy describes it as:

> Wild mini-golf on a tabletop course full of windmills, loops and ramps. Pick your weapon: line up a pool cue and strike with your hands (the default), swing a golf club for a lofted shot, or drag back an Angry Birds-style catapult to lob the ball over obstacles. Same course, three totally different ways to sink the hole.

The original brief asked for a crazy-golf game in which the player can choose pool (with a cue), golf, or an Angry Birds-style catapult, with pool as the default. A later visual brief described a large environment to navigate, low-poly art, and hazards such as bombs or dynamite, black holes, magnets, swinging panels, and moles.

The current README describes the shipped prototype as low-poly tabletop golf with cue, club, or trebuchet, Stroke Play and Trick Chain, and 40 holes across Easy, Medium, Hard, and Expert.

### Who it is for

Face For Games makes accessible browser games with novel inputs: face tracking, hand tracking, a single switch, and sometimes voice. Tracking is meant to run locally in the browser, and video is not meant to leave the device.

Crazy Cue Golf is listed as an in-development prototype. The site copy for this title names hand tracking as the intended input (cue strike, club swing, or catapult pull). Keyboard and mouse remain available as fallbacks.

The site also says these titles will be developed further over time, and that multiplayer (co-op or head-to-head) will be added where it fits. No Crazy Cue Golf-specific multiplayer design has been stated.

---

## Core loop

In the last complete playable source (before `src/lib/game/holes.ts` was truncated; see "Known differences between versions"):

1. Choose Stroke Play or Trick Chain on the start menu, then press Play.
2. Click or tap the ball to focus the camera and show the weapon.
3. Drag around the ball to aim. Pull away from the ball to set power. Release to lock the preview. The ball does not fire on release.
4. In Stroke Play, press **Hit now**. The ball rolls until it rests, then the next stroke starts from that rest.
5. Repeat until the ball sinks, or until it leaves the table (out of bounds re-tees the hole).
6. After a sink, continue to the next hole. After hole 3, the course-complete overlay appears.

Each hole rolls a weapon kit: 0 to 2 uses of each weapon, with at least 3 uses in total. Switching to a weapon with no uses left is refused.

The README scoring rule for the planned 40-hole tour is: ace = 3 stars, par or under = 2, finish = 1. Stars are described as staying in the browser. That scoring and persistence are not present in the current TypeScript.

---

## Controls and accessibility

### Mouse and touch (what the current code uses by default)

| Action | Input |
| --- | --- |
| Orbit the camera | Drag empty space |
| Select the ball | Click or tap the ball |
| Aim and charge | Drag around the ball for direction; pull away for power |
| Lock the preview | Release the drag once power is above a small threshold |
| Strike (Stroke Play) | **Hit now** |
| Queue / replay (Trick Chain) | **Set shot**, then **Hit ball** |
| Switch weapon | HUD buttons, or keys `1` `2` `3` |
| Leave ball focus | Click away from the ball, or press Esc |
| Pause | Pause button, or Esc when the ball is not selected |

The in-game help overlay also lists desktop keys: A/D to aim, hold Space to charge, Hit now to strike, `1`/`2`/`3` for weapons, R to redo the hole.

### Keyboard (implemented in `GameScene.tsx`)

| Key | Action |
| --- | --- |
| A / D or Left / Right | Rotate aim while the ball is selected |
| Hold Space | Charge power |
| Release Space | Lock the preview |
| H or Enter | Hit (Stroke Play) or lock / play the chain (Trick Chain) |
| `1` `2` `3` | Cue, club, trebuchet |
| R | Restart the hole (calls `placeTee`) |
| Esc | Deselect the ball, or pause / resume |

### Gamepad (implemented, not listed in the README)

A connected gamepad can select the ball and confirm a locked shot with the A button, steer aim with the left stick, orbit with the right stick, charge with the triggers, switch weapons with face buttons, and pause with Start.

### Webcam tracking (implemented, opt-in)

The HUD **Track** button requests the camera. Tracking is off until the player enables it. If permission is denied, the game falls back to drag aiming.

When tracking is live, `GameScene.tsx` uses:

- Face yaw for aim when a face is detected; otherwise hand X position
- Face pitch to nudge loft
- Hand height for power
- A pinch above 0.55 to charge, and a pinch while the shot is already locked to fire

MediaPipe Tasks Vision runs in the browser. The webcam stream is not uploaded. The landmarker WASM and model files are fetched from public CDNs when tracking starts (`cdn.jsdelivr.net` and `storage.googleapis.com`). Mouth-open is measured and drawn on the preview overlay; it does not currently fire a shot.

The Face For Games card describes striking with the hands as the default. The current build does not prompt for the camera on load.

### WebXR (experimental)

`GameCanvas.tsx` creates an XR store with controller and hand tracking enabled. If the browser reports immersive VR or AR support, the HUD shows an **XR** button. Entering a session sets tracking mode to `xr`. In the frame loop, XR controller trigger values can charge and fire. XR hand poses are not wired into aim.

### Other accessibility behaviour in the code

- `prefers-reduced-motion` reduces screenshake amplitude to 25 percent and lowers the canvas pixel-ratio cap.
- Narrow viewports, low core counts, and mobile user-agents set a `lowPower` flag: shadows and antialiasing are reduced, and the aim preview is allowed a shorter simulation window.
- Tracking is optional. Mouse, touch, keyboard, and gamepad remain available.

There is no single-switch control scheme in this repository.

---

## Mechanics

### Physics

Live play and the aim preview both use Box3D WASM (`box3d.js` 0.0.2, MIT), vendored at `src/vendor/box3d.inline.mjs`. The engine is loaded from the vendored file, not from a CDN. `npm install` is meant to refresh that copy via `scripts/vendor-box3d.mjs`. On current `main`, that script resolves `box3d.js/package.json`, which the package exports map does not allow, so install can fail even though a vendored copy is already in the tree.

Two worlds run:

1. **Live world**: the ball the player watches. Continuous collision and sleeping are enabled.
2. **Ghost world**: a copy used only for prediction, so aiming does not disturb the live ball.

Shared constants in `src/lib/physics/box3dWorld.ts`:

- Gravity: 10.5
- Ball radius: 0.055
- Fixed timestep: 1/60 s
- At most 4 sub-steps per frame
- Speed clamp: 32.5

The windmill is a kinematic body. It spins at 1.25 rad/s while the ball is idle. During a pending strike, a flying shot, chain playback, and every preview, the mill is frozen at angle 0 so the trajectory stays deterministic.

### Deterministic replay

Every locked Trick Chain shot stores `{ origin, velocity, rest, path }`. Preview and live fire share the same solver. Playback calls `launch(origin, velocity)`, which resets the body and applies the frozen vector. After a chain shot sleeps, the body snaps to the stored rest and waits 1 second before the next hit.

The README states this contract. The implementation lives in `box3dWorld.ts`, `store.ts`, and `GameScene.tsx`.

### Weapons

Defined in `src/lib/game/store.ts` and `src/lib/game/shot.ts`:

| Weapon | Max impulse | Base loft | Role in the current code |
| --- | --- | --- | --- |
| Pool Cue | 13 | 0.04 | Flat strike |
| Golf Club | 10.75 | 0.26 | Lofted swing |
| Trebuchet | 21 | 0.72 | High lob |

Cue and club convert aim, loft, and power into a velocity with `shotVelocity()`. The trebuchet uses a separate ballistic solve: minimum range 0.62, launch angle from 78 degrees at low power toward 50 degrees at full power, clamped between 38 and 84 degrees, with pitch as a small extra. Maximum range is `courseLargestSide() * 0.75`. That helper lived in `holes.ts` in the last complete source and is currently missing (see below).

The site copy says "Angry Birds-style catapult" and "drag back". The current aim control is the same circular drag used for every weapon: direction from the pointer around the ball, power from distance. The weapon mesh is a trebuchet, not a slingshot.

### Stroke Play

Hit the ball, then hit it again from where it stops. Each live stroke consumes one use of the current weapon.

### Trick Chain

1. Aim and press **Set shot** to lock the predicted rest.
2. Aim the next shot from that landing ghost.
3. Press **Hit ball** to replay the chain.
4. After each shot settles, wait 1 second, then fire the next queued shot.
5. Tap a shot number or a landing ghost to edit that shot. Uses for that shot and every later shot are refunded, and later landings are dropped because they would have moved.

### Cups, bounds, and kits

In the last complete physics setup, cup sensors were hard-coded for the three named holes. A live sink required distance from the cup centre below 0.1, height below 0.16, and speed below 1.5. The preview used slightly looser numbers (0.11, 0.18, 1.6).

Leaving the table re-tees the hole. In Trick Chain, going out of bounds also ends chain playback.

Weapon kits are rolled in `rollWeaponUses()`: each weapon gets 0, 1, or 2 uses, re-rolled until the total is at least 3. The Expert tour blurb in the truncated `holes.ts` says "stingy kits", but kit rolling does not currently vary by tour.

---

## Levels and content

### Last complete course (playable source before the holes file was truncated)

One shared tabletop, three named holes, played in order:

| Hole | Name | Par | Character (from the hole text) |
| --- | --- | --- | --- |
| 1 | Warm-up Run | 3 | Gentle ramps into a tucked cup |
| 2 | Windmill Alley | 4 | Spinning sails, or a lob with the club |
| 3 | Loop & Drop | 5 | Half-pipe launch, high bank, side cup |

Colliders were axis-aligned boxes: felt, rails, ramps, blocks, wood dividers with a gate gap. The visual course in `Course.tsx` still draws one windmill, three cups, three hole markers, felt stripes, and a wooden table. Cup sensors in `box3dWorld.ts` are still the three original positions.

`store.ts` still ends the course at hole 3, still shows `hole/3` in the HUD, and the course-complete overlay still says "across 3 holes".

### README tour (described, not implemented in current TypeScript)

The README currently says:

- 40 holes across Easy, Medium, Hard, and Expert
- Ten named holes each, with their own green, theme, and cup size
- Pick a tee from the menu grid
- Easy: wide cups, open greens, generous kits
- Medium: ramps, banks, the mill
- Hard: gates and chicanes
- Expert: tiny cups, stingy kits
- Star every sink; stars stay in the browser

`src/lib/game/holes.ts` on `main` now contains only types and a `TOURS` table (Easy 1-10 meadow, Medium 11-20 canyon, Hard 21-30 neon, Expert 31-40 storm). It does not export `HOLES`, `getHole`, `buildCourseColliders`, `courseLargestSide`, or `StaticBox`. Other modules still import those names. There is no menu grid, no per-hole green, and no star storage in the current source.

Layout ids listed in the truncated file (fairway, dogleg, ramps, banks, windmill, gates, slalom, funnel, zigzag, halfpipe, chicane, ridge, needle, fortress, switchback, launch, islands, gauntlet) are type names only. No hole uses them yet.

### Hazards named in the visual brief

Bombs or dynamite, black holes, magnets, swinging panels, and moles are not in the current code. The only moving hazard in the last complete course is the windmill.

The site card mentions windmills, loops, and ramps. The last complete course had ramps, a windmill, and a half-pipe style bank on hole 3. There is no looping track mesh.

---

## Look and feel

- Low-poly tabletop: flat-shaded boxes, simple trees, a wooden table and legs
- Dark room around the table, gradient sky dome, floating motes, a few boulders
- Felt greens, wood rails, gold cup rims and flags
- Liquid Glass HUD: frosted panels, teal accent (`#7dd3c0`)
- Procedural Web Audio: a 92 BPM lounge bed plus hit, bounce, sink, UI, and out-of-bounds sounds. No audio files. Aim-drag sound is currently silenced in `sfx.pull`.
- Juice: trauma screenshake, instanced hit/bounce/sink/confetti particles, a short ball trail

The Face For Games thumbnail and promo video for this title are concept art, not screenshots of this build.

---

## What the prototype implements today versus the intended design

Based on `main` at commit `8804dee`.

### Implemented in the TypeScript (once hole data is present)

These systems exist in the current modules, and they worked against the three-hole `holes.ts` that preceded the truncation:

- Three weapons with a per-hole random kit
- Box3D live world plus ghost-world preview
- Stroke Play and Trick Chain, including chain editing
- Deterministic `launch(origin, velocity)` replay
- Shared tabletop visuals, windmill, ramps, and three cups
- Mouse, touch, keyboard, and gamepad aiming
- Opt-in MediaPipe hand and face tracking
- Experimental WebXR controller charge and fire
- Procedural audio and particle juice
- Liquid Glass menus and HUD
- GitHub Pages workflow on push to `main`

### Described, but not what `main` currently runs

- 40 holes, four tours, themed greens, per-hole cup size, menu tee picker, and stars
- Hand tracking as the default input
- A large navigable environment
- Hazards from the visual brief (bombs, black holes, magnets, swinging panels, moles)
- Loops as a course feature
- Multiplayer

### Current source health

Commit `754c192` ("feat: 40-hole Easy/Medium/Hard/Expert tour with themed greens and stars") replaced the 191-line three-hole `holes.ts` with a 48-line stub of types and `TOURS`. Commit `59cd7e2` and `8804dee` updated the README only. The rest of the game still imports the removed hole helpers. Until `holes.ts` exports those helpers again, typecheck and a production build cannot succeed, and the scene cannot load the course.

There is no `package-lock.json`. There is no automated test script. `npm install` can fail in the Box3D vendor postinstall step (see Physics). GitHub Pages is not enabled on the repository, and the Pages workflow has not published a live site.

There is no backend. Nothing in the current code writes stars or progress to `localStorage`.

---

## Known differences between versions

| Surface | What it says or does |
| --- | --- |
| Face For Games card | Hand tracking; cue, club, or Angry Birds-style catapult; windmills, loops, and ramps |
| Original brief | Pool, golf, or catapult; pool is the default |
| Visual brief | Large low-poly environment; bombs, black holes, magnets, swinging panels, moles |
| README on `main` | 40-hole tour, stars, menu grid, trebuchet |
| Last complete code (parent of `754c192`) | Three holes on one table; mouse-first controls; trebuchet; Trick Chain |
| Current `main` TypeScript | Same three-hole flow in store, HUD, physics sensors, and course drawing, but `holes.ts` no longer exports the hole list or colliders |
| Earlier README (before the tour commits) | Three-weapon tabletop golf, Stroke Play, Trick Chain; no 40-hole claim |

The GitHub repository description still matches the three-weapon Stroke Play / Trick Chain prototype, not the 40-hole README.

---

## Where the game is aiming to end up

Stated by Mal or by Face For Games site copy:

- A crazy-golf game with three ways to strike: pool cue (default), golf club, and an Angry Birds-style catapult
- Hand tracking as the intended input for this title, with tracking kept on the device
- A tabletop course with windmills, loops, and ramps
- Further development over time, as with the other in-development prototypes
- Multiplayer where it fits, for the catalogue as a whole

The README on `main` also aims at a 40-hole Easy / Medium / Hard / Expert tour with stars. That text is in the repository, but the matching hole data is not in the current TypeScript.

Mal has not stated a Crazy Cue Golf-specific ending, campaign structure, or multiplayer mode.

---

## Proposed ideas (not confirmed by Mal)

These are suggestions only. They are not Mal's plan.

1. Restore `HOLES`, `getHole`, `buildCourseColliders`, and `courseLargestSide` first, so the existing three-hole game typechecks and runs, then decide whether the 40-hole tour should be rebuilt on top of that.
2. If the 40-hole tour is still wanted, give each hole its own tee, cup, colliders, and cup radius, and drive `store.ts`, the HUD, and cup sensors from that data instead of the hard-coded three-hole values.
3. Add a camera prompt on first load if hand tracking is meant to be the default, while keeping drag aiming as the fallback.
4. Offer a distinct catapult gesture (drag back and release) if the Angry Birds feel is still the target, rather than the shared circular aim used today.
5. Add a single-switch scheme if this title should follow the studio-wide "keyboard and mouse optional" line. Nothing in the current brief requires it.
6. Vendor or cache the MediaPipe WASM and model files so tracking can start without a CDN fetch, matching the local Box3D approach.

---

## Open questions for Mal

1. Should `main` go back to the three-hole tabletop until the 40-hole tour is actually in the TypeScript, or should the 40-hole tour be completed as described in the README?
2. If the tour stays: should all 40 holes be playable from the menu, or unlock in order? Should each hole have its own green, as the README says?
3. The site card says hand tracking is the default. Should the game ask for the camera on first load?
4. Should the third weapon stay a trebuchet, or become a drag-back catapult closer to the site copy?
5. Which visual-brief hazards, if any, belong in this prototype: bombs or dynamite, black holes, magnets, swinging panels, moles?
6. Should this title get multiplayer, and if so co-op, head-to-head, or both?
7. Is mouse and touch enough as the fallback, or should Crazy Cue Golf also support a single switch?
8. Stars are described as staying in the browser. Is local-only progress still the plan, or is hosted storage wanted later?
9. GitHub Pages is configured in the workflow but not enabled on the repository. Where should the public prototype live?
10. Lovable hosting and Lovable Cloud storage are not set up. Should this game stay a static GitHub project for now?
11. `npm install` currently fails in the Box3D vendor postinstall on this tree. Should that script be repaired so a fresh clone can install cleanly?
