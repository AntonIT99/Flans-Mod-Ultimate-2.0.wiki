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

Distant Horizons is optional and client-side for Flan's Mod, and servers do not need it
installed. Distant driveables do not depend on it: see
[Without Distant Horizons](#without-distant-horizons) for what is shown without it.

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
at rest, from the side the camera sees it, with nothing shot off. A wreck is shown too,
charred dark. A vehicle with a turret
is pictured as its hull and its turret apart, and the turret's picture is turned where
the turret aims. Views are rendered as they are first needed, one per tick; until the camera's view
of a driveable is ready, the nearest ready view stands in, and before any is ready the
driveable is drawn as a shape. Mechas and the entities standing in for driveables, whose
pose a picture at rest cannot show, are always drawn as shapes.

A picture is lit by the level's lights as its model is turned now, the way a nearby
driveable is, so a tank does not change shade where its picture takes over from its
model, and a banking aircraft darkens on the side it turns away from the sky. Each view
is captured with a second page that holds which way its surface faces for this. Under a
shader pack or OptiFine, which take over the lighting, a picture keeps the light of its
model at rest.

The shape of a plane or vehicle is built from its model too. The model's surface is
sorted into small cubes along the world's axes, each with the colour its skin has
there, and cubes of one colour are merged into boxes. The shape so keeps the outline of
the model, its thin parts such as wings and gun barrels, the pattern of its paintjob
and its turret turned where it aims, and Distant Horizons shades its faces as it shades
its terrain. A cube that holds next to nothing of the surface, as one crossed only by
an aerial, is left out, so that a wire does not stand as a post. A wreck is charred
dark. The cubes are a quarter of a block for a small
vehicle and larger for a larger one, and double with distance once they would be
smaller than a pixel and a half. A model's angles are rounded to 64 steps of a turn, so
that a parked or steadily driving one keeps its shape; shapes are built a few per tick
and kept.

Until that shape is ready, and for mechas and the entities standing in for driveables,
a shape is built from the driveable's damageable part boxes, the same boxes
projectile tracing uses. Each part is cut into a few axis-aligned pieces along its
length, so a turned fuselage stays slim rather than filling its whole diagonal.
Such a shape takes the average colour of the driveable's skin, including its paintjob,
and drops destroyed parts. Turrets of driveables the client tracks are drawn turned;
those only the server reports are drawn facing forwards.

Three kinds of driveables are shown this way:

1. Driveables the client tracks but no longer draws as entities, because of their
   distance or because the vanilla renderer has not built their chunk.
2. Driveables beyond the entity tracking range, which the client knows nothing about
   by itself. A client with the integration enabled asks the server for them; the
   server then sends their type, paintjob, position, velocity and orientation every
   `distantContactUpdateInterval` ticks, and the client carries their movement on in
   between, easing into each update instead of jumping to it. These are driveables in
   chunks kept loaded by other players or force-loading.
3. Driveables parked in chunks the server has unloaded, which no longer exist in the
   world until their chunk loads again. Nothing moves them meanwhile, so the server
   remembers each one where its chunk unloaded, saved with the world, and reports it
   there among the driveables of the second kind, standing still.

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

### Too Small to Make Out

A distant driveable, wherever it is drawn, is never smaller on screen than
`distantContactMinPixelSize` pixels. Once its
thinnest side would be, it gets a dot of that size in its skin's average colour, so it
neither flickers between pixels nor vanishes; an aircraft far away is a line too thin
to show long before it is too short. Its picture is still drawn over the dot for as
long as it reaches past it. `0` turns it off.

## Without Distant Horizons

Distant driveables are also shown without Distant Horizons, by the mod alone:

- **Inside the loaded chunks**, a driveable beyond its entity render cutoff is drawn as
  a picture of its model or as a shape, exactly as described above.
- **Beyond the loaded chunks**, aircraft in flight are drawn against the sky, up to
  `distantAircraftRange` blocks away (2048 by default), including those the server
  reports from beyond the tracking range. They fade into a haze of the fog's colour with
  distance, and the terrain of the loaded chunks hides them like anything else behind it.
  An aircraft counts as in flight while it neither rests on the ground nor floats.

Ground vehicles, ships, mechas and landed aircraft beyond the loaded chunks are not
drawn: nothing draws the terrain they stand on, so they would hang in the fog.

The same applies with Distant Horizons installed while it draws no far terrain for the
current level. While it does, it shows the aircraft itself, behind its hills and under
its fog: as their pictures where it can draw those, and as shapes under a shader pack,
with OptiFine or before API 7.2. The mod cannot draw them there itself, because Distant
Horizons replaces whatever is drawn beyond the loaded chunks with its own picture. A client that shows aircraft this way asks the server for distant driveables
just as one with Distant Horizons does; setting `distantAircraftRange` to `0` stops both.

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

Client settings, in `flansmodultimate-client.toml` and in the quick options screen: those
of distant driveables in its **Distant Driveables** section, the others in its
**Distant Horizons** section, which is only shown while Distant Horizons is installed:

| Setting | Default | Purpose |
| --- | --- | --- |
| `distantHorizonsContacts` | `true` | Distant driveables, with or without Distant Horizons. With it installed, they also need `distantHorizonsIntegration`. |
| `distantHorizonsImpostors` | `true` | Draws distant planes and vehicles as pictures of their models rather than shapes. |
| `distantAircraftRange` | `2048` | Farthest an aircraft in flight is drawn against the sky beyond the loaded chunks, in blocks, while no far terrain is drawn. `0` turns it off. |
| `distantContactMinPixelSize` | `2` | Least size on screen of a distant driveable, in pixels; one thinner than that gets a dot. `0` turns it off. |
| `distantHorizonsIntegration` | `true` | Turns the whole integration on or off. |
| `distantHorizonsRangefinder` | `true` | Far-terrain rangefinding. |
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

- Only clients that ask for distant data receive it: those drawing far terrain with
  Distant Horizons, and those showing aircraft against the sky. The data is for display
  only and changes no gameplay.
- Distant Horizons' own settings decide how far its terrain reaches; driveables and
  explosions beyond it are not drawn.
- If drawing pictures into Distant Horizons' terrain fails, the mod logs why and draws
  distant driveables there as shapes for the rest of the session.
- Running a development client with Distant Horizons: `gradlew runClient -PwithDistantHorizons`.
