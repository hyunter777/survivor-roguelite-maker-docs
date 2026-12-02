# Bootstrap

`SurvivorsSceneBootstrap` wires Content, mode-specific settings, view/sound catalogs, input, camera, WorldView, UI, music and interface sounds. Empty scene references are found or created. Assign `LocalizedTextAsset` for text lookup and a fixed nonzero Seed for repeatable tests. Configure before starting a run; reconfiguring an active run is rejected.

`SurvivorsGame` owns the fixed-step clock, controller and registered wave views. `Begin(request)` starts a run at the first wave; `Begin(request, startWave)` starts at a later wave of the request's arena (1 is the first wave). A run started past the first wave is a playtest skip: it is marked as using cheats and does not count for unlocks. `IPlayerInput` supplies Move and Pause Pressed. Replace its component for another input device, recorded inputs or bots. Keep gameplay movement in simulation world units, not in presentation transforms.

`CameraFollow` follows the player and can keep the orthographic view inside the arena. Its **Top Inset** is the part of the screen height covered by the top HUD, from 0 to 0.5; the arena is framed below it so the HUD does not cover play. Set it to 0 when your HUD does not cover the top of the screen.

The default UI uses uGUI and TextMesh Pro. `GameUiRoot` connects menu, HUD, choices, shop, pause/options and result screens. Use the generated prefabs as a starting point for layout/themes; assign references and preserve controller actions instead of modifying RunState directly.

## Entry point and reference fields

**Entry point:** Tools/Survivor Roguelite Maker/Create Game Scene...

| Field / API | Purpose |
|---|---|
| `Content` | Authoring registry |
| `Views / Sounds / Text` | Presentation catalogs/providers |
| `ArenaSettings / FieldSettings` | Per-mode rules |
| `Seed` | Zero selects a time-based attempt seed |
| `CameraFollow Top Inset` | Screen part covered by the top HUD |
| `CreateMissingUi` | Create default UI when absent |

## Figure

![Scene bootstrap with content, catalogs and Seed settings.](../../assets/bootstrap-inspector.png)

Scene bootstrap with content, catalogs and Seed settings.

## Check your result

Validate connected content before starting a new measurement or run. Keep the settings, seed and content version with any result you compare. For code-only adapters, compile against the package version you ship and configure the required authored data before gameplay.

[Documentation home](../index.md) · [Catalogs](catalogs.md) · [UI and localization](ui-localization.md) · [Feedback and audio](feedback-audio.md)
