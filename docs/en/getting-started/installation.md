# Installation

1. In Unity 6, open **Window > Package Manager > My Assets** and import **Survivor Roguelite Maker**.
2. Install **Unity UI** (`com.unity.ugui` 2.0.0) and **Input System** (`com.unity.inputsystem` 1.17.0) through Package Manager.
3. Wait for script compilation to finish.
4. Set **Active Input Handling** to **Input System Package (New)** or **Both**. Restart the Editor when prompted.

The package is installed at `Assets/SurvivorsMaker/`. The demo ships inside the package at `Assets/SurvivorsMaker/Samples/Demo/` and is imported with it. You do not import it from the Package Manager **Samples** tab.

Survivor Studio opens once the first time the Editor loads the package. Open it again with **Window > Survivor Roguelite Maker > Survivor Studio**. The other tools are under **Tools > Survivor Roguelite Maker**.

## Upgrade from 1.0.0

Import 1.1.0 over 1.0.0. Paths and GUIDs of existing files are kept, so the package upgrades in place. The old demo sprites were replaced with new art; see the [release notes](../release-notes.md) for the removed files.

Continue with the [five-minute demo](demo.md), or create your game with the [first-game guide](first-game.md). Keep your own content and custom code in a separate folder under `Assets`.

[Documentation home](../index.md) · [Samples](samples.md) · [Five-minute demo](demo.md) · [Ten-minute first game](first-game.md)
