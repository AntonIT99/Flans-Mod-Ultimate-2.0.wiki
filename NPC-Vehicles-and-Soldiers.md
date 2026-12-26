# NPC Vehicles & Soldiers

The separate NPC Vehicles & Soldiers mod requires Flan's Mod Ultimate and Custom
NPCs. It makes AA guns, mechas, planes and vehicles from loaded content packs
available as Custom NPC models.

The Mob Cloner's **Entities** tab hides the generated Flan NPC
model entries. Ordinary entity types remain available there. Select Flan NPC
models through the NPC model picker; saved NPCs remain available in the cloner's
clone tabs.

## Held-item placement and arm poses

Open **Wolff's Mod → Animations**. **Equipment** keeps the existing animation
switches. **Held items** offers independent main/off-hand XYZ offset and
rotation sliders, with number fields for precise values. Offsets use model
pixels (16 per block); rotations use degrees in the item's local display frame.
These adjustments work for guns, grenades and other 3D-rendered Flan items.
Shield item placement stays fixed. **Reset hand** clears placement for the
selected hand on this tab.

**Arm poses** selects a hand and a condition: **Idle**, **Moving**, **Has a
target**, **Firing / just fired**, or **Using / charging**. The first active
condition wins, in this order: using, firing, target, moving, idle. Each can
keep **Server default**, use a relaxed, aiming or throwing preset, or use
**Custom arm rotations**. Firing hold controls how many ticks after a shot the
firing condition remains active. To make an always-aiming NPC, choose an aim
preset for each condition; to raise a gun only during firing, use Relaxed for
idle, moving and target, and an aim preset for firing.

**Equipment → Gun aim pose** chooses **Server mob setting**,
**Dynamic**, or **Always raised** for this NPC. The default inherits
`entityAimPose`, whose default is Dynamic. An explicit choice overrides the
general setting; per-hand arm rules still apply. Legacy 64×32 skins use the same
weapon poses and striking hand as the ordinary NPC model. So does an NPC wearing
another mob's model, which also carries its items in its hands rather than
wherever that mob's own renderer puts them; a mob whose two arms are one part,
such as a villager, aims with its main hand alone.
Shields keep their required pose even with weapon animations disabled or a
different preset selected. **Only explicit custom XYZ arm rotations override
shield poses.** Each axis has an **Inherit / Set** switch: inherited axes keep
their normal rotation, while Set uses that axis's slider or number field.
Custom angles are relative to the body, as in puppet poses, and also work on
empty arms. Reset hand on this tab clears that hand's arm rules and hold time.

Settings save with the NPC, survive model changes, and synchronize to clients.
They control presentation; item offsets do not move projectile launch points.
Scripts can read and change the same settings through the `flans` global;
see [API: held items and scripts](API#held-items-and-arm-rules-api-021).

## Team factions

Open **Wolff's Mod → Server → Team factions → Create faction from Flan team**.
Search by team name, short name or content pack, select a team, and press Create.
This creates or reuses an ordinary Custom NPCs faction named `Flan Team: <ShortName>`
with the team's colour. Creating it here does not change the edited NPC's faction.

In the model picker's **Flan Soldier** folder, choose a team and class, then press
**Apply faction** to assign that team's faction to this NPC. If necessary, the
button creates the faction first. Classes without a team cannot apply a faction.
Faction assignment is independent of the class loadout, skin and naming controls.

These factions remain visible and editable in **Global → Factions**. The world
saves the team association by faction ID: renaming a faction or editing its colour,
relationships or other settings preserves the association and later applications
keep those edits. Deleting a faction lets a later Create or Apply request recreate
it. These factions are separate from the hidden factions used by Teams-round bots.
Both actions require the NPC wand and Custom NPCs global faction permission;
applying also requires permission to edit the NPC's advanced settings.

The same page lists every Custom NPCs faction except the hidden ones of Teams rounds.
Choose two or more and press **Make neutral**, **Make allies** or **Make enemies** to
relate them to each other. Choose one to edit its joining settings in the row below
the list, the same settings as `/teams faction joining` (see
[NPC factions and skirmishes](NPC-Factions-and-Skirmishes#players)):

- **Joining** cycles between open, friends only (players the faction is friendly to by
  their faction points) and invite only.
- **Penalty** is the faction points a player loses on leaving it or switching to another faction.
- **Cooldown** is the minutes before a player who left may join it again by themselves.
- **Join** / **Leave** puts you in the faction or takes you out, whatever its joining rules
  and without the penalty, as `/teams faction member` does; its tooltip shows the member count.

## Soldier names

The standard NPC **Display → Name** generator selector also
offers **German (21st century)**, **British (21st century)**,
**American (21st century)**, and **Russian (21st century)**, plus 32 historical
lists labeled **(20th century)**. Choose a list,
select male, female or either, and press **Generate**. The existing ten
Custom NPCs generators remain available. The API display menu offers the same
lists. Names are generated on the server through the existing permitted editor
request; choosing a list does not rename other NPCs.

Choose a class in the model picker and open **NPC Name**.
**Class name > Apply** uses the full class name as the NPC's name;
**Class title > Apply** uses it as the title. **Real name > Apply** generates a
name on the server from the selected class/team association using the **Male /
Female** choice. Naming is independent of loadout and skin; choosing a class
alone does not rename the NPC. Unmapped or disabled associations keep the current
name and generator.

Gender and clone behavior are saved per NPC. **Keep when cloned** is the default.
Choose **Regenerate when cloned** to generate a new real name from the clone's
class/team association and selected gender when it is created. This affects clones
made with the cloning tool, commands, scripts and clone spawners. Ordinary world
reloads keep the existing name. Save the NPC to clone storage again after changing
these preferences so future clones inherit them. Titles are retained in either mode.

The server creates `config/wolffsmodnpcs/soldier-names.json` on first startup.
Edit it and restart the server, or reopen the single-player world. Its two objects
map case-insensitive Flan team and class `ShortName` IDs to the existing
name-list IDs:

```json
{
  "teams": { "myTeam": "wolffsmodnpcs:german_20th" },
  "classes": { "myClass": "wolffsmodnpcs:british_20th", "keepName": "" }
}
```

**Classes override teams.** An empty string disables automatic naming, including
team inheritance when used on a class. Name-list IDs use `wolffsmodnpcs:` followed
by the bundled list ID, for example `german`, `british`, `american`, `russian`, or
`german_20th`, `british_20th`, `soviet_20th`, `japanese_20th`. The source
`names/README.md` and JSON filenames enumerate the lists. Existing config files
replace the defaults and are never overwritten; malformed JSON or unknown list
IDs disable automatic naming and log an error. IDs for absent packs are harmless.

Provided defaults cover the official WWII, Warfare 44 and Wolff Germany national
teams, plus official modern KSK, Marines, SAS, Spetsnaz and SWAT teams.
Republic clone classes have CT/CC/ARC designation generators. ARC mixes retained
CT, ARC, Alpha (A-/Alpha-, 1–100) and Null (N-/Null-, 1–12) conventions.
Separate Alpha, Null, RC, CL and CS choices are also available. Rex and Cody
classes use fixed Captain Rex and Commander Cody names by default; their associations
can instead select generic CT/CC generators. Serial generation does not guarantee
global uniqueness, and ranks do not automatically rename existing NPCs.
The Imperial team uses TK (including shadow troopers), with optional TD, TS, TB,
RS and TX lists. TX is labeled as a fan-costuming convention. The optional
Legends TK list generates 1–10 digits; ordinary Imperial lists use 3–4 digits.
Separatist teams use mixed B1 identifiers, with commander B1/OOM overrides and
an invented Droideka serial option for droideka classes. Optional B2, BX, tactical
and MagnaGuard generators are also available. Proposed formats are labeled invented;
model series and individual serials remain distinct.
Both Wolff Rome teams use `customnpcs:roman`, the original Custom NPCs Latin/Roman
generator. It follows the configured association gender and retains its normal slot-0 save
format; these are built-in Markov-generated names, not a curated historical pool.
Other classes without a suitable bundled list remain unmapped. Existing configs
are preserved: merge new entries from the bundled defaults when upgrading.

These lists combine real given names and surnames rather than inventing
words. The century suffix identifies the intended setting, not the soldier's
birth century. The historical pools focus on generations serving during the
world wars, approximately 1914–1945, including people born in the late nineteenth
century. They are separate curated pools, not relabeled copies of the modern
given-name lists. Their weights are illustrative rather than measured army demographics.

The **(20th century)** choices are German, British, American, Russian, Canadian,
Italian, French, Dutch, Chinese, Polish, Hungarian, Finnish, Romanian, Jewish,
Estonian, Latvian, Croatian, Spanish, Serbian, Bulgarian, Swedish, Greek,
Ukrainian, Czech, Slovak, Lithuanian, Norwegian, Danish, Belgian, Portuguese,
Soviet and Japanese.

British combines English, Scottish and Welsh; Canadian combines English and
French Canadian; Belgian combines Flemish/Dutch and Francophone pools; Jewish
combines Ashkenazi and Sephardi. Each is one selector, with matching components
chosen within its internal groups. Russian contains Russian names only. Soviet
includes the same historical Russian pool plus other Soviet naming traditions
and emphasizes WWII.

Hungarian, Chinese and Japanese names put the surname first. Non-Latin names use
Latin transliteration; Chinese uses Pinyin. Languages with gendered surnames
provide feminine forms. These are short display names: patronymics and Iberian
second surnames are not generated. Period selection and linguistic assumptions
are documented in the source `names/HISTORICAL.md`, alongside archive references.

Selections survive saving, cloning and editor synchronization. Existing NPCs keep
their original generator until changed. Existing modern selections also retain
their IDs. The module bundles its JSON
data in the NPC mod; it does not yet load datapack lists. See the source
`src/npcs/resources/data/wolffsmodnpcs/names/README.md` for the data format and scope.

## NPC editor tab

The NPC editor includes a `Wolff's Mod` tab with per-NPC ranged
weapon options. Switching to it saves
the previous editor page in the same way as the standard tabs. The standard
tabs, Delete and Close remain available. If the tab labels fill the top row,
the new tab appears on a separate row above it.

The tab opens on an overview whose title names what is being edited: a
**Standard NPC**, or a **Flan AA gun**, **Flan vehicle**, **Flan plane** or
**Flan mecha** followed by the model's name. The kind follows the entity model
chosen under **Display** (see [Choosing a model](#choosing-a-model)); a ship is a
Flan vehicle, or a Flan plane for a legacy plane-based ship.

The overview lists only the pages meant for that kind of NPC, under up to five
headings. **Show all (N)** in the title row also lists the N hidden pages, greyed,
and **Fewer pages** hides them again; the choice lasts until the game closes. A
hidden page is never lost: a page holding a setting changed from its default is
listed anyway, and a page or tab button shows how many of its settings are
changed, for example `Aiming •2`. Hovering a switch, number or choice shows its
default value, in gold while the setting differs from it.

| Page | Standard NPC | AA gun | Vehicle | Plane | Mecha |
| --- | :---: | :---: | :---: | :---: | :---: |
| **Flan model**: Inherit from model, Model display | | ✓ | ✓ | ✓ | ✓ |
| **Flan model**: Crew | | | ✓ | ✓ | ✓ |
| **Combat**: Equipment | ✓ | | | | |
| **Combat**: Projectiles, Detection & ranges, Aiming, Damage | ✓ | ✓ | ✓ | ✓ | ✓ |
| **Combat**: Model weapons, Model armour | | ✓ | ✓ | ✓ | ✓ |
| **Combat**: Part hitboxes | | | ✓ | ✓ | ✓ |
| **Behaviour**: Tactics, Pathfinding, Movement | ✓ | ✓ | ✓ | ✓ | ✓ |
| **Behaviour**: Vehicle handling | | | ✓ | | |
| **Behaviour**: Boarding & piloting | ✓ | | | | |
| **Look & sound**: Animations | ✓ | | | | |
| **Look & sound**: Effects, Sounds | ✓ | ✓ | ✓ | ✓ | ✓ |
| **Advanced**: Target search, Activity, Effective values, Live state, Debug overlays | ✓ | ✓ | ✓ | ✓ | ✓ |

**Flan model**

- **Inherit from model**: model properties and model weapon statistics, with the **Model properties** page
- **Model display**: animation, doors, gear, wings, engine, rider seat and culling by model size
- **Crew**: individual seat selections on **Seats**, and shared crew rules on **Behaviour**

**Combat**

- **Equipment**: equipped weapons/armor and dual wield, with the **Main hand properties**, **Off hand properties** and **Armor properties** pages
- **Projectiles**: Flan bullets and grenades from the projectile slot, and native throwables, for any NPC
- **Model weapons**: weapon banks, barrels, reload cycle, driver and manned guns on **Operation**; muzzle positions and eyes at the gun on **Muzzles**
- **Detection & ranges**: aggro and firing range beyond the editor limit, firing range from the weapon held, sight through transparent blocks and target retention
- **Aiming**: leading, motion tracking, gravity compensation and alignment on **Target tracking**; traverse, elevation, gun locking, seat-gun tracking and hull assistance on **Gun movement**
- **Damage**: invulnerability, Flan damage types, limb hitboxes, knockback and the minimum hit of each kind of damage
- **Model armour**: whether a Flan model takes damage the way its type does, and the armour of that type
- **Part hitboxes**: which parts can be hit, their health and effects, and repairs, with the **Edit part hitboxes** page in the title row

**Behaviour**

- **Tactics**: how an NPC that fights at range moves while it fights, how close it gets, where it takes cover, how it answers fire it cannot reach, and what a soldier does for its allies
- **Pathfinding**: path search range, detour margin and pursuit interval; optional return-home teleport recovery
- **Movement**: terrain profile, wade and water depth, land and water speed, submarine depth, and flight type, attack altitude and plane speed
- **Vehicle handling**: how a ground vehicle accelerates, brakes, steers, corners, reverses and keeps its distance
- **Boarding & piloting**: whether a standard NPC gets into Flan's vehicles, mechas and aircraft nearby and drives or flies them, and how far it
  looks for one (see [Driving Flan's driveables](#driving-flans-driveables))

**Look & sound**

- **Animations**: weapon and armor animations, gun shot, reload and melee animations
- **Effects**: hurt flash, death rotation, hide killed body, shooting particles and muzzle flash models
- **Sounds**: an **Effective sounds** overview, Flan weapon sound switches on **Weapon**, and idle and movement
  sounds on **Idle & movement**: engine controls for a vehicle or plane, model idle/step sounds for any other NPC

**Advanced**

- **Target search**: target-search cadence, with the per-distance intervals on **Search bands**
- **Activity**: staying active far from any player, and resting while none is near
- **Effective values** and **Live state**: what the server makes of this NPC, refreshed every second (see
  [Diagnosis pages](#diagnosis-pages))
- **Debug overlays**: movement, aim and part hitbox debug, and the client benchmark

The title row also opens two pages:

- **Essentials**: the settings most NPCs of the edited kind need, with buttons to the full pages they come from. A
  standard NPC gets equipped weapons and armor, ammunition use, weapon switching, aggro and firing range, and sight; a
  model gets model properties, model weapon statistics and the ranges, plus part hitboxes, drive preset and terrain for
  a vehicle, part hitboxes, flight type and attack altitude for a plane, part hitboxes, gradual aiming and terrain for
  a mecha, and alternating barrels, gradual aiming and firing only when aligned for an AA gun. Each is the same
  setting as on its full page. **Back** from a page opened here returns to Essentials.
- **Mod features**: a single **Wolff's Mod features** switch over everything this mod adds to the NPC. Set to No, the
  NPC is held to what Custom NPCs alone does: no Flan weapons, ammunition, armour, animations, sounds, tactics, vehicle
  behaviour or part hitboxes, and none of this mod's AI. Every other switch and value of the tab then reads as off and
  goes grey, but keeps the value it was given and acts again the moment the switch is set back to Yes. The model the NPC
  wears is a Custom NPCs setting and stays. Useful for a shopkeeper, a decoration or a quest giver that merely carries a
  Flan item, and for isolating this mod while testing an NPC's behaviour.
- **Server**: target-search intervals for every NPC and handing them to every NPC, the ranges of new NPCs and applying
  them to every NPC, the ranges every AA gun, vehicle, plane and mecha model lends the NPC wearing it (128 blocks by
  default), limits that keep many NPCs from overloading the server, health and ammunition rules for every NPC, the NPC
  census, profiling and benchmarks (see [Server page and benchmarks](#server-page-and-benchmarks))

Hover a page for what it holds. A page that holds more than fits shows named
tabs below its title, and the title is the path to the page, for example
`Flan model > Inherit from model > Model properties`. Tabs meant for another kind
of NPC, such as **Part hitboxes** on a standard NPC, are hidden in the same way as
pages.

A setting that depends on another one on the same tab is indented below it. A
setting that does nothing for this NPC keeps its control, so it can still be set
ahead of time, but its label is grey and its tooltip starts with why: it is only
for other kinds of NPC, or a setting it depends on is off or set to another
choice, named with the page and tab that hold it. For example, **Part health**
does nothing while **Part hitboxes** is No, and **Fire through blocks** only acts
while **Sight** lets the NPC see and fire through transparent blocks.
See [Vehicle simulation](#vehicle-simulation) and
[Behaviour and senses](#behaviour-and-senses) for the simulation pages.

**Wolff's Mod → Effects → Blood Effects** allows temporary ground blood
splatters on death and hits dealing more than 40 HP after armour and absorption.
The **Player** and **Human NPC** presets enable it; other presets disable it.
Generated soldier bots also enable it, while clone bots keep their saved setting.
The server's default-on Teams **Rules → Combat → Blood Effects** switch
(`/teams bloodEffects true|false`) gates effects for both players and NPCs.
Splatters use six texture variants and last for the client `bloodSplatterSeconds`
setting (35 seconds by default), overridden by a positive Teams `bloodLife` rule during rounds.
They disappear when the supporting block changes. They are client visuals and are not saved with
the world. Heavy-hit bursts are suppressed while riding.

**Effects → Death** offers **Keep corpse** and **Corpse time** (60 seconds by default,
`0` until removed). These keep the body of an NPC that does not respawn after its death
animation, in its fallen pose without the red hurt tint. Hidden bodies and vehicle wrecks
keep their separate rules. Teams bots follow the server's **Keep corpses** and **Corpse time**
rules instead; keeping corpses is off by default there.

Use **Back** to return to the containing interface. All presentation controls
remain inside the Wolff's Mod tab.

## Equipped armor and weapons

The **Wolff's Mod** tab enables **Use equipped armor**, **Use equipped weapons**,
**Armor animations** and **Weapon animations** by default. These four switches are
independent. Existing saves with missing switches receive those defaults.

Equipment is authoritative. The NPC executes item attacks and the native armor
damage pipeline; editor readouts are display only and never become copied combat
settings. Saved NPC fields remain intact. Disabling an equipment switch exposes
the saved NPC behavior again, and
[Main hand, Off hand and Armor properties](#main-hand-off-hand-and-armor-properties) lets the NPC keep its
own value for single statistics while the switch stays on. Equipped weapons take
precedence over model weapon inheritance; model health, movement and other
unrelated properties still apply.

Equip armor in the four armor slots. Vanilla and modded equipment contributes
its slot attribute modifiers, armor points, toughness, knockback resistance,
enchantment protection and durability. Flan armor also contributes its defined
normal/bullet defense, movement and jump modifiers, fall protection, water
breathing, fire protection, water walking and other native equipment effects.
The Custom NPCs linear resistance multipliers are bypassed while armor authority
is enabled, including when the armor slots are empty, for every kind of hit whose
protection the NPC inherits. The resistance menu shows those as read-only
protection previews at **ten incoming HP**; actual reduction varies with hit
strength, damage tags, toughness and enchantments. Flan bullet defense is
resolved separately by the native shootable damage path, while projectile
protection is inherited. Defined fire, water and fall protections also show
read-only values in Stats.

Flan armor defined with `Invisible true` hides the NPC's body
while **Use equipped armor** is on: the skin and Custom NPCs body parts are not
drawn, and the armor and held items stay visible. This is visual only; other
mobs and NPCs detect the NPC as before. The model picker's class preview shows
the same when the class or team armor is invisible.

The weapons in hand supply the attack. A ranged weapon in the main hand comes
first. With none there, a Flan gun in the off hand is fired as the NPC's weapon,
whether or not **Ranged dual wield** is on, while the main hand keeps a melee weapon or
shield; as for players, a two-handed gun does not fire while the other hand is
full. By default, melee swings the main-hand item, and an empty main hand strikes with
the NPC's own melee stats. Melee weapons use all three item
attribute operations against vanilla combat bases, their attack speed and reach
modifiers, enchantment damage/knockback/fire aspect, post-hit hooks and durability.
With **Use equipped weapons**, a Flan weapon's `MeleeSpeed` supplies the melee
attack speed: the delay is rounded up from `20 / MeleeSpeed` ticks (for example,
a gladius at `1.6` uses 13 ticks, a spear at `1.0` uses 20 ticks). An authored
`MeleeTime` is a minimum delay: a custom animation cannot shorten the weapon's recovery.
An effective melee delay below 10 ticks follows Custom NPCs' rapid-hit
policy, so the victim's usual hurt-immunity window does not discard those fast strikes.
This uses the weapon's delay or the NPC's own delay when that statistic is **Custom**.
A cancelled or rejected item strike keeps the victim's previous immunity.
For ordinary Flan melee weapons, `MeleeRange` supplies reach in blocks (default `3.0`).
**Main hand properties** can import this reach into the NPC melee range, and **Use equipped weapons**
uses it directly. Custom melee damage paths keep their authored geometry.
Custom NPCs' configured melee damage and potion effects do not drive these attacks,
unless the statistic is switched to **Custom** in **Main hand properties**.

**Equipment > Melee dual wield** (default No) lets the NPC
alternate melee weapons between hands. Each attempt uses one weapon's damage,
reach, recovery, enchantments, hit effects and durability, and swings that hand.
There is one shared AI cooldown: a sword with 13 ticks of recovery waits those
13 ticks before the other weapon can strike, then that weapon's own recovery
applies. Adding a second weapon grants no extra attack channel and combines no
statistics. A cancelled or rejected strike still consumes its turn and recovery.
Fast-to-slow combinations keep the fast weapon's recovery without losing the
following hit to the victim's usual hurt-immunity window.

Empty hands, shields and non-weapons do not take a turn. One usable weapon attacks
alone, including an off-hand-only weapon; without either, the NPC falls back to
its own melee attack. Tools with attack damage and Flan guns with melee damage
can take part. This option requires **Use equipped weapons** and is independent
of **Ranged dual wield**. The **Main hand properties > Melee** Inherit/Custom
choices apply to both hands: Inherit uses the striking weapon, while Custom uses
the NPC's shared value. That page compares both weapon readouts; Copy/Import
still copies the main hand. The original Custom NPCs melee page previews the
main weapon, or the off-hand weapon when it is the only usable one.

Shields in either hand use native blocking and wear; weapons honoring Forge's
shield-disable hook can disable an NPC's raised shield. Held Flan shields use
their defined front-facing block chance, maximum blockable hit strength and
damage absorption, including against Flan rounds.

With **Use equipped weapons**, an NPC with a ranged weapon in hand fights at
range even with an empty **Projectile** slot. With **Rush** or **None** as its
**AI > Tactical variant**, it closes in until its target is within firing range
and in sight, then stands to fire; within melee range it switches to melee. The
other tactical variants apply to it as to any ranged NPC, and it
keeps aiming and firing while it moves: **Dodge** side-steps once it has fired,
**Surround** circles at its firing range, **Hit & Run** falls back after firing,
**Ambush** waits in cover until the target comes within its distance, and
**Stalk** hides while watched and closes in while not. A
[tactic](#tactics) of the mod's own can replace the tactical variant. A
melee weapon in hand always fights in melee, whatever the **Projectile** slot holds.

Flan guns fire their **loaded magazines**, consuming rounds and preserving
attachments, mixed-belt position, native hitscan/projectile selection, recoil,
drop-on-shoot and consume-on-use behavior. Automatic weapons retain fractional
cadence, including multiple rounds per tick, and miniguns spin up before firing.
Authored muzzle flashes, suppressed/last-round/distant firing sounds and reload
sounds follow the item. The **Projectile** slot supplies spare compatible
magazines after the gun's reload delay; spent magazines honor drop-on-reload.
A dry gun cannot synthesize
free ammunition. Throwable Flan guns and tridents create their real weapon
entities. Flan throwable consumption follows **Use up ammunition**; tridents
remove the thrown stack from the hand. Bows use the Projectile
slot's arrow item, including custom arrow creation, power/punch/flame/infinity;
crossbows retain charged ammunition, arrow/firework velocity, piercing, multishot and durability. Snowballs,
eggs, ender pearls, splash/lingering potions and held Flan grenades launch their
native entities. Vanilla throwables consume the held item; Flan grenades follow
**Use up ammunition**. Riptide tridents are not thrown.

**Ranged dual wield** (default Yes) also fires a second Flan gun held in
the off hand. It keeps its own cadence, spin-up and reload, reloads from the
Projectile slot, and starts half a beat behind the main hand so two guns
alternate. The handling rules are those of players: a two-handed gun does not
fire while the other hand is full. With No, an off-hand gun beside a ranged
main-hand weapon stays silent and the off hand is only used for shields. An
off-hand gun with no ranged weapon in the main hand is always fired, as described
above. Throwable Flan weapons and non-Flan items fire from the main hand only.

Held Flan guns also play their own model animations, each with
its own switch under **Animations**, all default Yes:

- **Gun shot animation**: slide or pump, hammer, casing and muzzle flash model on each shot.
- **Gun reload animation**: the reload animation, for as long as the reload lasts.
- **Gun melee animation**: the melee animation when the NPC strikes with the gun.

**Flan melee sounds**, under **Sounds > Weapon**, plays the gun's melee sound. These
apply to equipped weapons and, when **Use equipped weapons** is off, to a Flan gun
the NPC merely holds: it animates on each projectile-slot shot, and the pause after
each Custom NPCs burst counts as its reload. Arm poses stay governed by
**Weapon animations**.

The existing NPC target selection and ranged distance still control whom the
NPC engages. Native ranged equipment adds charge, reload and firing timing rather
than using NPC burst or projectile-effect settings. Compatible subclasses of
vanilla equipment use their native hooks. Modded ranged items whose use requires
a player-specific controller can implement the NPC module's `NpcWeaponAdapter`;
arbitrary player-only weapon controllers are not automatically emulated.

Enforced melee, ranged, projectile and armor controls are grey and read-only with
source tooltips; a statistic the NPC keeps its own value for stays editable. Weapon damage previews use a generic target and loaded ammunition;
actual impacts can vary by target or belt round. Values without a reliable scalar
equivalent show **Item behavior**. Conditional enchantment
damage, knockback and armor protection may also show **Item behavior**, because their
effects require the actual server target and damage source. Turning animations off preserves protection,
attacks and equipment rendering: armor uses its resting pose, and added weapon
aiming, charging and blocking poses are suppressed.

The reusable Flan inspection/action API is documented on [API](API).

## Inherit the selected model's properties

**Wolff's Mod > Inherit from model > Use model properties** is enabled by default, including for older
NPC saves. When an AA gun, mecha, plane or vehicle model is selected, it reads the
corresponding loaded content type and applies the properties with meaningful
Custom NPCs equivalents. Changing model, weapon bank or the switches updates the
inheritance. Other living entity models also supply their maximum
health, including vanilla mobs and mobs from other mods. Select the entity model
under **Display**, then use **Wolff's Mod > Inherit from model > Model properties >
General > Health** to choose **Inherit**, **Custom**, or **Import**. Fractional
maximum health rounds up, respecting the NPC's maximum-health attribute limit.
These models supply health only; the NPC keeps its other statistics. The default
humanoid appearance without a selected entity model has no inherited properties.

| Type property | Custom NPCs control |
| --- | --- |
| AA health; driveable total HP, including resolved health scaling | Stats > Health |
| Any AA gun, vehicle, plane or mecha model: the server's **Aggro range, Flan's models** and **Firing range, Flan's models** (128 blocks by default; **Server > Ranges of new NPCs**) | Stats > Aggro range and Ranged properties > Range |
| Selected weapon bank's damage, spread and velocity | Projectile properties > Strength/Speed; Ranged properties > Accuracy |
| Velocity the round leaves the selected bank at: the Flan ammunition the NPC carries and the model can fire, else the model's default ammunition, else the weapon's own (an AA gun's is the Flan default, 3 blocks/tick) | Projectile properties > Speed, when the bank has one weapon |
| AA gun model | AI > Movement > Walking speed 0 |
| AA gun, vehicle or plane model | Melee properties > Strength 0; the NPC never fights in melee |
| Mecha model | Strength 0 without a sword addon. A tool-slot addon with `ToolType Sword` supplies Strength `max(1, 6 × Speed)`, Speed `max(4, ceil(10 / max(0.1, Speed)))` ticks, and Range `clamp(tool Reach × mecha Reach, 1, 32)` blocks. The sword with the greatest reach, then damage per tick and damage, is mounted on the right arm; inventory order breaks ties; individual Custom overrides remain available |
| Selected bank's ShootDelay/RoundsPerMin, with mounted-gun timing resolution | Ranged properties > Minimum delay, Maximum delay and Burst delay |
| Reload cycle (the Flan ammunition the NPC carries, else the model's default ammunition): reload time and magazine | Ranged properties > Minimum and Maximum delay show the reload time, Burst count the triggers per magazine |
| Native Flan attack trigger | Ranged properties > Burst count and Shot count are one; Flan supplies the actual barrels and pellets |
| Ordinary item projectile pellet count | Ranged properties > Shot count, when the selected bank has one common value |
| Any AA gun, vehicle, plane or mecha model | Stats > Can drown No, Potion immune Yes, Cobweb affected No, Health regen 0, Combat regen 0 (Model properties > Survival) |
| Driveable FallDamageFactor; mecha TakeFallDamage/FallDamageMultiplier | Stats > No fall damage |
| Mecha MoveSpeed or resolved real maximum speed | AI > Movement > Walking speed, with a unit-speed engine and no addons |
| Mecha Reach | Multiplies a sword addon's Reach for Melee properties > Range; bare mechas have no inherited melee reach |
| Driveable IdleSound | Advanced > Sounds > Idle (mechas; vehicle/plane audio uses Sounds > Idle & movement) |
| Driveable EngineSound; mecha StompSound | Advanced > Sounds > Step (vehicle/plane engines use Sounds > Idle & movement) |
| Selected bank or mounted gun firing sound | Ranged properties > Firing sound |
| Vehicle or plane engine idle and movement sounds | Model properties > Sounds > Engine idle sound and Engine movement sound, the same settings as Sounds > Idle & movement: Inherit plays the model's engine, Custom the NPC's own, for both rows at once |
| Ground vehicle top and reverse speed, engine power, mass, brakes and throttle response | Model properties > Driving > Top speed, Reverse speed, Acceleration, Braking and Coasting, the same settings as Movement > Land speed and Vehicle handling; Mass and Engine power are read-only readouts |
| Ground vehicle `Tank` flag, turn rate and turning radius; driver seat traverse and elevation speeds | Model properties > Turning > Vehicle type, Hull turn, Turn radius, Traverse and Elevation, the same settings as Driving and Aiming > Gun movement; an AA gun, plane or mecha shows only Traverse and Elevation |

The main Stats menu keeps its standard labels without an added
read-only notice banner. Inherited values and their source tooltips remain visible.

Mapped controls display the converted type values in grey, read-only form. Hover
them for the controlling option. Distinct native mount values are shown with
` / ` separators. Weapon readouts are type defaults before ammunition,
attachments and firing stance modify the shot, rather than a prediction of damage
to a particular target. Empty sounds and missing velocity declarations keep NPC
fallbacks available. **Model weapon stats** and **Flan firing sounds** still gate
their corresponding inherited fields. **Model idle and step sounds** separately gates idle/step inheritance.

Everything on the **Inherit from model** page reads the selected model. While **Use
model properties** is No, the page shows only that switch: **Model weapon stats**
and the **Model properties** button are hidden, since nothing is inherited.
**Model weapon stats** (formerly *Flan weapon stats*; saved choices carry over)
fires the model's mounted guns, AA barrels or vehicle banks with their own damage,
spread, speed and pellet count. It never reads a held gun: without a model, or
while the model is not inherited, a gun the NPC merely holds lends its shot only
its sound and animations. A held gun's statistics are governed under
**Equipment**.

Values are converted to Custom NPCs units and limits: accuracy is derived from
spread, projectile speed is ten times blocks/tick, and walking speed is twenty
times blocks/tick. Integer values are rounded up. Health respects the live maximum
health attribute's bound (normally 1024 HP). The native firing loop carries
fractional intervals between shots but can fire at most once per game tick.
Magazine capacity and reload time become burst settings while **Reload cycle** is
enabled; see
[Reload cycle](#reload-cycle). Ammunition remains a reusable template
either way: the projectile slot is never consumed.

### Inherit, keep or import each property

Model inheritance is enabled by default. Applying a preset keeps each property's
**Inherit / Custom** choice: the selected model still supplies inherited values,
while Custom uses the preset's value. Undo restores the previous value and mode.
Vehicle presets allow fall and landing damage, matching Flan vehicle behavior.

**Wolff's Mod > Inherit from model > Model properties** lists every value the selected
model offers, in four tabs (**General**, **Weapon**, **Timing**, **Sounds**). A
content-pack model adds **Turning** (traverse and elevation speed,
plus vehicle type, hull turn rate and turn radius for a ground vehicle), and a ground
vehicle also **Driving** (top speed, reverse speed, acceleration, braking, coasting,
mass and engine power). Their rows edit the same values as the Travel and Aiming
pages, where Inherit is the stored 0; Import copies the model's effective value into
a custom one, and Mass and Engine power are read-only. Each
row shows the value the NPC uses and one or two buttons:

- **Inherit / Custom**. Inherit follows the model: the row shows the model's
  converted value in green, read-only here and in the standard editor. Custom uses
  the NPC's own saved value, which becomes editable: the row turns
  into an editable field (a **Yes/No** button for a switch) that edits the same
  field as the standard editor, for example **Health** in **Stats**. Switching to
  Custom keeps the value the NPC had saved.
- **Import**, shown only on Custom. Copies the model's value into the NPC's own
  value at once, replacing the value shown. Use it to start from a tank's
  statistics and then adjust its damage, accuracy, delay or sound for one NPC.
  **Import all** copies every value the model offers on the tab and switches them
  to Custom; **Inherit all**, beside it, switches them all back to Inherit. The
  NPC keeps its own values saved for later. Where the page path does not fit
  beside these buttons, its outer parts are shortened to `...`.
- **Select**, on the **Firing sound**, **Idle sound** and **Step sound** rows (and
  the firing-sound rows of the main- and off-hand properties pages). Opens the
  sound picker; the chosen sound becomes the NPC's own value and the row switches
  to Custom. Typing a sound into the field still works.

Custom values drive the NPC's native Flan attacks too, not only Custom NPCs' own
projectiles:

- **Burst delay**, **Burst count** and **Minimum/Maximum delay** each replace
  that part of the firing rhythm: the interval between triggers, the triggers per
  burst, and the pause after a burst. A model without a reload cycle fires
  steadily, yet can be given bursts and pauses this way.
- **Projectile damage**, **Accuracy** and **Projectile speed** replace the model
  weapon's value for the shot; the rest still comes from the weapon. Ammunition
  that sets its own damage or velocity, such as kinetic rounds, keeps doing so,
  and those fields stay read-only.
- **Shot count** sets how many times the weapon fires per trigger.
- **Firing sound** plays the NPC's own sound instead of the weapon's.

A property the model does not offer cannot be switched; its row shows the NPC's
own value, editable. Where the model's mounts differ in damage, accuracy, speed or
firing sound, each fires with its own value: the row lists them, for example
`12 / 24`, and counts as inherited. Custom makes every mount fire with the NPC's
own value instead; there is no single value to import. Edits and imports apply to the editor's copy of the NPC at
once and are sent to the server with the rest of the tab when you leave it. Modes
are saved with the NPC, clones and presets on both maintained versions.

### Ammunition use and weapon switching

By default an NPC's ammunition is infinite: an equipped Flan gun reloads from a
copy of the item in the **Projectile** slot, which is never used up. When that
slot is empty or holds something the gun does not take, the gun reloads with its
default ammunition instead. A gun with neither does not play a reload.

**Wolff's Mod > Equipment > Use up ammunition** (default No) makes equipped Flan
guns reload from the real items instead, and makes native Flan throwable guns
and grenades consume one item per successful throw. The
server's **Ammunition use** rule can override this switch for every NPC (see
[Server page and benchmarks](#server-page-and-benchmarks)):

- A reload takes one magazine from the Projectile slot for each empty magazine
  slot of the gun.
- When the Projectile slot is empty, or holds something the gun does not take,
  the next ammunition the gun takes is moved there from the NPC's inventory
  slots, the nine slots Custom NPCs lists as its drops. Whatever the slot held
  moves to the inventory slot the ammunition came from.
- A gun in the off hand reloads from the same supply.
- An NPC with nothing left to reload with does not play a reload.
- Empty main-hand slots take the first usable Flan gun or throwable in inventory
  order. A gun must already be loaded or have compatible ammunition in the
  Projectile slot or inventory; deployable guns are skipped.
- Empty Projectile slots take ammunition for the held gun first, then the first
  Flan throwable gun or enabled grenade. A held melee weapon and off-hand item
  stay in place while that supply is replenished.
- Replenishment moves the actual inventory entry, including its count, item data
  and attachments, out of its old slot. It also clears that inventory slot's drop
  chance. Occupied equipment slots are preserved.

These empty-slot checks run after successful item attacks and before combat on
the server's equipment tick, so newly added inventory supplies can fill an already empty slot.
They do not rebuild the item AI or reset a throwable's cooldown. Empty-slot
replenishment is independent of **When out of ammunition**, which governs
replacing a gun that is still equipped but has run dry.

With consumption off, native Flan throwable guns and grenades retain their source
stack and no inventory items are moved to replenish slots. An infinite thrown
weapon cannot be picked up in survival, as with a creative player's throw.

Ammunition that is used up is gone: it is not restored when the NPC respawns, and
it is no longer dropped. Gun reloads and the empty-slot refills above need **Use
equipped weapons** on. The setting, which **Projectiles > Use up ammunition**
mirrors, also covers what an NPC without a Flan model fires or throws itself:
grenades, throwable Flan guns and native throwables use one item per successful
throw from whichever slot they came, and a Flan round fired from the Projectile
slot without a gun uses one round per trigger. A Projectile slot used up this way
takes the next stack of the same item from the inventory. Model weapons of
vehicle NPCs stay infinite.

While **Use up ammunition** is on, the page also shows **When out of
ammunition**, which decides what happens once the main-hand gun has no
ammunition left in the Projectile and inventory slots:

| Value | Behaviour |
| --- | --- |
| Guns and melee (default) | Take the first usable gun or Flan throwable in inventory order; a gun needs loaded rounds or available compatible ammunition, and deployable guns are skipped. Once none is usable, take a melee weapon. |
| Melee only | Take a melee weapon. |
| None | Keep the empty gun. |

The melee weapon taken is the inventory item with the highest melee damage; an
item that hits no harder than an empty hand does not count. The gun put away
takes the inventory slot of the weapon taken. Only the main hand switches: an
off-hand gun that runs dry stays where it is. The NPC does not switch back by
itself when ammunition is added later.

### Main hand, off hand and armor properties

**Wolff's Mod > Equipment** opens three pages that work like
[Model properties](#inherit-keep-or-import-each-property),
for the NPC's equipment instead of its model: **Main hand properties**, with the
**Melee**, **Ranged**, **Firing** and **Projectile** tabs; **Off hand properties**,
with the **Gun** and **Shield** tabs; and **Armor properties**, with the **Armor**
and **Armor effects** tabs. They replace the former **Equipment import**
page on both maintained versions. Each row shows the value the NPC uses and
one or two buttons:

- **Inherit / Custom**. Inherit takes the statistic from the slot while its **Use
  equipped** switch is on: the row shows the slot's value in green, read-only here
  and in the standard editor. Custom uses the NPC's own saved value, which the row
  edits together with the standard editor, while the rest still comes from the
  equipment. Rows marked **Item** cannot be kept: the item always decides them
  while the switch is on.
- **Import**, shown only on Custom and on **Item** rows. Copies the slot's value
  into the NPC's own value at once (an **Item** row copies it for when the switch
  is off). **Import all** copies every value the slots offer on the tab and switches
  them to Custom; **Inherit all** switches them all back to Inherit.

| Tab | Statistic | Read from | Custom uses |
| --- | --- | --- | --- |
| Melee | Melee damage, reach, attack delay, knockback | Main-hand item, with enchantments | Melee strength, range, speed, knockback |
| Melee | Melee effect | The item's hit effects: Fire Aspect, other enchantments, item hit hooks | The NPC's melee effect, a potion effect or fire |
| Ranged | Damage, accuracy, projectile speed | The main hand's ranged weapon, or a Flan throwable in the projectile slot | Projectile strength, accuracy, speed |
| Ranged | Shot count | Pellets of the Flan gun and its ammunition | Shot count, 1 to 10 |
| Firing | Firing sound | The Flan gun's shooting sound | The NPC's firing sound |
| Firing | Delay, burst count, burst delay (**Item**) | A Flan gun's reload, magazine and shot delay as a Custom NPCs burst; the shot delay and draw time of other items | - |
| Firing | Entity hit sound, block hit sound (**Item**) | The ammunition's hit sounds, the struck block's material, or the vanilla arrow and trident sounds | - |
| Projectile | Gravity, explosion (**Item**) | Whether the round drops; its explosion radius, imported as the nearest Custom NPCs size | - |
| Projectile | Knockback, hitbox size (**Item**, shown only) | Share of vanilla knockback kept; hitbox width in blocks | - |
| Off hand: Gun | Damage, accuracy, projectile speed, shot count, firing sound | The off-hand Flan gun, while it fires | The NPC's ranged values, shared with the main hand |
| Off hand: Gun | Shot delay, reload time (**Item**, shown only) | The off-hand gun's own cadence | - |
| Off hand: Shield | Shield, damage absorbed, block chance, strongest blocked hit (**Item**, shown only) | A vanilla shield raised to block, or a Flan shield's absorption, block chance and blockable melee damage | - |
| Armor | Projectile, melee, explosion protection | Armor points, toughness, enchantments, Flan armor and bullet defense | The matching resistance |
| Armor | Knockback resistance | Armor knockback-resistance attribute | Knockback resistance |
| Armor effects | Fire immunity, water breathing, fall protection | Worn Flan armor that grants them | Fire immune, Can drown, No fall damage |

Each hand chooses for itself which ranged statistics it inherits, but there is
only one set of Custom NPCs ranged values: a main-hand and an off-hand gun kept as
Custom both fire with it, and importing from the off-hand gun writes into it. The
off-hand gun only counts while it fires, beside a ranged main-hand weapon with
**Ranged dual wield** or on its own. A shield works the same in either hand; the page
reads the off hand. Custom ranged values apply to equipped Flan guns, which fire
with them in place of their own, and also to bows (damage, accuracy, speed), crossbows and thrown
items (accuracy, speed). Ammunition still modifies them as it would the gun's own:
damage and spread multipliers apply, and a round that declares its muzzle
velocity keeps it. Grenades and throwable guns always use their own statistics,
and shot count applies to Flan guns only. Damage of no resisted kind, such as
fire or magic, is reduced by armor whenever **Use equipped armor** is on.

While the switch is off, or the slot is empty, the NPC uses its own values and
every row edits them. Resistances are edited as the share of a hit absorbed, from
`-100`% to `100`%, as the Custom NPCs sliders show them. A field the NPC shares
with an inherited model property (damage, accuracy, speed, shot count, firing
sound, melee reach, Can drown, No fall damage) stays read-only while the model
supplies it. The melee effect is several fields at once; edit the NPC's own in
**Stats > Melee properties**. Hover a value for where it comes from. Projectile
knockback and hitbox size cannot be imported: Custom NPCs counts them as punch
levels and render size, and a material block hit sound has no single name to
copy. Edits and imports
apply to the editor's copy of the NPC at once and are sent with the rest of the
tab when you leave it. Modes are saved with the NPC, clones and presets; an NPC
saved with the former page keeps inheriting everything, and a pending former
import copies every statistic of its kind.

A Flan gun's magazine becomes one burst and its reload time the delay. A gun that
fires slower than the editor's longest burst delay (30 ticks), or holds a single
round, fires one shot per cycle instead. Armor protection is nonlinear, so the
resistances are measured on a ten-HP hit. An armor effect imports as Yes or No,
whichever the armor grants. Nothing is imported from an empty hand or without
armor. Applying a soldier class loadout copies every statistic of the new
equipment without changing any mode.

The original NPC fields remain its saved defaults in normal saves, clones, presets
and editor packets. Disabling inheritance, switching a property to Custom or
selecting a model that does not supply the property restores them. A health change preserves the NPC's damaged fraction; repeated ticks do not
heal it. Inherited saves record the effective maximum separately, so damaged hulls
reload correctly and old healthy NPC saves remain healthy when first inheriting HP.
Properties without a suitable type counterpart remain editable, including
respawn, dialogue, factions, regeneration, hurt/death sounds, targeting policy and
armor resistance controls when equipped-armor authority is disabled. Plane flight physics and vehicle drivetrain speed do
not translate directly to a living NPC's walking speed. Inheritance does not turn
the NPC into a live driveable or add its fuel, inventory or animation. The
model's hull armour and damage profile do protect the NPC; see
[Damage and armour](#damage-and-armour).

## Flan ranged attacks

When **Use equipped weapons** is disabled (or no weapon is in hand),
place a Flan bullet, shell, missile, ammunition belt or grenade item in the NPC's
**Inventory > Projectile** slot. Shots use the NPC's own damage, accuracy, speed
and shot count; a Flan gun held in the main hand only lends its sound and
animations. To fire with a gun's own statistics and attachments, turn on **Use
equipped weapons**. For a Flan vehicle, plane, mecha or AA model, the selected
model supplies its weapon bank and muzzle positions, and **Model weapon stats**
its weapon statistics. A point naming a mounted gun uses that gun's definition.
Models without weapon positions launch from the NPC's eyes.

The NPC launches Flan's real projectile entities on the server. Their content
definitions control penetration, damage effects, homing, trails, bounce, fuses,
smoke and explosions. Even a gun normally using hitscan launches an actual bullet
with Flan's fallback velocity. NPC faction and target selection remain handled by
Custom NPCs; the NPC receives damage credit for its shots.

When model-property inheritance does not replace a field, **Stats > Ranged
properties** controls range, delay, burst count, burst spacing and shot count.
Editable shot count repeats the weapon's shot at each selected
muzzle, including its configured pellets. Ammunition is a reusable template
unless **Use up ammunition** is on and the NPC has no Flan model; see
[Throwing strategies](#throwing-strategies). An NPC without a model
holds a grenade until its target is beyond the grenade's reach.
Mixed ammunition belts advance their round selection as the NPC fires; the
transient sequence restarts when the NPC is loaded.

A newly created NPC starts with an aggro and a firing range of 64 blocks,
instead of Custom NPCs' 16 and 15, so that soldiers engage at gunfight
distances without editing. A vehicle, plane or mecha model inherits 128 blocks
for both while model properties are inherited. An NPC loaded from a save or a
clone keeps the ranges it was saved with, and an AA gun model's TargetRange
still replaces both while model properties are inherited. Operators can change
these two defaults on the **Server** page, where **Apply ranges to every NPC**
(clicked twice) hands them to every NPC of the world: loaded NPCs within a
second, the others, including NPCs spawned from older clones, when they next
load.

**Firing range from weapon** (**Detection & ranges**, off by
default, on for Teams bots made from a class) replaces the firing range of an NPC
holding a ranged weapon with the distance at which the spread it fires with still
hits a man-sized target about two times in five: one standard deviation of the
spread may put the round half a block off the aim line there, a little more for a
weapon firing several pellets. The NPC also notices enemies at least that far out.
Each kind of weapon has a limit, and no weapon reaches less than 16 blocks:

| Weapon | Limit (blocks) | Example |
| --- | --- | --- |
| Gun whose sight magnifies 3 times or more | 256 | A sniper rifle of 0.10 to 0.15 degrees reaches 190 to 256 blocks |
| Other guns, automatic guns holding 50 rounds or more | 128 | A Kar98k of 0.15 degrees reaches 128 blocks, a BAR about 110, an MG 42 or Thompson about 70 |
| Single-shot explosive launcher | 96 | |
| Shotgun | 48 | About 40 blocks with 8 pellets of 2 degrees |

A gun fires with its own spread while it inherits its accuracy, otherwise with the
NPC's, so a lower Teams difficulty, which lowers the accuracy a bot takes from its
gun, shortens its range: an Elite bot reaches 128 blocks with a Kar98k, a Regular
one about 53. Suppression shortens it while it lasts. Thrown weapons, and NPCs with
no ranged weapon in hand, keep the firing range set above; the range never exceeds
the server's NPC tracking range. The Diagnosis page and **Aim debug** show the
ranges the NPC acts on.

### Reload cycle

With **Reload cycle** (default Yes), a model weapon firing Flan ammunition keeps
the rhythm of the placed AA gun or vehicle: it fires its magazine one trigger at a
time, then waits for the reload.

- **AA guns** empty every ammunition slot. A magazine lasts the ammunition's
  `RoundsPerItem` per slot: once per barrel, or once in all with `ShareAmmo`.
  Barrels fired together spend a round each per trigger; `FireAlternately` spends
  one. The reload lasts `ReloadTime` times the ammunition's `ReloadTimeMultiplier`,
  and never less than the firing interval.
- **Vehicle, plane and mecha banks** reload after the smaller of the declared
  `ReloadRounds` and the rounds one item holds, for the bank's reload time. A bank
  of mounted guns slows down for ammunition with a reload multiplier; shells, bombs
  and missiles chamber at their own pace.

The reload sound plays when the reload begins: the AA gun's `ReloadSound`, a
mounted gun's own reload sound or the bank's. A main gun also plays
`ShootReloadSound` at `VehicleGunReloadTick` before it is ready again. Both follow
**Flan reload sounds**. Losing the target does not cut a reload short. The standard
editor shows the reload time as the delay and the magazine as the burst count.
With No, the weapon fires continuously at its firing interval.

Without a Flan model, Custom NPCs' own burst and delay settings apply as before.

### Native throwables

With **Native throwables** (default Yes), these items in the Projectile slot fly
as the real thing instead of as a Custom NPCs projectile showing their picture:

| Item | Result |
| --- | --- |
| Splash and lingering potions | Break and apply their effects or leave their cloud |
| Experience bottles | Burst into experience |
| Eggs | Vanilla eggs, with their chance of chicks |
| Firework rockets | Fly at the target and explode with their stars |
| Fire charges | Small fireballs that set fire to what they hit |

Custom NPCs keeps the trigger, cadence, burst, shot count and firing sound.
Accuracy sets the scatter, and indirect fire lobs potions, bottles and eggs in a
high arc. **Lead moving targets** and **Gravity compensation** apply. The NPC's
ranged strength does not: these items do what they do in vanilla. Other items,
snowballs included, stay with Custom NPCs, whose projectile deals the NPC's
ranged damage.

**Projectiles > Projectile slot properties** offers **Launch
speed (blocks/tick)** with the usual **Inherit/Custom** modes. **Inherit** is the
default and keeps each item's existing native launch speed. **Custom** starts
at that exact item default the first time it is selected, then accepts a decimal
value from 0.01 to 10 blocks per tick. **Import** always copies the item's
unmodified default, even while a different override is active. Switching back
to Inherit keeps the saved custom value for later use.

The current defaults are 0.75 for splash/lingering potions, 0.7 for experience
bottles, 1.5 for eggs and 1.6 for firework rockets. Fractional values are saved
without rounding to the Custom NPCs integer speed scale. Aiming and launch use
the same effective speed. This setting belongs to the Projectile slot and is
independent of **Use equipped weapons** and held-item speed settings. Fire
charges retain their powered flight and offer no launch-speed import; turning
off **Native throwables** leaves the ordinary Custom NPCs projectile behavior.

### Throwing strategies

An NPC without a Flan model may throw grenades, throwable Flan guns (throwing
knives, javelins and the like) and native throwables from **any** of its slots,
not only the Projectile slot. The Projectile slot names the item of each kind
the NPC prefers: it is always thrown first. **Wolff's Mod > Projectiles** holds
one strategy per kind: **Grenades** (needs **Flan grenades**), **Native
throwables** (needs **Native throwables**) and **Throwable guns** (needs **Use
equipped weapons**).

| Strategy | Behaviour |
| --- | --- |
| Projectile slot only | Only the Projectile slot's item, thrown as the NPC's ranged weapon while it holds no ranged weapon in hand. Items of the kind elsewhere are only carried. This is how NPCs threw before strategies existed. |
| Main weapon | The same, but an item of the kind from the inventory is used when the Projectile slot holds none. A throwable Flan gun with a melee weapon in hand still closes in between throws. |
| Frequent | Thrown now and then beside the NPC's gunfire or melee, at most about every 5 seconds. |
| Moderate | The same, about every 15 seconds. Grenades wait for two enemies close together or a tough target. |
| Sparing | The same, about every 30 seconds. Grenades wait for three enemies close together or a tough target. |
| Cautious | As Sparing, but a grenade is only thrown from beyond its whole reach, fragments included, plus 3 blocks and at least 6 blocks, and allies are kept out of that whole reach too. For other kinds the same as Sparing. |

Defaults: **Moderate** for grenades, **Main weapon** for throwable guns and
native throwables. Each cooldown varies by a quarter either way, and an NPC
facing a new target first waits a random part of it, so that a squad does not
throw at once. A tough target has 40 or more maximum health or 15 or more
armour, is a vehicle model, or rides a vehicle.

A throw beside the NPC's other attacks winds up for the item's charge time
(half a second for a grenade), showing the item in hand while the NPC's other
ranged attacks wait; a reload that has begun goes on. It is given up when the
target comes too close, leaves sight or the item is gone. Only an NPC on foot
whose **On attack** is Retaliate throws beside its other attacks; one at the
controls of a driveable fights with the driveable.

**Grenade safety.** An NPC without a model never throws a grenade, whatever the
strategy, at a target nearer than the grenade's reach: the largest of its
explosion, blast and fire radius and half its fragment radius, plus 2 blocks,
and at least 4 blocks. Nearer, it fires its gun or fights in melee instead. A
grenade or harmful splash thrown beside other attacks also never lands where an
ally of the NPC (its owner, its Teams team, a player its faction is friendly
to, or an NPC of its faction) stands within that reach.

**What the inventory supplies.** From the inventory the NPC only takes native
throwables that harm: harmful splash and lingering potions, fire charges and
firework rockets with stars. Eggs, experience bottles and other potions are
thrown from the Projectile slot only. A potion thrown beside other attacks waits
while its effects already work on the target, and a fire charge while the
target burns or cannot burn. Any other item in the Projectile slot stays Custom
NPCs' projectile, as before: putting it there is the only way to have it thrown.

**Flan rounds.** A Flan round in the Projectile slot is fired even without a
gun that takes it. Rounds elsewhere in the inventory are only fired from a
compatible gun the NPC holds; with infinite ammunition such a gun copies
the first compatible round it finds in the inventory before falling back to its
default ammunition.

Ammunition in the inventory is only ever taken when it fits: by a held gun that
takes it, or by an AA gun or driveable model whose weapon fires it. Flan ammunition
in the Projectile slot was put there on purpose and is fired whatever it is: a held
gun, in either hand and on any kind of NPC, loads any Flan bullet from it and fires
it with the gun's own statistics, and a model fires it from its weapons. A gun keeps
such a magazine marked until it is spent, and fires it whoever holds it then. Flan
grenades still need a gun that takes them. With **Projectile slot: fitting ammo
only** (default No, next to **Use up ammunition**), ammunition in the slot that does
not fit is passed over as inventory ammunition is. A model NPC with nothing it can
fire, and infinite ammunition, fires the AA gun's or selected bank's default
ammunition, so an AA gun NPC fires with an empty inventory as a vehicle does.

**Mines, remote charges and supply bags.** With **Flan grenades**
enabled, NPCs on foot also use these carried devices without throwing them as
ordinary combat grenades. A mine is matched to infantry or machinery by its
proximity triggers; living NPC vehicle models count as machinery. An NPC plants a
mine or remote charge in a visible ground enemy's approach, only with a reachable
withdrawal route that respects its movement orders, then moves away from the blast.
It avoids nearby friendly mines too. Very wide triggers need enough authored arming
time for the NPC to get clear; unsafe placements are refused. A device an NPC lays is
never set off by allies its own fire spares, whatever the server allows for proximity
friendly fire, so a minefield stays safe for the side that laid it; where that side has
friendly fire enabled, its mines answer to allies as any other fire does. Devices
players place keep following the server setting.

Between fights, NPCs also prepare the ground they hold instead of waiting for a target
in sight. A soldier in a battle takes a spot of the belt its side lays across the
approach to the objective its squad defends, guards, holds or overwatches: the side
works the approach out from the enemies it has reported and from where the enemy comes
into the battle, never from hidden positions. Anti-tank mines, which answer to vehicles
alone, go on the route points leading in, which stand for the ways armour takes; every
other mine goes across the infantry approach. One spot is given to one soldier at a
time, spots stay a belt's width apart and clear of the side's own garrison and sniper
posts, and a squad prepares roughly one mine per two soldiers holding the objective, up
to four infantry and two anti-tank mines per objective. Any other NPC mines the way to
its post from the direction it last met an enemy, within the distance its movement
settings allow it to leave that post, and forgets that direction after five minutes.
A soldier drawn into a fight gives its spot up for another; remote charges are never
prepared this way, since their owner detonates them in a fight.

Only the living owner detonates a remote charge, after it arms, with a visible enemy
inside its effective reach and the owner and nearby allies clear. Each NPC checks
loaded devices within 32 blocks, limits itself to three nearby mines or one remote
charge, and waits 30 seconds between deployments even with infinite ammunition.
**Use up ammunition** spends one carried item only after successful placement.

An NPC deploys a supply bag when it or an allied NPC within six blocks needs its
healing, effects or ammunition, and avoids duplicating a friendly bag nearby. NPCs
visit useful friendly bags within 12 blocks and use them within three blocks,
respecting movement orders. Health, effects, ammunition quantities and finite uses
come from the bag definition. Ammo is accepted only when needed, fits in spare
inventory slots and the held gun permits rearming; infinite-ammo NPCs do not consume
bag uses for ammunition. Players can still interact with the same bags normally.
An unsuccessful delivery spends no use, and a used bag retains its remaining uses
across saves.

The `Wolff's Mod` tab provides these options:

| Option | Default | Behavior |
| --- | --- | --- |
| Use equipped armor | Yes | Armor slots drive native armor, enchantment protection, wear, attributes and Flan equipment effects, except the resistances kept as Custom in Armor properties. Readouts never overwrite NPC resistance values. |
| Use equipped weapons | Yes | Execute the attacks of the weapons in hand, an off-hand Flan gun included, using real magazines/arrows, durability, charge/reload and throw behavior, except the statistics kept as Custom in Main hand or Off hand properties. Takes precedence over model weapon properties. |
| Armor animations | Yes | Animate equipped armor; No renders armor in its resting pose without changing protection. |
| Weapon animations | Yes | Show added equipment aim, charge and block poses; No leaves attacks and protection active. |
| Use model properties | Yes | Inherit supported properties from the selected AA gun, mecha, plane or vehicle type and display their converted values read-only. No restores saved NPC defaults. |
| Flan projectiles | Yes | Use real Flan bullets and grenades. No restores Custom NPCs' ordinary item-projectile behavior. |
| Flan grenades | Yes | Use real grenade physics, fuse and effects. No restores ordinary behavior for grenade items alone. |
| Model muzzles | Yes | Use the selected model's weapon positions, resting height, NPC size and body rotation. No fires from eye height. |
| Alternate barrels | Yes | Honor alternating banks and AA guns; cycle the barrels of twin/quad mounts. No fires all barrels together. |
| Model weapon stats | Yes | Fire the selected model's weapons with their own damage, spread, velocity and pellet count. No uses NPC damage, accuracy and speed. Shown only while Use model properties is on; never reads a held gun. |
| Flan firing sounds | Yes | Use content shooting audio. No mutes equipped Flan gunfire; model/template shots use the configured NPC firing sound. |
| Flan reload sounds | Yes | Play equipped Flan gun reload audio independently of firing sounds. |
| Flan throw sounds | Yes | Play Flan grenade and throwable-gun launch audio. No mutes equipped Flan throws; template grenades use the configured NPC firing sound. |
| Model idle and step sounds | Yes | Inherit model idle/footstep sounds independently of weapon audio. Requires Use model properties; vehicle/plane engines use Sounds > Idle & movement. |
| Flan melee sounds | Yes | Play a held Flan gun's melee sound when the NPC strikes with it. |
| Ranged dual wield | Yes | Fire a second Flan gun held in the off hand beside a ranged main-hand weapon, with its own cadence and reloads. An off-hand gun alone is fired either way. |
| Melee dual wield | No | Alternate usable melee weapons on one shared cooldown. Each strike uses its own weapon's statistics, effects and animation. The Melee Inherit/Custom choices apply to both hands; a single weapon attacks alone. |
| Native throwables | Yes | Throw potions, experience bottles, eggs, fireworks and fire charges as their vanilla entities, from the Projectile slot or the inventory as the native throwable strategy says. |
| Reload cycle | Yes | Model weapons fire their magazine, then reload for the model's reload time. No fires continuously. |
| Projectile slot: fitting ammo only | No | Flan ammunition in the Projectile slot that the held gun or the model's weapon does not take is passed over, as inventory ammunition always is. No fires it anyway; see Flan rounds above. |
| Run over mobs | Yes | Vehicles and mechas whose definition declares `SquashMobs` hurt every living thing they drive into faster than 0.12 blocks a tick, as the driveable does: 2 plus 12 per block a tick of speed, at most 40, credited to the NPC. Its allies (its owner, its faction or Teams team, players its faction is friendly to), its riders and what it rides are spared. |
| Gun shot animation | Yes | Play a held Flan gun's shot animation and muzzle flash model. |
| Gun reload animation | Yes | Play a held Flan gun's reload animation while it reloads. |
| Gun melee animation | Yes | Play a held Flan gun's melee animation when the NPC strikes with it. |
| Model damage profile | Yes | Take Flan damage as the selected model would. See Damage and armour. |
| Model armour | Yes | Resolve kinetic rounds and shaped charges against the model's armour. |
| Part hitboxes | Yes | Flan rounds and explosions hit the model's part boxes, as on the real driveable. See Damage and armour. |
| Part health | Yes | Each part holds its share of the NPC's health; the NPC dies with its core. |
| Broken parts take effect | Yes | Broken turrets, tracks, wheels, engines and wings cost the NPC what they cost a driveable. |
| Broken parts let rounds through | Yes | A broken part no longer stops rounds and blasts. |
| Healing rebuilds parts | Yes | Regained health is shared out among damaged and broken parts. |
| Solid hitboxes | Yes | Players and other entities collide with the part boxes and can stand on them. |
| Outline hitboxes | No | Draw the NPC's part boxes. |
| Recognize Flan damage types | Yes | Apply NPC resistances to Flan melee and to damage tagged as projectile or explosion. |
| Invulnerable | No | Ignore all damage except `/kill` and the void. |
| Shooting particles | Yes | Emit the selected bank's authored particles at the fired muzzles, or a small muzzle flame when none are defined. |
| Muzzle flash models | Yes | Show muzzle flash models for the main weapon, additional driver guns, and crewed passenger guns. Uses the mounted gun's `FlashModel` / `MuzzleFlashModel` or the vehicle's `FlashModel DefaultFlash` fallback, respecting the client's flash style. Enabled for existing NPCs too, independently of shooting particles. Only successful shots produce flashes. |
| Lead moving targets | Yes | Aim ahead using current target velocity and projectile flight time. |
| Gravity compensation | Yes | Account for Flan gravity, air drag and dimension physics. Indirect attacks prefer a higher arc. |
| Secondary weapon | No | Select the secondary bank instead of the primary bank for the main ranged attack. |
| Driver guns alongside main weapon | Yes | Also fire driver-controlled gun mounts in the other bank and a separate driver-seat gun at their own cadence and reload. |

**Weapons > Model weapons > Driver guns alongside main weapon**
lets a vehicle, plane or mecha NPC fire its mounted driver guns alongside the
selected main weapon. This is enabled by default and by the vehicle presets;
an existing saved No remains No until changed or a vehicle preset is applied.
Each driver gun prefers compatible ammunition in the
**Projectile** slot, then the first compatible stack in **Inventory** slot order,
then its gun definition's default ammunition. These stacks are templates and are
not consumed. A gun without compatible or default ammunition stays silent.
The selected bank keeps its normal attack timing; gun mounts in the other bank
fire independently, with their own gun statistics, magazine size and reload.
An explicit `DriverGun` or `PilotGun` on the driver's seat also fires when it
is separate from the bank's mounts.
This requires **Flan projectiles** and **Model muzzles**. Passenger seat guns
remain controlled by **Manned guns fire**.

Each sound is set in one place, beside its source's other statistics: the gun's
firing and hit sounds on **Equipment > Main hand / Off hand properties**, the
model's and the NPC's own firing, idle and step sounds on **Inherit from model > Model
properties > Sounds**, and engine sounds on **Sounds > Idle & movement**. The Weapon
tab only switches whole sources on or off. **Sounds > Effective sounds** is
read-only: for each sound (main- and off-hand fire, entity and block hit, idle
and movement) it shows what the NPC plays now, where it comes
from (**Item**, **Model**, **Own**, **Off** when a switch silences it, or
**None**), and an **Open** button to the page that sets it; Back returns to the
overview. On the equipment and model properties pages, a sound row whose source a
Sounds switch turns off is greyed, and its tooltip names the switch.

**Sounds > Weapon** contains the independent
**Flan firing sounds**, **Flan reload sounds**, **Flan throw sounds** and
**Flan melee sounds** toggles.
All default to Yes for new NPCs. Older saved **Flan firing sounds** preferences
migrate to each new sound toggle, including **Model idle and step sounds** in the
parent menu. Explicit individual settings take precedence and survive saves,
clones and presets. Vanilla weapon audio is unchanged. Template grenade launches
play their throw clip without also playing a model gunfire clip.

Weapon defaults do not override ammunition-defined muzzle velocity, mass or
explosive behavior. Grenades retain their configured throw speed. Firing-audio
and shooting-particle switches affect the launch presentation; impact sounds,
projectile trails and explosions continue to use the ammunition definition.

Options are saved with the NPC, clones and presets through the existing Custom
NPCs stats transport, with the same wand and editing permissions. Old NPCs that
have no saved options receive the defaults above. The editor waits for current
server settings before allowing changes.

The ordinary **Ranged properties** and **Projectile properties** dialogs keep
overridden settings visible in grey, read-only form. Hover the value or its label
to see whether **Model weapon stats**, **Flan firing sounds**, or the ammunition
controls it. Model inheritance shows type values as described above. Other
overridden fields show the saved Custom NPCs fallback values. They are retained
and become editable again when the
corresponding option is disabled or ordinary ammunition is selected.

Locks apply only to the current Flan attack: weapon damage and accuracy lock when
weapon statistics replace them; kinetic ammunition and grenades always supply
their own damage, and ammunition-defined velocity takes precedence. AA or
unarmed speed fallbacks remain editable when needed. Mixed belts and weapon banks
keep a setting editable if any round or mount still uses the NPC fallback.
Firing sound remains editable when content has no replacement; hit/ground sounds,
projectile appearance, gravity, acceleration, knockback, trails, explosions and
effects belong to the native Flan projectile. Fields without model inheritance,
including aim animation and targeting policy, remain editable. Idle and step
sounds can inherit model properties; hurt and death sounds remain editable.

Muzzle positions currently follow the module's static model pose. This does not
add vehicle turret animation or AA recoil animation. Equipped handheld weapons
have independent aiming, charging and block poses as described above.
Projectile aim is calculated separately from that static pose. Interception uses
air physics and current target velocity; it does not predict future target turns,
obstacles or water entry. Unreachable trajectories fall back to direct aim.

The Custom NPCs `rangedLaunched` event is still emitted once per attack. Its
`projectiles` list is empty for native Flan entities, which do not implement
Custom NPCs' item-projectile wrapper. Flan handles their impacts and explosions.

## Damage and armour

**Wolff's Mod > Damage**, **Model armour** and **Part hitboxes** decide how the NPC takes damage. The settings are
saved with the NPC, clones and presets, and NPCs saved before them keep the
defaults below.

| Control | Default | Behavior |
| --- | --- | --- |
| Model damage profile | Yes | Flan bullets, grenades and explosions damage the NPC as they would its model. |
| Model armour | Yes | Kinetic rounds and shaped charges meet the model's armour. Needs Model damage profile. |
| Recognize Flan damage types | Yes | NPC resistances apply to Flan melee and to tagged projectile and explosion damage. |
| Invulnerable | No | Ignore all damage. `/kill` and the void still apply. |
| Never targeted | No | No NPC and no other creature takes the NPC as its target, not even one it shoots at. It still fights, and stray rounds, blasts and players still hurt it. |
| Part hitboxes | Yes | Flan rounds and explosions hit the part boxes of the selected vehicle, plane or mecha. |
| Part health | Yes | Each part holds its share of the NPC's health; the NPC dies with its core. Needs Part hitboxes. |
| Broken parts take effect | Yes | Broken parts cost the NPC its gun, its speed or its flight. Needs Part health. |
| Broken parts let rounds through | Yes | A broken part no longer stops rounds and blasts. |
| Healing rebuilds parts | Yes | Health the NPC regains is shared out among its damaged and broken parts. |
| Solid hitboxes | Yes | Players and other entities collide with the part boxes and can stand on them. Needs Part hitboxes. |
| Outline hitboxes | No | Draw the part boxes around the NPC. |
| Knockback | By model | **By model** makes AA gun, mecha, plane and vehicle NPCs immune to knockback; **Immune** and **Normal** apply to any model. |
| Minimum projectile, melee and explosion hit | 0 | Ignore weaker hits of that kind. 0 accepts every hit. |

The page has three tabs: **General** for **Invulnerable**, **Never targeted**, **Recognize Flan
damage types**, knockback and the minimum hits, **Model armour** for the model
damage profile and armour, and **Part hitboxes** for the seven part switches,
with the **Edit part hitboxes** button beside **Back**. A standard NPC only sees
**General** unless **Show all** is on or a model tab holds changed settings.

**Model damage profile.** Ammunition can declare different damage against living
entities, vehicles and planes. An NPC that looks like a plane takes the damage
against planes, a vehicle or mecha the damage against vehicles, and an AA gun the
base damage, as the placed AA gun does. This covers fixed-damage rounds, grenades
and Flan explosions. NPCs without a Flan model always take damage against living
entities.

**Model armour.** Rounds with a projectile mass, and HEAT rounds, are resolved
against the selected vehicle's armour with the same penetration rules as a real
vehicle hit: armour that stops the round leaves the NPC unhurt, and a
penetrating round deals the damage the real part would take. With **Part
hitboxes**, the round meets the armour of the part and face it actually struck,
turret and skirts included, and blasts are weighed against the plate of each
part they reach. Without them the NPC is one hitbox: every hit meets the core
armour, and the side struck (front, rear, left, right, top or bottom) is taken
from the round's direction relative to the way the NPC's body faces. The impact
angle counts either way. Models without authored armour let rounds through. With
No, kinetic rounds deal their full damage whatever the armour.

### Part hitboxes and part health

An NPC drawn as a vehicle, plane or mecha carries the part hitboxes of that
model, as the real driveable does: the hull, the turret, each track, wheel, wing
and armour plate the content pack defines. The boxes turn with the hull and with
the turret, scale with the NPC's size, and may reach far past the NPC's own
hitbox, as a ship's do.

**Part hitboxes.** Flan bullets, shells, missiles and explosions are traced
against these boxes instead of the NPC's hitbox. A round strikes the part its
path crosses first, loses that part's penetration resistance, and carries on
into the parts behind it while it has penetrating power left. An explosion
damages every part it reaches, each by its own distance and cover. Melee,
vanilla arrows, fire, falls and player clicks still use the NPC's own hitbox,
and Custom NPCs still paths with it. AA guns and models without part boxes keep
the single hitbox. With No, everything hits the NPC's hitbox, as before.

**Part health.** The NPC keeps one pool of health, as any Custom NPC does, and
its parts share it out: each part holds the share of the NPC's maximum health
that its hit points are of all parts' hit points together. With the health
inherited from the model, every part therefore holds exactly the hit points the
content pack gives it. A hit takes the damage the NPC would have taken from the
part it struck, after its resistances and minimum hits, and never more than that
part has left: shooting off a track does not kill the tank. Breaking a part
breaks the parts that hang on it, as a wing takes its wheel along. The NPC dies
when its core breaks. Damage that names no part, such as melee, vanilla
projectiles and fire, goes to the core, as on a driveable, and fire keeps
burning the part for a second. The hit points of the parts are saved with the
NPC. With No, the parts are only hitboxes: any part hit takes the NPC's health
directly.

**Broken parts take effect.** A broken turret or barrel silences the gun and
stops the turret turning. One broken track halves a vehicle's speed and both
stop it; each broken wheel takes its share of the speed; broken engine rooms,
boilers, bow and stern slow it by what they cost a driveable's throttle. A mecha
without hips stands still, and without either arm cannot fire. An aircraft that
loses a wing, its tail, its rotor blades or its airframe is shot down.

**Broken parts let rounds through.** A broken part has been shot off: rounds and
blasts pass where it was until it is rebuilt. With No, broken parts stay in the
way and soak up further hits without losing anything.

**Healing rebuilds parts.** Health the NPC regains, through Custom NPCs health or
combat regeneration, a script or a respawn, is shared out among its parts in
proportion to what each is missing, and broken parts come back. With No, broken
parts stay off until the NPC respawns, and the health they held cannot be
regained.

**Solid hitboxes.** With Yes, the part boxes are solid to players and other
entities, with the collision a real driveable's hull has: they walk into the
boxes, stand on them, and are carried along as the NPC moves and turns, so the
deck of an NPC ship can be walked on. The NPC itself, its riders and its mount
pass through; it still moves and finds its way by its own hitbox, so its boxes
may pass through terrain its hitbox clears. Broken parts are solid only while
they still stop rounds, and a killed NPC is not solid. The boxes that are solid
are the part boxes as edited below, not the collision meshes some content packs
give the real driveable. It is on by default; turn it off for a model with NPCs placed
inside it, such as a crew, which the solid boxes would push out.

**Outline hitboxes** draws the boxes for this NPC: yellow while a part can be
hit, red once it is broken. What is drawn is what rounds hit. Flan's
[debug rendering](Debug-Rendering#hitboxes) shows them for every such NPC.

#### Edit part hitboxes

**Part hitboxes > Edit part hitboxes** changes the parts of this
NPC without touching the content pack. It shows one part at a time; **<** and
**>** step through the parts of the selected model.

| Control | Behavior |
| --- | --- |
| Part in use | No takes the part out of this NPC: it is not hit, holds no health and cannot be broken. |
| Box | **Model** uses the part as the model defines it. **Custom** gives the NPC its own values, starting from the model's. |
| Hit points | Hit points of the part in the model's units. 0 makes a part that stops rounds but cannot be broken. |
| Resistance | Penetrating power a round loses passing through the part. |
| Corner X / Y / Z | The corner of the box with the smallest coordinates. |
| Size X / Y / Z | Size of the box along the same axes. |
| Reset part, Reset all | Return one part, or every part, to the model's. |

Coordinates are in model pixels of a sixteenth of a block, from the model
origin: X to the right, Y up, Z to the rear. A part on the turret is given with
the turret at rest and turns with it. The page shows the model's own values for
comparison, and how much of the NPC's health the part holds.

Hit points decide how the NPC's health is *shared out*; the NPC's own health
decides how much there is. To make the whole NPC tougher, raise its health (keep
your own value for **Health** on the Model properties page). To make one part
tougher than the rest, raise that part's hit points. Taking the core out leaves
an NPC that only dies once all its health is gone.

The changes are saved with the NPC, clones and presets, and apply when the tab
is left. Changes to parts of another model are kept while that model is not
selected.

**Minimum hits** drop a hit entirely when it is weaker than the value: no damage,
no knockback, no retaliation. A hit of exactly the value counts. They are compared
with the incoming damage before armor and resistances, after the model damage
profile. Use them for targets only heavy weapons should hurt.

**Recognize Flan damage types** matters while **Use equipped armor** is off, or a
resistance is kept as Custom in **Armor properties**, since equipped armor
otherwise replaces the Custom NPCs resistances. Custom NPCs only
recognizes a few vanilla damage names, so Flan gun melee would bypass the melee
resistance. With Yes, melee resistance covers Flan melee and attacks struck
directly by a living attacker, and the projectile and explosion resistances cover
any damage type carrying the vanilla projectile or explosion tag.

**Knockback** immunity uses the vanilla knockback-resistance attribute, as heavy
vanilla mobs do. Hits no longer shove the NPC; explosions still push it.

## Hurt effects and vehicle audio

All new controls are inside **Wolff's Mod**, saved with NPCs, clones and presets
through the existing permission-checked stats menu and synced with spawn/update
data. Selecting a Flan AA gun, mecha, plane or vehicle model resets **Hurt flash**
and **Death rotation** to No. This also applies to older Flan NPC saves without
model-specific display defaults. Later manual choices persist for that model
across updates and reloads. Selecting a different Flan model resets both to No;
switching to an ordinary model restores normal Yes defaults. Existing ordinary
NPC saves retain their display choices.

**Effects** provides **Hurt flash**, **Death rotation** and **Hide killed body**.
Hurt flash disables the red hurt/death overlay while preserving skin tint. Death
rotation independently controls tipping over. With rotation disabled and Hide
killed body enabled, the body disappears immediately; otherwise it remains
upright. Hide killed body edits Custom NPCs' existing setting. Damage, timers,
invulnerability, knockback, hurt/death sounds, scripts, drops and respawn remain
unchanged. Flan models support these controls with ordinary and simple
rendering; the 64x32 skin renderer also honors hurt flash.

**Sounds > Idle & movement** holds the looped idle and movement sounds of every NPC:
the enable switches, variable pitch, and editors for the sound, range and repeat
length. A vehicle or plane loops its engine, labelled as such, and keeps **Use
vehicle's defaults**. Any other NPC sees **Enable idle loop** / **Enable movement
loop** and **Edit idle / movement loop**; opening an editor makes the loops its own.
In place of the vehicle defaults it shows the **Model idle and step sounds** switch,
and an **Idle & step sounds** button in the title row opens **Model properties >
Sounds**. Idle and movement are one concept: a vehicle or plane sounds like its
engine (the Idle and Step rows of Model properties give way to a note); any other NPC
sounds like its idle and step sounds, unless it has a looped sound set for that
channel. A playing loop replaces the Custom NPCs step sound and, while the NPC has no
target, its idle sound. The loop controls work independently of
**Use model properties** and the weapon sound toggles. Defaults come from the
selected Flan vehicle or plane definition. Mecha stomps retain footstep timing;
AA models supply no default engine audio. Custom audio also works with other NPC
models. Vehicle/plane engine and idle audio no longer inherit Custom NPCs' step
and ambient fields, preventing those from bypassing these switches. Saved NPC
footsteps remain available when movement audio is disabled or unavailable.

| Control | Default | Behavior |
| --- | --- | --- |
| Enable engine idle sound | No | Play stationary engine clips. |
| Enable engine movement sound | Yes | Play during movement, including reverse, flight and swimming. |
| Engine movement sound variable pitch | Yes | Visible when movement is enabled; follow actual speed and the vehicle pitch curve, normalized against NPC walking speed. |
| Use vehicle's defaults | Yes | Follow current vehicle sound definitions and effective ranges. Switching to Yes resets both custom editors and clears repeat overrides. |

**Edit engine idle sound** and **Edit engine movement sound** are always visible,
including when their channel is disabled. With **Use vehicle's defaults = Yes**,
their parameters show the current vehicle defaults and are read-only; range and
repeat values remain visible in gray fields. With No,
the editors allow changing:

- **Sound**: a field displays the selected sound event ID, with **Select** and
  **Clear** buttons alongside it. Select opens the native Custom NPCs Fire Sound
  selector, including preview and
  namespace selection. It starts with the vehicle sound, or the `flansmod`
  namespace when none is defined. Other mod and resource-pack events work too.
  **Clear** explicitly silences the custom channel.
- **Range (blocks)**: initially the synchronized server vehicle sound range,
  editable from 1 to 4096. Resetting defaults restores the vehicle's effective
  range, including server pack-range policy.
- **Override repeat interval**: defaults to No; visible only for sounds in the
  `flansmod` namespace. Other namespaces have no known asset length, so their
  interval is manually configured.
- **Repeat interval (ticks)**: 1 to 12000 ticks; 20 ticks equals one second. With
  no override, a Flan sound displays its measured asset length in gray. Unknown
  lengths fall back to the authored channel timer or 20 ticks. Non-Flan sounds
  always allow editing this interval.

Idle and movement replace each other. Both stop for killed, silent or removed
NPCs. Sound, interval, channel and pitch-mode changes cancel the preceding clip;
short intervals cannot stack clips. Automatic Flan timing accounts for changing
pitch; overridden and non-Flan intervals stay fixed in game ticks. Idle uses
IdleSound, then StartSound, then EngineSound. Movement uses EngineSound, with
EngineSoundLength, legacy StartSoundLength or 20 ticks as an unknown-length fallback.

The server schedules clips independently of footsteps. Tracked emitters carry
the sound as they move. Sub-centimetre jitter and jumps of 16 blocks or more per
tick do not trigger movement audio. Listeners outside tracking hear positional
clips at normal pitch. Entering the radius mid-clip waits for the next start.
Tracking and simulation distances remain unchanged.

## Vehicle simulation

An NPC drawn as a Flan AA gun, mecha, plane or vehicle behaves like the machine
it looks like. Every control is in the **Wolff's Mod** tab, is saved with the
NPC, clones and presets, and keeps the default below on NPCs saved earlier. In
number fields, 0 usually means "decided by the model".

### Turret

These controls are on **Aiming > Gun movement**, except **Fire only when aligned** and
**Alignment tolerance**, which are on **Aiming > Target tracking**, and **Manned guns fire**, which is on **Model weapons > Operation**.

| Control | Default | Behavior |
| --- | --- | --- |
| Gradual traverse | Yes | The turret and seat guns turn and elevate at a limited speed, within the limits of the model's seat. **No** snaps the gun onto the target within those limits. |
| Traverse speed, Elevation speed (°/s) | 0 | 0 uses the aiming speed of the model's driver seat. |
| Fire only when aligned | Yes | The NPC holds its fire until the gun points at its firing solution. Its cooldown and its burst are not spent while it waits. |
| Alignment tolerance (°) | 4 | How far off the gun may be and still fire. The shot itself is always aimed exactly. |
| Hull turns to aim | Yes | A vehicle standing still turns its hull toward a target its gun cannot reach: a gun fixed to the hull, or a turret with a limited traverse. |
| Passenger guns track | Yes | Seat guns of the model turn toward the target on their own. They are drawn aiming, and fire only where a crew member mans the seat. |
| Manned guns fire | Yes | A seat gun a crew member mans (see [Crew](#crew)) fires at the NPC's target once it points there within its limits, the target is within firing range and nothing solid is in the way. It fires its gun's default ammunition from the seat's `GunOrigin`, barrels in turn, at the gun's own cadence and reload, without using any up. The crew member is the shooter. Needs **Passenger guns track**. |
| (mecha arms) | | A mecha has no turret; its arms raise and lower with its aim instead, at the elevation speed and within the model's arm limits. **Lock turret** freezes them. |
| Lock turret | No | Freezes the turret and seat guns where they are. |

A turret is recognized by its muzzles: a model whose weapon positions sit on
its turret, and every AA gun, aims a turret. Any other model has a fixed gun,
and with **Fire only when aligned** a vehicle then waits for its hull to face
the target. A limited traverse is never crossed the short way round through the
arc the gun cannot reach.

A flying plane's fixed guns and missiles point where its nose does. With **Fire
only when aligned**, it fires only once both its heading and the pitch of its nose
are within **Alignment tolerance** of the firing solution. On an attack run it
steers for where its rounds have to go and noses over into a dive of up to 45
degrees, or climbs at up to 30 degrees at a target above it, turning its nose by
2.5 degrees a tick; it starts the dive within 30 degrees of the target's bearing
and levels out at its attack altitude. Away from an attack run, while circling
its target or carrying on past it, its nose follows its flight path. It banks
into its turns, 20 degrees per degree a tick it turns, up to 45 degrees. The model
is drawn pitched and banked, and its muzzles, muzzle flashes and seats follow it.
A plane whose main weapon drops bombs flies level toward where its bomb would meet
the target and lets a bomb go, at its own velocity, only when the bomb would come
down within 5 blocks of that point from at least 4 blocks above the target. With
**Lead target**, a moving target is met where it will be when the bomb lands,
by its tracked motion with **Advanced lead**. This holds whatever **Fire only when
aligned** says. Its other guns still wait for its nose. An NPC flying a real Flan's
plane leads its bombs the same way.

The server decides hull, turret and seat-gun directions and sends them to the
clients tracking the NPC, at most every other tick and only when they change.

On the **Model weapons** page, **Muzzles follow the turret** (Yes) launches shots
and shooting particles from where the turret or AA gun currently points instead
of from the barrel's rest position. On the **Aiming** page, **Track target motion** (Yes) leads a target
by its smoothed movement over recent ticks, with a cautious estimate of its
acceleration, instead of its velocity in a single tick. A teleport or a gap in
the observations starts over. Lead never exceeds 100 ticks of flight, 96 blocks
sideways or 48 blocks up or down. Shots aim at the middle of a large target and
at the chest of a smaller one.

The turret elevates round the definition's `TurretOrigin`. A model whose barrel
pivots elsewhere shows its muzzle flash slightly off the barrel tip at high
elevation; the shot's direction is unaffected.

### Vehicle

The hull controls are on the **Steering** tab of **Driving**, **Riders sit in the
seats** on **Model display** and **Eyes at the gun** on **Model weapons**.

| Control | Default | Behavior |
| --- | --- | --- |
| Hull follows travel | Yes | A vehicle drives where its hull points, and its hull turns toward where it wants to go at a limited rate while the turret stays on target. An AA gun's base keeps its facing. Planes and mechas turn like any NPC. |
| Hull turn rate (°/s) | 0 | 0 selects Inherit from compatible vehicle handling; missing data uses 90 (54 for Heavy tracked driving). Positive values are Custom. |
| Slow down while turning | Yes | Above 20° between hull and wanted direction the vehicle slows down, to its slowest at 90° or more. |
| Slowest while turning (%) | 15 | 0 makes the vehicle turn on the spot before it drives off. |
| Riders sit in the seats | Yes | Entities riding the NPC sit in the model's seats, the driver seat first, as many as the model has, carried round with the turret where a seat is on it. **No** uses the NPC's mount point; crew always sit in their seats. |
| Eyes at the gun | Yes | The NPC looks and checks its line of sight from the height of its first muzzle. |

### Crew

A vehicle, plane or mecha NPC can carry other NPCs in the seats of its model: a
driver in the driver seat, gunners in seats with a gun, and passengers in seats
without one. The vehicle still drives and fires its main weapons by itself; a
gunner fires the gun of its seat (**Manned guns fire** on **Model weapons > Operation**), and the
rest of the crew is there to be seen and to get out when it is destroyed. An AA gun has
no seats to crew. The **Crew** menu has **Seats** and **Behaviour** tabs.

**Seats** lists every existing seat by number and role. Select a seat and choose who crews it:

| Source | Behavior |
| --- | --- |
| Nobody | This seat stays empty. |
| Saved clone | A copy of a clone saved with the Custom NPCs cloner, by tab (1 to 15) and name. |
| New NPC with a class loadout | Browse teams and classes, then choose the class skin. A fixed skin is reused; **Random on each spawn** chooses independently whenever a new crew member is created. The chosen skin stays with that crew member. |

Confirm the picker with **Done**; **Cancel** keeps the previous selection.
**Copy next seat** copies the source, skin and visibility choices and selects the next seat.
**Copy to driver seat**, **Copy to all passenger seats** and **Copy to all gunner
seats** copy those choices to the respective seats. Each button is shown only
when at least one other seat of that role exists. The driver button is therefore
hidden while editing the driver seat.
**Copy all seats** applies that choice to every existing seat, including seats
of other roles. These choices affect future spawns; existing occupants keep their
identity. **Crew now** fills only empty seats.

Previously saved selections for drivers, gunners and passengers are retained when
an older NPC is loaded. Each seat can then be edited independently, including an
explicit **Nobody** choice. New vehicles start with empty seats. Shared rules
are on **Behaviour**.

The model of a troop transport also lists the seats of its **Troop hold**, after all
the others. Players never take them, neither by clicking nor with the seat key, and
an NPC put on the vehicle takes them last. A hold seat with no choice of its own is
crewed with a new NPC with the loadout of the bot soldiers the transport's hold comes
full of; the status line shows that default, and **Crew on spawn** counts it. Soldiers
in the hold are always shielded and hidden, never fire from it, get out to fight as
passengers do, and get out at the transport's deployment point, bailing out included.

**Crew visible aboard** defaults to **Yes** for every seat. **No** hides the
assigned NPC completely while aboard, including equipment, name tag, fire and
shadow. The NPC remains present and follows the same crew rules. Once it gets
out, including when bailing out after the vehicle is destroyed, it is rendered
normally again. Copying a seat's settings copies this visibility choice too.

**Gets out to fight** chooses whether the seat's crew member leaves the vehicle to
fight its target on foot. **As its post** follows **Passengers get out** on
**Behaviour** for a passenger seat, and keeps a driver or gunner aboard; **Yes**
and **No** decide for this seat alone, a driver or gunner seat included. Copying a
seat's settings copies this choice too. Once a vehicle on the ground has closed to
within 32 blocks of a target on the ground, the crew members who get out do so
beside it, on the side of their seat, and take the vehicle's target as their own.
An aircraft more than 8 blocks up drops them over a target within 32 blocks across
the ground: every 10 ticks, the next one that carries a parachute tool jumps and
opens it. Those without one stay aboard until the aircraft is on the ground. A
target more than 8 blocks above the ground, such as an aircraft, is not fought on
foot.

The status line says what the selected seat will be crewed with, in red when no
such clone name is entered or no such class exists. Every crew member joins the
vehicle's faction and stays dead once killed; the vehicle crews its seats again
when it comes back.

| Control | Default | Behavior |
| --- | --- | --- |
| Crew shielded aboard | Yes | The crew take no harm while aboard, and attackers aiming at a crew member aim at the vehicle instead. Only damage that ignores invulnerability, such as `/kill`, reaches them. **No** lets hits, blasts and fire reach crew wherever they sit. |
| Passengers fight | No | Crew in seats without a gun fight with their own weapons, for example soldiers in an open truck. Drivers and gunners never use their own weapons. |
| Passengers get out | Yes | Crew in seats without a gun get out to fight the vehicle's target on foot, and jump from an aircraft above it with a parachute they carry, as **Gets out to fight** on **Seats** describes. Each seat can choose otherwise there. |
| When destroyed | Crew bail out | **Crew bail out**: the crew get out beside the vehicle, on the side of their seat, and fight on foot; from an aircraft more than 4 blocks up they jump with a parachute they carry, else the first parachute tool loaded, or float down when none is loaded. **Crew die**: the crew are killed with the vehicle. **Crew vanish**: they are removed. A vehicle that is deleted always takes its crew with it. |
| Crew on spawn | No | The vehicle crews its empty seats by itself when it spawns, a copy spawned from a saved clone of it included, and each time it comes back after being destroyed. |

**Crew now** crews the empty seats at once with the settings shown, and **Remove
crew** removes the crew aboard. The menu displays the server's result, including
permission failures and requests that boarded nobody. They need the wand in hand and the Custom NPCs
permissions to edit statistics and to create or to delete NPCs. Crew members sit
where the model's seats are, face along their seat or its gun, turn with the
turret where their seat is on it, and breathe aboard a diving submarine. Each
keeps its seat when the world is saved. NPCs put on the vehicle with the Custom
NPCs mounter take the free seats, the driver seat first.

### Driving

With **Driving controller** (Yes), a ground vehicle no longer walks its path
like a mob. It needs **Hull follows travel**; with the controller off, the
plain hull steering of the Steering tab remains.

| Control | Default | Behavior |
| --- | --- | --- |
| Preset | Custom | Car, Truck, Bus, Light tank, Heavy tank or APC fill in type, acceleration, braking, coasting, turn radius, lookahead, corner speed and hull turn rate. The values stay editable; editing one switches back to Custom. |
| Vehicle type | Automatic | **Wheeled** has to roll to turn, on its turn radius. **Tracked** turns on the spot. **Heavy tracked** stops to turn sharply and turns more slowly. **Automatic** is Tracked for a tank model and Wheeled otherwise. |
| Acceleration, Braking, Coasting (%/s) | Inherit | Share of full throttle gained, shed while braking, and shed with nowhere to go, per second. Inherit follows the vehicle model's own engine and brakes at its current speed, as a player-driven vehicle of that definition does: engine power against mass under a real-world profile, otherwise its legacy throttle response. Without a ground vehicle model, or with model properties off, they are 100, 250 and 60. A vehicle brakes ahead of the end of its path and of corners, early enough to halt or make the corner; one whose path is taken away at speed, such as by coming into range of its target, rolls out at the coasting rate. |
| Turn radius (0.1 blocks) | 0 | Inherit derives the rolling radius from compatible definition values, falling back to 3 blocks. Custom and fallback radii widen with speed, to twice the radius at full throttle; inherited radii stay constant. |
| Path lookahead (blocks) | 4 | How far ahead on its path the vehicle steers and looks for corners. It steers past nodes only while the path runs straight and level. |
| Corner speed (%) | 45 | Share of its speed kept through a right-angle corner; gentler corners slow it less. |
| Allow reversing | Yes | A nearby goal behind the vehicle is reached in reverse instead of by turning round. |
| Reverse speed (%) | Inherit | Inherit uses a compatible definition reverse/forward speed ratio or falls back to 40%; positive saved values remain Custom. |
| Reverse angle (°), Reverse distance (blocks) | 110, 10 | A goal further off the hull than the angle and no further away than the distance is reached in reverse. |
| Stop distance (blocks) | 0 | The vehicle stops this far from the end of its path. 0 drives all the way. |
| Following distance (blocks) | 5 | Distance kept to a vehicle NPC ahead; the vehicle stops at half of it. 0 ignores other vehicles. |

A vehicle that pushes without moving, or keeps steering hard without coming
round, backs up for a moment while its hull keeps turning toward the path, then
asks for a new path. For half a minute that path keeps clear of the place where the
vehicle got stuck, where another way leads on, so it goes round a wreck or a parked
vehicle that the search itself does not see. The top speed is the **Land speed** of the Movement page,
the vehicle model's top speed when it inherits one, or the NPC's walking speed. A
fast vehicle steers further along straights and looks along its path as far as it
needs to brake for the next corner. Custom NPCs still decides where the vehicle goes and
the path search how; the controller only turns the path into motion. The
**Handling** tab holds the controller, its preset and the throttle and turn-radius values, **Steering** the
hull steering, lookahead and corner speed, and **Reversing & distance** the reversing, stopping and following controls.

### Model display

These controls are on the **Model display** page.

| Control | Default | Behavior |
| --- | --- | --- |
| Animate model | Yes | Turret, seat guns, barrel recoil, wheels, steering, tracks and track links, propellers, rotors and mecha legs move. **No** draws the model at rest. |
| Doors open | No | Draws doors open. |
| Landing gear | Dynamic | **Down** or **Up** always draws an aircraft's gear that way. **Dynamic** retracts it once the aircraft flies clear of the ground (10 blocks at size 5) and lowers it again below 6 blocks, on the ground and in water. NPCs saved with the gear up keep it up. |
| Wings in second position | No | Draws variable or folding wings in their second position. |
| Engine running | Yes | Propellers and rotors turn, at idle while the NPC stands. A killed NPC's engine stops. |
| Full throttle | No | Draws full throttle with wheels and tracks turning even while the NPC stands. |
| Cull by model size | Yes | The client hides the NPC only when its whole model is out of view, so long ships and wide aircraft no longer vanish at the screen edge. |

Animated models use the same model code, level of detail and caches as real
driveables. A distant impostor shows the model at rest, as it does for a real
vehicle. Mecha tools and the missiles loaded on a model are not shown, because
an NPC has no driveable inventory.

An NPC without a content-pack model whose hitbox is switched off, which Custom
NPCs makes a hair wide, is culled by the width its hitbox would have. A large
one no longer vanishes when its middle leaves the view.

### Summoning

Every model is a summonable entity: `/summon wolffsmodnpcs:model/<short name>`,
or a spawner set to it, places a Custom NPC wearing the model with its default
skin. The NPC can then be edited like any other.

### Evil machines

An NPC drawn as an evil machine, a crewless AI driveable of a content pack, joins
Custom NPCs' default **Aggressive** faction once when the model is chosen or summoned,
after any creation faction override; a faction given to it afterwards is kept. Teams
bots keep their side's faction. Its inherited **Aggro range** and **Firing range** are
the machine's own search range. Evil machines spare NPCs of the Aggressive faction and
anyone riding one of its vehicle NPCs, and those NPCs never target an evil machine's
hidden crew; every other NPC counts evil machines and their crew as enemies.

## Behaviour and senses

### Movement

Ground vehicle models rest and tilt on the terrain under their authored wheels.
When less than half the wheels find support, the hull slides toward the hanging
side; when none find support, it drops off the ledge. The NPC's small central
collision box therefore cannot keep a mostly unsupported hull perched on a roof
or ledge. This wheel-support response belongs to the NPC model controller.

These controls are spread over **Movement** (terrain profile, wade and
water depth, land and water speed, running depth, flight
type, attack altitude, plane speed and, on its **Pushing** tab, what pushes the NPC aside), **Pathfinding** (path searches, detour
margin, pursuit interval) and **Debug overlays** (movement debug).

| Control | Default | Behavior |
| --- | --- | --- |
| Terrain profile | Default | **Ground** avoids water deeper than the wade depth. **Watercraft** paths only through water at least the minimum depth, and floats. **Amphibious** treats land and water alike, and floats. |
| Wade depth, Minimum water depth (blocks) | 1 | Limits of the Ground and Watercraft profiles, measured under the whole width of the NPC: a Ground NPC keeps every part of itself out of deeper water, and a Watercraft needs the minimum depth under all of its hull. |
| Running depth (blocks) | 0 | A Watercraft with a running depth is a submarine: it runs that far below the surface, higher over shallows, and never runs out of air. Its paths are laid along the surface and it follows them from below. 0 floats. |
| Land speed, Water speed (0.1 blocks/s) | 0 | Approximate speed in tenths of a block per second: 45 is 4.5 blocks per second. 0 keeps the NPC's own speed. A ground vehicle model with the driving controller and model properties on offers Inherit for Land speed instead: its definition's top speed, with the active speed scale and maximum vehicle speed. A fast watercraft also takes longer to speed up and to stop. |
| Flight type | Normal | For NPCs with the Flying movement type. **Plane** never stops, turns in circles as wide as its wandering range and loiters round its home. **Helicopter** may hover and turns its hull toward its target. |
| Aircraft combat role | Automatic | **Fighter** prioritizes interception of aircraft attacking allies, then other airborne enemies, then close air support. **Bomber** prioritizes ground support. **Ground attack** supports the ground with whatever it carries and turns on aircraft only where one threatens its own side. Automatic treats aircraft with bombs but no forward guns as bombers, gun-armed helicopters as ground attack, and other aircraft as fighters. Override multirole aircraft explicitly. Applies to flying NPCs outside battles too. |
| Aircraft search range (blocks) | 192 | Extends a shorter aggro range, up to the visibility limit. Once a second aircraft compare visible enemies across distance bands, consider suitable supplied weapons, prefer useful ground targets near the battle patrol centre, and spread attacks among allies. |
| Attack altitude (blocks) | 20 | Height above the terrain a plane or helicopter climbs to. Below it the NPC keeps its target and makes no attack of any kind: not with its model's guns, not with held items, not in melee and not from a script. |
| Plane speed (0.1 blocks/s) | 0 | 0 keeps a plane between 2.6 and 8.4 blocks per second. |
| Pushed aside by | Everything | What moves the NPC when it touches it: **Nothing**, **NPCs only**, **Players only**, **NPCs and players** or **Other vehicles**, which are NPCs that show a Flan's vehicle, mecha, aircraft, ship or gun model. Whatever may not push the NPC is still pushed away by it, as by a wall, so formations, crews beside their vehicle and crowded spawners keep their places. **Nothing** also spares the server the NPC's own search for entities to push. A vehicle with solid part hitboxes is never pushed. The **Human NPC** and **Player** presets, and Teams soldiers whose clone keeps Everything, use **Players only**, so soldiers walk through each other but step aside for players. The vehicle, aircraft and ship presets use **Other vehicles**, so vehicles do not sink into each other but soldiers and players cannot shove them, and the turret preset uses **Nothing**. |
| Efficient path searches | Yes | A path search reaches its goal plus the detour margin instead of the whole aggro range, and a pursuit keeps its path for the pursuit interval. |
| Path detour margin (blocks) | 24 | Raise it where NPCs must go round large obstacles. |
| Pursuit path interval (ticks) | 10 | 1 searches a new path every tick, as Custom NPCs does. |
| Movement debug | No | Shows the remaining path as red dust, the steering target of the driving controller as green sparks and the path's end as a flame, to players within 96 blocks, and writes the NPC's movement state to the server log once a second. At the controls of a Flan's driveable (see [Driving Flan's driveables](#driving-flans-driveables)), the sparks mark the point it steers or flies for, and the log adds the keys it holds and, flying, its phase (parked, taxi, take-off, cruise, circle, attack, dive, extend, pull-up, approach, final, flare, roll-out, travel, hover, landing) with the pitch, bank, heading and throttle it wants against what it has. Getting in, getting out and giving up a driveable are logged as they happen. |

Custom NPCs stores the aggro range where Minecraft keeps the path search range,
so without **Efficient path searches** a 512-block sniper searches a square
kilometre for every path, and the combat goals ask for a new path on every tick
while their target moves. Terrain profiles apply to the ground movement type.

Team-generated machines receive their full vehicle, ship, aircraft or turret preset. Existing generated bots are repaired once when battle upkeep finds them; hand-enlisted NPCs retain their authored settings. Aircraft follow their assigned patrol or reported contact directly, independently of walking paths. Fighters can investigate a teammate's last reported air threat beyond their own detection radius; reports expire and never reveal a hidden enemy's current position. Firing still requires local acquisition and the normal alignment, ammunition and friendly-fire checks.

Aircraft switch between supplied forward guns for interception and bombs for suitable ground missions without changing the saved weapon-bank preference. Fighters lead an airborne target's flight path and match its altitude above terrain clearance. Bombers cross the release line before extending for another pass, maintain clearance from their own blast, and let their seat gunners select defensive air targets independently.

An aircraft measures the terrain under it every half second: a helicopter also
3 blocks to each side, a plane also 8, 16 and 24 blocks ahead. It settles a few
blocks above its attack altitude and descends only when far above it. Custom
NPCs' flying movement still supplies the rest.

### Water-depth authoring

On **Movement > Terrain**, **Wade depth** accepts 0–64 blocks and **Minimum water
depth** accepts 1–64 blocks. Both still default to 1. Ground checks the deepest
water under its whole footprint; Watercraft requires sufficient depth under every
hull column. It rejects a path node as soon as any column is too shallow.

Choosing a larger limit can increase pathfinding work for that NPC. Each scan
stops once it can establish whether the requested depth is met, and the default
settings retain their existing scan bounds. No water-depth cache persists between
checks. This extends the existing terrain rules; submarine running depth and
rising over shallows remain separate behavior.

### Vehicle-model handling inheritance

On **Driving**, hull turn rate, turn radius and reverse-speed percentage offer
**Inherit / Custom**. Inherit is stored as zero; saved positive values remain
Custom. With **Use model properties** enabled, the selected vehicle definition
supplies compatible values live:

- Turn rate reads active `RealTurnRateDegPerSec` (alias `TurnRateDegPerSec`).
- Wheeled radius is derived from the real reference speed and absolute turn rate,
  including the active global speed scale. It stays constant; custom and fallback
  radii retain their widening with speed. Tracked models retain their pivot behavior.
- Reverse speed uses the real reverse/forward speed ratio, or zero when the
  definition prohibits reverse. The NPC then turns around instead of reversing.

Missing or inactive values retain 90 degrees/second (54 for Heavy tracked),
a three-block radius and 40% reverse speed. Legacy `TurnLeftSpeed` and
`TurnRightSpeed` are coefficients, so they are not read as absolute rates.
Forced legacy physics disables real-rate and real-speed inheritance.

Inherited readouts are read only and retain fractional precision at runtime.
Selecting Custom copies the effective value, rounded and bounded to the existing
integer editor units. Heavy tracked keeps its 0.6 custom turn-rate multiplier;
the initial copy compensates for it. Switching to Inherit clears the numeric
override. Presets continue to supply their positive authored overrides.

Acceleration, braking and coasting inherit the model's
longitudinal physics as well. A heavier hull on the same engine picks up speed more
slowly, and a real-world profile gains less the nearer it is to its top speed. The
inherited Acceleration readout is the steady rate that reaches 90% of top speed as
soon as the engine does, and Braking and Coasting show their rates at top speed.
A custom Land speed keeps the engine's timing rather than its blocks. Slopes,
installed engine parts and damage are not modelled. Following distance, stopping
policy and corner caution remain driver choices. NPCs driving actual Flan vehicles continue to use
those vehicles' controls and physics.

### Physical return home

**Behaviour > Pathfinding > Allow return-home teleport** defaults to
**Yes**, preserving Custom NPCs’ automatic recovery when its return-home goal
times out or gets stuck. With **No**, the NPC must physically travel back.
It keeps an active path and retries a finished or failed path at most once every
40 game ticks (about two seconds at normal server speed), including when the
return goal restarts. Retries alternate the dependency’s direct and intermediate
waypoint searches. An unreachable home can leave the NPC stranded until a route
becomes available; there is no eventual teleport in this mode.

The switch uses Custom NPCs’ existing return destination and interruption rules,
and requires its return-to-start behavior to be enabled. It does not enable return
home for generated bots that disable it, and does not block scripted teleports.
The choice is saved per NPC; existing saves keep teleport recovery enabled.

### Senses

The sight controls and **Keep target beyond aggro** are on the **Detection &
ranges** page; the target-search controls are on **Target search**.

| Control | Default | Behavior |
| --- | --- | --- |
| Transparent blocks | Normal | **See through** sees through leaves, glass, panes, bars and fences but fires only with a clear line, and keeps closing in until it has one. **See and fire through** also fires through them. |
| See through at most, Fire through at most (blocks) | 8, 4 | How many such blocks may stand in the way. |
| Progressive target search | Yes | Targets are searched in distance bands (32, 64, 128, 256, 384 and 512 blocks), nearest candidates first, stopping at the first that qualifies. |
| Near search interval (ticks) | 0 | Between searches of the first 32 blocks. 0 uses the server's interval (10 unless changed on the Server page). By default all NPCs search them in the same tick, so a formation reacts together. **Stagger nearby searches** disables this shared timing. |
| Far search interval (ticks) | 0 | Between searches of the farthest band; the bands in between scale. 0 uses the server's interval (60 unless changed). Each NPC searches them at a moment of its own. |
| Stagger nearby searches | No | Gives each NPC its own nearby-search phase, including its first search. Disables shared nearby timing; works independently of advanced intervals. Requires Progressive target search. |
| Advanced search intervals | No | Enables the six per-band overrides on the Search bands tab. Requires Progressive target search. |
| Band intervals: 0–32, 32–64, 64–128, 128–256, 256–384, 384–512 blocks | 0 each | With advanced intervals enabled, 1–1200 ticks sets an independent interval; 0 retains that band's calculated near/far interval. Each band is capped by aggro range. |
| Keep target beyond aggro (blocks) | 0 | An NPC keeps a target it already has this far past its aggro range. A tactical movement (surround, hit and run, ambush, stalk, dodge) always adds at least its own radius, as does a [tactic](#tactics) that keeps its distance. |
| Aim debug | No | Shows, to players within 96 blocks, a line of dust from the NPC's eyes to its target, green while the NPC sees it and red while it does not, a blue mark where it leads its shot to, and its aggro range as a yellow ring and its firing range as an orange one around its feet. A label above its head, seen through walls, names its target with distance and sight, its tactic with step and whether it reloads, its two ranges, and how far it leads and how long its round flies. The lead mark needs **Lead moving targets** and a Flan round to preview. |

**Target search** holds progressive search,
the near and far intervals and staggering, with per-band intervals on its **Search bands** tab; **Activity** holds staying
active and the dormant range, and **Debug overlays** the movement and aim debug.
Existing NPCs keep near/far interpolation and synchronized nearby searches.
For example, enabling advanced intervals and entering **5 / 10 / 20 / 40 / 80 / 160**
uses that nonlinear schedule. An explicit band value overrides its calculated
interval; disabling the option retains the values for later reuse. The server's
near/far defaults still supply bands left at 0.

**Stagger nearby searches** is off by default so formations keep their shared
nearby cadence and immediate first nearby search. Enabling it phases the first
search as well, which can delay initial acquisition. It can spread search work,
but NPC phases can coincide and no measured performance gain is claimed.
Shorter intervals mean more frequent searches. Keep defaults unless the scene
needs a different response/load balance. These controls do nothing with
Progressive target search off.

The see-through blocks are those of the `wolffsmodnpcs:see_through` block tag,
which a data pack can extend. An NPC that fires through such blocks launches its
round from where its line of fire leaves the last of them, so the cover it aimed
through cannot stop the round. NPC line of sight is no longer cut off at 128 blocks:
it reaches the server's Flan NPC tracking range, and it never loads a chunk to
look through it.

### Talking to NPCs while armed

Aiming is a right-click, so with a gun in hand a right-click on an NPC does not
start its dialog, trade or role. Sneak to talk to it without putting the gun away.
Vehicle NPCs are still boarded with a normal right-click. Each player can restore
the old behaviour with `talkWhileArmed` in their own `wolffsmodnpcs-common.toml`.

### Ranges

**Aggro range** and **Firing range** are on the **Detection & ranges** page; the
activity controls are on the **Activity** page.

| Control | Default | Behavior |
| --- | --- | --- |
| Stay active at a distance | No | The NPC keeps simulating while a player is within the active range, even beyond the server's simulation distance. |
| Active range (blocks) | 128 | Distance to the nearest player within which it stays active. |
| Dormant range (blocks) | 0 | Beyond this distance from every player the NPC rests: it looks for no targets and lets the one it has go, so a garrison nobody is near costs the server little. Spectators do not count. It wakes as soon as a player comes within range. 0 never rests. |
| Despawn far from players | As Respawn says | Whether the NPC is removed for good, as mobs are, once no player is near: at once beyond 128 blocks, and now and then beyond 32 once it has stood idle a while. **As Respawn says** removes it only while Custom NPCs' **Respawn** is **Naturally**, which natural spawns and spawner NPCs get; **Yes** and **No** decide whatever the respawn setting. A follower hired by a player and a companion with an owner are never removed, and neither is an NPC its spawner still manages. |
| Aggro range, Firing range (blocks) | | The two Custom NPCs ranges, editable beyond the editor's 256 blocks. An inherited model property replaces them. |

The server's **Flan NPC tracking range** is the upper limit of both ranges, in
the editor and on NPCs loaded with larger values. The limit is at least 256
blocks, the standard editor's own. **Stay active at a distance** keeps the NPC's
chunk ticking with a short-lived ticket renewed once a second; use it for the
NPCs of a distant battle rather than for every NPC. An operator
can limit how many NPCs it holds at once on the Server page.

### Chase limit

**Behaviour > Tactics > Movement limits > Chase limit (blocks)** keeps a guard near
its post. The NPC takes on no enemy farther than this from its start position,
measured across the ground, even one that shoots at it. An enemy it already fights
is let go 4 blocks farther out, and the NPC then walks home if it returns to its
start. A patrol measures from the point of its route it is at. 0, the default, sets
no limit.

The limit is on the enemy's position, so give a marksman one at least as long as
its firing range. Followers, Teams bots in a battle and crew aboard a vehicle NPC
ignore it, because they go where they are led.

### Freezing one NPC

**Advanced > Activity > Freeze this NPC** holds one NPC still, as **Freeze every
NPC** on the Server page does for all of them: it neither moves, thinks nor fights
and takes no damage, `/kill` included. It goes on where it stopped once the switch
is off. Enemies may still aim at it; turn on **Never targeted** as well to keep them
from wasting ammunition.

### Paths and hitboxes while editing

Hold a Custom NPCs tool to see what the NPCs within 32 blocks were given:

| Tool in either hand | Shows |
| --- | --- |
| NPC wand, cloner, scripter | Moving paths and hitboxes, with the part boxes of vehicle NPCs |
| Pather | Moving paths |

Arrows point the way the NPC walks, and the tallest post marks the first point, where
it starts. A path that loops leads back to that post. A gray path is stored but
not in use, because the NPC's movement is set to something else. A point added
with the pather appears at once.

Each player can turn these off with `showNpcRoutes` and `showNpcHitboxes` in their
own `wolffsmodnpcs-common.toml`.

### Editing a saved clone

Select an NPC in the cloner's **Clones** or **Server** tab and press **Edit clone**. The
full NPC editor opens on the clone, the Wolff's Mod tab included, without putting an
NPC in the world. Keep the cloner in hand; it stands in for the wand meanwhile. Leaving
the editor saves the clone if anything changed, and bots, vehicle crews and spawners
that use a clone from the **Server** tab get the new version from their next spawn on.

- There is no **Delete** in this editor; remove clones in the cloner.
- **Crew now** does nothing, because a clone has no place in the world to board.
- Two players cannot edit the same server clone at once.
- One of your own clones, from the **Clones** tab, is saved by your game. Leave the editor
  before you leave the server, or its changes are lost.

### Cloner folders and tags

The row below the cloner's list makes its numbered tabs work as folders:

- **✎** names the shown tab, such as Infantry or Crews; the tab button shows the name.
  An empty name shows its number again.
- **#** tags the selected clone, such as `rifleman, crew` or `pilot`.
- **⇄** moves the selected clone to another tab, with its tags. A clone of the same
  name already there is kept. Bots, vehicle crews and spawners name their clone by
  tab, so point them at the new tab after a move.
- The field filters the list by name and tag as you type. With several words, a clone
  has to fit each: a word matches the start of a tag or any part of the name.

The **Server** tabs keep their names and tags on the server, beside its clones, for
every player with the cloner and the permission to clone; your own **Clones** tabs keep
theirs in your game.

### Diagnosis pages

**Advanced > Effective values** and **Live state** show what the server makes of the NPC being edited. The
server works it out, because only it knows what the model covers and how the
server's settings apply to the NPC's own. While the page is open it asks again
once a second. Anyone who may open the NPC's editor can use it.

- **Effective values** lists what the NPC acts on and where each value comes
  from: its aggro and firing range (its own, the model's, or held to the server's
  tracking range), its near and far search intervals (its own or the server's) and
  the six band intervals they give, its chase limit while one applies, whether it is
  never targeted, whether it stays active and whether Stay active
  holds it now, its dormant range, the tactic it follows, whether it uses up
  ammunition and whether that is its own switch or the server's rule, its most
  health with the server's share, and the server's freeze and per-tick limits
  where they are set.
- **Live** shows its target with distance and sight, its tactic step and whether
  it reloads, whether it is awake, resting, frozen or held by Stay active, and,
  for the last second, its ticks with their average time, its band searches and
  path searches with their time, the path searches that found no path, the path
  it follows, and its attacks. The first second only starts the count. Counting
  stops a few seconds after the page closes.

**Copy summary** copies the NPC's name, id, position and model, both tabs, and
every Wolff's Mod setting changed from its default to the clipboard, for a bug
report or to compare two NPCs.

### Server page and benchmarks

The **Server** page, opened from the title row of the overview, holds what
applies to the whole server rather than to the NPC being edited. Anyone may read it, the NPC census and the latest
benchmarks; changing it, applying it to every NPC and running the server benchmark take an operator (or the owner of a
singleplayer world). Its settings are saved with the world unless noted otherwise.

| Control | Default | Behavior |
| --- | --- | --- |
| Near and Far search interval, all NPCs (ticks) | 10, 60 | The target-search intervals of every NPC that does not set its own on the Target search page. |
| Band searches per tick, all NPCs | 0 | How many distance-band target searches every NPC together may start in one server tick. A search over the limit waits for a later tick; one that has waited a second goes ahead regardless, so no NPC starves. 0: no limit. |
| Apply search intervals to every NPC | | Sets the near, far and band intervals of every NPC in the world back to 0, so each follows the two server intervals: loaded NPCs within a second, the others when they next load, including NPCs spawned from clones saved before. Asks for a second click. |
| Freeze every NPC | No | Holds every NPC still: no AI and no movement, and no flying, driving or manned guns either. It is the switch the Custom NPCs remote calls **Freeze NPCs**, kept in step both ways, but saved with the world. |
| Stay active NPCs at once | 0 | How many NPCs **Stay active at a distance** may keep ticking at once, across every dimension, those nearest a player first. The others wait until a place is free. 0: no limit. |
| Path searches per tick, all NPCs | 0 | How many path searches every NPC together may start in one server tick. An NPC over the limit finds no path this time and tries again later; one that has waited a second searches regardless. Some Custom NPCs goals give up when they find no path, so raise the limit if NPCs stop pursuing. 0: no limit. |
| Health of every NPC (%) | 100 | Every NPC's most health as a share of its own, battle bots included. It applies at once, and a wounded NPC keeps the share of its health it has left. The NPC's own health setting is unchanged. |
| Ammunition use | Each NPC's own switch | **Never used up** makes every NPC fire as if **Use up ammunition** were off, using its weapon's default rounds when it has none. **Always used up** makes every NPC use up its ammunition and switch weapons or stop firing once it has none left. |
| Attack warnings | Grenades only | Marks on the ground where a round an NPC launched will land, as wide as its blast, for players within 96 blocks of that point. The server works the point out from the round's own flight. The marking deepens as the round closes in, flashes just before it lands, follows a grenade that rolls to a stop, and goes with the blast. Rounds that land within half a second get none. **Grenades only** marks thrown grenades; **All explosive rounds** also marks shells, rockets and bombs; **Off** marks nothing. A world that already saved its settings keeps the choice it has. |
| Profile target searches | No | Counts the searches, candidates, full tests and time of each distance band and writes them to the server log every ten seconds. Not saved. |
| Run server benchmark (30 s) | | Also `/flansnpcbenchmark [seconds]` and `/flansnpcbenchmark stop`, for operators and the console. |
| Run client benchmark (30 s) | | Closes the editor first. Also `/flansnpcclientbenchmark [seconds]`. |

The controls are spread over **Target search**, **Ranges of new
NPCs**, **Limits**, **Rules for every NPC**, **NPC census** and **Profiling &
benchmarks**.

The **NPC census** counts the loaded NPCs of every dimension by kind: standard,
AA gun, vehicle, plane and mecha. For each dimension it also shows how many have a
target, how many have **Stay active at a distance** on, how many of those it holds
and how many wait for a place under the limit, and how many rest beyond their
dormant range. When a limit put searches off in the last tick, the page says how
many. **Refresh** counts again.

The **Comparison** tab of **Profiling & benchmarks** shows the latest finished
server benchmark beside the one before it: the mean and 95th percentile server
tick, NPC time per tick and its share of the tick, how many NPCs ticked, path
searches per tick and their time, and target-search time. Each change is green
when it is better and red when it is worse. Compare runs only when about as many
NPCs ticked. A run that was cut short is marked with a star. The tab only knows the
runs finished since the server started; the reports in the logs folder keep the
rest.

The **server benchmark** leaves out a 5 second warm-up, then records every
server tick: its duration, the time spent ticking NPCs, in path searches and in
target searches, and how many NPCs ticked. Its report gives mean, median, 95th
and 99th percentile and maximum of each, the NPC share of the tick, the totals
of each target-search band, and the slowest path searches of 2 ms or more with
the NPC, its position and its goal distance. The **client benchmark** leaves out
a 3 second warm-up, then records every frame: its duration and the time spent
drawing Custom NPCs. It reports the average frame rate, the rate of the slowest
1% of frames, and the NPC share of the frame. It stops early when a screen
opens, the game pauses or the world is left.

Both commands also accept `[seconds] [warmup] [label]`.
Warm-up may be 0 to 60 seconds; the label follows an explicit warm-up value and
may contain spaces. For example, `/flansnpcbenchmark 45 0 busy road` starts a
45-second server measurement without warm-up. The editor buttons and commands
with only a duration retain their 5-second server and 3-second client warm-ups.
Use `status` to see the measured time and remaining warm-up, and `stop` to finish
early and save the partial report. The server command still requires an operator.

The client command also accepts `mark <label>` to record the current frame number
in its text report, for example `/flansnpcclientbenchmark mark first turn`.
Opening chat pauses the client measurement and its clock; chat frames and the
transition back to the world are excluded. Other screens still stop the run once
warm-up has ended. Labels appear in the report and, where they contain suitable
filename characters, in its filename. Raw CSV columns remain the same.

Both write a summary (`.txt`) and the raw per-tick or per-frame figures
(`.csv`) to `logs/wolffsmodnpcs-benchmarks/`. Runs last 5 to 600 seconds. Path
searches are those of every NPC, walking, flying or swimming, and the report says
how many found no path; a call that keeps its current path is not counted. NPC
time includes the path and target searches NPCs start during their tick.

### Armour on scaled NPCs

Flan armour follows the size and offset Custom NPCs gives each body part, so it
fits NPCs with a larger head, a narrower body or shorter legs.

## Tactics

The **Tactics** page, in the Movement section of the **Wolff's Mod** tab and on
the Essentials page of every kind of NPC that moves, chooses how an NPC moves
while it fights at range: with a ranged weapon in hand and **Use equipped
weapons** on, or with a projectile in its **Projectile** slot. It keeps aiming
and firing as it moves. **Custom NPCs**, the default, leaves the NPC's movement
to **AI > Tactical variant**. The movements are **Rush**, **Dodge**, **Surround**, **Hit & Run**,
**Ambush**, **Stalk**, and **None**. Dodge changes to a zig-zag approach for
melee NPCs; Surround closes its circle for melee NPCs and circles at firing
range for ranged NPCs. Ambush seeks cover; Stalk approaches through cover when
the enemy looks away. Rush and None use ordinary attack movement.

Any Flan tactic replaces that variant: the AI page then shows the chosen tactic
and locks the variant button, preserving its saved value for later. The
settings use Custom NPCs' existing AI permissions, editor packets and
save keys. The
upstream scripting methods `getTacticalType`, `setTacticalType`,
`getTacticalRange` and `setTacticalRange` are restored too.
Within melee range, and for an NPC that fights in melee, Custom NPCs decides.

The tactic button only offers the tactics written for the kind of NPC: an NPC
flying as a plane or a helicopter by its **Flight type** counts as that aircraft,
whatever its model.

| Tactic | For | Behavior |
| --- | --- | --- |
| Advance | Soldiers, vehicles, mechas | Closes in to the tactic distance, running while more than twice that far, until it is that close and sees its target, then stands. |
| Hold position | Soldiers, vehicles, mechas, AA guns, helicopters | Stays where it was placed and goes back there when pushed more than 2 blocks away. A target out of range or out of sight does not draw it away. |
| Cover | Soldiers | Fights from cover within the cover radius: a spot its target cannot see into, with a place a block or two aside where it can. It stands in cover for at least a second, steps out to fire, and goes back in to reload (a reload carries on out of sight), when hit, or after 3 seconds; firing from the **Projectile** slot, also between bursts. It looks for new cover when the target can see into the old. Without cover, it advances. |
| Stand-off | Soldiers, vehicles, mechas, helicopters | Keeps between 75% of the tactic distance and 4 blocks beyond it, backing away when the target comes closer and following it when it goes further or out of sight. |
| Bounding advance | Soldiers | Fires standing for up to 2 seconds, then dashes up to 6 blocks closer, and fires again, until it is within the tactic distance. A reload, or the pause between bursts from the **Projectile** slot, is spent dashing. |
| Flank | Soldiers | Swings out 70 degrees to one side of the line to its target, at the tactic distance, and attacks from there as an advancing NPC does. |
| Charge | Soldiers | Runs straight at its target firing as it goes, whatever the distance, and never stops to stand and fire. It takes no cover, neither from fire nor from an enemy that outranges it, and fire that pins it down does not slow it; it still gets clear of grenades. Within its melee range it fights as Custom NPCs says, so a melee range on the Ranged page makes it a bayonet charge. The tactic distance does not apply. |
| Assault position | Soldiers, vehicles, mechas | Takes the points of its Custom NPCs **moving path**, set with the moving path tool, one after another, and holds the last as a holding NPC holds where it was placed. It runs on past enemies beyond its tactic distance or out of sight, and stands to fight those it sees within it. Between fights it walks on along the path and never back: Custom NPCs' **Return to start** and moving type do not take it home. Teams bots and enlisted NPCs follow their squad's orders instead. Without a path of two points or more, it advances. |
| Hold line | Soldiers | Fights from cover as a cover NPC does, but only from cover within the cover radius of where it was placed, and never leaves that ground: without cover there it holds where it was placed, and an enemy that outranges it does not draw it out. Defenders placed along a trench spread along it. |
| Circle | Vehicles, mechas | Drives round its target at the tactic distance, 30 degrees at a time. |
| Strafing run | Planes | Flies at its target firing, carries on past it for the tactic distance (at least 24 blocks) with its guns silent, and comes round for another pass. |
| Orbit | Planes | Circles its target at the tactic distance (at least 16 blocks), firing whenever its guns bear. Every 10 seconds, when at least three quarters of that distance out, it turns in for a gun pass as a strafing plane does, then carries on, guns silent, until it is back out at its circle. A pass lasts 15 seconds at most. |
| Strafe | Helicopters | Keeps its distance as a stand-off NPC does and slips 6 blocks sideways, one way and then the other. |

NPCs alternate which way they swing out, circle or slip, so a group spreads
round its target.

**Wait for the start signal** (Tactics page, off by default) holds an NPC where
it was placed, firing from there, until it carries the entity tag `fmu_go`; from
then on it fights by its tactic, an Assault position route included. Giving the
tag from a command block on a button or a timer sends a whole line at once:

```
/tag @e[type=customnpcs:customnpc,distance=..64] add fmu_go
```

Taking the tag away again sends the NPCs back to wait where they were placed. A
soldier that fights in melee strikes enemies that reach it while it waits.
Teams bots follow their squad's orders instead.

| Control | Default | Behavior |
| --- | --- | --- |
| Tactic distance (blocks) | 0 | How far from its target the tactic keeps the NPC, never beyond its firing range. 0 takes a share of the firing range that suits the weapon in hand: 30% for a shotgun, 85% for a gun whose sight magnifies 3 times or more, 70% for an automatic gun holding 50 rounds or more and for a single-shot explosive launcher, 40% for a thrown weapon, and 60% otherwise, at least 4 blocks. |
| Look for cover within (blocks) | 8 | How far around itself a Cover NPC looks for cover, from the nearest ring outward, a block above and below included. Solid blocks count as cover, glass included. Each search tests at most 48 hidden spots and runs at most every 2 seconds while the NPC has no cover. |

A tactic that keeps its distance also keeps its target that far past its aggro
range, and a plane on a strafing run as far as it carries on past it. With a
tactic other than **Custom NPCs**, an NPC firing from its **Projectile** slot,
such as a vehicle or plane model with its weapon bank, keeps firing while it
manoeuvres; Custom NPCs' own tactical variants still stop it firing while they
move it. **Movement debug** writes the tactic and its step to the server log.

### Return fire

Custom NPCs makes an NPC that is hit target its attacker, but lets the target go
within two seconds once it is beyond the NPC's aggro range, so an NPC could be
picked off from beyond that range without fighting back. The **Return fire** tab of
the **Tactics** page (its other tab, **Fighting**, holds the controls above)
changes that for an NPC whose **AI > On attack** is Retaliate:

| Control | Default | Behavior |
| --- | --- | --- |
| When another enemy hits it | Nearer attacker | Whom an NPC already fighting turns on when an enemy other than its target hurts it, whatever **On attack** says. **Nearer attacker** switches to an attacker nearer than the target, as Custom NPCs does. **Keep target** never switches. **Nearer, by chance** switches likewise, but only by **Chance to switch** (25%) on each hit. **Most damage dealt** switches to the attacker, wherever it stands, once it has hurt the NPC more in this fight than its target has. |
| Remember attackers for (seconds) | 15 | An enemy that hits the NPC, or fires a Flan round close past it, stays its target this long after its last shot, however far beyond the aggro range, as far as NPCs see. A round fired past an NPC that has nobody else to fight makes it turn on the shooter. 0 lets the enemy go as Custom NPCs does. |
| Call out attackers within (blocks) | 0 | NPCs of the same faction within this distance learn of the enemy, whether or not this NPC fights back: each that retaliates remembers it as its own attacker and takes it on unless busy, and one fighting a target it cannot reach turns on the enemy when it can reach that, as a marksman or a vehicle can. Custom NPCs' **Defend faction members** still works beside it, within 32 blocks and only for NPCs that see the fight. Teams bots call out within 48 blocks. |
| Take cover when outranged | Yes | A soldier with a ranged weapon whose remembered attacker is beyond its firing range takes the nearest cover from that enemy within the cover radius, instead of walking up to it in the open. It waits there 2 to 5 seconds, then moves up to the nearest hidden spot at least 4 blocks nearer the enemy that a search a cover radius ahead finds, or, where it finds none, dashes 8 blocks along its path. Once the enemy is within reach its tactic takes over again; with **Hold position** it only takes cover. It checks once a second whether the enemy sees it. |

The Diagnosis page shows these settings and, on its live tab, the enemy the NPC
remembers; **Aim debug** labels it too.

## Driving Flan's driveables

A standard NPC, one without a Flan model, can drive the Flan's vehicles and mechas, and
fly the planes and helicopters, that players place. The controls are on the **Driveables** page, in the Movement section of
the **Wolff's Mod** tab: getting in and driving on the **Boarding & driving** tab, how the NPC flies on the **Flying** tab.

| Control | Default | Behavior |
| --- | --- | --- |
| Drive Flan's driveables | Yes | The NPC gets into a free vehicle, mecha or aircraft nearby, drives or flies it where it would walk and fights with its weapons instead of its own. |
| Look for driveables within (blocks) | 16 | How far around itself the NPC looks for a driveable to get into. |
| Driveables it takes | No enemy's | **No enemy's**: those no player owns, and those whose owner is about and no enemy of the NPC: its faction is not hostile to them and they are not on an enemy Teams team. A battle bot also takes those of a player on no team. The Human preset sets **Nobody's**. **Any free one**: any that no enemy of it rides. **Nobody's**: only those no player owns. A player owns the driveables they placed or first locked with a key. One locked with a key is never taken. |
| Spare vehicle ammunition | No | **Yes** lets the NPC fire the weapons of its seat in a real Flan vehicle, mecha, ship or aircraft without using their ammunition up, as a player in creative mode does. The weapons still have to be loaded: an empty one stays empty. |
| Keep distance (blocks) | 5 | Distance a vehicle the NPC drives keeps to a driveable someone drives, or a vehicle NPC, ahead. 0 ignores them. |
| Cruise height (blocks) | 32 | Height above the terrain ahead a plane cruises and circles at. |
| Attack height (blocks) | 24 | Height above the terrain a plane makes for its target at, before it dives on it. |
| Circle radius (blocks) | 48 | Radius a plane circles at where it has nowhere further to go. A plane parked within it of where the NPC would go stays parked. |
| Plane lands after (s) | 30 | Seconds a plane circles with nothing to do before it lands there. 0 keeps it in the air. |
| Hover height (blocks) | 16 | Height above the terrain ahead a helicopter flies and hovers at. |
| Helicopter lands after (s) | 10 | Seconds a helicopter hovers with nothing to do before it lands. 0 keeps it in the air. |
| Fly home below fuel (%) | 15 | Share of its tank under which an aircraft flies home and lands there, and under which none is taken. 0 flies on to the last drop. |

With the switch on, an NPC on foot looks once a second for the nearest free driver seat
of a vehicle, mecha or aircraft within its range: one that is no wreck, has a fifth of
its hit points left, that **Driveables it takes** allows, and that no enemy of the NPC
rides, by the NPC's faction, the
rider's, because the rider is a monster, or because it is an evil machine's crew,
unless the NPC belongs to the Aggressive faction.
Walking there comes before everything else that moves the NPC, fighting included, and it
gets in once it stands beside the driveable. A driveable it cannot reach within 20
seconds, or finds no path to, it leaves alone for a minute. Aircraft that fly freely in
six degrees and ships built on planes are left to players. An NPC drawn as a Flan model
is a vehicle itself and drives no other, and a crew member keeps its seat.

At the wheel, the NPC drives wherever it would otherwise walk: Custom NPCs and its
tactic still choose where it goes, toward its target, wandering, along its moving path
or back into its wandering range, and the path search still finds the way, which the
driveable follows. After a fight it drives back to where it stood before. An NPC that
stands guard keeps a vehicle, mecha or ship where it is instead of driving it onto its
own post, and a pilot follows the flying settings instead of wandering. A vehicle
steers for a point ahead on that path, turns on the spot when it is tracked, slows for
sharp corners, reaches a goal close behind it in reverse and brakes where the path
ends. The path is searched as wide and high as the vehicle or mecha, up to 3 blocks, so it
does not lead through gaps only a soldier on foot fits through. A ground vehicle's path
also avoids steep grades and soft ground as far as they slow that vehicle down, taking
the road round a hill or a bog where one leads on. A vehicle keeps its
**Keep distance** to a driveable someone drives, or a vehicle NPC, ahead of it: it stops accelerating while it closes in within that distance and brakes
within half of it. Behind one that stands in its way it waits 5 seconds, then drives on
for 10 seconds to find its way round. A mecha walks and steps sideways; with nobody to fight, its torso turns to where it
goes. The engine
starts by itself and the driveable burns its own fuel. A driveable that stops moving
while driven backs away and turns, or jumps for a mecha. A vehicle's next path keeps
clear of the place where it got stuck for half a minute, so that it leads round what
stopped it. After five tries without
getting free, the NPC gets out and leaves that driveable alone for a minute.

An aircraft flies straight to where the NPC's path ends, at the controls a player has,
holding them for part of the time for a partial deflection, and pulls up, wings level,
whenever the ground ahead or below comes within 7 blocks:

The heights, radius, delays and fuel share below are the defaults of the **Flying** tab.

- A **plane** parked with nowhere further to go stays parked. Otherwise it turns towards
  its goal on the ground, rolls for take-off at full throttle with its nose raised 10
  degrees, then cruises 32 blocks above the terrain ahead, banking up to 40 degrees to
  turn. It circles 48 blocks round where it is going once it gets there, round the
  NPC's home when it has nowhere to go. With a target, it flies at it 24 blocks up and
  dives on it from 160 blocks out, firing as its guns bear; it breaks off 24 blocks short
  of the target or 10 blocks above the ground, flies on for 3 seconds and at least 80
  blocks, and comes round for another pass. It lowers its nose when it runs out of
  speed. After 30 seconds of circling with nothing to do it lands where it circles: it
  flies out to a point 128 blocks short of the spot, 20 blocks up, turns in and glides
  down a slope of about 4.5 degrees at 70% of the speed it cruises at, raises its nose
  just above the ground with the throttle closed and brakes on its wheels. It goes round
  again when it overshoots by 48 blocks, and climbs away when the ground ahead rises into
  its way. Landed, it stays parked until it has somewhere to go.
- A **helicopter**, or a VTOL in hover mode, lifts off on its collective and flies 16
  blocks above the terrain ahead, nose down to its goal at up to 10 blocks a second and
  levelling off as it arrives. It hovers facing its target, its nose on it, and lands
  after 10 seconds with nothing to do.

Where driveables need fuel, an aircraft with less than 15% of its tank left gives up its
target and its goal, flies home and lands there, and stays on the ground; the NPC then
gets out. A driveable whose tank runs dry is left once it stands on the ground, an
aircraft gliding in to land first. NPCs take no driveable with a dry tank, and no aircraft
short of fuel.

NPCs with the switch on also crew driveables. One that follows a player, as a Custom
NPCs follower or companion, gets into the driveable its owner rides, a free gun seat
before a passenger seat and a troop hold seat last, and gets out again when its owner
does. A player driving a troop transport who holds the recall key also takes the NPCs
following them that wait near its deployment point aboard the hold; they get out there
again with the deploy key. Any other, with no
driver seat it may take nearby, gets into a free gun seat of a driveable an ally of it
drives: the player it follows, a player on its Teams team or one its faction is friendly
to, or an NPC of its faction or Teams team. It gets out once the driveable has gone 5
seconds without a driver. A gunner mans its seat's gun against its target, within 3
degrees, within its firing range (at least 48 blocks) and with nothing solid in the way,
and leaves its own weapons be; a passenger fights with its own. Teams bots crew by the
Teams rules instead.

The NPC fights with the driveable's weapons and never with its own. It turns the
turret, or a mecha's arms, to its target and fires each weapon once it points where its
rounds meet the target, within 3 degrees, within the NPC's firing range (at least 16
blocks, 96 from an aircraft) and with nothing solid in the way, with the driveable's
ammunition. It leads a moving target and allows for the drop of the rounds loaded as the
**Aiming** page says: **Lead moving targets**, **Track target motion** and **Gravity
compensation**. It follows how its target moves itself, so players, whose motion the
server does not know, are led as well. A bomb is dropped once, carried on at the
aircraft's speed and falling as it does, it would come down within 4 blocks of the
target, from at least 4 blocks above it. A mecha's hand guns are pointed straight at the
target. Without a target, a vehicle's turret comes back to the front. Turning the switch off gets the NPC
out of a driveable it got into by itself; one it was put in, it only stops driving. The
pilot of an aircraft with less than a fifth of its hit points left bails out; an NPC
that gets out, or is thrown out, more than 4 blocks above the ground opens a parachute,
its own first, or floats down when no parachute tool is loaded.

## Carried parachutes

An NPC that carries a Flan parachute tool, in a hand, its projectile slot or its
inventory, opens it as a player would: once it has fallen 3 blocks with more than
4 blocks still below it, whether it walked off a cliff, was thrown or jumped from an
aircraft. Opening it spends one of the tool's uses, so a single-use parachute is gone
afterwards. Under the parachute, an NPC with a target steers toward it. NPCs drawn
as Flan models and flying NPCs never open one. Class loadouts put a class's
parachute in the inventory; the pilot and paratrooper classes of the bundled WW2,
Warfare 44 and Wolff Germany packs carry one.

## Choosing a model

The Custom NPCs entity model picker groups
Flan models into folders at the top of the list:

- Flan AA Gun
- Flan Mecha
- Flan Plane
- Flan Vehicle
- Flan Ship
- Flan Soldier, see [Flan's Soldiers](#flans-soldiers)

Ships use the same classification as **FMU: Ships**: water-only boats and legacy
plane-based ships with disabled flight controls, plus definitions marked `EpicShip`.
Their models appear only in Flan Ship, while amphibious vehicles stay in Flan Vehicle
and seaplanes stay in Flan Plane. Existing NPCs and presets retain their model IDs.

Click a folder to see the content packs containing that kind of model, then click
a pack to see its models. Click a model to select it and update the preview. The
first row, `..`, goes back one level without changing the selected model.
Models within each pack are sorted by their translated full names, ignoring case
and using natural numeric order (for example, 2 before 10). Selecting a model or
paintjob preserves the list's scroll position; entering a folder starts at the top.
Going back with `..` restores the parent list's previous scroll position at every
level, including returning from paintjobs to the pack's models.

Hovering over a list entry whose name is shortened shows its full
translated name in a tooltip. This also applies to content-pack, paintjob and
soldier-folder entries, including search results.

Models with additional paintjobs open one more level containing `Default` first,
followed by all paintjobs in ID order. Opening that level previews the
default variant; choosing a paintjob updates the skin and saves the variant with
the NPC and its presets. Paintjobs use the NPC's selected skin with ordinary
rendering on both maintained versions.
Models with only their default appearance are selected directly.

Flan AA gun, mecha, plane, vehicle and ship model entities always
use ordinary rendering. Their **Basic Limited Renderer** toggle is hidden, and
saved or scripted attempts to enable it are ignored. NPC size, skins, tint,
overlays, vehicle animation and rendering optimizations remain available. Class
loadouts use ordinary human NPC models and retain Custom NPCs' renderer choice.
Existing Flan NPCs or model presets saved with simple rendering enabled migrate
to ordinary rendering with Size **5**, preserving their previous unscaled model
size. NPCs already using ordinary rendering retain their configured size.

Flan previews are centered and fitted to the available preview area with a margin,
using the model's rendered geometry, entity dimensions and all driveable part
collision boxes. The rotation slider remains available. Large ships, wide wings
and tall mechas no longer share the fixed zoom of ordinary NPC previews. Preview
framing does not change the NPC's saved size or world collision.

Flan NPC name holograms are raised above the estimated model top, using the same
geometry and collision bounds, plus the NPC's entity height. NPC size and renderer
offsets are included. The usual name visibility, faction colour, title layout and text size
remain controlled by Custom NPCs. This changes the label's rendering position,
not the NPC's hitbox.

Search applies to the current list and clears when navigating between folders.
Other Custom NPCs entity models remain available in the top-level list.

This changes how models are listed; existing NPCs and presets keep their model
IDs. Skin selection, model settings and saving continue to use Custom NPCs.

### Flan's Soldiers

The **Flan Soldier** folder dresses an NPC as a class of a Flan's team. It opens
**Content pack > Team > Class**: the packs that define teams, a pack's teams in
alphabetical order, then a team's classes in the order the team lists them. `..`
goes back one level and restores the parent list's scroll position, as in the
other Flan folders.

Classes with multiple `SkinOverride` textures open another level,
listing the skins in definition order, like vehicle paintjobs. Opening the class
previews its first skin; choosing another row previews and records that skin.
`..` returns to the class list and restores its scroll position. Classes with
one or no skin remain direct selections.

Selecting a class sets the NPC's appearance and records the selection:

- The model becomes the default human, and the skin becomes the class's
  `SkinOverride` texture.
- A skin in the old 2:1 layout (64x32 and its HD multiples) selects Custom NPCs'
  64x32 human model instead, which draws that layout correctly.
- A class without a skin, or whose texture is missing or is not a player skin,
  keeps the NPC's current skin.
- The team and class are saved with the model, including in clones and presets.
  Choosing any other model, or **Reset To NPC**, forgets them.

The selected skin is saved with the team and class and is reused
by **Apply class loadout**. Older saved selections use the first skin, as do
selections whose skin index no longer exists. Players using the class in Teams
receive a random skin on each class application or respawn; NPCs retain the
builder's explicit choice.

The **Apply class skin** toggle, shown inside the folder and while a class is
selected, is on by default. Turned off, selecting a class or applying its loadout
keeps the NPC's current skin, and the human model that skin fits; the class is
still recorded. The setting is the builder's own, lasts until the game is closed
and is not saved with the NPC.

**Apply class loadout** is a Yes/No toggle, on by default:
selecting a class also equips its loadout. Set it to No to keep the NPC's
equipment. Turning it on also equips the currently selected class. The naming
controls described under [Soldier names](#soldier-names) operates independently.

While a class is selected, the preview wears the class loadout described below,
so you can see what the NPC would carry. Until the loadout is applied, the NPC
in the world keeps its own equipment, and after applying it the preview still
shows the class loadout rather than later changes made by hand.

While a class is selected, the picker also offers **Apply class loadout**. Applying it sets
the class skin again, with the human model that fits it, in case the skin was changed since the class was
chosen; a class without a usable skin leaves the current skin alone. The model and skin are saved to the
server at once, as when the picker is closed. It then asks the
server to clear the NPC's armour, weapon and inventory slots, then to equip:

| Slot | Item |
| --- | --- |
| Armour | The class's piece for each slot, or the team's where the class names none, as for a player joining a round. |
| Main hand | The first eligible weapon in `AddItem` order after reserving the first throwable for the projectile slot: a handheld Flan gun, Flan melee weapon, additional throwable Flan gun, or supported vanilla/modded weapon. Flan guns retain their attachments and default ammunition. |
| Off hand | A shield, or a second gun only when it is the same weapon as the main-hand gun, for dual wielding. Whichever the class lists first. |
| Projectile | The first ammunition the main-hand gun loads, so that it can reload. Without any, or without a gun, the first grenade or thrown weapon. |
| Inventory | Every other starting item, in the order the class lists them: other guns and their ammunition, spare magazines, grenades, tools and food. |

A class leaves the NPC's [tactic](#tactics) alone:
it stays on **Custom NPCs** unless another one is chosen by hand.

A deployable gun, such as a tripod machine gun, is never held: when a class
lists one first, the NPC holds the next eligible weapon instead, and the deployable gun is
carried in the inventory. Melee weapons qualify when their main-hand damage exceeds
an empty hand's damage; supported non-Flan ranged weapons include bows, crossbows,
tridents and items integrated through the NPC weapon adapter. Shields still go in
the off hand. The first Flan grenade or throwable gun has priority for the projectile
slot; additional throwable guns can be held in the main hand. A class with no
eligible main-hand weapon leaves that hand empty.

A throwable Flan gun in either the main hand or the projectile
slot launches the same recoverable weapon entity as a player's throw, using its
throw damage, velocity, spread, charge time and cooldown. With **Use up ammunition**
enabled, the NPC consumes one weapon only after the entity enters the world,
retaining its item data in the projectile, and refills empty equipment slots from
inventory. With it disabled, the source stack stays intact and the thrown weapon
cannot be recovered in survival. When the main hand holds a melee weapon or is empty, the NPC can throw
from the projectile slot while retaining its held equipment; a held ranged weapon
takes precedence. Ballistic aiming and target leading use the thrown weapon's
flight physics, and the throw-sound option controls its native sound.

With **Weapon animations** enabled, native item throws temporarily show the
throwable gun or grenade in the NPC's main hand during wind-up. The throwing arm
uses the player's over-shoulder throw pose, including the throwable gun's
throwing item-model variant; a held off-hand shield keeps its own pose. Grenades
wind up for 10 ticks, and throwable guns use their configured `ThrowChargeTime`.
The original main-hand item reappears immediately after the throw or cancellation.
While a throwable gun's cooldown runs, an NPC with a usable melee weapon closes
in and attacks in melee; it can throw again when the cooldown expires. Grenades
retain their ranged behavior. A held gun's ongoing reload continues if its target
dies, disappears, moves into melee range, or the AI tasks are rebuilt; it finishes
once as long as the NPC keeps the same weapon.
Losing the target, moving out of firing range, or dying clears the display too.
This is a synchronized visual substitute: inventory, saved equipment and death
drops always retain the actual held item. A client that starts tracking the NPC
during wind-up receives the current display through normal entity data.

`AddItem` order decides the primary weapon even when a later weapon is a gun or
does more damage. For example, `romanGladius` before a gun equips the gladius;
`romanSpear` before `romanGladius` equips the spear.

A different second gun is never held in the off hand; it is carried in the
inventory with its ammunition. The inventory is the nine slots Custom NPCs lists
as the NPC's drops, so the NPC also drops these items when it dies, with the
default chance. Items beyond the nine slots are left out. The button replaces
whatever the armour, weapon and inventory slots held before, including their
drop chances.

The server then runs all three [equipment imports](#import-equipment-statistics),
so the NPC's Custom NPCs melee, ranged and resistance statistics match the new
equipment. The request is refused unless the player is editing that NPC with the
NPC wand in hand and holds the Custom NPCs `npc.inventory` and `npc.stats`
permissions. The result is reported in chat. The button can be pressed again at
any time, for example after emptying the NPC's inventory by hand.

For Forge 1.20.1 repository development runs in IntelliJ, regenerate the launch
configurations with `gradlew genIntellijRuns` after updating the NPC module. The
generated runs build all IntelliJ modules before launch, including the separate
NPC module. A main-module-only build can leave stale NPC classes alongside an
updated mixin configuration and fail with a missing mixin class.
The launch arguments must include `--mixin.config wolffsmodnpcs.mixins.json` as well as
the main mod's mixin configuration; otherwise the picker shows the original flat
model list. NeoForge 1.21.1 loads the NPC mixin configuration from the module's
`neoforge.mods.toml`, so its development runs need no extra launch argument.


### Optional steering and traffic policy

The existing **Driving > Steering** tab includes **Steering build-up (ticks)**
and **Stationary turning**. Build-up defaults to 0 (immediate steering); 1–100
sets the time to build from zero to maximum yaw rate. Changing steering direction
unwinds the previous rate before building the opposite turn. Current physical yaw
and rolling-radius limits always apply, and idle/reset clears steering momentum.
This changes the NPC controller, not the vehicle definition or a driven Flan vehicle.

Stationary turning defaults to **Allow for tracked vehicles**. **Require rolling**
also applies the rolling-radius limit to tracked NPCs. Wheeled vehicles always
require rolling. These limits also apply to recovery turns; the legacy slow-crawl
pivot is not introduced.

**Driving > Traffic** groups the existing following distance with **Traffic brake
gap (0.1 block)**. Brake gap 0 retains half the following distance; values 1–320
request zero throttle at an edge-to-edge gap of 0.1–32 blocks, capped at the
following distance. The throttle limit rises from zero at this gap to full at the
following distance. Following distance 0 disables traffic checks.

The gap is a braking threshold, not guaranteed final separation. Braking takes
time, traffic is sampled every 10 ticks, and recovery maneuvers bypass traffic.
Width-aware detection and the forward cone remain; leader-speed matching is not
added. These options require NPC driving and preserve defaults for old saves.
They have not been benchmarked or acceptance-tested in a running game.

Association generation defaults to **male**, independently of the NPC Name menu's
current gender. Optional `teamGenders` and `classGenders` maps accept `male`,
`female` and `mixed` (equal male/female probability). A class gender overrides its
team's gender; otherwise the team value applies, then male. Gender and list
inheritance are independent, so a female-only class can reuse its team's list:

```json
{
  "teams": { "gign": "wolffsmodnpcs:french" },
  "classes": {},
  "teamGenders": { "gign": "male" },
  "classGenders": { "myFemaleClass": "female", "myMixedClass": "mixed" }
}
```

These options supply the default for requests without an explicit gender; the
model picker's Male/Female choice overrides them when Apply is pressed. They do not alter the
NPC Name menu's own gender selection. Serial and fixed-name generators ignore
gender. GIGN now inherits the bundled modern `french` pool; existing server
configs need its association merged manually, followed by a restart.

Team/class IDs and gender-map keys are matched without case sensitivity, as Flan
normalizes loaded shortnames to lowercase. Existing mixed-case source IDs remain
valid. Entries that differ only by case within the same map are rejected as duplicates.

## Combat survival and vehicle tactics

Ordinary Custom NPCs and Teams bots share cover under fire, hiding to reload, withdrawal from known ineffective vehicle engagements, collision evasion, ally spacing and opportunistic anti-tank flanking. These change decisions and positions without modifying health, armour, damage, accuracy or movement speed. Unknown hull protection is not treated as immunity, and directly targeted occupants are not assumed protected.

Open **Wolff's Mod > Tactics > Survival**, **Movement limits** and **Vehicle tactics**. **Equipment > Choose weapon for target** lets a soldier exchange actual carried weapons when a materially better one is available, while respecting ammunition supply, reloads and firing recovery.

| General-purpose default | Value |
| --- | --- |
| Shared survival switches and adaptive vehicle combat | Enabled |
| Additional combat movement | Local, within 24 blocks |
| Withdrawal step | 16 blocks |
| Preferred ally spacing | 3 blocks |
| Health retreat threshold | 30% |
| Allied attacker call-outs | 24 blocks |

The local anchor follows an owner, uses home for Return to start, or starts where the engagement began. Hold forbids additional movement; Free allows longer manoeuvres for independent NPCs. Explicit Hold tactics remain stationary. Saved choices remain respected. Balanced, Cautious and Aggressive profiles fill in behaviour settings only, with individual controls still editable.

### Advancing under fire

Infantry do not pursue airborne targets along the ground. They retain their orders
or hold nearby, while **Prefer suited targets** reserves fire for engagements
within weapon range with a plausible projectile intercept and no known impenetrable
hull plate. Landed aircraft remain ordinary targets. Hand grenades are not thrown
at airborne aircraft.

With **Take cover under fire** enabled, incoming aircraft fire and visible nearby
attack approaches temporarily interrupt travel. Soldiers favour concealment from
the approach with a nearby roof, or move sideways out of the approach corridor
when no cover is found. They stay sheltered for five seconds after the last
observed danger before resuming their orders. Explicit movement limits and Hold
tactics remain respected. Unrelated level flyovers do not trigger this response.
Teams infantry report these attacks for fighter interception and for nearby AA
or manned emplacements with a visible target inside their firing arc. Reports
retain the last reported position; hidden aircraft are not tracked. The attack
priority expires after five seconds without a fresh attack report.

**Wolff's Mod > Tactics > Advancing** controls infantry with equipped ranged
weapons and the default Custom NPCs **Rush** variant. **Advance under fire**
is enabled by default. Soldiers retain their battle destination, ordinary medic
or support duty, or followed owner while fighting. With Return to start, home
remains their movement anchor. Independent soldiers without an order approach
a visible or remembered enemy to their weapon's preferred distance, within their
existing local movement limit. Explicit Flan tactics and specialist Custom NPCs
variants keep their own movement.

Soldiers favour cover that makes progress toward their destination, sprint short
bounds if **Can sprint** permits it, and stop to aim and return fire. Reloads can
be spent repositioning. Once inside an assigned objective or defensive area,
voluntary combat movement stays inside it; authored defensive posts outside the
area remain valid. Ordered travel can cross successive local areas, while
unassigned pursuit retains its engagement anchor. Health retreat, collision
evasion and withdrawal from ineffective vehicle engagements take precedence.

| Behaviour profile | Advance per bound | Fire between bounds |
| --- | --- | --- |
| Balanced / individual defaults | 6 blocks | 40 ticks (2 seconds) |
| Cautious | 4 blocks | 70 ticks (3.5 seconds) |
| Aggressive | 8 blocks | 20 ticks (1 second) |

Both values remain editable. **Cover advancing allies**, also enabled by
default, keeps an infantry soldier firing while an allied NPC within 16 blocks
bounds against the same target, provided the covering soldier sees the enemy,
can reach it with its weapon and is not reloading. It uses ordinary weapon shots,
ammunition, cadence and aim. Pinned soldiers can dash into cover, including cover
ahead, but do not start an exposed advance. These behaviours also apply outside
Teams rounds. Terrain and unavailable routes can still prevent progress.

### Vehicle tactics

Vehicle NPCs choose useful main weapon groups, keep spacing against infantry and try short lateral firing positions before closing on a blocked shot. NPC drivers receive corresponding positioning and weapon choices for real Flan vehicles. Independent seat guns can search without a main vehicle target; empty seats still require the existing unmanned-firing permission.

With adaptive vehicle combat enabled, each model weapon bank uses compatible ammunition: MG ammunition in the projectile slot cannot replace the cannon's shells. MGs hold fire when their current round cannot penetrate either the known hull or turret plate facing them, including turretless hulls and when an independent gunner targets shielded crew inside an NPC vehicle. When targeting a rider of a real driveable, they check the actual vehicle part between their muzzle and the rider; exposed occupants and unknown protection remain eligible. Independently aimed MG gunners can take another suitable enemy, such as infantry, while the cannon keeps its vehicle target; every gun still waits for its actual barrel to align. After three confirmed frontal shell impacts stopped by hull or turret armour, a ground vehicle tries reachable waypoints around the target toward its side. A successful penetration, another target or thirty seconds without a failed hit clears that memory. Generated Teams bots use Wandering rather than Standing, including bots already saved in an active battle; enlisted NPCs and seated crew retain their movement settings. An NPC explicitly set to Standing remains stationary. Hold orders, local roaming limits, terrain and available paths still govern movement. These behaviours are enabled for ordinary NPCs as well as Teams bots.

The bot editor Rules page can temporarily apply a behaviour profile for a battle or use each NPC or clone's own settings. It does not overwrite the saved clone. The Diagnosis page shows evade, retreat, hide, peek, flank or spacing movement. Cover searches are bounded, try another candidate after a route fails, and use last reported positions for unseen attackers. Terrain, speed and movement limits can still prevent escape.

## Deployable and AA guns

**Man deployable and AA guns**, under **Movement > Boarding > Boarding**, is enabled by default for ordinary soldier NPCs, including those outside a bot battle. During combat they look within 16 blocks for a free placed deployable or manually operated AA gun that can engage their target. They can also place a carried deployable gun on suitable nearby support. Vehicle NPCs and their assigned crews do not use this behavior. **Drive Flan's driveables** remains a separate setting, enabled by default. Explicit saved choices are preserved.

The operator walks to the gun, observes its firing arc, line of sight and allied soldiers in the line of fire, and fires with the mount's native cadence and reload timing. Handheld attacks stop while mounted. After five seconds without a usable target, or when the feature is disabled, the NPC leaves. Sentry AA guns keep their existing automatic behavior.

Ammo follows the handheld weapon policy. With **Consume Ammo** on, compatible carried magazines transfer into the gun and run out normally. With it off, carried ammunition is copied; if none fits, **Default Ammo** supplies the gun's default ammunition. These temporary magazines still simulate reloads, but never become saved or dropped ammunition. Disable **Default Ammo** to require an ammunition template in the NPC's inventory even with infinite ammunition.

Teams and skirmish bot settings additionally expose **Deployable and AA guns** in the Combat page. It defaults to on, including for older rounds and presets. `/teams ai round <round> emplacements off` disables the behavior for a round; `on` enables it. An individual NPC's own switch must also be enabled.

### Allied player priority

An allied player who right-clicks an NPC-occupied seat or uses the change-seat key gets priority: the NPC moves to a free gunner/passenger seat, or gets out if none is available. The same applies to deployable and manually operated AA guns. Entry permissions, locks and cancellable seat-entry events still apply. Players and enemy NPCs are not displaced. A displaced NPC waits before boarding again and avoids immediately reclaiming the same vehicle or gun.

**Players deploy into my seat** is enabled by default. It additionally allows allied players using Teams vehicle-spawner deployment to take this NPC's seat in a real Flan driveable or AA gun. Teams bot settings offer **Player seat deployment**, also on by default, and `/teams ai round <round> playerseatdeployment off` disables that takeover for the round. Turn the individual NPC setting off to prevent deployment takeover outside bot configuration. Direct mount requests and seat cycling retain player priority independently of this setting. Deployment previews and selection never move an occupant; the server rechecks availability when the player actually respawns.

### Mecha arms, addons and drivers

Mecha-model NPCs synchronize both arms: the best sword goes on the right, and the equipped ranged gun or a spare hand tool goes on the left. A single tool is never duplicated across both arms. With **Type properties** enabled, carried mecha addons supply fall-damage protection, automatic repair in health points per second, light and darkness effects, and landing block damage. Removing the addon or disabling inheritance removes its effect. Landing damage respects driveable block breaking, mob griefing and protection events. Inherited stomp sounds follow the model's authored walking cycle; custom Step sounds retain their own behaviour.

NPCs driving real mechas use sword arms at their effective reach, keep semi-automatic guns cycling and finish each burst before starting another. Sword mechas close for melee rather than keeping vehicle engagement spacing; ranged mechas use their configured firing range without the generic 16-block minimum. Drivers jump for raised path nodes and obstacles before stuck recovery, and use installed rocket packs to reach higher routes while fuel lasts. An effective mining tool clears reachable obstacles through the normal mining system when block-breaking rules permit; protected or unbreakable obstacles still lead to normal recovery and eventual abandonment.

## Trader stock

A Custom NPCs trader can limit how often each offer is sold, as a quartermaster
with a few vehicles or a crate of ammunition would. The trader setup page has a
stock field to the right of each offer: empty sells without limit, a number sells
that many before the offer is sold out. **Restock (min)** fills every offer up to
its limit again after that many minutes of game time; 0 never does, so a sold-out
offer stays sold out until its limit is changed.

Buyers see how many of a limited offer are left in its corner, and a sold-out offer
is dimmed. The line below the offers tells what is left of the offer under the
cursor, or when it is back. Traders that share a market sell from the same stock.
Changing a limit fills that offer up to the new limit at once.

## Skin overlay layers

Besides Custom NPCs' one overlay texture, an NPC can have up to eight overlay
layers, drawn over its skin in order: a faction insignia, a rank or camouflage on a
skin that soldiers share, for example. The **⋮** button beside the **Overlay** field
on the Display page opens them. Each layer has:

| Setting | Default | Behavior |
| --- | --- | --- |
| Texture | none | Resource location of the texture, laid out as a skin, such as `customnpcs:textures/overlays/goggles.png`. |
| Glowing | Yes | Drawn at full brightness and added to what is below it, as glowing eyes are. **No** blends it over the skin by its opacity and the light. |
| Colour | `FFFFFF` | Tint in hexadecimal. |
| Opacity % | 100 | How opaque the layer is; a glowing layer is dimmed instead. |
| Size % | 100 | Size against the model. Above 100 it stands off the skin, as armour does. |
| Offset X Y Z | 0 | Moves the layer, in sixteenths of a block (-32 to 32). |
| Scroll X Y | 0 | Scrolls the texture across the model, in hundredths of the texture a second. |
| Texture size % X Y | 100 | How large the texture is on the model; at 50 it repeats twice. |

Layers are drawn on every model Custom NPCs' own overlay is drawn on, are saved and
cloned with the NPC and are seen by every player.
