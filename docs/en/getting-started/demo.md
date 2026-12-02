# Five-minute demo

1. If TMP Essential Resources are not in the project yet, choose **Tools > Survivor Roguelite Maker > Prepare Demo Text Resources** and wait for the import to finish. The standard **Window > TextMeshPro > Import TMP Essential Resources** command also works.
2. Open `Assets/SurvivorsMaker/Samples/Demo/Scenes/ArenaDemo.unity`.
3. Press **Play**.

The demo content is already built, so you do not need to run **Build Demo** before playing.

## Play the first loop

Choose a character, a starting weapon and a mode. Start the run, move to avoid enemies and let automatic attacks run.

- **Arena:** survive a wave, choose upgrades and visit the shop.
- **Field:** choose upgrades during the wave and continue fighting.

The HUD displays health, experience, level, wave and currency. Open the pause menu to adjust options.

![Demo menu with Arena and Field modes.](../../assets/demo-menu.png)

## Edit the demo

Open **Window > Survivor Roguelite Maker > Survivor Studio** and pick `Samples/Demo/Content/Generated/Content.asset` in the top bar. Edit an asset in its form, then use **Play Test** to try it: from the start, with the selected weapon or enemy, or from the selected wave. See [Survivor Studio](../tools/survivor-studio.md).

Edits to `Content/Generated` stay until you run **Build Demo**. **Tools > Survivor Roguelite Maker > Build Demo** rebuilds the generated content, UI and scene from `Content/Data/DemoContentDefinition.cs` and replaces generated changes. Run it only after you edit that authoring source. Keep lasting changes in your own game folder.

To create an independent game, choose **Tools > Survivor Roguelite Maker > New Game Project...**.

[Documentation home](../index.md) · [Installation](installation.md) · [Samples](samples.md) · [Ten-minute first game](first-game.md)
