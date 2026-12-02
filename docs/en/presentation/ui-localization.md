# UI and localization

GameUiRoot connects menu, HUD, choices, shop, pause/options and results. Generate editable prefabs, assign their references and theme, and retain controller/session actions as the mutation boundary.

Content DisplayName/Description are readable defaults. TextKey and LocalizedTextAsset/ITextProvider supply translations without changing save ids. Assign bootstrap.Text and test missing-key fallback as well as a translated language. User language and accessibility are options, separate from authored theme data.

`GameUiRoot.Theme` also takes optional art. **Display Font** draws titles, headings and buttons; body and small text keep **Font**. **Display Font Scale** resizes display-font text, because pixel fonts often draw smaller. **Card Sprite** frames item, weapon and choice cards and falls back to the panel sprite. **Secondary Button Sprite** and **Danger Button Sprite** (each with a hover sprite) give secondary and destructive buttons their own art and fall back to the button sprites. **Art Pixel Scale** sets reference pixels per sprite pixel for assigned frame art; whole numbers keep pixel art crisp, and 0 uses the sprite's own pixels per unit. **Disabled Art Tint** tints button art while the button is disabled. Empty art fields use generated rounded shapes.

Route focused text input to the UI and suppress movement in your input adapter while typing. Test navigation and readable contrast in both editor and player.

## Entry point and reference fields

**Entry point:** Tools/Survivor Roguelite Maker/Build UI Prefabs

| Field / API | Purpose |
|---|---|
| `GameUiRoot` | Screen/session binding |
| `UiTheme` | Layout/color/font settings |
| `DisplayFont / DisplayFontScale` | Title, heading and button font |
| `CardSprite / ArtPixelScale` | Card art and pixel art scale |
| `TextKey` | Stable translation lookup |
| `LocalizedTextAsset` | Bootstrap text provider |
| `OptionsState.Language` | User language selection |

## Figure

![Localized Text asset with English and Spanish text entries.](../../assets/ui-localization.png)

Localized Text asset with English and Spanish text entries.

## Check your result

Validate connected content before starting a new measurement or run. Keep the settings, seed and content version with any result you compare. For code-only adapters, compile against the package version you ship and configure the required authored data before gameplay.

[Documentation home](../index.md) · [Bootstrap](bootstrap.md) · [Catalogs](catalogs.md) · [Feedback and audio](feedback-audio.md)
