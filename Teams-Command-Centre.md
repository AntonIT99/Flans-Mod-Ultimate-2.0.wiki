# Teams Command Centre

The Teams command centre is the operators' screen for setting up and running Teams rounds, and, with the NPC Vehicles &
Soldiers module, the skirmishes and wars its bots fight. Almost everything that otherwise takes `/teams` commands can be
done here with buttons, lists and fields.

## Opening it

- Press **F7** (rebind it under *Options → Controls → Flan's Mod Ultimate: General → Open Teams Command Centre*). Press it
  again, or Esc, to close the screen.
- Or type `/teams admin` or `/teams gui`.

It needs operator permission level 2. In single player, that means a world with cheats allowed.

## How it works

Every change made in the screen runs the matching `/teams` command on the server, with your own permissions, exactly as
if you had typed it. The command's answer appears in the status bar at the bottom of the screen instead of the chat;
hover it to read every line when a command answered with several. Anything a command refuses, the screen refuses for
the same reason.

The screen refreshes on its own every few seconds, so the round clock, scores and bot counts stay current. Text you are
typing is kept while it refreshes. After a change succeeds, the fields of that page show the server's values again.

Destructive actions, such as removing a map with its rounds or stopping a skirmish, ask for confirmation first.

## Pages

| Page | What it does |
|---|---|
| **Overview** | The round being played with its clock, standings and score limit; next round, stop round, start the next round; Teams on or off; the operator kit. Until the first round can be played, a *Getting started* list shows what is missing, with a button for the next step. |
| **Rotation** | The rounds in playing order. Start one now, queue it as the next round, move it earlier or later, change its length and score limit, choose its attackers (Domination and Conquest), or remove it. **+ New round** opens a builder: pick the map and game type, then click teams onto up to four sides; teams on one side are allies. Rounds whose game type needs capture points their map does not have are flagged. |
| **Maps** | Create a map in the dimension you are in, rename it, set its deployment image, and set or clear its playing area from two corners (**Here** fills in the block you stand in). **+ Round on this map** opens the round builder with the map chosen. |
| **Rules** | Every Teams rule as a switch, grouped into Protection and Combat, weapon drops, how long abandoned driveables last, the sea level, the arena and survival presets, and the score limit and variables of the game type being played. |
| **Round Rules** | Optional rules for a round or server defaults, with explicit inheritance and value bounds. Also opens from each rotation entry. Changes apply at the next round start. |
| **Eras** | Gives the server, a dimension, the round defaults or a round an [era window](Era-Restrictions): the boundary, the dates and the policies, with a live count of the dated items it blocks. |
| **Timeline** | The items by service dates against the chosen window, under the era bands; drag its brackets to move the window, and set or clear an item's date override. |
| **Server** | Voting, the rounds generator, the length of each stage of the break between rounds, autobalance, the message of the day, the experience multiplier, the ranked loadout pool and bullet lag compensation. |

With the NPC Vehicles & Soldiers module installed on the server, four more pages appear:

| Page | What it does |
|---|---|
| **Factions** | Create managed factions, from scratch or from a Flan team, decide how they treat outsiders, join or leave one, declare war or make peace by clicking another faction, and add Flan teams as branches with their weight, infantry and roles. |
| **Skirmishes** | Draft a skirmish, add sides where you stand, set its intent, end, respawn, tickets, difficulty and protection, then start, pause, resume or stop it; the sides' standings show while it is fought. **Quick** starts one between two factions where you look. Skirmishes can be saved as presets and drafted again here or where they were. |
| **Wars** | Create a war, add its factions, choose the dimensions it is fought in and its rules, and start or stop it. The territory tab draws the chunks around you in the colours of the factions holding them, with the chunks being fought over outlined, and claims or frees chunks around you for a faction. |
| **Bots** | For each round of the rotation: switch its bots on or off, apply a bot preset to it or to every round, open the bot editor, see how the bots of the round being played stand, and place, remove, show or clear the markers bots use on the round's map. |

See [Teams](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Teams), [Teams Bots](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Teams-Bots)
and [NPC Factions and Skirmishes](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/NPC-Factions-and-Skirmishes) for
what each setting means.

The **Rules → Minecraft** tab lists the current world’s gamerules and their values. Select a rule to toggle it or enter an integer and click **Set**. Changes run through the vanilla `/gamerule` command with the operator’s permissions and validation, and are saved with the world. Teams rule presets are available through **Manage presets** on the Teams rule tabs.

## Global health and hit zones

**Rules → Health** applies even with Teams disabled or no round running:

- **Body-part damage modifiers** (`/teams bodyPartDamageModifiers <true|false>`) starts enabled. Turning it off uses 1x damage for head, torso, arm and leg hits on players and humanoid NPCs. Armour and penetration still work normally.
- **Player maximum HP** and **Bot maximum HP** (`/teams playerHealth <HP>` and `/teams botHealth <HP>`) are independent. `0`, the default, keeps the existing configuration, loadout, NPC settings and difficulty scaling. Values from `1` to `1024` override maximum health; two HP equal one heart. Bot health covers Teams, skirmish and war bots. Changing or clearing an override keeps the remaining health percentage, and new spawns start at full health.

**Rules → Combat → Blood Effects** (`/teams bloodEffects <true|false>`) starts
enabled and applies immediately, even outside rounds. It allows temporary ground
splatters from player deaths and heavy hits, and from NPCs whose Wolff's Mod
**Effects → Blood Effects** setting is enabled. It gates players and bots alike;
turning it off prevents new splatters. Splatters last for the client `bloodSplatterSeconds` setting (35 seconds by default),
overridden during an active round by a positive **Ground blood time** (`bloodLife`) rule. The rule is saved with the server's Teams data.

**Rules → Cleanup** offers **Keep corpses** (`/teams corpses true|false`, off by default)
and **Corpse time** (`/teams corpseLife <seconds>`). Fallen bot bodies stay in their death
pose without the red hurt tint; `0` keeps them until the battle ends. **Ground blood time**
(`/teams bloodLife <seconds>`, `0` to `3600`) sets a shared splatter lifetime during rounds;
`0` keeps each client's own setting.

**Rules → Cleanup** also offers **Restore round blocks** (`restoreBlocks`), which restores blocks changed during a round when it ends. The preset manager previews changes before applying Arena, Survival or custom rule presets.

## New commands

Two rotation commands were added for the screen, and work on their own as well:

- `/teams admin round move <index> <to>` moves a round to another place in the rotation.
- `/teams admin round limits <index> <minutes> <score>` changes a round's length and score limit. A round being played
  takes the new score limit at once and keeps its clock.

## Optional round rules

All new restrictions start disabled. On **Round Rules**, select **Server defaults** or a round, select a rule in the scrollable list, then toggle it or enter a value and click **Set**. **Use server default** removes a round override; explicit `false`, `0`, or `-1` values can override enabled defaults. **Reset to built-in default** removes a server override. Changes apply when the round next starts, preserving the match in progress.

| Rules | Behaviour |
|---|---|
| `respawnWaveSeconds` | Shared respawn intervals from the start of combat. `0` preserves normal respawns. A deployment delay must finish before the player's wave. |
| `playerLives` | Total lives including the first. `0` is unlimited. Exhausted players spectate; life use survives reconnects and restarts. Team modes end early when one fielded side retains eligible connected players. |
| `overtimeSeconds` | Maximum extra seconds while a flag is carried or an objective is actively contested or captured. Ends when the threat ends; a winning score still ends the round. `0` disables it. |
| `tankLimit`, `vehicleLimit`, `aircraftLimit`, `shipLimit`, `mechaLimit`, `aaLimit` | Per-side caps shared by allies. `-1` is unlimited; `0` prohibits new vehicles of that category. Other ground vehicles use `vehicleLimit`; ships have their own cap. Existing vehicles remain. Team spawns count immediately; unassigned vehicles count on first boarding. Slots remain assigned to the originating side. |
| `vehicleReplacementSeconds` | Destroyed vehicles reserve their slot for this many seconds. With an unlimited cap, pauses replacements in that side's category. Unloading does not free slots. `0` adds no delay. |
| `captureOnFootOnly`, `maxCaptureWeight` | Ignore riders for capture and optionally cap capture weight per side. `0` weight is unlimited. Players and addon combatants obey these rules. |
| `homeBaseRadius`, `homeBaseNoEntry`, `homeBaseNoDamage` | Zones around headquarters, excluding capture points. No-entry returns enemies to their headquarters; no-damage prevents harm to fighters inside and attacks originating there. Radius defaults to 16 blocks; both restrictions start off. Avoid no-entry on CTF flag bases, because it prevents attackers reaching the flag. |
| `warmupSeconds`, `minimumPlayers`, `requireReady` | Hold the clock, combat and objectives until preparation finishes. Countdown waits for enough players to choose a side and, optionally, one ready player per side. Use **U > Ready** or `/teams ready [true|false]`. `0` disables numeric requirements; readiness starts off. |
| `teamSwitchSeconds`, `preventLeadingSideJoin` | Cooldown after entering a side, and an optional restriction against making a leading side larger than the smallest side. Spectating does not reset the cooldown. Operators can still force moves. |
| `flagNoVehicles`, `flagNoFlight`, `flagBannedItems` | Prevent carriers riding mounts, flying or gliding, or using listed items. Enter comma-separated registry IDs, such as `minecraft:bow,minecraft:crossbow`; empty permits all equipment. |
| `eraWindow` | Limits the round's participants, its bots and what its spawners create to equipment of a period, such as `between WW2 1946`. Empty allows all equipment. See [Era Restrictions](Era-Restrictions). |
| `showEnemyNameplates`, `hideAllNameplates`, `hideKillMessages`, `restrictSpectators` | Optional visibility rules. Hide-all overrides show-enemy names. Kill suppression covers the mod feed and vanilla death announcements. Restricted non-operator spectators follow living allies or remain at headquarters; free movement and spectator teleports are disabled. |

Commands use rotation indexes starting at `0`:

```text
/teams admin roundrule defaults respawnWaveSeconds 15
/teams admin roundrule 0 playerLives 3
/teams admin roundrule 0 playerLives inherit
/teams admin roundrule 0 flagBannedItems "minecraft:bow,minecraft:crossbow"
/teams admin roundrule 0 playerLives
```

The last command reads the effective saved value. Configuration and enforcement remain server-side. Old rounds inherit server defaults, whose built-in values preserve previous gameplay.

## Adding pages

Addons can add their own pages to the screen through the API; see
[API → Teams command centre](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/API#teams-command-centre-api-031).


## Share settings with preset files

Open **Rules → Manage presets** for global Teams rules, or **Bots → Manage presets** for the selected rotation round's full bot configuration. **Save current** captures the server's current settings under a name of 1–32 lower-case letters, digits, hyphens or underscores. Existing names require confirmation before replacement. The built-in **arena** and **survival** rule presets cannot be overwritten or deleted and keep their existing behaviour: each changes only its predefined subset of rules.

Select a preset and click **Preview** to see its changes, then **Apply** and confirm. For bots, **Preview all** previews every round; the subsequent **Apply** targets all of them. Bot previews show source-to-destination team mapping and missing classes, vehicles, squad templates or NPC clones. Referenced content packs, squad templates and clones must also exist on the destination server; preset files do not bundle them. Matching team identifiers keep their forces; other teams take the source force at the same position in the round's team list.

**Import** selects a JSON file on your computer and adds its validated settings to the server's preset library. It does not apply the settings. **Export** downloads the selected server preset to a JSON file on your computer. Both work when connected to a dedicated server. File dialogs start in these folders inside your Minecraft instance, and let you choose another location:

- Global Teams rules: `config/flansmodultimate/presets/teams/`
- Bot settings: `config/wolffsmodnpcs/presets/bots/`

**Open folder** opens that local folder. The server stores its own libraries independently: Teams custom presets under `config/flansmodultimate/presets/teams/.library/`, and bot presets in the existing `config/wolffsmodnpcs/bot-presets.json`. Files have an explicit type and format version and are limited to 256 KiB. Wrong types, unsupported versions and invalid settings are rejected without applying them. Rule snapshots include global protection, combat, health, cleanup and sea-level settings; Minecraft gamerules, game-type variables and Round Rules are separate.

Server-console equivalents use `/teams preset <library> <action>`. Libraries are `flansmodultimate:teams` and, with the NPC module, `wolffsmodnpcs:bots`:

```text
/teams preset flansmodultimate:teams list
/teams preset flansmodultimate:teams save my-rules
/teams preset flansmodultimate:teams preview my-rules
/teams preset flansmodultimate:teams apply my-rules
/teams preset flansmodultimate:teams export my-rules
/teams preset flansmodultimate:teams import shared-rules
/teams preset wolffsmodnpcs:bots save my-bots 0
/teams preset wolffsmodnpcs:bots preview my-bots all
/teams preset wolffsmodnpcs:bots apply my-bots all
/teams preset wolffsmodnpcs:bots remove my-bots
```

Command import/export uses `<name>.json` inside the corresponding **server** preset folder. For an intentional overwrite, append a target and `replace`; use `global` as the placeholder target for global rules, for example `/teams preset flansmodultimate:teams save my-rules global replace`. Bot save requires a round index or `current`; apply and preview also accept `all`. Commands require operator permission level 2 and can apply directly, without the GUI's preview confirmation.
