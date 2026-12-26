## Troop transports and evil machines (API 2.4)

`IDriveableType.getTroopCapacity()` gives the size of a driveable's troop hold and `getTroopBotType()` the bot type it starts full of. The hold's seats come after every authored seat; `ISeat.isTroopHold()` and `FlansEntityTypes.isTroopHold(type, seat)` tell them apart. Their riders are hidden and shielded, players never take them, and a rider that gets off a physical driveable's hold is put down at the deployment point, which `FlansEntityTypes.getTroopDeploymentPoint(type)` gives in the frame of `WeaponMount.position()`. `FlansDriveables.getFreeTroopRoom(entity)` says how many more soldiers the hold takes, since a placed transport's hold can be full of troops it only counts while its seats are free. `FlansDriveables.addTroopBoardingRule(rule)` lets other entities board a player's hold with the recall key, besides that player's bot soldiers.

`FlansDriveables.addSparedAmmunitionRule(rule)` (API 2.5) lets entities the rule accepts fire a driveable's weapons without using their ammunition up, as a player in creative mode does: the driver's banks, the gun of the seat they man and the guns in a mecha's hands. The rounds still have to be loaded. Register it once while the mod loads; it is consulted on the server.

`IDriveableType.isEvil()` and `getEvilRange()` describe crewless AI machines. `FlansDriveables.isEvil(entity)` is true for such a machine, its seats and its hidden crew, an invisible monster riding its driver and gun seats that other mods can target to fight the machine. `FlansDriveables.addEvilSparedRule(rule)` keeps evil machines from aiming at the entities a rule accepts. All of these are readable on either side after content loading; rules are registered once while the mod loads and run on the server thread.

## Aircraft damage and crashes (API 1.22)

`AircraftDamage` describes what is left of the parts that keep an aircraft in the air, each as a share of its hit points from 0 (lost) to 1 (whole or absent). `FlansAircraftCrashes.crashMode(damage, mode)` says how it comes down (`CrashMode`), or `NONE` while it still flies; `wreckMode` never returns `NONE`, for an aircraft nobody flies any more. `crashMode(entity)` reads a Flan's aircraft directly. `thrustFraction`, `vibration` and `fallLift` expose the progressive damage model, and `realisticDamageEnabled()` mirrors the server's `enableRealisticAircraftDamage`.

To bring anything drawn as an aircraft down the way Flan's aircraft come down, start with `CrashMotion.of(velocity)`, call `fall(motion, attitude, mode, lift, gravity, mirrored)` each tick and apply the returned world-space rotation vector (axis by the right-hand rule, length in degrees) with `rotate`. `DriveableAttitude.of(heading, pitch, roll)` builds an attitude from angles, and `heading()`, `pitch()` and `roll()` read them back. Everything but `crash(level, position, radius, water)`, which shows a fireball or a splash to nearby players on the server, is a pure function safe on either side.

## Automated mecha controllers (API 1.21)

`ISeat.getDriverMeleeProperties(secondary)` describes an intact sword arm; `getDriverMiningReach(secondary)` describes an intact mining arm. Primary is the left arm, secondary the right. Tool origins and directions are available through the existing driver weapon queries, using the operator's eyes for tools. `canDriverMineBlock(secondary, position)` checks tool effectiveness, hardness and server rules; actual mining still uses protection events. `getDriverMiningProgress(position)` reports accumulated mining progress, and `aimDriverWeapon(secondary, target)` aims from the selected arm or weapon origin. Automated mining respects both driveable block breaking and mob griefing.

`getDriverTriggerState(secondary)` supplies `WeaponTriggerState` with `HELD`, `SEMIAUTOMATIC` or `BURST` mode and whether a burst is active. Release a held trigger when `needsRelease()` is true, then press again when safe. Keep automatic and spinning weapons held; never restart an unfinished burst. `hasDriverRocketPack()` reports installed mecha flight equipment; physics still enforces fuel and damage. `MechaWalking.toward(off, distance, arrival)` gives shared torso-relative movement controls, with angles clockwise in degrees and distances in blocks.

`FlansEquipment.isMechaHandTool(stack)` distinguishes tools from upgrades. `getMechaUpgrades(stacks)` combines passive fall protection, landing damage, repair, light and darkness effects without consuming or modifying stacks. Flags combine by OR; repair and light take their maximum. Model entities can expose synchronized light through the default `IMechaEquipment` light and darkness methods. `FlansEntityTypes.getMechaGait(type)` supplies authored stomp timing, and `applyMechaLanding(entity, type, force, descent)` applies protected landing block damage using pre-landing vertical velocity in blocks per tick. Gameplay mutations run on the server thread.

## Grenade devices (API 1.21)

`FlansGrenadeDevices` exposes grenade-based mines, remote charges and supply bags.
`properties(stack)` and `properties(entity)` return optional trigger radii in blocks,
arming delay in ticks, remote-control status and supply-bag status. `find(level, box)`
returns loaded devices without loading chunks; `radii(entity)` reads their detonation
reach. `ownedBy` compares the saved owner UUID even before owner resolution after
loading, while `owner` returns the resolved living owner when available.

`place(operator, stack, support, facing, sound)` validates a loaded solid support,
free space and 4.5-block reach, then creates a stationary device facing the supplied
world direction. It does not consume the item: consume one only after success.
`canDetonate` and `detonate` restrict remote detonation to a live owner's armed charge
in the same level. These operations do not judge enemies or protect nearby allies;
that policy belongs to the addon. Mutations require the server thread.

`needsSupply(bag, recipient, weapon, ammunitionNeeded)` accepts a carried stack or
deployed entity and previews useful healing, effects or permitted rearming.
`useSupply(entity, recipient, weapon, receiver)` requires three-block reach for
non-player recipients and consumes one bag use only after an actual benefit.
The receiver must store the whole offered fresh ammunition stack before returning
true; false refuses it. Effects are copied; active effects are refreshed only when
weaker or below half the authored duration. Ammo follows `AllowRearm`, `NumClips`
and the gun's ammunition-slot count. Remaining bag uses survive saving.

A living machine may implement `IProximityTarget` and return true from
`flansmodultimateDriveableProximityTarget()` on the server thread to use vehicle
fuses instead of infantry fuses. NPC Flan models implement this automatically.

## Grenade purpose (API 1.20)

`FlansProjectiles.getGrenadeProperties(stack)` returns an optional `GrenadeProperties`
with the definition's primary `use` and additional `effectRadius` in blocks. Read it
on either side after content loading. Non-grenade items return empty. Classification
uses behavior rather than names or particle colors: explosives, incendiaries,
flashbangs, smoke, effect-bearing gas, placeable devices, remote charges and utility
items. Placeable and remote devices need separate placement or detonation logic;
utility includes supply bags, thrower-attached devices and grenades without an
automatic fuse or impact trigger. Proximity triggers take precedence over effects.
The effect radius covers flash and persistent smoke effects; combine it with
`getDetonationRadii` when checking safety. Mixed explosive/smoke grenades retain
their offensive purpose. This query does not decide targets or spawn anything.

## Model ground attitude (API 1.20)

`FlansEntityTypes.sampleTerrainAttitude(entity, type, modelToWorld, scale, current)` samples collision shapes below a driveable model's authored wheels and returns a `TerrainAttitude` with nose-down pitch and right-down bank, in degrees, and model lift in blocks. Call once per server tick on the level thread. The callback maps preview points (blocks, Y up, forward -Z, right +X) into world positions using the current pose, lift, resting height and body offset. `scale` is the additional entity scale; the sampler already applies the definition's horizontal `ModelScale` and preserves legacy unscaled wheel-anchor heights.

The result uses the normal driveable suspension angle limits and smoothing, `WheelSpringStrength` and `CanRoll`. Without sampled support, unloaded terrain or free fall retains the previous pose; a grounded hull eases level. Unsupported definitions, definitions without wheels and unusable scales return level. Sampling does not load chunks. The caller owns yaw, vertical movement and synchronization. NPC ground vehicles apply the result before solving their shot, and use the same tilted transform for model rendering, muzzles, turret and seat-gun aiming, crew seats and part hitboxes.

`FlansEntityTypes.sampleTerrainSupport(entity, type, modelToWorld, scale, current)` also returns the wheel footprint in a `TerrainSupport` record, alongside the same attitude. Its `WheelSupport` reports the grounded and total wheel counts, their supported share, and a horizontal world-space vector from the supported wheels toward the hanging ones. `UNKNOWN` means no usable sample and reads as fully supported. Tilt looks ahead along movement, while support samples where the wheels currently stand. Call this method instead of sampling twice when both results are needed. The NPC module owns the response: a ground vehicle with less than half its wheels supported slides toward its overhang, and one with no wheel support drops off its remaining central collision support.

## Vehicle spawner cooldowns (API 1.19)

`FlansTeams.isVehicleSpawnerReady(TeamsSpawner)` resolves the live plate and checks its shared cooldown on the server thread. It returns false for missing, removed or mismatched plates and off the server thread. Check it immediately before addon deployment; snapshots do not retain live readiness. Ownership, `npcPolicy()` and placement still need separate checks.

After a successful addon vehicle spawn, immediately call `FlansTeams.recordVehicleSpawnerSpawn(TeamsSpawner)` on the server thread. This starts the same configured delay used by template vehicles. Failed attempts must not call it. The shared timer runs even when a plate has no item templates, is persisted with the plate, and blocks NPC deployments in both deployment modes. Failed template attempts do not consume the shared cooldown.

## Blood effects (API 1.18)

`ILivingVisualEffects.flansmodultimateBloodEffects()` opts a living entity into
airborne wound puffs, severe-injury spray and temporary ground splatters. It defaults
to `false` and is queried on the server thread. Players participate automatically;
the Teams `bloodEffects` rule must also allow blood. Only accepted positive damage
produces wound feedback. Heavy damage over 40 HP, vehicle impacts and lethal blasts
can produce spray when the victim is not riding. A fatal heavy hit does not also
produce another death splatter. These are cosmetic effects without ongoing bleeding.

## Firing effects (API 1.18)

`FlansProjectiles.firingEffects(shooter, weapon, origin, direction, scale, heavy)`
broadcasts one successful mounted shot's smoke and casing ejection. A heavy cannon
shot also gets the layered Nu bloom, muzzle core and sparks. Call once per fired
barrel on the server thread, after launching successfully, independently of authored
shooting particles. `weapon` is the gun definition or `null` for a platform barrel;
`origin` is the world muzzle in blocks, `direction` is its outward direction, and
`scale` is a positive size multiplier. It never consumes ammunition or deals damage.
The NPC module calls this API for its model barrels; NPC policy and transforms remain
inside the NPC module. See [Particle effects](ParticleEffects) for legacy names.

`IDriveableType.hasCartridgeEjection(secondary)` identifies gun and shell banks
where cartridge effects are suitable. It excludes missiles, bombs and mines.
Read it on either side after content loading; `secondary` selects the weapon bank.

## Model entity knockback (API 1.17)

`FlansEntityTypes.scaleExternalImpulse(type, impulse)` weighs a velocity change in blocks per tick against the definition's effective impulse mass. It accepts driveable and AA-gun definitions and shares real vehicles' mass fallbacks, dead zone, `vehicleKnockbackReferenceMassKg` and `forceLegacyVehicleKnockback` settings. Unsupported types keep the input. Call on the level thread after content loading and apply the result on the server only. Supply only the outside velocity change, excluding propulsion and gravity; do not scale an impulse twice.

The NPC module uses this policy by default for every Flan model. Its Knockback setting keeps explicit Normal and Immune overrides; Immune also discards direct explosion pushes. Infantry keeps its usual movement. The module records its own end-of-tick velocity and scales outside changes before its next movement tick.

The `com.flansmodultimate.api` package is the supported way for other mods to interact with Flan's Mod Ultimate. Everything outside it is internal and may change without notice.

## NPC spawner deployment (API 1.14)

`TeamsSpawner.npcSpawnAll()` exposes the server-side vehicle deployment preference. It defaults to `true`, including snapshots built with either older constructor. With `true`, ready NPC vehicles deploy into separate clear nearby spaces. With `false`, the next NPC vehicle waits until the previous one leaves its deployment area (eight blocks around its actual spawn position) or dies. This is independent of the replacement rule for item-template vehicles. Addons must still check ownership, dimension and `npcPolicy()` and validate placement before adding an entity.

Operators can open every spawner's settings with an empty hand, inspect its assigned base, and select or disconnect a loaded base in the same dimension. Changes apply with Done; Cancel and Escape discard them. Spawner plates use the same pre-round team-color resolution as their bases: the configured rounds for that map must identify the owner consistently. Color does not grant gameplay ownership outside a round.

The NPC module distributes successful vehicle and soldier deployments across eligible spawn origins before reusing one, while keeping explicit vehicle assignments and squad rally points. It searches loaded nearby terrain and checks complete vehicle bounds against blocks, existing NPC vehicles, driveables and other bodies. It tries another eligible origin when one is blocked, then retries later if none can fit. Ships still require clear water. The existing per-tick spawn budget remains in effect.

## Vehicle spawner permissions (API 1.13)

`TeamsSpawner.npcPolicy()` exposes an immutable `SpawnerNpcPolicy` snapshot. Addons allocating NPC vehicles must check `allows(IContentType)` as well as ownership and spawner kind. Modes are `NONE`, `ALL` (default), `CATEGORIES` and `DEFINITIONS`. Categories are the disjoint keys `vehicles`, `planes`, `mechas`, `aa_guns` and `ships`; categories and exact definition short names both support multiple selections. The original six-argument `TeamsSpawner` constructor remains available and defaults to `ALL`. The policy does not spawn NPCs or bypass team, budget or placement rules.

Empty-handed operator interaction opens the player/item/vehicle spawner settings. Vehicle replacement defaults to waiting for the previous vehicle to be destroyed or leave the connected base's configured map bounds. Without bounds, the whole dimension is used. Last-known positions survive chunk unloading and restarts, so unloading alone does not permit duplicates. Nearby-only mode instead checks roughly eight blocks around the plate (also the water placement for ships). The delay is a shared cooldown after successful template or NPC deployments, default 20 seconds. The NPC selection button controls which configured NPC vehicles may use that plate; it does not create a random NPC force.

## Content display names (API 1.4)

`IContentType.getNameTranslationKey()` derives `team.flansmod.<shortname>` for
pack teams and `class.flansmod.<shortname>` for pack classes. The original
`ShortName` is lowercased before any registry collision suffix. Other content
definitions also support the same `Name` fallback: item and block keys retain
`item.flansmod.<registered-shortname>` / `block.flansmod.<registered-shortname>`
(including collision aliases), and other itemless types use
`<type>.flansmod.<original-shortname>`, such as `loadout_pool.flansmod.example`.
Definitions without an identity and explicit editor names return an empty string. `getNameComponent()` returns a fresh, unstyled component with
`getName()` as its fallback. Both methods are safe on either side after content
loading. Keep `getShortName()` for identity and `getName()` for canonical text.
Send display components to clients without resolving them with `getString()` on
the server, so each viewer's language and optional resources apply.

`TeamsScoreEntry` also accepts `displayName` and `displayLabel` components after
its existing five arguments. Canonical `name` and `label` remain available for
identity and sorting. The original five-argument constructor creates literal
components and remains supported.

## Mecha sword equipment (API 1.2)

`FlansEquipment.getMechaMeleeProperties(mechaType, tool)` returns a `MechaMeleeProperties` for an addon with `Type Tool` and `ToolType Sword` (function `SWORD`), or empty for another tool or model. It reads the same effective health-point damage, attack delay in ticks and reach in blocks as player mechas: `max(1, 6 × Speed)`, `max(4, ceil(10 / max(0.1, Speed)))` and `clamp(tool Reach × mecha Reach, 1, 32)`.

An entity drawn through `FlansModelPreviews.renderWorld` can implement `IMechaEquipment.flansmodultimateMechaTool(left)` to supply each arm's tool. Return an empty stack for a bare arm and synchronize the equipment to tracking clients. The preview uses the live mecha's attachment transforms, model and held-item scales, textures, and arm pitch; destroyed arms omit their tools. These common equipment contracts are safe to read on either side; rendering remains client-only.

Mecha NPCs inherit zero melee damage without a sword addon. Their sword with the greatest reach, then damage per tick and damage, supplies inherited melee damage, speed and reach and is drawn on the right arm; inventory order breaks exact ties. The left arm displays the equipped ranged gun, or a spare hand tool. Individual Custom overrides remain available in the NPC editor. An ordinary held weapon cannot grant a mecha melee damage.

## Detonation radii and used-up rounds (API 1.1)

`FlansProjectiles.getDetonationRadii(stack)` reads how far a Flan bullet or grenade reaches round its point of detonation, so that an AI throwing or firing it can keep clear. The `DetonationRadii` record gives four radii in blocks: `explosion` (breaks blocks and pushes entities), `blast` (damages entities), `fragments` (casing fragments still deal at least one point of damage to a player-sized target) and `fire`; `largest()` returns the largest. They follow the server's current explosion settings, including the new explosion system and the maximum explosion radius. Readable on either side after content loading; empty for another item.

Since API 1.3, `FlansProjectiles.hasRoundsLeft(stack)` checks whether ammunition has any usable rounds, including later magazines in a stack. Unlike `isProjectile`, it rejects exhausted magazines. It is read-only on either side. A final magazine may remain a nonempty item after its last round: callers that consume ammunition must test rounds rather than only `ItemStack.isEmpty()`.

`FlansProjectiles.consumeRound(stack)` uses up one round of Flan ammunition that a shooter fired without a gun: one item, or one round of an item that holds several. It returns whether a round was used up. A stack left empty stays where it is kept, for the caller to remove. Server thread.

## Driveable melee protection (API 0.32)

`IDriveableType.getMeleeDamageThreshold()` reads the effective minimum melee damage in health points, including the server default when the content pack has no override. A hit below the threshold is ignored; a qualifying hit applies in full. Zero disables protection.

`FlansMelee.source(attacker, weapon)` retains the striking weapon, including an offhand weapon, in a Flan melee damage source. The overload `FlansMelee.source(originalSource, weapon)` preserves an existing melee damage type and attribution. Pass unscaled melee damage to the target. Driveables and NPC driveable models use `FlansMelee.againstVehicle(source, amount)` once, before thresholds and resistances, to apply `MeleeDamageVsDriveables` or the legacy multiplier. `FlansMelee.isMelee(source)` excludes projectiles and explosions. `FlansMelee.protectRider(rider, source, amount)` forwards melee to a real driveable's seat or hull and reports whether the rider's own hit must be cancelled; call once per incoming hit on the server, before rider resistances.

## Per-entity aim preference (API 0.28)

`IEquipmentPolicy.flansmodultimateDynamicAimPose()` returns `Optional.empty()`
to inherit the general aim rules, `Optional.of(true)` for dynamic aim, or
`Optional.of(false)` to keep guns raised. This explicit preference takes priority
over general player and mob rules. The addon owns persistence and synchronization;
the method reads the preference on the entity's own side. The NPC module exposes
it under **Wolff's Mod → Animations → Equipment → Gun aim pose**.

`FlansEquipmentRender.applyWeaponPose(model, holder)` preserves the striking
arm's melee swing when applying an aiming pose after a custom animation pipeline.

`FlansEquipmentRender.limbsOf(model)` (API 2.4) sees a two-legged model that is no
`HumanoidModel`, such as a villager's, as a humanoid's limbs, so that the weapon
poses reach it: the `ModelLimbs` it returns holds the real parts, `sharedArms()`
tells joined arms apart, and `translateToHand(pose, arm)` places the pose stack at
a hand, reading the arm's own boxes for its length. `renderHeldItem(limbs, ...)`
draws what the wearer holds there, for a model whose own renderer holds items
elsewhere; replace that layer rather than drawing the item twice. Such a model
usually belongs to a mob's own renderer and is shared with every mob of its kind,
so put the parts back once the entity has been drawn.

## Held items and arm rules (API 0.21)

`FlansItemAnimations.get(holder, hand)`, `set(holder, hand, settings)` and
`reset(holder, hand)` read or change one living entity's hand. Mutations belong
on the server entity thread and synchronize to the holder and tracking clients,
including clients that begin tracking later. Settings persist in entity data;
an addon can implement `IHeldItemPresentation` to own their storage, as the NPC
module does through its existing stats data. These classes are safe to use on
a dedicated server. No content-pack definition or item stack is changed.

`HeldItemSettings` combines `HeldItemTransform` and `WeaponPoseRules`.
The transform gives XYZ offsets in model pixels (16 per block, limited to
±64) and XYZ rotations in degrees (±180). It applies in the local item display
frame, before the authored item model transform, in both first and third person.
The off hand uses its own values without automatic mirroring. It affects 3D
Flan guns, grenades and other custom-rendered Flan items. Sprite items retain
their normal placement. Shield item placement stays fixed so presets cannot
move the shield away from its protective geometry. Item transforms are visual
and do not change muzzle or projectile origins.

`WeaponPoseRules` chooses one `ArmPoseRule` per hand, in this priority order:
using/charging an item, firing/recently fired, having a living attack target,
moving, idle. The firing hold is configurable from 0 to 200 ticks (default 20).
Target presence is synchronized from the server. Each state selects `DEFAULT`,
`RELAXED`, `ONE_HANDED`, `TWO_HANDED`, `THROW`, or `CUSTOM`. `DEFAULT` keeps normal
server aim behavior in that state. Two-handed support only uses an empty other
hand; it never moves an occupied shield arm.

For `CUSTOM`, the rule's `axes` bit mask selects X=1, Y=2, Z=4, or any combination.
Angles are degrees relative to the body, like a puppet pose. Unselected axes
keep their normal rotations. Explicit custom axes also work on empty arms and
are **the only override allowed for shield arm poses**. Ordinary presets and
the weapon-animation switch cannot lower or rotate a shield arm. Custom player
arm rotations are also used by server player hitboxes.

The client API `FlansEquipmentRender.applyHeldItemTransform(...)` lets custom
render layers apply these settings after locating the hand, before drawing the
item. Standard held-item layers already apply it. As before,
`applyWeaponPose(...)` handles custom humanoid animation pipelines.
`FlansEquipment.animateShot`, `animateReload` and `animateMelee` play native
held-gun animations without firing a projectile or consuming ammunition.

### Custom NPCs scripts

With NPC Vehicles & Soldiers installed, Custom NPCs script executors receive a
`flans` global. It accepts Custom NPCs wrappers directly:

```javascript
function init(event) {
    flans.setItemTransform(event.npc, "main", 0, -2, 1, 0, 0, 5);
    flans.setArmPose(event.npc, "main", "idle", "relaxed");
    flans.setArmPose(event.npc, "main", "firing", "two_handed");
    flans.setShotHoldTicks(event.npc, "main", 30);
    // Only X is explicit. Y and Z keep the selected hand's normal pose,
    // including shield requirements.
    flans.setArmRotations(event.npc, "off", "idle", 1, -65, 0, 0);
}
```

Hands accept `main`, `off`, `MAIN_HAND`, or `OFF_HAND`; state and preset names
are case insensitive. `getHeldItemSettings` / `setHeldItemSettings` expose the
immutable API records, and `resetHeldItem(npc, hand)` restores that hand's
defaults. `animateShot(npc, hand)`, `animateReload(npc, hand, ticks)` and
`animateMelee(npc, hand)` delegate to the native gun animation API. Grenade
wind-up poses use the `USING` rule; an idle scripted prop can use `THROW` or
explicit rotations in its `IDLE` rule.

For the wider API, a Java-enabled script engine can import public API classes.
`flans.entity(wrapper)` and `flans.stack(wrapper)` convert Custom NPCs wrappers
to Minecraft objects accepted by those APIs. `flans.living(wrapper)` converts
a living entity for equipment APIs and rejects nonliving entities:

```javascript
var Equipment = Java.type("com.flansmodultimate.api.FlansEquipment");
var Content = Java.type("com.flansmodultimate.api.FlansModApi");

function interact(event) {
    var weapon = flans.stack(event.npc.getMainhandItem());
    var deployable = Equipment.isDeployable(weapon);
    var allContent = Content.getTypes();
    flans.animateReload(event.npc, "main", 40);
}
```

The selected script engine must support Java interop for `Java.type`; the
`flans` binding itself uses Custom NPCs' executor bindings without changing
script-engine permissions. Mutating calls use the same settings as the NPC
editor and are saved with the NPC.

## Part armour overrides (API 0.29)

`IPartBody.setArmor(part, new PartArmor(120F, 600F))` gives one part 120 mm
of kinetic protection and 600 mm against HEAT, uniformly on all faces. It
replaces the model's plates and virtual slope for that part; impact angle still
applies. Passing `null` restores the model's plates. `getArmor(part)` returns
only an explicit replacement, or empty when the model's plates apply.

These settings are independent of `setBox` and apply to rounds and blasts while
the wearer's model armour and driveable damage profile are enabled. Call on the
body's level thread on both server and client. The owner saves and synchronizes
the overrides separately from `saveState()`, which carries part health.

In the NPC editor, **Part hitboxes > Edit part hitboxes**
offers **Override armour**, **mm** and **vsHEAT** for the selected part. The
switch defaults to **No**, including for existing NPCs. Since API 0.30, the fields
show the model part's front-face kinetic and HEAT thicknesses while off, and
**Yes** starts from those values. `getModelArmor(part)` exposes these defaults,
including inherited hull or turret plates, independently of overrides. Other
faces may differ; custom armour still applies uniformly to all faces. Switching
back to **No**, **Reset part** or **Reset all** restores the model's armour.

## Part hitboxes for other entities (API 0.14)

An entity that is not a driveable can be hit as one: by the part, with the box,
hit points and armour each part of a driveable definition has, turned with the
entity and its turret. The NPC module uses this for NPCs drawn as vehicles,
planes and mechas; nothing in it depends on Custom NPCs.

| Type | Gives |
|---|---|
| `FlansPartBodies.create(owner, type)` | The `IPartBody` of a vehicle, plane or mecha definition for an entity, or empty when the definition gives no part a box. Either side. |
| `IFlanPartTarget` | Implemented by the entity, on top of `IFlanDamageModel`: `flansmodultimatePartBody()` hands out the body to hit, or empty to be hit as one bounding box, and `flansmodultimateHurtPart(part, source, amount)` receives each hit. |
| `IPartBody` | The parts (`getParts()`, `getPart(name)`), their boxes (`setBox`, `setEnabled`), hit points (`damage`, `setHealth`, `restore`, `tickFire`, `getHealth`, `getMaxHealth`), the pose (`setPose`), `saveState`/`loadState` for saving, and `signature()` to notice changes. |
| `PartBox` | One part's box in the static model preview frame (blocks, Y up, forward -Z, from the model origin), its hit points and its penetration resistance. |
| `PartState` | A snapshot of one part: name as in type files, the box in use and the definition's, whether it is custom, enabled, turret-mounted, its hit points left and whether it is broken or burning. |
| `PartBodyPose` | World position of the model origin, the vanilla yaw the model faces, its scale and the turret's `MountAim`. The body stays level. |

While the entity hands out a body, Flan rounds and explosions ignore its own
bounding box. A round is traced against the part boxes through the same hull and
turret transforms a driveable uses, strikes the nearest part, and is resolved
against the armour of that part and face when `flansmodultimateModelArmour()` is
true and the damage model is a driveable. A blast is shared out between the
parts it reaches, each behind its own plate, as on a driveable. The result
reaches the entity through `flansmodultimateHurtPart`, in the hit points of the
definition; the entity decides how to take it, usually by hurting itself and
handing what gets through to `IPartBody.damage`. Breaking a part breaks the
parts that hang on it, and a broken part lets rounds through unless
`setBrokenPartsSolid(true)`. Melee, vanilla projectiles and everything else still
use the entity's own box.

Part boxes may reach far past the entity's bounding box, as a ship's do; the
entities wearing a body are found without a box query, so nothing has to be
enlarged. Set the pose once per tick on both sides, after the entity has moved.
The server decides hit points: bring `saveState()` or your own summary across to
clients, which need the broken parts to follow rounds faithfully.
`setOutlined(true)` draws the boxes on clients outside debug mode.
`setSolid(true)` makes other entities collide with the boxes as with a
driveable's hull: they walk into them, stand on them and are carried along. The
wearer, its riders and what it rides pass through.

## Teams and player classes (API 0.13)

`FlansModApi.getTeams()` lists the teams the loaded content packs define, and
`getTeam(String shortName)` looks one up. Both leave out the built-in spectators.
The definitions are read-only content data, readable on either side; who plays
for a team and its score belong to the running round and are not exposed.

| Interface | Gives |
|---|---|
| `ITeam` | Everything `IContentType` gives (name, short name, content pack), `getTeamColour()` as `0xRRGGBB`, `getTextColour()`, `getClasses()` in definition order, and `getArmour(EquipmentSlot)`: the armour the team issues for a slot. |
| `IPlayerClass` | `getArmour(EquipmentSlot)`: the class's own piece for a slot, `createStartingItems()`: new stacks in definition order, with guns carrying their attachments and default ammunition, and `getSkinOverrideTexture()`. |

A member wears the class's armour piece for a slot, and the team's where the
class names none. Armour and starting-item stacks are new each call; a slot or
item that is not loaded yields an empty stack or is left out.
`getSkinOverrideTexture()` is client only and returns null on a dedicated server.
The texture is not validated: it may be missing, and may use the square skin
layout or the old 2:1 one. The NPC module uses these types for the **Flan Soldier**
folder of its model picker.

API **0.16** add `IPlayerClass.getSkinOverrideVariants()`, an
unmodifiable list of `SkinOverrideVariant(name, texture)` in definition order.
Names are available on both sides; texture locations are client only and null
on a dedicated server. An empty list means no override. The existing
`getSkinOverrideTexture()` returns the first variant's texture. Each texture
still needs layout and resource validation by its consumer. The NPC module uses
this API for its skin-variant folders; player assignment and network state
remain internal to the Teams implementation.

`FlansEquipment.acceptsAmmunition(weapon, ammunition)` tells whether a gun can be
reloaded with a stack: ammunition the gun takes in its current fire mode that still
holds rounds. It consumes nothing and is safe on either side; `loadMagazine` accepts
exactly the stacks it approves. `FlansEquipment.isDeployable(weapon)` tells whether a
gun is a deployable one, placed in the world rather than fired from the hand.

Since API 1.1, `acceptsAmmunition(weapon, ammunition, anyBullet)` and
`loadMagazine(holder, weapon, spare, anyBullet)` can also take any Flan bullet a gun
does not normally take, as an owner may choose to give it; Flan grenades still need a
gun that takes them. Each such magazine is marked inside the gun, which fires it
with its own statistics until it is spent, whoever holds the gun then. The NPC
module loads what an NPC's Projectile slot holds this way.

`FlansEntityTypes.getSquashDamage(type, horizontalSpeed)` (API 1.1) returns the damage
a vehicle or mecha whose definition declares `SquashMobs` deals each living entity it
runs into at a speed across the ground in blocks per tick, as its own entity deals
it, or empty when it squashes nothing or is too slow (0.12 blocks a tick or less).

## Ship classification (API 0.12)

`IDriveableType.isShip()` exposes the classification shared by the Ships creative
tab and NPC model browser. It recognizes water-only hulls, legacy plane-based ships
with disabled pitch and roll controls, and definitions marked `EpicShip`. Amphibious
ground vehicles and seaplanes with flight controls remain in their usual groups.
This read-only query is safe on either side and leaves `getDriveableKind()` unchanged.

## Tracked driveables (API 0.11)

`IDriveableType.isTracked()` tells whether a driveable runs on tracks and can
turn on the spot, as a tank does. It is false for wheeled vehicles, planes and
mechas. The NPC module uses it to pick how a vehicle NPC steers.

## Mounts, aimed muzzles and models in motion (API 0.10)

These additions let an entity that is not a Flan vehicle aim, fire from and be
drawn as one in motion. The NPC module is their first consumer; none of them
depends on Custom NPCs.

**Aim convention.** `MountAim(yaw, pitch)` says where a turret, a seat gun or an
AA gun points relative to the hull it stands on, in degrees and in Minecraft's
conventions: yaw positive to the right, pitch positive downwards.
`MountAim.REST` points straight ahead and level.

**Mounts.** `FlansEntityTypes.getMounts(type)` lists what a definition can aim,
ordered by seat index: every seat of a driveable, the driver first, or the single
gun of an AA gun. A `WeaponMount` gives the seat index, whether it is the
driver's and whether it sits on the main turret, its `minimum` and `maximum`
aim, its traverse and elevation speed in degrees per tick, where its occupant
sits and the point a turret seat is carried round, both in the static model
preview frame, and the gun definition it mans. `turnsFreely()`, `restYaw()`,
`clamp(aim)` and `positionAt(turretYaw)` do the arithmetic; `clamp` keeps a
limited traverse contiguous even when its arc straddles the rear. Readable on
either side.

**Aimed muzzles.** `FlansProjectiles.getMuzzles(model, secondary, sequence,
alternate, aim)` returns the same muzzles as the four-argument form, with those
on the turret carried round `TurretOrigin` and elevated with the gun, and an AA
gun's barrels turned and elevated round the gun. Muzzles on the hull do not
move. The result matches where the driveable entity itself puts them, except
that the gun elevates round `TurretOrigin`: the barrel pivot of the loaded model
is only known to clients.

**Particle positions.** `WeaponMuzzle.Particle(name, velocity, offset)` carries an
optional position relative to the muzzle, in the same model preview frame and
in blocks. The two-argument constructor still places particles at the muzzle.
`FlansProjectiles.shootParticles` rotates and scales both the velocity and offset
with the holder. Seat muzzle queries preserve legacy passenger particle offsets
and authored barrel spacing for NPC vehicle crews.

**Models in motion.** `FlansModelPreviews.renderWorld(..., pose)` draws a world
model from a `ModelPose`: turret aim, one aim per seat, throttle, blocks
travelled along the hull this tick, degrees the hull turned this tick, doors,
gear, wings, engine, and a running shot count with the barrel that fired. Pass
the pose of the entity's current tick; it may be passed again on every frame of
that tick. The renderer keeps the history per entity, derives wheel, steering,
track, propeller, rotor, leg and recoil motion from successive poses, and
interpolates between ticks. `ModelPose.REST` is the model at rest with its
engine running. Level of detail, the GPU cache and impostors work as for the
static form; an impostor shows the model at rest. Client render thread only.

**Armour pose steps.** `FlansEquipmentRender.addArmorPoseStep(step)` registers an
`ArmorPoseStep`, run on every Flan armour model just before each piece is drawn,
after the wearer's own model pose has been copied to it. A step may scale and
move the parts freely: they are reset before the next piece. Register once,
during client setup.

**NPC tracking range.** `FlansModApi.getNpcTrackingRange()` returns the range,
set by the server and synchronised to clients, within which NPCs using the Flan
distance settings are sent to clients. Addons use it as the upper limit of NPC
combat ranges.

## Damage stand-ins, reload cycles and holder animations (API 0.9)

These additions let an entity that is not a Flan vehicle be damaged, reload and
animate like one. The NPC module is their first consumer; none of them depends on
Custom NPCs.

**Damage stand-ins.** An entity implementing `IFlanDamageModel` returns the AA gun
or driveable it stands in for from `flansmodultimateDamageModel()`, or empty for ordinary
living-entity damage. Flan ammunition and explosions then pick their damage
accordingly: against planes for a plane definition, against vehicles for any
other driveable, and the base damage for an AA gun, as a placed AA gun takes.
While `flansmodultimateModelArmour()` returns true (the default), kinetic rounds and shaped
charges are also resolved against the driveable's core armour with the same
penetration rules as a hit on the real hull. A stand-in without part boxes is
struck on the face chosen from the round's direction relative to the entity's
body yaw; one that hands out an `IPartBody` (API 0.14, above) is struck on the
part and face the round actually met. Armour that stops a round deals no damage
and ends its penetration.
Both methods are read wherever Flan resolves a hit: on the server thread, and on
a client following a round, so they must answer on both sides.

**Reload cycles.** `FlansEntityTypes.getReloadCycle(type, secondary, ammunition)`
returns an optional `ReloadCycle`: how many triggers the definition fires before
it reloads with that ammunition, the delay between triggers and the reload time,
both in ticks, and the tick at which a main gun plays its chambering sound, when
it declares one. It follows the rules of the placed entity. An AA gun empties
every ammunition slot, counting one trigger per volley or per barrel when it
alternates. A driveable bank reloads after the smaller of its declared reload
rounds and the rounds one item holds. Reload time includes the ammunition's
reload multiplier where the real bank applies it, and is never shorter than the
trigger delay. Readable on either side after content loading; it is empty for
unsupported definitions and for banks without a weapon. The caller keeps its own
timers. `FlansProjectiles.playReloadSound(source, platform, secondary)` and
`playChamberSound(source, platform)` send the matching content sounds on the
server thread and return whether one was declared.
`FlansProjectiles.getRoundsPerItem(stack)` reads how many rounds one item of Flan
ammunition holds, or zero for another item.

**Seat guns (API 0.22).** `FlansProjectiles.getSeatMuzzle(model, seat, sequence,
turretAim)` returns the muzzle of a seat's own gun on a vehicle, plane or mecha
definition, in the same frame as `getMuzzles`: the seat's `GunOrigin`, lifted as a
crewed driveable lifts its seat guns, one barrel of a twin or quad gun at a time,
picked by `sequence`. A seat on the turret is carried round with the turret's yaw.
The seat gun's own aim does not move the muzzle, since the pivot it turns round is
only known to clients. The muzzle names the seat's gun and carries the seat's
passenger shooting particles; it is empty for a seat without a gun.
`FlansEntityTypes.getSeatReloadCycle(type, seat, ammunition)` returns the seat gun's
`ReloadCycle`: the gun's cadence, and a reload after each item of the ammunition,
never shorter than the pause between shots, as a crewed driveable keeps it. Both are
readable on either side after content loading. Fire such a gun with `prepare(...)`,
passing the seat's gun as the mounted weapon and no platform, so that the gun's own
statistics apply as they do on a real seat.

**Holder animations.** `FlansEquipment.animateShot(holder, hand)` raises a held
gun's aim pose and plays its shot animation and muzzle flash model for clients
that see the holder, for callers that launch their own projectile on the gun's
behalf; `FlansEquipment.fire` already does this. `animateReload(holder, hand,
reloadTicks)` and `animateMelee(holder, hand)` play the gun's reload and melee
animations for a non-player holder. `playMeleeSound(holder, hand)` sends the
gun's melee sound with its authored range and returns whether it declares one.
All four act on the server thread and do nothing when the hand holds no Flan gun.
`IEquipmentPolicy.flansGunShotAnimations()`, default true, lets an entity suppress
the shot animation while keeping its aim pose, which stays governed by
`flansWeaponAnimations()`.

## Living presentation and engine audio (API 0.8)

`ILivingVisualEffects` is an optional living-entity rendering policy. Implement
`flansmodultimateHurtFlash()` and `flansmodultimateDeathRotation()` to control the
red hurt/death overlay and death tipping. Both default to true. They are read on
the render thread and do not change entity damage/death timers or gameplay.
Renderers that override vanilla death transforms may need their own integration.

`FlansEntityTypes.getEngineSound(type)` and `getEngineIdleSound(type)` return
optional `EngineSound` records containing the sound event ID, effective audible
range in blocks and authored interval in ticks. Mecha stomps are excluded.
Movement timing prefers EngineSoundLength, then StartSoundLength, then 20 ticks.
Idle falls back through IdleSound, StartSound and EngineSound with the corresponding
length or 20 ticks. Range incorporates server pack-range policy.
`getEnginePitch(type, movement)` evaluates authored pitch from normalized speed,
clamped to 0.5-2. Read these on either side after content loading.

`FlansEntitySounds.getSoundLength(eventId)` returns measured Flan asset duration
at pitch 1, independent of type timer overrides, or empty for unknown/non-Flan
events. `getDefaultEngineRange()` reads the synchronized server vehicle radius.

`FlansEntitySounds.playEngineSound(source, sound, instanceId)` sends one following,
cancellable clip on the server thread and returns whether audio was sent.
Namespaced events from other mods/resource packs work; unqualified paths use
`flansmod`. Clients ignore unavailable audio events. The overload with
`variablePitch = true` reads optional
`IEngineSoundSource.flansmodultimateEnginePitch()` each client tick; absent or
invalid values use normal pitch. Callers own repeat timing and pitch-duration
adjustment and use a fresh UUID per clip. `stopEngineSound(source, instanceId)`
cancels throughout the source's dimension, including listeners it moved away from.
Invalid IDs, nonpositive/nonfinite ranges and silent/dead sources do not play.
Tracked clients follow the source; other listeners hear a positional clip at
normal pitch. These methods load no client classes on the server. NPC editor and
persisted channel settings remain internal to the NPC module.

For a continuous engine, `FlansEntitySounds.loopEngineSound(source, sound, variablePitch)`
(API 2.3) is gapless where repeated clips are not: clients tracking the source loop
the sound themselves, instead of starting each repetition a network delay late.
Call it again at least every `ENGINE_LOOP_RENEW_TICKS` ticks; clients drop a loop
that is no longer renewed and pick it up for players who start tracking the source.
Another sound replaces the running loop, the record's repeat ticks are ignored, and
`stopEngineLoop(source)` ends it.

## One-shot clips and sound radii (API 1.7)

An addon's entities can be heard like the mod's own. Every sound Flan's Mod
Ultimate plays carries a radius in blocks that both selects the listeners and sets
the volume: from 16 blocks up the volume is the radius divided by 16, so the sound
swells as a listener walks up to its source and fades out linearly at its edge.
Vanilla `Entity.playSound` instead takes a fixed volume, which caps a gun an entity
fires at 32 blocks however loud the server wants its guns.

`SoundRange` names the roles the mod gives its sounds, each with its server setting:
`GUN_FIRE` (`gunFireSoundRange`), `GUN_ACTION` (`gunActionSoundRange`), `RELOAD`
(`reloadSoundRange`), `MELEE` (`meleeSoundRange`), `THROW`
(`grenadeThrowSoundRange`), `BULLET_HIT` (`bulletHitSoundRange`), `EXPLOSION`
(`explosionSoundRange`), `VEHICLE` (`vehicleSoundRange`), `PLANE` (`planeSoundRange`) and `VEHICLE_UTILITY`
(`vehicleUtilitySoundRange`). `FlansEntitySounds.getRange(role)` reads the current
radius on either side after common config synchronization;
`getRange(SoundRange.VEHICLE)` is the same value as `getDefaultEngineRange()`.

`FlansEntitySounds.playClip(source, sound, range, distort)` plays one sound once
where the source stands and returns whether audio was sent. Unlike
`playEngineSound` the clip stays where it started rather than following the source,
as a gun shot does, and `distort = true` varies its pitch from clip to clip the way
a gun with `DistortSound` does. Unqualified paths use `flansmod`; namespaced events
from other mods and resource packs work. Invalid IDs, nonpositive or nonfinite
radii and silent or dead sources do not play. Server thread; no client classes are
loaded on the server.

## Mod namespaces (API 1.7)

`FlansModApi.getModNamespaces()` returns the unmodifiable set of namespaces Flan's
Mod Ultimate registers under, so an addon walking a registry or reading an
identifier can tell the mod's own content from another mod's: `flansmodultimate`
for the mod itself, `flansmod` for everything the content packs define, items,
blocks, entities and sounds alike, and `flansmodapocalypse` for the Apocalypse
module. Readable on either side at any time.

## Prone postures (API 1.9)

`FlansPostures.isProne(entity)` tells whether a living entity lies prone: a player who
went prone with the **Go Prone** key, any entity in the vanilla crawling pose on land, or one
an addon's rule calls prone. A prone entity standing still fires with its gun's
`ProneSpreadModifier`, recovers from recoil faster than a sneaking one, takes recoil and
knockback as a sneaking one does, and holds its gun forward along its lying body. Readable
on either side.

An addon whose entities lie down another way, such as through their own animation, registers
a rule with `FlansPostures.addProneRule(predicate)` during common setup, on both sides: the
server tests it for accuracy, the client to pose the arms of an entity holding a gun, which
is drawn as if its renderer laid it flat on its front, head forward. Rules are tested on the
server and render threads, so keep them cheap and free of side effects. The NPC module
registers one for Custom NPCs' crawling animation. `removeProneRule` takes a rule back.

## Humanoid limb hitboxes (API 1.10)

A living entity drawn with the vanilla humanoid model implements `IFlanHumanoidBody` to be
hit limb by limb, as players are. Flan rounds then meet its head, body, arm and leg boxes,
posed as the player model poses them (walking, crouching, riding, aiming a gun or bow,
swinging), and the part struck sets the hit zone damage modifier from the common config,
headshots included, and which worn armour piece resists the round. A round that crosses the
entity's box between its limbs misses.

`flansmodultimateHumanoidBody()` returns the `HumanoidBody` the entity is drawn with right
now, or empty to be hit as one box, for example while it wears another mob's model or plays a
pose the player model has not. A `HumanoidBody` gives the scale the renderer draws the whole
model at (`HumanoidBody.PLAYER_SCALE` for a player), how far it raises the model in blocks,
and for each part a `HumanoidBody.Part`: the offset of its pivot in model pixels (Y down) and
its scale about that pivot. `HumanoidBody.standard(scale, offsetY)` gives the vanilla
proportions.

The method is only asked for an entity whose box a round crosses, on the server thread and on
a client following a round, so it must answer on both sides and stay cheap. The limbs are
built once per round and entity, in their current pose, and tested where the shooter saw the
entity. With Flan's debug mode on, the limb boxes are outlined. The NPC module implements it
for Custom NPCs drawn with the player model, following their per-part scales and model size.

## License

Unlike the rest of Flan's Mod Ultimate (CC BY-NC-SA 3.0), the API is licensed under the [MIT License](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/blob/master/LICENSE-API). You may compile against it, implement it where allowed, copy from it and distribute addons built on it, including commercially, as long as you keep its copyright notice where you copy its code. Your addon can use any license.

## Getting the API

The API is published as its own artifact, separate from the mod:

| | |
|---|---|
| Maven coordinates | `com.flansmodultimate:flansmodultimate-api:<minecraft version>-<API version>`, such as `1.20.1-2.5` for Forge or `1.21.1-2.5` for NeoForge |
| Classifiers | none (classes), `sources`, `javadoc`. The Forge 1.20.1 classes are reobfuscated; the NeoForge 1.21.1 classes use Mojang names. |

It is served from the Maven repository `https://antonit99.github.io/Flans-Mod-Ultimate-2.0`. The former address `https://antonit99.github.io/flansmodultimate-maven` keeps the versions up to 2.4 but gets no new ones.

Compile against it and let the installed mod provide it at runtime. With ForgeGradle:

```groovy
repositories {
    maven { url = 'https://antonit99.github.io/Flans-Mod-Ultimate-2.0' }
}

dependencies {
    compileOnly fg.deobf('com.flansmodultimate:flansmodultimate-api:1.20.1-2.5')
    // To run Flan's Mod Ultimate in your development client, also add the mod itself:
    // runtimeOnly fg.deobf(<the Flan's Mod Ultimate mod jar>)
}
```

The API version is the version of the mod release that last changed the API. A mod release without API changes publishes no new API version.

To try unreleased API changes, build the jars from the repository with `gradlew :forge-1.20.1:apiJar :forge-1.20.1:apiSourcesJar :forge-1.20.1:apiJavadocJar`, or with `:neoforge-1.21.1` for NeoForge; they are written to `versions/<minecraft version>/build/libs`.

## Runtime physics factors

`FlansModApi.getGravityFactor(Level)` and `getDragFactor(Level)` return the effective factors for that level. Every dimension defaults to `1`, including the Overworld, Nether and End. At `1`, authored physics is unchanged; `0` removes the relevant force from Flan's simulated entities. These factors do not affect vanilla entities or other mods' physics. Client calls use the server's synchronized settings.

Call `FlansModApi.setGravityFactor(ServerLevel, double)` or `setDragFactor(ServerLevel, double)` on the server thread to override one dimension with a factor from `0` to `10`. `clearGravityFactor(ServerLevel)` and `clearDragFactor(ServerLevel)` remove an override, returning its dimension to `1`. Each returns `true` if the config changed. Changes take effect immediately, are saved to the common TOML, and are sent to clients. A planet or atmosphere mod can configure each dimension independently.

API 2.5 contains everything described on this page that is not marked as API 2.6, for both Minecraft versions. Sections that name an API version below 2 use the numbering from before the API took over the mod's version.

## Paintjob variants and preview bounds (API 0.5)

`IContentType.getPaintjobVariants()` returns an immutable list of `PaintjobVariant`
records ordered by ID, with default ID `0` first. Nonpaintable definitions return
an empty list. Each record contains the ID, declared display name (falling back
to the texture name), and body texture. IDs and names are available on either
side after content loading; textures are client-only and null on a dedicated server.

Client render-thread callers can use `FlansModelPreviews.getBounds(type)` to measure
the static model's rendered geometry, including legacy transforms and model scale.
The optional AABB uses the same block coordinates as `render`, before the
driveable resting-height offset. Measurements are cached until model reload;
missing, unsupported or invalid geometry returns an empty optional. To frame a
complete vehicle preview, combine this with the entity dimensions and
`IDriveableType.getBounds()` for the part collision boxes.

## Looking up definitions

`FlansModApi` gives access to the definitions of the loaded content packs. Content packs are read while Flan's Mod Ultimate is constructed, so every definition is available from the first registry event onwards, on both the client and the server.

| Method | Returns |
|---|---|
| `getType(String shortName)` | The definition with that short name, which is also the path of its item id, if any. |
| `getTypes()` | Every definition that has an item, unmodifiable and in no particular order. |
| `getContentPacks()` | The loaded content packs (`IContentPack`): packaged ones first, then the user's in alphabetical order. |
| `getTeams()` | The teams (`ITeam`) the content packs define, unmodifiable, without the built-in spectators. |
| `getTeam(String shortName)` | The team with that short name, if any. |

An `IContentPack` gives the pack's name, the path it is loaded from (read it, never modify it) and whether it is official content from the official-packs companion mod.

## Definition types

| Interface | Implemented by | Adds |
|---|---|---|
| `IContentType` | Every definition | Short name, name, description, content pack (`IContentPack`), item, default texture. |
| `IAAGunType` | AA guns | Nothing yet: use it to recognise AA guns. |
| `IDriveableType` | Vehicles, planes, mechas | Kind (`DriveableKind`), resting height, core and overall bounds. |
| `IMechaType` | Mechas | Declared width and height. |
| `ITeam` | Teams | Colours, classes and issued armour. |
| `IPlayerClass` | Player classes | Armour, starting items and skin. |

`IDriveableType` measures in blocks, in the driveable's local frame before rotation, with the origin at the entity position and Y up. X is the lateral axis and Z the fore-aft one; which end of Z is the front differs between planes and other driveables, so use extents rather than signs.

`IDriveableType.hasBarrelRecoil(secondary)` tells whether the selected weapon bank fires shells and starts the main barrel's recoil stroke (`false` for primary, `true` for secondary). Read it on either side after content loading. This is independent of camera shake and the authored recoil duration; MG fire does not start a cannon recoil stroke. AA barrel and mecha firing animations are separate.

- `getRestingHeight()`: the height of the origin above level ground when the driveable rests on its wheels, as its suspension places it, or its `YOffset` when it has no wheels. It can be negative when the wheels sit above the origin, as with some flying boats.
- `getCoreBounds()`: the collision box of the core part, which is the main body.
- `getBounds()`: the box enclosing every part's collision box.

## Seats

`ISeat` is a seat of a driveable: the driver's position or a passenger's, possibly manning a gun. It gives the seat index, whether it is the driver's seat, the entity sitting in it, the driveable entity and its `IDriveableType`, the aim relative to the driveable in degrees, and the seat gun's definition, rounds, magazine size, reload ticks and loaded ammunition name. The gun state is synchronised to clients, so it can be read on both sides.

A rider's seat is the entity it rides: `player.getVehicle() instanceof ISeat seat`.

## Projectiles

Projectiles fired by Flan's weapons implement `IBullet`, which gives who fired them, their ammunition definition and, when known, the definition of the weapon that fired them. In a damage handler, check `source.getDirectEntity() instanceof IBullet bullet` to tell Flan's shots apart from other projectiles.

### Addon projectile launches (API 0.6)

`FlansProjectiles` lets another mod launch real Flan bullets and grenades without
depending on internal weapon, type or entity classes. All mutations require the
owning server thread; unsupported ammunition or invalid launch input returns an
empty result. The API does not consume inventory or choose attack timing.

- `isProjectile(stack)` and `isGrenade(stack)` recognize ammunition on either side.
- `getSources(...)` inspects an ammunition template, held/mounted weapon, platform,
  selected bank and weapon-statistics switch without spawning anything. Its
  `ProjectileSources` reports whether damage, spread and velocity come from the
  caller, weapon or ammunition, including kinetic damage and platform overrides,
  and whether content reserves firing audio. Mixed belts report `CALLER` when any
  round still needs that fallback. Readable on either side after content loading,
  this supports editors that retain inactive caller values in read-only form.
- `prepare(...)` resolves a shooter, ammunition template, held gun, optional mounted
  weapon and platform definitions, bank and `ProjectileParameters` (belt position,
  the weapon-statistics switch and fallback weapon statistics).
  It returns a `ProjectileShot` with velocity in blocks/tick, gravity in
  blocks/tick squared and air velocity retention, including dimension factors.
  With content weapon statistics, an AA gun and a driveable's own ordnance fall back
  to the velocity their entities fire at (the driveable's `BulletSpeed`, else the
  Flan default of 3 blocks/tick), not to the caller's velocity.
- `getMuzzleVelocity(ammunition, weapon, platform, secondary)` (API 1.1) reads the
  velocity in blocks/tick a round leaves the weapon at, as `prepare` resolves it with
  content weapon statistics, without a shooter: on either side, for an editor preview.
- `ProjectileShot.launch(origin, direction, throwSound)` returns an immutable list
  of spawned entities. It includes weapon pellet counts and launches entity bullets
  even when the original gun uses hitscan. Positions and directions use world coordinates.
- `ProjectileShot.dropped()` (API 1.1) tells a bomb: `launch` releases it at the
  shooter's own velocity, as a driveable drops one, and the direction only orients it.
  A caller decides when to let it go, for example by following its gravity and drag
  down to the target.
- `getMuzzles(model, secondary, sequence, alternate)` selects an immutable list of
  `WeaponMuzzle` records for AA guns and driveables, including alternating banks and
  measured individual barrels. Offsets use the static model-preview frame: blocks,
  Y up, forward -Z, before resting height, caller scale and body rotation. A muzzle
  can identify its mounted gun and supplies immutable shooting-particle descriptors.
- `playShootSound(...)` selects the content firing sound, including held-gun
  attachments, and returns whether it sent one. `shootParticles(...)` broadcasts
  authored particles from the supplied world muzzle position, with a small flame
  fallback. Callers choose whether to invoke these presentation functions.

The NPC module is the first consumer. Its switches, Custom NPCs mixins, editor,
attack timing and targeting remain module-specific. The reusable projectile
construction and content presentation live behind this API. The API remains
experimental.
Each branch's API artifact requires a separate publication before use.

### AA and driveable property inspection (API 0.6)

`FlansEntityTypes.getProperties(type, secondary)` returns an optional immutable
`EntityTypeProperties` snapshot after content loading, on either logical side.
It does not create a live vehicle or mutate gameplay. An overload accepts
`mountedWeapons`: false inspects platform weapon defaults directly, for consumers
that disable model muzzle/gun resolution.

The snapshot exposes optional total hull HP, AA target radius, unloaded mecha
walking speed in blocks/tick with a unit-speed engine, mecha reach, submerged
operation, fall-damage enablement and selected bank cadence in ticks. It includes
declared idle/step sound IDs and the bank's distinct `Weapon` definitions, with
damage, spread, optional velocity, pellets and firing sound. Mounted gun defaults
include platform damage multipliers; ammunition and held attachments are not folded
into these type readouts. Empty values deliberately leave consumer defaults available.

The NPC consumer converts these properties into Custom NPCs units, applies a
reversible server-owned overlay, and retains stored NPC defaults in save/menu
data. Widget IDs, switch precedence, numeric limits and NPC cadence adaptation
remain in the NPC module because they are specific to Custom NPCs.

## Equipped-item actions and inspection (API 0.6)

`FlansEquipment` inspects Flan item stacks through `EquippedWeaponProperties` and
`EquippedArmorProperties`. API 0.15 adds `invisibility` to the
armor properties: whether the armor hides its wearer's body while staying visible
itself. Weapon inspection uses a detached preview, honors stack
attachments, and prefers usable loaded ammunition over supplied preview ammunition.
It reports native times in ticks, speed in blocks/tick (zero denotes hitscan),
Flan spread units, pellet count and generic damage estimates. Actual impacts retain
target and belt-round rules. It also reports automatic fire and minigun spin
thresholds, and an `Impact` record for the selected ammunition: knockback share,
hitbox size, gravity, explosion radius, and entity/block hit sounds (with a flag
when block impacts use the struck material's sound). `getLoadedAmmunition` returns a detached magazine copy;
`getLoadedRoundIndex` reads its next belt position without consuming ammunition.

Server-thread callers can use `loadMagazine` after their reload timer, and `fire`
to execute a held gun or throwable gun. Successful actions consume real ammunition
or remove one thrown weapon; projectile ownership and damage credit stay with the
living holder. Native gun fire retains hitscan when no velocity is declared.
These actions do not create a player proxy. The caller owns targeting, charge,
reload and trigger cadence; `hasLoadedRound` provides a nonconsuming availability check.
`loadMagazine` fills available empty/spent slots from the supplied spare stack
and honors spent-magazine drops. `playReloadSound` broadcasts the native reload
sound. Firing honors muzzle-flash settings and suppressed/last-round/distant audio.

API **0.17** adds `FlansEquipment.prepareThrow(holder, weapon)` for
throwable guns carried in any inventory slot. It returns a `ProjectileShot` with
the native throw's velocity, dimension gravity and air drag. A successful launch
creates a recoverable `ThrownGun` containing a copy of one weapon, with the
weapon's throw damage, movement-adjusted spread and throw sound. Preparation and
launch do not equip or consume the source stack: the caller consumes one only
after a successful launch and owns charge time and cooldown. The existing `fire`
entry point uses this same throw implementation for held weapons.

API **0.17** also adds the default-false
`IEquipmentPolicy.flansmodultimateChargingThrow(hand)` hook. Addons can report a
virtual throw wind-up while leaving the entity's active-use item unchanged. Their
client renderer exposes the temporary item in that hand; the shared arm-pose
resolver then applies the player's throw pose while preserving the other arm.
Throwable gun item-model predicates recognize this hook too. The NPC consumer
synchronizes a transient display stack through entity data and never moves real
inventory to animate a projectile-slot throw. NPC slot choice, wind-up timing and
display cleanup remain in the NPC module.

API **0.18** adds an overload,
`FlansEquipment.fire(holder, hand, origin, direction, sounds, particles, overrides)`.
A `WeaponOverrides` record replaces some of the held gun's own statistics for that
shot: damage per round, spread in Flan units, launch speed in blocks per tick and
rounds per shot. Each is optional, and `WeaponOverrides.NONE` fires the gun
unchanged, as the original entry point does. A replaced value stands in for the
gun's own, so ammunition still applies its damage and spread multipliers and a
declared muzzle velocity still takes precedence; the gun's speed multiplier and
spread pattern are kept. Throwable guns ignore the overrides.

API **0.18** also adds `FlansEquipment.getShieldProperties(weapon)`, which reads a held
Flan shield as an `EquippedShieldProperties` record: the share of frontal damage it
absorbs, its chance to block a frontal melee hit or thrown weapon, and the strongest
melee hit it can block. It is empty for any item that is not a Flan shield.

API **0.18** also adds `IEquipmentPolicy.flansArmorProtects(source)`, which
narrows `flansArmorEffects()` to one incoming hit. Flan armor defense and bullet
defense only reduce a hit for which it returns true; by default it returns
`flansArmorEffects()`. The NPC module uses both to let an NPC keep its own value
for single equipment statistics while equipment authority stays on; its
statistic list, readouts and editor locks stay in the NPC module.

API **0.19** adds `FlansEquipment.getWeaponTraits(weapon, ammunition)`,
which reads what a Flan gun is built for as a `WeaponTraits` record: the
magnification of the sight in use, the attached scope's or else the gun's own, and
the rounds the gun holds when fully loaded. The magazine is measured with the
loaded ammunition, else the given stack when the gun takes it, else the first
ammunition the gun takes; it is 0 for a gun that takes none. It is empty for any
item that is not a Flan gun. The NPC module sorts held guns into tactic roles with
it; the roles and their tactics stay in the NPC module.

API **1.9** adds `FlansEquipment.getWeaponKind(weapon)`, which tells whether a Flan
gun item attacks at range, is thrown or is a shield, as a `WeaponKind` record read
from the gun's definition alone. Its three flags agree with those of
`getWeaponProperties`, but it neither copies the stack nor works out any statistic
from its attachments and ammunition, so it is cheap enough to ask every tick what
an entity holds. It is empty for any item that is not a Flan gun. The NPC module
uses it wherever its AI only needs to know what kind of weapon an NPC holds.

Living entities may implement `IEquipmentPolicy` to gate Flan armor effects,
held-shield behavior, weapon poses and armor limb animation separately. All four
policies default to enabled. API 0.9 adds a fifth,
`flansGunShotAnimations()`, described above. Entities without the policy retain normal behavior.
The client-only `FlansEquipmentRender.applyWeaponPose` lets a custom humanoid
animation pipeline apply equipment poses after its own animation.

`IEquipmentPolicy.flansmodultimateArmorPotionEffects()` separately controls
armor-granted potion effects on the server and defaults to `flansArmorEffects()`.
Returning false removes tracked armor potion effects through the normal armor
effect cleanup, without disabling armor protection, attributes or movement bonuses.
The NPC editor exposes this as **Wolff's Mod > Equipment > Armor potion effects**,
enabled by default for both new NPCs and older saves.

NPC widget mappings, armor protection previews, vanilla weapon dispatch and the
Custom NPCs-specific `NpcWeaponAdapter` stay in the NPC module. The main mod and
public API have no Custom NPCs dependency.

## Client: model previews

`com.flansmodultimate.api.client.FlansModelPreviews` draws static previews of AA gun and driveable models, for a GUI, a custom entity or a block entity. Call it on the client render thread only.

- `render(type, poseStack, vertexConsumer, light, overlay, red, green, blue, alpha)` draws the model with its origin at the pose origin, facing -Z like a vanilla entity model, with Y up. The model is at rest: turrets face forward, doors are closed and gear is down. Lift a driveable by its resting height to stand it on the ground. The tint is multiplied with the definition's own colour. All render passes go to the one buffer given, so glowing parts are drawn like the others. It returns false when the definition has no model to preview.
- `getRenderType(type, texture)` returns the render type the model should be drawn with, honouring the client's rendering options.

API `0.3` also provides `renderWorld(type, entity, partialTick, entityPose, renderOffset, texture, poseStack, buffers, light, overlay, red, green, blue, alpha)` for a static model used as an entity's ordinary body. It uses the shared GPU cache, projected-size detail reduction, supported fancy-track envelopes and eligible distant driveable impostors. The model origin and facing match `render`.

Pass the actual body skin, including custom skins, and preserve the packed overlay for damage flashes. `entityPose` is a snapshot taken on entry to the renderer, before living-model rotation, scale and offsets; `renderOffset` is the renderer's displacement from the interpolated entity position, in world blocks. `poseStack` holds the restored model origin, with Y up and facing -Z. History uses weak entity keys and is cleared on model reload.

Call this only for the ordinary body pass. Outlines, glint, invisible bodies and extra texture layers must keep their original consumer. The GPU cache retains its normal compatibility checks. Orthographic menu previews keep full detail; nonstandard buffer sources keep geometry. Mechas, partially transparent models, mirrored/nonuniform scales and sheared transforms keep exact geometry instead of impostors. NPC size, tilt, tint and damage overlays are retained, and tint does not create a separate atlas entry. The existing single-consumer `render` method remains available.

## Depending on Flan's Mod Ultimate

Most addons work with or without Flan's Mod Ultimate installed. To make it an optional dependency:

1. Declare it in your `mods.toml`, so it loads before your mod when present:

   ```toml
   [[dependencies.yourmodid]]
       modId="flansmodultimate"
       mandatory=false
       versionRange="[2.1,)"
       ordering="AFTER"
       side="BOTH"
   ```

2. Check that it is loaded before touching the API:

   ```java
   if (ModList.get().isLoaded("flansmodultimate"))
       FlansCompat.init();
   ```

3. Keep every reference to `com.flansmodultimate.api` inside classes such as `FlansCompat` that are only loaded after that check. The JVM resolves the types a class uses when it loads that class, so a single API type in a class that is always loaded crashes the game when Flan's Mod Ultimate is missing. Do not use API types as fields, parameters or return types of such always-loaded classes either.

4. Keep client API calls (`com.flansmodultimate.api.client`) in client-only classes, as with any client code.

Make it `mandatory=true` instead if your mod cannot work without Flan's Mod Ultimate; the rules above then only matter for the client package.

Check definitions from registry events onwards, never from your mod's constructor: mods are constructed in parallel, so the content packs may not be read yet.

## Stability

Every API type carries a JetBrains `@ApiStatus` annotation, which IDEs such as IntelliJ IDEA show as a warning where you use it:

| Annotation | Meaning |
|---|---|
| `@ApiStatus.Experimental` | May still change between versions. All of the API is experimental for now. |
| `@ApiStatus.NonExtendable` | Implemented by Flan's Mod Ultimate only. Use it, do not implement it. |

Every API interface is currently non-extendable: Flan's Mod Ultimate implements them, other mods use them.

The API only grows by addition. Members are deprecated before they are removed, and stay at least until the next major version.

## NPC distance integration (API 0.4)

`IFlanNpcDistance` is an experimental common API contract for NPC adapters. It exposes
whether an NPC uses the Flan NPC distance settings, its saved explicit opt-in, and a
server-thread setter for that opt-in. Implementations must persist and synchronize
the explicit flag. Flan model recognition may independently enable the settings.

`FlansModApi.refreshEntityTracking(ServerLevel)` requests a reevaluation of player
tracking on the next server tick after an addon changes distance classification.
Both methods belong on the server thread; distance queries are safe on either
entity-owning thread. Custom NPCs classes remain entirely in the NPC module.

These distance contracts were introduced in API `0.4`. API artifacts still require an explicit
separate publication before depending on their new Maven coordinates.

## Internal registry source migration

The mod entry point delegates registry definitions and startup helpers to smaller
classes. Internal entity suppliers formerly accessed as `FlansMod.bulletEntity`
(and the other entity fields) now live in `com.flansmodultimate.FlansModEntities`.
Block and block-entity suppliers now live in `com.flansmodultimate.FlansModBlocks`,
item suppliers in `com.flansmodultimate.FlansModItems`, and particle suppliers in
`com.flansmodultimate.FlansModParticles`; use these owners directly.
Built-in `SOUND_*` name constants now live in `com.flansmodultimate.FlansModSounds`.
Texture constants (`DEFAULT_BULLET_TEXTURE`, `DEFAULT_BULLET_TRAIL_TEXTURE`,
`FALLBACK_TEXTURE`, and `TEXTURE_*`) now live in `com.flansmodultimate.FlansModTextures`.
Menu suppliers such as `FlansMod.gunWorkbenchMenu` now live in
`com.flansmodultimate.FlansModMenus`. Source integrations using these internal fields
must update their imports and field owners. Registry IDs, saved-world identities,
content-pack formats, and the supported `com.flansmodultimate.api` contracts are
unchanged.

## Server-edited teams and classes (API 0.19)

`getTeams()` and `getTeam(String)` return effective server-edited definitions, excluding disabled entries. `FlansModApi.getPlayerClasses()` enumerates every effective class, including unassigned custom classes; `getPlayerClass(String)` resolves one. Clients see the server definitions after login synchronization; server-thread queries use server state independently of an integrated client.

`IPlayerClass.usesTeamArmour(EquipmentSlot)` defaults to true. When false, an empty class piece explicitly clears that slot rather than inheriting the team uniform. NPC equipment consumers should check it before falling back to the team. Editor-authored skin references can be available on a dedicated server; pack texture references otherwise retain their existing client resolution.

`IPlayerClass.getClassSlots(teamSize)` (API 2.6) gives how many members of a team of that size may use the class by its `ClassLimit` and `ClassLimitPercent`, empty without a limit, on either side. `FlansTeams.getFreeClassSlots(team, playerClass, combatants)` (API 2.6) gives how many of an addon's combatants may use it in the round being played, those already using it included: the team's players take their slots first, and the `disableClassLimits` round rule makes it empty. Call it on the server thread.

## Teams rounds and combatants (API 0.20)

API 1.12 adds `FlansTeams.findShipSpawn(level, origin)` for server-thread ship placement. It returns the nearest clear water surface within a three-dimensional radius of 64 blocks, searching loaded chunks only (including underground water), or an empty `Optional` when spawning must wait. The position is the bottom centre of the block above water; apply the vehicle's placement offset afterward. Teams vehicle spawners and NPC ship bots share this rule. This checks the water surface, not the clearance or depth of the entire hull.

`FlansTeams` opens the Teams game modes to addons: the rotation, the round being
played, its events, and **combatants**, non-player entities that fight for a team.
Everything is for the server thread; elsewhere queries return nothing and changes
are refused. Sides are numbered from 0 in the order their first team is listed,
and -1 means no side.

| Type | Gives |
|---|---|
| `FlansTeams` | `getRounds()`, `getRunningRound()`, `setRoundExtensionData(round, key, tag)`, `getTeam(entity)` for players and combatants, `assignCombatant(entity, team[, captureWeight])`, `releaseCombatant`, `isCombatant`, `applyDeathDropRules(drops)` to give a dying combatant the Teams `weaponDrops` and `armourDrops` rules (API 1.9), `getCaptureWeight`, `areEnemies`, `addListener`/`removeListener`, `addRespawnRule`/`removeRespawnRule`, `addSpawnProvider`/`removeSpawnProvider`. |
| `ITeamsRound` | A rotation entry: id, map, game type id, teams, `getSideOf(team)`, `getTeamsOfSide(side)`, `areTeamsAllied`, time and score limits, `getAttackingSide()` for a Domination or Conquest round played attacker against defender, and `getExtensionData(key)`. |
| `ITeamsLiveRound` | One playing of an entry: `getInstanceId()`, `isRunning()`, the dimension, `getScore(side)`, the clock, `getAttackingSide()`/`getDefendingSide()` in Assault, `getCapturePoints()`, `getSpawnPositions(team)`, `getSpawners()`, and `mayCapture(side)`, false for the defenders of a round played attacker against defender. |
| `TeamsCapturePoint` | A capture point as read: letter, name, position, radius, owner and capturing side, progress, whether it is contested and whether it is a spawn point. |
| `TeamsSpawner` | A spawner block of the map: kind (player, item, vehicle), position, connected base and the team holding it. |
| `ITeamsListener` | Optional callbacks: `roundStarted`, `roundEnded` with the winning team or null, `capturePointChanged` with the previous owner side, and `combatantKilled` with the victim, killer and damage source. |
| `ITeamsSpawnProvider` | Offers where a player takes the field again, ahead of the game type's spawn point: `spawnPosition(round, player, team, reason)`, asked on the same occasions as the respawn rules once they let the player back; the first position offered wins. |
| `ITeamsRespawnRule` | Decides whether a player may take the field again: `mayRespawn(round, player, team, reason)`, with the reason `DIED`, `JOINED` or `CHANGED_TEAM`. |
| `TeamsScoreEntry` | A scoreboard row an addon adds beside a team's players with `FlansTeams.setScoreboardEntries(team, rows)`: name, score, kills, deaths and class label. Rows are ranked with the players and dropped when the round ends. |
| `FlansTeams.declareWinner(team)` | Ends the running round with that team's side as the winner, for rules an addon adds, such as a side running out of reinforcements. |
| `TeamsFlag` | A Capture the Flag flag of the round, from `ITeamsLiveRound.getFlags()`: owner, position, home, whether it is at home and its carrier. Combatants take, return and capture flags by touching them, by the rules players follow by clicking. |
| `FlansTeamsClient` (client) | `isLocalPlayerPlaying()` and `isAllyOfLocalPlayer(team)`, from the round state clients receive. |

API 0.20 also adds `IDriveableType.isHelicopter()`,
`FlansEquipment.createDefaultAmmunition(gun)`, `FlansEquipment.deployParachute(entity)`,
which opens a parachute over any living entity, and
`FlansEntityTypes.spawnDriveable(level, type, position, yaw, health)`, which places an
empty driveable worn down to a share of its hit points, a full stack of the ammunition a gun
definition is issued with by default. The NPC module uses all of these for
[Teams Bots](Teams-Bots).

A combatant counts for its team as a player does while the round it was assigned
in is played:

- its allies cannot hurt it, and it cannot hurt them, unless the game type allows
  friendly fire; in Deathmatch everyone fights everyone;
- it stands on capture points with its capture weight, where a player weighs 1:
  capture pace follows the summed weight of each side, and a weight of 0 keeps it
  off the points;
- its kills score for its team, its deaths are scored like a player's (an Assault
  attacker costs a reinforcement), and a player who kills it gets the kill;
- it appears in the kill feed under its display name and its team's colour.

The assignment is saved with the entity and lapses on its own when that round ends,
so an addon does not have to clean up. Players cannot be assigned; they choose their
team in the team menu.

Extension data is an addon's own `CompoundTag`, kept with a rotation entry under a
namespaced key and saved with the rotation. Readers get a copy; an empty tag removes
the key. Listeners run after Flan's Mod Ultimate has handled an event; one that
throws is logged and skipped.

For the NPC module's class roles, suppression and squad spawns, API 0.21 adds
`FlansEquipment.getToolProperties(tool)` (whether a Flan tool heals or repairs, and by
how much), `FlansEquipment.getArmorPenetration(gun, ammunition)` (millimetres at 100
metres), `FlansEquipment.createDefaultAmmunition(heldGun)`,
`FlansEntityTypes.getDriveableType(entity)`, `FlansEntityTypes.getHealthShare(entity)` and
`FlansEntityTypes.repair(entity, from, amount)` (a repair tool's repair, for repairers that
are no players), and `FlansProjectiles.addSuppressionListener(listener)`: an
`ISuppressionListener` hears every Flan round that passes close to a mob, with the
shooter and an intensity from the round's damage and how near it came, by the same
near-miss rules that suppress players.

Respawn rules run before a player takes the field again: after dying, on joining a team
while the round runs, or on changing sides without dying. They are never asked when a
round starts, nor when the auto-balancer or a game type moves a player. Every rule is
asked, and the player comes back only when all of them allow it; a rule that allows a
respawn may charge for it then, as the NPC module does with its side tickets. A player
held back stays on their team in spectator mode until the round ends. A rule that
throws is logged and counts as allowing.

### Automated seat gunners

`ISeat` lets a non-player occupant, such as an NPC, man a seat gun:

- `setAutomatedAim(yaw, pitch)` turns the seat towards an aim relative to the
  driveable, at the seat's aiming speed and within its limits. Call it once per tick;
  calling more often does not turn faster.
- `aimAt(position)` solves the aim that points the seat gun at a world position,
  whatever the driveable's orientation or turret, and turns towards it. Leading a
  moving target and dropping for range are up to the caller.
- `setAutomatedTriggers(primary, secondary)` holds or releases the triggers. The gun
  fires at its own cadence and fire mode, with the driveable's ammunition, until the
  triggers are released or the occupant leaves.
- `getGunOrigin()` and `getGunDirection()` read where the seat gun fires from and along.

All of them refuse while a player sits in the seat: a player's input always wins.
An entity that implements `IFlanSeatOccupant` sits in seats as a player does, rather
than with its feet on the seat anchor; Custom NPCs do so through the NPC module.

Since API 1.8, an occupant whose seat supplies its body yaw can return `true` from
`IFlanSeatOccupant.flansmodultimateHasSeatBodyRotation()` while aboard. The renderer
then preserves that body yaw instead of applying vanilla's body clamp towards a
living mount. Sitting animations and head rotation are preserved. The default is
`false`; this method is read on the client render thread. The NPC module opts in
for crew riding vehicle NPCs, so turret and gunner bodies retain their seat angles.

### Automated drivers (API 0.23)

A non-player occupant of the seat that controls a driveable's movement, normally the
driver's, can drive it as a player at the keys would:

- `setAutomatedDriving(controls)` holds the `DriveControl`s given and releases the
  others: `FORWARD`, `BACKWARD`, `LEFT`, `RIGHT`, `ASCEND`, `DESCEND`, `ROLL_LEFT`,
  `ROLL_RIGHT` and `BRAKE`, each doing what the player's key of the same name does for
  that kind of driveable. The engine starts, fuel is used and damage limits the
  driveable as for a player. The controls stay as set until changed and are released
  when the occupant leaves.
- `getDriveDirection()` reads the horizontal direction `FORWARD` moves the driveable in:
  where a vehicle's hull or a plane's nose points, or where a mecha's torso faces.
  `RIGHT` steers a vehicle or plane to the right of that, and steps a mecha that way. A
  wheeled vehicle only turns while it rolls, and turns the other way round while it
  rolls backward; a tracked one turns on the spot.
- `getDriverWeaponOrigin(secondary)` and `getDriverWeaponDirection(secondary)` read where
  the weapon of the driver's primary or secondary trigger fires from and along: the
  first shoot point of that weapon bank, or the mecha hand holding a gun.

The seat-gunner calls above work for the driver too. `setAutomatedAim` and `aimAt` turn
the turret, or a mecha's torso, as a player driver's aim does; without a gun of its own
in the seat, `aimAt` points the driveable's primary weapon, or else its secondary one.
`setAutomatedTriggers` fires the driveable's weapons. A semi-automatic weapon fires once
each time its trigger is pressed, so release the trigger between shots.

`FlansEntityTypes.isWreck(entity)` tells a destroyed driveable left as a wreck, which
nobody can board, from one that still works.

For aircraft the keys are those of a pilot: `FORWARD` and `BACKWARD` move the throttle
lever, which stays where it is left and is a rotorcraft's collective; `ASCEND` and
`DESCEND` pull the nose up and push it down; `LEFT` and `RIGHT` yaw; `ROLL_LEFT` and
`ROLL_RIGHT` bank.

### Reading a driveable's attitude (API 0.24)

To fly by these keys, an automated pilot reads the aircraft through `FlansEntityTypes`,
on the server:

- `getAttitude(entity)` gives a `DriveableAttitude`: the world directions the front, a
  plane's nose, and the roof point in, with `pitch()` in degrees above the horizon,
  `heading()` as Minecraft's yaw, and `bank()` in degrees rolled to the right, beyond 90
  upside down.
- `getThrottle(entity)` reads where the throttle lever stands, from -1 in full reverse to
  1; about half of a rotorcraft's collective holds a hover once its rotor has spun up.
- `getAircraftMode(entity)` tells whether a plane flies on its wings (`FIXED_WING`), on its
  rotors (`ROTORCRAFT`, a VTOL in hover mode included) or freely in six degrees (`SIX_DOF`).
- `isGrounded(entity)` tells whether a driveable rests on the ground or on its wheels.

### Owners and locks (API 0.25)

`FlansEntityTypes.getOwner(entity)` gives the player who owns a driveable, the one who
placed it or who first locked it with a key, and `isLocked(entity)` tells whether it is
locked with a key, which only its owner and the key's holder may then use. The NPC
module reads both to decide which driveables an NPC may take.

### Fuel (API 0.25)

`FlansEntityTypes.getFuelShare(entity)` reads the share of a driveable's fuel tank still
filled, from 0 to 1. It is empty for a driveable without a tank and while the Teams
rules let driveables run without fuel.

### Leading and dropping (API 0.25)

`ISeat.getDriverWeaponBallistics(secondary)` tells how what the weapon of the driver's
trigger has loaded flies, as the driveable resolves its shot: a `WeaponBallistics` with
its launch `speed` in blocks per tick (0 for a shot that hits along its line at once), the
`gravity` taken off its vertical velocity and the share of its velocity it keeps each tick
(`drag`), after it moved by that velocity. `dropped` marks a bomb, which leaves at the
driveable's own velocity instead of a speed. It is empty with nothing loaded and for a
mecha's hand guns.

Choosing where to go and steering or flying there are up to the caller: the NPC module
drives along an NPC's path and flies to where it ends, see
[Driving Flan's driveables](NPC-Vehicles-and-Soldiers#driving-flans-driveables).

## Ground handling inspection (source API 0.26)

`FlansEntityTypes.getGroundHandling(type)` returns immutable `GroundHandling` with
optional absolute `turnRate()` (degrees/second), `turningRadius()` (blocks) and
`reverseShare()` (reverse/forward speed ratio). It reads definitions without spawning
entities, on either side after content loading. Empty fields mean the consumer must
use its own fallback; unsupported types return `GroundHandling.EMPTY`.

The inspection honors the current force-legacy and speed-scale settings. Wheeled
radius comes from real reference speed divided by angular speed; tracked vehicles
have no rolling radius. A definition that forbids reverse reports a zero ratio.
Legacy steering coefficients and engine-dependent acceleration/braking are not
reported as absolute limits. The NPC module uses this contract for model movement;
driver policy remains internal. This contract is present on both maintained versions.
Publishing an API artifact still requires an explicit release action.

## Ground propulsion inspection (source API 0.29)

`FlansEntityTypes.getGroundPropulsion(type)` returns an optional `GroundPropulsion`
for a ground vehicle definition: how it speeds up, tops out and slows down along its
hull on level ground, as a player-driven vehicle of that definition does. It reads
definitions without spawning entities, on either side after content loading, and is
empty for anything but a ground vehicle with a usable top speed.

| Method | Meaning |
| --- | --- |
| `topSpeed()`, `reverseSpeed()` | Speeds in blocks per tick the vehicle settles at under full forward or reverse demand. Reverse is 0 when the definition cannot reverse. |
| `acceleration(speed)` | Speed gained per tick, in blocks per tick squared, under full demand at that speed. |
| `deceleration(speed, brake)` | Speed lost per tick at that speed, from 0 (off the pedals) to 1 (full brake). |
| `realistic()`, `massKg()`, `enginePowerKw()` | Whether a complete real-world profile supplies the values, and the mass and reference power it uses. |

Under a complete real-world profile the response is the derived power model: engine
power against mass, with resistance calibrated to the authored top speed, so
acceleration falls to zero at that speed. Otherwise it is the legacy throttle
response: the pedal ramp (or `UseRealisticAcceleration` with the reference engine),
grip and drag, `BrakingModifier` and `ThrottleDecay`. Values honor the current
force-legacy, speed-scale and maximum-speed settings, and assume the reference
engine, intact parts and the overworld's drag; installed engine parts, damage,
slopes and water are not included. The NPC module drives vehicle models with it.

## Default vehicle ammunition (source API 0.27)

`FlansEquipment.createDefaultAmmunition(vehicle, secondary)` creates a full stack
for the selected driver weapon bank without creating an entity or filling an
inventory. Since API 1.1 it also accepts an AA gun, whose default is the first
ammunition it lists. It returns empty when the bank has no default ammunition. Addons can
use the stack as an infinite-ammunition template. The NPC module uses it when it
carries nothing its model can fire and ammunition consumption is disabled.

`FlansEquipment.acceptsAmmunition(vehicle, secondary, ammunition)` (API 1.1) tells
whether an AA gun, or the selected bank of a driveable, can fire a stack: a round
one of the bank's mounted guns takes, ordnance of the bank's kind the driveable
lists, or ammunition the AA gun lists. Either side after content loading.

## Client: mounted muzzle flashes (API 0.30)

`FlansProjectiles.hasMuzzleFlash(platform, muzzle, secondary)` checks flash availability on either side without loading client models. A mounted gun can supply its own flash; the vehicle's `FlashModel DefaultFlash` supplies a fallback for guns and shells.

On the client render thread, `FlansMuzzleFlashes.render(weapon, platform, frame, scale, poseStack, buffers)` draws the selected flash at the physical muzzle. Put the pose origin at the barrel tip with +X along the barrel and Y up; `scale` is the additional entity-size multiplier. Pass elapsed shot ticks (0–2). It respects the client's flash-style setting and the mounted gun's model and flash scale. The caller owns shot synchronization and the short visual lifetime. It emits no particles.

## Teams command centre (API 0.31)

The [Teams Command Centre](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Teams-Command-Centre) takes pages from addons. A page shows data a server-side **section** provides and changes things by running `/teams` commands, so an addon needs no packets of its own.

- `FlansCommandCentre.addSection(key, player -> tag)` registers a section during mod setup. The server builds it for each operator whenever it sends the screen's state: after every command and every few seconds while the screen is open. Keep it quick and small. An exception leaves the section out of that one state.
- `FlansCommandCentreClient.addPage(page)` adds an `ICommandCentrePage` during client setup; `FlansCommandCentreClient.open(pageId)` asks the server to open the screen on a page.
- A page's `init(view)` lays it out from `view.getSection(key)` every time the state changes; `isAvailable(view)` usually returns `view.hasSection(key)`, which hides the page when the addon is missing on the server. `render` draws panels and text under the widgets.
- `ICommandCentreView` gives the content area, `addWidget` for vanilla widgets, `addField` for text fields whose text and focus survive refreshes (they show their initial value again after a command from the page succeeds), `addList` for selectable rows (`CommandCentreRow`) whose scroll position is kept, `runCommand` (only `/teams` commands are run, with the operator's permissions; the output appears in the status bar), `confirm`, `showMessage`, `showPage`, `rebuild` and `drawPanel`.

The NPC Vehicles & Soldiers module adds its Factions, Skirmishes, Wars and Bots pages this way.

## Carried parachutes (API 1.5)

`FlansEquipment.isUsableParachute(stack)` tells whether a stack is a Flan parachute
tool with a use left, on either side. On the server,
`FlansEquipment.deployParachute(entity, stack)` opens a parachute of that tool over
a living entity, as a player using it does, and spends one of its uses: a tool with
limited uses is damaged by one, and one destroyed once used up shrinks; a
creative-mode player spends nothing. It returns false, spending nothing, for another
stack, on a client, or without room above the entity. Unlike
`FlansEquipment.deployParachute(entity)`, which takes any loaded parachute tool and
spends nothing, it needs a parachute the entity carries.
`FlansEquipment.isUnderParachute(entity)` tells whether a living entity hangs from
an open parachute. The parachute steers by its rider's forward and strafe movement
along where the rider faces, so a mod steers a non-player rider by turning it and
setting that movement.

The NPC Vehicles & Soldiers module opens carried parachutes for falling NPCs and
for crew jumping from aircraft.

## Repair bridge (API 1.5)

Entities wearing driveable parts can implement
com.flansmodultimate.api.parts.IFlanRepairTarget in addition to their part-body
contract. It handles bounded tool repairs, full operator restoration, timed
session requests and material-backed rebuilding. Implementations must reject
dead entities, decide eligibility on the server, and keep their entity HP and
part HP consistent after every mutation.

FlansRepairs provides shared field/crew rates, repair settings, part dependency
validation, material costs, tool reach/cooldown/durability, carrier support tests,
nanorepair upgrade inspection and fuel-can consumption. Tool amounts are in the
content definition's part HP, regardless of an NPC's entity maximum health.
FlansEntityTypes.repair also dispatches to compatible repair targets; use
FlansRepairs.useTool when actual carried-tool consumption is required.

The NPC Vehicles & Soldiers module uses this bridge for Blowtorches, engineer
bots, stationary maintenance, ship damage control, aircraft servicing and
fuel-backed mecha nanorepair. No Custom NPCs classes are referenced by the main
mod or the API. Mutating calls belong on the entity level's server thread.

## Client: debug markers and the change-seat key (API 1.6)

On the client thread, `FlansDebugMarkers.isDebugMode()` tells whether Flan's debug
mode, toggled with the debug key, is on. `FlansDebugMarkers.point(position, ticks,
red, green, blue)` marks a world position and `FlansDebugMarkers.vector(start,
offset, ticks, red, green, blue)` draws a line from `start` to `start + offset`, both
in blocks, with colour channels from 0 to 1. Marks show only while debug mode is
on and last the given number of client ticks, so renew them each tick to keep
them. Flan's driveables mark their driver's seat in blue (0, 0.45, 1), other
seats in magenta (1, 0, 1), each with a line 2 blocks up, and seat-gun muzzles in
green (0, 1, 0.25) with a line along the barrel.

`FlansDriveableKeys.changeSeat()` returns the bind players set for moving to the
next free seat. Its conflict context is live only while the local player rides a
Flan's driveable, so outside one it neither counts clicks nor reports itself
down: an addon vehicle reads the state of the key or mouse button it is bound to
instead.

The NPC Vehicles & Soldiers module marks the seats of vehicle NPCs the same way
and moves players riding them to the next free seat with this key.


`FlansTeams.usesRoundRegeneration(LivingEntity)` (API 1.10) tells an addon, on the server thread, whether Teams owns a player's or combatant soldier's passive regeneration. When true, skip native automatic healing even if regeneration is disabled in the round; Teams supplies the configured rule's healing. Explicit medical healing, potion effects and vehicle repairs remain independent.

`FlansEntityTypes.collisionDamageSource(vehicle, controller)` (API 1.10) creates server-side impact damage that retains a vehicle or NPC vehicle model name for death messages and credits the driver. Pass `null` for an unmanned vehicle.

`FlansTeams.applyBotHealthOverride(LivingEntity, boolean)` (API 1.11) applies the global `botHealth` maximum in hit points on the server thread, independently of active rounds. Addons call it after updating their own health attributes and when membership changes, passing `true` for bots and `false` when an entity leaves their forces. It preserves the remaining health percentage and saves its own attribute modifier with the entity; `0` restores the native maximum without changing the base attribute.

## Armour inspection (API 1.15)

`IDriveableType.getPartArmor(part, outwardNormal)` reads an optional authored nominal plate in millimetres, with separate kinetic and HEAT thickness. The semantic part frame is front -Z, right +X and roof +Y. Missing plate data stays unknown; slope, impact angle and live entity overrides are excluded. `getModelScale()` exposes the definition scale for geometry queries.

`FlansProjectiles.getArmorPerformance(ammunition, sequence)` returns optional nominal penetration at 100 metres and whether the round uses HEAT protection. The sequence selects a round from a mixed belt. Both queries are read-only and usable on either side after content loading. They do not predict an exact damage result. The NPC module uses them for equipment and movement decisions; the AI itself remains in the NPC module.

API 1.16 also returns `AmmunitionArmor.projectileMassGrams()` (zero means unspecified), preserving the older two-argument constructor. The overload `getArmorPerformance(ammunition, sequence, weapon, platform)` includes weapon and fallback platform ammunition overrides. `ISeat.getDriverWeaponArmor(secondary)` and `getGunArmor()` inspect the next loaded round on the server thread; unknown or unsupported ammunition returns empty. `FlansEntityTypes.getTurretYaw(entity)` reads a real driveable's turret yaw relative to the hull in degrees.

`FlansEntityTypes.getArmorAlongRay(vehicle, origin, end)` inspects the first intact part intersecting a world-space segment, using the driveable's existing collision geometry. It returns the nominal plate on the actual face struck, or empty for no intersection or unknown armour. To distinguish an exposed rider from one behind armour, end the segment at the near surface of the rider's hitbox. This query runs on the entity's level thread and applies no damage.

Register an `IArmorImpactListener` with `FlansProjectiles.addArmorImpactListener`, and remove it with `removeArmorImpactListener`. Callbacks run on the server thread for actual armour tests with a known living attacker, on real driveables and addon vehicle bodies, including hitscan. They provide the attacker, target, legacy part name, struck face normal (front -Z, right +X, roof +Y in the part's frame), resolved ammunition performance and whether armour blocked the round. A penetration does not guarantee damage; misses and terrain hits produce no callback. The NPC module uses confirmed heavy-round failures to decide when to manoeuvre rather than treating every shot fired as a hit.


### Shared settings presets (API 1.20)

An addon registers a server-thread `ISettingsPresets` implementation with `FlansCommandCentre.addPresets(libraryId, implementation)` during setup. The contract exposes named snapshots, capture, validation, durable save/remove, preview and application. The common command-centre service checks operator permission for every network request and provides `/teams preset <library> ...` command equivalents. Implementations must validate their configuration before changing anything, protect built-in entries, and throw on persistence errors. Tags describe configuration, never live entities or world state.

On the client thread, call `FlansCommandCentreClient.openPresets(libraryId, target)` to open the shared manager over the current screen. The target is a library-specific string: the NPC module uses a rotation index, `current` or `all`. Client-side files use versioned JSON envelopes and start in `config/<namespace>/presets/<path>/`; library IDs must have a single path segment. Imports add presets to the server library without applying them, and exports download to the operator's computer. The NPC module retains ownership of bot settings, dependency checks and its existing preset storage; it has no dependency on the main mod's implementation classes.

## Placed gun control (API 1.21)

Placed deployable and AA gun entities implement `IEmplacement`. Addons can inspect the weapon, live ammunition, muzzle and operator position, test the mechanical firing arc, aim a mounted living operator, and renew non-player firing intent each server tick. The mount retains its own traverse speed, reload timing, cadence, projectiles and firing effects. Sentry AA guns do not offer an operator position.

`reloadEmplacement(operator, supplier, virtual)` requests compatible magazines only when the mount needs them. Each supplier result transfers ownership: remove finite magazines from the supplying inventory. Virtual magazines still run dry and reload, but are excluded from saves and drops and disappear when their operator leaves. Intent expires when not renewed or when the operator changes. All mutations run on the server thread.

`FlansEmplacements.deploy(operator, weapon, supportBlock, facing)` validates solid support, clear space and an operator position before placing a carried deployable gun. It removes one item only after successful placement. Target choice, navigation and the choice of finite or virtual supplies belong to the addon.

`IFlanSeatOccupant.flansmodultimateMayYieldSeat(player, deployment)` offers an occupied seat without changing state; `flansmodultimateYieldSeat(player, deployment)` performs a cooperative server-side handoff after entry checks. Both default to false for compatibility. `deployment` distinguishes vehicle-spawner deployment from direct mounting and seat cycling. Implementations validate alliances, move aside or dismount, and prevent immediate reboarding. The NPC module uses these hooks for real seats, deployable guns and AA guns; the core mod never references Custom NPCs classes.

`FlansEntityTypes.spawnDriveableWreck(level, type, position, yaw, paintjob)` creates a non-repairable wreck on the server level thread without another death explosion or item drops. It uses `driveableWreckLifetime`, respects `NoWreck`, and returns empty when disabled or placement fails. The NPC module uses this for destroyed Teams vehicle bots whose repairable-wreck roll fails.

`FlansEntityTypes.hidesOccupants(type, doorsOpen)` (API 1.23) reads the definition's unconditional and door-dependent occupant hiding rules on either side after content loading. Non-driveables return false. Addons should suppress the entire rider, including equipment, while true. NPC vehicle crews use the same doors state as their animated model; explicitly hidden seats remain hidden.

## Occupant visibility and reload pouches (API 1.24)

`FlansEntityTypes.hidesOccupants(type, doorsOpen, seatIndex)` adds the seat's authored
hiding rule to unconditional and door-dependent hiding. Seat indices are those of
the definition, including zero for the driver. The two-argument overload continues
to query only the whole vehicle's hiding rules. Both are read-only and available
on either side after content loading.

`FlansEquipment.getReloadTimeMultiplier(holder, weapon)` reads the wearer's matching
armor pouches on the holder's level thread. It returns the fastest applicable
positive duration multiplier, or one without a match; pouches do not stack. NPC
held-gun reloads apply it when starting the reload, while native player reloads
apply it before the single-round reload/cadence rule. Addons should multiply their base
held-gun reload duration once and retain their existing cadence rules.

`FlansEntityTypes.getHullFootprint(type)` returns an optional `HullFootprint(length, width, height)`
in blocks, from the definition's collision hull without turret or barrels. Dimensions are centred
on the entity position, so an offset hull counts twice its furthest reach. Read on either side
after content loading; unsupported definitions or missing hull shapes return empty.

`FlansTeams.getBotCorpseLife()` reads the Teams corpse rules on the server thread: empty means
normal removal, a positive value is seconds after the death animation, and zero keeps the body
until the battle ends. Addons own body removal. Hold `deathTime` at
`FlansCorpses.DEATH_ANIMATION_TICKS` (20) or above to retain the fallen pose;
`FlansCorpses.hurtFlashing(entity)` excludes the lingering body from the red hurt tint.

## Melee blocking (API 2.3)

`FlansEquipment.getBlockProperties(weapon)` reads a Flan weapon that can block, such as a lightsaber,
as an `EquippedBlockProperties` record: the longest a block lasts in ticks, whether a player's block
lasts only while the key is held, the holder's movement speed multiplier while blocking, the chance
to deflect a frontal projectile, and the strongest frontal melee hit the block still stops. It is
empty for any other item.

`FlansEquipment.raiseMeleeBlock(holder, hand)` raises a block with the weapon in that hand for its
block time, unless one is already raised with that hand, and returns whether a block is up afterwards.
`lowerMeleeBlock(holder)` lowers it early, and `isMeleeBlocking(holder)` reads it on either side. While a
block is up the holder is slowed, cannot strike, blocks frontal melee hits and may deflect projectiles;
nearby clients show the guard. Raise and lower on the server level thread. The NPC module raises the
guard of melee soldiers against ranged enemies in view and melee enemies in reach, and lowers it to strike.

## Era restrictions (API 2.3)

`FlansEras` exposes [era restrictions](Era-Restrictions), which limit equipment to a period of history.
`isAllowed(subject, type)` and `isClassAllowed(subject, playerClass)` say whether every restriction
covering an entity lets it have and use a content type, or everything a Teams class grants; an
operator who bypasses them is always allowed. Off the server they allow everything.

To judge what an entity will be given before it exists, such as a bot's class and vehicle,
`contextAt(level, roundCombatant)` returns an immutable `IEraContext` holding the level's server and
dimension restrictions and, for a combatant of the running Teams round, the round's. `with(key,
restriction)` adds one more, such as a battle's, and `allows(type)` and `allowsClass(playerClass)`
judge against all of them.

An addon adds restrictions of its own by registering an `IEraScope` once with `addScope`. Its
`restrictionsFor(subject)` returns the `EraScopeRestriction` records covering an entity, each a key
shown to operators, such as a battle's name, and a restriction in its one-line form. Name only the
entities the scope's battle or game spawned: a Flan's entity that one of its restrictions blocks is
despawned. `validateRestriction(text)` returns a restriction's canonical form, or throws
`IllegalArgumentException` with a message fit for an operator when it cannot be read, names an unknown
era, has reversed bounds or asks to despawn, which only server and dimension restrictions may. Call
`restrictionsChanged(server)` after a scope's restrictions change, such as when a battle starts or
ends, so clients are told and blocked entities are despawned. Every method is for the server thread.
The NPC module uses this for skirmishes and wars.

## Speed-dependent drag (API 2.4)

A round can lose speed with a quadratic drag coefficient `k`, in inverse blocks, besides its constant
per-tick retention: each tick in air its velocity is multiplied by `1 / (1 + k * speed)` before
gravity. The server gives it to rounds with a projectile mass while `realisticProjectileDrag` is on
(see [Mod config](Mod-Config)); such rounds keep no constant air drag besides it, so their `drag` is 1.

`ProjectileShot.quadraticDrag()` and the `quadraticDrag` component of `WeaponBallistics` carry `k`,
including the dimension's drag factor, and are 0 for rounds with constant drag. The four-argument
`WeaponBallistics` constructor remains and means no quadratic drag.

Aim solvers written for a constant retention stay accurate with `drag(distance)` on either type, which
returns the constant retention that covers the target's distance in the same time as the quadratic drag
does. `BallisticDrag` exposes the underlying closed forms without gravity: `retention(k, speed)` for one
tick, `speedAt(speed, k, distance)`, `flightTicks(speed, k, distance)` and
`effectiveRetention(retention, k, speed, distance)`. The NPC module aims every ballistic weapon this way.

## Bot types (API 2.4)

`FlansModApi.getBotTypes()` lists the soldiers of the content packs' `bots` folders in loading order, and
`getBotType(String shortName)` looks one up. An `IBotType` is read-only content data, readable on either
side, and reads as an `IPlayerClass` without a team: `getArmour(EquipmentSlot)` is the type's own piece,
with `usesTeamArmour` false for every slot, `createStartingItems()` gives the common gun with a magazine
loaded followed by spare magazines, and the skin is client only, as for classes. Bot types are never
listed by `getPlayerClasses()`. `isHostile()`, `getMaxHealth()`, `getMovementSpeed()`,
`getKnockbackResistance()`, `getArmorRating()` (millimetres), `getArmorCoverage()` (0 to 1) and
`getIntelligence()` (1 to 300) describe the soldier the type's item places; see `BotType` in the
[Config reference](ConfigReference). The NPC module offers bot types beside the classes of the
"Flan's Soldier" model folder.
