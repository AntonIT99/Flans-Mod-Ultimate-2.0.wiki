# Vehicle Armour and Damage

Flan's Mod Ultimate 2.0 supports optional physical armour, velocity-dependent
penetration, mass-normalized vehicle health, and armour-aware explosion damage.
These systems are server-authoritative and are separate opt-ins: adding armour
does not automatically normalize health, and normalizing health does not require
armour.

Legacy definitions remain compatible. A vehicle with none of the keys on this
page keeps its authored hitbox health and has no physical armour gate. Existing
`penetrationResistance` and `penetratingPower` values keep their legacy abstract
meaning and are never interpreted as millimetres; they belong to the separate
[Penetration System](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Penetration-System).

## Contents

- [Armour parameters](#armour-parameters)
- [Naval armour](#naval)
- [Slope convention](#slope-convention)
- [Armour precedence](#armour-precedence)
- [Projectile penetration](#projectile-penetration)
- [Direct projectile damage](#direct-projectile-damage)
- [Normalized vehicle health](#normalized-vehicle-health)
- [Explosion damage](#explosion-damage)
- [Destroyed tracked mobility](#destroyed-tracked-mobility)
- [Global settings](#global-settings)
- [Tooltips and debugging](#tooltips-and-debugging)
- [Complete examples](#complete-examples)
- [Compatibility summary](#compatibility-summary)

## Armour Parameters

All thicknesses are nominal millimetres. Every semantic key accepts:

```text
<thicknessMm> [slopeDeg]
```

The slope is optional and defaults to `0`. An explicit thickness of `0` means
intentionally unarmoured; it is different from an absent value because it stops
armour-precedence fallback.

### Hull

| Key | Applies to |
| --- | --- |
| `ArmorFrontMm` | Hull front |
| `ArmorRearMm` | Hull rear |
| `ArmorSideMm` | Both hull sides |
| `ArmorTopMm` | Hull top |
| `ArmorBottomMm` | Hull bottom |

### Turret

| Key | Applies to |
| --- | --- |
| `TurretArmorFrontMm` | Turret front |
| `TurretArmorRearMm` | Turret rear |
| `TurretArmorSideMm` | Both turret sides |
| `TurretArmorTopMm` | Turret top |
| `TurretArmorBottomMm` | Turret bottom |

Turret-facing follows the turret's current yaw. A turret front plate therefore
rotates with the turret rather than remaining attached to the hull's forward
direction. Damageable barrel collision boxes also follow barrel pitch.

### Naval

Warship armour is published per structure rather than per hull facing, and one
structure is normally spread across several parts of a definition. Each naval key
covers a whole family of parts and takes the same `<thicknessMm> [slopeDeg]` format
as the hull keys.

| Key | Applies to |
| --- | --- |
| `ArmorBeltMm` | `belt`, `beltl`, `beltr`, `port`, `starboard`, `left`, `right`, `leftsideArmor`, `rightsideArmor` |
| `ArmorDeckMm` | `deck`, `deck2`, `deck3` |
| `ArmorCitadelMm` | `citadel` |
| `ArmorBulkheadMm` | `bulkhead`, `bulkhead2` |
| `ArmorConningTowerMm` | `conningTower`, `aftTower`, `bridge` |
| `ArmorTorpedoBulgeMm` | `torpedoBulge`, `torpedoBulge2`, `torpedoBulge3`, `torpedoBulge4`, `bulge`, `bulgel`, `bulger` |
| `ArmorMachineryMm` | `engineRoom1`-`8`, `engine`, `engine2`-`6`, `boilerRoom1`-`8`, `steering` |
| `ArmorSuperstructureMm` | `superstructure` |
| `ArmorBowMm` | `bow` |
| `ArmorSternMm` | `stern` |
| `ArmorFlightDeckMm` | `flightDeck`, `flightDeck2`, `hangar`, `hangarDeck`, `hangarDeck2`, `hangarDeck3` |

A naval key resolves as a part override, so it beats the turret and hull keys. An
explicit `PartArmorMm` line for one of those parts is more specific still and wins,
whichever order the two are declared in.

Main-battery mounts need no naval key. `turret1` through `turret16`, `turretarmor`,
`moreturretarmor`, `turretside`, `turretSkirt`, `weakTrt`, and `weakTrt2` are
recognised as turret-mounted. Their hitboxes rotate in the turret frame and
`TurretArmorFrontMm` and its siblings cover them unless a `PartArmorMm` override wins.

```text
ArmorBeltMm 310 19
ArmorDeckMm 121
ArmorCitadelMm 439
ArmorConningTowerMm 406
TurretArmorFrontMm 457
PartArmorMm deck2 37
```

Naval keys naming a part the definition does not declare are simply unused.

### Per-Part Override

```text
PartArmorMm <part> <thicknessMm>
```

This is a uniform, unsloped override for the named driveable part. For example:

```text
ArmorSideMm 40
PartArmorMm leftTrack 15
PartArmorMm additionalArmor 0
```

The left track uses `15 mm` on every face. The additional-armour part is explicitly
unarmoured and does not fall back to turret or hull armour.

Negative, non-finite, malformed, or out-of-range armour values are reported as
content-definition warnings and ignored. Valid slope angles are `0` through
`89` degrees.

## Slope Convention

The authored slope describes a **virtual armour plate**, not the visible model or
the physical cuboid hitbox. Collision boxes may remain simple cuboids.

The slope is mathematically an angle away from the nominal face normal. For a
geometrically head-on projectile:

```text
effectiveArmorMm = nominalArmorMm / cos(slopeDeg)
```

Therefore:

```text
ArmorFrontMm 80 55
```

resolves head-on as:

```text
80 / cos(55°) = 139.47 mm
```

At runtime the mod rotates the nominal collision-face normal by the authored
slope, then compares the incoming projectile direction with that virtual normal.
Authored slope and tactical shot obliquity are combined in this single angle; the
mod does not apply two independent cosine multipliers.

Front/rear slopes rotate around local X (the lateral axis), left/right slopes
rotate around local Z (the longitudinal axis), and top/bottom slopes rotate around
local X. Impact angles are capped by `maxArmorImpactAngleDeg` so grazing hits
remain finite.

Static tooltips display the authored `80 mm @ 55°`, not `139.47 mm`, because
effective armour depends on the incoming shot.

## Armour Precedence

For the impacted part and collision face, resolution is:

```text
explicit PartArmorMm override
    > naval structure key covering that part
    > turret semantic armour for turret-mounted parts
    > hull semantic armour
    > 0 mm / unarmoured
```

All definition-level tables and virtual plate normals are resolved once when the
vehicle type is finalized. They are not parsed or reconstructed for every hit.

## Projectile Penetration

Use the existing bullet parameter:

```text
PenetrationAt100m <millimetres>
```

It is the projectile's range-independent penetration rating against the
perpendicular plate. The historical key name is retained for content-pack
compatibility. Per-round values remain available through `AddRound`:

```text
AddRound <name> <count> <massG> [explosiveMassG] [muzzleVelocityMps] [penetrationAt100m]
```

The authored value is used directly at every range. Projectile velocity and air
drag do not modify the armour gate.

The direct-fire gate is:

| Impact | Result |
| --- | --- |
| Nominal armour is `0 mm` | Penetration gate is skipped. |
| Armour is greater than `0`, but P100 is absent or invalid | Direct damage is blocked. |
| Authored penetration is below effective armour | Direct damage is blocked. |
| Authored penetration equals or exceeds effective armour | Penetration succeeds. |

This prevents non-penetrating projectiles from repeatedly chipping armoured-part
HP. It does not stop an explosive projectile from detonating.

## Direct Projectile Damage

Armour and the HP scale are independent.

### Legacy-Health Vehicles

After a successful armour gate, the existing fixed vehicle damage magnitude is
used. The physical kinetic formula and overmatch multiplier are not applied to
legacy 10,000–20,000 HP scales.

### Normalized-Health Vehicles

When the projectile has a valid positive `Mass` in grams, it uses the same
canonical kinetic formula as other kinetic projectile damage:

```text
kineticDamage = newDamageSystemDamageReference
              * 0.001
              * sqrt(massGrams)
              * (massGrams / 9)^(1/6)
              * velocityMetresPerSecond
```

The extra mass progression leaves a 9 g infantry projectile unchanged and makes
damage grow with `mass^(2/3)` at a fixed velocity. This matches the geometric
exponent used by normalized vehicle HP, preventing cannon shells from falling
behind the mass-derived health curve while avoiding a global damage multiplier.

`velocityMetresPerSecond` is the fixed firing velocity, not the projectile
entity's current movement at impact. It is resolved from the selected `AddRound`
velocity first, then the ammunition's `MuzzleVelocity` / `BulletSpeed`, then the
firing weapon, and finally the deterministic default. This keeps kinetic damage
stable across drag, guidance, collision transforms, and raytraced shots.

After penetration, mass-based damage receives the hybrid overmatch multiplier:

```text
overmatch  = penetrationMm / effectiveArmorMm
multiplier = min(overmatch, 2.5)
```

This is `1.0x` at the penetration boundary, scales directly with surplus
penetration, and caps at `2.5x`. Unarmoured parts
receive ordinary kinetic damage without treating zero armour as infinite
overmatch.

If `Mass` is absent, the bullet's existing fixed `Damage` value is used unchanged
after a successful gate. No fake mass is inferred, and legacy ammunition does not
become harmless against normalized-health vehicles.

## Normalized Vehicle Health

Enable the system explicitly on a driveable:

```text
UseRealisticVehicleHealth true
RealMassKg 45000
```

Total hitbox health is:

```text
totalHP = realisticVehicleHealthScale * RealMassKg^(2/3)
```

With the default scale of `5.0`:

| Mass | Approximate total HP |
| ---: | ---: |
| 1,000 kg | 500 |
| 3,000 kg | 1,040 |
| 10,000 kg | 2,321 |
| 20,000 kg | 3,684 |
| 60,000 kg | 7,663 |

Existing positive hitbox HP values become relative weights. For example:

```text
core       100  -> 50%
turret      50  -> 25%
leftTrack   25  -> 12.5%
rightTrack  25  -> 12.5%
```

Hitboxes with authored health less than or equal to zero remain zero and are not
given normalized HP. If `RealMassKg` is absent or invalid, or no positive weights
exist, the mod logs a warning and retains all authored health. Re-finalizing a
definition is idempotent and never scales already-scaled HP a second time.

### AA Gun Mass-Scaled Health

AA guns can opt into the same curve with `UseRealisticVehicleHealth true` and a
valid `RealMassKg`. For an AA gun, `RealMassKg` is the complete firing/operational
mass of the represented gun and integral mount, carriage, or shield; it excludes
crew, towing vehicles, and non-integral ammunition reserves.

An AA gun has one entity health pool rather than driveable hitbox weights, so the
calculated total is rounded to the nearest integer and applied directly. A valid
result has a minimum of one HP. If the mass is absent or invalid, the mod logs a
warning and retains the legacy `Health` value.

## Explosion Damage

Direct impact, fragmentation, and blast are separate channels. An explosive
projectile that fails direct penetration still detonates and runs both explosion
channels.

For each explosion, the driveable, wheel, and seat entities are grouped as one
vehicle. Each active part inside the blast or fragmentation radius is evaluated
from the detonation to its nearest collision surface. Block cover is measured
with several nearby rays to that part's exposed face, so partial cover reduces
damage gradually. This matters for large aircraft whose wings and tail can be
far from the entity origin.

The nearest part receives its full resolved damage. Other exposed parts receive
half their resolved damage, sharing a vehicle-wide budget capped at twice the
strongest single-part hit. The cap prevents a vehicle with many hitboxes from
multiplying one explosion into unbounded HP damage.

Destroyed parts are excluded from target selection and do not block the cover
rays, which trace terrain blocks only. If a part is destroyed while the same
explosion is being applied, its unused share of the damage budget is available
to the surviving exposed parts. Repairing it makes its hitbox eligible again.

### Fragmentation

Fragment damage uses the [fragmentation model](Fragmentation-Damage): casing
mass and fragment size determine effective count, and spread and distance
determine expected hits. Charge-to-metal ratio and projectile speed determine
how quickly fragments lose wounding energy. Directional patterns are checked
from the actual detonation point to each part's nearest surface.

| Nominal armour | Fragmentation result |
| --- | --- |
| `0 mm` | Expected fragment damage after cover, direction, distance and energy loss. |
| Greater than `0 mm` | Fragmentation HP damage is zero. |

Slope and effective ballistic armour are not used for this check.

### Blast and Overpressure

Vehicle parts receive an additional structural blast effect when a large charge
bursts close to an exposed part. It multiplies only blast HP damage, after cover
and distance falloff; fragmentation, other entities and the blast radius are
unchanged. The charge is the authored TNT equivalent (`ExplosiveMassTNTg` in
grams or `ExplosiveMassTNTKg` in kilograms), or the equivalent recovered from a
legacy crater radius and explosion power. With charge `m`, distance `d` from
the detonation to the part, and blast radius `R`:

```text
chargeGain = clamp(sqrt(m / 5), 1, 5)
proximity  = clamp(1 - d / R, 0, 1)
vehicleBlastDamage = existingBlastDamage
                   * (1 + (chargeGain - 1) * proximity^4)
```

Charges of at most 5 kg TNT equivalent receive no boost, and the multiplier
reaches one at the blast radius. This is a gameplay calibration for close-range
structural damage, not a universal blast-physics law.

Unarmoured parts take this adjusted blast damage. Armoured parts require a valid
positive explosive mass and still pass the pressure gate below.

The simplified scaled-distance model is:

```text
d = max(actualDistance, minimumBlastDistanceMeters)
Z = d / cbrt(explosiveMassKg)

pressureKPa = 1772 / Z^3
            + 114 / Z^2
            + 108 / Z

requiredPressureKPa = armoredBlastResistanceKPaPerMm * nominalArmorMm
```

If pressure does not exceed the threshold, blast HP damage is zero. Above it:

```text
ratio      = pressureKPa / requiredPressureKPa
multiplier = clamp((ratio - 1) / 2, 0, 1)
blastDamage = vehicleBlastDamage * multiplier
```

This threshold is a gameplay calibration, not a universal armour-physics law.
Nominal thickness is used; armour slope does not increase blast resistance.
Missing explosive mass means armoured blast damage is zero, while unarmoured
blast remains compatible.

## Destroyed Tracked Mobility

For vehicles declared with `Tank true`, losing either `leftTrack` or `rightTrack`
removes all forward and reverse propulsion. The surviving track can still rotate
the vehicle in place at reduced authority. The normal left/right controls keep
their direction, while forward and reverse turn the vehicle in opposite directions
according to which track survives. The destroyed track remains visually stationary.
Destroying both tracks disables this emergency turning as well.

This is resolved by the server and requires no additional definition parameter.

## Global Settings

File: `config/flansmodultimate-common.toml`

```toml
["Vehicle Damage Settings"]
    realisticVehicleHealthScale = 5.0
    maxArmorImpactAngleDeg = 80.0
    armoredBlastResistanceKPaPerMm = 150.0
    minimumBlastDistanceMeters = 0.5
    maxExplosionRadius = 128.0
```

`maxExplosionRadius` clamps the explosion, blast and fragmentation radii of every detonation. It is a
performance guard rather than a balance setting: the authored explosive mass is left untouched, so
damage and every derived figure stay honest, and only the radii the server actually has to iterate
are bounded. Conventional ordnance never reaches the default - the largest researched charge in the
built-in categories, an 88 kg TNT-equivalent naval shell, works out at about 45 blocks - but a
nuclear weapon's true yield would ask for a radius of tens of thousands of blocks. Raise it if your
hardware can process a larger detonation, lower it if it cannot.

| Setting | Default | Purpose |
| --- | ---: | --- |
| `realisticVehicleHealthScale` | `5.0` | Multiplier for mass-derived total HP. |
| `maxArmorImpactAngleDeg` | `80.0` | Caps effective armour at grazing impact angles. |
| `armoredBlastResistanceKPaPerMm` | `150.0` | Gameplay pressure threshold per nominal armour millimetre. |
| `minimumBlastDistanceMeters` | `0.5` | Prevents singular or infinite pressure at zero distance. |

These settings are synchronized from the server to clients.

## Tooltips and Debugging

Hold **Shift** over a driveable item to see authored hull, turret, and per-part
armour, `RealMassKg`, normalized-health status, derived total HP, and the per-part
allocation. Hull and turret armour use a compact front / side / back summary.
For example, the Tiger I H1 values `100 mm @ 9° / 80 mm / 80 mm @ 9°` display as:

```text
Armour       front / side / back
Hull               100 (9°) / 80 / 80 (9°) mm
Turret            100 / 80 / 80 mm
```

The single `mm` suffix applies to all three values. A missing semantic face is
shown as `—`. Top and bottom plates remain active in damage calculations but are
omitted from this compact summary; `/vehiclephysics` can be used for the complete
resolved definition. Explicit `PartArmorMm` overrides continue on separate lines.

The operator command `/vehiclephysics` reports the same resolved definition data
for the ridden driveable or held driveable item, including whether normalized
health was requested and successfully enabled.

## Complete Examples

### Armoured Vehicle Retaining Legacy HP

```text
ArmorFrontMm 80 55
ArmorRearMm 40
ArmorSideMm 40
ArmorTopMm 16
ArmorBottomMm 20

TurretArmorFrontMm 100 12
TurretArmorRearMm 45
TurretArmorSideMm 45
TurretArmorTopMm 25

PartArmorMm leftTrack 15
PartArmorMm rightTrack 15
```

Only the penetration gate is new. Successful shots still use the vehicle's
legacy fixed-damage and authored-HP scale.

### Armour and Normalized HP

```text
RealMassKg 44800
UseRealisticVehicleHealth true

ArmorFrontMm 80 55
ArmorRearMm 40
ArmorSideMm 40
ArmorTopMm 16
ArmorBottomMm 20

TurretArmorFrontMm 100 12
TurretArmorRearMm 45
TurretArmorSideMm 45
TurretArmorTopMm 25
```

The positive authored `SetupPart` health values determine only how the derived
total HP is distributed.

### Penetrating AP Round

```text
Mass 6200
MuzzleVelocity 790
PenetrationAt100m 145
Damage 100
```

The mass enables kinetic damage against normalized-health targets. P100 controls
whether armoured parts can be damaged. `Damage` remains the compatibility value
for legacy-health vehicles.

### Explosive Round

```text
Mass 6800
ExplosiveMassTNTg 650
MuzzleVelocity 600
PenetrationAt100m 85
```

Direct penetration, fragments, and armoured blast pressure are resolved
independently.

## Compatibility Summary

| Definition combination | Behaviour |
| --- | --- |
| Old vehicle + old bullet | Authored HP, fixed direct damage, no armour gate. |
| Old vehicle + P100 bullet | No change unless the vehicle declares armour. |
| Armoured vehicle + bullet without P100 | Armoured faces block direct damage; explicit/unresolved `0 mm` faces remain damageable. |
| Normalized vehicle + mass bullet | Mass-derived HP and kinetic direct damage. |
| Normalized vehicle + massless bullet | Mass-derived HP and existing fixed-damage fallback. |
| Normalized-health opt-in without valid `RealMassKg` | Warning and authored HP retained. |
| Armoured part + explosion without an explosive mass | Fragments blocked and armoured blast HP damage is zero. |

No existing legacy penetration or damage parameter changed meaning, and no new
parameter is required on existing content.
