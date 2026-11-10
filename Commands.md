# Commands

This page documents every command registered by Flan's Mod Ultimate 2.0. Commands
marked **Operator** require Minecraft permission level 2 (normally an operator or a
command block). Commands marked **Player** must be run by a player and cannot be run
from the server console unless a player argument is explicitly shown.

Syntax notation:

- `<value>` is required.
- `[value]` is optional.
- `<player>` accepts one player; `<players>` also accepts selectors that resolve to
  multiple players, such as `@a`.
- Coordinates support Minecraft's normal absolute and relative (`~`) notation.
- IDs for teams, classes, maps, game types, loadout pools, and reward boxes come from
  the currently loaded content and configuration. Use the corresponding `/teams list`
  command to discover them. They are unique across content packs, which may differ from
  the `ShortName` a pack wrote; see [Shortnames shared by two content
  packs](#shortnames-shared-by-two-content-packs).

## Command Overview

### `/flansmodultimate help`

Available to everyone, including the server console. Lists every main-mod command
root and alias, with descriptions and operator requirements. Click a yellow help
command to fill the chat input. Teams commands refer to `/teams help`; other
server commands refer to Minecraft's `/help <root>` for syntax. Also lists the
client-only `/flansrenderstats`, `/flansdebug aimoffset`, and
`/flansmodultimate reloadModels` commands.

## Aim Offset Preview

`/flansmodultimate debug` is an alias for `/flansdebug`, including server debug
commands and the client-only aim offset preview.

### `/flansdebug aimoffset [x y z | reset | clear]`

**Permission:** Everyone; **executor:** Client player

Temporarily overrides `animAimOffset` for the held gun type on your client. Selects
the main-hand gun, falling back to the off hand. With no arguments, reports the
effective offset and whether it comes from a preview or the pack/model.

- `/flansdebug aimoffset 0 1 0` raises the aimed gun by one model unit. Values use the
  same units as `translateAll`, scaled by `ModelScale`, and blend with aim progress.
- `/flansdebug aimoffset reset` restores the selected gun type's pack/model value.
- `/flansdebug aimoffset clear` removes all previews, without requiring a held gun.

The preview affects all copies of that gun type rendered in first person on your
client. It survives switching guns and resource reloads until reset, cleared, or
the client restarts. It does not modify pack files or server state. Copy the
reported `animAimOffset x y z` line into the gun definition to keep the result.

## Reload Client Models

### `/flansmodultimate reloadModels`

**Permission:** Any player; **executor:** Client

Clears client model instances, GPU geometry, and model preview caches without
reloading textures, sounds, or other resources. Models are recreated as needed,
or immediately when the client is configured to preload all models.

For Java model edits, first compile and HotSwap the changed class through
IntelliJ's debugger, then run this command to recreate the model using the loaded
code. The command does not compile Java or reload class definitions. If an
installed content pack overrides the edited built-in model, enable
`preferBuiltInModelClasses` in the client configuration.

## Default Ammo

### `/defaultammo [amount]`

**Permission:** Operator; **executor:** Player

Gives the executing player the default ammunition for every supported item held in
the main or off hand: guns, AA guns, and driveables. If neither hand holds an item
with default ammunition, the command falls back to the driveable, AA gun, or
deployed gun the player is riding. If the inventory is full, ammunition is dropped
at the player's position.

- `amount` is an integer from `1` to `64` and defaults to `1`.
- Guns, AA guns, and deployed guns use their first configured ammunition type.
- A driveable gives each distinct default round required by its mounted guns and
  bomb, mine, missile, or shell banks. A mecha also includes the defaults for guns
  currently installed in its hand-tool slots.
- When both hands contain supported items, duplicate ammunition types are given
  only once.
- Ammo items are created fully loaded with their configured rounds-per-item value.

Examples:

```text
/defaultammo
/defaultammo 16
```

## Rearm a Driveable or Mounted Gun

### `/rearm [ammo]`

**Permission:** Operator; **executor:** Player

Loads the ridden driveable, AA gun, or deployed gun, or the driveable item held in
either hand, with the main hand checked first.
Riding any driveable seat works, not only the driver's. Nothing is taken from the
player's inventory; this is the mounted-weapon equivalent of `/defaultammo`.

Three groups of slots are filled, each from the driveable's own definition:

| Slots | Filled with |
| --- | --- |
| Gun ammunition, one per `AddGun` mount and per passenger gunner seat | That gun's own default ammunition, exactly as `/defaultammo` gives it for a held gun. |
| `BombSlots` | The driveable's first declared bomb or mine round, when it declares a bomb or mine weapon bank. |
| `MissileSlots`, spelled `ShellSlots` by tanks | The driveable's first declared missile or shell round, when it declares a missile or shell weapon bank. |

A mecha has none of those banks. Instead, each gun held in its tool slots gets a
stack of its default ammunition in a free cargo slot, which is where a mecha
reloads its hand guns from.

For a ridden AA gun, every barrel's ammunition slot is filled with the AA gun's
default round. A deployed gun has its single loaded-ammunition slot filled with its
gun definition's default round. The same keep, top-up, explicit replacement, and
displaced-ammunition rules described below apply to both.

**How the default round is chosen.** A weapon bank takes the first entry of the
driveable's own `Ammo` and `AddAmmo` list that belongs to that bank, the same way
the first entry of a gun's list is that gun's default round. Definitions that
declare bomb or shell slots and no ammunition at all, relying on `AcceptAllAmmo`,
fall back to the *least destructive* registered round of the right kind, preferring
one from the driveable's own content pack. That keeps the pick stable across loads
and stops an aircraft being rearmed with the largest bomb some unrelated pack
happens to register. Name the round explicitly when you want a different one.

**What is left alone.** Ammunition already loaded is kept, and a partly spent item
is topped back up to its full rounds-per-item. Running the command again therefore
rearms without discarding a loadout assembled by hand.

`ammo` names one ammunition short name and overrides every default above. It is
loaded into every slot that accepts it and **does** replace ammunition already
loaded; whatever it displaces is put back into the player's inventory, or dropped
at their position if the inventory is full. Slots that do not accept the named
round are reported and left untouched. Tab completion offers only the rounds the
current target can actually take.

Each bank is reported on its own line, with the count loaded, topped up, replaced
or left as loaded, and the round used. A bank that could not be filled is reported
in red with the reason, and the rest of the driveable is still loaded.

```text
=== A-10 Thunderbolt rearmed ===
  GAU-8 Avenger (1 slot): 1 loaded (30mm HE)
  bombs (7 slots): 5 loaded, 2 topped up (FAB-100 Bomb)
Rearmed A-10 Thunderbolt: 7 slots
```

Reloading a driveable's weapon inventory takes the crew the definition's
`ReloadTimePrimary` and `ReloadTimeSecondary`, exactly as loading it by hand does,
so the weapons stay unavailable for that long after the command runs.

Examples:

```text
/rearm
/rearm BombUSSRFAB500
```

## Allowed Gun Attachments

### `/flansmodultimate attachments`

**Permission:** Player

Lists the attachments explicitly accepted by the Flan's Mod gun held in either hand;
the main hand is checked first. Each entry includes the localized item name and its
modern registry ID. Guns configured to accept every compatible attachment report
that policy directly instead of printing the complete attachment catalog.

`/flansmodultimate attachment` is an alias.

Example:

```text
/flansmodultimate attachments
```

## Digital Ammo

All `/digitalammo` commands require **Operator** permission and only work while the
digital ammo system is enabled in the common config. Ammo type numbers start at `1`;
the maximum is the configured `digitalAmmoNumTypes` value (seven by default).

| Command | Effect |
| --- | --- |
| `/digitalammo set <players> <type> <amount>` | Replaces the selected players' amount for one ammo type. `amount` must be `0` or greater. |
| `/digitalammo add <players> <type> <amount>` | Adds the non-negative amount to one ammo type for the selected players. |
| `/digitalammo fill <players> <type\|all>` | Fills one type, or every configured type, to each player's maximum capacity. |
| `/digitalammo get <players>` | Prints the current amount of every configured ammo type for each selected player. |

Examples:

```text
/digitalammo set Steve 1 250
/digitalammo add @a 2 50
/digitalammo fill @a all
/digitalammo get Steve
```

## Flan's Mod Particles

### `/fmparticle <name> [pos] [delta speed count [scale] [viewers]]`

**Permission:** Operator

Spawns a named Flan's Mod particle for clients in the command source's current
dimension. Only viewers within 512 blocks of the particle position receive it.

The accepted forms are:

```text
/fmparticle <name>
/fmparticle <name> <x> <y> <z>
/fmparticle <name> <x> <y> <z> <dx> <dy> <dz> <speed> <count>
/fmparticle <name> <x> <y> <z> <dx> <dy> <dz> <speed> <count> <viewers>
/fmparticle <name> <x> <y> <z> <dx> <dy> <dz> <speed> <count> <scale>
/fmparticle <name> <x> <y> <z> <dx> <dy> <dz> <speed> <count> <scale> <viewers>
```

- `name` is the particle name understood by the Flan's Mod client renderer.
- `pos` defaults to the command source's position.
- `delta` defaults to `0 0 0` and controls positional spread when `count` is above
  zero. When `count` is zero it instead supplies the particle's motion direction.
- `speed` and `scale` must be `0` or greater. They default to `0` and `1`.
- `count` must be `0` or greater. A value of `0` creates one particle; a positive
  value creates that many particles with randomized spread and velocity.
- `viewers` accepts players or a player selector. If omitted, all online players are
  considered, subject to the dimension and distance checks.

Examples:

```text
/fmparticle fm_smoke
/fmparticle explode ~ ~1 ~ 0.5 0.5 0.5 0.1 20
/fmparticle flare 100 70 100 0 1 0 0.2 1 2 @a
```

## Teams

For a player-focused explanation of the modes, flag objectives, classes, loadouts,
and arena setup, see [Teams](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Teams).

`/teams` is the primary command. `/team` and `/flansteams` are exact aliases, so any
syntax below can use any of the three roots.

Running `/teams` or `/teams help` prints a short in-game command summary.

Operators can give most of these commands from the [Teams Command Centre](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Teams-Command-Centre) screen instead: `/teams admin` or `/teams gui` opens it, as does F7. Two rotation commands came with it: `/teams admin round move <index> <to>` moves a round to another place in the rotation, and `/teams admin round limits <index> <minutes> <score>` changes its length and score limit.

### Player commands

| Command | Executor | Effect |
| --- | --- | --- |
| `/teams join <team>` | Player | Selects a team for the player's next respawn. The request can fail if the team is unavailable or would unbalance the round. |
| `/teams class <class>` | Player | Selects an available class for the player's selected team and rank. Changing class on the team you are already playing for takes effect at your next spawn; changing team counts as defecting and kills you where you stand. |
| `/teams score` | Player | Shows the current score, kills, and deaths. |
| `/teams motd` | Anyone | Prints the server's teams message of the day. |
| `/teams vote <option>` | Player | Votes in the active round vote. `option` is from `1` to `5`. |
| `/teams stats` | Player | Shows the player's persistent rank, XP, kills, deaths, and flag captures. |
| `/teams stats <player>` | Operator | Shows persistent stats for another online player. |
| `/teams leaderboard` | Anyone | Shows up to ten persistent player records, ordered by total XP. |
| `/teams loadouts` | Player | Opens the ranked loadout screen when a loadout pool is active. |
| `/teams prestige` | Player | Trades a maxed rank (rank 30, or the highest rank of the active loadout pool) for a prestige level, up to five times. Rank and XP start over. |
| `/teams deploy` | Player | Opens the deployment map during a Conquest or Assault round. Operators can edit its layout there. |
| `/ranks <stats [player]\|leaderboard\|prestige>` | Player | The rank commands of the Labjac fork; the same as the `/teams` commands of those names. |

### Listing content and configuration

These commands do not require operator permission.

| Command | Output |
| --- | --- |
| `/teams list gametypes` | Loaded game type IDs, names, and how many teams and sides each takes. |
| `/teams list teams` | Loaded team IDs and names. |
| `/teams list classes` | Loaded class IDs, names, and required ranks. |
| `/teams list maps` | Configured map IDs, names, and dimensions. |
| `/teams list rounds` | Configured round indices, game types, maps, teams, time limits, and score limits. |
| `/teams list loadouts` | Loaded ranked loadout pool IDs and names. |
| `/teams list rewardboxes` | Loaded reward box IDs and names. |

The legacy aliases `/teams listGametypes`, `/teams listMaps`, `/teams listRounds`, and
`/teams listAllTeams` remain available. Prefer the grouped `/teams list ...` forms in
new documentation and scripts.

Every ID these commands print is unique across content packs and is the ID the other
teams commands expect; see [Shortnames shared by two content
packs](#shortnames-shared-by-two-content-packs) for what happens when two packs pick the
same name. To try a class or a team's uniform without running a round at all, see [Try a
Player Class](#try-a-player-class) and [Try a Team](#try-a-team).

### Operator shortcuts and compatibility commands

All commands in this section require **Operator** permission.

| Command | Effect |
| --- | --- |
| `/teams on` | Enables the teams system. |
| `/teams off` | Disables the teams system. |
| `/teams explosions <true\|false>` | Enables or disables terrain damage from explosions. |
| `/teams forceAdventure <true\|false>` | Controls whether adventure mode is forced on respawn. |
| `/teams forceAdventureMode <true\|false>` | Alias of `forceAdventure`. |
| `/teams fuelNeeded <true\|false>` | Controls whether vehicles require fuel. |
| `/teams vehiclesCanZoom <true\|false>` | Allows or prevents fallback 7x driver zoom on ground vehicles without configured optics. Explicit content-pack scopes work independently; see [Vehicle Optics](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Vehicle-Optics). |
| `/teams overrideHunger <true\|false>` | When true, players do not get hungry during rounds. `/teams noHunger` is an alias. |
| `/teams bombs <true\|false>` | Allows or forbids dropping bombs. `/teams allowBombs` is an alias. |
| `/teams shells <true\|false>` | Allows or forbids firing vehicle shells. |
| `/teams bullets <true\|false>` | Allows or forbids firing bullets. `/teams bulletsEnabled` is an alias. |
| `/teams canBreakGuns <true\|false>` | Controls whether deployed guns and AA guns can be broken. |
| `/teams canBreakGlass <true\|false>` | Controls whether shots break glass. |
| `/teams restoreBlocks <true\|false>` | Restores map block changes when rounds end, stop or switch (default `false`). |
| `/teams survivalCanBreakVehicles <true\|false>` | Controls whether survival players can break vehicles. |
| `/teams survivalCanPlaceVehicles <true\|false>` | Controls whether survival players can place vehicles. |
| `/teams armourDrops <true\|false>` | Controls whether Flan's armour drops when a player dies. `/teams armorDrops` is an alias. |
| `/teams weaponDrops <on\|off\|smart>` | What a dying player drops of their weapons. `on` drops everything normally. `off` removes guns, planes, vehicles, AA guns and bullets from the drops. `smart` drops each gun type once, as a bundle that carries the dead player's matching ammunition; the other weapon items are removed. |
| `/teams vehiclesBreakBlocks <true\|false>` | Controls whether driveables break blocks. |
| `/teams alliedSpawns <true\|false>` | Controls whether allied teams of a round come back at each other's bases. Off by default; a team with no base of its own on the map shares those of its allies either way. |
| `/teams <mgLife\|planeLife\|vehicleLife\|mechaLife\|aaLife> <seconds>` | How long an unused deployed gun, plane, vehicle, mecha or AA gun stays before despawning. `0` keeps it forever. |
| `/teams useRotation <true\|false>` | `true` plays the configured rotation in order; `false` lets players vote for the next round. |
| `/teams autobalance <true\|false>` | Turns automatic team balancing on or off for the current game type (TDM and CTF). Balancing compares sides, so allied teams count together. |
| `/teams setRound <index>` | Makes the round at the given index the next one played, whether the current round ends on its own, is skipped, or a vote would pick another. |
| `/teams goToMap <index>` | Starts the round at the given index straight away. |
| `/teams ping` | Lists every player's ping and the average. |
| `/teams bltss [<min> <divisor>]` | Shows, or sets and saves, the lag compensation described below. `/teams showbltss` only shows it. |
| `/teams start` | Starts the next configured round. |
| `/teams nextRound` | Advances to the next configured round. |
| `/teams getOpKit` | Gives the executing player the teams operator kit. `/teams getSticks` and `/teams getOpSticks` are aliases. |
| `/teams setloadoutpool <id>` | Selects a ranked loadout pool; use `none` to clear it. |
| `/teams xpmultiplier <value>` | Sets the teams XP multiplier from `0` to `100`. |
| `/teams xp <player> <amount>` | Grants a positive amount of teams XP to one online player. |
| `/teams resetrank <player>` | Resets one online player's ranked progress. |
| `/teams giverewardbox <player> <box>` | Grants a loaded reward box to one online player. |
| `/teams setRank <rank> [player]` | Puts a player (yourself by default) at the start of a rank. `/teams admin setrank` is the same. |
| `/teams addMap <id> <name>` | Creates a map in the current dimension, as `/teams admin map add`. |
| `/teams addMapWithBounds <from> <to> <id> <name>` | Creates a map with a playing area between two block positions. Players of a round who stay outside it for 20 seconds are killed. |
| `/teams removeMap <id>` | Removes a map and its rounds. |
| `/teams renameMap <id> <name>` | Changes a map's display name. `/teams setMapName` is an alias. |
| `/teams setMapImage <id> <image>` | Sets the deployment map background to `textures/gui/deploy/<image>.png`; `none` clears it. Names may only contain letters, digits, `_` and `-`. |
| `/teams addRound <map> <gametype> <side> [vs <side>]... <minutes> <score>` | Adds a round, as `/teams admin round add`. `addToRotation`, `addMapToRotation` and `addRotation` are aliases. |
| `/teams removeRound <index>` | Removes a round. `removeFromRotation`, `removeMapFromRotation` and `removeRotation` are aliases. |
| `/teams listRotation` | Lists the configured rounds, as `/teams list rounds`. |
| `/teams pacifism <true\|false>` | While on, nobody can fire a gun or vehicle weapon or throw a grenade, and driveables stand still. |
| `/teams movieProp <true\|false>` | While on, every driveable runs at full throttle on its own and needs no fuel, for filming. |
| `/teams seaLevel <y\|default>` | Overrides the sea level that depth charges measure their depth from; `default` restores each dimension's own. A bullet's `DepthChargeSeaLevel` still wins. |
| `/teams shake <strength>` | Shakes your own screen like an explosion of that strength, to try out `powerShake` values. |

### Round terrain restoration

Enable `/teams restoreBlocks true` before starting a round to allow destructive weapons without permanently damaging the arena. The server records the original state of each changed block, including block-entity data, and restores it when the round ends, is stopped, or is replaced by another round. It also records intermission damage and restores that before the next round. The journal is saved with the world, so normal server restarts retain it.

Restoration covers the current map's bounds, including their boundary blocks. Without bounds it covers the entire map dimension; define bounds to keep unrelated builds outside the rollback area. Explosions, shot-out glass, vehicle damage, fire, fluid changes and player block placement or breaking are covered when they use normal world block changes. Enabling the rule mid-round only protects subsequent changes. Disabling it stops recording new changes; already recorded changes are still restored.

This restores terrain, not a complete world snapshot: player inventories, dropped items, entities, and container inventory changes that do not change a block state are not rolled back. Use it for arenas rather than survival economies. Restoration is synchronous, so extensive destruction can briefly delay the server at round end. Normal world saves persist the journal; abrupt crashes retain the usual world-save limitations.

`getOpKit` is player-only. It gives one operator stick, 16 each of flagpoles,
player spawners, item spawners, and vehicle spawners, and five capture points; overflow
is dropped at the player's position.

The individual rules are the same ones the `arena` and `survival` presets set all at
once; each command changes one of them and keeps the others. They are saved with the
world.

**Lag compensation.** A player sees other players and NPCs a little behind the server:
by their ping, and by the 3 ticks the client takes to glide each one to the position
the server sent. A player's shot therefore checks its targets where they were
`min + ping / divisor + 3` ticks ago, with the ping in milliseconds, and also accepts a
hit one tick either side. Shots fired by NPCs and automated weapons check targets
where they are. A `divisor` of `0` ignores the ping. `min` is `0..100` and `divisor` `0..1000`; the defaults are `0` and
`50`. The values are stored as `bulletSnapshotMin` and `bulletSnapshotDivisor` in the
common config, so they also survive restarts.

### Preferred administration commands

Every `/teams admin ...` command requires **Operator** permission. These grouped forms
are preferred for server administration.

#### System and round control

| Command | Effect |
| --- | --- |
| `/teams admin enabled <true\|false>` | Enables or disables the teams system. |
| `/teams admin voting <true\|false>` | Enables or disables round voting. |
| `/teams admin start [index] [force]` | With no index, starts the next round. With a zero-based index, starts that configured round; `force` starts it even when an era window leaves one of its teams without a class. |
| `/teams admin next` | Advances to the next configured round. |
| `/teams admin setnext <index>` | Makes the round at the given index the next one played, as `/teams setRound`. |
| `/teams admin ping` | Lists every player's ping and the average. |
| `/teams admin bltss [<min> <divisor>]` | Shows, or sets and saves, the lag compensation. |
| `/teams admin stop` | Stops the current round. |
| `/teams admin arena` | Applies the built-in arena preset. |
| `/teams admin survival` | Applies the built-in survival preset. |
| `/teams admin kit` | Gives the executing player the teams operator kit described above. |

The `kit` form is player-only.

#### The break between rounds

When a round ends the server runs up to three stages in order before the next round
starts: the **scoreboard**, then the **rank update** screen where a loadout pool is
active, then **voting** where it is enabled. Setting a stage's duration to `0` skips it.

| Command | Effect |
| --- | --- |
| `/teams admin scoreDisplayTime <seconds>` | How long the end-of-round scoreboard stays up. |
| `/teams admin rankUpdateTime <seconds>` | How long the rank and XP results stay up. Only applies while a loadout pool is selected. |
| `/teams admin votingTime <seconds>` | How long players have to vote for the next round. |
| `/teams admin autobalancetime <seconds>` | How often autobalance runs during a round, with a 10-second warning. Minimum `11`. |
| `/teams admin roundsGenerator <true\|false>` | Enables automatic round generation from the loaded maps and game types. |

#### Message of the day

The greeting appears as the header of the ranked loadout screen.

| Command | Executor | Effect |
| --- | --- | --- |
| `/teams motd` | Anyone | Prints the current message of the day. |
| `/teams motd <text>` | Operator | Sets it. The rest of the line is used verbatim; a blank value restores the default. |
| `/teams admin motd <text>` | Operator | Grouped form of the same setting. |

#### Ranked progression

| Command | Effect |
| --- | --- |
| `/teams admin loadoutpool <id>` | Selects a loaded ranked loadout pool; use `none` to clear it. |
| `/teams admin xpmultiplier <value>` | Sets the teams XP multiplier from `0` to `100`. |
| `/teams admin xp <player> <amount>` | Grants a positive amount of teams XP to one online player. |
| `/teams admin resetrank <player>` | Resets one online player's ranked progress. |
| `/teams admin giverewardbox <player> <box>` | Grants a loaded reward box to one online player. |

#### Map and round configuration

| Command | Effect |
| --- | --- |
| `/teams admin map add <id> <name>` | Creates a map in the command source's current dimension. `id` is one word; `name` may contain spaces. |
| `/teams admin map remove <id>` | Removes a configured map. |
| `/teams admin round add <map> <gametype> <side> [vs <side>]... <minutes> <score>` | Adds a round. Each `side` is one team ID, or several allied ones joined by `+` with no spaces; up to four sides are separated by the word `vs`. One quoted comma-separated list such as `"red,blue"` is also accepted in place of the sides. How many teams and sides a game type takes is shown by `/teams list gametypes`. `minutes` is `1..1440`; `score` is a positive integer. |
| `/teams admin round remove <index>` | Removes the round at the given zero-based index. Use `/teams list rounds` to find indices. |
| `/teams admin round attackers <index> <side\|none>` | Plays a Domination or Conquest round attacker against defender: the side, numbered from 1, attacks and the others defend the points they start with and cannot capture. `none` lets every side capture again. See [Teams](Teams#attackers-and-defenders). |
| `/teams admin setvariable <name> <value>` | Sets a supported variable on the current game type. Both arguments are single words. `scorelimit` works with every game type and changes the score limit of the round being played. |

Examples:

```text
/teams admin map add desert_arena Desert Arena
/teams admin round add desert_arena TDM red vs blue 15 50
/teams admin round add desert_arena con us+uk vs germany+italy 20 300
/teams admin start 0
/teams admin setvariable friendlyFire false
```

### Bots

With the NPC Vehicles & Soldiers module, `/teams ai` sets up the bots that fight Teams
rounds: `/teams ai round <current|index> ...` for a round's force sizes, classes,
squads, vehicles, budgets, tickets, difficulty, name tags and scoreboard,
`/teams ai template ...` for squad templates, `/teams ai marker <map> ...` for map
markers (`show` draws them for two minutes), `/teams ai status`
and `/teams ai clear` for the round being played, and `/teams ai editor [round]` for
the same settings in a screen. Players use `/teams ai board` and `/teams ai dismount`
to have allied bots man their vehicle's guns, `/teams ai order follow|hold|release`
and `/teams ai order attack|defend <point>` to order the squads around them, and
`/teams ai commander take|leave` for their side's command seat, `/teams ai squad lead|leave`,
`/teams ai rally` and `/teams ai spawn base|squad|rally` to lead a squad of bots and spawn on
it, and operators use `/teams ai preset ...` for saved bot settings. See
[Teams Bots](Teams-Bots) for every setting.

### Factions and skirmishes

Outside Teams rounds, `/teams faction ...` manages Custom NPCs factions for battles:
`create`, `remove`, `branch` for the Flan teams that serve them and what each fields, and
`outsiders`. For any Custom NPCs faction, operators set `hostile`, `peace`, `allied` and
`neutral` between factions, who may join it with `joining`, and make players members with
`member`; players use `join`, `leave`, `list` and `info`. `/teams skirmish ...` drafts, starts, pauses, resumes, shows
and stops battles between them, and `/teams skirmish quick <faction> <faction>` starts
one where the player looks. `/teams war ...` sets up endless wars over territory, whose
engagements open where players come near the front. See
[NPC Factions and Skirmishes](NPC-Factions-and-Skirmishes).

## Era Restrictions

`/flansmodultimate era ...` dates items and limits equipment to a period: `date set|clear|show|list`,
`server set|clear`, `dimension <dimension> set|clear`, `check [player] [item]`, `bypass [on|off]`,
`untag` and `eras list|reload`. Rounds use the `eraWindow` round rule, skirmishes
`/teams skirmish era <skirmish> <window>|clear` and wars `/teams war era <war> <window>|clear`. See
[Era Restrictions](Era-Restrictions) for the date and window syntax and what each blocks.

## Try a Player Class

`/tryclass` equips a teams player class outside of a round, so a class can be tried
without first configuring a map, a game type and two teams. All forms require **Operator** permission. `/tryclass <class>` and
`/tryclass clear` act on the executing player and cannot be run from the console;
`/tryclass list` can.

| Command | Effect |
| --- | --- |
| `/tryclass <class>` | Empties the carried items, wears the class armour, gives the class starting items, and applies the class skin. |
| `/tryclass clear` | Empties the carried items and forgets the class, removing the class skin. |
| `/tryclass list` | Lists every loaded class. |
| `/tryclass list <team>` | Lists the classes belonging to one team. |
| `/tryclass list <content pack>` | Lists the classes belonging to one content pack. |

Neither form touches the armour slots. To put on or take off armour, use
[`/tryteam`](#try-a-team).

### Equipping a class

`/tryclass <class>` takes a class ID as shown by `/tryclass list` or
`/teams list classes`, and performs the same steps the teams system performs when a
player spawns into a round:

- The carried inventory and the off hand are emptied first. The armour slots are not.
- The class `Hat`, `Chest`, `Legs`, and `Shoes` entries are worn. A slot the class does
  not define keeps whatever is already worn, which is how a real spawn lets team armour
  fill the gaps the class does not cover.
- Every `AddItem` entry is given, with the requested amount and damage value. Guns are
  built with the attachments written after `+` in the entry and are loaded with their
  default ammunition. Paintable items also receive the optional `Paintjob=id` selected
  after amount and damage, for example `AddItem romanScutumImperial 1 0 Paintjob=2`.
- Items that do not fit are dropped at the player's position.
- The class is recorded on the player, so a class with a `SkinOverride` is drawn on
  that skin for every client that has player class skin overrides enabled.

Because the armour slots survive, one team's uniform can be put on once with
`/tryteam <team>` and then kept while trying one class after another:

```text
/tryteam us
/tryclass us_assault
/tryclass us_sniper
```

One part of a real round spawn is deliberately **not** applied, because there is no
round to take it from: the ranked loadout pool. `/tryclass` always gives the class's own
starting items, even when a loadout pool is active, so what you get is exactly what the
class definition declares.

No team is joined and the round state is not touched. The class is remembered across
respawns until it is changed or cleared.

`UnlockLevel` is ignored: any class can be equipped regardless of the executing
player's rank, which is the point of the command.

### Clearing the class

```text
/tryclass clear
```

This empties the carried items and forgets the class, which removes the skin override.
The armour slots are left as they are, so the team uniform underneath survives; take it
off with `/tryteam clear`.

### Listing classes

`/tryclass list` prints one line per class:

```text
shortname - Display Name (rank 3) [Content Pack]
```

The rank suffix is shown only for classes with a non-zero `UnlockLevel`. The name at
the start of the line is always the name to type. When a class had to be given an alias
because another pack claimed its shortname first, the pack's own spelling follows it in
parentheses (see [Shortnames shared by two content
packs](#shortnames-shared-by-two-content-packs)):

```text
assault_2 (= assault) - Assault [Modern Warfare]
```

The optional filter is resolved as a team ID first, then as a content pack name.
Content pack names are matched loosely: case, spaces, underscores, and hyphens are
ignored, so `modernwarfare`, `Modern Warfare`, and `modern-warfare` all match the same
pack. Tab completion offers team IDs followed by the names of every content pack that
defines at least one class.

Examples:

```text
/tryclass list
/tryclass list us
/tryclass list Modern Warfare
/tryclass mw_assault
/tryclass clear
```

### Class names that collide with a subcommand

`clear` and `list` are matched as subcommands before the class argument. A class whose
ID is literally `clear` or `list` therefore cannot be selected by name; use the team or
content pack listing to inspect it, and `/teams class <class>` inside a round to select
it.

## Try a Team

`/tryteam` wears the armour a team issues, outside of a round. It is the companion of
[`/tryclass`](#try-a-player-class): a team contributes the armour a player spawns in, so
this puts on exactly the pieces the team defines. All forms require **Operator** permission. `/tryteam <team>` and `/tryteam clear` act on the
executing player and cannot be run from the console; `/tryteam list` can.

| Command | Effect |
| --- | --- |
| `/tryteam <team>` | Wears the team's `Hat`, `Chest`, `Legs`, and `Shoes` pieces. |
| `/tryteam clear` | Empties the armour slots. |
| `/tryteam list` | Lists every loaded team. |
| `/tryteam list <content pack>` | Lists the teams belonging to one content pack. |

No team is actually joined: no round state, score, or team membership changes, and the
carried inventory is left alone. Only the four armour slots are written.

### Wearing a team's armour

All four armour slots are written, including the ones the team leaves empty, so
switching from one team to another never leaves a piece of the previous uniform behind.
A team that issues no armour at all therefore empties the armour slots and says so.

`/tryteam` and `/tryclass` are designed to be used together and neither undoes the
other:

- `/tryteam` writes only the armour slots; `/tryclass` writes only the carried items
  plus the armour slots its class actually defines.
- Applying a class after a team lets the class override the pieces it defines and keeps
  the team pieces in the remaining slots, which is the order a real spawn applies them
  in.
- Applying a team after a class replaces the whole uniform with the team's, since every
  slot is written.

```text
/tryteam us
/tryclass us_assault
/tryclass clear
/tryteam clear
```

### Listing teams

`/tryteam list` prints one line per team:

```text
shortname - Team Name (3 class(es), 4 armour piece(s)) [Content Pack]
```

The team name is drawn in the team's own `TextColour`. As in `/tryclass list`, the name
at the start of the line is the name to type, and a team that had to be given an alias
shows the pack's own spelling in parentheses (see [Shortnames shared by two content
packs](#shortnames-shared-by-two-content-packs)).

`/teams list teams` prints the same teams in a shorter form and needs no operator
permission; use it when only the IDs and names are wanted.

The optional filter is a content pack name, matched loosely: case, spaces, underscores,
and hyphens are ignored. Tab completion offers the name of every content pack that
defines at least one team.

Examples:

```text
/tryteam list
/tryteam list Modern Warfare
/tryteam us
/tryteam clear
```

### Team names that collide with a subcommand

As with `/tryclass`, `clear` and `list` are matched as subcommands before the team
argument, so a team whose ID is literally `clear` or `list` cannot be selected by name.

## Shortnames Shared by Two Content Packs

Nothing stops two content packs from giving a player class, a team, a loadout pool, or
a reward box the same `ShortName`. When that happens, both definitions are kept and
both stay usable; the later one is simply reachable under a different ID.

The first pack to load keeps the plain shortname. Every later pack that reuses it gets
an `_2`, `_3`, and so on suffix, exactly as colliding item shortnames already do:

```text
assault      Assault  [Modern Warfare]   loaded first, keeps the plain name
assault_2    Assault  [WW2 Pack]         same ShortName, aliased on load
```

Each alias is reported in the log as it is created, for example:

```text
Detected conflict for player class id 'assault': ... Creating id alias 'assault_2' in [WW2 Pack]
```

What this means in practice:

- **Commands, saved rounds, and stats use the unique name.** `/tryclass <class>`,
  `/teams class <class>`, `/teams join <team>`, `/teams setloadoutpool <id>`, and
  `/teams admin round add ...` all expect the name the corresponding `list` command
  prints, which is the unique one. Tab completion only ever offers unique names.
- **References inside a content pack keep meaning that pack's own content.** A team's
  `AddClass assault` line resolves against its own pack first, so a team always gets
  its own class no matter which pack happened to load first, and pack authors never
  need to know about the alias.
- **Load order decides which definition keeps the plain name**, so an alias can move
  between packs when packs are added or removed. Where that matters, such as in a
  round configuration on a server, prefer to check `/teams list teams` after changing
  the installed packs.
- **Two definitions of one shortname inside a single pack** are treated as a mistake in
  that pack rather than a collision between packs: the later file is ignored with a
  warning, which is how duplicate item shortnames have always been handled.

## Vehicle Physics

### `/vehiclephysics`

**Permission:** Operator; **executor:** Player

Prints how the real-world physics system resolved the driveable the player is
riding, or the driveable item held in either hand. The main hand is checked
first. Output is visible only to the executing player.

The report explains *why* a vehicle is on legacy or derived physics:

- Active mode, vehicle category, the effective speed scale for that category, and
  `realisticAircraftReferenceSpeedScale`
- Every authored `Real*` value, in its authored units
- Whether each propulsion profile is complete, and which keys are missing if not
- Resolved values, or the legacy source driving propulsion instead
- Drive type, and whether it was explicit or inferred from `Tank` and `FourWheelDrive`
- Reverse, slope, and draft overrides, or the legacy values still in force
- The movement safety clamp and wheel probe distance
- Geometry derived from the collision box and wheel positions
- Authored hull, turret, and per-part armour in nominal millimetres and slope degrees
- Whether normalized health was requested and enabled, its derived total HP, and per-part allocations

Example:

```text
/vehiclephysics
```

See [Realistic Vehicle Physics](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Realistic-Vehicle-Physics)
and [Vehicle Armour and Damage](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Vehicle-Armour-and-Damage)
for the parameters themselves.

## Shoot Point Debugging

Content-pack tooling for placing driveable muzzles: where a vehicle's shells and
bullets are spawned from. Use it when rounds appear somewhere other than the end of
the barrel that fires them. Every command below targets the driveable the player is
riding, or the driveable item held in either hand, with the main hand checked first.

Coordinates are in the units and convention of a type file: model pixels, Y up,
lateral axis as authored. A value reported here can be pasted into a definition
unchanged. These are **not** world coordinates, so unlike most commands on this page
they do not accept Minecraft's relative `~` notation; use the `nudge` forms for a
relative move.

The keys these commands stand in for — `ShootPointPrimary`, `ShootPointSecondary`,
`BarrelPosition` and `GunOrigin` — are described in
[Config Reference](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/ConfigReference).

A moved point is not a preview. It replaces the real value on the loaded type, so it
follows turret traverse and elevation, follows the vehicle as it moves and rolls, and
the weapon genuinely fires from it. Firing at a candidate point and watching where
the tracer leaves the model is the check worth making before writing a value down.

Overrides apply to every driveable of that type and last until `reset` or until the
game is restarted. **Nothing is written to disk** — the point of the tooling is to
find a value that you then edit into the type file yourself.

### Seeing the markers

Press **F10** (default) to toggle the mod's debug rendering, which draws a dot and a
direction vector at every shoot point and passenger gun. The toggle needs operator
permission, the same as the commands.

| Colour | Meaning |
| --- | --- |
| Cyan | Authored primary shoot point |
| Orange | Authored secondary shoot point |
| Green | Authored passenger `GunOrigin` |
| Yellow | A point one of these commands has moved |
| White | A muzzle measured from the model |
| Blue / Magenta | Driver / passenger seat |

The gap between a white marker and the coloured one beside it is the correction the
definition needs. [Debug Rendering](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Debug-Rendering)
lists every debug marker, including shot, impact and hitbox colours.

### Multiplayer

Overrides are mirrored to every player on the server, because the markers are drawn
from each client's own copy of the type. This is developer tooling on a permission
level 2 command: use it on a test server or in singleplayer, not on a live one.

### `/flansdebug shootpoint list`

**Permission:** Operator; **executor:** Player

Reports every shoot point and `GunOrigin` of the target, each with the value its
type file authors, the value measured from the loaded model where one can be
measured, the difference between them, and a ready-to-paste type-file line. It also
names the file and content pack to edit.

```text
=== tiger shoot points ===
type-file units; edit Tiger.txt in Wolff's Germany WW2 Pack
-- primary (SHELL) --
  [0] turret  0.0 34.0 0.0
        measured barrel 90.0 27.5 0.0   delta 90.0 -6.5 0.0
        ShootPointPrimary 0.0 34.0 0.0 turret
-- secondary (GUN) --
  [0] turret maschinengewehr34  8.0 20.0 0.0
        measured barrel 90.0 27.5 0.0   delta 82.0 7.5 0.0
        ShootPointSecondary 8.0 20.0 0.0 turret maschinengewehr34
-- passenger guns --
  (none)
```

Read that as: the height is roughly right and the forward coordinate is 90 pixels —
about five and a half blocks — short, because the author placed it at the turret
pivot instead of the muzzle. That is the shell spawning inside the tank.

Measured values come from the model geometry the client draws: the forward face of
the furthest-reaching section of `barrelModel` for the driveable's own weapons, and
of the registered gun model for a passenger gun.

Three limits are worth knowing before you trust a measured value.

- **Only one barrel is measured per vehicle**, so every point in both weapon banks is
  compared against the main armament. The line says `measured barrel` for that
  reason. In the example above the secondary is a coaxial machine gun mounted beside
  the main gun, so its delta is meaningless — the measurement describes the cannon,
  not the coaxial. Place a coaxial by eye with `nudge`.
- **Aircraft cannot be measured at all.** Planes draw their fixed guns as part of the
  fuselage and wings, with nothing in the geometry marking a muzzle, so the measured
  line is simply absent and plane `ShootPointPrimary` lines are placed by eye. The
  registered gun of a plane's *passenger* seat is measured normally.
- **A dedicated server has no model geometry.** The command still reports authored
  values and still moves points; the measured lines are replaced by a note.

If a measured line is missing in singleplayer for a vehicle that should have one,
look at the vehicle first: measurement reads the model the client has loaded, which
for an item you have never placed may not be cached yet.

#### Twin and quad mounts

A gun whose model draws several barrels, such as a bomber's twin turret or a
Flakvierling, fires from each barrel in turn. `list` prints them under the point or
seat as offsets from it, in type-file pixels:

```text
  seat 3 PassengerGun3  23.0 62.9 0.0
        fires from 2 measured barrels in turn: (0.0 0.0 4.0), (0.0 0.0 -4.0)
```

The barrels are measured while the packs load, on the server as on each client,
for every content pack, including those in the mods folder. The authored point or
`GunOrigin` is not moved for that: the barrels are spread round it. A point on one
of the barrels stands for that barrel; any other point stands for the middle of
the mount. Nothing is added to the type file, and the rate of fire, ammunition use
and damage are unchanged: each shot just leaves from the next barrel.

This applies to every seat gun with several barrels, and to the primary bank when
all of its points stand on one spot and none is an `AddGun`. A primary bank that
repeats the same point, as some packs do by writing `BarrelPosition` twice, still
fires once per point per shot, as in legacy Flan's; each copy starts on a different
barrel, so those shots leave from different tubes. A bank whose points stand apart
was placed by its author and keeps those points.

### `/flansdebug shootpoint <primary|secondary> <index> <x> <y> <z>`

**Permission:** Operator; **executor:** Player

Moves one shoot point of that weapon bank. `index` is the position shown by
`list`, counting from `0`. The mount the point is attached to is left alone, so a
point that belongs to an `AddGun` keeps its gun.

### `/flansdebug shootpoint nudge <primary|secondary> <index> <dx> <dy> <dz>`

**Permission:** Operator; **executor:** Player

As above, but the coordinates are added to the point's current position. This is
the form to use when walking a point onto the barrel a pixel at a time.

### `/flansdebug shootpoint seat <seat> <x> <y> <z>`

**Permission:** Operator; **executor:** Player

Moves the firing origin of a passenger gun. Seats are numbered from `1`; the
driver's weapons use the primary and secondary shoot-point banks. The seat must
mount a gun.

Passenger weapons are authored with `GunOrigin` rather than `ShootPoint`, so the
confirmation and paste-ready line use that name. The firing path lifts
`GunOrigin` by the legacy mounted-gunner offset of 1.35 blocks; measured values
reported by `list` already account for it.

`GunOrigin` is the muzzle with the gun in its rest pose. When the model's pivot for
that gun is known, the round's origin is turned round the pivot with the gun as it
aims, so a `GunOrigin` on the barrel tip stays on it at every aim. `list` prints
the pivot as `gun pivot`, in the same units; a `GunOrigin` placed on the pivot fires
from one fixed point. On a dedicated server the pivot comes from the gunner's own
client, and until one has reported it the origin stays fixed, as in legacy Flan's.

### `/flansdebug shootpoint nudge seat <seat> <dx> <dy> <dz>`

**Permission:** Operator; **executor:** Player

As above, relative to the passenger gun's current `GunOrigin`.

### `/flansdebug shootpoint add <primary|secondary> <x> <y> <z> [part]`

**Permission:** Operator; **executor:** Player

Appends a new shoot point to that weapon bank, for a definition that declares none
to move. `part` is a driveable part short name such as `turret` or `leftWing`, and
defaults to `core`.

### `/flansdebug shootpoint apply`

**Permission:** Operator; **executor:** Player

Moves every point that `list` can measure onto its measured value in one step, so
the suggestions can be tried in game and undone with `reset`. Each passenger gun
with a measured muzzle takes it as its `GunOrigin`. The measured barrel is applied
only when the primary bank has exactly one point and it is not an `AddGun`: only one
barrel is measured, so applying it anywhere else would pull a coaxial or a twin
barrel onto the main gun's muzzle. The secondary bank is never changed. Skipped
points are listed, and each moved point prints its paste-ready type-file line.

### AA guns and sentries

`list`, `apply` and `reset` also work on an AA gun or sentry you ride, hold as an
item, or look at from within 8 blocks, as long as you are not also in or holding a
driveable. `list` shows each `Barrel` line beside the model's measured muzzle,
converted into a `Barrel` line, and `apply` writes those in, kept to the
hundredth of a pixel. The muzzle is the centre of the barrel's front face, the
same point the red and yellow markers show.

The model's muzzles already fire once a client has reported them, so the `Barrel`
lines are only the fallback, shown by the magenta markers in
[Debug Rendering](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Debug-Rendering#aa-guns-and-sentries).
The suggested line matches the model with the gun level. Once the model is known,
`Barrel` lines elevate around the model's barrel pivot, as its barrels do, so a
line that matches at rest keeps matching at every elevation. Without a model (the
fallback) there is no pivot, so they elevate around the gun's base.

### `/flansdebug shootpoint reset`

**Permission:** Operator; **executor:** Player

Restores every shoot point and `GunOrigin` of the target to the values its type
file authors.

### `/flansdebug gunorigin <seat> <x> <y> <z>`

**Permission:** Operator; **executor:** Player

Compatibility alias for `/flansdebug shootpoint seat <seat> <x> <y> <z>`.

### `/flansdebug gunorigin nudge <seat> <dx> <dy> <dz>`

**Permission:** Operator; **executor:** Player

Compatibility alias for `/flansdebug shootpoint nudge seat <seat> <dx> <dy> <dz>`.

### `/flansdebug barrelposition <x> <y> <z>`

**Permission:** Operator; **executor:** Player

Shorthand for the legacy `BarrelPosition` key: moves primary shoot point `0`, and
creates it on the turret when the definition declares no primary point at all.

### Worked example

Fixing the tank from the `list` output above:

```text
/flansdebug shootpoint list
/flansdebug barrelposition 90 27.5 0
/flansdebug shootpoint nudge primary 0 -2 0 0
/flansdebug shootpoint list
```

Ride the tank with F10 rendering on, put the yellow marker on the end of the barrel,
fire a round to confirm the tracer leaves the muzzle, then take the
`ShootPointPrimary` line from the final `list` and replace the vehicle's
`BarrelPosition` with it. Run `/flansdebug shootpoint reset` afterwards, or restart,
so the loaded type stops differing from its file.

### Writing measured points into the type files

For the tracked content packs, the `shootPointSync` Gradle task does what `apply`
does for every vehicle, plane, mecha and AA gun at once, and writes the result into
the source `.txt` definitions:

```text
gradlew shootPointSync [-Pwrite] [-Pfilter=<text>] [-PreportFile=<path>]
```

It builds each model outside the game, measures it as `list` does, and applies the
same rules as `apply`: the measured barrel replaces a primary bank of one plain
point (an authored offset keeps its root and takes the difference), each measured
seat gun sets its `GunOrigin`, and each measured AA gun barrel sets its `Barrel`
line. A missing `GunOrigin` or `Barrel` line is added. Only the numbers change;
spacing, comments, line endings and encoding are kept.

Without `-Pwrite` nothing is written. `-Pfilter` keeps definitions whose
`<source set>: <pack>/definitions/<folder>/<file>` name contains the text, such as
`/aaguns/` or `44_Tiger`. The task never fails the build. What it cannot measure or
place goes into the report, `build/reports/shootPointSync/shoot-point-sync.md` by
default. The report opens with the values most worth checking by hand. A large
move alone counts for little there; what ranks high are signs that the measurement
may be wrong: a gun far from its gunner seat or on the other side of the hull, a
muzzle on its own aim pivot, barrels measured on top of each other, a main gun that
measures short or off centre, and points the tool had to leave alone.

## Vehicle Collision Bypass

### `/flansdebug vehiclecollision [true|false]`

**Permission:** Operator; **executor:** Player

Temporarily turns vehicle collision off or on for the executing player. The
argument is the collision state: `false` lets the player pass completely through
driveable collision hulls, and `true` makes the hulls solid for them again. With no
argument, the command toggles the current state.

The bypass affects only physical contact with driveables. Their shaped hulls no
longer stop, carry, separate, push, squash, or deal collision damage to that player.
Blocks and ordinary entities remain solid, and vehicle interaction and projectile
hits are unchanged. The state follows the player through respawns and dimension
changes, but is cleared on disconnect or server restart.

### `/flansdebug vehiclecollision player <targets> [true|false]`

**Permission:** Operator; **executor:** Any

As above, for the selected players. Without a state, each target is toggled
individually, so a selector covering players in different states flips each of
them. Targets other than the executor are told their new state.

### `/flansdebug vehiclecollision all [true|false]`

**Permission:** Operator; **executor:** Any

Turns vehicle collision off or on for every entity. With `false`, players, mobs,
dropped items and other loose entities all pass through driveable hulls; `true`
restores it. Vehicles still collide with each other, since that contact is not
resolved through hulls. Without a state, the command toggles the current setting.

This is a separate switch from the per-player setting: while `all` is `false`,
every player passes through hulls whatever their own setting, and setting it back
to `true` restores each player's own setting. It is cleared on server restart, and
players who join while it is `false` receive it.

Examples:

```text
/flansdebug vehiclecollision
/flansdebug vehiclecollision false
/flansdebug vehiclecollision player Steve false
/flansdebug vehiclecollision player @a true
/flansdebug vehiclecollision all
/flansdebug vehiclecollision all false
```

## Flan Entity Administration

### `/flansmodultimate entities <list|remove> <scope> [category]`

**Permission:** Operator

Lists or removes spawned Flan driveables and placed guns. This includes vehicles,
planes, mechas, AA guns, and deployed guns. Removal is an administrative cleanup:
removed AA and deployed guns do not drop their gun or ammunition items.
Occupied entities are skipped, including driveables with a rider in any seat.
The command reports how many were skipped. Operators can use `remove force` to
remove occupied entities deliberately; this dismounts their riders.

Scopes:

| Scope | Effect |
| --- | --- |
| `radius <blocks>` | Selects entities in the command source's current dimension whose position is within the non-negative radius. |
| `dimension <dimension>` | Selects entities in one loaded dimension. The dimension uses a Minecraft resource ID such as `minecraft:overworld`, `minecraft:the_nether`, or a modded dimension ID. |
| `world` | Selects entities across every loaded server dimension. |

The optional `category` narrows the selection. If it is omitted, the command uses
`all`.

| Category | Selected entities |
| --- | --- |
| `all` | Every supported entity below. This is the default. |
| `driveables` | All vehicles, planes, mechas, and any other driveable subclass. |
| `vehicles` | Vehicles only. |
| `planes` | Planes only. |
| `mechas` | Mechas only. |
| `aa_guns` | AA guns only. |
| `deployed_guns` | Deployed guns only. |

Accepted forms:

```text
/flansmodultimate entities list radius <blocks> [category]
/flansmodultimate entities remove radius <blocks> [category]
/flansmodultimate entities list dimension <dimension> [category]
/flansmodultimate entities remove dimension <dimension> [category]
/flansmodultimate entities list world [category]
/flansmodultimate entities list <radius <blocks>|dimension <dimension>|world> include_unloaded [category]
/flansmodultimate entities remove world [category]
/flansmodultimate entities remove force <radius <blocks>|dimension <dimension>|world> [category]
```

Examples:

```text
# Find every supported entity within 100 blocks
/flansmodultimate entities list radius 100

# Remove only nearby deployed guns
/flansmodultimate entities remove radius 50 deployed_guns

# Deliberately remove nearby deployed guns even while ridden
/flansmodultimate entities remove force radius 50 deployed_guns

# List planes in the Overworld
/flansmodultimate entities list dimension minecraft:overworld planes

# Include planes saved in unloaded Overworld chunks
/flansmodultimate entities list dimension minecraft:overworld include_unloaded planes

# Remove all AA guns in the Nether
/flansmodultimate entities remove dimension minecraft:the_nether aa_guns

# Remove all loaded mechas across the server
/flansmodultimate entities remove world mechas
```

List output includes the entity category, content-pack short name, runtime entity ID,
coordinates, and dimension. Detail output is limited to the first 100 matches to
avoid flooding chat; the final summary still reports the complete number of matches
and a category breakdown.

Minecraft only keeps entities in loaded chunks active. By default, all three scopes
report currently loaded entities. Add `include_unloaded` immediately after the scope
to scan saved entity region files in the background and combine their unloaded entries
with current loaded entities. This does not load chunks or change the world. The
command reports the result when the scan finishes; large worlds may take longer, and
it reports unreadable region data if the count may be incomplete. Unloaded entries
show saved coordinates instead of a runtime entity ID. The radius scope is unsuitable
for the dedicated-server console unless the command source has an intentional
position and dimension.

## Console and Command Block Notes

- Commands that call for the executing player (`/defaultammo`, `/rearm`, `/flansdebug`,
  `/tryclass`, `/tryteam`, several player teams commands, and the two operator-kit
  commands) fail from the dedicated-server console. `/tryclass list` and `/tryteam list`
  are the forms of those two that do not need a player.
- `/fmparticle` uses the command source's position and dimension, making it suitable
  for command blocks. Explicit coordinates are recommended from the server console.
- Success messages for administrative mutations are broadcast to operators according
  to Minecraft's normal command-feedback rules.


## Runtime hitbox editing

`/flansdebug hitbox` edits the damageable part boxes of vehicles, planes and mechas.
Requires operator permission level 2 and a player:
ride the driveable (including a passenger seat), or hold its item in either hand.
A ridden driveable takes priority. Press **F10** to see the debug hitboxes.

| Command | Effect |
| --- | --- |
| `/flansdebug hitbox list` | Print current boxes as `SetupPart` lines; bare `hitbox` also lists. |
| `/flansdebug hitbox set <part> <x> <y> <z> <width> <height> <depth>` | Replace an existing box's position and dimensions, preserving HP, resistance and crew multiplier. |
| `/flansdebug hitbox nudge <part> <dx> <dy> <dz>` | Move an existing box without resizing it. |
| `/flansdebug hitbox add <part> <hp> <x> <y> <z> <width> <height> <depth>` | Create a box for an unused part; resistance defaults to 5 and crew multiplier to 0. |
| `/flansdebug hitbox remove <part>` | Remove the part's damageable geometry. |
| `/flansdebug hitbox reset` | Restore the boxes present before the first edit. |

Part names have tab completion. There is one box per existing part name; use
`generic0` through `generic9` for additional boxes. New arbitrary part names,
rotated boxes and collision-mesh editing are not supported.

Positions and dimensions are **model pixels**, exactly as in `SetupPart`, including
plane-facing conversion. Positions are the box corner, not its centre. Dimensions
must be positive and at most 1024 pixels; coordinates and accumulated nudges must
stay within �1024 pixels. Added HP must be positive and at most 1,000,000.

Edits affect **every instance of the selected type**, including existing and newly
spawned driveables. The server controls edits and synchronizes the geometry to
connected clients and players joining later. They last until reset or the session
ends. No content-pack files are written. Existing damage fractions and destroyed
states are preserved; removing geometry does not destroy the structural part.
Reset restores geometry, not damage sustained during testing. Armour configuration
and realistic health scaling are not recalculated by these commands.

For example, while holding the vehicle item:

```text
/flansdebug hitbox list
/flansdebug hitbox set core -16 0 -32 32 24 64
/flansdebug hitbox nudge core 0 2 0
/flansdebug hitbox add generic0 100 -8 24 -8 16 8 16
/flansdebug hitbox remove generic0
/flansdebug hitbox reset
```

Copy the printed `SetupPart` geometry into the pack definition to keep the result.
With realistic health scaling enabled, the listed HP is the runtime scaled value;
retain the definition's original authored HP weight when copying geometry.
These commands edit damageable part boxes; movement collision meshes and vanilla
entity bounding boxes have separate behavior.

## Gun placement previews

These client commands preview placement without changing pack files. For commands affecting a held gun, hold one in either hand.

| Command | Effect |
| --- | --- |
| `/flansdebug aimoffset [x y z \| reset \| clear]` | Show or preview `animAimOffset` in model units; reset the held gun or clear all previews. |
| `/flansdebug thirdPersonOffset [x y z \| reset \| clear]` | Show or preview the final `animThirdPersonOffset`; reset the held gun or clear all previews. |
| `/flansdebug viewFrame <1.7.10 \| 1.12.2 \| tap \| reset>` | Preview first-person placement for every gun; reset restores `preferredGunFirstPersonFrame`. |
| `/flansdebug authoredFrame [1.7.10 \| 1.12.2 \| reset \| clear]` | Show or preview the held gun's authored `FirstPersonFrame`; reset the held gun or clear all previews. |

`animThirdPersonOffset` overrides the Java model's third-person offset when present.
`FirstPersonFrame` defaults to `1.7.10`; legacy `Tap` property values alias it.
The chosen view frame shifts guns sideways while aiming to keep their sights centred.

## Crafting Ingredients

### `/craftingparts`

**Permission:** Operator; **executor:** Player

Gives the direct ingredients for one recipe operation of the held Flan item.
The main hand takes priority; the off hand is used when the main hand holds no
Flan item. Supports guns, ammunition, armour, parts, vehicles, planes, mechas,
and other content-pack items with crafting or cooking recipes. Full inventories
drop the remaining ingredients at the player's position.

Vehicle assembly includes the required number of compatible default engines.
Part-box and gun/armour-box recipes take priority over crafting-table recipes;
boxes from the item's own pack are preferred, then sorted by short name. Loaded
crafting-table recipes are preferred over cooking recipes and sorted by recipe ID.
For ingredient alternatives or tags, one matching item is given per occupied
recipe slot. Quantities cover one operation, even if it produces multiple items.
Ingredients are not recursively broken down into raw materials.

## Teams and classes editor

Use `/teams editor` for the GUI and `/teams edit` for command-line editing. Access requires operator level 2, integrated-server ownership or `flansmodultimate.teams.editor`. See [Teams and Classes Editor](Teams-Editor) for all commands and JSON examples.
