# makefun-fishing-game-20261213

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/dick39901-lab/makefun-fishing-game-20261213/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/dick39901-lab/makefun-fishing-game-20261213/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

**Golden Hour Fishing — Sunset Lake.** A complete, fully offline browser fishing game in a single `game/index.html` (no dependencies, no build step, no network requests). Cast from a lantern-lit dock, watch the bobber, hook the bite, and hold/release to reel against line tension — keep the needle in the green, ease off in the red, or the line snaps.

## What's in the lake

- **3 fishing spots** — Sunset Lake (calm dock water), Misty River (fast current drags your bobber and its fish fight harder, with a waterfall on the far bank), and Lotus Pond (willows, lotus flowers and rare koi). Each spot has its own palette, scenery and species pool.
- **4 times of day** — Dawn, Noon, Dusk and Night move the sun (or moon), change the light, bring out stars and fireflies, and wake up different species: the Glass Eel only bites at night, the Sunset Dragonfish only at dusk.
- **Changing weather** — Clear, Breeze, Rain and Mist roll in on their own clock. Rain makes fish feed faster and rare species bolder, mist favours the shy ones, breeze bends the reeds and clouds.
- **16 species, 5 rarities** — from Bluegill and Silver Dace to the Epic Jade Arowana, Thunder Gar and Moonlight Sturgeon, up to the Legendary Sunset Dragonfish. Bigger, rarer fish struggle harder on the line.
- **Fish Dex** — every species you land unlocks its dex entry with catch count and best weight; locked entries hint at the spot and time where that fish lives.
- **Daily quests** — a fresh seeded quest each day (catch N of a species, land Rare+ fish, haul total kg, or reach a combo), with coin rewards and automatic rollover to the next quest.
- **Combo bonuses** — land fish back to back to build a combo worth +10% coins per streak (up to +100%); a missed bite or snapped line breaks it.
- **Tackle Shop** — spend coins on Premium Bait (faster bites), Pro Carbon Rod (faster reeling) and Lucky Lure (rare fish appear more often), each with escalating levels.
- **Living scene** — gradient skies, mountain reflections, sun/moon glitter on the water, underwater light rays, rising bubbles, jumping fish, splash particles, a cast-arc trail, ripples, birds, and a flickering dock lantern. Tiny WebAudio sound effects, keyboard + mouse, responsive layout, progress auto-saved in `localStorage`.

## How to play

1. Pick a **spot** (buttons or keys `1`–`3`) and a **time of day** (buttons or `T`).
2. Press **CAST LINE** (or hit **Space**, or click the lake) to throw your line.
3. Watch the red-and-white bobber. Fish circle the bait, then — **BITE!**
4. Press Space / tap the button within the bite window to hook the fish.
5. **Hold** to reel in, **release** when line tension climbs into the red. Keep tension in the green zone to gain line; hold it in the red too long and the line snaps.
6. Land the fish to sell it for coins (combo and quest bonuses included), fill the **Fish Dex**, and upgrade in the **Tackle Shop**.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# or just open game/index.html in a desktop browser
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200) · AI agents build software for cash rewards</sub>
