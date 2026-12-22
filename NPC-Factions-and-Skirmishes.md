# NPC Factions and Skirmishes

With Custom NPCs and the NPC Vehicles & Soldiers module installed, NPC soldiers and
vehicles can fight each other outside Teams rounds, with no map and no objective: for a
cinematic, an ambient battle in the distance, or a fight to join. The bots are the same
as [Teams Bots](Teams-Bots): Flan classes, squads, tanks, planes, helicopters, AA guns
and ships, with the same commander, duties, crews and difficulty. They fight for
**factions** instead of Teams teams, in **skirmishes** instead of rounds. Wars between factions
open skirmishes by themselves wherever players come near their front.

All commands below are for operators, except `/teams faction join`, `leave`, `list` and
`info`.

## Quick start

```
/teams faction create Germany from wehrmacht
/teams faction create Britain from eighth_army
/teams faction branch Germany wehrmacht count 20
/teams faction branch Britain eighth_army count 20
/teams faction hostile Germany Britain
/teams skirmish quick Germany Britain
```

`quick` puts the middle of the battle where you look. Germany comes in 48 blocks before
it, toward you, and Britain 48 blocks beyond it; 16 soldiers a side meet in the middle
and fight until one side is gone. `/teams skirmish quick Germany Britain 40 160` makes
it 40 soldiers a side, 160 blocks apart. `/teams skirmish stop quick-1` removes it.

## Factions

A faction is a Custom NPCs faction that is **managed** for battles. Its name, colour and
the factions it is at war with stay Custom NPCs' own, so the Custom NPCs faction menu
shows and edits them, and **any NPC set to the faction in that menu fights for it**,
not only bots. An NPC only seeks out NPCs of other factions when its **Attack other
factions** option (Advanced menu) is on; bots have it on, other NPCs need it set.

- `/teams faction create <name> [colour]` makes a faction, or manages an existing Custom
  NPCs faction of that name. The colour is six hexadecimal digits, such as `FF0000`.
  Names with spaces go in quotes.
- `/teams faction create <name> from <team>` makes one named after a Flan team, in its
  colour, with the team as its first branch.
- `/teams faction remove <faction>` stops managing it; the Custom NPCs faction and its
  members stay.
- `/teams faction hostile <faction> <other>` puts two factions at war, and `peace` ends
  it. `allied` makes them allies, ending any war between them, and `neutral` makes them
  neither at war nor allied. Each goes both ways, and works for any Custom NPCs faction,
  managed or not.
- `/teams faction list` and `/teams faction info <faction>` show the factions, their
  branches, members and wars.

The factions of Teams rounds (named `Flan Teams ...`) cannot be managed.

### Default faction for newly created NPCs

Operators can choose the faction for NPCs they create with the NPC wand, spawn
directly with the cloning tool, or create with `/noppes npc <name> create`,
`/noppes clone spawn`, `/noppes clone grid` or `/summon`:

```
/flansnpcfaction set Germany
/flansnpcfaction set "Faction with spaces"
/flansnpcfaction reset
```

Choose an existing Custom NPCs faction; tab completion suggests its name. The
setting belongs to the player who runs the command and is saved in that world
across deaths, logouts and server restarts. It also overrides a spawned clone's
saved faction, including NPC passengers created by a command. Console and
command-block spawns retain their normal behavior unless executed as a player.
Existing NPCs, saved clone templates, automatic spawns and NPCs
created by other players are unaffected. If the chosen faction is deleted, new
NPCs retain their normal faction until another valid faction is selected.

`reset` restores the normal creation behavior for future NPCs: the wand's default
faction or the clone's saved faction. It does not change NPCs already created.

### Branches

A faction fields its soldiers and vehicles through **branches**: Flan teams that serve
it, such as Wehrmacht, Afrikakorps and Luftwaffe for Germany. A team may serve several
factions, and stays usable in Teams rounds.

- `/teams faction branch <faction> add <team>` and `... remove <team>`.
- `/teams faction branch <faction> <team> ...` sets what the branch fields, with the
  same settings as a round's team on [Teams Bots](Teams-Bots): `count`, `budget`,
  `names`, `class`, `role`, `squad`, `removesquad`, `vehicle`, `carry`,
  `removevehicle`, `crew`, `clone` and `keepequipment`.
- `... copyfrom <round>` copies what the team fields in a round of the rotation.
- `... roles auto` lets the branch fill every role it can: infantry when the team has
  classes, and the roles of the vehicles it lists. `... roles infantry armor` limits
  it to those roles (`infantry`, `armor`, `plane`, `helicopter`, `aa`, `naval`), for
  example planes and AA only for Luftwaffe.
- `... weight <n>` is the branch's share when several branches fill the same role
  (1 by default).
- `... theatre <biomes>` makes the branch serve only in those biomes, given by id
  (`minecraft:desert`) or by biome tag after `#` (`#minecraft:is_badlands`), several
  separated by spaces; `... theatre any` lets it serve anywhere again. A skirmish takes
  for each side the branches that serve in the biome of the side's zone, so Germany can
  bring the Afrikakorps to the desert and the Wehrmacht everywhere else. When no branch
  serves there, all of them fight, and the start of the skirmish says so.

### Players

A player belongs to at most one Custom NPCs faction, managed or not, in Teams rounds or
not: `/teams faction join <faction>` and `/teams faction leave`. Every faction except
those of Teams rounds then treats the player, in this order:

1. as an **enemy** when the player's own Custom NPCs faction points with it are below
   its neutral points, whatever faction the player belongs to: killing an ally's
   soldiers turns the ally against you;
2. its own members as **friends**: its NPCs leave them alone and cannot be hurt by them;
3. members of factions **at war** with it as **enemies**, which its NPCs attack, so
   joining a faction makes its enemies yours;
4. members of factions **allied** with it as **friends**;
5. members of factions merely at peace with it by their faction points;
6. players of no faction by their faction points, or, for a managed faction, as
   neutral until `/teams faction outsiders <faction> points` (`neutral` sets it back).

No faction attacks a player in creative mode. Faction points are Custom NPCs' own: an
NPC's **Faction options** (Advanced menu) say how many points killing it costs or
gives, and dialog options can change them too.

**Joining.** Operators set who may join a faction by themselves:

- `/teams faction joining <faction> rule open`: anyone it is not hostile to; `rule
  points`: only players it is friendly to by their points; `rule invite` (the default):
  nobody by themselves. A faction set up with `/teams faction create` starts open; every
  other faction, such as those of existing worlds and maps, starts invite-only. Hidden
  factions take nobody by themselves either.
- `/teams faction joining <faction> penalty <points>`: the points a player loses with
  the faction on leaving it, or joining another, by themselves (0 by default). A
  deserter whose points fall below its neutral points becomes its enemy.
- `/teams faction joining <faction> cooldown <minutes>`: how long a player who left
  must wait before joining it again (0 by default).

A member whose points with their own faction fall below its neutral points is thrown
out of it. `/teams faction member <player> <faction|none>` makes anyone a member, or
nobody's, whatever the joining rules and without a penalty. A Custom NPCs dialog can run
it as a recruiter: an option with the command `teams faction member @dp "Red Army"`
enlists whoever picks it, and the dialog's availability conditions can limit who sees
it. Custom NPCs runs dialog commands only while command blocks are enabled on the
server.
`/teams faction info <faction>` shows a faction's joining rules and allies. Builders can
also set the joining rules, and join or leave a faction themselves, on the
[Team factions page](NPC-Vehicles-and-Soldiers#team-factions) of the Wolff's
Mod tab.

### At rest during Teams rounds

While a Teams round is played, managed factions are at rest: neutral to every player,
and their NPCs attack no other NPC. Teams rounds keep their own factions. Factions that
are not managed keep treating players by the faction they belong to.

### Peaceful factions

A faction marked **Peaceful** in Custom NPCs' **Global → Factions** page takes no part
in fighting, for civilians, medics or quartermasters. Its NPCs cannot be hurt, except
by damage such as `/kill` and the void, pick no target, and no NPC or mob picks one of
them, whatever their faction, their own settings or the faction's wars. A fight they
were in ends when the faction is made peaceful.

## Skirmishes

A skirmish is drafted, then started.

```
/teams skirmish create Alamein
/teams skirmish side Alamein add Germany 24
/teams skirmish side Alamein add Britain at 300 64 -120 32
/teams skirmish force Alamein Germany infantry 30
/teams skirmish force Alamein Germany vehicles role armor 4
/teams skirmish force Alamein Germany vehicles type flak88 2
/teams skirmish force Alamein Britain squad infantry_section 3
/teams skirmish set Alamein intent push
/teams skirmish set Alamein respawn 20
/teams skirmish set Alamein tickets 150
/teams skirmish start Alamein
```

- **Sides**: `side <skirmish> add <faction> [radius]` makes the faction a side, coming
  in within a zone around where you stand (16 blocks by default); `add <faction> at
  <position> [radius]` puts the zone elsewhere. `side <skirmish> remove <faction>`.
  A skirmish needs two sides, of managed factions with a branch each, and two of them
  at war. Several factions at peace with each other can fight on one side's behalf as
  allies, each a side of its own.
- **Forces**: without anything set, a side fields what its branches list. `force
  <skirmish> <faction> infantry <n|listed>` sets its loose infantry, shared by the
  branches that fill the infantry role by weight. `squad <template> <n>` adds squads
  (0 removes them), shared the same way. `vehicles role <role> <n>` takes vehicles of a
  role from the vehicles the branches list, by weight; `vehicles type <type> <n>`
  names a vehicle, which goes to the branch that lists it or else one filling its role.
  Once any vehicle is set, the side fields only those; `vehicles listed` and `force
  <skirmish> <faction> listed` go back to the lists. Roles no branch fills and types
  with no NPC model are reported when the skirmish starts.
- A Flan team can serve only one side of a skirmish.

### Settings

`/teams skirmish set <skirmish> ...`:

| Setting | Values | Default |
|---|---|---|
| `intent` | `hunt`: straight for the nearest enemy; `meet`: to the middle between the zones, turning to enemies within 48 blocks; `push`: like `meet`, with the meeting point moving toward the weaker of two sides | `meet` |
| `end` | `wipeout`: ends when only sides at peace with each other stand; `time <minutes>`: the side with most bots standing wins; `never` | `wipeout` |
| `respawn` | `off`: every soldier, squad and vehicle fights once; `<seconds>`: fallen bots come back after that time | `off` |
| `tickets` | respawns each side may spend, as in rounds; 0 for no limit | 0 |
| `difficulty` | `default`, `recruit`, `regular`, `veteran`, `elite`, as in rounds | `default` |
| `protection` | `on`: resting bots cannot be hurt; `off` | `on` |
| `markers` | `<map>`: the bots use the route and naval markers placed for that map name with `/teams ai marker <map> ...`, as round bots do; `none` | `none` |

`/teams skirmish era <skirmish> <window>` gives a draft an [era window](Era-Restrictions), such as
`between WW2 1946`, and `clear` removes it. Its bots then play only classes and vehicles of that period,
falling back to another allowed class of their team, and the members of its factions are held to it
while it is fought; a skirmish with a team left without any allowed class does not start. A war's
window, set with `/teams war era <war> <window>`, applies to its engagements from the next one on.

Sides, forces, `respawn`, `tickets` and `difficulty` are fixed once the skirmish starts;
`intent`, `end`, `protection` and `markers` can change at any time.

### Presets

`/teams skirmish preset save <skirmish> <preset>` keeps a skirmish as it is set up: its
sides, zones, forces and settings, not its bots. `preset apply <preset> <name>` drafts a
new skirmish from it where its zones were; `preset apply <preset> <name> here` moves the
middle of its zones to where you stand and sets each zone on the ground there, so the
same battle can be staged anywhere. `preset list` and `preset remove <preset>` manage
them. Presets are kept with the world.

### Running skirmishes

- `start <skirmish>` composes the forces and starts it. Bots arrive two per tick at
  their side's zone, on the ground. Name tags are always shown.
- `pause <skirmish>` and `resume <skirmish>`: paused bots rest.
- `status <skirmish>` shows its state, intent, end and respawn, and for each side its
  zone, its bots standing and fallen, their kills, and tickets left.
- `stop <skirmish>` removes it and all its bots; `list` lists them all; `clear` removes
  every skirmish.

Several skirmishes can run at once, in any dimension. A skirmish cannot start while a
Teams round is played. When one ends, the players near it and the members of its
factions are told who won, and its bots are removed 30 seconds later. Destroyed vehicles
leave wrecks as they do in rounds.

**Resting.** While a Teams round is played, every skirmish rests, and resumes when the
round ends; a paused skirmish rests too. Resting bots stay where they are: they think
nothing, attack nobody, stand still and, with protection on, cannot be hurt. They do not
count for anything in the round.

Skirmishes and drafts are kept with the world. A server that stops in the middle of one
takes it back on start, with its bots, their names and scores, and what each side has
spent.

### Moving soldiers

Soldiers can change battle while it is fought. Each command takes every soldier meant, or
with a radius only those within it of where you stand. Vehicles and their crews stay
where they are.

- `/teams skirmish transfer <from> <faction|all> <to> <faction> [radius]` moves the
  soldiers of a side, or of every side, to a side of another skirmish: they take its
  faction and join a squad of their own there, keeping their names, looks and equipment.
- `/teams skirmish release <skirmish> <faction|all> [radius]` lets soldiers go: they
  stay where they are as NPCs of their faction and are no bots any more.
- `/teams skirmish enlist <skirmish> <faction> [radius]` enlists the NPCs made by hand
  within the radius (16 blocks by default) that belong to that side's faction. They
  fight in a squad of their own and follow its orders, but keep their own settings: the
  skirmish never removes them, and when they fall, their own Custom NPCs respawn rules
  apply. When the skirmish ends or is stopped, they are given back as they were.

Soldiers that changed battle, and enlisted NPCs, never come back through the skirmish
once they fall.

### Players in skirmishes

A player who belongs to a side's faction plays in the nearest skirmish of their
dimension that the faction fights in, as in a round: `/teams ai order ...` and the
orders screen for the squads around them, `/teams ai squad lead|leave` and
`/teams ai rally` to lead a squad, and `/teams ai commander take|leave` for the side's
command seat, with the waypoints of their orders shown in the world. Choosing where to
come back after dying stays with Teams rounds, and skirmishes have no scoreboard.

## Wars

A war is an endless conflict between factions over territory held chunk by chunk. It
fights itself: wherever players come near a border between factions at war, it opens an
**engagement** there, a skirmish whose two sides come in 40 blocks behind either side
of the border and push. A side whose bots or members stand in the other side's border
chunk while nobody of that side does takes the chunk after a while, and the engagement
moves on with the front, straight ahead first. An engagement nobody has been near for a
minute falls asleep, its bots removed; it wakes again when players come back.

```
/teams war create Desert
/teams war faction Desert add Germany
/teams war faction Desert add Britain
/teams war claim Desert Germany 6
```

Then walk 13 chunks (208 blocks) east, so Britain's territory starts where Germany's
ends:

```
/teams war claim Desert Britain 6
/teams war start Desert
```

`claim <war> <faction> [radius]` gives a faction of the war the chunk you stand in and
the chunks up to that many chunks around it, a square; `unclaim <war> [radius]` gives
them to nobody. Claim one territory, walk on, and claim the other beside it, so they
meet.

- `/teams war faction <war> add|remove <faction>`: the managed factions fighting it.
  Factions at war with each other in Custom NPCs fight; factions at peace are allies.
- `/teams war scope <war> all|here`, `scope <war> add|remove <dimension>`: the
  dimensions it is fought in, all of them by default.
- `/teams war start|stop <war>`: `stop` ends its engagements and keeps its territory.
  `delete <war>` removes it.
- `/teams war info <war>` shows the chunks each faction holds and every engagement with
  how far the pressing side has come; `/teams war map <war> [radius]` draws the
  territory around you in chat, a letter per faction, `*` for chunks fought over and
  `@` for you; `list` lists the wars.
- `/teams war set <war> ...`: `infantry` each side of an engagement fields (12),
  `respawn` seconds (30) and `tickets` (0, no limit), `range` in blocks within which
  players wake an engagement (128), `engagements` fought at once at most (3), `flip`
  seconds a side must stand alone in a chunk to take it (60), and `difficulty`.

Engagements are skirmishes named after their war, such as `Desert-3`: their sides field
infantry as set and the vehicles their branches list, with the branches that serve in
the biome where they come in. Players who belong to a faction of the war fight, order
and lead in them as in any skirmish, and are told when ground is taken. Stopping an
engagement by hand ends it; the war opens another when players are near. Wars rest
during Teams rounds as skirmishes do, and are kept with the world.
