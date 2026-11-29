# DEAD AIR milestones (Unity build)

Every milestone ends with something you can **play in the headset**. Follow the loop in `docs/WORKFLOW.md` (spec, grey-box, debug hooks, self-check, critics, playtest, lock). Work top to bottom. The order follows the current plan: map plus core loop first, then an online test with friends. The **Gates** are real playtests: if a gate fails, fix it before moving on.

Status key: `[ ]` not started, `[~]` in progress, `[x]` done.

---

## Phase 1: Prove the fear (grey boxes only)

### [ ] M0. Project setup
Do Part A of `docs/WORKFLOW.md`: a Unity 6 URP project at `unity/DeadAir`, Meta XR SDK, OpenXR + Quest, Unity MCP + Meta MCP extension, Blender MCP, Git LFS.
**Done when:** Claude can list the Unity and Meta MCP tools, an empty scene runs in the Quest over Link, and `.gitattributes` tracks `*.fbx *.blend *.png *.wav *.ogg *.psd` with LFS.

### [ ] M1. One player in a grey-box station + debug panel
- Meta camera rig, hands and controllers from the Meta building blocks. Gorilla Tag-style arm movement: eye height 0.65 m, only the hands collide. Comfort vignette option.
- Grey-box WKRT map from the floor plan Brandon OKs first: maze-like, 2 floors, stairs, drops, catwalks, vents, real station rooms (cubes only, doors 2.35 m).
- Player model placeholder: a CRT head on a short torso, no legs.
- **Debug panel** (wrist menu in VR, plus F-keys in the Editor). Every later milestone adds buttons here:
  - Teleport to any room or floor
  - Become monster / become survivor
  - Fix any TV instantly, or set how many are fixed
  - Get caught, put me in a booth, free me
  - Power the exits now
  - Show FPS and frame time
**Done when:** you can climb and run through the whole grey-box map in the headset, and every debug button you can already use works.

### [ ] M2. Two players, synced (networking choice locked)
- Pick **Photon Fusion + Photon Voice** (the design doc's pick) or Unity Netcode + Vivox, and record the choice here.
- Two headsets in one room: heads and hands synced. Live proximity voice. Nothing recorded.
- Lobby join by room code.
**Done when:** two friends can join with a code, see each other's hands, climb around together and talk.

### [ ] M3. The monster chase
Proposed first-test numbers (waiting for Brandon's OK): 1 monster vs 4 survivors.
- One player is the monster. Survivors are as fast as the monster in the open, so the monster wins by cutting corners, not by raw speed.
- Chase spaces: loops around furniture, survivor-only vents, doors survivors can slam.
- Survivors feel the monster coming through rumble and footsteps (no meter on screen).
**Done when:** in a 2-player test, being chased is scary and fun, and a good survivor can escape a chase by using the map.

### [ ] M4. Catch + broadcast booths
- The monster catches a survivor and carries them to a "broadcast booth" (glass booth with a glowing handle).
- While carried, the caught player's view fades to a TV screen (no forced camera movement, for comfort).
- A teammate frees them by pulling the handle. Proposed: after 60 s in a booth, that survivor is out.
**Done when:** in a 3-player test, a caught friend gets rescued at least once, and everyone understands what happened without being told.

### [ ] M5. Fix the TVs
- Proposed: 6 broken TVs and tape decks around the map. Hold to fix, with a squeeze timing check. A miss makes a loud spark the monster can hear.
- Shared progress shown in the world (for example lights on the exits), not as text.
**Done when:** a new player figures out how to fix a TV within one match, and missing a timing check feels risky.

### [ ] M6. Exits + win/lose
- When every TV is fixed, the exits power up (proposed: 2 exit doors, with static, an ON AIR light and red exit glow).
- Any survivor escaping = survivors win. Everyone caught = monster wins.
- End-of-match replay built from movement data only (no voice).

> **GATE 1: First friends match.** 4+ players, grey boxes, 3 matches in a row. Pass if people scream during chases, rescue each other, and want to play again. Write notes with `docs/PLAYTEST.md`.

---

## Phase 2: Make it look and sound like DEAD AIR

### [ ] M7. Style lock
- Brandon has picked **Grounded 94** (realistic grime, Quest 2 friendly, VHS look on the camcorder only).
- Claude rebuilds one room in that style and Brandon OKs it. Claude fills in `docs/STYLE.md` and marks it **LOCKED**.
**Done when:** `docs/STYLE.md` is locked and the room runs at 72 fps on Quest 2.

### [ ] M8. Art pass (Blender via MCP)
- Rooms and props for the whole map, the survivor model (CRT head, short torso) and the monster. Brandon reviews and edits models.
- Baked lighting, occlusion culling, and texture atlases.
**Done when:** every room has final art, and the game holds its frame budget on Quest 2 in the busiest room with a full lobby.

### [ ] M9. Scares
- The monster's look and sounds (original design, not decided yet).
- Small wrong details around the station: a clock stuck on one minute, a phone ringing on a dead line, monitors that show you a beat late.
- What the camcorder does in this mode (not decided yet).

### [ ] M10. Audio
Follow `docs/AUDIO.md`: station hum, spatial footsteps, monster sounds, TV repair sounds and sparks, the exit power-up, and the station announcer.

> **GATE 2: Scare test.** Play with people who haven't seen it. Pass if they jump at least once, go quiet when the hum cuts out, and talk about a chase afterwards. Run `scare-director` on the playtest notes.

---

## Phase 3: Make it safe, full and shippable

### [ ] M11. More maps or modes
Pick from: a second map, the rooftop as a mode, or Turn the Tables / hidden-Host as extra modes. Brandon chooses.

### [ ] M12. Safety and moderation
Mute, block and report within 2 clicks from the wrist. Personal space bubble (30 cm). Auto-mute after 3 reports. Name filter. Under-13 accounts get friends-only voice by default (Meta age signals). Lower Intensity toggle.

### [ ] M13. Tutorial
A short friendly training tape with bots that teaches climbing, fixing a TV and rescuing from a booth.

### [ ] M14. Accounts, cosmetics, store
Meta Platform SDK (login, friends, in-app purchases), a PlayFab-style backend, 10 to 15 starter cosmetics. Real-money prices are shown and there are no loot boxes.

> **GATE 3: Closed beta.** 20+ outside players on a private Horizon Store channel for a week. Track matches, session length, win rates and where people quit. Fix the top 3 problems.

### [ ] M15. Launch prep
Store page, trailer from the clip moments, creator keys for 10 to 20 VR YouTubers and TikTokers, and a privacy policy review.

---

## Decisions log
Write small decisions Claude made on its own here, with the date, so Brandon can review them.

- 2026-11-20: Real game moves to Unity 6 + Meta XR SDK, with art in Blender. The WebXR build stays as a quick idea sandbox.
- 2026-11-29: Main mode switched from hidden-Host social deduction to fix-and-escape (one monster vs survivors). Milestones M1 and M3 to M15 rewritten to match. Turn the Tables and hidden-Host are shelved as possible later modes.
