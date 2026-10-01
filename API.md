The `com.flansmodultimate.api` package is the supported way for other mods to interact with Flan's Mod Ultimate. Everything outside it is internal and may change without notice.

## License

Unlike the rest of Flan's Mod Ultimate (CC BY-NC-SA 3.0), the API is licensed under the [MIT License](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/blob/master/LICENSE-API). You may compile against it, implement it where allowed, copy from it and distribute addons built on it, including commercially, as long as you keep its copyright notice where you copy its code. Your addon can use any license.

## Getting the API

The API is published as its own artifact, separate from the mod:

| | |
|---|---|
| Maven coordinates | `com.flansmodultimate:flansmodultimate-api:<minecraft version>-<API version>`, such as `1.20.1-0.2` for Forge or `1.21.1-0.2` for NeoForge |
| Classifiers | none (classes), `sources`, `javadoc`. The Forge 1.20.1 classes are reobfuscated; the NeoForge 1.21.1 classes use Mojang names. |

It is served from the Maven repository `https://antonit99.github.io/flansmodultimate-maven`, which also lets you download the jars directly.

Compile against it and let the installed mod provide it at runtime. With ForgeGradle:

```groovy
repositories {
    maven { url = 'https://antonit99.github.io/flansmodultimate-maven' }
}

dependencies {
    compileOnly fg.deobf('com.flansmodultimate:flansmodultimate-api:1.20.1-0.2')
    // To run Flan's Mod Ultimate in your development client, also add the mod itself:
    // runtimeOnly fg.deobf(<the Flan's Mod Ultimate mod jar>)
}
```

The API version is independent of the mod version: the minor version grows with additions, the major version with breaking changes.

To try unreleased API changes, build the jars from the repository with `gradlew apiJar apiSourcesJar apiJavadocJar`; they are written to `build/libs`.

## Runtime physics factors

`FlansModApi.getGravityFactor(Level)` and `getDragFactor(Level)` return the effective factors for that level. Every dimension defaults to `1`, including the Overworld, Nether and End. At `1`, authored physics is unchanged; `0` removes the relevant force from Flan's simulated entities. These factors do not affect vanilla entities or other mods' physics. Client calls use the server's synchronized settings.

Call `FlansModApi.setGravityFactor(ServerLevel, double)` or `setDragFactor(ServerLevel, double)` on the server thread to override one dimension with a factor from `0` to `10`. `clearGravityFactor(ServerLevel)` and `clearDragFactor(ServerLevel)` remove an override, returning its dimension to `1`. Each returns `true` if the config changed. Changes take effect immediately, are saved to the common TOML, and are sent to clients. A planet or atmosphere mod can configure each dimension independently.

API `0.2` is in this source tree; publish the API artifact before depending on the `0.2` coordinates shown above.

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

## Client: model previews

`com.flansmodultimate.api.client.FlansModelPreviews` draws static previews of AA gun and driveable models, for a GUI, a custom entity or a block entity. Call it on the client render thread only.

- `render(type, poseStack, vertexConsumer, light, overlay, red, green, blue, alpha)` draws the model with its origin at the pose origin, facing -Z like a vanilla entity model, with Y up. The model is at rest: turrets face forward, doors are closed and gear is down. Lift a driveable by its resting height to stand it on the ground. The tint is multiplied with the definition's own colour. All render passes go to the one buffer given, so glowing parts are drawn like the others. It returns false when the definition has no model to preview.
- `getRenderType(type, texture)` returns the render type the model should be drawn with, honouring the client's rendering options.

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
