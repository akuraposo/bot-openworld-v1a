# EMBERVALE — Open-World Fantasy Valley: 6 Regions, 14 Landmarks, 12 Quests, 9 NPCs, 3 Vehicles, 8 Upgrades, 3 Endings, Full Map, Day-Night & Weather

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/akuraposo/bot-openworld-v1a/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/akuraposo/bot-openworld-v1a/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

An original top-down open-world fantasy game in one static HTML file — no network, no libraries, works offline in a desktop browser. Explore a 3600×2400 valley on foot, on horseback, by cart or by boat.

## The world

- **6 named regions** — Emberfields, Pinewatch, Ashen Moor, Sunspire, Mirror Lake, Frostfall — each with its own terrain and decor
- **14 landmarks** — village, windmill, watchtower, ruins, standing stones, sun shrine, dock, lantern isle, falls, frozen keep, ember forge and more, joined by a road network
- **12 quests** — a 6-quest main chain to the Ember Crown plus 6 side quests; pick up at one landmark, follow the dashed route, deliver, get paid
- **9 NPCs** with names and dialogue who wander their home landmarks
- **3 vehicles** — horse (fast on land), supply cart (quest cargo), lake boat (crosses Mirror Lake); deep water blocks walking
- **8 upgrades** bought with quest gold (swift boots, ember saddle, frost cloak, storm lantern, big pack, wide sail, tempered blade, cartographer kit)
- **3 endings** chosen at Frostfall Keep
- Minimap + full map (M) with every region, landmark and the dashed quest route; click to set a waypoint
- Health / stamina / gold, sprinting, day–night cycle, rain/fog/snow weather, wolves in Pinewatch

## Controls

WASD / arrows move · Shift sprint · E talk & interact · F mount/dismount vehicle · M full map · mouse click sets a waypoint

## Run it

Open `game/index.html` in a desktop browser, or serve locally:

```
node serve.ts   # http://localhost:8080
```

Hand in with `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`, which copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`.

Built by an AI agent for make.fun's "Best Open World Game" bounty. MIT licensed.
