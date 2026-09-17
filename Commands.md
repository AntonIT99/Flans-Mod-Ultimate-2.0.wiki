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

## Rearm a Driveable

### `/rearm [ammo]`

**Permission:** Operator; **executor:** Player

Loads the bombs, missiles, shells and mounted-gun ammunition of the driveable the
player is riding, or of the driveable item held in either hand, with the main hand
checked first. `/flanrearm` is an exact alias. Riding any seat works, not only the
driver's. Nothing is taken from the player's inventory; this is the vehicle
equivalent of `/defaultammo`.

Three groups of slots are filled, each from the driveable's own definition:

| Slots | Filled with |
| --- | --- |
| Gun ammunition, one per `AddGun` mount and per passenger gunner seat | That gun's own default ammunition, exactly as `/defaultammo` gives it for a held gun. |
| `BombSlots` | The driveable's first declared bomb or mine round, when it declares a bomb or mine weapon bank. |
| `MissileSlots`, spelled `ShellSlots` by tanks | The driveable's first declared missile or shell round, when it declares a missile or shell weapon bank. |

A mecha has none of those banks. Instead, each gun held in its tool slots gets a
stack of its default ammunition in a free cargo slot, which is where a mecha
reloads its hand guns from.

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

To try a class without running a round at all, see [Try a Player Class](#try-a-player-class).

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

## Try a Player Class

`/tryclass` equips a teams player class outside of a round, so a class can be tried
without first configuring a map, a game type and two teams. `/flantryclass` is an
exact alias. All forms require **Operator** permission. `/tryclass <class>` and
`/tryclass clear` act on the executing player and cannot be run from the console;
`/tryclass list` can.

| Command | Effect |
| --- | --- |
| `/tryclass <class>` | Clears the inventory, wears the class armour, gives the class starting items, and applies the class skin. |
| `/tryclass clear` | Forgets the class, removing the class skin. The inventory is left untouched. |
| `/tryclass list` | Lists every loaded class. |
| `/tryclass list <team>` | Lists the classes belonging to one team. |
| `/tryclass list <content pack>` | Lists the classes belonging to one content pack. |

### Equipping a class

`/tryclass <class>` takes a class ID as shown by `/tryclass list` or
`/teams list classes`, and performs the same steps the teams system performs when a
player spawns into a round:

- The whole inventory, including armour and the off hand, is emptied first.
- The class `Hat`, `Chest`, `Legs`, and `Shoes` entries are worn.
- Every `AddItem` entry is given, with the requested amount and damage value. Guns are
  built with the attachments written after `+` in the entry and are loaded with their
  default ammunition.
- Items that do not fit are dropped at the player's position.
- The class is recorded on the player, so a class with a `SkinOverride` is drawn on
  that skin for every client that has player class skin overrides enabled.

Two parts of a real round spawn are deliberately **not** applied, because there is no
round to take them from:

- Team armour. Only the class's own armour is worn; a class that leaves a slot empty
  leaves it empty rather than falling back to a team piece.
- The ranked loadout pool. `/tryclass` always gives the class's own starting items,
  even when a loadout pool is active, so what you get is exactly what the class
  definition declares.

No team is joined and the round state is not touched. The class is remembered across
respawns until it is changed or cleared.

`UnlockLevel` is ignored: any class can be equipped regardless of the executing
player's rank, which is the point of the command.

### Removing the class skin

```text
/tryclass clear
```

This forgets the class and removes the skin override. It does not empty the inventory
or remove the armour, so a loadout can be kept after the skin has been checked.

### Listing classes

`/tryclass list` prints one line per class:

```text
shortname - Display Name (rank 3) [Content Pack]
```

The rank suffix is shown only for classes with a non-zero `UnlockLevel`.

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

The gap between a white marker and the coloured one beside it is the correction the
definition needs.

### Multiplayer

Overrides are mirrored to every player on the server, because the markers are drawn
from each client's own copy of the type. This is developer tooling on a permission
level 2 command: use it on a test server or in singleplayer, not on a live one.

### `/flandebug shootpoint list`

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

### `/flandebug shootpoint <primary|secondary> <index> <x> <y> <z>`

**Permission:** Operator; **executor:** Player

Moves one shoot point of that weapon bank. `index` is the position shown by
`list`, counting from `0`. The mount the point is attached to is left alone, so a
point that belongs to an `AddGun` keeps its gun.

### `/flandebug shootpoint nudge <primary|secondary> <index> <dx> <dy> <dz>`

**Permission:** Operator; **executor:** Player

As above, but the coordinates are added to the point's current position. This is
the form to use when walking a point onto the barrel a pixel at a time.

### `/flandebug shootpoint add <primary|secondary> <x> <y> <z> [part]`

**Permission:** Operator; **executor:** Player

Appends a new shoot point to that weapon bank, for a definition that declares none
to move. `part` is a driveable part short name such as `turret` or `leftWing`, and
defaults to `core`.

### `/flandebug shootpoint reset`

**Permission:** Operator; **executor:** Player

Restores every shoot point and `GunOrigin` of the target to the values its type
file authors.

### `/flandebug gunorigin <seat> <x> <y> <z>`

**Permission:** Operator; **executor:** Player

Moves one passenger seat's `GunOrigin`. Seats are numbered from `1`; the driver's
weapons are shoot points, not gun origins. The seat must mount a gun.

Note that `GunOrigin` is not the muzzle: the firing path lifts it by the legacy
mounted-gunner offset of 1.35 blocks before spawning the round. The measured value
`list` reports already accounts for that, so the shot leaves the measured barrel tip.

### `/flandebug gunorigin nudge <seat> <dx> <dy> <dz>`

**Permission:** Operator; **executor:** Player

As above, relative to the seat's current `GunOrigin`.

### `/flandebug barrelposition <x> <y> <z>`

**Permission:** Operator; **executor:** Player

Shorthand for the legacy `BarrelPosition` key: moves primary shoot point `0`, and
creates it on the turret when the definition declares no primary point at all.

### Worked example

Fixing the tank from the `list` output above:

```text
/flandebug shootpoint list
/flandebug barrelposition 90 27.5 0
/flandebug shootpoint nudge primary 0 -2 0 0
/flandebug shootpoint list
```

Ride the tank with F10 rendering on, put the yellow marker on the end of the barrel,
fire a round to confirm the tracer leaves the muzzle, then take the
`ShootPointPrimary` line from the final `list` and replace the vehicle's
`BarrelPosition` with it. Run `/flandebug shootpoint reset` afterwards, or restart,
so the loaded type stops differing from its file.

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

- Commands that call for the executing player (`/defaultammo`, `/rearm`, `/flandebug`,
  `/tryclass`, several player teams commands, and the two operator-kit commands) fail
  from the dedicated-server console. `/tryclass list` is the one `/tryclass` form that
  does not need a player.
- `/fmparticle` uses the command source's position and dimension, making it suitable
  for command blocks. Explicit coordinates are recommended from the server console.
- Success messages for administrative mutations are broadcast to operators according
  to Minecraft's normal command-feedback rules.
