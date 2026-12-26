# Teams Bots

With Custom NPCs and the NPC Vehicles & Soldiers module installed, Teams rounds can
be fought by bots alongside players: soldiers with Flan classes, squads, tanks,
planes, helicopters, AA guns and ships. Bots spawn at their team's spawn points and
vehicle spawners, fight for their team, take capture points and play the round's
objective. Every round of the rotation keeps its own bot settings.

Bots are switched off until a round is given settings. The first `/teams ai round`
setting given to a round switches its bots on.

The same bots can also fight outside rounds, for factions, in battles without objectives:
see [NPC Factions and Skirmishes](NPC-Factions-and-Skirmishes).

## Quick start

```
/teams ai round current team germany count 20
/teams ai round current team us count 20
/teams ai round current team germany names german_20th
/teams ai round current team us names american_20th
```

`current` is the round being played; a number is a round of the rotation, as
`/teams listRotation` numbers them. Settings take effect within a second, also
during a round.

## Editor

Operators can set everything on this page in a screen: `/teams ai editor`, or
`/teams ai editor <round>`. Its pages hold the round's own settings, each team's
infantry, each team's squads and vehicles, and the squad templates. Every setting
explains itself in its tooltip.

A team's **clone**, **class weights**, **squads**, **class roles** and the **crew class** of
each kind of seat are chosen in pickers: click the setting's button to open one. A picker
lists what may be chosen, with a search box and pages (the mouse wheel turns them), and
previews the entry under the mouse: the clone as it was saved, the class in its skin and
loadout with what it carries and the role that suggests, or a squad template's leader with
its members. The clone picker browses the tabs of the Custom NPCs Cloner and also chooses
whether bots keep the clone's gear; the class weight and squad pickers have a number per
entry, typed or set with `-` and `+` (Shift: by 10), and show each class's share or the
squads and soldiers fielded. **Done** takes the choice into the editor, **Cancel** leaves it
as it was. Entries a setting names that the team does not offer, or templates that no
longer exist, are listed last and marked. Vehicles are still typed as one line,
`type:count[:budget[:respawn seconds[:ticket cost[:carried template]]]]`, and template
members as `class:count`.

**Save round** keeps the round's settings; templates are saved
with their own button. Unsaved changes are marked with a `*` on **Save round**, and
switching rounds or closing the editor with some asks first. Its **Rules** page holds difficulty, the rules below and **Vehicle crews**,
and its **Presets** page saves
the round's settings as a preset, applies a preset, and copies another round's
settings. On saving, the editor
lists anything that will not work as written: a vehicle type without an NPC model, a
squad template that does not exist, or a class the team does not offer. Such entries
are kept but skipped; `/teams ai round <round> show` lists the same warnings.

## How many bots

`/teams ai round <round> mode <fixed|share|fill>` decides what each team's `count`
means:

| Mode | `count` is | Example |
|---|---|---|
| `fixed` (default) | the exact number of bots | team 1: 13, team 2: 40 |
| `share` | a weight; `total` is shared out by the weights | `total 90`, weights 1 and 2: 30 and 60 |
| `fill` | the fighters the team should have, players included | bots leave as players join |

The count is for loose infantry only: squads and vehicles come on top in every mode. In
the editor, **Count mode** is on the **Round** page and beside each team's count on the
**Infantry** page, where the count is named after what it means (**Soldiers**, **Share
weight** or **Fill up to**) and a line below says how many soldiers the team fields;
**Total** can only be typed in `share` mode.

There is no fixed size and no limit: any total, any ratio, and different targets per
team in `fill` mode. Large numbers cost server time; `/flansnpcbenchmark` measures it.
Bots arrive two per tick, so a large force takes a few seconds to appear.

Classes are picked from the team's classes. By default every class is equally likely;
`team <team> class <class> <weight>` weights them, and a class given no weight is then
left out.

Bots keep to the limits classes set themselves (`ClassLimit` and `ClassLimitPercent`, see
[Teams](Teams#class-limits-and-prestige)). All soldiers of a team count, squads and the commander included, and in a
Teams round the players using a class take its slots first. Bots never keep a player out of a class: when a player takes
the last slot, the bot that has it plays on and comes back as another class once it falls. A squad template's class that
is full is replaced by another. Vehicle crews are not counted; seats without a class of their own are crewed with classes
that have no limit where the team offers any. If only full classes have a weight, places stay empty. The `disableClassLimits`
round rule lifts these limits for bots too.

**Class limits** in the bot editor adds caps for loose infantry on top; the smaller number wins.

## Squads

Bots fight in squads. Loose infantry is grouped into squads of `squadsize` (6 by
default). Squad templates set a composition:

```
/teams ai template create grenadiers Panzergrenadier Group
/teams ai template members grenadiers officer:1 rifleman:6 mg:2
/teams ai template posture grenadiers assault
/teams ai round 2 team germany squad grenadiers 4
```

Templates are saved in `config/wolffsmodnpcs/squad-templates.json`, which can also be
edited by hand. A class a team does not offer is replaced by one it does. Loose
infantry squads worn down below half their size are merged, so the commander keeps
whole squads to send. The posture
(`balanced`, `assault`, `defense`) tells the commander how the squad prefers to be
used, and a template may name its own soldier name list.

## Vehicles

```
/teams ai round 2 team germany vehicle tiger 2
/teams ai round 2 team us vehicle sherman 5
```

Each entry is a vehicle type and how many of it the team fields at once. Vehicles
appear at eligible vehicle spawners the team holds; if none permits the vehicle, it waits for an eligible spawner. Planes and helicopters fly, ships keep to water, and AA guns stay where they
spawned. Vehicles are loaded with the default ammunition of every gun they mount.

Operators can right-click a vehicle spawner with an empty hand to assign its base, choose permitted NPC categories or definitions, and select **Spawn all** (default) or **One after another**. Spawn all spreads ready vehicles into clear nearby spaces, within the normal per-tick spawn budget. One after another waits for the preceding NPC vehicle to clear its own deployment area or die. Both modes avoid occupied or obstructed spaces and retry when no safe position exists. Vehicles spread across eligible vehicle spawners, and soldiers across the team's player spawners; explicit vehicle assignments and squad rally points are kept.

The full form is `vehicle <type> <count> [budget] [respawn seconds] [ticket cost]`.

Each vehicle spawner has one shared cooldown for template vehicles and NPC vehicles. A successful deployment starts the plate's configured delay (20 seconds by default); no NPC may deploy from that plate until it expires, including in **Spawn all** mode. Failed placement attempts leave it available. NPC-only spawners count down too.

NPC vehicles also have their own replacement wait after destruction, independently for each slot. Set the round-wide default with `/teams ai round current vehiclerespawn 30`, or use **Command Center > Bots > Vehicle respawn (s)**. New rounds default to 10 seconds; existing rounds inherit their previous bot respawn delay when first loaded. Infantry continues to use `respawn`. A vehicle must satisfy both its replacement wait and its chosen spawner's shared cooldown; neither timer starts the other.

For a per-vehicle override, open **Bot editor > Forces > Vehicles**, choose the vehicle and open **Settings**. Its respawn value `0` inherits the round's vehicle default. The delay-only command preserves the rest of its allocation, for example Warfare 44's Tiger II, once allocated to `germany`:

```text
/teams ai round current team germany vehiclerespawn 44_Tiger2 120
/teams ai round current team germany vehiclerespawn 44_Tiger2 inherit
```

The override applies to every slot of that team's vehicle entry. The first deployment has no replacement wait. A round-wide vehicle delay of `0` disables that wait for entries without an override; spawner cooldowns and placement checks still apply. Changed delays affect subsequent deaths.

### Transports and paradrops

`team <team> carry <type> <template>` makes a vehicle entry a transport: each time one
of those vehicles spawns, it takes a squad of the template on board, heads for an
objective like infantry, and puts the squad down when it gets there. A truck or a
landing craft unloads it beside itself; a plane or a helicopter more than 8 blocks up
drops it by parachute, using the first parachute tool of the content packs, or lets it
float down when none is loaded. A transport with a troop hold puts the squad down at
the hold's deployment point. When a bot respawn budget applies, the squad costs a ticket per soldier and does not come
back once lost: the next transport brings another. `carry <type> none` stops it. A
troop transport whose content pack fills its hold with bot soldiers carries a full
hold of them when its entry names no squad.

### Crews

`vehiclecrews on` gives every vehicle bot of the round a crew of its team's soldiers
when it spawns, sitting in the seats of its model; it is off by default. The vehicle
still drives and fires its main weapons by itself, and its gunners fire the guns of
their seats. Each team chooses the class crewing each kind of
seat:

```
/teams ai round 2 team germany crew driver tank_crewman
/teams ai round 2 team germany crew gunner any
/teams ai round 2 team germany crew passenger none
```

`driver` is the driver seat, `gunner` the seats with a gun and `passenger` the seats
without one, a troop hold's seats included. A class name crews those seats with that class, `any` (the default) with
a class picked by the team's class weights, and `none` leaves them empty. Crew members
are made like the team's other soldiers, from its clone when it has one, and named
from its name list. They spend no tickets, count nothing on capture points, and score
their kills for their vehicle. While aboard they are shielded: enemies aiming at them
aim at the vehicle instead. When the vehicle is destroyed they bail out and fight on
foot until they fall or the round ends, and they are not replaced; the next vehicle of
the entry brings a new crew.

### Wrecks

A destroyed vehicle bot sometimes leaves a real vehicle of its type behind, with every
part at 30% of its hit points and no fuel or ammunition, for players to repair and use.
`abandon <percent>` sets the chance, 25% by default; 0 turns wrecks off.

## Limited forces and tickets

Respawns are unlimited by default. Two limits can be set, alone or together:

- **Budgets**, as in Heroes & Generals. `team <team> budget <n>` caps how many loose
  infantry bots the team may spawn in the whole round; a squad entry's budget caps how
  many squads of it are raised (a budgeted squad fights until it is wiped out and its
  members do not come back one by one); a vehicle entry's budget caps how many of that
  vehicle appear.
- **Bot respawn budget**. In modes without match tickets, `tickets <n>` gives every
  side an optional pool for bot respawns only. Each soldier respawn costs one and
  each vehicle its configured ticket cost (1 by default). The initial force is free.
  At zero remaining, bots stop coming back; `tickets 0` means unlimited.

Conquest, Domination and Assault use only their gamemode's match tickets or
reinforcements, accounting for both players and bots through the normal kill and
objective rules. These modes ignore saved bot `tickets` limits, and the bot editor
disables that field. Configure the match limit in Teams settings. Explicit infantry,
squad and vehicle budgets still limit which bots can be fielded.

The gamemode alone decides victory and defeat in Teams rounds. Exhausting a bot
respawn budget or losing every bot does not declare a winner. Bot settings never
restrict player respawns; the former `playertickets` setting is ignored in old saves
and its command and editor toggle have been removed. Standalone skirmishes and wars
retain their own ticket pools and attrition rules.

### Rubber band

`rubberband <percent>` gives a side that trails on score more infantry: as much as
that percent of its force when it trails by the whole score limit, less the closer it
is. It is off (0) by default and never applies in Assault, whose score counts losses.

## What bots do

Each side has a commander that gives every squad a task every two seconds:

The commander weighs surviving squad strength, health, ammunition and suppression,
and sends suitable weapons against reported armour. Ready squads take the harder
assignments; depleted squads can guard held ground while they recover. Larger squads
count for more when deciding whether an objective already has enough support.

Enemy positions come from bots' sightings and incoming-fire reports. A lost contact
stays at its last reported position and expires after 30 seconds without a fresh
report; the commander and armour radio calls do not track its movement through cover.
Capture-point and flag information still comes from the round's objective rules.

- **Domination and Conquest**: squads go to the capture points worth most to them:
  points the side does not hold, held points the enemy is taking or closing in on, and
  quiet held points last. Squads spread over the points rather than crowd one, and
  tanks lean towards attacking.
- **Assault**: ready attackers push the objective in play; depleted squads can guard
  already-held points. Roughly two thirds of the defenders' combat strength holds the
  active objective and the rest holds the next one.
- **Capture the Flag**: a squad carrying the enemy flag takes it home; when the side's
  own flag is stolen, a third of the squads chase its carrier, and a dropped flag is
  brought back by one squad; the stronger half of the others raid the enemy flag and the rest guard
  their own. Bots take, return and capture flags by touching them.
- **Deathmatch, Team Deathmatch and Zombies**: squads divide reported enemy groups
  and enemy spawn areas between them, weighing travel distance and squads already committed.
- **Aircraft** patrol over the point most squads were sent to. **AA guns** hold. Aircraft roles are set in **Vehicles > Allocations > Settings > Aircraft combat role**, or with `/teams ai round current team <team> aircraftrole <type> auto|fighter|bomber|attacker`. Roles persist through replacements and allocation edits. Fighters prioritize reported interceptions and air superiority before close air support; bombers prioritize ground contacts near the front; ground attack aircraft, which Automatic assigns to gun-armed helicopters, support the ground and turn on aircraft only where one threatens their own side. Aircraft investigate last reported contact positions and return to patrol when reports expire; they must acquire a visible target before attacking. The same role is available for an individual flying NPC under **Wolff's Mod > Movement > Flight**.
  **Ships** patrol the naval marker nearest the front.

A squad keeps the objective it is heading for unless another one is clearly worth
more, so squads do not turn back and forth. Soldiers spawn at the spawn points nearest
their squad's task, spread over the three nearest and over free room around each.

Infantry squadmates with covering fire enabled coordinate short moves while another
member can shoot, cover allies during reloads, and reserve separate cover positions.
Dead, unloaded or retargeting members lose their reservations, and unused claims
expire. A soldier does not wait for covering fire from an ally who has no shot or
loaded weapon; necessary reloads retain their normal timing. Squads of four or more
use alternating assault and support elements, which may cover different visible
enemies occupying the same position.

AI squad leaders regroup scattered soldiers at nearby occupied cover or their own
position, establish supporting fire before an assault, and distribute defenders
across sectors. Assault troops stay close to the capture area, support weapons face
the approach and medics stay farther back. Squads sharing an attack objective use
direct and flanking approaches, preferring authored route markers.

Heavy casualties, poor ammunition readiness and sustained pinning can trigger a
coordinated withdrawal toward a friendly objective or spawn, with a short rear guard
before regrouping. Regrouping, supporting-fire waits and withdrawals have time limits
so an unreachable soldier or absent shooter cannot stall the whole squad. Player
orders and flag returns take precedence over autonomous squad leadership.

Leaders report prolonged pinning and route failures to their commander. A failed
route gets another approach; repeated failures temporarily favour another objective
when the mode allows one, and pinned squads can attract ready reinforcements.
Leadership uses the existing commander cadence and cached squad observations,
without extra world scans or navigation searches.

On the way, a bot that meets an enemy fights with the tactics the NPC module gives its
weapon, then carries on. Bots seek out the enemy teams' bots as they do players, and
leave allied teams' bots alone. A bot that makes no headway for a few seconds tries its way
round to either side, wider each time, and moves on to the next route point. Bots
capture points as players do, with the round's capture weights: `capture infantry
<weight>` and `capture vehicles <weight>`, 1 by default, where 0 keeps them off the
points.

### Class roles

Soldiers do more than fight, by what their class carries: a class with a medical tool is
a **medic**, one with a repair tool an **engineer**, one with a gun that goes through
40 mm of armour or a launcher with a blast of 2 blocks or more **anti-tank**, and one
with a deployable or belt-fed gun (automatic, 50 rounds or more) **support**; any other
class fights as a **rifleman**. `team <team> role <class> <rifleman|medic|engineer|support|anti_tank>`
sets a class's role by hand, and `role <class> auto` gives it back to its equipment.

- **Medics** heal hurt allies, players and bots, within 16 blocks, by their tool's heal
  amount every two seconds.
- **Engineers** repair damaged allied vehicles within 24 blocks: vehicle bots, driveables
  their side drives, and empty wrecks.
- **Support** soldiers hand ammunition for the gun in hand to allies within 16 blocks who
  are short of it, a player once every 30 seconds.
- **Anti-tank** soldiers turn on enemy armour they can see within 64 blocks, and look at
  vehicles before infantry; every other soldier looks at infantry first.

A bot walks to its duty while it has nobody to fight, then goes back to its squad.

### Suppression and falling back

Flan rounds that pass close to a soldier bot suppress it, by the same near-miss rules
that suppress players: it aims worse, down to half its accuracy, and once pinned down
it stops advancing until the fire lets up a few seconds later. A soldier below
`retreat` percent of its health (30 by default, 0 never) falls back to the nearest medic
of its side, or to its spawn, until it has healed or 30 seconds have passed.
`suppression off` turns suppression off.

### Difficulty

`difficulty <default|recruit|regular|veteran|elite>` scales how well bots fight, on
top of what their class's loadout or their clone gives them:

| Difficulty | Aim | Notices enemies at | Health | Time between shots |
|---|---|---|---|---|
| `default` | as given | as given | as given | as given |
| `recruit` | 60% | 75% | 80% | 150% |
| `regular` | 85% | 90% | 100% | 120% |
| `veteran` | 115% | 115% | 125% | 85% |
| `elite` | 135% | 130% | 150% | 70% |

## Markers

Markers tell bots about a map. Stand where one belongs and place it:

```
/teams ai marker <map> add route
/teams ai marker <map> add garrison
```

| Type | Use |
|---|---|
| `route` | Points within 64 blocks of each other form paths across the map. Bots take the shortest chain of them to far targets, which leads them round obstacles. |
| `garrison` | Posts defenders of a nearby objective take up. |
| `sniper` | Like garrison posts, taken first. |
| `aa` | A position for AA guns. |
| `naval` | Patrol points for ships. |

`remove` deletes the marker nearest to you within 8 blocks, `list` shows them, and
`clear` deletes all markers of a map. `show` draws the map's markers within 128 blocks
of you for two minutes, as columns of coloured dust only you see: white route points,
blue garrison posts, red sniper posts, yellow AA positions and cyan naval points.

## Orders and command

Press **O** (Squad orders, in the controls) to order the allied squads around you, or
use `/teams ai order follow|hold|release` and `/teams ai order attack|defend <point>`.
Squads whose leader is within 24 blocks hear you. **Hold** holds the block you look at,
up to 128 blocks away, or your own position. An order lasts five minutes, or until you
release it, and comes before the AI's plans; a squad told to follow you drops the
order when you die or leave the round. The screen keeps itself up to date while open.

**Show map** draws the squads you may order, the capture points in their owners'
colours and you from above. Click a squad to pick it, a capture point to send the
picked squad at it (to attack, or to defend a point your side holds), or anywhere else
to have the squad hold that place.

### Recovering and redeploying a squad

Select an individual infantry squad in **O**, then click the transport selector to
choose a nearby stopped ground transport and press **Board transport**. Bring the
transport within 64 blocks of yourself and 128 blocks of the soldiers. Both real
Flan vehicles and NPC vehicle models work; the squad needs enough free passenger
seats, which include the seats of a troop hold. Soldiers in a hold get out at its
deployment point. Drivers and gunners keep their seats, and real vehicles still respect the
NPC's boarding switch, ownership policy, locks and the battle's passenger setting.

Soldiers walk to the hull before boarding. The squad list shows how many are
aboard; hover its row to read the full status. Pickup times out after one minute,
leaving those already aboard in their seats while the others resume their orders.
**Disembark / cancel** cancels further boarding and unloads passengers one at a time
once the vehicle is grounded, almost stationary and has a clear, dry exit. A new
follow, hold, attack, defend or release order also requests a safe exit.

The same soldiers can board and deploy repeatedly with their health, weapons,
ammunition, names and scores preserved. Boarding neither replenishes supplies nor
spends spawn tickets. Passengers retain their squad membership and force limits
but do not capture objectives while aboard. Transport assignments survive saves;
unloaded transports wait for their chunks rather than creating replacement troops.
Vehicle destruction retains its configured crew casualty or bailout rules.
The original first deployment from a transport's cargo template is unchanged.

### Leading a squad

**Lead squad** in the order screen, or `/teams ai squad lead`, takes the lead of the
squad you chose, or of the nearest allied infantry squad within 24 blocks; each squad has
one leader and each player leads one squad. The squad follows you unless you order it
elsewhere, and goes back to its commander while you are dead. **Leave** or
`/teams ai squad leave` gives it up.

A leader can place a **rally point** where they stand (`/teams ai rally`), when no enemy is
within 16 blocks. For five minutes, or until an enemy comes within 8 blocks and overruns
it, the squad's fallen soldiers come back there. **Spawn** in the order screen, or
`/teams ai spawn base|squad|rally`, chooses where you come back after dying: where the
game type puts you, on a member of your squad with no enemy near, or at the rally point.
`rallypoints off` turns rally points off for a round.

### Waypoints and radio

Where your orders send squads, and your squad's rally point, are marked in the world
with the squad, what it does there and how far away it is, seen through walls.

Bots call out on their side's radio when the side takes or loses a point, when a point
it holds comes under attack, and when enemy armour closes in on one; only that side's
players hear them, and each call about a point waits a minute or more before it comes
again. `radio off` silences them.

One player per side can take its command seat, in the order screen or with
`/teams ai commander take`. The commander can order every squad of the side, wherever
it is, from the same screen. The side is told who takes and who leaves the seat. The
seat frees itself when its holder leaves the side; `/teams ai commander leave` gives
it up.

## Bots in your vehicle

Soldiers can automatically board real Flan driveables within their boarding range
(16 blocks by default). While travelling to a squad task, they prefer a free gunner
seat with their squad, a squad with a nearby destination, or a player their squad
follows, before taking an empty driver's seat. Automatic drivers and gunners use at
most half the living squad, or one soldier for a lone survivor, and keep to one
vehicle. Stationed, fighting and pinned soldiers keep their foot duties.

Passenger seats carry soldiers with their own squad driver or followed player.
Passengers unload near their task once the vehicle is grounded and moving slowly.
Drivers continue receiving objective routes; gunners operate the seat gun and leave
their handheld weapons alone. Gunners leave after five seconds without a driver.

In Bot settings > Vehicles > Real vehicles, `Drive real vehicles`, `Man real vehicle
guns` and `Ride real transports` independently control these jobs; all default to on.
Commands are `/teams ai round <round> driverealvehicles on|off`,
`gunrealvehicles on|off` and `riderealvehicles on|off`. These are separate from the
`vehicles` and `vehiclecrews` switches for generated vehicle NPCs. The NPC's own
`Drive Driveables` switch still applies. Boarding respects ownership, locks and
hostile occupants; drivers also need a usable, fuelled vehicle.

While you drive a vehicle, `/teams ai board` sends eligible allied bots within 16
blocks into its free gunner seats, even without a matching travel task. It uses the
same ownership and round switches. `/teams ai dismount` has them get off again and
prevents them immediately boarding the same vehicle.

## Name tags, names and the scoreboard

- `names <list>` names a team's bots from a soldier name list, such as
  `german_20th`. Kill messages name bots like players: "Hans Müller killed John Smith".
- `nameplates <default|always|allies|never>`: who sees bot name tags. `allies`
  (default) shows them to the bot's own side only.
- `scoreboard <individual|grouped|auto>`: bots appear on the scoreboard one by one,
  summed up in one `[AI]` row per team, or (default) one by one up to 12 bots per
  team and summed up beyond.

## Looks

Bots made plain wear their class's armour and skin, on dedicated servers as in
singleplayer: each player's game puts the class skin on, on Custom NPCs' 64x32 model
when it is an old 2:1 skin, and vehicle bots wear their model's texture. A skin given
to a bot by hand replaces the class skin. To give a team's bots a look,
stats or AI of your own, set up an NPC with the Custom NPCs tools, save it as a clone
and use it: `team <team> clone <tab> <name>`. The bot then gets its class's equipment
on top of the clone, unless `team <team> keepequipment on` lets it keep the weapons and
armour the clone was saved with.

## All settings

`/teams ai round <round> show` lists a round's settings.

| Setting | Values |
|---|---|
| `enable`, `disable` | switch the round's bots on or off |
| `mode <fixed\|share\|fill>` | how `count` is read |
| `total <n>` | bots shared out in `share` mode |
| `respawn <seconds>` | wait before a fallen infantry bot comes back, 10 by default |
| `vehiclerespawn <seconds>` | default wait after each NPC vehicle is destroyed, 10 by default; 0 disables it |
| `tickets <n>` | bot-only respawn budget per side in modes without match tickets; 0 for unlimited; ignored in Conquest, Domination and Assault |
| `squadsize <n>` | loose infantry per squad |
| `difficulty <default\|recruit\|regular\|veteran\|elite>` | how well bots fight |
| `radio <on\|off>`, `suppression <on\|off>`, `rallypoints <on\|off>` | bot radio calls, suppression, rally points; all on by default |
| `retreat <percent>` | health below which a soldier falls back, 30 by default |
| `copyfrom <round>` | copies another round's settings, team by team |
| `capture <infantry\|vehicles> <weight>` | capture weight of bots |
| `nameplates ...`, `scoreboard ...` | see above |
| `team <team> count <n>` | loose infantry |
| `team <team> budget <n>` | loose infantry spawns in all, 0 for unlimited |
| `team <team> names <list\|none>` | soldier name list |
| `team <team> clone <tab> <name>`, `clone none` | Custom NPCs clone bots are made from |
| `team <team> keepequipment <on\|off>` | whether bots keep their clone's equipment |
| `team <team> role <class> <role\|auto>` | a class's role |
| `team <team> class <class> <weight>` | class weight |
| `team <team> squad <template> <count> [budget]`, `removesquad <template>` | squads |
| `team <team> vehicle <type> <count> [budget] [respawn] [ticket cost]`, `removevehicle <type>` | vehicles |
| `team <team> vehiclerespawn <type> <seconds\|inherit>` | change only the allocated vehicle's respawn override; 0 or `inherit` uses the vehicle default |
| `team <team> carry <type> <template|none>` | the squad a vehicle entry carries |
| `vehiclecrews <on\|off>` | whether vehicle bots spawn with a crew, off by default |
| `team <team> crew <driver\|gunner\|passenger> <class\|any\|none>` | the class crewing a kind of seat |
| `abandon <percent>` | chance a destroyed vehicle leaves a wreck, 25 by default |
| `rubberband <percent>` | extra infantry for a trailing side, 0 by default |

### Presets

`/teams ai preset save <name> <round>` keeps a round's bot settings as a preset in
`config/wolffsmodnpcs/bot-presets.json`; `preset apply <name> <round|all>` puts it on
rounds, `preset list` and `preset remove <name>` manage them. A preset remembers the
teams of its round: applied to a round with other teams, a team the two share keeps its
force, and the others take the forces in their place in round order.

Other commands: `/teams ai status` shows the bots, tickets and squad tasks of the
round being played; `/teams ai clear` removes every bot of the round, and the force is
raised again while bots are enabled.

Bots belong to their round: they are removed when it ends. A server that stops during
a round keeps its bots with the world: when the same round resumes, it takes them back
with their names, scores and squads, and with the tickets and budgets already spent.
Bots of any other round are removed.

## Physical commanders and squad titles

In Teams Command Center, open **Bots > Bot editor > Command** to enable commander
bots, choose a class for each team with the class picker, and set the disruption
in seconds. The feature is disabled by default. Classes must be offered by their
team; an empty class leaves that team without a commander candidate. Each side
fields one extra commander, using its first team with a valid configured class.
The command equivalents are:

```
/teams ai round current team germany commanderclass officer
/teams ai round current commanderbot on
/teams ai round current commanderdisruption 20
```

Use `commanderclass none` to clear a team's choice, `commanderbot off` to disable
the feature, or disruption `0` to disable the penalty. Settings are saved with the
round and travel with bot presets and copied round settings.

The commander stays towards home, about 48 blocks behind the nearest friendly
squad objective (or the front in battles with a defined front), falls back towards
spawn when an enemy gets close, and can fight and use normal survival movement.
It receives no assault orders or class support errands. Killing it makes its
side's AI squads hold their current positions for the configured time (20 seconds
by default), delaying new strategic attacks. Combat and player orders continue.
The commander respawns using the normal bot respawn delay and the bot respawn budget where applicable;
respawning does not shorten the disruption. A player commander seat is independent
of this physical bot and does not cancel the penalty.

Physical commanders show **Commander** as their NPC title. The first living bot of
an infantry squad shows **Squad Leader** while no player leads it; the title passes
to the next living member after a casualty. Both titles follow the NPC name tag's
visibility rules, including allies-only names. A bot losing its leadership role
gets its previous title back.

## Minefields

Soldiers holding an objective mine its approaches between fights. **Combat > Minefields**
defaults to on. Set `/teams ai round <round> minefields off` to disable it, or `on` to enable
it. Existing rounds and saved bot presets inherit the enabled default. Soldiers need mines in
their class loadout and their own **Flan grenades** switch enabled; mines laid this way are
never set off by their own side unless the round has friendly fire enabled.

## Manning placed guns

Soldiers use free deployable and manually operated AA guns within 16 blocks during combat, and can place carried deployable guns on suitable nearby support. **Combat > Deployable and AA guns** defaults to on. Set `/teams ai round <round> emplacements off` to disable it, or `on` to enable it. Existing rounds and saved bot presets inherit the enabled default. The individual NPC switch **Man deployable and AA guns** also applies, independently of **Drive Flan's driveables**, which now also defaults to on; explicit saved choices are preserved.

Operators use compatible carried ammunition. **Consume Ammo** spends magazines transferred to the mount; infinite ammunition copies carried magazines and falls back to the gun's default rounds when none are carried and **Default Ammo** is on. Temporary magazines cannot be saved or dropped. Soldiers leave after five seconds without a usable target. Ordinary NPCs outside Teams battles can use the same feature; see [NPC Vehicles & Soldiers](NPC-Vehicles-and-Soldiers#deployable-and-aa-guns).

Allied players have priority when they right-click an occupied seat or use the change-seat key, including deployable and AA guns. An NPC moves to another free seat or gets out, then delays reboarding. Vehicle-spawner deployment may also use allied NPC-occupied seats in real Flan driveables and AA guns: **Combat > Player seat deployment** defaults to on. `/teams ai round <round> playerseatdeployment off` disables deployment takeover for the round while retaining direct seat-request priority. The per-NPC **Players deploy into my seat** switch also applies. Deployment availability is rechecked at respawn, and previews never displace occupants.
