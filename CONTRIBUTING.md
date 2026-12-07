# Contributing

- Never reference a Mindustry class, method or content field you have not verified against the pinned version (`mindustryVersion` in `build.gradle.kts`). `javap` on the release's `dependencies.jar` is enough.
- Prefer HJSON for plain content; use Java only for custom logic. Keep registration separate from runtime behaviour.
- Android is the primary target: no desktop-only APIs, no per-frame allocations, no global scans in `updateTile`.
- Run `tools/run-game-test.sh` (and `tools/run-headless-tests.sh`) before opening a pull request, and say in the PR what you did and did not test in the actual game with graphics.
- New content needs a name in `assets/bundles/bundle.properties` and `bundle_th.properties` (the game test fails on a missing English name).
- Sprite files go under `assets/sprites/<category>/` without the `thalassa-` prefix (the game adds it). Terrain (floors, ores, natural walls, props) must be in `assets/sprites/blocks/environment/`, or the game cannot draw it.
