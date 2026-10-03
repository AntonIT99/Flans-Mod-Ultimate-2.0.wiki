# Teams

Teams turns a world into a multiplayer arena with selectable sides, spawn kits,
timed rounds, objectives, scores, and optional ranked loadouts. The server chooses
the maps, participating teams, equipment, and rules. Available uniforms, classes,
weapons, and rewards depend on the installed content packs.

This guide explains playing and setting up an arena in game. For the full command
reference, see [Commands](Commands#teams).

## Joining a game

1. Join a server with an active Teams round. The team selection screen may open
   automatically; otherwise press **U**.
2. Choose a playable team. If the server rejects the choice, try the smaller side:
   team balancing can prevent joining the larger team.
3. Choose a class. Hover over the equipment icons to inspect its starting kit.
   Classes that require a higher rank have disabled selection buttons.
4. You enter the round at a spawn belonging to your team. Fight for the objective
   shown by the current game type.

On a server using ranked loadouts, **U** opens the loadout hub instead. Use
**Play >>**, pick a team, and then choose an unlocked loadout.

| Default control | Action |
| --- | --- |
| **U** | Open team selection, or the ranked loadout hub when one is active. |
| **I** | Open the round scoreboard. |
| **O** | Open class selection for your selected team. |
| **Right-click** a flag or flagpole | Interact with the CTF objective. |

These keys can be changed in Minecraft's **Options → Controls**. Open the menus
with no other screen open. Teams screens do not pause the game.

Useful player commands:

```text
/teams motd
/teams list teams
/teams list classes
/teams join <team>
/teams class <class>
/teams score
```

Replace the placeholders with the IDs printed by the listing commands or offered
by tab completion. `/teams join` queues a team choice; select a class afterward
with `/teams class` to complete the normal team-and-class selection.

## Teams, classes, and respawning

A **team** is your side and usually provides a uniform. A **class** supplies a
starting kit and may replace parts of that uniform. Some classes also change your
player appearance. The choices come from the server's installed packs; you cannot
select an arbitrary class from another team.

Spawning into a playable team clears your carried inventory and equips the arena
kit, including the team's or class's armour. With ranked loadouts enabled, your
selected custom loadout supplies the carried equipment instead of the class's
normal starting items. Do not bring survival possessions into an arena expecting
to keep them through its spawns.

After each spawn you hold the first hotbar slot, and the gun in it is reloaded for
you a moment later. Your first reload after a spawn is instant, so you never start
a fight with an empty weapon.

Player spawner plates linked to your team's bases provide spawn locations. If
there are several eligible plates, one is chosen at random. Without an eligible
player plate, the game tries one of your team's flagpoles. The round can also move
you to the map's dimension.

Changing class while already fighting for the same team queues the new kit for
your **next spawn**. Choosing a ranked loadout while playing also takes effect on
the next spawn; opening a menu does not refill ammunition or heal you.

Completing a change to another team during a running round normally announces
your defection and kills you where you stand. You respawn on the new side. This
applies when confirming a class or ranked loadout; selecting **Spectators** or a
team with no classes through the team menu moves you directly.

With automatic balancing enabled, a team more than one player larger than the
other can lose a player to the smaller side. The game warns before the balance
check, moves a player with the lowest round score on the larger side, and respawns
them on the smaller side. The server controls the interval.

### Spectators and building

Choose **Spectators** to observe instead of fight. Spectators cannot take or score
flags, and cannot pick up items while a round is running. During an active round, playing clients hide spectator models; enemy name
tags are hidden in team modes, and all other active players' name tags are hidden
in Deathmatch. These tags stay hidden when another mod draws name tags itself, such
as EntityCulling for players behind walls.

Servers that force Adventure mode put combatants in Adventure and spectators in
Minecraft Spectator mode on spawn. This limits normal block editing during play.
If that rule is disabled, Minecraft game-mode behavior can differ.

Operators also have a **No Team / Builder** menu choice. It takes them out of the
team assignment and switches them to Creative mode for arena construction.

## Game types

All four built-in modes use two configured team choices. In Deathmatch those
choices provide equipment and spawns, but do not make players allies. Each round
also has a time limit and a score limit. The scoreboard shows the current mode,
remaining time, and player scores; team modes also show each side's score.

| Mode | ID | What to do | What ends the round |
| --- | --- | --- | --- |
| Deathmatch | `dm` | Fight every other player, including players with the same team choice. | A player reaches the personal score limit, or time expires. |
| Team Deathmatch | `tdm` | Kill opponents and protect your teammates. | A team reaches the team score limit, or time expires. |
| Capture the Flag | `ctf` | Bring enemy flags home while defending your own; enemy kills also add team points. | A team reaches the team score limit, or time expires. |
| Zombies | `zom` | Humans survive the plague; infected players eliminate the remaining humans. | No humans remain after the outbreak, or time expires. Humans survive successfully if any remain at the time limit. |

### Deathmatch

Everyone else is an opponent. A kill credited to you adds **1 personal point** and
one kill. Dying without another player receiving the kill, including suicide,
subtracts **1 personal point**. Automatic team balancing is disabled, and the
scoreboard ranks players together rather than by side.

### Team Deathmatch

An enemy kill adds **1 personal point**, one kill, and **1 team point**. Friendly
fire is off by default, but the server can enable it. A teammate kill subtracts
**1 personal point** from the killer and does not add a team point or a kill.
Suicide or a death without a credited player killer subtracts **1 personal point**
from the victim. Ordinary deaths do not subtract team points.

### Capture the Flag

Flags belong to the teams assigned to their flagpoles on the active map. They
follow carriers visibly above their heads; they are not ordinary inventory items.
Walking onto a flag does not take it: use **right-click**.

1. **Take an enemy flag:** right-click its flag or flagpole. A flag without a
   carrier can be picked up at home or where it was dropped.
2. **Carry it back:** return to a friendly flagpole. Your own flag must be **home**
   before you can capture.
3. **Capture:** right-click your home flag or flagpole while carrying the enemy
   flag. The enemy flag returns to its pole and your team gains a point.
4. **Recover your flag:** right-click a dropped friendly flag, or its flagpole,
   while nobody is carrying it. It immediately returns home. You cannot return a
   flag while an enemy is still carrying it.

If the carrier dies or leaves the server, their flag drops. Right-clicking the
enemy flag you are carrying also drops it voluntarily. A dropped flag returns
automatically after **30 seconds by default**; the server can change the return
delay. Before it returns, an enemy can pick it up again or a defender can return
it immediately.

| Action | Personal score | Team score | Base Teams XP before the server multiplier |
| --- | --- | --- | --- |
| Take an enemy flag from its home pole | +3 | No change | None |
| Pick up an already dropped enemy flag | No change | No change | None |
| Return a dropped friendly flag | +2 | No change | +10 |
| Capture an enemy flag | +10 | +1 | +20 |
| Kill an enemy | +1 | +1 | Depends on the server's progression settings. |

CTF also uses Team Deathmatch's friendly-fire and death scoring rules. **The team
score limit counts both enemy kills and captures**, so a CTF round can end through
kills before either team captures a flag. Personal flag bonuses do not all become
team points.

Flags and flagpoles cannot be destroyed through ordinary combat. Shooting a pole
does not capture it or change its ownership. In the built-in modes, ownership is
configured by the arena host; a neutral pole is not a capturable control point.
Flags reset home when the next round starts.

### Zombies

This is an infection match between players. The round's first configured team is
**humans**, and its second is **zombies**, whatever those teams are named by the
content pack.

Humans have **30 seconds of preparation by default**. At the outbreak, one random
human is infected and respawns as a zombie. After the outbreak, **any player death**
queues the victim onto the zombie side, including deaths from falls or suicide.
Protect yourself from the environment as well as infected players.

Players joining through the team menu can choose humans before the outbreak and
zombies afterward. If the zombie side becomes empty, the game periodically picks
another human to infect. Zombies cannot pick up dropped items; their equipment
comes from their spawn kit. The installed team, class, or loadout content
determines what either side can use.

Humans aim to keep at least one survivor alive until time runs out. Zombies aim to
leave no humans alive. The score limit is not the victory condition in this mode.
The server can change preparation time and friendly fire.

## Between rounds and voting

Round scores, kills, and deaths reset for each new round. After a round finishes,
the server can show these stages in order:

1. The final scoreboard.
2. **Mission Results**, when a ranked loadout pool is active, showing progression
   and rewards.
3. A vote for the next round, when voting is enabled.

The server controls how long these stages last and can skip them. Without voting,
the configured round rotation advances automatically.

A vote offers up to five configured rounds, each combining a map, mode, and teams.
Click an option or use `/teams vote <number>` with the displayed number. You can
change your vote before the timer ends; your latest choice counts. The option with
the most votes starts next. A tie, including no votes, favors the first displayed
option among those tied.

## Ranks, custom loadouts, and rewards

Teams progression is separate from Minecraft experience levels. Your Teams rank,
XP, lifetime kills, deaths, captures, and other progress persist between rounds.
Use `/teams stats` to see your record and `/teams leaderboard` to see up to ten
players ordered by total Teams XP.

Kills grant Teams XP. With a ranked pool, kill XP, killstreak bonuses, death XP,
rank requirements, and maximum rank depend on that pool. Without one, ranks
advance every 1,000 Teams XP. Flag saves and captures give the bonuses shown
above. At round end, a highest-scoring player on each configured side receives
an MVP award and 250 base XP. The server's XP multiplier applies to awards.

A ranked **loadout pool** provides up to five saved custom loadouts, with slots
for **Primary**, **Secondary**, **Special**, **Melee**, and **Armour**. Different
slots, items, and classes can require different ranks.

1. Press **U** or run `/teams loadouts` to open the hub.
2. Click **Edit** under an unlocked loadout.
3. Choose a slot and an unlocked item. Use the page arrows to browse more choices,
   **Clear** to empty a slot, and **Done** to return to the hub. Compatible
   attachments can be selected where the pool offers them.
4. Use **Play >>**, choose your team, and select the loadout you want to spawn with.

Rank rewards can include **reward boxes**. The hub shows available box types and
how many unopened boxes you own; **Open** is available when you have one. Opening
a box unlocks a paintjob reward for a matching item. Apply owned paintjobs in the
loadout editor, or select **Default** to restore the original appearance.
Rewards are unlocks in your Teams record, rather than a supply of weapons dropped
into your current inventory. Boxes, paintjobs, and rank rewards depend on the
installed content and active pool.

## Setting up an arena in game

This section is for server hosts and operators. The setup commands and operator
stick require operator permission. A Teams **map** is a named arena in an existing
dimension; creating one does not generate buildings or terrain. A **round** chooses
that map, a game type, two teams, a duration, and a score limit.

1. Build the arena in the dimension where it will be played.
2. Create a map there and get the construction kit:

   ```text
   /teams admin map add arena My Arena
   /teams admin kit
   ```

3. Place at least one flagpole for each side. With the operator stick in
   **Ownership** mode, right-click a pole to open its settings. Name the base,
   choose the map, and assign **Team 1** or **Team 2**. Closing the screen saves
   the choices. These labels mean the first and second team in a round, so the
   same arena can be reused with different factions.
4. Place player spawner plates at safe spawn positions. Switch the stick to
   **Connecting** and right-click one pole and one plate to link them, in either
   order. Repeat for each plate. Linked plates use their base's ownership and map.
5. Use `/teams list teams` to find the two playable team IDs, then add a round:

   ```text
   /teams admin round add arena ctf <team1>,<team2> 15 20
   /teams admin enabled true
   /teams admin start 0
   ```

   Replace `<team1>` and `<team2>` with the listed IDs, separated by a comma with
   no spaces. This example creates a 15-minute CTF round with a team score limit
   of 20. Index `0` starts the first configured round; use `/teams list rounds`
   to find the correct index if rounds already exist.

6. Join each side and check its spawn location, kit, and flag interactions before
   opening the arena to players.

Sneak-right-click **in the air** with the operator stick to cycle through
**Ownership**, **Connecting**, **Mapping**, and **Destruction**. Mapping
right-clicks on a base cycle through maps in your current dimension. Destruction
right-clicks remove the selected team object; removing a base removes its flag
and disconnects its spawner plates. The stick's tooltip shows its current mode.

### Item and vehicle spawners

The kit also contains item and vehicle spawner plates. Link them to a base with
the Connecting mode. As an operator, right-click an item spawner with the stack
you want it to produce, or a vehicle spawner with a driveable or AA-gun item. The
held stack is copied as a template. Adding another template adds another output.

Right-click with an empty hand to increase the delay in 10-second steps, cycling
from five minutes back to 10 seconds. The initial delay is 20 seconds. A spawner
waits while an earlier output from that same plate is nearby, so move the vehicle
away or collect the items before expecting a replacement. Item and vehicle
spawners can continue operating outside a running round.

Items from an item spawner float in a small circle above the plate instead of
falling. They cannot be destroyed and never despawn. While the plate's base is
owned by a team in the current round, only players of that team can take them;
an unowned plate's items are free for anyone.

### Choosing server rules

Use `/teams admin arena` for the arena preset or `/teams admin survival` for the
survival preset. The arena preset forces Adventure mode on round spawns, keeps
players fed, disables vehicle fuel use and explosion/vehicle terrain damage,
and changes equipment drop and cleanup rules. The survival preset restores fuel
use and terrain damage, allows ordinary hunger, and stops forcing Adventure mode.
Neither preset builds a map or creates a round for you.

Each rule the presets set can also be changed on its own, keeping the others:

```text
/teams overrideHunger false
/teams weaponDrops smart
/teams armourDrops false
/teams vehicleLife 300
```

`weaponDrops` decides what a dying player leaves behind: `on` drops everything,
`off` drops no guns, vehicles, AA guns or bullets, and `smart` drops one bundle per
gun type that carries the dead player's matching ammunition. Walking over a bundle
with a compatible gun collects the ammunition; right-clicking it with a gun swaps
your gun and ammunition for the bundle's. `armourDrops false` keeps Flan's armour
from dropping. See [Commands](Commands#operator-shortcuts-and-compatibility-commands)
for every rule.

Examples of individual settings:

```text
/teams admin voting true
/teams admin setvariable friendlyfire false
/teams admin setvariable autobalance true
/teams admin setvariable flagtime 30
/teams admin setvariable scorelimit 50
```

Game-type variables apply to the current game type: `autobalance` is available in
TDM and CTF, `flagtime` in CTF, and `humanpreptime` in Zombies. The last two are
measured in seconds. `friendlyfire` is available in TDM, CTF, and Zombies.
`scorelimit` works with every game type and changes the limit of the round being
played. To choose which round comes next without starting it now, use
`/teams setRound <index>`.
For Zombies, place humans first and zombies second when adding the round.

To use ranked custom loadouts, find a pool with `/teams list loadouts` and select
it with `/teams admin loadoutpool <id>`. Use `none` to return to class starting
kits. See [Commands](Commands#teams) for timing, rotation, rewards, and further
administration options, and [Mod Config](Mod-Config) for broader server settings.

## Common questions

- **The scoreboard says there is no round.** A host must configure and start a
  round. Installing packs or placing flagpoles alone does not start a match.
- **I cannot join that team.** It may not participate in this round, joining it
  may unbalance the sides, or Zombies may restrict which side can be selected.
- **My class or loadout is disabled.** Check its rank requirement. The class must
  also belong to the selected team; custom equipment must be allowed by the pool.
- **I changed my kit but still have the old weapon.** Same-team changes take
  effect at the next spawn.
- **The flag will not capture.** Right-click your friendly flag or pole while
  carrying an enemy flag, and make sure your own flag is home. The bases must
  belong to the active map and have playable team owners.
- **Players spawn at the pole or in the wrong place.** Check the player plates'
  base links, the base's map and owner, and the order of the two teams in the round.
- **There is no ranked menu or reward box.** Those features need a loaded,
  selected loadout pool and suitable content. `/teams loadouts` reports when no
  pool is active.
