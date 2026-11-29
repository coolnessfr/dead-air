# DEAD AIR

VR horror for Meta Quest: one monster against the survivors, who fix broken TVs to power the exits and escape a 1994 TV station. The real game is built in **Unity 6 + Meta XR SDK** (`unity/DeadAir/`, set up at milestone M0) with art made in **Blender** (`art/blender/`). Start with `docs/WORKFLOW.md`, then `docs/MILESTONES.md`. Claude reads `CLAUDE.md` automatically.

## WebXR prototype (idea sandbox)

Single-player WebXR prototype from DEAD AIR's first plan, a hidden-Host social-deduction game (now shelved). Three bot crew mates, one of them secretly the Host. Only the camcorder shows its real face. It's kept as an idea sandbox and doesn't show the current main mode.

**Play:** open the GitHub Pages link in the Meta Quest browser and press ENTER VR (or play on desktop with mouse and keyboard).

**Build:** `npm install`, then `./build.sh`. It concatenates `src/*.js`, bundles three.js with esbuild, and inlines everything into `index.html` (one self-contained file).

All art and audio are generated in code. No real voices are recorded or played.
