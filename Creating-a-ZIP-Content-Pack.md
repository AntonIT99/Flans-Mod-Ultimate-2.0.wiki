# Creating a ZIP Content Pack

This guide explains how to create a standalone content pack for the Minecraft instance's `flan/` folder. You can develop it as an ordinary folder, then distribute it as a ZIP. Flan's Mod Ultimate and its normal dependencies must already be installed.

A ZIP pack needs no mod entrypoint, Forge/NeoForge mod metadata, or Java registration call. For a separate mod installed in `mods/`, follow [Creating a Content Pack Mod](Creating-a-Content-Pack-Mod) instead. The two formats have different definition and model roots; renaming a packaged mod JAR to `.zip` does not convert it into this layout.

## 1. Prepare a working folder

Create a folder named `MyUniformPack` outside the game directory. Enable **File name extensions** in Windows Explorer so that a definition does not accidentally become `MyUniform.txt.txt`. Save text files as UTF-8.

The example below adds one wearable coat. You need a compatible compiled Flan armor model, its matching armor texture, and an inventory icon. Reuse only material you have permission to redistribute. A texture alone does not contain the 3D model.

```text
MyUniformPack/
  armorFiles/
    MyUniform.txt
  com/
    flansmod/
      client/
        model/
          myuniformpack/
            ModelExampleCoat.class
  assets/
    flansmod/
      textures/
        armor/
          myuniformpack_coat_1.png
        item/
          myuniformpack_coat.png
      models/
        item/
          myuniformpack_coat.json
      lang/
        en_us.json
  pack.mcmeta
```

`ModelExampleCoat.class` is an illustrative model name: supply your own real compiled armor model and adapt both the path and the `Model` line below to its declared package and class name. Do not rename an arbitrary class to match the example.

Definitions go directly in type folders such as `armorFiles/`, `guns/`, `bullets/`, `parts/`, or `vehicles/` at the pack root. A standalone ZIP does not use the mod-bundle `flans_content/<pack>/definitions/` or `flans_models/` wrapper folders. See [Config Reference](ConfigReference) for other types and their parameters.

## 2. Write the armor definition

Create `armorFiles/MyUniform.txt`:

```text
Name My Example Uniform
ShortName myuniformpack_coat

Model myuniformpack.ExampleCoat
Icon myuniformpack_coat
Colour 255 255 255
ArmourTexture myuniformpack_coat
Type Body

Defence 0
BulletDefence 0
ArmorPoints 0
Toughness 0
PenetrationResistance 1.00
```

This example uses the chest slot and gives no armor points or damage reduction. Choose appropriate protection values for your own content using the reference. No crafting recipe is included; use the command in step 7 to obtain it.

Prefix shortnames and resources with a distinctive pack name. Packs share the `flansmod` namespace. Keep the same shortname once you distribute an item, since saved items and other definitions can refer to it.

## 3. Supply the compiled model and texture

For `Model myuniformpack.ExampleCoat`, the usual model class is:

```text
com.flansmod.client.model.myuniformpack.ModelExampleCoat
```

Place that class at `com/flansmod/client/model/myuniformpack/ModelExampleCoat.class`, relative to the pack root. The `Model` parameter omits the `com.flansmod.client.model.` prefix and the `Model` prefix on the simple class name. Some legacy packs use another supported package layout; preserve the actual class package rather than moving its bytes into a different package folder.

Use an armor model compatible with Flan's `ModelCustomArmour` framework, not a gun model or an unrelated Minecraft model. Include any additional model classes it depends on at their package paths. The installed mod supplies the shared Flan model framework; do not copy the entire old mod into your pack.

A `.class` file is compiled Java bytecode. Renaming `.java` to `.class` does not compile it. If you only have source, compile it against the matching mod/model API and Java target before distribution. The repository's [model authoring notes](Creating-a-Content-Pack-Mod#3d-models) describe the source layout used for Gradle builds. Current standalone loading also supports compiling Java model sources under `com/` when Minecraft runs with a JDK containing a compiler, but shipping compatible compiled classes avoids requiring players to compile your model at startup. Classes compiled for a newer Java version cannot run on an older Java runtime.

For example, the existing John Smith coat uses:

```text
Model wolffgermany.ObergruppenCommanderSmith
```

Its class belongs at `com/flansmod/client/model/wolffgermany/ModelObergruppenCommanderSmith.class`. If you are making a new texture for that model, keep this class identity and use your own shortname, icon name, and armor texture name. Shipping the model and its required assets makes the example independent of another content pack.

Copy the armor texture to `assets/flansmod/textures/armor/myuniformpack_coat_1.png`. Its UV layout and image dimensions must match the model. The John Smith model, for example, declares a 4096 × 2048 texture; this is not a universal size for armor models.

`ArmourTexture myuniformpack_coat` omits the extension and layer suffix. Body armor uses `_1.png`; leggings use `_2.png`. The folder is **`textures`**, with an `s`.

## 4. Add the inventory icon and item JSON

Place your inventory icon at `assets/flansmod/textures/item/myuniformpack_coat.png`. This is a separate image from the worn armor's UV texture. An existing suitable coat icon can be reused with permission.

Create `assets/flansmod/models/item/myuniformpack_coat.json`:

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "flansmod:item/myuniformpack_coat"
  }
}
```

The JSON filename matches `ShortName`. `layer0` resolves below `assets/flansmod/textures/`, so it omits `textures/` and `.png`. The item JSON controls the inventory appearance; the compiled Java model controls the worn armor.

## 5. Add the name and metadata

Create `assets/flansmod/lang/en_us.json`:

```json
{
  "item.flansmod.myuniformpack_coat": "My Example Uniform"
}
```

Additional languages use files such as `de_de.json` with the same translation key. JSON requires double quotes and no trailing comma after the last entry.

Create `pack.mcmeta` at the pack root:

```json
{
  "pack": {
    "pack_format": 15,
    "supported_formats": [15, 34],
    "description": "My Uniform Pack"
  }
}
```

These metadata values follow the project's standalone resource metadata for Minecraft 1.20.1 and 1.21.1. They do not make model bytecode, APIs, or other version-dependent assets compatible automatically; test on each version you advertise.

Standalone packs can generate missing basic modern assets during preprocessing. Supplying the item model, icon, and translations explicitly makes this example's references easy to inspect. Keep your authored working copy separate: the loader may preprocess and repack installed archives. For details, see [Content preprocessing and startup cache](Creating-a-Content-Pack-Mod#content-preprocessing-and-startup-cache).

## 6. Create the ZIP

In Windows Explorer, open `MyUniformPack`, select its **contents** (`armorFiles`, `com`, `assets`, and `pack.mcmeta`), and compress those selected entries to a ZIP. Name it `MyUniformPack.zip`.

Open the ZIP in an archive viewer and check its first level:

```text
MyUniformPack.zip
  armorFiles/...
  com/...
  assets/...
  pack.mcmeta
```

There must be no enclosing `MyUniformPack/` directory inside the archive. Compressing the parent folder often adds this unwanted level. ZIP packaging itself needs no Gradle build; obtaining a compiled custom model may require one.

## 7. Install and test

1. Close Minecraft and locate the game directory of the instance you actually launch. A launcher profile can use a different directory from the default `.minecraft`.
2. Copy `MyUniformPack.zip` into its `flan/` folder, creating the folder if needed. If you configured a custom content-pack location, use that location instead.
3. Alternatively, install the unpacked working folder as `flan/MyUniformPack/armorFiles/...`. Install one copy only. A folder takes precedence over a same-basename ZIP, so an old folder can hide a newly edited ZIP.
4. Start Minecraft with the matching Flan's Mod Ultimate version and dependencies. Content definitions are loaded at startup; restart after editing them.
5. In a test world with cheats enabled, run `/give @s flansmod:myuniformpack_coat`.
6. Check the inventory icon and translated name, equip the item in the chest slot, and inspect the worn model and texture in third person.
7. Check the instance's `logs/latest.log` for definition, missing-resource, or class-loading errors. Test the exact distributed ZIP as well as your working folder.

For multiplayer, install the same pack and compatible main mod on the server and every client. Publish the required Minecraft and Flan's Mod Ultimate versions, any additional pack dependencies, credits, and redistribution terms alongside the ZIP. Remove the previous installed pack version when updating.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Pack or item missing | Correct instance and content folder; `armorFiles/` at ZIP root; actual `.txt` extension; startup log. |
| Changes seem ignored | Restart the game and remove an old installed folder or other duplicate pack. |
| Missing inventory texture | `Icon`, PNG path under `textures/item/`, JSON under `models/item/`, and matching lowercase resource names. |
| Missing worn texture | `ArmourTexture` base name, correct `_1.png` or `_2.png` suffix, and `textures/armor/` path. |
| Distorted texture | The texture was drawn for another model or uses different dimensions/UV coordinates. |
| Missing or wrong armor geometry | `Model` value, real class/package identity, compatible armor model, and additional required classes. |
| `UnsupportedClassVersionError` | Compile the model for the Java version required by your target game/mod version. |
| Translation key shown as the name | Valid `en_us.json`, matching `item.flansmod.<shortname>` key, and matching item ID. |


## Legacy seat, sight, pouch and armor-hit settings

Driveable definitions accept repeatable `invisiblePassenger <seat> <true|false>`
and its alias `SetPassengerInvisible`. They hide the entire occupant, including
armor and held items, while seated. These rules add to `SetPlayerInvisible` and
the door-dependent rules; a false seat flag does not override whole-vehicle
hiding. NPC vehicle occupants, including assigned crews, ordinary NPC riders and players,
inherit the same definition settings. Explicit hidden-crew-seat choices remain
additional hiding rules for assigned crew.

Gun definitions accept `IronSightOffset <x> <y> <z>` in legacy first-person render
units (not model pixels) and `IronSightPitch <degrees>`. The translation applies
to the held first-person gun, and the rotation blends in while aiming. Left-hand
rendering mirrors the corrections with the gun. Neither changes the projectile
origin, direction, server accuracy or third-person model.

Armor definitions accept `reloadMultiplier <positive number>` (`pouchMultiplier`
is an alias), defaulting to one. It needs a matching pouch flag:

| Armor flag | Matching gun definition |
| --- | --- |
| `hasPouch` / `hasMagPouch` | Any Flan gun |
| `hasBowPouch` | `Bow true` |
| `hasOldGunPouch` | `OldGun true` |
| `hasGunPouch` | `RepeatingGun true` |
| `hasHeavyPouch` | `Heavy true` |

The fastest matching worn pouch wins; bonuses do not stack. Values below one
shorten reloads and values above one lengthen them. Invalid or nonpositive values
fall back to one. This applies to player and NPC held-gun reloads, not mounted
vehicle weapons. A quiver might use `hasBowPouch true` and `reloadMultiplier 0.9`.

Bullet definitions accept optional `ricochetSound`, `minorPenSound`,
`penetrateSound` and `overPenSound`. They use the current armor solver on the
server: successful penetrations above three times the effective plate thickness
use the over-penetration sound, other successful penetrations use the penetration
sound, blocked hits above 90% of the required penetration use the minor sound,
and other blocked hits use the ricochet sound. No armor gate means no armor sound.
These are feedback categories only and do not change damage or reflect the round.
The ricochet range is `bounceSoundRange` (default 25 blocks); minor and successful
penetration sounds reach 35 and 50 blocks respectively. Missing sounds stay
silent. Hits on NPC driveable models use the same rules, including hitscan shots.

## Legacy speed, lock-on and handling controls

Bullet `speedMultiplier` is an alias of `BulletSpeedMultiplier`; the canonical
spelling takes precedence if both are present. It scales inherited weapon speed
or the default speed only when the bullet declares neither `MuzzleVelocity` nor
`BulletSpeed`. A declared velocity in an `AddRound` belt or an ammunition-specific
weapon override (`AmmoMuzzleVelocity` / `AmmoRound`) also bypasses it. Weapon
attachment speed multipliers remain independent. Invalid, zero or negative
ammunition multipliers fall back to one; they cannot turn a hitscan shot into a
projectile.

Guns accept `CanLockOnAngle` as an alias of `CanLockAngle`. Guns and bullets accept
`LockOnToVehicle` as an alias of `LockOnToVehicles`. The canonical spelling wins
when both occur, regardless of line order.

Gun `AimTimeConstant` is the fraction of the remaining aiming transition kept
each tick, applied both while raising and lowering the sights. Lower values
transition faster; zero is instant. The default is 0.66 and the supported range
is 0 through 0.95. Invalid or negative values restore the default.

Gun `RunPosTime` specifies ticks to enter or leave the sprint pose. It respects
the model's fancy-stance setting and the client's sprint-stance toggle, reverses
smoothly when sprinting stops, and is independent of render frame rate. Zero
switches instantly; absent or invalid values retain the original model animation.
Values above 1200 ticks are capped. These controls affect presentation, not server
accuracy, firing permissions or movement speed.

## Rate, description and additional sound aliases

Gun `RPM` is a fallback spelling of `RoundsPerMin`. If `RoundsPerMin` exists,
including a value applied by categories, it takes priority over `RPM` regardless
of text line order. For example, pack `RPM 700` with category `RoundsPerMin 600`
fires at 600 rounds per minute. Existing category replacement, exception and
if-absent rules still decide which `RoundsPerMin` value reaches the parser.

All content definitions accept `Descriptions` as an alias of `Description`, with
the same underscore-separated tooltip lines. `Description` takes priority if
both occur, including when categories supply it.

Gun `ActionEndSound` optionally adds a sound when the native bolt/pump cycle
closes. It uses the model's bolt or pump motion; it does not require glTF clips.
`ActionSound` remains the opening sound. Closing has its own finite, server-checked
permission from an accepted shot or reload and does not consume the opening or
insertion allowance. A gun without `ActionEndSound` keeps its previous audio.

Bullet and grenade definitions accept `DistantDetonateSound <sound>` and
`DistantDetonateSoundRange <blocks>` (default 900). At detonation, the server
sends this report only to listeners beyond the calculated near explosion sound
range and inside the distant range, in the same dimension. If the distant range
is no larger than the near range, no distant report is sent. Zero disables it;
invalid or negative ranges restore 900. Missing sound names remain silent. The
near explosion sound, damage and blast calculations are unchanged.

## Layered impacts, regeneration tools and scattered effects

Bullet `DynamicHitSoundEnable true` adds material-specific block feedback alongside
an authored `HitSound`. `HitSoundEnable` must still be true. Identical material and
custom sound names play once. An explicit `DynamicHitSoundEnable false` disables
the material layer; omitting the flag keeps the existing material fallback when
no custom hit sound is set. Entity hit sounds retain their separate gate. This
also applies to native NPC-fired ammunition; shared equipment impact properties
retain both the authored sound and the material-layer flag.

A healing tool can opt into regeneration with `HealStrength <amplifier>`. When
present, `HealAmount` is effect duration in ticks, not an instant health amount;
zero amplifier means Regeneration I, one means II, and so on. Amplifiers are
clamped to 0–255. A nonpositive duration applies no regeneration. For example,
`Heal true`, `HealAmount 100`, `HealStrength 2` gives five seconds of Regeneration
III to the living target of the native tool use. Without `HealStrength`, native
tool healing remains instant. Driveable repairs continue using `RepairAmount` /
`HealAmount` as repair points and are unaffected by regeneration settings.

Grenade `RandomDirection true` is intended for debris and effect entities. The
server chooses a random yaw, a pitch between -66 and -88 degrees in legacy launch
axes, 90-degree roll, and a speed multiplier from zero up to 1.5. It retains the
authored `ThrowSpeed` and `SpinWhenThrown`; normal hand-throw shaping still applies
when applicable. The chosen movement and full spawn orientation are sent to
clients rather than randomized again there. Saved grenade orientation includes
roll. Without this flag, the normal aimed launch is unchanged.
