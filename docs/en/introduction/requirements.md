# Requirements

Use Unity 6. Version 1.1.0 declares 6000.0 as its minimum editor version and was developed and tested on Unity 6000.0.47f1. Read release notes and select the Unity version and render pipeline for your project.

The supplied presentation uses uGUI, TextMesh Pro, Input System, sprites and an orthographic camera. The package depends on **Unity UI** (`com.unity.ugui` 2.0.0, which includes TextMesh Pro) and **Input System** (`com.unity.inputsystem` 1.17.0). Install **Unity Test Framework** (`com.unity.test-framework`) only to compile and run the optional tests. Import TMP Essential Resources when requested. Select Input System or Both in Active Input Handling.

The simulation libraries are engine-independent. The supplied UI/input targets keyboard and mouse. Connect custom devices, storage and art rigs through the adapter interfaces. Match materials and camera configuration to your project's render pipeline.

## Entry point and reference fields

**Entry point:** Project Settings > Player > Active Input Handling

| Field / API | Purpose |
|---|---|
| `Package` | 1.1.0 (`com.flycat.survivors-maker`) |
| `Unity` | Package target: 6000.0; developed and tested on 6000.0.47f1 |
| `uGUI` | 2.0.0 in the manifest |
| `Input System` | 1.17.0 in the manifest |
| `Test Framework` | Optional; only for the package and demo tests |
| `TMP` | Import Essential Resources into your project |

## Figure

![Player settings with Input System Package selected for Active Input Handling.](../../assets/project-requirements.png)

Player settings with Input System Package selected for Active Input Handling.

## Check your result

Validate connected content before starting a new measurement or run. Keep the settings, seed and content version with any result you compare. For code-only adapters, compile against the package version you ship and configure the required authored data before gameplay.

[Documentation home](../index.md) · [Welcome](../index.md) · [Feature overview](features.md)
