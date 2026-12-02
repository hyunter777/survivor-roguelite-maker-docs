# Release Notes

## 1.1.0

Released 2026-12-02. Free update for 1.0.0 owners. Paths and GUIDs of existing files are kept, so importing over 1.0.0 upgrades in place.

- **Survivor Studio** (**Window > Survivor Roguelite Maker > Survivor Studio**): one window for weapons, items, characters, enemies, waves and run settings, with live validation, count badges and Play Test choices (from the start, with this weapon, with this enemy, from this wave). The other maker windows open as tabs beside it. See [Survivor Studio](tools/survivor-studio.md).
- **Tools > Survivor Roguelite Maker > Content Browser** now opens Survivor Studio.
- A new shared editor theme for every maker window.
- Demo: new animated pixel characters, enemies, boss, effects and floor tiles; new item, weapon and UI icons; a pixel frame UI with a pixel display font.
- Demo: new sound effects and new music, created by FlyCat for this package. Third-party notices moved to `Third-Party Notices.txt`; after upgrading from 1.0.0, delete the old `Third-Party Notices.md`, `Samples/Demo/Licenses/stable-audio-generated.txt`, `Samples/Demo/Licenses/kenney-fonts.txt` and the two `Samples/Demo/Art/Fonts/demo_pixel*.ttf` fonts.
- Demo: the pixel display font is now Galmuri (SIL OFL). See [Support and license](support-license.md).
- The demo ships inside the package at `Assets/SurvivorsMaker/Samples/Demo/`. Open `Scenes/ArenaDemo.unity` and press Play; it is not imported from the Package Manager Samples tab. See the [five-minute demo](getting-started/demo.md).
- `SurvivorsGame.Begin(request, startWave)` starts a run at a later wave. A run started past the first wave is marked as using cheats and does not count for unlocks.
- UI theme: display font and scale, card art, secondary and danger button art, pixel art scale and a disabled art tint. See [UI and localization](presentation/ui-localization.md).
- Camera Follow: **Top Inset** frames the arena below the top HUD.
- Damage numbers: **Spread**, **Pop Scale** and **Pop Seconds**. See [Feedback and audio](presentation/feedback-audio.md).
- Domain-reload safe options and content caches (no reassigned static fields).
- Developed and tested on Unity 6000.0.47f1.

### Removed demo files

The old demo sprites were replaced with new art. Version 1.1.0 no longer includes the files below, and the demo no longer references them. If your own assets, prefabs or catalogs referenced these sprites, re-point those references to the new demo art or to your own sprites. Files from 1.0.0 can remain in a project after importing 1.1.0 over it; delete them once nothing references them.

??? note "Removed files (54), relative to `Assets/SurvivorsMaker/Samples/Demo/`"
    - `Art/Bosses/boss_ember_demon.png`
    - `Art/Characters/player_adventurer.png`
    - `Art/Characters/player_arcanist.png`
    - `Art/Characters/player_sentinel.png`
    - `Art/Effects/effect_aura_ring.png`
    - `Art/Effects/effect_burning_flame.png`
    - `Art/Effects/effect_chain_lightning.png`
    - `Art/Effects/effect_chain_spark.png`
    - `Art/Effects/effect_death_burst.png`
    - `Art/Effects/effect_explosion.png`
    - `Art/Effects/effect_flame.png`
    - `Art/Effects/effect_heal_cross.png`
    - `Art/Effects/effect_hit_burst.png`
    - `Art/Effects/effect_slash.png`
    - `Art/Effects/effect_spark.png`
    - `Art/Effects/effect_speed.png`
    - `Art/Effects/effect_sweep.png`
    - `Art/Effects/projectile_arrow.png`
    - `Art/Effects/projectile_bolt.png`
    - `Art/Effects/projectile_dart.png`
    - `Art/Effects/projectile_homing_missile.png`
    - `Art/Effects/projectile_magic.png`
    - `Art/Enemies/boss_ember_demon.png`
    - `Art/Enemies/enemy_bat.png`
    - `Art/Enemies/enemy_bone_guard.png`
    - `Art/Enemies/enemy_ghost.png`
    - `Art/Enemies/enemy_raider.png`
    - `Art/Enemies/enemy_slime.png`
    - `Art/Enemies/enemy_spider.png`
    - `Art/Pickups/pickup_coin.png`
    - `Art/Pickups/pickup_experience.png`
    - `Art/Pickups/pickup_healing.png`
    - `Art/Status/status_burning.png`
    - `Art/Status/status_slowed.png`
    - `Art/Status/status_stunned.png`
    - `Art/Tiles/tile_door_closed.png`
    - `Art/Tiles/tile_floor_debris.png`
    - `Art/Tiles/tile_floor_earth.png`
    - `Art/Tiles/tile_floor_sand.png`
    - `Art/Tiles/tile_floor_sand_speckled.png`
    - `Art/Tiles/tile_pillar.png`
    - `Art/Tiles/tile_stairs_down.png`
    - `Art/Tiles/tile_torch_blue.png`
    - `Art/Tiles/tile_wall_banner.png`
    - `Art/Tiles/tile_wall_corner_left.png`
    - `Art/Tiles/tile_wall_corner_right.png`
    - `Art/Tiles/tile_wall_dark_stone.png`
    - `Art/Tiles/tile_wall_horizontal.png`
    - `Art/Tiles/tile_wall_stone.png`
    - `Art/Tiles/tile_wall_vertical_left.png`
    - `Art/Tiles/tile_wall_vertical_right.png`
    - `Licenses/1-bit-pack.txt`
    - `Licenses/tiny-dungeon.txt`
    - `Licenses/ui-pack-pixel-adventure.txt`

## 1.0.0

Initial release documentation for the survival-game runtime, asset authoring, Arena/Field flow, maker analysis tools, presentation adapters, development overlays and between-wave persistence.

Public extension points include behaviour registries, simulation modules, custom events, effect/trigger handlers, bootstrap adapters and storage hooks. Maker tools cover content browsing, wave editing, whole-run simulation, pacing, builds, horde/weapon preview, offer odds and bulk content tables.

Before upgrading a project, back up assets and saves, preserve stable ids/arena mapping, rerun fixed-seed comparisons, and compile your adapters. Refer to the purchased package's changelog for the version actually installed. The online manual can improve independently of package implementation releases.

## Entry point and reference fields

**Entry point:** Code-only: use the API reference for the named types.

| Field / API | Purpose |
|---|---|
| `Package` | 1.1.0 |
| `Unity target` | 6000.0 minimum declaration |
| `Tested on` | 6000.0.47f1 (1.1.0); 1.0.0 was developed on 6000.3.2f1 |

## Figure

![Release Notes for version 1.0.0.](../assets/release-notes.png)

Release Notes for version 1.0.0.

## Check your result

Validate connected content before starting a new measurement or run. Keep the settings, seed and content version with any result you compare. For code-only adapters, compile against the package version you ship and configure the required authored data before gameplay.

[Documentation home](index.md) · [API](reference/api.md) · [Troubleshooting](help/troubleshooting.md) · [FAQ](help/faq.md)
