# NPC Vehicles & Soldiers

The separate NPC Vehicles & Soldiers mod requires Flan's Mod Ultimate and Custom
NPCs. It makes AA guns, mechas, planes and vehicles from loaded content packs
available as Custom NPC models.

## NPC editor tab

On Forge 1.20.1 and NeoForge 1.21.1, the NPC editor includes a `Wolff's Mod` tab with per-NPC ranged
weapon options. Switching to it saves
the previous editor page in the same way as the standard tabs. The standard
tabs, Delete and Close remain available. If the tab labels fill the top row,
the new tab appears on a separate row above it.

On Forge 1.20.1, the tab groups settings into subinterfaces:

- **Equipment**: equipped weapons/armor, model properties and weapon statistics
- **Firing**: projectiles, grenades, muzzles, barrels and secondary bank
- **Aiming**: target leading and gravity compensation
- **Animations**: weapon and armor animations
- **Sounds and Particles**: model idle/step sounds, shooting particles, **Weapon Sounds** and **Vehicle Sounds**
- **Display**: hurt flash, death rotation and hide killed body

Use **Back** to return to the containing interface. All presentation controls
remain inside the Wolff's Mod tab.

## Equipped armor and weapons (Forge 1.20.1 and NeoForge 1.21.1)

The **Wolff's Mod** tab enables **Use equipped armor**, **Use equipped weapons**,
**Armor animations** and **Weapon animations** by default. These four switches are
independent. Existing saves with missing switches receive those defaults.

Equipment is authoritative. The NPC executes item attacks and the native armor
damage pipeline; editor readouts are display only and never become copied combat
settings. Saved NPC fields remain intact. Disabling an equipment switch exposes
the saved NPC behavior again. Equipped weapons take precedence over model weapon
inheritance; model health, movement and other unrelated properties still apply.

Equip armor in the four armor slots. Vanilla and modded equipment contributes
its slot attribute modifiers, armor points, toughness, knockback resistance,
enchantment protection and durability. Flan armor also contributes its defined
normal/bullet defense, movement and jump modifiers, fall protection, water
breathing, fire protection, water walking and other native equipment effects.
The Custom NPCs linear resistance multipliers are bypassed while armor authority
is enabled, including when the armor slots are empty. The resistance menu shows
read-only protection previews at **ten incoming HP**; actual reduction varies
with hit strength, damage tags, toughness and enchantments. Flan bullet defense
is resolved separately by the native shootable damage path. Defined fire, water
and fall protections also show read-only values in Stats.

The primary weapon slot supplies the attack. Melee weapons use all three item
attribute operations against vanilla combat bases, their attack speed and reach
modifiers, enchantment damage/knockback/fire aspect, post-hit hooks and durability.
Custom NPCs' configured melee damage and potion effects do not drive these attacks.
Shields in either hand use native blocking and wear; weapons honoring Forge's
shield-disable hook can disable an NPC's raised shield. Held Flan shields use
their defined front-facing block chance, maximum blockable hit strength and
damage absorption, including against Flan rounds.

Flan guns fire their **loaded magazines**, consuming rounds and preserving
attachments, mixed-belt position, native hitscan/projectile selection, recoil,
drop-on-shoot and consume-on-use behavior. Automatic weapons retain fractional
cadence, including multiple rounds per tick, and miniguns spin up before firing.
Authored muzzle flashes, suppressed/last-round/distant firing sounds and reload
sounds follow the item. The **Projectile** slot supplies spare compatible
magazines after the gun's reload delay; spent magazines honor drop-on-reload.
A dry gun cannot synthesize
free ammunition. Throwable Flan guns and tridents create their real recoverable
weapon entities and remove the thrown stack from the hand. Bows use the Projectile
slot's arrow item, including custom arrow creation, power/punch/flame/infinity;
crossbows retain charged ammunition, arrow/firework velocity, piercing, multishot and durability. Snowballs,
eggs, ender pearls, splash/lingering potions and held Flan grenades launch their
native entities and consume the held item. Riptide tridents are not thrown.

The existing NPC target selection and ranged distance still control whom the
NPC engages. Native ranged equipment adds charge, reload and firing timing rather
than using NPC burst or projectile-effect settings. Compatible subclasses of
vanilla equipment use their native hooks. Modded ranged items whose use requires
a player-specific controller can implement the NPC module's `NpcWeaponAdapter`;
arbitrary player-only weapon controllers are not automatically emulated.

Enforced melee, ranged, projectile and armor controls are grey and read-only with
source tooltips. Weapon damage previews use a generic target and loaded ammunition;
actual impacts can vary by target or belt round. Values without a reliable scalar
equivalent show **Item behavior**. On NeoForge 1.21.1, conditional enchantment
damage, knockback and armor protection also show **Item behavior**, because their
effects require the actual server target and damage source. Turning animations off preserves protection,
attacks and equipment rendering: armor uses its resting pose, and added weapon
aiming, charging and blocking poses are suppressed.

The reusable Flan inspection/action API is documented on [API](API).

## Inherit the selected model's properties (Forge 1.20.1 and NeoForge 1.21.1)

**Wolff's Mod > Use model properties** is enabled by default, including for older
NPC saves. When an AA gun, mecha, plane or vehicle model is selected, it reads the
corresponding loaded content type and applies the properties with meaningful
Custom NPCs equivalents. Changing model, weapon bank or the switches updates the
inheritance. A normal NPC model has no inherited properties.

| Type property | Custom NPCs control |
| --- | --- |
| AA health; driveable total HP, including resolved health scaling | Stats > Health |
| AA TargetRange | Stats > Aggro range and Ranged properties > Range |
| Selected weapon bank's damage, spread and velocity | Projectile properties > Strength/Speed; Ranged properties > Accuracy |
| Selected bank's ShootDelay/RoundsPerMin, with mounted-gun timing resolution | Ranged properties > Minimum delay, Maximum delay and Burst delay |
| Native Flan attack trigger | Ranged properties > Burst count and Shot count are one; Flan supplies the actual barrels and pellets |
| Ordinary item projectile pellet count | Ranged properties > Shot count, when the selected bank has one common value |
| Driveable WorksUnderWater | Stats > Can drown, inverted |
| Driveable FallDamageFactor; mecha TakeFallDamage/FallDamageMultiplier | Stats > No fall damage |
| Mecha MoveSpeed or resolved real maximum speed | AI > Movement > Walking speed, with a unit-speed engine and no addons |
| Mecha Reach | Melee properties > Range |
| Driveable IdleSound | Advanced > Sounds > Idle (mechas; vehicle/plane audio uses Vehicle Sounds on Forge 1.20.1) |
| Driveable EngineSound; mecha StompSound | Advanced > Sounds > Step (vehicle/plane engines use Vehicle Sounds on Forge 1.20.1) |
| Selected bank or mounted gun firing sound | Ranged properties > Firing sound |

On Forge 1.20.1, the main Stats menu keeps its standard labels without an added
read-only notice banner. Inherited values and their source tooltips remain visible.

Mapped controls display the converted type values in grey, read-only form. Hover
them for the controlling option. Distinct native mount values are shown with
` / ` separators. Weapon readouts are type defaults before ammunition,
attachments and firing stance modify the shot, rather than a prediction of damage
to a particular target. Empty sounds and missing velocity declarations keep NPC
fallbacks available. **Flan weapon stats** and **Flan firing sounds** still gate
their corresponding inherited fields. On Forge 1.20.1, **Model idle and step sounds**
separately gates idle/step inheritance; NeoForge 1.21.1 retains the combined switch.

Values are converted to Custom NPCs units and limits: accuracy is derived from
spread, projectile speed is ten times blocks/tick, and walking speed is twenty
times blocks/tick. Integer values are rounded up, except NeoForge 1.21.1 melee
range, which rounds to the nearest whole block. Health respects the live maximum
health attribute's bound (normally 1024 HP). The native firing loop carries
fractional intervals between shots but can fire at most once per game tick.
Magazine capacity and reload time do not become burst settings: ammunition remains
a reusable template and no magazine consumption or reload simulation is added.

The original NPC fields remain its saved defaults in normal saves, clones, presets
and editor packets. Disabling inheritance or selecting a normal model restores
them. A health change preserves the NPC's damaged fraction; repeated ticks do not
heal it. Inherited saves record the effective maximum separately, so damaged hulls
reload correctly and old healthy NPC saves remain healthy when first inheriting HP.
Properties without a suitable type counterpart remain editable, including
respawn, dialogue, factions, regeneration, hurt/death sounds, targeting policy and
armor resistance controls when equipped-armor authority is disabled. Plane flight physics and vehicle drivetrain speed do
not translate directly to a living NPC's walking speed. Inheritance does not turn
the NPC into a live driveable or add its part armor, fuel, inventory or animation.

## Flan ranged attacks (Forge 1.20.1 and NeoForge 1.21.1)

When **Use equipped weapons** is disabled (or the primary weapon slot is empty),
place a Flan bullet, shell, missile, ammunition belt or grenade item in the NPC's
**Inventory > Projectile** slot. For a soldier, equip a Flan gun in the main hand
to use that gun's statistics, attachments, pellet count and sound. For a Flan
vehicle, plane, mecha or AA model, the selected model supplies its weapon bank
and muzzle positions. A point naming a mounted gun uses that gun's definition.
Models without weapon positions launch from the NPC's eyes.

The NPC launches Flan's real projectile entities on the server. Their content
definitions control penetration, damage effects, homing, trails, bounce, fuses,
smoke and explosions. Even a gun normally using hitscan launches an actual bullet
with Flan's fallback velocity. NPC faction and target selection remain handled by
Custom NPCs; the NPC receives damage credit for its shots.

When model-property inheritance does not replace a field, **Stats > Ranged
properties** controls range, delay, burst count, burst spacing and shot count.
Editable shot count repeats the weapon's shot at each selected
muzzle, including its configured pellets. Ammunition is a reusable template;
this integration does not consume the projectile slot or simulate magazine reloads.
Mixed ammunition belts advance their round selection as the NPC fires; the
transient sequence restarts when the NPC is loaded.

The `Wolff's Mod` tab provides these options:

| Option | Default | Behavior |
| --- | --- | --- |
| Use equipped armor | Yes | Armor slots drive native armor, enchantment protection, wear, attributes and Flan equipment effects. Readouts never overwrite NPC resistance values. |
| Use equipped weapons | Yes | Execute the primary item's attacks, using real magazines/arrows, durability, charge/reload and throw behavior. Takes precedence over model weapon properties. |
| Armor animations | Yes | Animate equipped armor; No renders armor in its resting pose without changing protection. |
| Weapon animations | Yes | Show added equipment aim, charge and block poses; No leaves attacks and protection active. |
| Use model properties | Yes | Inherit supported properties from the selected AA gun, mecha, plane or vehicle type and display their converted values read-only. No restores saved NPC defaults. |
| Flan projectiles | Yes | Use real Flan bullets and grenades. No restores Custom NPCs' ordinary item-projectile behavior. |
| Flan grenades | Yes | Use real grenade physics, fuse and effects. No restores ordinary behavior for grenade items alone. |
| Model muzzles | Yes | Use the selected model's weapon positions, resting height, NPC size and body rotation. No fires from eye height. |
| Alternate barrels | Yes | Honor alternating banks and AA guns; cycle the barrels of twin/quad mounts. No fires all barrels together. |
| Flan weapon stats | Yes | Use the held or mounted weapon's damage, spread, velocity and pellet count. No uses NPC damage, accuracy and speed as weapon defaults. |
| Flan firing sounds | Yes | Use content shooting audio. No mutes equipped Flan gunfire; model/template shots use the configured NPC firing sound. |
| Flan reload sounds (Forge 1.20.1) | Yes | Play equipped Flan gun reload audio independently of firing sounds. |
| Flan throw sounds (Forge 1.20.1) | Yes | Play Flan grenade and throwable-gun launch audio. No mutes equipped Flan throws; template grenades use the configured NPC firing sound. |
| Model idle and step sounds (Forge 1.20.1) | Yes | Inherit model idle/footstep sounds independently of weapon audio. Requires Use model properties; vehicle/plane engines use Vehicle Sounds. |
| Shooting particles | Yes | Emit the selected bank's authored particles at the fired muzzles, or a small muzzle flame when none are defined. |
| Lead moving targets | Yes | Aim ahead using current target velocity and projectile flight time. |
| Gravity compensation | Yes | Account for Flan gravity, air drag and dimension physics. Indirect attacks prefer a higher arc. |
| Secondary weapon | No | Select the secondary bank instead of the primary bank. Only the selected bank fires. |

On Forge 1.20.1, **Sounds and Particles > Weapon Sounds** contains the independent
**Flan firing sounds**, **Flan reload sounds** and **Flan throw sounds** toggles.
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
to see whether **Flan weapon stats**, **Flan firing sounds**, or the ammunition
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

## Hurt effects and vehicle audio (Forge 1.20.1)

All new controls are inside **Wolff's Mod**, saved with NPCs, clones and presets
through the existing permission-checked stats menu and synced with spawn/update
data. Selecting a Flan AA gun, mecha, plane or vehicle model resets **Hurt flash**
and **Death rotation** to No. This also applies to older Flan NPC saves without
model-specific display defaults. Later manual choices persist for that model
across updates and reloads. Selecting a different Flan model resets both to No;
switching to an ordinary model restores normal Yes defaults. Existing ordinary
NPC saves retain their display choices.

**Display** provides **Hurt flash**, **Death rotation** and **Hide killed body**.
Hurt flash disables the red hurt/death overlay while preserving skin tint. Death
rotation independently controls tipping over. With rotation disabled and Hide
killed body enabled, the body disappears immediately; otherwise it remains
upright. Hide killed body edits Custom NPCs' existing setting. Damage, timers,
invulnerability, knockback, hurt/death sounds, scripts, drops and respawn remain
unchanged. Flan models support ordinary and simple rendering; the 64x32 skin
renderer also honors hurt flash.

**Sounds and Particles > Vehicle Sounds** controls engine audio independently of
**Use model properties** and the weapon sound toggles. Defaults come from the
selected Flan vehicle or plane definition. Mecha stomps retain footstep timing;
AA models supply no default engine audio. Custom audio also works with other NPC
models. Vehicle/plane engine and idle audio no longer inherit Custom NPCs' step
and ambient fields, preventing those from bypassing these switches. Saved NPC
footsteps remain available when movement audio is disabled or unavailable.

| Control | Default | Behavior |
| --- | --- | --- |
| Enable Engine Idle Sound | No | Play stationary engine clips. |
| Enable Engine Movement Sound | Yes | Play during movement, including reverse, flight and swimming. |
| Engine Movement Sound Variable Pitch | Yes | Visible when movement is enabled; follow actual speed and the vehicle pitch curve, normalized against NPC walking speed. |
| Use Vehicle's Defaults | Yes | Follow current vehicle sound definitions and effective ranges. Switching to Yes resets both custom editors and clears repeat overrides. |

**Edit Engine Idle Sound** and **Edit Engine Movement Sound** are always visible,
including when their channel is disabled. With **Use Vehicle's Defaults = Yes**,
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
- **Override Repeat Interval**: defaults to No; visible only for sounds in the
  `flansmod` namespace. Other namespaces have no known asset length, so their
  interval is manually configured.
- **Repeat Interval (ticks)**: 1 to 12000 ticks; 20 ticks equals one second. With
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

## Choosing a model

On Forge 1.20.1 and NeoForge 1.21.1, the Custom NPCs entity model picker groups
Flan models into four folders at the top of the list:

- Flan AA Gun
- Flan Mecha
- Flan Plane
- Flan Vehicle

Click a folder to see the content packs containing that kind of model, then click
a pack to see its models. Click a model to select it and update the preview. The
first row, `..`, goes back one level without changing the selected model.
Models within each pack are sorted by their translated full names, ignoring case
and using natural numeric order (for example, 2 before 10). Selecting a model or
paintjob preserves the list's scroll position; entering a folder starts at the top.

Models with additional paintjobs open one more level containing `Default` first,
followed by all paintjobs in ID order. Opening that level previews the
default variant; choosing a paintjob updates the skin and saves the variant with
the NPC and its presets. Paintjobs work with both ordinary and simple rendering.
Models with only their default appearance are selected directly.

Flan previews are centered and fitted to the available preview area with a margin,
using the model's rendered geometry, entity dimensions and all driveable part
collision boxes. The rotation slider remains available. Large ships, wide wings
and tall mechas no longer share the fixed zoom of ordinary NPC previews. Preview
framing does not change the NPC's saved size or world collision.

Flan NPC name holograms are raised above the estimated model top, using the same
geometry and collision bounds, plus the NPC's entity height. NPC size and renderer
offsets are included; simple rendering uses the model's own scale. The usual name
visibility, faction colour, title layout and text size remain controlled by Custom
NPCs. This changes the label's rendering position, not the NPC's hitbox.

Search applies to the current list and clears when navigating between folders.
Other Custom NPCs entity models remain available in the top-level list.

This changes how models are listed; existing NPCs and presets keep their model
IDs. Skin selection, model settings and saving continue to use Custom NPCs.

For Forge 1.20.1 repository development runs in IntelliJ, regenerate the launch
configurations with `gradlew genIntellijRuns` after updating the NPC module. The
generated runs build all IntelliJ modules before launch, including the separate
NPC module. A main-module-only build can leave stale NPC classes alongside an
updated mixin configuration and fail with a missing mixin class.
The launch arguments must include `--mixin.config wolffsmodnpcs.mixins.json` as well as
the main mod's mixin configuration; otherwise the picker shows the original flat
model list. NeoForge 1.21.1 loads the NPC mixin configuration from the module's
`neoforge.mods.toml`, so its development runs need no extra launch argument.
