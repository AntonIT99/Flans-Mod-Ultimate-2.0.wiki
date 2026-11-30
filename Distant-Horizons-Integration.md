# Distant Horizons Integration

[Distant Horizons](https://modrinth.com/mod/distanthorizons) draws simplified terrain far
beyond the vanilla render distance. Flan's Mod Ultimate works without it, but when it
is installed on the client the mod uses it to show and measure what lies out there:

- **Far-terrain rangefinding**: vehicle rangefinders keep measuring past the loaded
  chunks, on Distant Horizons' terrain.
- **Distant driveables**: planes, vehicles and mechas too far away to be drawn as
  entities are still shown on the far terrain, including those beyond the server's
  entity tracking range: planes and vehicles as pictures of their models, mechas as
  simplified shapes.
- **Distant explosions**: large explosions beyond the particle range appear as a flash,
  a fireball and a rising smoke column.
- **Driveables drawn to the chunk edge**: driveables stay drawn as entities up to the
  edge of the vanilla chunks, where their far-terrain shapes take over, instead of
  disappearing at the vanilla entity distance.

Distant Horizons is optional and client-side for Flan's Mod. Nothing changes for
players without it, and servers do not need it installed.

## Requirements

- Distant Horizons for your Minecraft version and loader
  providing API 5.1 or newer. Every 3.x release does.
  An older one is detected and logged, and the integration stays off.
- For distant shapes: Distant Horizons rendering enabled, with its **Generic Rendering**
  option on (the default). Distant shapes are drawn through Distant Horizons' generic
  object renderer, the same one that draws its distant clouds and beacon beams.
- For pictures of distant driveables on the far terrain: API 7.2 or newer, which
  Distant Horizons 3.3.3 provides, and neither a shader pack nor OptiFine. Without them,
  driveables there are drawn as shapes; inside the loaded chunks pictures need neither.
- For distant driveables and explosions from beyond the tracking range: a server
  running Flan's Mod Ultimate with `distantContactsEnabled` and `distantExplosionRange`
  allowing them (both are on by default).

## Far-Terrain Rangefinding

The [vehicle optics](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Vehicle-Optics)
range readout measures loaded terrain and entities exactly, as before. When that
measurement finds nothing before the first unloaded chunk, the ray carries on over
Distant Horizons' terrain, up to the HUD's `HUDMaxRange`.

- Such a range is approximate: Distant Horizons stores terrain in columns that grow
  coarser with distance, so the reading can be off by a few blocks far away. It is
  shown with a leading `~`, for example `~2310`.
- The measurement runs on a background thread and takes a moment. With
  `HUDRequireRangeKey true` the readout shows `----` until it arrives; with a live
  readout the previous far reading stays on screen until the new one replaces it.
- Entities beyond the loaded chunks are not measured, since the client does not have
  them. A ray that crosses terrain Distant Horizons has not generated yet finds nothing.
- Nothing is loaded or generated in the vanilla world to make the measurement.

## Distant Driveables

Planes and vehicles are drawn as pictures of their models: camera-facing billboards cut
from the same atlas of pre-rendered views the level of detail uses for nearby
driveables, so they keep their outline, paintjob and shading. A picture shows the model
at rest, from the side the camera sees it, with nothing shot off. A vehicle with a turret
is pictured as its hull and its turret apart, and the turret's picture is turned where
the turret aims. Views are rendered as they are first needed, one per tick; until the camera's view
of a driveable is ready, the nearest ready view stands in, and before any is ready the
driveable is drawn as a shape. Mechas and the entities standing in for driveables, whose
pose a picture at rest cannot show, are always drawn as shapes.

A shape is built from the driveable's damageable part boxes, the same boxes
projectile tracing uses. Each part is cut into a few axis-aligned pieces along its
length, so a turned fuselage stays slim rather than filling its whole diagonal.
Shapes take the average colour of the driveable's skin, including its paintjob, and
drop destroyed parts. Turrets of driveables the client tracks are drawn turned;
those only the server reports are drawn facing forwards.

Two kinds of driveables are shown this way:

1. Driveables the client tracks but no longer draws as entities because of their
   distance.
2. Driveables beyond the entity tracking range, which the client knows nothing about
   by itself. A client with the integration enabled asks the server for them; the
   server then sends their type, paintjob, position, velocity and orientation every
   `distantContactUpdateInterval` ticks, and the client extrapolates their movement in
   between. Driveables only exist in loaded chunks, so in practice these are the
   vehicles of other players and those in force-loaded areas.

An entity that stands in for a driveable is shown the same way, by the part hitboxes
it wears: an NPC drawn as a vehicle, plane or mecha, which includes the vehicles of
team bots. It needs its part hitboxes switched on, which is the default. The shape
follows the NPC's size, takes the colour of its skin while the client tracks it, and
the colour of the model's own skin when only the server reports an NPC the client has
not seen yet. Such an NPC is tracked up to `flanNpcTrackingRange` and never past the
server view distance; beyond that the server reports it like a driveable.

Where a shape is drawn depends on where it is:

- Over the vanilla terrain, it is drawn by the mod itself, depth tested against that
  terrain like an entity. Distant Horizons draws before the vanilla terrain, which
  covers anything it drew there, behind a shape as well as in front of it. The vanilla
  terrain reaches the render distance along each axis from the camera's chunk, and
  farther towards the corners of that square, as far as its chunks are loaded and
  built. A shape counts as over it once its nearest point is.
- Beyond it, it is drawn by Distant Horizons, hidden by its terrain and fogged with
  it like the terrain itself. Pictures are drawn into Distant Horizons' own terrain
  before its fog, and lit by the sky as its terrain is.

The picture of a ground vehicle or plane is brought forward by the model's size, so the
ground under it does not cut into it; anything that floats is not, so the water hides
its hull below the waterline.

In a FLIR thermal sight, distant driveables are drawn white-hot.

The positions the server sends could be read by a modified client as a radar. Servers
where that matters can turn `distantContactsEnabled` off or lower `distantContactRange`.

## Distant Explosions

Explosions send their particles to players within 256 blocks, or within their blast
radius when larger. A player with the integration enabled who is farther away, but
within `distantExplosionRange`, is sent the explosion instead, if its radius is at least
`distantExplosionMinRadius`. The client shows:

- a short white flash;
- a fireball that cools from yellow to dark red, lasting longer for incendiary
  explosions;
- a column of smoke puffs that rise, spread and fade, lingering longer after larger
  explosions. Incendiary explosions leave darker smoke.

At most 24 distant explosions are shown at once; the oldest makes way for a new one.

## Driveables Drawn to the Chunk Edge

Driveables use the configured size-based entity render cutoff. Beyond that cutoff,
contact shapes are drawn by Flan's Mod inside the vanilla chunks and by Distant
Horizons on the far terrain. This preserves coverage when the render multiplier is
reduced, provided contact rendering is enabled.

`distantHorizonsDriveableRendering` is an explicit optional extension: when on, full
entities stay drawn to at least 16 blocks short of the effective chunk render
distance (with a minimum of 64 blocks), even if their configured cutoff is shorter.
It applies only while Distant Horizons is drawing shapes. New configurations default
this option to **off**, so the render multiplier remains effective. Existing saved
values remain in force. Server tracking and loaded chunks still limit full entities.

The Flan NPC distance controls work normally with Distant Horizons installed. This
extension applies to driveables only: an NPC drawn as a driveable keeps its configured
cutoff, and its shape takes over from there. Soldiers have no distant shapes.

## Settings

Client settings, in the **Distant Horizons** section of the quick options screen (shown
only while Distant Horizons is installed) and in `flansmodultimate-client.toml`:

| Setting | Default | Purpose |
| --- | --- | --- |
| `distantHorizonsIntegration` | `true` | Turns the whole integration on or off. |
| `distantHorizonsRangefinder` | `true` | Far-terrain rangefinding. |
| `distantHorizonsContacts` | `true` | Distant driveables. |
| `distantHorizonsImpostors` | `true` | Draws distant planes and vehicles as pictures of their models rather than shapes. |
| `distantHorizonsExplosions` | `true` | Distant explosions. |
| `distantHorizonsDriveableRendering` | `false` | Explicitly extends the configured cutoff to the chunk edge; existing saved values are preserved. |

Server settings, in the **Distant Horizons Settings** section of
`flansmodultimate-common.toml`:

| Setting | Default | Purpose |
| --- | --- | --- |
| `distantContactsEnabled` | `true` | Sends players who ask for them the driveables beyond their tracking range. |
| `distantContactRange` | `3072` | Farthest such a driveable is sent, in blocks. |
| `distantContactUpdateInterval` | `5` | Ticks between two updates. |
| `distantContactMaxCount` | `48` | Most driveables sent to one player; the nearest are kept. |
| `distantExplosionRange` | `4096` | Farthest a distant explosion is sent, in blocks. `0` disables them. |
| `distantExplosionMinRadius` | `1.5` | Smallest explosion radius sent, in blocks. |

See [Mod Config](https://github.com/AntonIT99/Flans-Mod-Ultimate-2.0/wiki/Mod-Config) for
the full descriptions.

## Notes

- Only clients that ask for distant data receive it, so players without Distant Horizons
  cost the server nothing. The data is for display only and changes no gameplay.
- Distant Horizons' own settings decide how far its terrain reaches; driveables and
  explosions beyond it are not drawn.
- If drawing pictures into Distant Horizons' terrain fails, the mod logs why and draws
  distant driveables there as shapes for the rest of the session.
- Running a development client with Distant Horizons: `gradlew runClient -PwithDistantHorizons`.
