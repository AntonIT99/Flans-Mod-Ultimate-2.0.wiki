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
  command to discover them.

## Default Ammo

### `/defaultammo [amount]`

**Permission:** Operator; **executor:** Player

Gives the executing player the default ammunition for the Flan's Mod gun or AA gun
held in either hand. The main hand is checked first. If the inventory is full, the
ammo is dropped at the player's position.

- `amount` is an integer from `1` to `64` and defaults to `1`.
- A gun must define a default ammo type.
- Ammo items are created fully loaded with their configured rounds-per-item value.

Examples:

```text
/defaultammo
/defaultammo 16
```

## Allowed Gun Attachments

### `/flans attachments`

**Permission:** Player

Lists the attachments explicitly accepted by the Flan's Mod gun held in either hand;
the main hand is checked first. Each entry includes the localized item name and its
modern registry ID. Guns configured to accept every compatible attachment report
that policy directly instead of printing the complete attachment catalog.

`/flansmodultimate attachments` is the namespaced form. The legacy
`/flans allowedAttachments` spelling is also accepted for compatibility.

Example:

```text
/flans attachments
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

`/teams` is the primary command. `/team` and `/flansteams` are exact aliases, so any
syntax below can use any of the three roots.

Running `/teams` or `/teams help` prints a short in-game command summary.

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

### Listing content and configuration

These commands do not require operator permission.

| Command | Output |
| --- | --- |
| `/teams list gametypes` | Loaded game type IDs, names, and required team counts. |
| `/teams list teams` | Loaded team IDs and names. |
| `/teams list classes` | Loaded class IDs, names, and required ranks. |
| `/teams list maps` | Configured map IDs, names, and dimensions. |
| `/teams list rounds` | Configured round indices, game types, maps, teams, time limits, and score limits. |
| `/teams list loadouts` | Loaded ranked loadout pool IDs and names. |
| `/teams list rewardboxes` | Loaded reward box IDs and names. |

The legacy aliases `/teams listGametypes`, `/teams listMaps`, `/teams listRounds`, and
`/teams listAllTeams` remain available. Prefer the grouped `/teams list ...` forms in
new documentation and scripts.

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
| `/teams vehiclesCanZoom <true\|false>` | Allows or prevents drivers from using vehicle zoom. |
| `/teams start` | Starts the next configured round. |
| `/teams nextRound` | Advances to the next configured round. |
| `/teams getOpKit` | Gives the executing player the teams operator kit. |
| `/teams setloadoutpool <id>` | Selects a ranked loadout pool; use `none` to clear it. |
| `/teams xpmultiplier <value>` | Sets the teams XP multiplier from `0` to `100`. |
| `/teams xp <player> <amount>` | Grants a positive amount of teams XP to one online player. |
| `/teams resetrank <player>` | Resets one online player's ranked progress. |
| `/teams giverewardbox <player> <box>` | Grants a loaded reward box to one online player. |

`getOpKit` is player-only. It gives one operator stick and 16 each of flagpoles,
player spawners, item spawners, and vehicle spawners; overflow is dropped at the
player's position.

### Preferred administration commands

Every `/teams admin ...` command requires **Operator** permission. These grouped forms
are preferred for server administration.

#### System and round control

| Command | Effect |
| --- | --- |
| `/teams admin enabled <true\|false>` | Enables or disables the teams system. |
| `/teams admin voting <true\|false>` | Enables or disables round voting. |
| `/teams admin start [index]` | With no index, starts the next round. With a zero-based index, starts that configured round. |
| `/teams admin next` | Advances to the next configured round. |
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
| `/teams admin round add <map> <gametype> <teams> <minutes> <score>` | Adds a round. `teams` is a comma-separated list of team IDs with no spaces. `minutes` is `1..1440`; `score` is a positive integer. |
| `/teams admin round remove <index>` | Removes the round at the given zero-based index. Use `/teams list rounds` to find indices. |
| `/teams admin setvariable <name> <value>` | Sets a supported variable on the current game type. Both arguments are single words. |

Examples:

```text
/teams admin map add desert_arena Desert Arena
/teams admin round add desert_arena TDM red,blue 15 50
/teams admin start 0
/teams admin setvariable friendlyFire false
```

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

## Flan Entity Administration

### `/flansmodultimate entities <list|remove> <scope> [category]`

**Permission:** Operator

Lists or removes spawned Flan driveables and placed guns. This includes vehicles,
planes, mechas, AA guns, and deployed guns. Removal is an administrative cleanup:
removed AA and deployed guns do not drop their gun or ammunition items.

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
/flansmodultimate entities remove world [category]
```

Examples:

```text
# Find every supported entity within 100 blocks
/flansmodultimate entities list radius 100

# Remove only nearby deployed guns
/flansmodultimate entities remove radius 50 deployed_guns

# List planes in the Overworld
/flansmodultimate entities list dimension minecraft:overworld planes

# Remove all AA guns in the Nether
/flansmodultimate entities remove dimension minecraft:the_nether aa_guns

# Remove all loaded mechas across the server
/flansmodultimate entities remove world mechas
```

List output includes the entity category, content-pack short name, runtime entity ID,
coordinates, and dimension. Detail output is limited to the first 100 matches to
avoid flooding chat; the final summary still reports the complete number of matches
and a category breakdown.

Minecraft only keeps entities in loaded chunks active. Dimension and world scopes
therefore operate on currently loaded entities; they do not scan entity data stored
in unloaded chunks. The radius scope is unsuitable for the dedicated-server console
unless the command source has an intentional position and dimension.

## Console and Command Block Notes

- Commands that call for the executing player (`/defaultammo`, several player teams
  commands, and the two operator-kit commands) fail from the dedicated-server console.
- `/fmparticle` uses the command source's position and dimension, making it suitable
  for command blocks. Explicit coordinates are recommended from the server console.
- Success messages for administrative mutations are broadcast to operators according
  to Minecraft's normal command-feedback rules.
