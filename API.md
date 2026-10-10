The `com.flansmodultimate.api` package is the supported way for other mods to interact with Flan's Mod Ultimate. Everything outside it is internal and may change without notice.

## Living presentation and engine audio (API 0.8, Forge 1.20.1)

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

## License

Unlike the rest of Flan's Mod Ultimate (CC BY-NC-SA 3.0), the API is licensed under the [MIT License](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/blob/master/LICENSE-API). You may compile against it, implement it where allowed, copy from it and distribute addons built on it, including commercially, as long as you keep its copyright notice where you copy its code. Your addon can use any license.

## Getting the API

The API is published as its own artifact, separate from the mod:

| | |
|---|---|
| Maven coordinates | `com.flansmodultimate:flansmodultimate-api:<minecraft version>-<API version>`, such as `1.20.1-0.6` for Forge or `1.21.1-0.6` for NeoForge |
| Classifiers | none (classes), `sources`, `javadoc`. The Forge 1.20.1 classes are reobfuscated; the NeoForge 1.21.1 classes use Mojang names. |

It is served from the Maven repository `https://antonit99.github.io/flansmodultimate-maven`, which also lets you download the jars directly.

Compile against it and let the installed mod provide it at runtime. With ForgeGradle:

```groovy
repositories {
    maven { url = 'https://antonit99.github.io/flansmodultimate-maven' }
}

dependencies {
    compileOnly fg.deobf('com.flansmodultimate:flansmodultimate-api:1.20.1-0.6')
    // To run Flan's Mod Ultimate in your development client, also add the mod itself:
    // runtimeOnly fg.deobf(<the Flan's Mod Ultimate mod jar>)
}
```

The API version is independent of the mod version: the minor version grows with additions, the major version with breaking changes.

To try unreleased API changes, build the jars from the repository with `gradlew apiJar apiSourcesJar apiJavadocJar`; they are written to `build/libs`.

## Runtime physics factors

`FlansModApi.getGravityFactor(Level)` and `getDragFactor(Level)` return the effective factors for that level. Every dimension defaults to `1`, including the Overworld, Nether and End. At `1`, authored physics is unchanged; `0` removes the relevant force from Flan's simulated entities. These factors do not affect vanilla entities or other mods' physics. Client calls use the server's synchronized settings.

Call `FlansModApi.setGravityFactor(ServerLevel, double)` or `setDragFactor(ServerLevel, double)` on the server thread to override one dimension with a factor from `0` to `10`. `clearGravityFactor(ServerLevel)` and `clearDragFactor(ServerLevel)` remove an override, returning its dimension to `1`. Each returns `true` if the config changed. Changes take effect immediately, are saved to the common TOML, and are sent to clients. A planet or atmosphere mod can configure each dimension independently.

Forge 1.20.1 and NeoForge 1.21.1 both have source API `0.6`. Publish each branch's API artifact before depending on its coordinates. Version branches publish independently; check their source/API version before using a new entry point.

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

An `IContentPack` gives the pack's name, the path it is loaded from (read it, never modify it) and whether it is official content from the official-packs companion mod.

## Definition types

| Interface | Implemented by | Adds |
|---|---|---|
| `IContentType` | Every definition | Short name, name, description, content pack (`IContentPack`), item, default texture. |
| `IAAGunType` | AA guns | Nothing yet: use it to recognise AA guns. |
| `IDriveableType` | Vehicles, planes, mechas | Kind (`DriveableKind`), resting height, core and overall bounds. |
| `IMechaType` | Mechas | Declared width and height. |

`IDriveableType` measures in blocks, in the driveable's local frame before rotation, with the origin at the entity position and Y up. X is the lateral axis and Z the fore-aft one; which end of Z is the front differs between planes and other driveables, so use extents rather than signs.

- `getRestingHeight()`: the height of the origin above level ground when the driveable rests on its wheels, as its suspension places it, or its `YOffset` when it has no wheels. It can be negative when the wheels sit above the origin, as with some flying boats.
- `getCoreBounds()`: the collision box of the core part, which is the main body.
- `getBounds()`: the box enclosing every part's collision box.

## Seats

`ISeat` is a seat of a driveable: the driver's position or a passenger's, possibly manning a gun. It gives the seat index, whether it is the driver's seat, the entity sitting in it, the driveable entity and its `IDriveableType`, the aim relative to the driveable in degrees, and the seat gun's definition, rounds, magazine size, reload ticks and loaded ammunition name. The gun state is synchronised to clients, so it can be read on both sides.

A rider's seat is the entity it rides: `player.getVehicle() instanceof ISeat seat`.

## Projectiles

Projectiles fired by Flan's weapons implement `IBullet`, which gives who fired them, their ammunition definition and, when known, the definition of the weapon that fired them. In a damage handler, check `source.getDirectEntity() instanceof IBullet bullet` to tell Flan's shots apart from other projectiles.

### Addon projectile launches (API 0.6, Forge 1.20.1 and NeoForge 1.21.1)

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
- `ProjectileShot.launch(origin, direction, throwSound)` returns an immutable list
  of spawned entities. It includes weapon pellet counts and launches entity bullets
  even when the original gun uses hitscan. Positions and directions use world coordinates.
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
experimental; these additions are present on Forge 1.20.1 and NeoForge 1.21.1.
Each branch's API artifact requires a separate publication before use.

### AA and driveable property inspection (API 0.6, Forge 1.20.1 and NeoForge 1.21.1)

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

## Equipped-item actions and inspection (API 0.6, Forge 1.20.1 and NeoForge 1.21.1)

`FlansEquipment` inspects Flan item stacks through `EquippedWeaponProperties` and
`EquippedArmorProperties`. Weapon inspection uses a detached preview, honors stack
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

Living entities may implement `IEquipmentPolicy` to gate Flan armor effects,
held-shield behavior, weapon poses and armor limb animation separately. All four
policies default to enabled. Entities without the policy retain normal behavior.
The client-only `FlansEquipmentRender.applyWeaponPose` lets a custom humanoid
animation pipeline apply equipment poses after its own animation.

NPC widget mappings, armor protection previews, vanilla weapon dispatch and the
Custom NPCs-specific `NpcWeaponAdapter` stay in the NPC module. The main mod and
public API have no Custom NPCs dependency.

## Client: model previews

`com.flansmodultimate.api.client.FlansModelPreviews` draws static previews of AA gun and driveable models, for a GUI, a custom entity or a block entity. Call it on the client render thread only.

- `render(type, poseStack, vertexConsumer, light, overlay, red, green, blue, alpha)` draws the model with its origin at the pose origin, facing -Z like a vanilla entity model, with Y up. The model is at rest: turrets face forward, doors are closed and gear is down. Lift a driveable by its resting height to stand it on the ground. The tint is multiplied with the definition's own colour. All render passes go to the one buffer given, so glowing parts are drawn like the others. It returns false when the definition has no model to preview.
- `getRenderType(type, texture)` returns the render type the model should be drawn with, honouring the client's rendering options.

API `0.3` on Forge 1.20.1 and NeoForge 1.21.1 also provides `renderWorld(type, entity, partialTick, entityPose, renderOffset, texture, poseStack, buffers, light, overlay, red, green, blue, alpha)` for a static model used as an entity's ordinary body. It uses the shared GPU cache, projected-size detail reduction, supported fancy-track envelopes and eligible distant driveable impostors. The model origin and facing match `render`.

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

These distance contracts were introduced in API `0.4`. Forge 1.20.1 and NeoForge
1.21.1 now both have source API `0.6`. API artifacts still require an explicit
separate publication before depending on their new Maven coordinates.

## Internal registry source migration (Forge 1.20.1 and NeoForge 1.21.1)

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
