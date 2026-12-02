# Survivor Studio

Survivor Studio is one window for the content of a game: characters, weapons, items, enemies, waves, arenas and run settings. It checks the content while you edit, shows every problem in one list, and starts play tests for the selected asset. The analysis tools open as tabs beside it.

Open it with **Window > Survivor Roguelite Maker > Survivor Studio**. The Studio also opens:

- once per project, the first time the editor loads the package;
- from **Tools > Survivor Roguelite Maker > Content Browser**, which opens the Studio in 1.1.0;
- when you double-click a `ContentAsset` (its Overview) or a content asset such as a weapon or wave (its page and form).

## Layout

| Area | What it shows |
|---|---|
| Top bar | The `ContentAsset` being edited, a status badge, **Validate**, **Tools**, **Play Test** |
| Sidebar | Pages in groups, each with a count badge |
| List | Searchable assets of the selected page, with **New**, **Duplicate** and **Remove** |
| Form | The selected asset: header, its problems, shortcut buttons and the inspector |
| Problems | Every error and warning the checks found |

Pick another content in the top bar's field to switch games. With no content selected, the Studio offers **New Game Project…**.

### Sidebar pages

| Group | Pages |
|---|---|
| (top) | Overview |
| CONTENT | Characters, Weapons, Items, Upgrades, Sets |
| ENEMIES | Enemies, Elites, Bosses |
| RUN | Waves, Arenas, Unlocks |
| SYSTEM | Settings, Stats, Text, Views, Sounds |

The badge next to a page shows how many assets it lists. When assets on the page have errors, the badge shows the error count in the error colour instead. Hover a page for a one-line description.

- **Items** and **Upgrades** both list `ContentAsset.Items`; items whose Kind is Upgrade appear under Upgrades.
- **Enemies** and **Bosses** both list `ContentAsset.Enemies`, split by the Is Boss flag.
- **Elites** lists the elite assets the content references.
- **Text**, **Views** and **Sounds** list the project's localized text, view catalog and sound catalog assets. Assets stored in the same top folder as the content are listed first.
- **Unlocks**, **Settings** and **Stats** show one form without a list. Unlocks edits the content's unlock rules. Settings and Stats show the content's slot for its settings asset or stat catalog, then that asset's inspector.

### Overview

The Overview page shows the content's name and path, then a health card:

| Card title | Meaning |
|---|---|
| Ready to play | Every check passed |
| Playable, with warnings | Warnings only; missing looks or sounds fall back to defaults or silence |
| Not ready to play | Errors stop the game from building this content |

The card lists the first problems, errors first; click a line to open the asset. Below the card, one tile per page shows its count (Settings and Stats show whether an asset is assigned). Click a tile to open the page. The **NEXT** row has **Play from the start**, **Run Pacing**, **Balance Simulator** and **Content Table**.

### List and form

Type in the search field to filter the list by title, detail or asset name. Each row shows the display name and a detail: tier and family for weapons, tier for items, and the id for other assets. A coloured dot marks rows with an error or a warning; hover the row to read the messages.

- **New** opens the template menu for the page. The Bosses page offers the blank and boss templates, and a new asset made there is marked as a boss. New assets are saved next to the last asset on the page, or next to the content.
- **Duplicate** copies the selected asset.
- **Remove** removes the asset from the content. The asset file stays in the project, and Undo puts the reference back. On the Elites page the Remove button is turned off.

The form starts with the asset's own problems, then shortcut buttons, then the asset's inspector:

| Selected asset | Buttons |
|---|---|
| Weapon | Play with this weapon, Weapon Lab, Build Lab |
| Enemy | Play with this enemy, Content Table |
| Wave | Play from this wave (when an arena plays it), Wave Editor, Horde Preview, Run Pacing |
| Character | Build Lab, Offer Odds |
| Item or upgrade | Build Lab, Offer Odds |
| Arena | Run Pacing, Balance Simulator |

Every form also has **Ping**, which highlights the asset in the Project window.

## Live validation

The Studio checks the content again shortly after any change to an asset, after Undo or Redo, and after project changes. **Validate** checks immediately. The checks cover unique ids, references that resolve, and a look and sounds for each content id, using the view and sound catalogs stored nearest the content.

The status badge in the top bar shows the error count, the warning count, or **No problems**. Click it to show or hide the problem panel at the bottom. The panel title shows both counts and lists errors before warnings. Click a row to open that asset's page and form.

## Play Test

**Play Test** in the top bar opens a menu:

| Choice | Available when | Run |
|---|---|---|
| From the start | Always | The game's main menu |
| With this weapon | A weapon is selected | A run with the weapon as the starting weapon. If the character's starting weapons leave it out, the run starts normally and the weapon is given |
| With this enemy | An enemy is selected | A normal run, then the enemy is spawned several times (five by default) |
| From this wave | A wave that an arena plays is selected | A run in that arena that starts at that wave |

The Studio keeps the open scene when it contains a `SurvivorsGame`. Otherwise it opens the game scene stored nearest the content, after asking to save modified scenes. If no scene has a game, create one with **Tools > Survivor Roguelite Maker > Create Game Scene...**. Play Test is disabled while the editor is in Play mode.

From this wave uses `SurvivorsGame.Begin(request, startWave)`. A run started past the first wave is marked as using cheats, so it does not count for unlocks. The weapon and enemy choices use the development cheat commands.

## Tools as tabs

**Tools** in the top bar opens Wave Editor, Balance Simulator, Run Pacing, Horde Preview, Weapon Lab, Build Lab, Offer Odds and Content Table. The selected content and asset are passed on: for example, Weapon Lab opens on the selected weapon and Horde Preview on the selected wave. Content Table opens on the Items tab from Items or Upgrades, on the Enemies tab from Enemies, Elites or Bosses, and on the Weapons tab otherwise.

Maker windows open docked as tabs next to a maker window that is already open, so the analysis tools gather beside the Studio.

## Entry point and reference fields

**Entry point:** Window/Survivor Roguelite Maker/Survivor Studio

| Field / API | Purpose |
|---|---|
| `Content` | The `ContentAsset` the Studio edits |
| `Status badge` | Error and warning counts; toggles the problem panel |
| `Play Test` | From the start, with this weapon, with this enemy, from this wave |
| `Tools` | Opens an analysis tool as a tab beside the Studio |
| `SurvivorStudioWindow.Select` | Opens the Studio on an asset's page and form |

## Check your result

Validate connected content before starting a new measurement or run. Keep the settings, seed and content version with any result you compare. For code-only adapters, compile against the package version you ship and configure the required authored data before gameplay.

[Documentation home](../index.md) · [Index](index.md) · [Content Browser](content-browser.md) · [Content Table](content-table.md)
