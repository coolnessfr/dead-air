# DEAD AIR: rules for Claude

DEAD AIR is a multiplayer VR horror game for Meta Quest, set in WKRT Channel 9, an abandoned 1994 TV station. One player is the monster and the rest are survivors. Survivors fix broken TVs and tape decks to power up the exits and escape. Pitch: *easy to play, hard to escape.*

- Design doc: https://claude.ai/artifact/SPgEKf1ftrqq5Ha9bnjhek. It was written for the older hidden-Host plan, so use it for setting, tone and safety ideas only. Rules and numbers for the current game live in `docs/MILESTONES.md`.
- How we build: `docs/WORKFLOW.md`. Read it before starting any milestone.
- What we're building next: `docs/MILESTONES.md`. Work on the first milestone that isn't done.
- How it looks: `docs/STYLE.md`. How it sounds: `docs/AUDIO.md`.

## Working with Brandon (read first)

Brandon isn't a game developer. These rules come before everything else in this file.

- **Only change what Brandon explicitly asks for.** If you notice other issues (from playtests, videos or reviews), list them at the end of your message and ask before changing anything.
- **When he isn't sure what he wants,** give 2 or 3 simple options with a recommendation instead of guessing.
- **One thing at a time.** Keep messages short and plain, with no jargon.
- **Brandon owns the art.** He reviews and edits models in `unity/DeadAir/Assets/Art/` and the Blender sources in `art/blender/`. Leave them alone unless he asks. Claude writes all the code.
- **He says when he's editing a scene.** Don't touch that scene until he says he's done.

## Current direction (as of 2026-11-29)

- **Goal:** a viral but genuinely good VR horror game for Quest, for a Gorilla Tag-style audience with lots of kids. Real fear plus chase fun, depth, replayability and moments worth clipping.
- **Main mode: fix-and-escape.** Plays like Flee the Facility, but every name, map, asset and look is our own. One monster against the survivors. Survivors fix broken TVs and tape decks (a noisy timing minigame). The monster carries caught players to "broadcast booths" and teammates rescue them. When every machine is fixed, the exits power up.
- **Shelved ideas:** "Turn the Tables" (find 3 tapes, bring them to the transmitter, then hunt the monster with the camcorder flash) and the first plan, a hidden-Host social-deduction mode (the WebXR prototype). Keep modes swappable so either can come back later.
- **Map:** maze-like with 3D verticality (2 floors, stairs, drops, catwalks), real station rooms with a purpose, and vents. Not centered on one big room. Brandon OKs a floor plan before any rough test.
- **Order:** map plus core loop test first, then a simple online playtest with friends (room code, e.g. Photon).
- **Movement:** Gorilla Tag style. Eye height 0.65 m, and only the hands collide. Player model is a CRT head on a short torso, no legs.
- **Art:** "Grounded 94" (realistic grime), Quest 2 friendly, VHS look on the camcorder only. Realistic and polished; free CC0 scanned assets are OK.

## Where things live

| Path | What |
|---|---|
| `unity/DeadAir/` | The real game. Unity 6 LTS, Meta XR All-in-One SDK, URP, Android/Quest. |
| `art/blender/` | Blender source files (`.blend`). Exports go to `unity/DeadAir/Assets/Art/`. |
| `src/`, `index.html`, `build.sh` | WebXR prototype (three.js). Use it only to try an idea quickly. Don't port its code; port the *idea*. |
| `docs/` | Workflow, milestones, style, audio, playtest notes. |
| `.claude/agents/` | Critic reviewers: `tough-critic`, `scare-director`, `kid-check`. |

## Hard rules (never break these)

1. **No real voices are ever recorded, stored or replayed.** Kids play this. Voice is live-only. Any monster or station voice uses pre-made lines, the radio filter or a live voice changer. Replays and clips carry no player voice.
2. **Original designs only.** Don't copy faces, characters, names, silhouettes, maps or music from existing games or analog horror series.
3. **Quest performance budget:** 72 fps on Quest 2 and 90 on Quest 3. Use baked lighting and low-poly rooms. VHS effects go on screens and the camcorder only, never full-view (it causes motion sickness).
4. **Use the Meta XR SDK's building blocks** (camera rig, hands, grab, locomotion) through the Meta MCP tools. Don't hand-write VR rigs or grab scripts.
5. **Kid-readable.** A new 10-year-old should understand any feature within one match, without reading text.
6. **No pay-to-win and no loot boxes.** Only cosmetics are for sale. Monsters and modes are earned.

## How to work

- **Plan first.** Before building a milestone, write or update its spec in `docs/MILESTONES.md`. Ask Brandon questions (with the ask-user-question tool) only for real choices, and make small decisions yourself.
- **Every milestone ends playable** in the headset. Don't stack two unfinished milestones.
- **Build your own debug tools first** (see the Debug panel in `docs/MILESTONES.md` M1). You can't play at 72 fps, so add ways to jump straight to any moment instead of playing up to it.
- **Check your own scenes.** After placing props, check from at least two camera angles that nothing floats, clips or sits at the wrong scale (1 Unity unit = 1 m; doors are 2.35 m on purpose).
- **Run the critics before calling a milestone done:** `tough-critic`, `scare-director` and `kid-check`. Fix what they flag or write down why not.
- **Explain bugs after fixing them,** in one or two lines in the commit message, so Brandon learns why it happened.
- **Keep the docs current.** If a decision changes, update the doc in the same commit.

## Commands

- Unity: drive the Editor through the Unity MCP tools (`Unity_ManageScene`, `Unity_ManageGameObject`, `Unity_ReadConsole` and others) and the Meta MCP extension tools.
- Blender: drive Blender through the Blender MCP tools. Save the `.blend` file before running code in Blender.
- WebXR prototype: `npm install && ./build.sh`, then open `index.html`.
