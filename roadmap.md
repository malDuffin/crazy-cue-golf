# Roadmap

Crazy Cue Golf has no earlier roadmap file. Items below are taken from the current code, the README, Face For Games site copy, and Mal's stated briefs. Suggestions that Mal has not confirmed are listed separately.

GitHub is the source of truth. Lovable hosting and Lovable Cloud storage are not set up.

---

## Done

These exist in the repository, with the caveats in `docs/GAME_DESIGN.md`:

- Vite + React Three Fiber tabletop scene with Liquid Glass menus and HUD
- Three weapons: pool cue, golf club, trebuchet, with a random per-hole kit
- Stroke Play and Trick Chain, including editing a queued shot
- Box3D live physics and ghost-world aim preview
- Deterministic chain replay (`launch` plus rest snap and 1 s settle)
- Mouse, touch, keyboard, and gamepad aiming
- Opt-in webcam hand and face tracking (MediaPipe, on-device inference)
- Experimental WebXR controller charge and fire
- Procedural music and sound effects
- Particle juice and screenshake, with reduced motion support
- Last complete course data: three named holes on one table (Warm-up Run, Windmill Alley, Loop & Drop)
- README description of a 40-hole Easy / Medium / Hard / Expert tour and star scoring
- GitHub Pages workflow on push to `main`

---

## Next

Needed before the current `main` tree is a playable, typechecking prototype:

- Restore `src/lib/game/holes.ts` exports used by the rest of the game (`HOLES`, `getHole`, `buildCourseColliders`, `courseLargestSide`, `StaticBox`), or replace them with a complete new hole module
- Make README, store, HUD, cup sensors, and course drawing agree on the hole count
- Repair the Box3D vendor postinstall if `npm install` still fails on the current `box3d.js` exports map
- Confirm `npm run typecheck` and `npm run build` succeed
- Enable a public host if the prototype should be playable from a URL (Pages is configured in workflow, but not enabled on the repository)

Mal has not ranked these against other Face For Games work.

---

## Later

Stated as studio or title direction, not yet built here:

- Hand tracking as the intended default input for this title (site card)
- A tabletop course with windmills, loops, and ramps (site card)
- Further development of the prototype over time (site, catalogue-wide)
- Multiplayer where it fits, co-op or head-to-head (site, catalogue-wide)
- 40-hole tour with per-hole greens, themes, cup sizes, menu tee picker, and stars kept in the browser (README on `main`; TypeScript does not implement this yet)

Named in the visual brief, not present in code:

- Larger environment to navigate
- Hazards such as bombs or dynamite, black holes, magnets, swinging panels, and moles

Not stated for this title:

- Single-switch controls
- Voice or microphone play
- Cloud save, accounts, or leaderboards
- Lovable hosting

---

## Proposed ideas (not confirmed by Mal)

- Keep a three-hole playable build on `main` until the 40-hole tour is fully wired
- Drive cup sensors, par, and HUD labels from hole data instead of hard-coded hole 1-3 values
- Prompt for the camera on first load if hand tracking should be the default, with drag aiming as fallback
- Match the third weapon more closely to a drag-back catapult if that remains the site fantasy
- Cache MediaPipe WASM and models locally, as Box3D is already vendored
- Add a lockfile so CI and Pages builds are reproducible
