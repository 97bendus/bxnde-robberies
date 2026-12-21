# Changelog

## [2.4.1] - 2026-12-21

### Changed
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [2.4.0] - 2026-12-20

### Added
- Tutorial in the settings panel and in the robbery tablet (15 languages).

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `locales/*.json`
- `web/*`

## [2.3.1] - 2026-12-19

### Fixed
- The release package could not be built because of one line in the work effects. The game itself was not affected.

### Files
- `client/modules/work.lua`
- `fxmanifest.lua`

## [2.3.0] - 2026-12-19

### Added
- Work effects: new creator nodes `Work effect: start` and `Work effect: stop`. 12 kinds: drill, angle grinder, bolt cutter, glass cutter, smashing glass, charges, thermite, hacking, key card, electric box, safe and loot. Each has its own tool, particles, sounds, camera shake and closing burst. Players near see and hear it.
- `/bxnde-robberies:work` lets admins try them.
- Discord logs: any number of webhooks, each with its own categories (starts, crew, steps, alarms, loot, results, XP, settings, security).

### Changed
- New look of the robbery task panel: big step counter with progress, alarm time, distance, the current task as a card and the next tasks below.

### Fixed
- The next step shows right after the task is done, not after the sounds and effects.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `client/modules/work.lua` (new)
- `extras/qs-robberies-creator/server/custom/nodes/bxnde_robberies.lua`
- `locales/*.json`
- `server/discord.lua` (new)
- `server/modules/admin.lua`, `server/modules/api.lua`, `server/modules/hud.lua`, `server/modules/logs.lua` (new), `server/modules/robberies.lua`, `server/modules/settings.lua`, `server/modules/tablet.lua`, `server/modules/work.lua` (new), `server/modules/xp.lua`
- `shared/defaults.lua`
- `web/*`

## [2.2.0] - 2026-12-18

### Added
- Item sources: every needed tool on the tablet shows where to get it: shops (name, where it is), the robberies whose loot gives it, and a note.
- Settings: new "Sources" page (show loot sources, shops with their items, notes per item).
- Robbery images are shown on the tablet cards and at the top of the robbery page.
- The guides table holds the image and the item sources, so a website or Discord bot can show them.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `server/modules/robberies.lua`, `server/modules/settings.lua`, `shared/defaults.lua`
- `locales/*.json`
- `web/*`

## [2.1.1] - 2026-12-18

### Changed
- Police alerts go through the dispatch the robbery creator already uses again. The tier is added to the alert code and message with a short snippet (`extras/qs-robberies-creator/client/custom/dispatch/tier-snippet.lua`) instead of a separate dispatch file.
- Settings: the blip colour and priority per tier are removed from the police alert section (your dispatch decides them).

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `extras/qs-robberies-creator/client/custom/dispatch/tier-snippet.lua` (new), `extras/qs-robberies-creator/client/custom/dispatch/bxnde.lua` (removed)
- `locales/*.json`
- `web/*`

## [2.1.0] - 2026-12-18

### Added
- XP and levels: finished robberies give XP to the whole crew (per tier, with a bonus for higher robbery levels). The level, XP and progress are shown on the tablet, the XP gained and level up on the result screen. New table `bxnde_robberies_xp`.
- Robberies above the player's level are locked on the tablet and cannot be opened or started.
- Settings: new "XP and levels" page (levels, XP per tier, level bonus, crew XP, XP for a failed robbery); required level and XP reward per robbery.
- Police alerts show the tier (Rush / Standard / No shooting) in the title and message, with a blip colour and priority per tier. Creator file `extras/qs-robberies-creator/client/custom/dispatch/bxnde.lua`.
- Exports: `GetXp`, `GetLevel`, `AddXp`, `SetXp` (server), `GetActiveRobbery` (client). Event `bxnde-robberies:server:xpChanged`.

### Changed
- The settings command is `/robberies_config`.
- Requires bxnde-bridge 0.23.1 or newer (usable tablet item on qs-core).

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `client/modules/api.lua`, `client/modules/hud.lua`
- `server/modules/api.lua`, `server/modules/database.lua`, `server/modules/hud.lua`, `server/modules/robberies.lua`, `server/modules/settings.lua`, `server/modules/xp.lua`
- `shared/defaults.lua`
- `extras/qs-robberies-creator/client/custom/dispatch/bxnde.lua`
- `locales/*.json`
- `web/*`

## [2.0.0] - 2026-12-18

Full rewrite of bxnde-robberies-tablet 1.x in the bxnde layout. It now also holds the task panel (the old robbery HUD resource is no longer needed). Remove both old resources before installing.

### Added
- New name: `bxnde-robberies`. No config file any more: everything is set in game (`/robberies_config`).
- Tablet: list of robberies by tier, item icons (have / missing), rewards, police, cooldown, minigames, start button.
- Guides: steps, hints and tier tips for every robbery, and a general guide page. Saved to `bxnde_robberies_guides` for websites and bots.
- Task panel: steps, hint, alarm timer, GPS distance, top texts, result. No markers, no 3D texts.
- Three tiers: Rush, Standard, No shooting. No shooting can also need the Standard tools.
- Per robbery settings: hide, description, image, minimum police, extra tools.
- Settings panel with pages: General, Tablet, Start, Robberies, Task panel, Permissions, Security, Appearance, Integrations.
- Per action permissions (settings, tablet, bypass) and the request security layer.
- Creator nodes for the task panel in `extras/qs-robberies-creator`.
- 15 languages.

### Files
- `CHANGELOG.md` (new)
- `README.md` (new)
- `client/*` (new)
- `extras/qs-robberies-creator/server/custom/nodes/bxnde_robberies.lua` (new)
- `fxmanifest.lua` (new)
- `locales/*` (new)
- `server/*` (new)
- `shared/*` (new)
- `types/robberies.lua` (new)
- `web/*`
