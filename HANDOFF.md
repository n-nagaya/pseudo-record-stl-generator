# Codex handoff: Pseudo Record Generator

## 1. Research context
This tool belongs to a functional nail-tip research project. The broader objective is to design nail tips that make vibrations from touched objects easier to perceive through the fingertip or finger pad.

The planned experimental progression is:

1. Explore whether a record-like groove can be perceived through a finger or functional nail tip.
2. Replace real records with reproducible 3D-printed pseudo-records to avoid damage and control geometry.
3. Conduct a second experiment using a flat plate driven by a speaker at arbitrary frequencies.
4. Compare nail-tip geometries and structures using controlled vibration stimuli.
5. Eventually connect measurement, computational design, fabrication, and surface processing using:
   - KEYENCE VL-800 for 3D measurement and dimensional comparison
   - Formlabs Form 4 for high-resolution fabrication
   - Roland DG VersaSTUDIO BD-12 for UV printing on curved surfaces

## 2. What the application currently does
`index.html` is a standalone browser UI that:

- previews a pseudo-record disc;
- creates an Archimedean spiral groove;
- supports V, round, and square groove profiles;
- supports constant, chirp, stepped, and unmodulated patterns;
- independently sets outer and inner groove margins;
- estimates tactile stimulus frequency from cycles/rev and rpm;
- exports a binary STL;
- exports parameter settings as JSON.

No installation or server is required.

## 3. Current default parameters
- Outer diameter: 80 mm
- Center-hole diameter: 7.2 mm
- Base thickness: 2.0 mm
- Outer margin: 3.0 mm
- Inner margin: 8.0 mm
- Spiral pitch: 0.8 mm/rev
- Groove width: 0.45 mm
- Groove depth: 0.22 mm
- Groove profile: V
- Pattern: constant frequency
- Start: 60 cycles/rev
- End: 240 cycles/rev
- Modulation amplitude: 0.12 mm
- Assumed speed: 33 rpm
- Radial segments: 220
- Angular segments: 720

The 8 mm inner margin is an experimental default for the small 80 mm disc. It is not a scaled reproduction of a 12-inch LP.

## 4. Important distinction from a real record
A conventional stereo record uses a nominal V-shaped groove, but its signal is represented through wall motion and complex microscopic geometry. The current generator only modulates the groove centerline laterally. It is therefore a controlled tactile-stimulus generator, not a faithful audio-record model.

## 5. Known limitations
- Preview is an approximate 2D rendering, not the actual STL mesh.
- STL generation allocates the final binary buffer directly, but the maximum segment settings can still require hundreds of MB.
- The top surface uses an adaptive polar mesh whose constrained edges follow every groove shoulder and groove bottom. It remains a faceted approximation rather than an exact CAD boolean sweep.
- High cycles/rev can alias if angular resolution is too low.
- Groove width and depth can be specified below practical printability.
- No STL re-import or watertightness test is built into the UI.
- No parameter file import yet; JSON is export-only.
- No experiment-ID or specimen metadata is embedded into the model.
- The current frequency display assumes constant rotational speed and does not represent linear-speed variation across radius.

## 5.1 Correctness fixes in 2.2
- Chirp and stepped modulation now integrate local cycles/rev, preserving continuous phase and the intended local rate.
- STL export rejects grooves that reach beyond the disc/hole boundary or cut through the base thickness.
- Pitch overlap and angular undersampling are reported as warnings.
- A zero-diameter center uses triangle fans instead of degenerate center quads.
- Binary triangles are serialized directly into the STL buffer to avoid a large intermediate object graph.

## 5.2 Continuous-groove mesh fix in 2.3
- Replaced the uniform radial height-field grid with adaptive angular cross-sections.
- Every V-groove bottom, round-groove profile point, and square-groove wall is explicitly sampled.
- Matching profile points in adjacent angular sections are constrained to share mesh edges, preventing slicers from turning the groove into disconnected capsule-shaped pits.
- Flat regions retain radial subdivision while the groove band concentrates triangles only where the profile needs them.

## 6. Recommended next changes, in priority order

### A. Experimental disc mode
Create a mode that divides one disc into controlled test zones, for example 20, 40, 80, 160, and 250 Hz-equivalent patterns. Include blank control zones and physical separators. This is more useful experimentally than immediately pursuing audio reproduction.

### B. Parameter validation
Add warnings or hard constraints for:
- groove width relative to pitch;
- groove depth relative to base thickness;
- modulation amplitude relative to adjacent groove spacing;
- angular sampling relative to cycles/rev;
- estimated minimum feature size.

### C. Better groove construction
Replace the current height-field approximation with a true geometric groove sweep or robust signed-distance construction. This should improve V-groove fidelity and reduce sampling artifacts.

### D. Experiment metadata
Allow specimen ID, condition name, nail-tip design ID, resin, print date, and notes. Export these in JSON and optionally emboss a short ID onto the disc margin.

### E. Configuration import
Load a previously exported JSON file and reproduce the same model.

### F. Verification utilities
Add:
- estimated wavelength along the groove;
- samples per modulation cycle;
- adjacent-groove clearance;
- approximate mesh memory use;
- simple mesh integrity checks.

## 7. Suggested first Codex task
Read `AGENTS.md`, `HANDOFF.md`, `README.md`, and `index.html`. Do not modify code initially. Explain the current geometry and STL-generation algorithm, identify correctness risks, and propose a staged refactor that preserves the single-file browser application. Then implement only the highest-priority correctness fixes and verify STL export.
