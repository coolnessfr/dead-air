# DEAD AIR style rulebook

**Status: DRAFT. Not locked.** Brandon picked **Grounded 94** (realistic grime, Quest 2 friendly, VHS look on the camcorder only; free CC0 scanned assets are OK). The page locks at milestone M7 after he OKs one rebuilt room in that style.

## Fixed rules (from the design doc)

- **The idea:** a normal 1994 workplace, filmed badly, with one thing wrong. Fear comes from low detail, wrong details and silence.
- **Palette:** sodium orange `#ff9a3a`, fluorescent green-white `#e9f2dc`, CRT blue `#2b3a6b`. Darkness is a real black `#000000`.
- **Type:** Courier-style monospace for every slate, label, LCD and menu, like a 1994 typewriter or station slate.
- **Wrong details:** doors are 2.35 m (10% too tall). Some family photos have smudged faces. One hallway is a step too long. One clock reads 3:33.
- **The monster is original.** Its design isn't decided yet. It must not look like any existing game or analog horror monster.
- **Survivors:** a CRT head on a short torso, no legs (Gorilla Tag-style movement, only the hands collide).
- **VHS layer:** grain, tracking lines, chroma bleed and the timestamp `NOV 19 1994 11:47 PM`, on screens and the camcorder only. Never on the player's full view.
- **Don't copy** any existing analog horror character, face, mascot or logo.

## Quest budgets

| Thing | Budget |
|---|---|
| Frame time | 13.8 ms (72 fps) on Quest 2, 11.1 ms (90 fps) on Quest 3 |
| Draw calls in view | under 150 |
| Triangles in view | under 300k |
| Survivor model | about 5k triangles, one 512 px texture atlas |
| Monster | about 8k triangles, one 1k texture atlas |
| Room prop | 50 to 1,500 triangles, sharing 1k atlases per room |
| Lighting | baked lightmaps, with at most 1 or 2 real-time lights (flashlight + one effect) |

## Locked look

*(Filled in at M7: Grounded 94 details, shader settings, material list, lighting recipe, prop modelling rules, menu and UI look, reference screenshots.)*
