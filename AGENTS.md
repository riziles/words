# AGENTS.md

Guidance for coding agents working on this repository.

## Project Overview

This is a **zero-build, single-file** interactive 3D web app (`index.html`) recreating the shaggy dog in `words-avatar.webp` using Three.js (`0.169.0` via `unpkg.com` import map) and the Web Audio API.

- Keep it self-contained in `index.html` with no bundler or npm dependencies unless explicitly requested.
- Preserve deterministic grooming via the seeded PRNG (`rand()` / `mulberry32`) so visual changes are reproducible.

## Code Architecture (`index.html`)

- **Scene & Lighting**: Golden-hour gradient sky dome (`skyTexture`), PMREM environment lighting, additive sun halo, warm key light with soft shadows, dual golden backlights (`rim`, `rimR`), cool sky fill, and a shadow-catcher floor (shown in `full` view).
- **Fur Engine (`FurBuilder`, `scatterLocks`)**:
  - Generates tapered, closed-tip tubular strands into batched `BufferGeometry` meshes with vertex-color root-to-tip AO.
  - Supports sinusoidal S-waves, helical curls, multi-strand lock clumping (`clump`), custom directional flow (`flowFn`), and spatial/angular exclusion (`avoid`, `blockDir`).
  - `makeFurMaterial()` injects a Fresnel golden-hour rim glow via `onBeforeCompile`.
- **Rig / Pivot Hierarchy**:
  - `dog` (root — handles whole-body dance bounce/sway)
    - `bodyG` (torso, chest, neck, haunches, connected legs, paws, body fur)
    - `tailG` (pivoted at `P_TAIL` — tapered core + 3-layer wavy fur plume)
    - `headG` (pivoted at `P_HEAD` — skull, muzzle, sculpted nose, recessed eyes, mouth/lips/canines, jaw, head/face/beard fur)
      - `earLG`, `earRG` (pivoted at `P_EAR_L`, `P_EAR_R`)
      - `tongueG` (pivoted at `P_TONGUE` — rounded grooved paddle)
      - `santaHatG` (pivoted at `P_HAT` — curved red velvet cone using Z-axis frame, plush brim, pom-pom)
- **Audio (`christmasSynth`)**: Lookahead Web Audio API scheduler synthesizing lead melody, oom-pah triangle bass, and bandpass-filtered sleigh bells at `DANCE_BPM = 138`.
- **Animation (`tick`)**: Smoothly blends (`danceMix`) between gentle idle motion and beat-synced dancing, plus falling snow (`snowPoints`) when `santaMode` is active.

## Visual Verification Workflow

Always visually inspect renders after modifying geometry, fur, lighting, or camera framing.

1. Start a temporary local server and capture headless Chrome screenshots using `?still=5`:
   ```bash
   python3 -m http.server 8765 &
   SERVER_PID=$!
   sleep 1
   "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
     --headless=new --enable-webgl --use-gl=angle --use-angle=metal \
     --window-size=800,800 --virtual-time-budget=10000 \
     --screenshot=/tmp/check_avatar.png "http://localhost:8765/index.html?view=avatar&still=5"
   kill $SERVER_PID 2>/dev/null || true
   ```
2. Useful views to check:
   - `?view=avatar&still=5` (compare directly against `words-avatar.webp`)
   - `?view=three&still=5` (check muzzle, jaw/tongue clearance, ear coverage)
   - `?view=full&still=5` (check legs, ankles, paws, and tail)
   - `?view=avatar&santa=1&still=5` (check Santa hat fit, snow, and UI pills)
   - `?bare=1&still=5` (inspect underlying anatomy without fur)
3. Clean up any temporary screenshots in `/tmp` before finishing.

## Pitfalls to Watch Out For

- **Sweep frame twisting**: `sweep()` uses `X = (1, 0, 0)` as its reference axis. For curves that bend horizontally in the XY plane (like the Santa hat), use a `Z = (0, 0, 1)` reference frame to avoid pinching/twisting at the bend.
- **Wave frequency vs. segments**: Keep `waveFreq` around `0.9–1.25` with `segments >= 8` for long locks so curves stay silky rather than angular.
- **First headless load**: Chrome may time out fetching Three.js from `unpkg.com` on a cold cache if `--virtual-time-budget` is too small; use `10000` (or verify the output PNG is >100KB).
