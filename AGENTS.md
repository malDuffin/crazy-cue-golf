# AGENTS.md: Crazy Cue Golf

Instructions for any AI coding agent working on this repository (Cursor, Grok, Claude, Codex, and similar).

---

## Required reading

Before changing gameplay, read **[docs/GAME_DESIGN.md](docs/GAME_DESIGN.md)**. It records the concept, the intended design, what the current source actually implements, and open questions for Mal.

Also read **[roadmap.md](roadmap.md)** so finished work is moved to Done and new work is not invented as Mal's plan.

---

## Project purpose

Crazy Cue Golf is a Face For Games prototype: low-poly tabletop mini-golf with three ways to strike the ball (pool cue, golf club, trebuchet / catapult). Face For Games builds accessible browser games with novel inputs. Tracking is meant to run locally. Video must never leave the device.

This repository is a Vite + React + React Three Fiber single-page app. GitHub is the source of truth.

---

## Current source warning

On `main`, `src/lib/game/holes.ts` is a stub. It defines tour types and a `TOURS` table, but it does not export `HOLES`, `getHole`, `buildCourseColliders`, `courseLargestSide`, or `StaticBox`. Other files still import those names.

Until that file exports the missing helpers again, `npm run typecheck` and `npm run build` fail, and the course cannot load. The last complete hole data (three named holes and the tabletop colliders) is in git history, in the parent of commit `754c192`.

Do not treat the README 40-hole tour as implemented. Store, HUD, cup sensors, and course drawing still follow a three-hole run. Details are in `docs/GAME_DESIGN.md`.

This documentation change does not restore game code.

---

## Setup and verification

```bash
# Install dependencies. postinstall copies Box3D into src/vendor.
npm install

# Dev server at http://localhost:5173
npm run dev

# Type-check only
npm run typecheck

# Production build (runs typecheck, then Vite)
npm run build

# Serve the production build
npm run preview
```

There is no test script and no `package-lock.json`. Use `npm install`, not `npm ci`.

On current `main`, `npm install` can fail in `postinstall`: `scripts/vendor-box3d.mjs` calls `require.resolve("box3d.js/package.json")`, and `box3d.js` 0.0.2 does not export that subpath. A copy of `src/vendor/box3d.inline.mjs` is already committed. Do not change game or install scripts in a documentation-only task; record the failure if you hit it.

**Verification checklist** (after hole data is restored):

1. `npm run typecheck` exits 0
2. `npm run dev` loads the start menu
3. Play Stroke Play: click the ball, drag to aim, release to lock, press Hit now; the ball moves
4. Switch weapons with `1` / `2` / `3` when uses remain
5. Play Trick Chain: Set shot, Hit ball, then edit a queued shot
6. Optional: enable Track if a webcam is available; deny camera and confirm drag aiming still works

On current `main`, `npm install` may fail in postinstall, and step 1 fails until `holes.ts` is repaired. A local `tsc --noEmit` currently reports missing exports from `@/lib/game/holes`.

GitHub Pages: `.github/workflows/pages.yml` builds with `VITE_BASE=/crazy-cue-golf/` on push to `main`. Pages is not enabled on the repository at the time of writing.

---

## Architecture map

```
src/
  App.tsx                      Root component
  main.tsx                     React entry
  styles.css                   Tailwind and Liquid Glass styles
  vite-env.d.ts

  components/game/
    CrazyCueGolf.tsx           Shell: physics boot, menus, HUD, tracking toggle, XR
    GameCanvas.tsx             R3F Canvas, XR store, DPR / low-power flags
    TrackingLayer.tsx          Webcam preview, MediaPipe overlay and meters
    scene/
      GameScene.tsx            Frame loop, input, camera, shot fire, sink, OOB
      Ball.tsx                 Ball mesh driven by physics state
      Course.tsx               Table meshes, path preview, chain ghosts, aim ring
      Weapons.tsx              Cue, club, and trebuchet previews
      WorldDecor.tsx           Sky, floor, motes, boulders
      JuiceFX.tsx              Particles and ball trail
    ui/
      HUD.tsx                  Score, weapons, Hit now / Set shot / Hit ball
      Menus.tsx                Start, hole complete, course complete, pause
      LiquidGlass.tsx          Glass panel, button, and chip primitives

  lib/
    utils.ts                   cn() class merge
    game/
      store.ts                 Zustand: phase, weapons, chain, tracking snapshot
      holes.ts                 Tour types and TOURS table (hole list currently missing)
      shot.ts                  computeShot(): velocity, impulse, loft
      audio.ts                 Procedural music and SFX
      juice.ts                 juiceBus and TraumaShake
    physics/
      box3dWorld.ts            Live world, ghost world, predictShot, launch, checkCup
    tracking/
      mediapipe.ts             Hand and face landmarker session
    og/site.json               Share-card metadata

  vendor/
    box3d.inline.mjs           Vendored Box3D bundle (copied on npm install)
    box3d.d.ts
    box3d.inline.mjs.d.ts
    LICENSE                    MIT notice for box3d.js
```

| File | Responsibility |
| --- | --- |
| `store.ts` | Phase, weapon kit, Stroke Play vs Trick Chain, queued shots |
| `holes.ts` | Intended home of hole definitions and static colliders |
| `box3dWorld.ts` | Physics API. Keep Box3D calls inside this module |
| `shot.ts` | One source of truth for preview, lock, and live velocity |
| `GameScene.tsx` | Input, camera, physics step, sink and out-of-bounds |
| `audio.ts` | Web Audio only; no sound files |

Path alias `@/` maps to `src/`.

---

## Key conventions

- TypeScript strict mode. Prefer type imports.
- Scene updates go through R3F `useFrame`, not a separate animation loop.
- Read Zustand with selectors. Mutate only through store actions.
- Preview and live fire must keep using the same `computeShot()` velocity and the same colliders.
- Chain playback must keep using `launch(origin, velocity)` and the stored rest snap.
- Presentation effects go through `juiceBus`. They must not change simulation.
- Audio needs a user gesture. Call `unlockAudio()` from click handlers.
- Aim-drag sound is intentionally silent (`sfx.pull` stops any leftover voice).
- Box3D must stay vendored. Do not switch the runtime import back to a Vite-optimised `node_modules` chunk.

When hole data changes, update all of: `holes.ts`, `box3dWorld.ts` cup sensors and colliders, `Course.tsx` drawing, `store.ts` hole count and par, HUD hole labels, and the complete overlays.

---

## Accessibility and privacy

1. **Camera and microphone data stay on the device.** MediaPipe may fetch model files, but webcam frames must not be uploaded, logged, or sent to analytics. This game does not use the microphone. Do not add mic capture unless a later brief asks for it, and then keep audio on-device too.
2. **Keep fallback inputs.** Every shot must remain possible with mouse or touch. Hand tracking, face tracking, gamepad, and XR are extras.
3. **Tracking stays opt-in** unless Mal asks for a camera prompt on first load. If permission fails, fall back to drag aiming.
4. **Respect `prefers-reduced-motion`.** Screenshake is already reduced. New motion should follow the same query.
5. **No account is required.** Do not add sign-in for core play.

---

## Documentation rule

When you change mechanics, content, architecture, or controls:

1. Update `docs/GAME_DESIGN.md` so current-state claims still match the code.
2. Move finished items in `roadmap.md` from Next to Done. Do not add unconfirmed ideas as if Mal requested them. Put suggestions under "Proposed ideas (not confirmed by Mal)".
3. Update this architecture map if files move or new modules appear.
4. Keep `README.md` accurate for players: how to run, controls, and links to these docs.

Use plain British English. Do not use em dashes.

---

## GitHub is the source of truth

- Work on branches and pull requests against `main`.
- Do not treat a hosted preview as more authoritative than the repository.
- Lovable hosting and Lovable Cloud storage are a possible later step. They are not set up now. Keep the app a static Vite build that can be hosted anywhere.
- `VITE_BASE` sets the public base path. Default is `/`. The Pages workflow sets `/crazy-cue-golf/`.

---

## Common pitfalls

1. **Box3D vendor / postinstall.** A copy of `src/vendor/box3d.inline.mjs` is committed. `npm run vendor:box3d` uses the same resolve path as `postinstall` and can fail on the current `box3d.js` exports map.
2. **Broken `holes.ts`.** Current `main` is missing hole exports. Restore them from git history before expecting a playable build.
3. **Preview / live mismatch.** Changing colliders, mill freeze, or `computeShot()` on only one path breaks Trick Chain.
4. **Hard-coded three-hole assumptions.** Cup sensors, `completeHole` (`hole >= 3`), HUD `/3`, and the course-complete copy all assume three holes.
5. **CDN tracking models.** Camera tracking needs network access to fetch MediaPipe files, even though video stays local.
