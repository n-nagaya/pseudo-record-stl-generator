# Pseudo Record Generator — Codex project guidance

## Project purpose
This is a research prototype for generating 3D-printable pseudo-record discs used to study whether functional nail tips can enhance vibration perception at the fingertip or finger pad.

The immediate goal is not faithful audio reproduction. The goal is to generate controlled geometric vibration stimuli whose parameters can be changed systematically and exported as STL for Formlabs Form 4 printing.

## Current implementation
- Single-file browser application: `index.html`
- No build system and no external dependencies
- Opens directly in Chrome, Edge, or Safari
- Generates a binary STL entirely in the browser
- Saves and loads no server-side data

## Current geometry model
- Disc-shaped base with a center hole
- Independent outer and inner margins
- Archimedean spiral groove
- Groove profiles: V, round, square
- Lateral sinusoidal modulation of the groove centerline
- Modulation modes: constant, chirp, stepped, none
- Approximate stimulus frequency:
  `cycles_per_revolution * rpm / 60`

## Parameter definitions that must not be changed silently
- `outerMargin`: radial distance from the outer rim to the outermost groove
- `innerMargin`: radial distance from the center-hole edge to the innermost groove
- `pitch`: radial advance of the spiral per revolution
- `cpr`: cycles per revolution, not frequency in Hz
- `rpm`: assumed rotational speed used only for the displayed frequency estimate
- `amp`: lateral modulation amplitude of the groove centerline

## Research constraints
- Prioritize controlled stimuli over realistic record reproduction.
- Keep all dimensions in millimetres.
- Do not claim that a parameter exactly reproduces an acoustic vinyl record unless the geometry actually does so.
- Do not assume that a mathematically present micro-groove is printable. Warn about printer resolution and post-processing limits.
- Human-use safety and biocompatibility are outside this generator and must remain clearly separated from geometry generation.

## Coding rules
- Keep a no-install, single-file version working unless explicitly asked to introduce a framework.
- Preserve STL export after every change.
- Validate geometry before export: the outer groove radius must exceed the inner groove radius.
- Avoid large memory regressions. Binary STL generation currently stores triangles in memory.
- Keep Japanese UI text concise and technically accurate.
- Do not remove parameter JSON export.
- When changing parameter meaning or defaults, update `README.md` and `HANDOFF.md`.

## Verification checklist
After changes:
1. Open `index.html` locally in a browser.
2. Confirm preview updates when inner and outer margins change.
3. Confirm invalid margins prevent STL export.
4. Export an STL using the defaults.
5. Confirm the STL can be imported into a slicer or mesh viewer.
6. Confirm JSON settings export contains all current controls.
7. Check the browser console for errors.

## Preferred next architecture change
Before adding many more features, refactor the JavaScript into clearly named sections or modules while retaining a distributable single-file build. Add lightweight automated tests for parameter validation and frequency calculations.
