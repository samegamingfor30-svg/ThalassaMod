# Changelog

## 0.4.0 - The underground layer
- **Underground layer** (option B of the design discussion): a hidden second layer under the map with tunnels, ironstone lodes and pressure-crystal geodes. Mindustry loads one map with one floor per tile, so the layer is data held by the mod, generated from a seed in the map rules: identical after every load, no extra save data.
- **Sonar Scope**: shows the layer inside a 16-tile radius (tunnels, deposits, creatures below) with a sweeping dish and sonar pings.
- **Deep Bore** (3x3, Reinforced): Mindustry's Drill with its ore lookup pointed at the layer; placeable only over a deposit found with a scope. Ironstone from lodes, pressure crystal from geodes (a second source of crystal besides the refinery).
- **Burrowing creatures: Burrow Worm and Abyss Shark.** Underground they cannot be targeted or hit and are drawn only inside a Sonar Scope. They hunt the nearest building, choose a free open spot 2-5 tiles from it, shake the ground for 2-2.75 s (tremors and a red ring, visible without a scope), surface with an eruption, bite, and dive back to heal after losing 35-50 % health or after 7-10 s. Implemented as two unit types per creature swapped by `BurrowAI`; health carries over.
- **New sector 004 Hollow Shelf** (capture at wave 20): first dark sector (rules lighting; light from the core, scopes, bores, anemones and sea trees), underground layer, worms from wave 3, sharks from wave 8, shark guardian at the end. Sector 003 Sunken Ridge's planet neighbour.
- Settlement Core emits light (only visible on dark sectors).
- 003 Sunken Ridge: last waves eased (stalker stream capped at 5 per approach, guardian shields 160 -> 100) after one simulated run dropped the core to 21 %.
- Game test: 250 checks, including scope radius, Deep Bore placement and mining, a shark that cannot be hurt underground, warns 165 ticks, surfaces next to a building, is shot, dives and is killed, a burrowed worm surviving save/load, and a full simulated run of 004.

## 0.3.2 - Reef life, wall ores, planet colours
- **Colours follow the planet's art direction:** pale aqua-white sand, turquoise living reef floor, violet coral reef walls; the deep stays dark blue.
- **Seabed life (decoration):** Coral Cluster (white branching, turquoise plate, violet tube), Sea Fan, Kelp, Giant Clam, Glow Anemone, and the **Abyssal Sea Tree** (vanilla TreeBlock: solid, canopy drawn above units, grows only against abyssal rock faces so it never closes a lane). Placed by biome. Anemones and sea trees emit light where a sector uses lighting.
- **Ores in walls (Erekir style):** Aquatic Ore veins in coral walls, Ironstone veins in rock walls, on wall faces next to open floor. Mined by the new **Wall Borer** (vanilla BeamDrill, no power) or by hand with the Tide Drone (now mines walls too).
- Game test: 200 checks (wall veins and decoration per sector, Wall Borer mining, paths still open).

## 0.3.1 - Bug fix
- **Fix (campaign maps unplayable, "wrong texture folder" on every tile):** terrain sprites (floors, ores, walls, boulders) moved from `sprites/environment/` to `sprites/blocks/environment/`, the only folder Mindustry packs into the environment atlas page that floors are drawn from. The game test now checks this on the jar. 0.1.0 and 0.2.0 have the same bug.

## 0.3.0 - Prototype (pressure, ocean currents, biomes)
- New sector **003 Sunken Ridge** (capture at wave 20): ridge top, gravel slope, wide high-pressure abyssal plain, two ocean currents. New features are introduced per sector; 001/002 are unchanged.
- **Biomes**: Shallow Shelf (low pressure), Continental Slope (moderate pressure, currents), Abyssal Plain (high pressure, rich ironstone veins). Every THALASSA floor belongs to one biome.
- **Regional pressure** (active from 003, rules tag `thalassa-pressure`): buildings have a rating (Standard / Reinforced / Deep-Sea Rated); one level too deep = 50 % speed, two = 25 %. Shown before building: coloured zones while placing, a readout at the cursor (PC), the rating in each block's description, and a red marker on slowed buildings.
- **Ocean currents** (current floors with fixed direction and strength): push units that do not fly; tubes run 25 % / 50 % faster with the current and 20 % / 40 % slower against it; bubble capsules are faster downstream; feed the new Current Sifter.
- New blocks: **Pressure Tube** (Reinforced), **Current Sifter** (mineral residue from a current, no input), **Deep-Sea Drill** (Deep-Sea Rated). New floors: Slope Gravel, slope and deep current channels.
- The Aquatic Conveyor is now drawn and named as a glass **Pneumatic Tube** (same internal name, saves unaffected).
- Campaign sectors moved to neighbouring globe tiles (001 = 15, 002 = 170, 003 = 63); 0.2.0 had placed 002 far from 001.
- Game test extended to 189 checks (pressure and current effects measured in the running game, sector 003 generation and a full simulated run).

## 0.2.0 - Prototype (campaign + basic defense)
- Planet **THALASSA** (own campaign, ocean globe) with campaign *The Abyssal Frontier*: sectors **001 Arrival** (capture at wave 15) and **002 Coral Shelf** (wave 20, two enemy approaches). Maps are generated from fixed seeds by `SeabedGenerator` (open lane from every spawn to the core, starter ore next to the core).
- Research tree rooted at the new **Settlement Core**; only THALASSA items are used, every objective is reachable. THALASSA content is shown on THALASSA only; vanilla content is hidden there.
- **Tide Drone** core unit: builds and hand-mines aquatic ore (fixes 0.1: vanilla builder units cannot hand-mine mod ores).
- Seabed terrain: Seabed Sand, Coral Floor, Shelf Rock, Abyssal Silt, three natural walls, Coral Boulder.
- Logistics: Aquatic Conveyor, Underwater Junction, Aquatic Router (THALASSA had no conveyors of its own).
- Turrets: **Harpoon**, **Riptide**, **Pressure Lance**; Ironstone Wall and Large Ironstone Wall.
- Enemies: **Reef Stalker** (hover swarm) and **Iron Crab** (armoured walker); wave sets for both sectors.
- Thai translation (`bundle_th.properties`) for all content.
- New `tools/run-game-test.sh`: loads the jar in a real headless Mindustry game loop and checks content, research tree, sector generation, turret hits, wave pathing, capture, a full simulated run of both sectors, live capsule flight and a real save/load round trip (149 checks). Also added to the GitHub Actions build.
- New `tools/build-desktop-jar.sh` (PC test jar without Gradle) and `tools/render_sector_previews.py`.
- Behaviour change: in custom games, pick the planet THALASSA (or Any) in the rules to see THALASSA blocks.
- Known: not yet tested with graphics (sprites, globe, landing animation, UI); Android jar only via Gradle/GitHub Actions.

## 0.1.0 - Prototype (foundation)
- Project scaffold from the official MindustryJavaModTemplate, pinned to Mindustry v160.8, GitHub Actions build + release workflows.
- Items: Aquatic Ore, Ironstone, Mineral Residue, Pressure Crystal.
- Ores: Aquatic Ore, Ironstone Ore.
- Blocks: Aquatic Drill, Ore Processor, Pressure Crystal Refinery, Basic Storage.
- Aqua-Pneumatic Transport (point-to-point): Bubble Loader, Bubble Receiver, Pressure Capsule; capsule state is saved with the building.
- First-pass pixel art for all of the above, English bundle.
- Headless checks: HJSON parse test and capsule save/load test.
- Known: transport flight logic and rendering still need an in-game test; no planet, tech tree or enemies yet.
