# Samples

The **Demo** ships inside the package and is imported with it. It is not imported from the Package Manager **Samples** tab. The demo is a pixel arena with ten waves, four characters, Arena and Field modes, a boss, unlocks, animated pixel art, a pixel frame UI, sound effects and music.

| Item | Location |
|---|---|
| Demo folder | `Assets/SurvivorsMaker/Samples/Demo/` |
| Scene | `Scenes/ArenaDemo.unity` |
| Editable content | `Content/Generated/` |
| Authoring source | `Content/Data/DemoContentDefinition.cs` |
| Builder | `Content/Editor/` |
| Art, audio and font notices | `Licenses/` and the package's `Third-Party Notices.txt` |

Arena and Field modes use the same scene. `Content/Generated/ArenaSettings.asset` and `FieldSettings.asset` hold the rules for each mode. Follow the [five-minute demo](demo.md) to play.

`Content/Generated` is ready to play and edit. **Tools > Survivor Roguelite Maker > Build Demo** rebuilds it from the authoring source and replaces changes made to the generated assets. Run it only after you edit `Content/Data/DemoContentDefinition.cs`.

The builder finds the demo folder from its script GUID, so you can move or rename the parent folder. Keep only one copy of the demo in a project: two copies of the same scripts create duplicate assemblies and asset GUIDs.

Keep your own content in a separate game folder.

[Documentation home](../index.md) · [Installation](installation.md) · [Five-minute demo](demo.md) · [Ten-minute first game](first-game.md)
