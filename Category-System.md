# Category System

The category system lets you apply content-pack settings to groups of items without
editing every item `.txt` file. It is useful for server balancing, modpacks, and
large content packs where many guns, bullets, grenades, or other items should share
the same values.

For the full list of content-pack parameters that can be used in category
properties, see [Config Reference](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/ConfigReference).

## What Categories Do

A category is a named group with:

- `items`: the short names of the items affected by the category.
- `properties`: content-pack parameters to apply to all of those items.
- `inherits` (optional): a same-type parent category to reuse. See
  [Inheritance and Default Overrides](#inheritance-and-default-overrides).
- `exceptions` (optional): properties that specific items of the category must not
  receive. See [Exceptions](#exceptions).

When the mod loads an item, it reads the item's normal content-pack `.txt` file and
then applies matching category properties. For simple one-value settings, category
properties usually override the value from the content-pack file. For repeatable
settings, category properties add extra lines.

This means categories are a good way to:

- rebalance many weapons at once;
- create shared behavior for ammunition groups;
- override built-in default tuning without editing content packs;
- keep local/server balance changes separate from downloaded content packs.

## Where Category Files Are

User-editable category files are in:

```text
config/flansmodultimate/
```

Built-in default examples are copied to:

```text
config/flansmodultimate/default/
```

Do not put your custom edits in the `default` folder. Those files are owned by the
mod and may be refreshed when the built-in defaults change. Put your edits in the
matching file directly inside `config/flansmodultimate/`.

## Category Files by Type

Each item type has its own category file.

| Item type | Category file | Content-pack folder |
| --- | --- | --- |
| AA guns | `aagun_categories.json` | `aaguns` |
| Armor | `armor_categories.json` | `armorFiles` |
| Armor boxes | `armor_box_categories.json` | `armorBoxes` |
| Attachments | `attachment_categories.json` | `attachments` |
| Bullets and ammunition | `bullet_categories.json` | `bullets` |
| Gloves | `glove_categories.json` | `gloves` |
| Grenades and thrown shootables | `grenade_categories.json` | `grenades` |
| Guns | `gun_categories.json` | `guns` |
| Gun boxes | `gun_box_categories.json` | `boxes` |
| Item holders | `item_holder_categories.json` | `itemHolders` |
| Parts | `part_categories.json` | `parts` |
| Tools | `tool_categories.json` | `tools` |

If you want to edit guns, use `gun_categories.json`. If you want to edit bullets or
ammo, use `bullet_categories.json`. A gun category cannot affect a bullet, and a
bullet category cannot affect a gun.

## Basic JSON Format

An empty category file should contain:

```json
{}
```

A category file with one category looks like this:

```json
{
  "Category Name": {
    "properties": {
      "ConfigKey": "value",
      "AnotherConfigKey": 123
    },
    "items": [
      "item_short_name_1",
      "item_short_name_2"
    ]
  }
}
```

The category name identifies it for inheritance and default overrides. Names are
case-sensitive. Use clear names such as
`"Assault Rifle Tuning"` or `"Heavy Explosive Ammo"`.

## Item Names

Items are matched by their content-pack `ShortName`, not by display name, file name,
or Minecraft registry ID. A category never changes an item's `ShortName`: a `ShortName`
property in a category is ignored, so the item ID stays the one its pack wrote.

Example content-pack line:

```text
ShortName AK47
```

Use this in a category:

```json
"items": [
  "ak47"
]
```

Short names are sanitized by the mod, so it is best to write them in lowercase and
replace spaces with underscores.

When a content-pack item is renamed, shipped/default categories should add the new
sanitized short name without deleting the former one. Keeping both names preserves
compatibility with older content-pack releases and external packs that still use the
legacy `ShortName`. Remove a legacy category entry only as an explicit retirement,
not as an automatic part of a rename or coverage cleanup.

## Property Names

Property names are the same settings used in content-pack `.txt` files. For example:

- gun properties such as `RoundsPerMin`, `MuzzleVelocity`, `Dispersion`, `Recoil`;
- the fire modes of a gun as `Mode`, all in one string with the default first, for
  example `"Mode": "FullAuto SemiAuto"`; they replace the modes the content pack set;
- AA-gun properties such as firing-event `RoundsPerMin`, `Dispersion`, `RealMassKg`,
  and `UseRealisticVehicleHealth`;
- bullet properties such as `Mass`, `FallSpeed`, `ExplosiveMassTNTg`, `PenetrationAt100m`;
- grenade properties such as `Fuse`, `ExplosiveMassTNTg`, `FragType`;
- armor properties such as `Defence`, `DamageReduction`, `Durability`.
- mecha properties such as `RealMassKg`, `RealMaxSpeedKmh`, `RotateSpeed`,
  `StepHeight`, `JumpHeight`, `Reach`, and `UseRealisticVehicleHealth`.

Use [Config Reference](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/ConfigReference) to find the exact property name, expected
format, default value, and which type supports it.

Historical gun and AA-gun categories must define `RoundsPerMin` and `Dispersion`.
Research the exact configuration first and use a compatible specialist or game
source as a fallback. If neither establishes a value, use a gameplay-coherent value
based on comparable weapons and disclose that it is invented in the category batch
report.

`MuzzleVelocity` is resolved from ammunition when ammunition `MuzzleVelocity` or
`BulletSpeed` is present; that value takes precedence over the gun's. Ordinary small
arms normally define gun-category velocity as the barrel-specific source and
fallback. Autocannon belts, shells, and missiles define ammunition velocity for the
exact projectile/load; a matching gun or AA gun may retain a compatible fallback.
Do not put different configurations on the two sides.

## Property Values

Category property values may be:

- a JSON string;
- a JSON number;
- an array of strings or numbers.

Examples:

```json
"RoundsPerMin": 750
```

```json
"ExplosiveMassTNTg": "85"
```

```json
"AddRound": [
  "AP 1 162 0 800 45",
  "HE 2 135 16 835 0"
]
```

Do not use raw JSON booleans inside `properties`. Use strings instead:

```json
"TranslucentRendering": "true"
```

or use `1` / `0` where the content-pack parameter accepts boolean-style values.

For properties that normally have several values on one line, put the whole value
part in one string. Do not repeat the property name inside the value.

Content-pack line:

```text
AddRound AP 1 162 0 800 45
```

Category value:

```json
"AddRound": "AP 1 162 0 800 45"
```

If you need several `AddRound` lines, use an array.

## Override and Add Behavior

The category system adds property lines after the item's normal content-pack lines.
Most single-value parameters use the last value, so category values override the
content-pack value.

Example:

```text
Content-pack gun file: RoundsPerMin 600
Category property:     "RoundsPerMin": 750
Final value:           750
```

Repeatable parameters keep multiple lines. Category values are added to the existing
lines.

Example:

```text
Content-pack bullet file: AddRound Ball 1 147 0 850 30
Category property:      "AddRound": "Tracer 1 145 0 850 25"
Final result:           both rounds are available
```

Categories can select a different merge strategy for individual properties with
`propertyModes`:

```json
"properties": {
  "AddRound": [
    "AP 1 162 0 800 45",
    "HE 2 135 16 835 0"
  ]
},
"propertyModes": {
  "AddRound": "replace"
}
```

The supported modes are:

- `append`: add the category values after existing values. This is the default and
  preserves the behavior of category files that do not declare a mode.
- `replace`: discard values supplied by the content definition or earlier
  categories, then use the values from this category.
- `ifAbsent`: apply the category values only when neither the content definition nor
  an earlier category supplied that property.

Property names and mode values are case-insensitive. A complete category-authored
`AddRound` belt should normally use `replace`. It then remains usable as a fallback
in the content definition when categories are disabled without doubling the belt
when categories are enabled.

If an item belongs to several categories that set the same single-value property,
the later applied category wins. Avoid putting the same item in several categories
that edit the same value unless you are deliberately overriding something.

## Exceptions

Sometimes almost every item in a category should share the same value, but a few
variants must keep their own. Instead of splitting the category, add an optional
`exceptions` block.

`exceptions` maps a property name to the list of items that must **not** receive
that property. Those items still receive every other property of the category.

```json
{
  "Panzerkampfwagen VI Ausf. H1 Tiger": {
    "properties": {
      "RealMassKg": 57250,
      "RealEnginePowerPS": 650,
      "RealMaxSpeedKmh": "45.4",
      "DriveType": "TRACKED",
      "RealMaxReverseSpeedKmh": "9.2"
    },
    "items": [
      "44_tiger1h",
      "tiger",
      "tiger131",
      "tigersnow"
    ],
    "exceptions": {
      "RealMaxSpeedKmh": ["tiger131", "tigersnow"]
    }
  }
}
```

In this example:

- `44_tiger1h` and `tiger` receive all six properties;
- `tiger131` and `tigersnow` receive everything except `RealMaxSpeedKmh`, so they
  keep the speed written in their own content-pack file (or one set by another
  category).

Rules:

- `exceptions` is optional. Category files without it keep working unchanged.
- Keys are property names taken from `properties`. A key that does not exist in
  `properties` simply does nothing.
- Values are item short names. A single item may be written without brackets:
  `"RealMaxSpeedKmh": "tiger131"`.
- Property names and item names are matched case-insensitively.
- An excepted item stays a member of the category. Only the listed property is
  skipped for it.
- Exceptions are per category. They do not block a property applied by a different
  category, so if a default category also sets the same property, add the exception
  there or override the value in your user category.

Use exceptions for variants that differ in only one or two values, such as a snow
skin with a different top speed, a captured vehicle with a different engine, or a
single gun in a family with a different rate of fire.

## Default Categories and User Categories

By default, the mod loads built-in categories from:

```text
config/flansmodultimate/default/
```

Then it loads your user categories from:

```text
config/flansmodultimate/
```

User categories apply after untouched default categories. Your user category can
override default category values for the same items.

To disable all built-in default categories, edit:

```text
config/flansmodultimate-content-loading.toml
```

Set:

```properties
useDefaultCategories=false
```

Leave this enabled if you want the mod's built-in balancing categories. Disable it
if you want only your own categories applied. Explicit inheritance can still reuse
built-in definitions.

## Inheritance and Default Overrides

Use the optional `inherits` string to name one parent category from the **same
InfoType subtype** (the same category file). Category names are case-sensitive;
property names and item short names are case-insensitive.

```json
{
  "My Ammo Base": {
    "properties": { "Mass": 12, "FallSpeed": 1 },
    "items": []
  },
  "My Heavy Ammo": {
    "inherits": "My Ammo Base",
    "properties": { "Mass": 20 },
    "items": ["my_heavy_ammo"]
  }
}
```

The child receives `Mass = 20` and `FallSpeed = 1`. Parents may appear later in the
file, and inheritance chains are supported. A parent with an empty `items` list is
a useful settings template. Inheritance also carries the parent's items: if the
parent lists items, the child applies to those items as well as its own.

### Editing a Built-in Category

With `useDefaultCategories=true`, declaring the **exact same category name** in the
user file automatically merges it with the built-in category. No `inherits` is
needed. For example, if a built-in category named `Example Ammo` supplies `Mass`,
`FallSpeed`, and items `old_ammo_a` and `old_ammo_b`, this user declaration:

```json
{
  "Example Ammo": {
    "properties": { "Mass": 20 },
    "items": ["my_extra_ammo"]
  }
}
```

keeps the built-in `FallSpeed`, changes `Mass` to 20, and applies the resulting
settings to all three items. Omitting `items` keeps all built-in members. The
merged category is applied once, so redeclaration does not duplicate repeatable
properties from the built-in declaration.

### Explicitly Inheriting Built-in Settings

Use `"inherits": "default:Example Ammo"` to select the original built-in definition,
even if a user category has the same name. Replace `Example Ammo` with an actual
name from the corresponding default file. This works with
`useDefaultCategories=false`, including when the child has the same name as its
built-in parent. Only your child is activated; other default categories stay
disabled. The child still inherits the selected parent's item membership.

An unqualified name such as `"inherits": "Example Ammo"` selects the active
category, including user edits. When defaults are disabled, unqualified names can
only select user categories; same-name declarations do not automatically keep
built-in values or items. The `default:` prefix is reserved for built-in lookup.

### Merge and Application Rules

- Precedence is the same-name built-in base (when enabled), then the explicitly
  inherited parent, then the child's own fields.
- `properties` merge by parameter name. An overridden parameter replaces its
  **entire value list**, including repeatable parameters such as `AddRound`.
  Omitted parameters retain inherited values.
- `items` are combined in order, removing case-insensitive duplicates. An empty
  list does not remove inherited members.
- `propertyModes` and `exceptions` merge by parameter name too. A child entry
  replaces that parameter's inherited mode or exception list. Use an empty
  exception list (`"Mass": []`) to clear an inherited exclusion for that property.
- `propertyModes` control application to content-pack lines and earlier categories;
  they do not change the inheritance merge rules.
- Untouched built-in categories apply first, followed by user categories in user
  JSON order. Parent lookup order does not change application order. If both a
  parent and child contain an item, both categories apply; repeatable properties
  can therefore be added twice unless an appropriate `replace` mode is used.
- Cross-type parents, missing parents, self-inheritance, and inheritance cycles
  are invalid. Affected categories and their dependents are skipped with an error
  in the log; unrelated valid categories still load. Use `default:Name` when a
  same-name user category should inherit its built-in definition instead of itself.

Restart the game or server after editing category files.

## Examples

### Tune a Gun Group

File: `config/flansmodultimate/gun_categories.json`

```json
{
  "Assault Rifle Balance": {
    "properties": {
      "RoundsPerMin": 650,
      "Dispersion": 0.28,
      "Recoil": 1.1
    },
    "items": [
      "ak47",
      "m16a4",
      "g36c"
    ]
  }
}
```

This applies the same rate of fire, dispersion, and recoil to all listed guns.

### Override One Default Weapon Value

File: `config/flansmodultimate/gun_categories.json`

```json
{
  "My AK Override": {
    "properties": {
      "Dispersion": 0.18
    },
    "items": [
      "ak47"
    ]
  }
}
```

If a built-in default category also changes `ak47` dispersion, this user category
wins because user categories load after default categories.

### Create Heavy Explosive Ammo

File: `config/flansmodultimate/bullet_categories.json`

```json
{
  "Heavy Explosive Ammo": {
    "properties": {
      "Mass": 42,
      "ExplosiveMassTNTg": "1.3",
      "PenetrationAt100m": 20
    },
    "items": [
      "barrettexplosiveammo"
    ]
  }
}
```

This changes the physical and explosive behavior of the listed bullet item.

### Add Several Rounds to Ammo

File: `config/flansmodultimate/bullet_categories.json`

```json
{
  "Mixed 20mm Rounds": {
    "properties": {
      "AddRound": [
        "AP 1 162 0 800 45",
        "HE 2 135 16 835 0"
      ]
    },
    "items": [
      "20mmammo"
    ]
  }
}
```

Each array entry behaves like one extra `AddRound` line in the bullet config.

An optional seventh token selects a tracer particle for that entry, for example
`"AP-T 1 162 0 800 45 flansmod.fmtracerred"`. Fill all six preceding columns before
adding the particle name. Tracers follow the belt's counts and order; a name such
as `AP-T` alone does not enable the effect. A category that supplies the complete
belt should use `"propertyModes": { "AddRound": "replace" }` to avoid appending
another copy to the content-pack belt. Weapon-specific `AddRoundForAmmo` entries
accept the same optional final token and replace the original belt's per-entry
tracers as well as its ballistics.

### Tune Grenades

File: `config/flansmodultimate/grenade_categories.json`

```json
{
  "Frag Grenades": {
    "properties": {
      "ExplosiveMassTNTg": "85",
      "FragType": "STD_FRAG",
      "Fuse": 80
    },
    "items": [
      "mk2frag",
      "44_mk2frag"
    ]
  }
}
```

`Fuse` is measured in ticks. Minecraft runs 20 ticks per second, so `80` ticks is
about 4 seconds.

`FragType` describes casing construction, while `FragPattern` describes the
directions fragments leave the burst. The engine derives useful reach from
effective fragment count, charge-to-metal ratio and distance; individual
`FragRadius` values are no longer used. See [Fragmentation Damage](Fragmentation-Damage)
for the model and the S-Mine, Claymore and AHEAD examples.

## Recommended Workflow

1. Start the game or server once so the category files are generated.
2. Open the matching file in `config/flansmodultimate/`.
3. Find the item's `ShortName` in its content-pack `.txt` file.
4. Find the property you want in [Config Reference](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/ConfigReference).
5. Add or edit your category JSON.
6. Restart the game or server.
7. Test the affected items in-game.

For multiplayer, apply gameplay categories on the server and keep clients in sync
with the same content/category setup when the changes affect item behavior, models,
or generated assets.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The game fails to start after editing a category file | Validate the JSON. Check commas, quotes, brackets, and that the file is not empty. Use `{}` for an empty file. |
| A category does not affect an item | Check that the item is in the correct type file and that `items` uses the item's `ShortName`. |
| A property is ignored | Make sure the property is valid for that item type. Use [Config Reference](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/ConfigReference). |
| A boolean property causes problems | Use `"true"` or `"false"` as a string, not raw JSON `true` or `false`. |
| A multi-value property only partially works | Put the whole right-hand side in one string, such as `"AP 1 162 0 800 45"`. |
| Default category behavior still applies | Override the same property in your user category, or set `useDefaultCategories=false`. |
| A property still applies to an excepted item | Check that the `exceptions` key matches a key in `properties` and that the item short name is spelled the same as in `items`. Another category may also set that property. |
| Your custom edits disappeared | Make sure you edited `config/flansmodultimate/*.json`, not `config/flansmodultimate/default/*.json`. |

## Mecha category maintenance

Mecha chassis use `mecha_categories.json` and the `mechas` definition folder.
Tools and upgrades are separate `mecha_item` definitions. The repository coverage
scanner now includes chassis from source packs and ZIP packs; a missing shipped
mecha category file leaves all chassis in the research queue.

The maintainer skill's `references/mechas.md` defines Utility, Recon, Assault and
Heavy profiles with fixed movement and part-health targets. These are initial
balance assignments, not physical specifications or playtested guarantees.
Health categories preserve each model's collision geometry and disable realistic
mass-based health scaling. Engine and addon modifiers still affect performance;
mounted weapons keep their own categories. Chassis rules do not require tank or
aircraft propulsion parameters. Adding these maintenance rules does not itself
assign existing mechas to categories.

## Melee balance defaults

The vanilla **iron sword (6 HP at 1.6 attacks/sec)** represents a basic historical
iron/steel sword. Material and weapon form determine damage; weight, length and
handling determine speed. These are deliberate gameplay assignments, not measured
historical attack frequencies or a physics model. A short blade trades damage
for agility, while a heavy polearm trades agility for a stronger individual hit.
Bronze does not receive iron's full damage tier. Better steel craftsmanship does
not automatically grant a historical blade Minecraft's diamond or netherite tier.
Powered fictional weapons form a separate premium tier.

`MeleeDamage` is an additive main-hand attack modifier: normal players and NPCs
using **Use equipped weapons** start at 1 damage. Thus `MeleeDamage 5` gives a
normal 6 HP hit before armor, enchantments, critical hits and other effects.
`MeleeSpeed` supplies the attack speed attribute in attacks/sec; unauthored values
retain the legacy 4.0. NPC delays round `20 / MeleeSpeed` up to whole ticks and
also respect any longer `MeleeTime` animation. Throw charge, velocity and cadence
remain separate from melee speed.
`MeleeRange` defaults to 3 blocks. The generic polearm category uses 4 blocks
for ordinary melee, including Wolff's Rome pack's Roman Spear. This is a gameplay
reach allowance; custom melee damage paths retain their authored geometry.

| Category | `MeleeDamage` | Normal hit (HP) | Attacks/sec | Nominal HP/sec |
| --- | --- | --- | --- | --- |
| Combat knife | 3 | 4 | 2.0 | 8.0 |
| Short sword: gladius / wakizashi | 4 | 5 | 1.8 | 9.0 |
| Basic iron/steel sword: spatha / Hunnic / Persian | 5 | 6 | 1.6 | 9.6 |
| Cavalry sabre / shamshir / katana | 5 | 6 | 1.6 | 9.6 |
| Bronze sword: Aegean sword | 4 | 5 | 1.6 | 8.0 |
| Machete | 5 | 6 | 1.4 | 8.4 |
| Hand axe | 7 | 8 | 1.0 | 8.0 |
| Baseball bat | 4 | 5 | 1.2 | 6.0 |
| Entrenching tool / improvised light weapon | 3 | 4 | 1.4 | 5.6 |
| Polearm: spear / lance | 9 | 10 | 1.0 | 10.0 |
| Pilum, including generic variants | 8 | 9 | 0.9 | 8.1 |
| Hasta velitaris / generic javelin | 3 | 4 | 1.2 | 4.8 |
| Sledgehammer | 10 | 11 | 0.8 | 8.8 |
| Rifle bayonet, including the weight of its rifle | 4 | 5 | 1.2 | 6.0 |
| Shield bash / riot shield | 2 | 3 | 1.0 | 3.0 |
| Standard / morale item | 1 | 2 | 1.0 | 2.0 |
| Joke / debug melee item | 1 | 2 | 1.6 | 3.2 |
| Lightsaber | 11 | 12 | 1.8 | 21.6 |
| Chainsword / power sword | 9 | 10 | 1.4 | 14.0 |
| Powered thunder hammer | 11 | 12 | 0.7 | 8.4 |

The short-sword category retains gladius and wakizashi aliases. The Roman Pack's
own descriptions identify the spatha, Hunnic and Persian swords as cavalry swords
and the Aegean sword as bronze; these take separate profiles. The Shamshir pack
describes its weapon as a Turkish/Persian sabre. The Met also identifies the
[wakizashi as a short sword](https://www.metmuseum.org/art/collection/search/21831).
Former short names remain covered when moved between categories. Generic pilum
and javelin profiles preserve their previous projectile properties. The powered
weapon categories now carry effective melee statistics rather than inert shooting
cadence, with the heavy thunder hammer separated from powered swords.

### Vanilla reference

The following Java Edition 1.20.1 values are verified against the project's
Minecraft dependency (`Items`, `Tiers`, `SwordItem`, `TridentItem`, and `Player`).
Vanilla items are comparison points; this balance pass does not modify them.

| Vanilla weapon | Normal hit (HP) | Attacks/sec | Nominal HP/sec |
| --- | --- | --- | --- |
| Wooden / golden sword | 4 | 1.6 | 6.4 |
| Stone sword | 5 | 1.6 | 8.0 |
| Iron sword | 6 | 1.6 | 9.6 |
| Diamond sword | 7 | 1.6 | 11.2 |
| Netherite sword | 8 | 1.6 | 12.8 |
| Wooden axe | 7 | 0.8 | 5.6 |
| Golden axe | 7 | 1.0 | 7.0 |
| Stone axe | 9 | 0.8 | 7.2 |
| Iron axe | 9 | 0.9 | 8.1 |
| Diamond axe | 9 | 1.0 | 9.0 |
| Netherite axe | 10 | 1.0 | 10.0 |
| Trident, melee | 9 | 1.1 | 9.9 |

This gives the intended hierarchy: spear > basic sword > short sword > knife in
normal hit damage, and knife > short sword > sword > javelin/spear in attack speed.
The gladius hits less hard than the iron sword but handles faster, remaining below
it in nominal sustained damage. The pilum remains weaker and slower than the
spear; the throwing javelin is weaker and slower in melee than the gladius.
The spear retains its high, axe-like damage. Very heavy blunt weapons can exceed
swords in burst damage through mass, while recovering much more slowly. The
lightsaber deals 12 HP at 1.8 attacks/sec: 50% more damage per hit and 12.5% faster
than a netherite sword, for 68.75% higher nominal damage per second;
powered swords are weaker and slower, and the thunder hammer matches the lightsaber's
single-hit damage but has the slowest recovery.

Nominal HP/sec is normal hit damage multiplied by attack speed for fully charged,
unarmored, noncritical single-target hits. Actual combat depends on tick rounding,
hurt immunity, armor/toughness, enchantments and timing. Heavy individual hits can
perform better against armor than the same nominal damage spread over light hits.
The item's material is a balance classification, not a new parsed material field.

These gun items currently have no durability cost and do not inherit vanilla
sword sweeping. Legacy `CustomMelee` attacks also retain their authored animation
length and path-based damage calculation; their actual damage is not simply the
normal `1 + MeleeDamage` hit above, and their animations can limit attack cadence.
The table therefore benchmarks ordinary melee and NPC attribute-based attacks;
legacy custom attacks still need separate in-game validation. No recipe, armor,
reach, shield behavior or animation-path changes are implied by these profiles.
