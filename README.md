# THALASSA: The Abyssal Frontier

Total-conversion mod for [Mindustry](https://github.com/Anuken/Mindustry): industrial survival on an alien ocean planet.
**Status: Prototype 0.4.0 (campaign, basic defense, pressure, ocean currents, biomes).** Tested build: **Mindustry v160.8** (still the latest stable release on 2026-12-07).

## What exists in 0.4.0

| Area | Content | Verified how |
|---|---|---|
| Planet | **THALASSA**, its own campaign next to Serpulo/Erekir; globe generator (ocean, reef shallows, islands) | headless game: loaded, landable, start sector = 001 |
| Campaign | **001 Arrival** (15 waves), **002 Coral Shelf** (20 waves, two approaches), **003 Sunken Ridge** (20 waves, pressure + currents), **004 Hollow Shelf** (20 waves, underground, dark) | headless game: generated through `World.loadSector`, waves, capture, save/load |
| Environment | 3 biomes, regional pressure with building ratings, ocean currents | headless game: slowdown / speed-up / drift measured |
| Underground | hidden layer (tunnels, lodes, geodes), Sonar Scope, Deep Bore, burrowing Abyss Shark + Burrow Worm, sector 004 Hollow Shelf (dark) | headless game: reveal radius, bore placement/mining, full burrow cycle, save/load |
| Research | Tech tree rooted at the Settlement Core (logistics, extraction, defense, sectors, items) | headless game: no foreign items, no unreachable objectives |
| Terrain | Seabed Sand, Coral Floor, Shelf Rock, Slope Gravel, Abyssal Silt, slope/deep current channels; Coral / Shelf Rock / Abyssal Rock walls with Aquatic Ore and Ironstone veins | headless game: veins per sector |
| Seabed life | Coral Clusters, Sea Fan, Kelp, Giant Clam, Glow Anemone, Abyssal Sea Tree, Coral Boulder | headless game: counts per sector, lanes stay open; previews via `tools/render_sector_previews.py` |
| Base | Settlement Core, Tide Drone (builder, hand-mines aquatic ore) | headless game |
| Logistics | Pneumatic Tube (glass), Pressure Tube, Underwater Junction, Aquatic Router, Bubble Loader / Receiver | headless game (capsule: live flight, return trip, mid-flight save) |
| Defense | **Harpoon** (1x1), **Riptide** (2x2 spread), **Pressure Lance** (2x2 anti-armour); Ironstone Wall (1x1, 2x2) | headless game: every turret x every ammo hits both enemies |
| Enemies | **Reef Stalker** (fast hover swarm), **Iron Crab** (slow armoured walker) | headless game: spawn, path to the core, attack it |
| Production | Aquatic Drill, Deep-Sea Drill, Wall Borer, Ore Processor, Pressure Crystal Refinery, Current Sifter, Basic Storage | headless game (sifter output measured) |
| Languages | English, Thai (`bundle_th.properties`) | every content name resolved in the headless game (English) |

"Headless game" = `tools/run-game-test.sh`: the real Mindustry v160.8 game loop without graphics (like Mindustry's own tests and dedicated server) loads the mod jar as a normal mod. **Nothing here has been verified with graphics**: sprites, the planet globe, the landing animation and all UI were only checked as images, not in the running game.

### Campaign flow
1. Main menu -> Campaign -> switch the planet to **THALASSA** -> sector **001 Arrival** -> land.
2. The Settlement Core starts with 400 Aquatic Ore. The Tide Drone mines aquatic ore by hand.
3. Research (cheap starter costs): Aquatic Conveyor, Aquatic Drill, Harpoon. Ironstone needs the drill.
4. Waves come from the deep side of the map (east on Arrival). First wave after 4 minutes, then every 90 s. Survive to wave 15 to capture.
5. 002 Coral Shelf unlocks after capturing Arrival and researching Harpoon + Ore Processor. Pressure Lance and the bubble network also need Arrival captured.

### Biomes, pressure and currents (from sector 003)
| Biome | Pressure | What it offers |
|---|---|---|
| Shallow Shelf (sand, coral) | Low | aquatic ore, safe building ground around the settlement |
| Continental Slope (shelf rock, gravel) | Moderate | ocean currents: Current Sifter, faster tubes and capsules downstream |
| Abyssal Plain (silt) | High | richest ironstone veins; the side the Abyssal Machines come from |

**Pressure rule** (sectors with the rule on, currently 003): every building that works over time has a rating. Standard = full speed up to Moderate, Reinforced (Riptide, Pressure Lance, refinery, bubble network, Pressure Tube) = up to High, Deep-Sea Rated (Deep-Sea Drill) = up to Extreme. One level too deep = 50 % speed, two levels = 25 %. Nothing breaks or stops. While placing a block, zones where it would be slowed are tinted orange (50 %) or red (25 %); on PC the cursor shows biome and pressure; slowed buildings get a pulsing red marker.

**Ocean currents** are floor tiles with a fixed direction (arrows appear while placing; drifting streaks always). Units that do not fly drift downstream (about 2.8 tiles/s on a slope current, double on a deep current; walkers half). Tubes: +25 % per strength level with the current, -20 % against it. Capsules: up to +70 % downstream, down to -40 % upstream. Current Sifter: 1 mineral residue per 1.5 s on a full slope current, double on a deep current.

Measured in the headless game: Standard Harpoon on silt 50 % speed, Reinforced Riptide and Deep-Sea Drill 100 %; tube with/against a slope current 125 % / 80 %; Reef Stalker drift 3.6 tiles in 1.5 s; capsule over 13 tiles 81 ticks downstream vs 150 upstream.

### The underground layer (from sector 004)
Every tile has a hidden value below the seabed: rock, tunnel, ironstone lode or pressure-crystal geode. Nothing of it shows until a **Sonar Scope** stands nearby: inside its 16-tile radius the tunnels, deposits (with item icons) and creatures moving below are drawn as a sonar overlay. A **Deep Bore** can only be placed over a lode or geode and then mines it like a normal drill.

**Burrow Worm / Abyss Shark** behaviour: hunt the nearest building underground (untouchable) -> pick a free spot 2-5 tiles from it -> tremors and a red ring on the ground for 2-2.75 s (seen without a scope; with a scope you also see the creature coming and a dashed line to the spot) -> surface with an eruption (worm 30, shark 70 damage around the spot) -> bite (shark 55 x1.8 vs buildings) -> dive after losing 35-50 % health or 7-10 s -> retreat and heal -> hunt again. Defend what you build: they come up next to buildings, not at the core.

Measured: shark untouched while underground, 165-tick warning, surfaced 5 tiles from a building, shot, dived, killed. 004 with the 15-turret test defense: captured, core lowest ~93 % (the test base is compact around the core; a spread-out base will see worms at undefended drills).

### Turrets and enemies
| Turret | Size | Ammo | Role |
|---|---|---|---|
| Harpoon | 1x1 | Aquatic Ore 10 dmg / Ironstone 19 dmg / Pressure Crystal 15 dmg, pierces 2 | cheap all-rounder, range 14 tiles |
| Riptide | 2x2 | Mineral Residue / Ironstone, 5 pellets per shot | short-range swarm killer, range 10 tiles |
| Pressure Lance | 2x2 | Pressure Crystal 75 dmg, ignores armour, pierces 3 | long-range anti-armour, range 27 tiles |

| Enemy | HP | Armour | Behaviour |
|---|---|---|---|
| Reef Stalker | 130 | 0 | hover unit (not flying), fast, short-range barbs, comes in packs |
| Iron Crab | 680 | 6 | walker, slow, pincer cannon with x1.6 damage to buildings |

Armour matters: a Harpoon with aquatic ore does 4 damage per hit to an Iron Crab, the Pressure Lance does the full 75 (measured in the headless game).

### Balance check (headless simulation, not a guarantee of fun)
`tools/run-game-test.sh` plays both sectors start to capture with a simple defense hugging the core, ammo fed continuously and destroyed turrets rebuilt between waves (what drones do in the real game):
- Arrival, 8 Harpoons + 2 Riptides: captured; core never below ~75 %.
- Coral Shelf, 8 Harpoons + 5 Riptides + 2 Pressure Lances: captured; core never below ~75 %.
- Sunken Ridge, same 15 turrets: captured; lowest core health varied from 21 % to 62 % between runs, so 0.4.0 eased its last waves; latest run 62 %.
- Hollow Shelf, same 15 turrets: captured; lowest core ~90 % (see the underground section for why).
Without any defense, the first two Arrival waves reach and damage the core within 10-20 s.

### Production chain
`Aquatic Ore` (hand/drill) + `Ironstone` (drill, tier 2) -> **Ore Processor**: 2 Ironstone -> 3 Mineral Residue -> **Pressure Crystal Refinery**: 3 Residue + 2 Aquatic Ore -> 1 Pressure Crystal -> required for the **Bubble Loader / Receiver** and the **Pressure Lance**.

### Using the bubble network
1. Build a Bubble Loader and a Bubble Receiver (max 24 tiles apart).
2. Feed the loader from a conveyor.
3. Tap the loader, then tap the receiver to link. Tap the same receiver again to unlink.
4. A capsule carries up to 20 items of one type; the loader's info panel shows the cargo.
5. Put a conveyor next to the receiver; it unloads onto adjacent conveyors/containers.

Rules: one capsule per loader at a time; cargo leaves the buffer exactly once at launch and is either delivered or returned (no duplication, no loss while both endpoints live). Receiver full -> capsule waits. Receiver destroyed/invalid -> capsule flies back. Items inside a destroyed building are lost, like in any Mindustry block.

## Important change for custom games / sandbox
From 0.2.0 on, THALASSA blocks belong to the planet THALASSA (that is how Mindustry keeps campaigns apart). In a **custom game** open the rules, section *Planet*, and pick **THALASSA** (or *Any*); with the default Serpulo rules the build menu hides THALASSA blocks. Vanilla blocks are hidden on THALASSA for the same reason.

## NOT implemented yet (planned order)
Next: sector 005, electricity (Mindustry power grid with ocean generators), biological resources and organisms (Voltus Medusa), environmental events, dome defenses, Volt Eel, Leviathan, remaining resources (Abyssal Alloy, Bio-Matter, Lumina, Thermal Core), sector icons, custom sounds. Nothing in this list is stubbed in code; it simply does not exist yet.

## Install
- **Android / PC:** build the jar with GitHub Actions (push this repo, download the `thalassa` artifact from the *Build Mod* workflow) and import `thalassa.jar` from the in-game *Mods* menu. The workflow dexes the jar for Android and then runs the headless game test on it.
- **PC only, without Gradle:** `tools/build-desktop-jar.sh` -> `build/libs/thalassaDesktop.jar` (no Android dex).
- **Local build:** `./gradlew deploy` (JDK 17, `ANDROID_HOME` with build-tools on PATH) -> `build/libs/thalassa.jar`.

## Development
- Mindustry version is configured at the top of `build.gradle.kts` (`mindustryVersion`). When the game updates, bump it, run the checks below, and update this file; compatibility is never assumed.
- `tools/run-game-test.sh [jar]` - the main check (see above). Needs JDK 17+ and downloads the release's `dependencies.jar` and `server-release.jar` once.
- `tools/run-headless-tests.sh` - quick parse test of `assets/content` + capsule save/load unit test.
- `python3 tools/render_sector_previews.py` - renders the maps dumped by the game test to `build/maps/*.png`.
- `python3 tools/gen_sprites.py` - regenerates all sprites (Pillow). Hand-drawn PNGs with the same names can replace them.

## Code map
| Package | What |
|---|---|
| `thalassa.core` | `ThalassaContent` (load order, items, name lookup), `ThalassaConstants` |
| `thalassa.world` | terrain blocks, biomes, `Pressure`, current floors, `EnvironmentManager` (pressure + current rules, overlays), planet/globe generator |
| `thalassa.campaign` | planet, sector presets + waves, `SeabedGenerator` + `SectorLayout`, tech tree |
| `thalassa.industry` | Settlement Core, Tide Drone |
| `thalassa.creatures` | Reef Stalker, Iron Crab |
| `thalassa.transport` | bubble network |
| `assets/content/blocks` | HJSON: ores, drills, crafters, storage, tubes, turrets, walls |

## Conventions and deviations from the original spec (and why)
- **`build.gradle.kts` instead of `build.gradle`**: the official template switched to Kotlin DSL; the project follows the template.
- **Terrain sprites go in `assets/sprites/blocks/environment/`** (floors, ores, natural walls, boulders). Mindustry packs only that folder into the environment atlas page; anywhere else every floor tile shows "wrong texture folder" in game.
- **Sprite file names have no `thalassa-` prefix** (`items/aquatic-ore.png`, not `thalassa-aquatic-ore.png`): the game adds the mod name itself, so a prefixed file would end up as `thalassa-thalassa-...`.
- **Java vs HJSON:** Mindustry runs `Mod.loadContent()` before it parses HJSON. Content that Java systems need while loading (items, terrain, core + drone, creatures, planet, sectors) is Java; standalone standard content (ores, machines, conveyors, turrets, walls) is HJSON and is looked up by name afterwards. The tech tree, which mixes both, is built in the planet's `init()`, the first moment where all content exists.
- **Sector maps are generated, not .msav files**: `ThalassaSectorPreset` uses Mindustry's documented `FileMapGenerator(Map, SectorPreset)` + overridden `generate()` extension point. Each sector is a fixed seed + `SectorLayout`, so it looks the same for everyone; the generator guarantees an open lane from every spawn to the core and starter ore near the core (both checked by the test).
- **Pressure ratings live in Java** (`ThalassaContent.loadPressureRatings`), matched by block name, so HJSON blocks get them too; the rating is appended to the block description at load.
- **The glass Pneumatic Tube keeps the internal name `aquatic-conveyor`** so existing saves still load.
- **Internal planet name is `thalassa-thalassa`** (mod prefix + "thalassa"); players only see "THALASSA".
- **Enemy team is the vanilla Crux team** (red); Mindustry has a fixed set of teams.
- **The Tide Drone exists because vanilla builder units can only hand-mine vanilla ores** (`UnitType.mineItems`); with the 0.1 build, aquatic ore could not actually be mined by hand.
- Only directories that contain real content exist. Folders for later modules (`defense`, `ui`, maps, weather, status, sounds) are added when their first real file lands.
