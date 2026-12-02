# Screenshot and diagram inventory

The inventory contains 46 captured images and 10 concept diagrams. Captions identify each screen or API topic. Image filenames and capture details are recorded in docs/assets/inventory.json.

| Asset id | Status | Used on |
|---|---|---|
| api-reference | captured | reference/api.md |
| architecture | diagram | concepts/architecture.md |
| balance-simulator | captured | tools/balance-simulator.md |
| behaviour-registry | diagram | extending/behaviours.md, recipes/custom-weapon.md |
| bootstrap-extension | diagram | extending/bootstrap-systems.md |
| bootstrap-inspector | captured | presentation/bootstrap.md |
| boss-horde-inspector | captured | authoring/elites-bosses-hordes.md, recipes/boss-wave.md |
| build-lab | captured | tools/build-lab.md |
| character-inspector | captured | authoring/characters.md |
| content-browser | captured | tools/content-browser.md |
| content-graph | diagram | concepts/definitions.md |
| content-registry | captured | authoring/content.md |
| content-table | captured | tools/content-table.md |
| custom-pickup | captured | recipes/custom-pickup.md |
| demo-menu | captured | getting-started/demo.md, recipes/field-mode.md |
| determinism-checklist | captured | quality/determinism.md |
| effect-inspector | captured | authoring/stats-effects.md, recipes/status-weapon.md |
| enemy-inspector | captured | authoring/enemies.md |
| extension-map | diagram | extending/index.md |
| faq-checklist | captured | help/faq.md |
| feature-map | captured | introduction/features.md |
| feedback-audio | captured | presentation/feedback-audio.md |
| game-overview | captured | index.md |
| game-settings | captured | authoring/settings.md |
| handler-flow | diagram | extending/effect-trigger-handlers.md |
| horde-preview | captured | tools/horde-preview.md |
| item-set-inspector | captured | authoring/items-sets.md |
| module-event-flow | diagram | extending/modules-events.md |
| new-game-wizard | captured | getting-started/first-game.md |
| offer-odds | captured | tools/offer-odds.md |
| offer-settings | captured | authoring/offers.md |
| options-menu | captured | saves/options-migrations.md |
| package-manager | captured | getting-started/installation.md |
| performance-table | captured | quality/performance.md |
| playtest-panel | captured | playtesting/panel.md |
| project-requirements | captured | introduction/requirements.md |
| release-notes | captured | release-notes.md |
| run-loop | diagram | concepts/run-loop.md |
| run-pacing | captured | tools/run-pacing.md |
| run-summary | captured | playtesting/metrics.md |
| sample-import | captured | getting-started/samples.md |
| save-continue | captured | saves/continue.md |
| save-hook-flow | diagram | extending/save-hooks.md, recipes/saved-effect.md |
| scene-wizard | captured | tools/wizards-validation.md |
| support-checklist | captured | support-license.md |
| tick-flow | diagram | concepts/ticks.md |
| tools-menu | captured | tools/index.md |
| trigger-inspector | captured | authoring/triggers.md |
| ui-localization | captured | presentation/ui-localization.md, recipes/localized-ui.md |
| unlock-settings | captured | authoring/progression.md |
| validation-issues | captured | help/troubleshooting.md |
| view-catalog | captured | presentation/catalogs.md |
| wave-editor | captured | authoring/waves-arenas.md, tools/wave-editor.md |
| weapon-inspector | captured | authoring/weapons.md |
| weapon-lab | captured | tools/weapon-lab.md |
| weapon-tier-chain | captured | authoring/weapon-tiers.md, recipes/weapon-evolution.md |

## Needed for 1.1.0

These captures do not exist yet. The pages below describe the screens in text only; add the image reference when the file is in `docs/assets`.

| Asset id | Status | Used on | What to capture |
|---|---|---|---|
| survivor-studio-overview | needed | tools/survivor-studio.md, tools/index.md | Survivor Studio on the demo content's Overview page: sidebar groups with count badges, health card, page tiles and the NEXT row |
| survivor-studio-form-problems | needed | tools/survivor-studio.md, tools/wizards-validation.md | Studio with a weapon selected: list, form with its problems and buttons, the problem panel open at the bottom and the Play Test menu |
| demo-menu | recapture | getting-started/demo.md, recipes/field-mode.md | Demo main menu with the new pixel frame UI and display font |
| demo-gameplay | needed | getting-started/demo.md, getting-started/samples.md | Demo run with the new animated characters, enemies, effects, floor tiles and the HUD above the arena |
| demo-shop | needed | getting-started/demo.md | Demo shop or level-up choice screen with the new card and button art |
| game-overview | recapture | index.md | Home page capture with the new demo art |
| content-browser | recapture | tools/content-browser.md | The page now notes that the menu opens Survivor Studio; replace with a Studio capture or keep as the 1.0.0 window |
| feature-map, validation-issues | recapture | introduction/features.md, help/troubleshooting.md | These show the 1.0.0 Content Browser; recapture in Survivor Studio |
| run-summary, save-continue, options-menu | recapture | playtesting/metrics.md, saves/continue.md, saves/options-migrations.md | In-game screens with the 1.0.0 demo UI; recapture with the new pixel frame UI |
