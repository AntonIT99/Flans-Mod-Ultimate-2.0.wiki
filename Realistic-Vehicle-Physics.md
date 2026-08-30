# Realistic Vehicle Physics

Flan's Mod Ultimate 2.0 can drive vehicle behavior from real-world specifications
instead of the legacy hand-tuned numbers. A content pack declares figures a
reference book actually lists, such as mass in kilograms and top speed in km/h,
and the mod derives acceleration, drag, lift and terminal speed from them.

`RealMassKg` is also the mass source for the separate optional normalized-health
system. Physical armour, projectile penetration, and vehicle damage are documented
on [Vehicle Armour and Damage](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Vehicle-Armour-and-Damage).

**Everything on this page is optional.** A content pack that declares none of the
`Real*` keys behaves exactly as it did before this system existed. No legacy key
changed its meaning, its unit, or its default.

## Contents

- [Units and conventions](#units-and-conventions)
- [Parameter reference](#parameter-reference)
- [Activation rules](#activation-rules)
- [Precedence and fallbacks](#precedence-and-fallbacks)
- [Global speed scale](#global-speed-scale)
- [Engine parts](#engine-parts)
- [Derived values](#derived-values)
- [Item tooltips](#item-tooltips)
- [Debugging](#debugging)
- [Worked examples](#worked-examples)
- [Limitations](#limitations)

## Units and Conventions

The mod's physical convention, already assumed by the in-game speed readout, is:

```text
1 block  = 1 metre
20 ticks = 1 second
```

Every real-world speed therefore converts to Minecraft units as:

```text
blocksPerTick = kmh / 3.6 / 20 = kmh / 72
```

and is then multiplied by the global `realisticVehicleSpeedScale`.

All `Real*` values are stored exactly as authored, in the units their key name
declares. Scaling happens only at the moment a speed is converted for use; the
stored value never changes.

## Parameter Reference

All keys are case-insensitive, like every other content-pack key. A key that is
present without a value counts as *not specified*, not as zero.

### Common

| Key | Unit | Optional | Independent | Contributes to | Valid range | Fallback when absent |
| --- | --- | --- | --- | --- | --- | --- |
| `RealMassKg` | kilograms | yes | no | ground profile, aircraft profile, optional normalized health | greater than `0`, finite | Legacy physics/health. The legacy `Mass` key is **not** used as a substitute. |
| `RealMaxSpeedKmh` | km/h | yes | no | ground profile, aircraft profile | greater than `0`, finite | Legacy top speed from `MaxThrottle` and the legacy speed factors. |
| `RealEnginePowerKw` | kilowatts | yes | no | ground profile, aircraft profile | greater than `0`, finite | Legacy propulsion. Unrelated to `PartType.EnginePower`. |
| `RealEnginePowerHp` | mechanical horsepower | yes | no | ground profile, aircraft profile | greater than `0`, finite | Same as `RealEnginePowerKw`. |
| `RealEnginePowerPS` | metric horsepower (Pferdestärke) | yes | no | ground profile, aircraft profile | greater than `0`, finite | Same as `RealEnginePowerKw`. |
| `RealEngineThrustKn` | kilonewtons | yes | no | aircraft profile | greater than `0`, finite | Shaft power is used instead, if declared. |

`RealEnginePowerKw` and `RealEngineThrustKn` are alternatives, not a pair. Use
power for piston and turboprop aircraft, combustion and electric ground vehicles,
and propeller-driven ships; use thrust for jets. Declaring both is allowed but
logs a note: aircraft use the thrust, everything else uses the power.

`RealEnginePowerHp` and `RealEnginePowerPS` are the same value in a different
unit, for when a reference lists horsepower instead of kilowatts. Mechanical
(imperial) horsepower and metric horsepower differ slightly — use whichever one
your source actually quotes:

- `RealEnginePowerHp`: mechanical/imperial horsepower, `1 hp = 0.745699872 kW`.
- `RealEnginePowerPS`: metric horsepower / Pferdestärke / cheval-vapeur,
  `1 PS = 0.73549875 kW`. This is the unit German, French, and most other
  European reference material quotes engine power in, and it is not the same
  number as `RealEnginePowerHp` for the same engine.

Both are converted internally to kilowatts, so everywhere else in the system
only ever sees `RealEnginePowerKw`; there is no need to convert by hand. If more
than one is declared, priority follows the order they are listed above,
matching the "later key wins" convention used by every other legacy alias in
this mod: `RealEnginePowerKw` < `RealEnginePowerHp` < `RealEnginePowerPS`.

### Aircraft

| Key | Unit | Optional | Independent | Contributes to | Valid range | Fallback when absent |
| --- | --- | --- | --- | --- | --- | --- |
| `RealWingSpanM` | metres | yes | no | aircraft profile | greater than `0`, finite | Legacy roll response from `RollLeftSpeed` / `RollRightSpeed`. |
| `RealWingAreaM2` | square metres | yes | no | aircraft profile | greater than `0`, finite | Legacy lift. The legacy `WingArea` key is **not** used as a substitute. |
| `RealClimbRateMs` | metres per second | yes | no | aircraft profile (calibration only) | greater than `0`, finite | A permissive default excess-lift allowance. |

`RealClimbRateMs` is deliberately **not** required for the aircraft profile. It is
a calibration input, not a vertical velocity: the aircraft still climbs because
thrust and lift exceed drag and weight, and the climb rate only caps how much
excess lift may be converted into a sustained climb.

### Ground Vehicles

| Key | Unit | Optional | Independent | Contributes to | Valid range | Fallback when absent |
| --- | --- | --- | --- | --- | --- | --- |
| `DriveType` | enum | yes | **yes** | traction, launch grip | `RWD`, `FWD`, `AWD`, `TRACKED` | Inferred from `Tank` and `FourWheelDrive`. |
| `RealMaxReverseSpeedKmh` | km/h | yes | **yes** | reverse terminal speed | greater than `0`, finite | Legacy `MaxNegativeThrottle` behavior. |
| `RealMaxSlopeDeg` | degrees | yes | **yes** | uphill propulsion | greater than `0` and below `89` | No slope limiting at all. |

`DriveType` also accepts the spellings long-lived packs already use:
`2WD`, `Rear`, `RearWheelDrive`, `Front`, `FrontWheelDrive`, `4WD`,
`AllWheelDrive`, `FourWheelDrive`, `Track`, `Tracks`, `Tank`,
`ContinuousTrack`. Hyphens, underscores and spaces are ignored.

### Marine

| Key | Unit | Optional | Independent | Contributes to | Valid range | Fallback when absent |
| --- | --- | --- | --- | --- | --- | --- |
| `RealDraftM` | metres | yes | **yes** | flotation height | greater than `0`, finite | Legacy constant `Buoyancy` lift. |

Ships are `VehicleType` definitions carrying the legacy `Boat` keyword, so they
also use the ground profile for propulsion. `RealDraftM` only takes effect on a
hull that actually floats, meaning `FloatOnWater true` or the `Boat` keyword.

### Keys That Are Deliberately Absent

There are **no** new keys for length, width, beam, wheelbase or track width.
Those are derived from geometry the definition already declares:

| Derived value | Derived from |
| --- | --- |
| Length | `SetupPart core` box depth |
| Width / beam | `SetupPart core` box width |
| Height | `SetupPart core` box height |
| Wheelbase | Fore-aft spread of the declared `WheelPosition` lines |
| Track width | Lateral spread of the declared `WheelPosition` lines |

This is already accurate: the shipped S-100 Schnellboot's core box yields
35.1 m by 5.3 m against a real 34.9 m by 5.1 m.

### Keys You Must Not Reuse

These legacy keys keep their legacy meaning and are never read as real-world
values. Using them will not activate anything.

| Legacy key | Legacy meaning | Real-world equivalent |
| --- | --- | --- |
| `Mass` | Unscaled legacy multiplier; several shipped packs set it to `1.0` | `RealMassKg` |
| `MaxSpeed` / `MaximumSpeed` | Blocks per tick | `RealMaxSpeedKmh` |
| `WingArea` | Dimensionless legacy lift multiplier | `RealWingAreaM2` |
| `MaxThrust` | Dimensionless legacy thrust value | `RealEngineThrustKn` |
| `EnginePower` | Gameplay value on engine `PartType` items | `RealEnginePowerKw` |
| `Width` / `Height` | Model pixels on `MechaType` | derived from collision geometry |

## Activation Rules

Two categories of parameter behave differently.

### Coupled Parameters: All Or Nothing

A propulsion profile activates only when **every** member of its required set is
present and valid. A partial set changes nothing: the vehicle stays entirely on
legacy propulsion rather than running half of each model.

**Ground propulsion profile** requires all of:

```text
RealMassKg
RealEnginePowerKw
RealMaxSpeedKmh
```

**Aircraft profile** requires all of:

```text
RealMassKg
RealMaxSpeedKmh
RealWingSpanM
RealWingAreaM2
RealEnginePowerKw  OR  RealEngineThrustKn
```

Each profile is also gated by category: ground keys on an aircraft, or aircraft
keys on a ground vehicle, activate nothing.

### Independent Parameters: Each On Its Own

`DriveType`, `RealMaxReverseSpeedKmh`, `RealMaxSlopeDeg` and `RealDraftM` take
effect individually. A vehicle may run legacy propulsion and still honor an
authored slope limit.

`UseRealisticVehicleHealth true` is also independent from the propulsion
profiles. It needs only a valid `RealMassKg` and positive authored hitbox-health
weights. It does not activate real-world movement and is documented on
[Vehicle Armour and Damage](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Vehicle-Armour-and-Damage).

### Resulting Modes

| Mode | Meaning |
| --- | --- |
| `Legacy` | No usable real-world data. Behavior is unchanged from before this system. |
| `Legacy + real-world overrides` | The coupled profile is incomplete, but at least one independent parameter is active. |
| `Real-world derived` | The coupled profile is complete and owns propulsion. |

## Precedence and Fallbacks

Fallbacks are applied per value, not globally:

```text
explicit real-world parameter
    > value derived from existing geometry or config
    > legacy parameter
    > legacy default
```

For overlapping systems, the order is:

```text
complete real-world profile
    > legacy experimental flags (NewFlightControl, UseRealisticAcceleration)
    > legacy physics
```

The legacy experimental flags are **not** removed and still work on definitions
that use them. They are simply outranked when a complete profile is present.

### What the Real-World Profile Replaces

When the ground profile is active it takes over these behaviors completely, so
none of them can double-apply:

| Replaced | Replaced by |
| --- | --- |
| Fixed `0.01` throttle acceleration | Throttle becomes the driver's demand; the power model owns acceleration |
| `UseRealisticAcceleration` with legacy `Mass` | `RealEnginePowerKw` over `RealMassKg` |
| `MaxThrottle`-derived target speed | `RealMaxSpeedKmh` |
| Legacy `0.26` / `0.32` tracked and wheeled speed factors | `RealMaxSpeedKmh` |

When the aircraft profile is active it replaces the legacy `Lift`, `MaxThrust`,
`Mass`, `MaxSpeed` and `NewFlightControl` flight model, and it replaces the
legacy speed-dependent control curve with one normalized against the aircraft's
own terminal speed.

### Retained Gameplay Modifiers

These legacy fields keep working under the real-world profile, because they
express authoring intent the source data cannot:

| Retained | Why |
| --- | --- |
| `TurnLeftSpeed` / `TurnRightSpeed` | Asymmetric steering and handling trim |
| `LookUpSpeed` / `LookDownSpeed` / `RollLeftSpeed` / `RollRightSpeed` | Aircraft control feel |
| `MaxNegativeThrottle` as a gate | `0` still means the vehicle cannot reverse at all |
| `EmptyDrag` | Extra drag on an unoccupied airframe |
| `FoldWingForLand` wing drag | Not expressible in real-world data |
| `WheelSpringStrength`, `WheelRadius` | Suspension feel |
| `FallDamageFactor`, `CollisionDamage*` | Balance |
| `Drag` | Still drives legacy drag; the derived model calibrates its own |

Reverse behavior deserves a specific note. `RealMaxReverseSpeedKmh` **caps**
reverse speed rather than scaling it, so `MaxNegativeThrottle` is never applied
twice. A vehicle with `MaxNegativeThrottle 0` has deliberately disabled reverse,
and no real-world value can re-enable it.

## Global Speed Scale

File: `config/flansmodultimate-common.toml`

```toml
["Vehicle Physics Settings"]
    realisticVehicleSpeedScale = 1.0
    realisticAircraftReferenceSpeedScale = 0.5
    realisticAircraftThrottleResponse = 1.0
```

| Setting | Expected value | Default | Range |
| --- | --- | --- | --- |
| `realisticVehicleSpeedScale` | decimal | `1.0` | `0.05` to `10.0` |
| `realisticAircraftReferenceSpeedScale` | decimal | `0.5` | `0.1` to `2.0` |
| `realisticAircraftThrottleResponse` | decimal | `1.0` | `0.25` to `5.0` |

Effective conversion:

```text
effectiveBlocksPerTick = (realMaxSpeedKmh / 72) * realisticVehicleSpeedScale
```

| Value | Meaning |
| --- | --- |
| `1.0` | 100% real-world speed |
| `0.75` | 75% |
| `0.5` | 50% |
| `0.25` | 25% |

Only speeds are scaled. Mass, engine power, thrust, wing span, wing area, slope
and draft are never scaled. Vehicles that declare no real-world parameters are
unaffected at any setting.

The setting is server-authoritative and is synchronized to clients along with the
rest of the common config, so item tooltips on a multiplayer server show the
server's effective values rather than the client's local file.

The aircraft reference-speed scale is applied to the physical wing-loading result
before the existing 45%-of-top-speed playability cap:

```text
physicalReferenceSpeed = sqrt(2 * (mass / wingArea) * g / (airDensity * 1.4))
effectiveReferenceSpeed = min(
    physicalReferenceSpeed * realisticAircraftReferenceSpeedScale,
    effectiveTopSpeed * 0.45)
```

At the default `0.5`, an aircraft with a physical reference speed of `138 km/h`
supports its weight at `69 km/h`. This one effective reference speed drives lift,
stall-like behaviour, and wheel release during takeoff. Derived aircraft therefore
do not also apply the legacy `TakeoffSpeed` threshold. Set the value to `1.0` for
the unscaled physical result. Legacy aircraft, helicopters, VTOL, and six-DOF craft
are unaffected. A derived plane's item tooltip shows the resulting value as
**Minimum Flight Speed**, in km/h.

### Aircraft Throttle Response

`realisticAircraftThrottleResponse` is the exponent `n` applied to the throttle
lever before it scales derived fixed-wing thrust:

```text
thrust = (propellerEfficiency * power / airspeed) * throttle^n
```

It exists because a throttle lever and a speed readout do not have a linear
relationship in reality, and some servers would rather they did.

At the default `1.0` the lever meters **engine power**, exactly as a real
throttle does: half throttle is half of the rated output. Since level-flight drag
power rises with the *cube* of airspeed, thrust balances drag at

```text
speed = topSpeed * cbrt(throttle^n)
```

so half power still gives about 79% of top speed. This is why a real fighter
cruises fast on a modest power setting and needs full emergency power only for
the last few percent of its top speed.

Raising `n` trades that realism for a tidier HUD. At `3.0` the exponent cancels
the cube root and the lever becomes linear in **speed** — but the engine is then
producing only an eighth of its rated power at half throttle, which is not
physical.

For a Bf 109 G-10 (3280 kg, 1800 PS, 685 km/h):

| Throttle | `n = 1.0` (default, power-linear) | `n = 2.0` | `n = 3.0` (speed-linear) |
| --- | --- | --- | --- |
| 10% | 318 km/h (46%) | 149 km/h (22%) | 69 km/h (10%) |
| 25% | 432 km/h (63%) | 272 km/h (40%) | 171 km/h (25%) |
| 50% | 544 km/h (79%) | 432 km/h (63%) | 343 km/h (50%) |
| 75% | 622 km/h (91%) | 568 km/h (83%) | 514 km/h (75%) |
| 100% | 685 km/h (100%) | 685 km/h (100%) | 685 km/h (100%) |

Top speed at full throttle is identical in every case; only the shape of the
lever in between changes. Values below `1.0` reach high speed sooner still.
Legacy aircraft, helicopters, VTOL, and six-DOF craft are unaffected.

One modelling caveat at low settings: the derived drag model is parasitic only
(`k * v^2`) and has no induced-drag term, so it has no minimum-power speed. Below
roughly 10% throttle it is therefore optimistic — a real aircraft at that power
would be descending rather than holding level flight.

## Engine Parts

`RealEnginePowerKw` is the vehicle's **reference powerplant**, and the installed
engine part remains a gameplay **multiplier** on top of it:

```text
usable power = RealEnginePowerKw * PartType.EngineSpeed
```

`EngineSpeed` is a dimensionless gameplay value that defaults to `1.0`, so a
standard engine gives exactly the real-world figure and a better engine gives
proportionally more. Engine upgrades therefore keep working.

`PartType.EnginePower` is deliberately **not** consulted by the real-world path.
It is an arbitrary gameplay number, not kilowatts, and reinterpreting it as such
would mix two unit systems.

## Derived Values

Computed once when the content pack is loaded, not per tick:

| Value | Derived from |
| --- | --- |
| Power-to-weight (kW/kg) | `RealEnginePowerKw` / `RealMassKg` |
| Thrust-to-weight | `RealEngineThrustKn` and `RealMassKg` |
| Wing loading (kg/m²) | `RealMassKg` / `RealWingAreaM2` |
| Roll inertia factor | `RealWingSpanM` and `RealMassKg` |
| Drive type | `DriveType`, or `Tank` / `FourWheelDrive` |
| Length, width, height | Core collision box |
| Wheelbase, track width | Wheel positions |

Computed per tick from those, using the current speed scale:

| Value | Notes |
| --- | --- |
| Effective top speed | blocks per tick |
| Effective reverse speed | blocks per tick |
| Available acceleration | Falls with speed, reaching zero exactly at top speed |
| Reference airspeed | Stall-like speed from wing loading, globally scaled, then clamped for playability |
| Lift fraction | Rises with the square of airspeed |
| Control authority | Normalized against the aircraft's own top speed |

### How Ground Acceleration Works

Power-to-weight is an *input*, not the answer. Treating kW/kg directly as an
acceleration would make it independent of speed, so the vehicle would either snap
to its top speed or never reach it. Instead:

```text
F_traction(v) = P / max(v, v_launch)     capped by a traction limit
F_resist(v)   = k * v²   with k chosen so the two balance at the top speed
a(v)          = (F_traction - F_resist) / m
```

Because the two forces balance exactly at `RealMaxSpeedKmh` by construction, the
vehicle approaches its top speed smoothly and can never overshoot it. Gear
ratios, engine RPM and tyre models are deliberately not simulated; a single
acceleration ceiling stands in for the grip and gearing limits instead.

## Item Tooltips

Hold **Shift** over a driveable item. The tooltip shows the physics the vehicle
is *actually* using, read from the same resolver the simulation uses, so the two
cannot disagree.

The tooltip only shows authored real-world source values and the independently
usable overrides. It deliberately does **not** show derived or Minecraft-effective
values — converted speeds, ratios such as power-to-weight or wing loading,
reference airspeed, or geometry derived from the collision box and wheel
positions. Those stay fully available through [`/vehiclephysics`](#debugging),
which reads the same resolved physics; the tooltip is meant to stay short.

When configured, the same tooltip also shows nominal hull/turret/part armour,
authored plate slopes, normalized-health status, derived total HP, and per-part HP
allocation. Effective armour is intentionally omitted because it depends on the
incoming projectile direction.

A vehicle on the real-world profile:

```text
Physics: Real-world derived
Mass (kg): 2890
Engine Power (kW): 993
Max Speed (km/h): 635
Wing Span (m): 11.23
Wing Area (m²): 22.48
Climb Rate (m/s): 17
  Control Trim (yaw / pitch / roll): 1 / 1 / 1
```

A vehicle on legacy physics:

```text
Physics: Legacy
Max Throttle: 0.45
Max Reverse Throttle: 0.25
Drag: 1
Acceleration Model: Legacy fixed
Drive Type: Rear wheel drive (inferred)
```

A vehicle with independent overrides only:

```text
Physics: Legacy + real-world overrides
Max Throttle: 1
Drag: 1
Acceleration Model: Legacy fixed
Drive Type: Tracked
Max Slope (°): 35
```

When the speed scale is not `1.0`, an extra line makes it explicit:

```text
Speeds scaled to 0.5x by the server config
```

## Debugging

### `/vehiclephysics`

**Permission:** Operator; **executor:** Player

Prints the full physics resolution for the driveable the player is riding, or the
driveable item held in either hand. This is where every derived and
Minecraft-effective value lives — effective speed, power-to-weight, wing loading,
reference airspeed, derived geometry, and so on — none of which appear in the
tooltip. It also answers the question the tooltip cannot: *why* is this vehicle
on legacy physics.

The report contains:

- Active mode, category and effective speed scale
- Every authored `Real*` value, in its authored units
- Whether each profile is complete, and **which keys are missing** if not
- All resolved values, or the legacy source that is driving propulsion instead
- Drive type, and whether it was explicit or inferred
- Reverse, slope and draft overrides, or the legacy values in force
- The movement safety clamp and wheel probe distance
- Derived geometry
- Authored armour and normalized-health allocation

Example:

```text
/vehiclephysics
```

Malformed `Real*` values are also reported as content-pack errors in the log when
the pack loads, naming the key and the offending value. A malformed optional
value never aborts loading; it is dropped and the affected subsystem falls back.

## Worked Examples

### A Jeep on the full ground profile

```text
RealMassKg 1113
RealEnginePowerKw 44
RealMaxSpeedKmh 105
DriveType AWD
RealMaxReverseSpeedKmh 12
RealMaxSlopeDeg 30
```

`MaxNegativeThrottle` must still be greater than `0` for the reverse cap to
apply.

### A Spitfire on the full aircraft profile

```text
RealMassKg 2890
RealMaxSpeedKmh 635
RealEnginePowerKw 993
RealWingSpanM 11.23
RealWingAreaM2 22.48
RealClimbRateMs 17.0
```

### A jet, using thrust instead of power

```text
RealMassKg 12700
RealMaxSpeedKmh 2120
RealEngineThrustKn 79.6
RealWingSpanM 9.96
RealWingAreaM2 30.0
```

At scale `1.0` this aircraft reaches 29.4 blocks per tick, which is why the
movement safety clamp is raised for profiled vehicles. Consider a speed scale
below `1.0` for jets on a normal server.

### A boat with a real draft

```text
Boat
FloatOnWater True
Buoyancy 0.08
RealDraftM 1.5
```

Without `RealDraftM` the hull uses the legacy constant `Buoyancy` lift exactly as
before. With it, the hull settles so its bottom sits 1.5 m below the waterline.

### Adding real data to a pack you do not control

Use the [Category System](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Category-System)
to inject `Real*` keys into third-party definitions without editing their `.txt`
files. Category properties are merged into the definition before parsing, so they
behave exactly as if the pack had declared them.

## Limitations

These are known and deliberate for the current implementation.

- **Only fixed-wing aircraft use the new flight model.** Helicopter, VTOL and
  six-degree-of-freedom craft keep their legacy behavior even with a complete
  profile, because their control models are not expressible in the same data.
- **Steering is unchanged.** Yaw rate still comes from `TurnLeftSpeed` /
  `TurnRightSpeed` and the legacy throttle curve. Derived wheelbase and track
  width are exposed for tooling but do not yet drive a steering geometry model.
- **Mecha are always legacy.** They share the driveable type hierarchy but have
  no real-world profile.
- **No gearbox.** Gear ratios, engine RPM and clutch behavior are not simulated.
- **Collision response is still massless.** `RealMassKg` does not yet affect how
  a vehicle pushes entities or how impacts resolve.
- **Very high speeds are untested in play.** Client interpolation, chunk loading
  ahead of the vehicle, and collision resolution above roughly 8 blocks per tick
  have not been verified in a running game. Reduce `realisticVehicleSpeedScale`
  if fast aircraft behave poorly on your server.
