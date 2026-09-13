# Apocalypse

The Apocalypse is a bundled sub-mod: a ruined dimension, the machine that sends you
there, and the things that live in it. Everything on this page is controlled by
`config/flansmodultimate-apocalypse.toml` and can be switched off with
`apocalypseEnabled`.

## Reaching the Apocalypse

There are two ways in.

**Portals.** Four power cubes set into an obsidian frame form a teleporter. Abandoned
portals also generate on their own, both in the overworld and in the wasteland, and a
portal remembers where you came from so it can put you back. Portals move nothing but
you: your inventory travels with you.

**The AI chip.** Place a mecha whose engine part declares `IsAIChip` and it seizes up
and begins a countdown, shown on screen. While the timer runs the machine thrashes on
the spot and calls a nuclear strike down around itself once a second, within about
150 blocks. When the timer expires the mecha disintegrates and the apocalypse begins.

Who is taken depends on `apocalypseTeleportOption`:

| Option | Effect |
| --- | --- |
| `PLACER_ONLY` | Only the player who placed the mecha. This is the default. |
| `DIM` | Everyone in the dimension the mecha was placed in. |
| `NEARBY` | Everyone within 50 blocks of the mecha. |
| `DIM_OPT_IN`, `NEARBY_OPT_IN` | Nobody is moved. Those players are told the apocalypse has begun and can travel by portal if they want to. |

Arriving this way is not like using a portal. Everything you were carrying is left
behind in a stand-in that keeps your name, wanders the spot you vanished from, and
drops the lot when it is killed. You arrive with a stone pickaxe, a stone shovel,
eight logs and four steaks, and nothing else. Getting your belongings back means
coming home and putting your own shape down.

## The wasteland

The dimension is a red-sand waste under a permanently high sun. It is built from six
biomes, laid out so the terrain matches them: canyons where the ground is lowest,
plateaus where it rises.

| Biome | Where it sits | Surface |
| --- | --- | --- |
| Wasteland Deep Canyon | The lowest, most eroded ground | Red sand over terracotta |
| Wasteland Canyon | Low ground and canyon shoulders | Red sand over terracotta |
| Wasteland Desert | Flat inland | Red sand over red sandstone |
| Wasteland Plateau | Rising inland | Red sand over red sandstone |
| Wasteland High Plateau | The high ground | Red sand over red sandstone |
| Sulphur Pits | Rare basins | Sand over sulphur |

### What generates

- **Motorways.** Two roads run along the world axes and ring roads circle the origin
  every 600 blocks, decked at y=64 on stone supports with kerbs, centre lines and a
  clear span above. The layout depends only on coordinates, so it is the same in every
  world and always joins up.
- **Abandoned villages.** Roughly one per 20×20 chunks: a well, gravel lanes and a
  handful of collapsing cobblestone-and-plank houses and worked-out fields, some with
  loot chests or a gun rack.
- **Research labs and runways**, on the High Plateau only, as they were in 1.7.10.
  Labs are guarded.
- **Sulphur pools**, in the Sulphur Pits only.
- **Dye factories, dead trees, buried skeleton displays, boss pillars** and
  **abandoned vehicles** from your installed content packs — damaged, out of fuel, and
  repairable.

### What lives there

- **Survivors** carry a loaded gun from your content packs and fight the wasteland's
  monsters. They drop food, tools and ammunition.
- **Rogue mechas** guard research labs and some abandoned portals. They have nobody
  inside, run on their own power, pick the nearest player within 20 blocks, and fire
  the guns in their hands when the shot is clear, closing the distance when it is not.
  You cannot climb into one, and punching it will not do anything: bring a weapon.
  They take damage, lose parts and drop their contents like any other mecha.
- **Derelict aircraft** cross the sky at altitude with a skeleton at the controls.
  Shoot one down and it breaks up like any other plane.
- **Skull drones**, and the **Skull Boss** summoned at a bedrock altar.

## Configuration

`config/flansmodultimate-apocalypse.toml`, under `[Apocalypse Settings]`.

| Key | Default | Meaning |
| --- | --- | --- |
| `apocalypseEnabled` | `true` | Master switch for all apocalypse content. |
| `apocalypseDimensionEnabled` | `true` | Registers the dimension datapack. Needs a full restart to change. |
| `apocalypsePortalsEnabled` | `true` | Power-cube portals work. |
| `apocalypseOverworldPortalGenerationEnabled` | `true` | Abandoned portals generate outside the wasteland. |
| `apocalypseWorldgenEnabled` | `true` | Roads, villages, structures and decoration. |
| `apocalypseMobsEnabled` | `true` | Survivors, drones, the boss and rogue mecha guards. |
| `apocalypseNukeDropsEnabled` | `true` | Nuke drops during the countdown and boss fight. |
| `apocalypseCountdownLength` | `469` | Ticks between placing an AI-chip mecha and the apocalypse starting. |
| `apocalypseTeleportOption` | `PLACER_ONLY` | Who the trigger takes. See the table above. |
| `apocalypseFlyByRarity` | `5000` | Per-player tick rarity of aircraft flying over. Larger is rarer. |
| `apocalypseSurvivorRarity` | `250` | Chunk generation rarity for survivors. |
| `apocalypseWanderingSurvivorRarity` | `500` | Per-player tick rarity for wandering survivors. |
| `apocalypseSkeletonRarity` | `50` | Chunk rarity for buried skeleton displays. |
| `apocalypseDeadTreeRarity` | `100` | Chunk rarity for dead trees. |
| `apocalypseVehicleRarity` | `2000` | Chunk rarity for abandoned vehicles. |
| `apocalypseAirportRarity` | `125` | Chunk rarity for runways, on the High Plateau. |
| `apocalypseDyeFactoryRarity` | `400` | Chunk rarity for dye factories. |
| `apocalypseLabRarity` | `100` | Chunk rarity for research labs, on the High Plateau. |
| `apocalypseAbandonedPortalRarity` | `4000` | Chunk rarity for abandoned portals in the wasteland. |
| `apocalypseAbandonedPortalOverworldRarity` | `4000` | Chunk rarity for abandoned portals elsewhere. |
| `apocalypseReturnRadius` | `100` | How far from your entry point a return portal is looked for. |
| `apocalypseSpawnRadius` | `100` | How far from your death point apocalypse respawn searches. |
| `apocalypseRespawnInApocalypse` | `false` | Dying in the wasteland respawns you there rather than at your normal spawn. |
| `apocalypseAcidDamage` | `5.0` | Damage per tick from sulphuric acid. |
| `apocalypseNukeExplosionPower` | `0.0` | Explosion power on nuke impact. `0` keeps nukes visual only. |
| `apocalypseNukeVisualTicks` | `500` | How long a nuke's effect lasts after impact. |

Rarity values are "one in N" chances: larger numbers mean rarer.

## Notes for server owners

- The dimension is a built-in datapack. `apocalypseDimensionEnabled` is read before
  worlds load, so changing it needs a game or server restart, and an existing world
  may remember the datapack in `level.dat`.
- The AI-chip trigger is server-authoritative and only one countdown runs at a time.
  Destroying the mecha cancels it.
- `apocalypseNukeExplosionPower` defaults to `0` so the bombardment does not damage
  terrain. Raise it only if you want the wasteland's arrival to be destructive.
