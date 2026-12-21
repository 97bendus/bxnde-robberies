<div align="center">

# bxnde-robberies

**Robbery tablet, live task panel and guides — three tiers per place, item checks and Discord-ready guides.**

![version](https://img.shields.io/badge/version-2.4.1-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Robbery tablet, task panel and guides for robberies made in a node based robbery creator. No config file: everything is set in game and stored in the database.

## Highlights

- **Robbery tablet** (item or command): every robbery with the tools you have or miss, loot, money, police, cooldown and minigames
- **Three tiers** per place: Rush (fast, few tools), Standard, No shooting (most tools, best pay)
- **Guides** for every robbery: steps, hints and tips on the tablet, saved to the database for websites and Discord bots
- **Live task panel** for the whole crew: steps, hint, alarm timer, GPS distance and result, no markers
- **Per robbery settings**: hide, description, image, minimum police, extra tools
- Permissions per action, request security, shared bxnde look
- 15 languages, no config file, no SQL import

## Features

- **Tablet** (item and/or command): every robbery with what it needs (item icons, have / missing), what it gives, police needed, cooldown and minigames; start button with server side checks
- **Three tiers** per place: *Rush* (fast, few tools, smaller pay), *Standard*, *No shooting* (most tools, best pay). *No shooting* can require every tool of the *Standard* robbery too
- **Guides**: step list, hints and tier tips for every robbery on the tablet, plus a general "how to" page; guides are saved to `bxnde_robberies_guides` so a website or Discord bot can show them
- **Task panel** during the robbery: steps, current hint, alarm timer, GPS blip and waypoint (no markers, no 3D texts), result screen; follows the whole crew
- **XP and levels**: finished robberies give XP to the crew (per tier, more for higher levels); a robbery needs a level, the ones above the player's level are locked on the tablet. Levels, XP and per robbery overrides are set in the panel
- **Police alerts with the tier**: the alert of the robbery creator (through your own dispatch) says Rush / Standard / No shooting
- **Item sources**: under every needed tool the tablet shows where to get it: the shops you set (name, where it is, items), the robberies whose loot gives it (found automatically) and a note per item. Also written to the guides table
- **Robbery images**: an image per robbery (URL), shown on the tablet cards and the robbery page
- Per robbery settings: hide, description, image, minimum police, extra tools (optionally used up), required level, XP reward
- Per action permissions (settings, tablet, bypass), request security layer, 15 languages, shared look with every bxnde script

## Requirements

- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge >= 0.23.0 with a robbery provider (`qs-robberies-creator`)

## Installation

1. Put the `bxnde-robberies` folder in your resources.
2. Copy `extras/qs-robberies-creator/*` into the robbery creator folder (custom nodes that drive the task panel), together with the bridge extras (see the bxnde-bridge README, *Robberies*).
3. `server.cfg`:
   ```
   ensure oxmysql
   ensure bxnde-bridge
   ensure bxnde-robberies
   ```
4. Add a usable item for the tablet (default `robbery_tablet`) to your inventory.
5. In the robbery creator, start each robbery with the **Tablet start** trigger and describe it with the **Task panel: steps** node.
6. In game: `/robberies_config`.

No SQL import is needed, the `bxnde_robberies_*` tables are created automatically.

## Commands

| Command | Description |
|---|---|
| `/rablas` | Robbery tablet (name configurable, empty = item only) |
| `/rablashud` | Task panel on / off |
| `/rablasgps` | Waypoint to the current target |
| `/robberies_config` | Settings panel |
| `bxnde-robberies:resetperms` | Server console: resets the permissions |

## Permissions

Every action has its own rule (ACE, framework groups, jobs): `config` (settings panel, default ACE `command`), `tablet` (only when "Everyone can use it" is off) and `bypass` (start without item and police checks). The `bxnde-robberies.admin` ACE always has access.

## Creator nodes (extras)

| Node | Does |
|---|---|
| Task panel: steps | Opens the panel with a title, tier, level and the step list (`[{t,d,h}]`) |
| Task panel: step | Moves to step N (optional hint) |
| Task panel: text | Big text at the top (info / success / warning / danger) |
| Task panel: GPS | Blip and waypoint (coordinates, or the nearest of several) |
| Task panel: police alarm | Alarm box with timer |
| Task panel: clear | Closes the panel (result: success / fail / none) |
| Work effect: start | Effects while the player works: tool in the hands, animation, particles, sound, shaking camera. Kinds: `drill`, `grinder`, `cutter`, `glass`, `smash`, `plant`, `thermite`, `hack`, `card`, `electric`, `safe`, `loot` |
| Work effect: stop | Ends them with a closing burst (success / fail / none) |

Admins can try an effect anywhere with `/bxnde-robberies:work <kind> [seconds] [x y z rx ry rz]` (the last six numbers move the tool in the hand).
| Clear hands | Removes props and weapons from the hands |

**Police alerts with the tier**: paste `extras/qs-robberies-creator/client/custom/dispatch/tier-snippet.lua` into the `SendPoliceAlert` function of the creator's dispatch file you use (for example `qs-police-creator.lua`). The alert still goes through your dispatch resource, with the tier in its code and message.

## Customisation

`client/custom.lua` and `server/custom.lua` are not escrowed:

| Hook | Side | Use |
|---|---|---|
| `CanOpenTablet(source)` | server | return `false` to block |
| `CanStartRobbery(source, robbery)` | server | return `false` to block |
| `OnRobberyStarted(source, robbery)` | server | after a start |
| `OnSecurityViolation(source, kind, name)` | server | logging |
| `OnTabletOpened()`, `OnTabletClosed()` | client | |
| `OnRobberyHud(payload)` | client | when the task panel opens |

## Server exports

```lua
exports['bxnde-robberies']:GetSettings()            -- current settings
exports['bxnde-robberies']:OpenSettings(source)     -- settings panel (permission checked)
exports['bxnde-robberies']:OpenTablet(source, skipItem)
exports['bxnde-robberies']:GetRobberies()           -- every robbery with overrides and guide data
exports['bxnde-robberies']:GetRobberiesFor(source)  -- the tablet data of a player (have, blocked, ready)
exports['bxnde-robberies']:StartRobbery(source, id) -- { ok, error?, vars? } with every check
exports['bxnde-robberies']:GetCrew(source)          -- crew of the running robbery of a player
exports['bxnde-robberies']:ExportGuides()           -- write bxnde_robberies_guides now
exports['bxnde-robberies']:GetXp(source)            -- { enabled, xp, level, cur, next, max, done, failed }
exports['bxnde-robberies']:GetLevel(source)         -- robbery level of a player
exports['bxnde-robberies']:AddXp(source, amount)    -- gained, levelUp (negative takes away)
exports['bxnde-robberies']:SetXp(source, total)     -- sets the XP total
```

## Client exports

```lua
exports['bxnde-robberies']:IsOpen()   -- a window of this resource is open
exports['bxnde-robberies']:Close()    -- closes it
exports['bxnde-robberies']:GetActiveRobbery() -- { title, tier, level, dispatch } of the running robbery or nil
```

## Events

Server (`AddEventHandler`):

```lua
AddEventHandler('bxnde-robberies:server:settingsSaved', function(settings) end)
AddEventHandler('bxnde-robberies:server:started', function(source, id, name) end)
AddEventHandler('bxnde-robberies:server:xpChanged', function(source, xp, gained, level) end)
```

Client (`AddEventHandler`):

```lua
AddEventHandler('bxnde-robberies:client:menuOpened', function(view) end)   -- 'tablet' | 'config'
AddEventHandler('bxnde-robberies:client:menuClosed', function(view) end)
AddEventHandler('bxnde-robberies:client:refresh', function() end)          -- settings synced
```

## Guides table

`bxnde_robberies_guides`: `id`, `name`, `family`, `tier` (`dara` | `normal` | `stealth`), `level`, `hidden`, `data` (JSON: title, image, items (each with `sources`: shops, drops, note), rewards, money, police, cooldown, minigames, steps, tierText, tierTips), `updated_at`. Rewritten on start, every 15 minutes and after saving the settings.

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
